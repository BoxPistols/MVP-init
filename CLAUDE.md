# CLAUDE.md

このファイルはこのリポジトリでコードを操作する際のガイダンスを Claude Code に提供します。

## プロジェクト概要

これは `create-next-app` でブートストラップされた **Next.js 16** プロジェクトです。以下を使用しています：

- **React 19.2.0** - UIライブラリ
- **Next.js 16.0.1** - 本番環境向けReactフレームワーク
- **TypeScript** - 型安全な開発
- **Tailwind CSS 4** - ユーティリティファーストのCSSフレームワーク
- **ESLint 9** - Next.jsルール付きのコード品質チェック

## よく使うコマンド

### 開発サーバー起動


```bash
npm run dev
```

`http://localhost:3000` で開発サーバーを起動し、ホットリロードを有効にします。

### ビルド

```bash
npm run build
```

`.next` ディレクトリに最適化された本番ビルドを作成します。

### 本番環境起動

```bash
npm start
```

本番環境サーバーを実行します（事前に `npm run build` を実行する必要があります）。

### リント

```bash
npm run lint
```

ESLintでコード品質をチェックします。Next.jsのコアウェブバイタルとTypeScript設定を使用します。

## プロジェクト構成

### App Routerアーキテクチャ

このプロジェクトはNext.js App Router（最新のアプローチ）を使用しています。ディレクトリ構造は次の通りです：

```
app/
├── layout.tsx      # ルートレイアウト - すべてのページをラップ、メタデータ定義
├── page.tsx        # ホームページコンポーネント
└── globals.css     # グローバルスタイル（Tailwindインポートとカスタム変数）
```

### 主要ファイル

- **[app/layout.tsx](app/layout.tsx)** - HTML構造、メタデータを定義し、Geistフォントをロード
- **[app/page.tsx](app/page.tsx)** - デフォルトテンプレートコンテンツ付きのホームページコンポーネント
- **[app/globals.css](app/globals.css)** - Tailwind CSS 4を使用したグローバルスタイルと背景・テキストカラーのカスタム変数
- **[tsconfig.json](tsconfig.json)** - TypeScript設定、パスエイリアス `@/*` でルートにマップ
- **[next.config.ts](next.config.ts)** - Next.js設定（現在は最小限）
- **[eslint.config.mjs](eslint.config.mjs)** - フラットコンフィグ形式のESLint設定とNext.jsプリセット

## スタイリング

- **Tailwind CSS 4** は PostCSS と一緒に設定されています
- **グローバルスタイル** は `app/globals.css` で背景色とテキスト色のCSS変数を定義
- **ダークモード** は `prefers-color-scheme` メディアクエリで対応
- **フォント** - Geist SansとGeist Monoは `next/font/google` からロード

## TypeScript設定

- **ターゲット**: ES2017
- **ストリクトモード**: 型安全性のため有効
- **モジュール解決**: Bundler
- **パスエイリアス**: `@/*` はクリーンなインポートのためルートディレクトリに解決

## 開発上の注意事項

- プロジェクトは最小限の状態で、機能開発の準備が整っています
- Next.jsのベストプラクティスに従ってください：デフォルトではServer Componentsを使用し、クライアント側の機能が必要な場合にのみ `"use client"` を追加してください
- すべてのTypeScriptファイルには適切な型アノテーションが必要です
- ルートからのクリーンなインポートのために `@/` インポートエイリアスを使用してください
- Tailwind CSSクラスがコンポーネントをスタイルする主要な方法です
- ESLintは一般的な問題を検出し、コード品質を維持するよう設定されています

## MCP と Serena

このプロジェクトは Model Context Protocol (MCP) を通じて Serena IDE サーバーを統合しています。詳細な設定手順、トラブルシューティング、ベストプラクティスについては、[docs/MCP_SETUP.md](docs/MCP_SETUP.md) を参照してください。
