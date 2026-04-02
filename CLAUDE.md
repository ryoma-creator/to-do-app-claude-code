# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## コマンド

```bash
npm run dev    # 開発サーバー起動（localhost:3000）
npm run build  # プロダクションビルド
npm run lint   # ESLint 実行
```

実装後は必ず `npm run build` でビルドが通ることを確認する。

## スタック

- **Next.js 16** (App Router)
- **TypeScript**（strict モード）
- **Tailwind CSS v4**
- **shadcn/ui**（未インストールの場合は `npx shadcn@latest init` で追加）
- **Supabase**（認証・データベース）

## アーキテクチャ

App Router を使用。現在のディレクトリ構成：

```
app/           # ページ・レイアウト（Next.js App Router）
components/    # 再利用可能な UI コンポーネント
hooks/         # カスタムフック
lib/           # ユーティリティ・Supabase クライアント等
types/         # 型定義
```

※ `src/` ディレクトリは使用しない。`app/` はプロジェクトルート直下に置く。

## コードルール

- `any` 禁止（TypeScript strict モード厳守）
- コンポーネントは小さく分割し、1ファイル 100 行以内を目指す
- コメントは日本語で書く
- shadcn/ui のコンポーネントを優先して使う
- 色は Tailwind のデフォルトカラーを使用
- モバイルファースト・レスポンシブ対応必須（sm, md, lg）

## ワークフロー

1. 実装前に計画を作成し、承認を得てから実装開始
2. 実装後に `npm run build` でビルド確認
3. 1 機能が完成したらコミット（複数機能を作った場合は機能ごとに分けてコミット）

## Git ルール

- コミットメッセージは日本語
- 例：「ログイン機能を追加」「TODO の削除機能を実装」
