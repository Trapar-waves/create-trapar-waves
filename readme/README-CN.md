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

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> 交互式生成任意 Trapar Waves 模板——pnpm create trapar-waves。

![Create Trapar Waves](../assets/readme/hero.svg)

## 目录

- [前置条件](#前置条件)
- [安装](#安装)
- [使用](#使用)
- [🧹 使用清单](#-使用清单)
- [🧭 选哪个](#-选哪个)
- [👤 作者](#-作者)
- [🔗 链接](#-链接)

![Features](../assets/readme/headers/features.svg)

- **闪电般快速下载：** 利用本地配置的 npm 镜像，通过 `giget` 实现极速模板下载。
- **模板选择：** 从精选的生产就绪项目模板列表中选择，涵盖 CLI、React、Vue 和 LLM 开发。
- **交互式提示：** 由 `@clack/prompts` 提供支持的直观引导式设置。
- **自动 .gitignore：** 为新项目生成标准 `.gitignore` 文件。
- **后续步骤指导：** 项目创建后提供清晰的入门说明。
- **Rstack 生态系统集成：** 所有模板利用强大的 Rstack 生态系统（Rsbuild/Rspack/Rslib）实现最优构建性能。
- **代码质量保证：** 模板内置 Husky、lint-staged 和 ESLint 集成，确保一致的代码质量。
- **跨运行时支持：** 开箱即用支持 Node.js、Deno 和 Bun。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **语言：** TypeScript (v5.9.x)
- **构建工具：** tsup
- **CLI 框架：** yargs
- **交互式提示：** `@clack/prompts`
- **日志：** `consola` + `rslog`
- **HTTP 客户端：** `ofetch`
- **模板下载：** `giget`
- **工具库：** `destr`、`ufo`、`picocolors`
- **生态系统：** `@trapar-waves/captain`

查看 [package.json](../package.json) 获取完整的依赖列表。

![Available Templates](../assets/readme/headers/templates.svg)

所有模板利用强大的 Rstack 生态系统（Rsbuild/Rspack/Rslib）实现最优构建性能：

| 模板 | 描述 |
|------|------|
| `cli-template` | CLI 开发模板，集成 TypeScript、tsup、consola 和 picocolors |
| `llm-template` | LLM 应用开发模板，集成 AI 工具、Zod、Vitest 和 Rslib |
| `react-antd-pro` | 基于 React 19 和 Ant Design Pro 5 的企业应用模板，集成 TanStack 工具链 |
| `react-mantine-tailwind` | 集成 Mantine UI 和 Tailwind CSS 的现代 UI 模板 |
| `react-tailwind` | React + Tailwind CSS 入门模板，集成 Rsbuild、TypeScript 和 ESLint |
| `react-tanstack` | 生产就绪的 React 模板，集成 TanStack Query/Router |
| `react-three-maplibre` | 3D 地理空间可视化库，集成 Three.js、MapLibre 和 AntV |
| `react-visgl-maplibre` | 地理空间 3D 渲染，集成 Three.js、Deck.gl 和 MapLibre |
| `vue-tailwind` | Vue 3 + Tailwind CSS 入门模板，配备现代开发工具 |

![Getting Started](../assets/readme/headers/getting-started.svg)

## 前置条件

- Node.js（推荐 >= 18.x）
- 包管理器（npm、yarn、pnpm 或 bun）

### 安装

全局安装：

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

### 使用

交互式创建新项目：

```bash
# 通过 pnpm create（推荐）
pnpm create trapar-waves

# 通过 npx
npx create-trapar-waves

# 通过 pnpm dlx
pnpm dlx create-trapar-waves

# 通过 bunx
bunx create-trapar-waves
```

按照交互式提示选择模板并配置项目。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── bin/              # CLI 入口点
├── dist/             # 构建输出
├── src/              # 源代码
│   ├── commands/     # CLI 命令处理器
│   ├── prompts/      # 交互式提示逻辑
│   ├── templates/    # 模板定义和元数据
│   └── utils/        # 共享工具函数
├── tsup.config.ts    # tsup 构建配置
├── tsconfig.json     # TypeScript 配置
├── eslint.config.mjs # ESLint 配置
└── package.json      # 项目依赖和脚本
```

## 🧹 使用清单

- [ ] 修改 `package.json` 的 `name` 与 `description`
- [ ] 替换页面标题与 favicon
- [ ] 修改 `LICENSE` 中的版权持有人
- [ ] 删除 `release.yml`（会发布到 npm）与不需要的 `pages.yml`
- [ ] 部署到子路径时设置 `BASE_PATH`
- [ ] 清掉示例数据

## 🧭 选哪个

| 模板 | 适用场景 |
|---|---|
| React Tailwind | 需要最小的 React + Tailwind 基座 |
| React Mantine Tailwind | 需要现成的 Mantine 组件与 Tailwind 工具类 |
| React TanStack | 需要类型安全路由与服务端状态缓存 |
| React Ant Design Pro | 需要企业级中后台骨架 |
| React Three MapLibre | 需要基于 MapLibre 的 3D 地图 |
| React VisGL MapLibre | 需要 Deck.gl 大规模地理可视化 |
| Vue Tailwind | 需要最小的 Vue 3 基座 |
| CLI Template | 需要带打包与彩色日志的 Node CLI |
| LLM Template | 需要带测试的类型化 AI 应用 |

![Contributing](../assets/readme/headers/contributing.svg)

欢迎贡献——请参阅[组织贡献指南](https://github.com/Trapar-waves/.github/blob/main/CONTRIBUTING.md)，问题与想法欢迎到 [Discussions](https://github.com/Trapar-waves/create-trapar-waves/discussions) 讨论。

![License](../assets/readme/headers/license.svg)

MIT License © 2023-Present Trapar Waves

## 👤 作者

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub 主页：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/create-trapar-waves
- **问题：** https://github.com/Trapar-waves/create-trapar-waves/issues
- **讨论：** https://github.com/Trapar-waves/create-trapar-waves/discussions
- **在线站点：** https://trapar-waves.github.io/website/
- **网站：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。