ソースコードからPassShareを動かす手順と、自分のプログラムからPassShareに接続する方法を案内します。

## 開発用PCでWeb版を確認する

GitでPassShareを取得し、Node.js 22系、pnpm 10.11.0、Rustの安定版を用意します。pnpmはJavaScriptの依存ライブラリをインストールするコマンドです。最初に、ブラウザーを自動操作するテストで登録・ボックス操作・ログアウトが通るかを確認できます。リポジトリの一番上のフォルダーで実行してください。

```powershell
node scripts/local-web-e2e.mjs
```

スクリプトは依存ライブラリを入れ、テスト用サーバーを起動します。終了時に `Local Web E2E passed.` が表示されれば成功です。自分でブラウザーを開いて試す場合は、サーバーの起動順とポートを手順書で確認してください。[Web開発手順](https://github.com/AutoDevJapan/PassShare/blob/main/documents/runbooks/local-dev-web.md)

## デスクトップを開発用に起動する

上のツールに加え、Tauri v2のCLIと、お使いのOS向けのビルドツールを用意します。Tauriはデスクトップアプリのウィンドウを開くための仕組みです。起動前にアプリが使うJavaScriptライブラリを作る必要があります。手順書の順に依存ライブラリを入れてから、`apps/desktop` で `cargo tauri dev` を実行してください。PassShareのウィンドウが開き、パスワードボックスの作成・選択画面が表示されれば起動できています。[デスクトップ開発手順](https://github.com/AutoDevJapan/PassShare/blob/main/documents/runbooks/local-dev-desktop.md)

## 別のプログラムと連携する

Connect APIは、他のプログラムがPassShareのパスワードボックスや項目を操作するための入口です。Connect互換モードで接続する場合は、利用を許可されたAPIのURLと、アクセスを許可するConnectトークンを用意します。通常のConnect接続ではサーバーが項目の内容を扱います。暗号化したボックスと連携するときは、利用するクライアントの暗号化モードと対応範囲を確認してください。[Connect API仕様](https://github.com/AutoDevJapan/PassShare/blob/main/documents/spec/openapi/connect-api.yaml) · [CLIの暗号化モード](https://github.com/AutoDevJapan/PassShare/blob/main/documents/spec/encrypted-cli.md)

コマンドラインから接続する場合は、手順書に従って `op` をビルドし、`OP_CONNECT_HOST` にAPIサーバーのURLを設定します。トークンは自分の秘密管理ツールから `OP_CONNECT_TOKEN` として実行中のプロセスへ渡します。利用を許可された接続先で `op vault list` を実行し、アカウントが利用できるボックスの一覧が返ることを確かめます。コマンド名の `vault` はConnect互換APIの名称です。[op CLIの手順](https://github.com/AutoDevJapan/PassShare/blob/main/documents/runbooks/op-cli.md)

アプリに組み込む場合は、使う言語のSDKを選んでください。SDKは、APIを呼ぶためのライブラリです。[TypeScript](https://github.com/AutoDevJapan/PassShare/blob/main/packages/connect-js/README.md) · [Go](https://github.com/AutoDevJapan/PassShare/blob/main/packages/connect-go/README.md) · [Python](https://github.com/AutoDevJapan/PassShare/blob/main/packages/connect-python/README.md) · [Rust](https://github.com/AutoDevJapan/PassShare/blob/main/crates/passshare-connect/src/lib.rs)

## ソースコードと変更履歴

実装の仕様、開発コマンド、構成はリポジトリで確認できます。[設計と仕様](https://github.com/AutoDevJapan/PassShare/tree/main/documents/spec) · [リポジトリの開発ガイド](https://github.com/AutoDevJapan/PassShare/blob/main/AGENTS.md) · [更新履歴](https://github.com/AutoDevJapan/PassShare/blob/main/CHANGELOG.md)
