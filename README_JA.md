<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-light.svg">
    <img src="docs/assets/wordmark-light.svg" alt="MiniMax Code" width="760">
  </picture>
</p>

<h1 align="center">MiniMax Code</h1>
<p align="center">オープンソースのエージェンティック・コーディング・ハーネスとローカル・ランタイム — ターミナル TUI、ヘッドレス CLI、TypeScript と Python SDK、ACP サーバー、そして Bunny マルチ・ワークライン・コーディネーター。</p>
<p align="center">
  <a href="https://code.minimax.io/about"><strong>MCode をダウンロード</strong></a> ·
  <a href="#quick-start"><strong>CLI をインストール</strong></a> ·
  <a href="#technical-report">Technical Report</a> ·
  <a href="#core-capabilities">機能</a> ·
  <a href="#programmatic-surfaces-cli-sdks-and-acp">SDK と ACP</a> ·
  <a href="#bunny-coordinator-preview">Bunny（Preview）</a> ·
  <a href="docs/README.md">ドキュメント</a> ·
  <a href="CONTRIBUTING.md">貢献</a>
</p>
<p align="center"><a href="README.md">English</a> · <a href="README_ZH.md">简体中文</a> · <strong>日本語</strong></p>
<p align="center">
  <a href="https://code.minimax.io/about"><img src="docs/assets/download.svg" alt="MiniMax Code をダウンロード：macOS、Windows、CLI"></a>
  <a href="https://arxiv.org/abs/2612.13801"><img src="docs/assets/arxiv.svg" alt="arXiv: 2612.13801"></a>
  <img src="docs/assets/source-preview.svg" alt="ソースプレビュー">
  <img src="docs/assets/node.svg" alt="互換性：Node.js 22.19+、24.2+、25、26">
  <a href="LICENSE-STATUS.md"><img src="docs/assets/license.svg" alt="ファーストパーティ既定ライセンス：MIT"></a>
</p>

**MiniMax Code（`mcode`、v0.8.5）** はインタラクティブなターミナル・コーディング・エージェントとプロセス内エージェント・ランタイムを組み合わせる。MiniMax アカウント / Token Plan で使うか、OpenAI、Anthropic、Google Gemini プロトコルで自分の API キーを持っていけばよい — インタラクティブ・ターミナル、CI パイプライン、Node.js と Python アプリ、または Agent Client Protocol（ACP）エディタから。

| 柱 | このリポジトリに同梱されるもの |
| --- | --- |
| **Bunny コーディネーター（Preview）** | SQLite 作業状態レジャーとセグメント・コンパクト、並列 **Spaces**（`/space`）、委任 **Assignments**、成果物ブラウザ（`/library`）に裏付けられた長寿「AI Chief」メイン会話。 |
| **PTC とコンテキスト・エンジニアリング** | 既定オン QuickJS WebAssembly ツール・オーケストレーション（`run_code`）、セッション `store` / `load`、再利用スクリプト、作業コマンドと袋小路を保つキャッシュに優しい自動コンパクト。 |
| **マルチサーフェス・ランタイム** | インタラクティブ・ターミナル TUI（`mcode`）、ヘッドレス CI ランナー（`mcode exec` と `exec review`）、公式 [TypeScript](packages/code-sdk/README.md) と [Python](packages/code-sdk-python/README.md) SDK、[ACP](packages/code-acp/README.md) エディタサーバー。 |
| **オープンモデル、MCP とサンドボックス** | MiniMax Token Plan または 4 プロトコル BYOK（OpenAI、Anthropic、Gemini）、マルチモーダル・メディア予算化、リモート MCP OAuth + `tool_search`、Plugin V1 + Hooks、ヘッドレス Chrome `run_script`、OS サンドボックス化。 |

<p align="center"><a href="https://arxiv.org/abs/2612.13801">arXiv で Technical Report を読む →</a> · <a href="docs/architecture.md">ランタイム・アーキテクチャを探索 →</a> · <a href="packages/tui/CHANGELOG.md">0.8.5 の新着 →</a> · <a href="docs/demo.md">録画デモを見る →</a></p>

## Technical Report

**MiniMax Code: Harness Engineering for Agent Efficiency** — [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) · [arXiv PDF](https://arxiv.org/pdf/2612.13801) · [GitHub PDF](docs/MiniMax_Code_Technical_Report.pdf) · [简体中文 PDF](docs/MiniMax_Code_Technical_Report_ZH.pdf)

エージェント・ハーネスはしばしばモデルの薄いラッパーとして片付けられるが、同じ M4 チェックポイントを 230 タスクで八つの主要コーディング・ハーネスに走らせると、トップスコアは収束する一方タスク別トークン成本はほぼ三倍散ることを示す。エージェントがユーザーを消耗して計算を節約するなら請求は人間の注意力税へ移るだけなので、我々は非劣性品質ゲートの下で単位希少資源あたりの受理済み仕事というシステム全体効率を三つの人間中心層で定式化する：*トークン効率*（二次のコンテキスト再読を消す）、*注意力効率*（非対称モデル協調でマルチウィンドウ監視から開発者を解放する）、*レバレッジ効率*（実証済みワークフローを再利用可能なスキル、プラグイン、Mini Apps として束ねタスクを越えて複利させる）。三層すべてで構築された MiniMax Code はパレート前沿に立つ — Claude Code の前沿品質を **57% 少ないトークン**（タスクあたりトークン成本の半分未満）で匹配し、少ないトークンで高いスコアが出るハーネスはない — かつ MIT ライセンスでオープンソース。

![MiniMax Code のシステム全体効率：三層エージェント効率と八ハーネスのパレート前沿（230 タスク）](docs/assets/technical-report-overview.png)

## 中核機能

### エージェンティック・ハーネスと Programmatic Tool Calling（PTC）

- **既定オン QuickJS ツール・オーケストレーション（`run_code`）**：ターンごとにツール往復の代わりに、エージェントは埋め込み QuickJS WebAssembly ワーカーでサンドボックス化 JavaScript プログラムを書いて、並列 `read`、`grep`、`glob`、`web_fetch` をバッチし、大きな出力をローカルで絞り、コンパクトな構造化結果をモデル文脈へ返す。オプションのセッション局所 `store` / `load`（`beta.ptcStore`）と再利用スクリプト（`beta.ptcScripts`）はマルチステップ状態をプロンプト履歴から外す；直接ツール呼び出しは `--no-ptc`。
- **キャッシュに優しいコンテキスト・エンジニアリング**：トークン予算の自動コンパクト（`compactionTriggerAt`、専用 `compaction.model`、BYOK プロンプト・キャッシュ前方再接続）は長い軌跡を要約しつつコピー可能なコマンドと除外済み袋小路を保つ。`/context`、`/compact`、`/fork`、`/rewind` で履歴を見て作り直せる。
- **長寿ホライズン・ターンの回復力**：統一リトライ予算は `Retry-After` とレート制限リセットヘッダーを守り、中断ストリームを回復し、反復ループを検出し、推論中に出力予算を尽くしたターンを自動再試行する。

### マルチエージェント実行、側面質問と Bunny コーディネーター

- **サブエージェントと 24 時間バックグラウンド作業**：境界付き探索、実装、検証を組み込み（`explore`、`worker`、`verifier`）、カスタム、または Plugin 定義サブエージェントに委任。`timeout_ms` 最大 24 時間（`86400000` ms）のバックグラウンド・シェルコマンドを動かし `/tasks` で進捗を見る。
- **同時側面質問（`/btw`）**：長いターンがまだ走っている間に最後のコミット済みセッション境界から側面質問をする — インタラクティブ TUI（`/btw`）と ACP エディタ（`mcode/session/btw`）の両方で、メイン会話を中断も汚染もせず。
- **Plan、Review と自律ゴール・モード**：Plan Mode（`Shift+Tab` / `/plan`、全体表示は `Ctrl+O`）、`/review` または `mcode exec review` でローカル diff を監査、`/goal` トークン予算で境界付きマルチターン目標、アーキテクチャ・チェック用にオプションの第二モデル（`/advisor` / `--advisor`）。
- **Bunny コーディネーター（Preview）**：`packages/local-runtime-v2/src/service/bunny` のオープンソース マルチ・ワークライン AI Chief ランタイム — 永続 SQLite 作業状態レジャー、セグメント・コンパクト、**Spaces** ワークライン（`/space`）、委任 **Assignments**、成果物ブラウザ（`/library`）。

### オープンモデル生態系、マルチモーダル入力と拡張性

- **MiniMax アカウントまたは 4 プロトコル BYOK**：MiniMax アカウント（`cn` または `global`）でサインイン、または `anthropic-messages`、`openai-completions`、`openai-responses`、ネイティブ `google-generative-ai`（Gemini）を話すサードパーティと自己ホスト端点を接続 — マルチキーローテーション（`options.apiKeys`）とカスタム・リレーヘッダー付き。
- **マルチモーダルとメディア予算化**：サポートを宣言するモデルで画像、PDF、音声、動画を処理 — 統一 `requestMedia` エンコーディング上限と自動過大要求（HTTP 413）フォールバック回復、加えて `mcode-tools` メディアと管理コネクタ。
- **リモート MCP OAuth と段階的ツール開示**：`/mcp` または `mcode mcp login <name>` で OAuth 保護 MCP サーバーを認可（`--project` の `.mcp.json` サーバー、ローカル `--plugin` サーバー、SSH 上の `--no-browser` URL 戻しを含む）。64 を超える MCP ツールのカタログは `tool_search` でオンデマンドにスキーマを読む。
- **Plugin V1、Hooks と OS サンドボックス化**：公式 Marketplace またはローカル Plugin（[Plugin V1 仕様](docs/plugins/package-format-v1.md)、公開 JSON スキーマ、`pnpm check:plugin`）、同期ライフサイクル [Hooks](docs/hooks.md)、制御タブ・ヘッドレス Chrome 自動化（`run_script`）、回復可能なゴミ削除ガードレール、ネイティブ OS サンドボックス化（`third_party/sandbox-runtime`）で MCode を拡張。

アカウント機能、更新、フィードバック、境界付き診断も含まれる。管理サービスはネットワークとアカウント認可を要する；[機能とサービス境界](docs/tui-capabilities.md) を見よ。

## プログラム的サーフェス：CLI、SDK、ACP

すべてのサーフェスは同じローカル・ランタイムと永続セッションストア（既定 `~/.minimax`、または `--profile <name>` / `MINIMAX_PROFILE` で `~/.minimax-<name>`）を駆動する。

| サーフェス | エントリ | 最適 |
| --- | --- | --- |
| **インタラクティブ TUI** | `mcode [prompt]` | 日常のターミナル・コーディング、plan/diff レビュー、インタラクティブ権限、`/btw`、セッション管理。 |
| **ヘッドレス CLI** | `mcode exec [prompt]` | CI パイプライン、シェル自動化、構造化 `--output-schema` 実行、バッチ評価。 |
| **ヘッドレス差分レビュー** | `mcode exec review` | ステージ済み、ステージ前、未追跡ローカル変更の自動コードレビュー。 |
| **TypeScript SDK** | [@minimax-ai/code-sdk](packages/code-sdk/README.md) | ランタイム依存ゼロで Node.js サービス、CI ボット、オーケストレータに `mcode` を埋め込む。 |
| **Python SDK** | [minimax-code-sdk](packages/code-sdk-python/README.md) | Python 3.10+ からマルチターン非同期（`MCode`）またはブロック（`SyncMCode`）。 |
| **ACP サーバー** | `mcode acp` / [@minimax-ai/code-acp](packages/code-acp/README.md) | Agent Client Protocol 対応エディタとクライアント（Zed、JetBrains、Neovim など）。 |

## クイックスタート

### 1. MCode をインストール

> デスクトップアプリを探している？ **[macOS または Windows 用 MiniMax Code をダウンロード →](https://code.minimax.io/about)**（[デスクトップアプリとサポート](#desktop-app-and-support)）。

プラットフォームの公式インストーラを使う。最新 CLI をインストールし、必要なら互換 Node.js ランタイムを準備し、`sudo` や管理者権限を要しない。Alpine / musl Linux はワンコマンド・インストーラ未対応。

**macOS / Linux / WSL**

```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

**Windows（PowerShell）**

```powershell
irm https://filecdn.minimax.chat/public/install.ps1 | iex
```

スクリプトは macOS / Linux / WSL で `~/.minimax-code` へ、Windows で `%USERPROFILE%\.minimax-code` へインストールする。ランチャーは POSIX で `bin/mcode` と `bin/mcode-tools`、Windows で `mcode.cmd` / `mcode.ps1` と `mcode-tools.cmd` / `mcode-tools.ps1`。別の場所を選ぶにはインストール前に `MCODE_INSTALL_DIR`。CLI 削除は [アンインストール](#uninstall)。

**npm** — **Node.js 22.19+（22.x）、24.2+（24.x）、25、または 26** ですでにあるなら：

```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

npm コマンドは公開レジストリを使い、オプションの SQLite 依存を含め、パッケージと SQLite のインストール・スクリプトを許可する。バージョンピニングと Node.js 互換は [インストールガイド](docs/installation.md)。

ターミナルを開き直して検証：

```bash
mcode --version
mcode --help
```

公式の[クイックスタート](https://agent.minimax.io/docs/cli/quick-start)、[機能](https://agent.minimax.io/docs/cli/features)、[トラブルシューティング](https://agent.minimax.io/docs/cli/faq)を見よ。

### 2. サインインまたは自分の API キー

中国本土アカウント：

```bash
mcode login
```

グローバルアカウント：

```bash
mcode login --region global
```

ブラウザでサインインを完了し、`mcode` を開いて `/status` でアカウント、`/provider` で資格情報、`/model` でモデルや思考強度を切替える。`mcode logout` でサインアウト。

Token Plan は利用可能なクレジットのあるアカウントを要する。このリポジトリのビルドと公開 npm CLI `@minimax-ai/code@0.8.5` は既定でユーザーデータに `~/.minimax`（`--profile <profile>` または `MINIMAX_PROFILE` 選択時は `~/.minimax-<profile>`）。`MINIMAX_DATA_DIR` または `MAVIS_DATA_DIR` でデータディレクトリを上書可。インストーラの `~/.minimax-code` はユーザーデータと別。設定とセッションの位置づけや削除前に [アカウントとデータ](docs/installation.md#accounts-and-data)。

### 3. プロジェクトで作業

任意のリポジトリを開きインタラクティブ TUI を起動、または初期タスクを直接渡す：

```bash
cd /path/to/your/project
mcode "Find a failing test, fix the implementation, and run the relevant tests."
```

`mcode init .` でコードベースを分析し `AGENTS.md` にプロジェクト指導を生成。後で `mcode --continue`（最新ワークスペース・セッション）または `mcode --session`（インタラクティブ・ピッカー）で再開。

| 動作 | ショートカット / コマンド |
| --- | --- |
| メッセージを送るか進行ターンを操る | `Enter`（または `/steer <message>`） |
| ターン実行中にフォローをキュー | `Alt+Enter` |
| 中断せず同時側面質問 | `/btw <question>` |
| ワークスペースファイルやディレクトリを参照 | `@` |
| Plan Mode 切替 / 全体計画表示 | `Shift+Tab`（Plan Review では `Ctrl+O`） |
| 権限モード切替（`ask`、`auto`、`full`） | `Alt+M`（または `/permission`） |
| ローカル git 変更レビュー / Goal や Tasks 管理 | `/review` · `/goal` · `/tasks` |
| コンテキスト閲覧、コンパクト、フォーク、巻き戻し | `/context` · `/compact` · `/fork` · `/rewind` |
| モデル、MCP サーバー、プラグイン、設定の管理 | `/model` · `/mcp` · `/plugins` · `/settings` |
| 実行中タスクの中断またはパネルを閉じる | `Esc` |

## Bunny コーディネーター（Preview）

バージョン `0.8.5` は **Bunny**、MiniMax Code の長寿ホライズン・コーディネーター・エージェント（「AI Chief」）を `packages/local-runtime-v2/src/service/bunny` と `packages/tui/src/tui/features/bunny` でオープンソースにする。孤立チャット席に文脈を散らす代わりに、Bunny は次の裏付けられた一つの連続メイン会話を保つ：

- **作業状態レジャーとセグメント・コンパクト**：専用 SQLite ストア（`bunny-store`）にスペース、アクティブ目標、タスク状態を永続化し、古い会話セグメントをその場でコンパクト。
- **Spaces と委任 Assignments**：並列ワークストリームを Spaces に整理、長寿実装タスクをバックグラウンドで派遣、読み取り専用ヘルパー・サブエージェント（`explore` と `verifier`）で成果を検証。
- **専用 TUI ワークフロー**：`/space [query | clear]` でアクティブ・ワークラインを切替や消去、`/library` で納品ファイルを見て生成タスク・セッションへ跳ぶ、`/tasks` で実行中タスク、`/new-bunny [message]` でその場で新しい会話セグメント。

## アーキテクチャとソース・ビルド

`TUI / exec / ACP → CliService → Local Applications → Session / Turn / Bunny / Agent Services → Pi / Model Providers / Sandboxed Tools`

### ソースからビルド

MCode 開発やこのチェックアウトの直接実行には Git、**Node.js 22.19+（22.x）、24.2+（24.x）、25、または 26**、**pnpm 9.12.0** をインストール。Windows ではチェックアウトをクラウド同期フォルダ外のローカル NTFS ボリュームに保つ；下のプリフライト・スクリプトが pnpm がワークスペース・リンクを作る前にボリュームを検査。

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node scripts/check-windows-source-location.mjs
pnpm install --frozen-lockfile
pnpm build
pnpm mcode
```

最初のビルドは公開 npm 依存と整合検査済み `mcode-tools` バンドルのためインターネットを要する。pnpm セットアップ、システム依存、更新は [ソース・インストールガイド](docs/installation.md)。ビルド済み CLI を別プロジェクトで動かす：

```bash
node /absolute/path/to/minimax-code/dist/cli.js
```

このリポジトリは **MiniMax Code 0.8.5**（`package.json` と `packages/tui/package.json`）を追う。公開 npm パッケージのインストールとソースからのビルドは別経路；同じバージョン文字列は同一ビルド出典を証明しない。[ソース状態とエビデンス基線](docs/open-source-status.md#version-and-evidence-baseline)と[アーキテクチャ境界](docs/architecture.md)を見よ。

## アンインストール

実行中 MCode セッション（エディタ ACP 統合を含む）を閉じてからアンインストール。まず `command -v mcode`（macOS / Linux / WSL）または `Get-Command mcode -All`（PowerShell）でアクティブ・バイナリを特定し、下の該当方法を実行。現在の公式インストール・スクリプトは**アンインストール・フラグを持たない**。

## ドキュメントと貢献

- **ガイド**：[インストールと更新](docs/installation.md) · [例](docs/examples.md) · [TUI 変更履歴](packages/tui/CHANGELOG.md) · [TUI ステータス行](packages/tui/docs/status-line-config.md)
- **拡張**：[Plugin の執筆](docs/plugins/README.md) · [Plugin V1 パッケージ形式](docs/plugins/package-format-v1.md) · [Hook メッセージ](docs/hooks.md)
- **SDK と ACP**：[TypeScript SDK](packages/code-sdk/README.md) · [Python SDK](packages/code-sdk-python/README.md) · [ACP ランチャー](packages/code-acp/README.md)
- **プロジェクトとガバナンス**：[Technical Report（arXiv）](https://arxiv.org/abs/2612.13801)（[PDF](docs/MiniMax_Code_Technical_Report.pdf)） · [全ドキュメント](docs/README.md) · [アーキテクチャ](docs/architecture.md) · [機能とプライバシー境界](docs/tui-capabilities.md) · [貢献者ガイド](CONTRIBUTING.md) · [セキュリティ方針](SECURITY.md)

英語が主ドキュメント言語。[簡体字中国語 README](README_ZH.md)はこのページを鏡写しにする。

現在、コードとドキュメントの pull request はリポジトリ・コラボレーターからのみ受け取る。コラボレーターでなくアイデアや提案があるなら [issue を開け](https://github.com/MiniMax-AI/minimax-code/issues/new/choose)。レポートからシークレット、アカウント詳細、私的プロジェクト内容を除け。

## ライセンス

ファーストパーティ・コードは既定 [MIT](LICENSE)。既存のファイルとパッケージ・ライセンスはそのまま。依存、アセット、`mcode-tools` の [サードパーティ通知](THIRD_PARTY_NOTICES.md)と[ライセンス状態](LICENSE-STATUS.md)を見よ。