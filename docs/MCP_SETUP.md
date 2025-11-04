# MCP と Serena セットアップガイド

## 概要

このガイドでは、このプロジェクトにおけるModel Context Protocol (MCP) の統合と Serena MCP サーバーの設定について説明します。

## Model Context Protocol (MCP)

MCP は、Claude が外部ツールやサービスと構造化されたインターフェースを通じて対話できる標準化されたプロトコルです。これにより以下のことが可能になります：

- 専門ツールやサービスの統合
- Claude と外部システム間の標準化された通信
- ツール設定のバージョン管理
- 異なる MCP サーバー間の簡単な切り替え

### 主要な概念

**MCP サーバー**: MCP プロトコルを実装し、Claude にツールを提供する実行可能ファイル。

**MCP 設定**: `.claude.json` (ユーザー範囲) または `.mcp.json` (プロジェクト範囲) で定義され、MCP サーバーが Claude Code にどのように接続するかを指定します。

**ツールトランスポート**: Claude が MCP サーバーと通信する方法：

- `stdio`: 直接プロセス通信 (標準入力/出力)
- `sse`: HTTP 経由の Server-Sent Events

## Serena MCP サーバー

Serena は、IDE 対応の MCP サーバーで、コンテキスト対応のコード支援と分析機能を提供します。

### Serena の機能

- コードベース構造のセマンティック分析
- インテリジェントなコード提案の提供
- セッション間でのプロジェクトコンテキストの維持
- Claude を通じた IDE ライクな機能の提供

Serena は MCP ツール (`find_symbol`、`find_referencing_symbols`、`insert_after_symbol` など) を提供します。Claude がこれらを自動的に適切に使用するため、ユーザーが明示的にスラッシュコマンドを実行する必要はありません。

### 設定場所

**ユーザーレベル** (`~/.claude.json`)：

- すべてのプロジェクトで利用可能
- グローバルな MCP サーバー定義を含む

**プロジェクトレベル** (`.mcp.json`)：

- バージョン管理にコミットされる
- チームメンバー間で共有される
- プロジェクト固有の MCP サーバー

## 現在の設定

このプロジェクトでは、`/Users/ai/dev/MCP/mcp-app` 範囲の `~/.claude.json` で Serena が設定されています：

```json
"mcpServers": {
  "serena": {
    "type": "stdio",
    "command": "uvx",
    "args": [
      "--from",
      "git+https://github.com/oraios/serena",
      "serena",
      "start-mcp-server",
      "--context",
      "ide-assistant",
      "--project",
      "/Users/ai/dev/MCP/mcp-app"
    ],
    "env": {}
  }
}
```

### 設定の詳細

| フィールド | 目的 |
|-------|---------|
| `type: "stdio"` | 直接プロセス通信 |
| `command: "uvx"` | Python パッケージランナー |
| `--from git+https://...` | Serena のソースリポジトリ |
| `--context ide-assistant` | IDE コンテキスト用の動作モード |
| `--project <path>` | **必須** - プロジェクトディレクトリのパス |

## トラブルシューティング

### エラー: "Option '--project' requires an argument"

**原因**: MCP 設定で `--project` 引数が不完全でした。

**解決策**: `.claude.json` で `--project` 引数の後に有効なプロジェクトパスが続くことを確認してください：

```json
"--context",
"ide-assistant",
"--project",
"/Users/ai/dev/MCP/mcp-app"  // <- パスが存在する必要があります
```

### MCP サーバーステータスの確認

すべての MCP サーバーを確認するには以下を実行してください：

```bash
claude mcp list
```

期待される出力にはサーバー名と接続ステータスが表示されます：

- ✔ connected: サーバーがアクティブ
- ✘ failed: サーバーの初期化に失敗

### デバッグログの表示

MCP サーバーログはキャッシュディレクトリに保存されます：

```bash
ls -la ~/Library/Caches/claude-cli-nodejs/-Users-ai-dev-MCP-mcp-app/mcp-logs-serena/
```

最新のログファイルには起動メッセージとエラーメッセージが含まれます。

### 一般的な問題

| 問題 | 確認事項 |
|-------|-------|
| サーバーの起動失敗 | Python と uvx がインストールされていることを確認: `which uvx` |
| 接続タイムアウト | ネットワーク接続とファイアウォール設定を確認 |
| プロジェクトパスエラー | `--project` 引数のパスが実際のディレクトリと一致することを確認 |
| 権限拒否 | プロジェクトディレクトリの権限を確認: `ls -ld /path/to/project` |

## MCP サーバーの追加または変更

### CLI の使用

```bash
claude mcp add
```

インタラクティブウィザードが以下の手順をガイドします：

1. サーバー名の選択
2. 接続タイプの選択 (stdio/sse)
3. コマンドと引数の設定
4. 範囲の選択 (user/local/project)

### .claude.json での手動設定

適切なプロジェクト範囲セクションの `mcpServers` で `~/.claude.json` を編集します。

新しいサーバーを追加する例：

```json
"/Users/ai/dev/MCP/mcp-app": {
  "mcpServers": {
    "new-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["server-package@latest"],
      "env": {}
    }
  }
}
```

## ヒントと注意事項

### 未使用 MCP サーバーの無効化

MCP サーバーは強力な機能を提供しますが、Claude Code のコンテキストウィンドウ (会話容量) を消費する可能性があります。アクティブに使用していない MCP サーバーは無効化することを推奨します。

**無効化する理由？**

- 実際の会話のためのコンテキストを保存
- 起動時間を短縮
- パフォーマンスを向上

**@-メンションによるクイックトグル：**

Claude Code で `@` と入力すると、設定されたすべての MCP サーバーが表示されます：

```
@
✓ [mcp] serena         enabled (⏎ to toggle)
✓ [mcp] playwright     enabled (⏎ to toggle)
```

Enter キーを押してサーバーをトグルするか、矢印キーで別のサーバーを選択します：

```
✓ [mcp] serena         enabled (⏎ to toggle)
○ [mcp] playwright     disabled (⏎ to toggle)
```

**ステータスの確認：**

```bash
claude mcp
```

出力には有効/無効ステータスが表示されます：

```
│ Manage MCP servers
│ ❯ 1. serena             ✔ connected · Enter to view details
│   2. playwright         ◯ disabled · Enter to view details
```

### Serena の使用方法

Serena は Claude Code v1.0.52 以降で自動的に統合されます。特にスラッシュコマンド（例：`/mcp__serena__initial_instructions`）は存在しません。

**動作方法：**

1. Claude Code を起動
2. 自然言語でコード作業を依頼（例："このファイルで foo シンボルへのすべての参照を見つけて"）
3. Claude が必要に応じて自動的に Serena ツールを使用

Claude がセマンティックなコード検索や編集を必要とする場合、内部で Serena のツールを活用します。

**主なツール：**

| ツール | 用途 |
|-------|------|
| `find_symbol` | 関数、クラス、変数などのシンボルをセマンティック検索 |
| `find_referencing_symbols` | 指定シンボルを参照しているコードを発見 |
| `insert_after_symbol` | シンボルの位置を基準にコードを挿入 |

grep のようなテキスト検索ではなく、言語サーバー (LSP) を活用して構文・セマンティック的に正確なシンボル操作を行うため、大規模プロジェクトでも効率的です。

### Serena のインストール

**前提条件：**

まず `uv` パッケージマネージャーをインストールしてください。

macOS の場合：

```bash
brew install uv
```

Windows の場合：

```bash
pip install uv
```

**Serena のインストール：**

プロジェクトディレクトリ内で以下を実行してください：

```bash
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide-assistant --project $(pwd)
```

Windows PowerShell の場合、`$(pwd)` をフルプロジェクトパスに置き換えてください：

```powershell
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide-assistant --project "C:\path\to\project"
```

## ベストプラクティス

1. **パス引数**: `--project` などの引数には常に絶対パスを提供してください
2. **バージョン管理**: パッケージ参照では `@latest` または特定のバージョンを使用してください
3. **環境変数**: 機密データはコマンド引数ではなく `env` オブジェクト経由で渡してください
4. **コンテキスト管理**: 会話コンテキストを保存するため、使用していない MCP サーバーを無効化してください
5. **テスト**: 設定変更後、`claude mcp list` を実行して検証してください
6. **ドキュメント**: 新しい MCP サーバーを追加する際はチームドキュメントを更新してください

## 専門用語集

### MCP 関連

**Model Context Protocol (MCP)**
Claude が外部ツールやサービスと通信するための標準化されたプロトコル。ツールの統合を簡潔に行える。

**MCP サーバー**
MCP プロトコルを実装して Claude にツールを提供するプログラム。stdio または HTTP (SSE) で通信。

**stdio (Standard Input/Output)**
プロセス間の直接通信方式。コマンドライン引数で起動し、入出力ストリーム経由で MCP サーバーと通信。

**SSE (Server-Sent Events)**
HTTP ベースの単方向通信。サーバーからクライアントへリアルタイムデータを送信。

### コード分析関連

**シンボル (Symbol)**
プログラムコード内で名前を持つ識別可能な要素。関数、クラス、変数、メソッド、インターフェースなどを指す。

例：
- 関数シンボル: `calculateTotal`
- クラスシンボル: `UserService`
- 変数シンボル: `MAX_RETRIES`

**セマンティック分析**
コードの構文だけでなく、意味を理解して分析すること。単なるテキスト検索ではなく、プログラムロジックの構造を把握する。

**言語サーバー (LSP - Language Server Protocol)**
IDE やエディタに高度なコード分析機能を提供する標準化されたプロトコル。シンボル検索、補完、リファクタリングなどが可能。

**シンボル検索 vs テキスト検索**

| 方法 | 対象 | 精度 | 例 |
|-----|-----|------|-----|
| grep (テキスト検索) | 文字列パターン | 低 | "total" → "total", "totality", "portal" など |
| find_symbol (シンボル検索) | 定義されたシンボル | 高 | "calculateTotal" → 関数定義のみ |

### Serena 関連

**Serena**
IDE 対応の MCP サーバー。言語サーバーを活用してコードベース内のシンボルを効率的に検索・操作。

**find_symbol**
Serena のツール。プロジェクト内で関数、クラス、変数などのシンボルを名前から検索。

**find_referencing_symbols**
Serena のツール。指定されたシンボルを参照（使用）しているコード箇所をすべて検出。

**insert_after_symbol**
Serena のツール。シンボルの位置を基準にコードを挿入。正確な位置指定が可能。

### Claude Code 関連

**コンテキストウィンドウ**
Claude Code で 1 回の会話に使用できるトークン容量。MCP サーバーが接続されていると、その定義情報などでコンテキストを消費する。

**トグル**
ON/OFF の状態を切り替えること。`@` メンション時に Enter キーを押すと MCP サーバーのトグルができる。

**スラッシュコマンド**
`/` で始まる Claude Code の特別なコマンド。ユーザーが明示的に実行する（例：`/mcp list`）。

Serena は MCP ツール (find_symbol など) を提供するが、スラッシュコマンドは提供しない。

## 参考資料

- Claude Code ドキュメント: <https://docs.claude.com>
- MCP 仕様: <https://modelcontextprotocol.io>
- Serena リポジトリ: <https://github.com/oraios/serena>
- Language Server Protocol: <https://microsoft.github.io/language-server-protocol/>
