<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg">
    <img alt="null-variable: a value that can become anything" src="https://raw.githubusercontent.com/null-variable/.github/main/profile/banner-light.svg" width="100%">
  </picture>

  <h3>私たちは、どんな値にもなれる <code>null-variable</code> です。</h3>

  <p>
    <a href="https://github.com/null-variable">English</a> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.ko.md">한국어</a> ·
    <a href="https://github.com/null-variable/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
    <b>日本語</b>
  </p>
</div>

---

## 私たちについて

`null` で宣言された変数には、まだ型も値もありません。だからこそ、何にでもなれます。
null-variable も同じです。ひとつの分野や技術スタックに縛られず、課題を選び、それに合ったツールを選んで、自分たちが本番環境で使いたいと思えるオープンソースソフトウェアを作ります。

**私たちの作り方**

- **正しさが最優先**：最適化の前に、テスト、golden ファイル、fuzzing で動作を固定します。
- **巧妙さより明示性**：読みやすく素直なコードと、ドキュメント化されたコンポーネント間の契約を重視します。
- **原則オープン**：コード、設計ドキュメント、議論は OSI 承認ライセンスのもとで公開します。

## プロジェクト

| プロジェクト | 概要 | リポジトリ | 状態 |
|---|---|---|---|
| **[Proxelo](#proxelo)** | API と Web UI で管理する Web サーバー、リバースプロキシ、ロードバランサー | [`proxelo`](https://github.com/null-variable/proxelo) · [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) · [`proxelo-api`](https://github.com/null-variable/proxelo-api) | 開発初期 |
| **[Gridly](#gridly)** | スキーマの閲覧とクエリ作成を手軽にするデスクトップ DB マネージャー | [`gridly`](https://github.com/null-variable/gridly) | v0.1 |
| **[React2AP](#react2ap)** | React の UI でオーディオプラグイン（VST3、AU、CLAP）を作るツール | [`React2AP`](https://github.com/null-variable/React2AP) · [`React2AP-core`](https://github.com/null-variable/React2AP-core) | 開発初期 |
| **[null-term](#null-term)** | エージェントワークスペースと MCP を内蔵した GPU ネイティブのターミナル | [`null-term`](https://github.com/null-variable/null-term) | 開発初期 |
| **[docs-binder](#docs-binder)** | docx、hwp、xlsx、pptx、pdf、Markdown を扱う MCP 内蔵のドキュメントアプリ | [`docs-binder`](https://github.com/null-variable/docs-binder) | 開発初期 |

今後も新しいプロジェクトを準備しています。この Organization を Watch するか、[すべてのリポジトリ](https://github.com/orgs/null-variable/repositories)をご覧ください。

### Proxelo

nginx のルーティングの意味をそのまま引き継ぎ、設定ファイルの代わりに API を使い、変更は適用前にシミュレーションで検証します。

| リポジトリ | 言語 | 役割 | CI |
|---|---|---|---|
| [`proxelo`](https://github.com/null-variable/proxelo) | Go | コントロールプレーン：REST API、Web UI、SQLite、ACME、スナップショットコンパイラ | [![ci](https://github.com/null-variable/proxelo/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo/actions/workflows/ci.yml) |
| [`proxelo-proxy`](https://github.com/null-variable/proxelo-proxy) | Rust | データプレーン：有効なスナップショットで HTTP/1.1、HTTP/2、TLS、プロキシを処理 | [![ci](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-proxy/actions/workflows/ci.yml) |
| [`proxelo-api`](https://github.com/null-variable/proxelo-api) | Protobuf | 両プロセスが共有するスナップショットと配信のプロトコル | [![ci](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/proxelo-api/actions/workflows/ci.yml) |

<details>
<summary>主な機能</summary>

- **nginx のセマンティクス、設定ファイル不要**：サイトとルートは nginx の `server_name` と `location` の順序に従い、`rewrite`、`try_files`、`error_page`、`log_format` に対応します。
- **リロードではなくリビジョン**：すべての変更はリビジョンにコンパイルされ、プロキシエンジンで dry-load できた場合のみ保存されます。`POST /api/v1/simulate` で、適用前にリクエストの行き先を確認できます。
- **止まらない配信**：コントロールプレーンが停止しても、プロキシは last-known-good スナップショットでトラフィックを処理し続けます。
- **アロケーションのないリクエスト経路**：データプレーンは `unsafe` を使わず、ウォーム接続ではリクエストごとのアロケーションがゼロであることをテストで保証し、コーデックは fuzzing しています。
- **運用機能を内蔵**：ACME による自動発行・更新（HTTP-01、TLS-ALPN-01）、round robin・least_conn・パッシブヘルスチェック、CEL によるルート条件、Prometheus メトリクス。

</details>

### Gridly

Tauri 2（Rust）と React で作ったデスクトップ DB マネージャーです。最初に対応する DB は PostgreSQL で、DB ごとの違いは `Driver` トレイトの中に閉じ込めているため、新しいドライバーを追加しても画面側のコードは変わりません。

| リポジトリ | 言語 | 役割 |
|---|---|---|
| [`gridly`](https://github.com/null-variable/gridly) | Rust · TypeScript | デスクトップアプリ：`gridly-core` ドライバークレートと React フロントエンド |

- **スキーマツリー**：データベース、スキーマ、テーブル、ビュー、マテリアライズドビュー、関数、シーケンスから、カラム、インデックス、制約まで。
- **SQL エディタ**：CodeMirror による PostgreSQL の構文ハイライトと補完、全体または選択範囲のみの実行、複数文スクリプトとサーバー通知の表示。
- **大きな結果も軽快に**：サーバー側カーソルでスクロールに合わせて 100 行ずつ取得し、実行中のクエリをキャンセルしても接続を再利用します。
- **わかりやすいエラー**：SQLSTATE、詳細、ヒントを表示し、エラー位置をエディタ上に下線で示します。
- **安全な認証情報**：パスワードは OS のキーリングにのみ保存し、クエリ履歴はローカルの SQLite に保存します。

### React2AP

React2AP（React To AudioPlugin）は、オーディオプラグインの UI を React で書き、VST3、Audio Unit、CLAP として配布できるようにします。

| リポジトリ | 言語 | 役割 | CI |
|---|---|---|---|
| [`React2AP`](https://github.com/null-variable/React2AP) | TypeScript | JS SDK（`@react2ap/sdk`）、CLI、テンプレート | [![ci](https://github.com/null-variable/React2AP/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP/actions/workflows/ci.yml) |
| [`React2AP-core`](https://github.com/null-variable/React2AP-core) | C++ | エンジン：プラグインフォーマット、コア DSP ブロック、WebView ブリッジ | [![ci](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/React2AP-core/actions/workflows/ci.yml) |

### null-term

[GPUI](https://www.gpui.rs)（Rust）で作る、GPU ネイティブで AI 対応のターミナルです。

| リポジトリ | 言語 | 役割 | CI |
|---|---|---|---|
| [`null-term`](https://github.com/null-variable/null-term) | Rust | デスクトップアプリ：ターミナル、エージェントワークスペース、MCP サーバー | [![ci](https://github.com/null-variable/null-term/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/null-term/actions/workflows/ci.yml) |

- **高速で軽量**：WebView や Electron を使わず、GPU に直接描画します。
- **エージェントワークスペース**：CLI エージェント（Claude Code、Codex、Gemini など）をペインで実行し、状態を追跡して、対応が必要なときに通知します。
- **MCP サーバー内蔵**：エージェントは権限ポリシーの範囲でペインを読み取り、コマンドを実行できます。
- **リモートとファイル**：SSH・Teleport ホストと SFTP・FTP/FTPS ファイルパネルをひとつのアプリで使えます。

### docs-binder

[GPUI](https://www.gpui.rs)（Rust）で作る、高速なクロスプラットフォームのドキュメントアプリです。

| リポジトリ | 言語 | 役割 | CI |
|---|---|---|---|
| [`docs-binder`](https://github.com/null-variable/docs-binder) | Rust | デスクトップアプリ：ドキュメント編集、フォーマットコーデック、MCP サーバー | [![ci](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml/badge.svg)](https://github.com/null-variable/docs-binder/actions/workflows/ci.yml) |

- **オフィス文書をひとつのアプリで**：macOS、Windows、Linux で docx、hwp、hwpx、xlsx、xls、csv、pptx、ppt、pdf、Markdown を扱えます。
- **元のファイルを保つ保存**：変更した部分だけを保存するので、それ以外は元のファイルのまま残ります。
- **MCP で AI と連携**：MCP クライアントが開いている文書を読み取り、検索し、編集できます。AI による変更はすべて、適用するか無視するかを選べる提案です。
- **保護された文書**：オプションのセルフホストサーバーで、特定の文書を組織内でのみ開けるようにできます。

## コントリビュート

- バグや提案は各リポジトリの Issues で受け付けています。始める前に [CONTRIBUTING](https://github.com/null-variable/.github/blob/main/CONTRIBUTING.ja.md) をお読みください。
- セキュリティ上の脆弱性は公開 issue ではなく、[SECURITY](https://github.com/null-variable/.github/blob/main/SECURITY.ja.md) の手順で非公開に報告してください。
- Issue と PR は English、한국어、中文、日本語 のいずれでも歓迎します。

<div align="center">
  <sub>Owner · <a href="https://github.com/th-release">cth.release</a></sub>
</div>
