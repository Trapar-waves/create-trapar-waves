<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# create-trapar-waves

![npm version](https://img.shields.io/npm/v/create-trapar-waves)
![npm dm](https://img.shields.io/npm/dm/create-trapar-waves)
![License](https://img.shields.io/github/license/Trapar-waves/create-trapar-waves)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/create-trapar-waves)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/create-trapar-waves/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

---

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> 任意の Trapar Waves テンプレートを対話的に生成——pnpm create trapar-waves。

![Create Trapar Waves](../assets/readme/hero.svg)

## 目次

- [前提条件](#前提条件)
- [インストール](#インストール)
- [使用方法](#使用方法)
- [🧹 チェックリスト](#-チェックリスト)
- [🧭 どれを選ぶか](#-どれを選ぶか)
- [👤 作者](#-作者)
- [🔗 リンク](#-リンク)

![Features](../assets/readme/headers/features.svg)

- **超高速ダウンロード：** ローカルに設定された npm ミラーを活用し、`giget` を使用してブレーキングファストなテンプレートダウンロードを実現。
- **テンプレート選択：** CLI、React、Vue、LLM 開発をカバーする、キュレーションされた本番対応プロジェクトテンプレートから選択。
- **インタラクティブプロンプト：** `@clack/prompts` による直感的なガイド付きセットアップ。
- **自動 .gitignore：** 新しいプロジェクト用の標準 `.gitignore` ファイルを生成。
- **次のステップガイダンス：** プロジェクト作成後の明確な開始手順を提供。
- **Rstack エコシステム統合：** すべてのテンプレートが強力な Rstack エコシステム（Rsbuild/Rspack/Rslib）を活用し、最適なビルド性能を実現。
- **コード品質保証：** テンプレートには Husky、lint-staged、ESLint 統合が組み込まれ、一貫したコード品質を確保。
- **ランタイムサポート：** Node.js、Deno、Bun をすぐにサポート。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **言語：** TypeScript (v5.9.x)
- **ビルドツール：** tsup
- **CLI フレームワーク：** yargs
- **インタラクティブプロンプト：** `@clack/prompts`
- **ログ：** `consola` + `rslog`
- **HTTP クライアント：** `ofetch`
- **テンプレートダウンロード：** `giget`
- **ユーティリティ：** `destr`、`ufo`、`picocolors`
- **エコシステム：** `@trapar-waves/captain`

依存関係の完全なリストは [package.json](../package.json) を参照してください。

![Available Templates](../assets/readme/headers/templates.svg)

すべてのテンプレートが強力な Rstack エコシステム（Rsbuild/Rspack/Rslib）を活用し、最適なビルド性能を実現：

| テンプレート | 説明 |
|-------------|------|
| `cli-template` | TypeScript、tsup、consola、picocolors を統合した CLI 開発テンプレート |
| `llm-template` | AI ツール、Zod、Vitest、Rslib を統合した LLM アプリケーション開発テンプレート |
| `react-antd-pro` | React 19 と Ant Design Pro 5 ベースのエンタープライズアプリテンプレート、TanStack ツールチェーン付き |
| `react-mantine-tailwind` | Mantine UI と Tailwind CSS を統合したモダン UI テンプレート |
| `react-tailwind` | Rsbuild、TypeScript、ESLint を統合した React + Tailwind CSS スターターテンプレート |
| `react-tanstack` | TanStack Query/Router を使用した本番対応 React テンプレート |
| `react-three-maplibre` | Three.js、MapLibre、AntV を統合した 3D 地理空間可視化ライブラリ |
| `react-visgl-maplibre` | Three.js、Deck.gl、MapLibre を統合した地理空間 3D レンダリング |
| `vue-tailwind` | モダンな開発ツールを備えた Vue 3 + Tailwind CSS スターターテンプレート |

![Getting Started](../assets/readme/headers/getting-started.svg)

## 前提条件

- Node.js（>= 18.x 推奨）
- パッケージマネージャー（npm、yarn、pnpm、または bun）

### インストール

グローバルにインストール：

```bash
# npm
npm install -g create-trapar-waves

# yarn
yarn global add create-trapar-waves

# pnpm
pnpm add -g create-trapar-waves

# bun
bun add -g create-trapar-waves
```

### 使用方法

インタラクティブに新しいプロジェクトを作成：

```bash
# pnpm create 経由（推奨）
pnpm create trapar-waves

# npx 経由
npx create-trapar-waves

# pnpm dlx 経由
pnpm dlx create-trapar-waves

# bunx 経由
bunx create-trapar-waves
```

インタラクティブプロンプトに従ってテンプレートを選択し、プロジェクトを設定してください。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── bin/              # CLI エントリーポイント
├── dist/             # ビルド出力
├── src/              # ソースコード
│   ├── commands/     # CLI コマンドハンドラ
│   ├── prompts/      # インタラクティブプロンプトロジック
│   ├── templates/    # テンプレート定義とメタデータ
│   └── utils/        # 共有ユーティリティ
├── tsup.config.ts    # tsup ビルド設定
├── tsconfig.json     # TypeScript 設定
├── eslint.config.mjs # ESLint 設定
└── package.json      # プロジェクトの依存関係とスクリプト
```

## 🧹 チェックリスト

- [ ] `package.json` の `name` と `description` を変更する
- [ ] ページタイトルと favicon を差し替える
- [ ] `LICENSE` の著作権者を変更する
- [ ] `release.yml`（npm へ公開されます）と不要な `pages.yml` を削除する
- [ ] サブパス配下にデプロイする場合は `BASE_PATH` を設定する
- [ ] サンプルデータを削除する

## 🧭 どれを選ぶか

| テンプレート | こんなときに |
|---|---|
| React Tailwind | 最小構成の React + Tailwind ベースが欲しい |
| React Mantine Tailwind | 既製の Mantine コンポーネントと Tailwind ユーティリティを併用したい |
| React TanStack | 型安全なルーティングとサーバー状態キャッシュが欲しい |
| React Ant Design Pro | エンタープライズ向け管理画面の骨組みが欲しい |
| React Three MapLibre | MapLibre 上で 3D マップを描きたい |
| React VisGL MapLibre | Deck.gl で大規模な地理空間可視化をしたい |
| Vue Tailwind | 最小構成の Vue 3 ベースが欲しい |
| CLI Template | バンドルと色付きログを備えた Node CLI が欲しい |
| LLM Template | テスト付きの型安全な AI アプリが欲しい |

![Contributing](../assets/readme/headers/contributing.svg)

コントリビューションは歓迎します——[組織のコントリビューションガイド](https://github.com/Trapar-waves/.github/blob/main/CONTRIBUTING.md) をご覧ください。質問は [Discussions](https://github.com/Trapar-waves/create-trapar-waves/discussions) へ。

![License](../assets/readme/headers/license.svg)

MIT License © 2023-Present Trapar Waves

## 👤 作者

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub プロフィール：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/create-trapar-waves
- **イシュー：** https://github.com/Trapar-waves/create-trapar-waves/issues
- **ディスカッション：** https://github.com/Trapar-waves/create-trapar-waves/discussions
- **ライブサイト：** https://trapar-waves.github.io/website/
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。