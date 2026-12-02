# Tachyon Cloud App build Action

Tachyon が受け付けた Cloud App のビルドを、利用者の GitHub Actions runner で実行する。対象は **Node.js と `cargo lambda`（Rust）の Lambda ZIP** と **Cloudflare Pages の static output**。ビルド後の Lambda / Pages のデプロイは Tachyon が行う。

## 導入

1. 公開 Action `quantum-box/tachyon-ops-action/cloud-app-build` を利用する。`workflow.example.yml` を対象 repo の `.github/workflows/tachyon-build.yml` に配置し、`REPLACE_WITH_COMMIT_SHA` を配布先のレビュー済み commit SHA に置き換える。`tachyon-apps` は private のため、公開 sample の workflow から直接参照しない。
2. `api-url` を省略すると `https://api.n1.tachy.one` を使う。別のTachyon API環境を使う場合だけ、protected workflow の `api-url` にその HTTPS origin を指定する。dispatch input から API URL、コマンド、secret を受け取らない。runner は GitHub-hosted Linux（例: `ubuntu-latest`）に限定し、Node 20 以上、Docker、Git、Bash、zip / unzip が必要。永続 self-hosted runner は workspace の容量 quota を保証できないため初期版では拒否する。container の CPU は 2、memory / swap 合計は 4 GiB に制限し、workspace は job ごとの一時 VM と終了時 cleanup に限定する。install/build は PID namespace を分離した Docker container 内で実行し、host の OIDC process・home・Docker socket を mount しない。`nodeVersion` は 22 / 24（未指定は 24）を選べる。SAM イメージが古い場合も、公式配布物の SHA-256 を確認して Node 24.22.1（明示的な 22 は 22.23.4）の実行ファイルだけを一時 tmpfs に取得し、実行版を照合してから build を開始する。取得・照合失敗時や Node 20 指定時は停止する。framework は `serverless_functions` または未指定に限定する。container には Node.js と npm があり、host に追加した Rust / Python / native build tool は使えない。
3. operator が API に次の設定を渡す。GitHub App には対象 repository の Contents read / Actions write を与える。repository の作成・設定変更は governance Terraform 経由で行う。

```json
{
  "app_REPLACE_WITH_APP_ID": {
    "repository": "OWNER/REPOSITORY",
    "repository_id": "123456789",
    "installation_id": "987654321",
    "workflow": "tachyon-build.yml",
    "workflow_ref": "refs/heads/main"
  }
}
```

この JSON が `COMPUTE_GITHUB_ACTIONS_BINDINGS`、private S3 bucket 名が `COMPUTE_GITHUB_ACTIONS_BUCKET`。bucket は対象 Lambda と同じ AWS region に置き、API の AWS SDK もその region を使う。API role に `github-builds/*` の GetObject / PutObject、`github-builds/artifacts/*` の DeleteObject / PutObjectTagging と、この専用 bucket の ListBucket（未作成 receipt を 404 と判定するため）を許可し、public access を全て block する。build ticket の保存値は SSE-S3 暗号化される。`github-builds/tickets/` prefix は 1 日で失効する lifecycle を設定する。**`github-builds/artifacts/` prefix の ZIP は Lambda の再デプロイで使うため、ticket と同じ短期削除 rule に含めない。credential を除いた routing / run / result は `github-builds/routing/` に保持し、ticket 失効後も状態復旧に使う。** ticket は機密の build env を含むので、bucket の閲覧権限を利用者に与えない。

4. Cloud App のビルド設定に `runnerBackend: github_actions` を指定する。`installCommand`、`command`、`outputDirectory` を明示する（`cargo lambda` は後述のとおり省略できる）。依存不要の場合も `installCommand: "true"` のように明示する。`outputDirectory` はビルド root 内のディレクトリ、または `.zip` ファイルを指定する。

```yaml
spec:
  deploymentTarget: lambda
  framework: serverless_functions
  build:
    runnerBackend: github_actions
    installCommand: npm ci --include=dev
    command: npm run build
    outputDirectory: dist
```

通常の `tachyon.yaml` に IaC 実行が設定されている場合、初期版は submit 前に拒否する。既存の CLI に含まれる manifest schema は `github_actions` 未対応のため、この初期版では API の build request の `runner_backend: github_actions` または server が読み込む repository 内の manifest を使う。最初の検証では API / app settings から build command と output directory を設定し、IaC ステップを持たない Lambda app を使う。

## 契約

- `workflow_dispatch` input は Tachyon の `build_id` のみ。ソース SHA と build command は OIDC 認証後に取得する。checkout は branch 名ではなく確定 SHA を使用する。
- `id-token: write` と `contents: read` が必要。OIDC audience は `tachyon-api/cloud-app-build`。repo ID / workflow ref / run ID / event / attempt を検証する。Tachyon の長期 API key は不要。
- ZIP は署名付き URL への create-only PUT。別 build の成果物や、後から上書きした ZIP を採用しない。最大 512 MiB、展開後は [Lambda の上限](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) に従い 250 MiB。upload 直前に URL を再取得し、S3 側では受信バイト数を HEAD で確認する。サイズ超過は削除して完了を拒否する。PUT 応答を失った場合は認証済み API で同じ object のサイズを確認し、保存済みなら成功として継続する。失敗・キャンセル・timeout の不要な成果物は削除する。
- GHA runner の分数を Tachyon の build-minute 課金に加算しない。GitHub の利用料と通常の Lambda / storage 利用料は別。
- 完了callbackはLambda deploymentとserving確認を待つため1 requestの制限を120秒にする。OIDC/workload requestは30秒のまま。いずれも最大12回の再試行に限定する。
- 成功・失敗は durable receipt と既存 CompleteBuild へ反映する。通知が途絶えた場合は status polling で GHA の失敗・キャンセルを確認する。Tachyon のキャンセルは GHA run の cancel API へ連携する。
- GHA 画面での rerun は拒否する。再試行は Tachyon から新しい build を作る。dispatch の応答が失われた run は機密 workload を取得できない。
- Python など Node.js / `cargo lambda` 以外の toolchain、`rust_server`、Cloudflare Workers（OpenNext の `.open-next` を含む）、container image、IaC、supplemental artifact は未対応。異なる target へ暗黙変換しない。
- secret 参照（`$secret_ref:`、`type: credential`、`valueFrom.secret` など）から解決した値は build の環境変数に渡さない。`is_secret` フラグがなくても参照の構文で判定する。ticket は利用者の runner と PR preview の build に配られるため。Lambda の実行時の環境変数は Tachyon が deploy 時に別に解決するので影響しない。build 時に secret が必要な app は GHA backend を使えない。
- 予約された名前（`GITHUB_*`、`ACTIONS_*`、`RUNNER_*`、`TACHYON_*`、`CLOUDFLARE_*`、`GH_TOKEN`、`NODE_OPTIONS`、`BASH_ENV`、`ENV`）の環境変数も build には渡さない。app が実行時用に `TACHYON_API_URL` などを定義していても build は失敗せず、build の環境からだけ外れる。Lambda の実行時の値は deploy 時に別に解決される。
- Cloud App のログ API は対応する GHA run へのリンクを返す。GHA ログ本文のミラーリングは行わない。認証済み callback は API process ごとに 120 requests / minute に制限する。認証前の未知鍵は JWKS refresh を 60 秒間隔に制限し、cached key での正当な認証は継続する。429 / 5xx は Retry-After に従って再試行する。

## 検証

最初の対象は公開 [tachyon-api-server-template](https://github.com/quantum-box/tachyon-api-server-template)（repository ID: `1188397578`）。Node 22 の Lambda 用 sample で、以下の build 設定を使う。app ID と GitHub App installation ID は対象環境から解決する。既存 sample の稼働 app を暗黙に変更しない。

```yaml
spec:
  deploymentTarget: lambda
  framework: serverless_functions
  build:
    runnerBackend: github_actions
    installCommand: npm ci --include=dev
    command: npm run build
    outputDirectory: lambda.zip
```

allowlist の `repository` は `quantum-box/tachyon-api-server-template`、`repository_id` は `1188397578`、`workflow` は `tachyon-build.yml`、`workflow_ref` は `refs/heads/main`。この sample は `tachyon.yaml` を持たないため、初回は app の build settings / API から同じ値を指定すると build-time IaC を有効にせず試せる。sample の build workflow は Node.js 22 を使用する。Lambda の runtime は受け付けた build の Node version に固定し、handler は `index.handler`。sample は `NODE_ENV=production` を app の環境変数に設定し、開発用 HTTP server の起動を止める。`npm ci --include=dev` により production 環境でも build 用依存をインストールする。

```sh
node --test .github/actions/cloud-app-build/run.test.mjs
```

実環境では、1 app で開始・成功・Lambda deploy を確認した後、キャンセルと別 run / rerun の OIDC 拒否を確認する。既定 runner は Kata のまま。戻す場合は app の runner を変更し、進行中 GHA build が終了するまで API の GHA 設定を維持する。

Node.js の build は `linux/amd64` / Lambda `x86_64` に固定し、ARM の deployment override を拒否する。Node version は Build の route snapshot に保存するため、GHA provider 設定を解除した後も再デプロイできる。

## cargo lambda（Rust）

`framework: cargo_lambda` の app は、`build.binary` と `build.arch`（`arm64` / `x86_64`、未指定は `arm64`）から artifact profile が決まる。Lambda は `bootstrap` / `provided.al2023` / その architecture で deploy され、矛盾する architecture の deployment override は拒否する。

```yaml
spec:
  deploymentTarget: lambda
  framework: cargo_lambda
  rootDirectory: apps/api
  build:
    runnerBackend: github_actions
    package: api
    binary: lambda-api
    arch: arm64
```

- `command` を省略すると、Tachyon が `package` / `binary` / `release`（未指定は `true`）/ `arch` から `cargo lambda build --package api --bin lambda-api --release --arm64` を組み立てる。`installCommand` を省略すると `rustup toolchain install && rustup target add <arch の target>` を使う。どちらも manifest に明示した値が最優先で、その次が Tachyon の既定値になる。Cloud App に以前保存された build / install command（CodeBuild 時代の `pip3 install cargo-lambda` など）は、manifest が `package` を宣言している限り使われない。
- 長いビルドでも keepalive の出力は要らない。GitHub Actions 経路に無出力 timeout はなく、job の `timeout-minutes` だけが効く。
- `SQLX_OFFLINE` のようなビルド時だけの環境変数は、command に埋め込まず repository の `.cargo/config.toml` の `[env]` に書く。

- `outputDirectory` は指定しない。成果物は repository root の `target/lambda/<binary>` に固定される。container の `CARGO_TARGET_DIR` は checkout root の `target` なので、`--lambda-dir` を付けない `cargo lambda build` の既定の出力先がこれに一致する。`--lambda-dir` や `--flatten` で出力先を変える場合も、`$CARGO_TARGET_DIR/lambda/<binary>/bootstrap` になるようにする。その中の `bootstrap` が ZIP の root になる。Action は `bootstrap` が通常ファイルの ELF で、profile の architecture 向けであることを upload 前に確認する。
- workflow は `rust-builder-image` に digest 固定の image（`name@sha256:...`）を渡す。image には `rustup`（proxy のみでよい）、`cargo-lambda`、`zig`、`protoc`、`bash` を PATH 上に置く。container の rootfs は read-only・非 root なので、`yum` / `pip` でのインストールはできない。toolchain は `CARGO_HOME=/tools/cargo` / `RUSTUP_HOME=/tools/rustup`（書き込み可能）に `installCommand` で入れる。`CARGO_TARGET_DIR` は `/workspace/target`。
- 標準の image は `quantum-box/tachyon-apps` の `apps/cloud-app-rust-builder/Dockerfile` を `.github/workflows/cloud-app-rust-builder-image.yml` が `ghcr.io/quantum-box/cloud-app-rust-builder` に公開する。tag は `sha-<commit SHA>` のみで、`latest` は作らない。`rust-builder-image` には run summary に出る `ghcr.io/quantum-box/cloud-app-rust-builder@sha256:<digest>` をそのまま渡す（tag 付きの参照は拒否される）。image に入っている tool と version（rustup / cargo-lambda / zig / protoc）は Dockerfile の `ARG` で固定し、配布物は sha256 で検証する。platform は `linux/amd64` のみ。
- Rust の version は app 側の `rust-toolchain.toml` で決まる。arm64 の build では `targets = ["aarch64-unknown-linux-gnu"]` を書いておくと、`rustup toolchain install` で target まで入る。
- container は runner の全 CPU とメモリの 75%（下限 4 GiB）、`/tmp` 4 GiB を使う。arm64 の成果物は amd64 の runner 上で zig による cross build で作る。
- 現時点では Cargo のキャッシュを保存しない。profile の `cache_scope`（production / preview の分離）は将来のキャッシュ導入のための予約で、Action は読み捨てる。

## Cloudflare Pages

`deploymentTarget: cloudflare_pages` の app は、Node.js の container で build し、`outputDirectory`（ディレクトリ）を ZIP にして返す。Cloudflare への deploy は Tachyon が Direct Upload API で行うので、runner に Cloudflare の credential は渡らない。

```yaml
spec:
  deploymentTarget: cloudflare_pages
  framework: next_js
  build:
    runnerBackend: github_actions
    installCommand: npm ci
    command: npm run pages:build
    outputDirectory: .vercel/output/static
    nodeVersion: "22"
```

- `nodeVersion` は Lambda と同じく 22 / 24。
- 出力の `_worker.js`（ファイルまたはディレクトリ）は Advanced mode の worker として deploy される。ディレクトリのときは `index.js` が main module で、配下の `*.js` / `*.mjs` を ES module としてそのまま upload する（wrangler の `--no-bundle` 相当）。`functions/` ディレクトリの Pages Functions は未対応。
- D1 の migration は build の前に Tachyon が適用する。D1 / R2 の binding と実行時の環境変数は、deploy の直前に Tachyon が Pages project の設定へ同期する。worker の binding を build の出力から決めることはない。
- `NEXT_PUBLIC_*` などの build 時の値は、Cloud App の環境変数（secret ではないもの）から渡る。secret として登録した値は build には渡らない。
- 上限は ZIP 100 MiB、展開後 256 MiB、20,000 ファイル、1 ファイル 25 MiB。symlink は辿らずに格納し、Tachyon が deploy 時に拒否する。

アップロードには署名対象の `status=pending` tag を必須とし、未確定の ZIP は S3 lifecycle で 1 日後から削除対象にする。成功 receipt を保存した ZIP だけ `status=complete` へ変更して保持する。キャンセルは GitHub API を呼ぶ前に変更不可の失敗 receipt を保存するため、遅れて届いた完了通知が成果物を保持することはない。GHA build では Tachyon の credit-consumption attempt を作成しない。

Node.js のビルドは Lambda と同じ Amazon Linux ベースの AWS SAM build image（`public.ecr.aws/sam/build-nodejs<major>.x`）を使用する。ZIP は展開サイズの確認に加えて、展開先を書き出さずに全データの解凍・CRC 検査を行う。
