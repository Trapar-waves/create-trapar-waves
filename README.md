<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# create-trapar-waves

![npm version](https://img.shields.io/npm/v/create-trapar-waves)
![npm dm](https://img.shields.io/npm/dm/create-trapar-waves)
![License](https://img.shields.io/github/license/Trapar-waves/create-trapar-waves)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/create-trapar-waves)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/create-trapar-waves/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Scaffold any Trapar Waves template interactively — pnpm create trapar-waves.

![Create Trapar Waves](assets/readme/hero.svg)

## Table of contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [🧹 Checklist](#-checklist)
- [🧭 Which template?](#-which-template)
- [👤 Author](#-author)
- [🔗 Links](#-links)

![Features](assets/readme/headers/features.svg)

- **Lightning Fast Downloads:** Leverages your locally configured npm mirror for blazing fast template downloads via `giget`.
- **Template Selection:** Choose from a curated list of production-ready project templates covering CLI, React, Vue, and LLM development.
- **Interactive Prompts:** Guided setup with intuitive prompts powered by `@clack/prompts`.
- **Automatic .gitignore:** Generates a standard `.gitignore` file for your new project.
- **Next Steps Guidance:** Provides clear instructions for getting started after project creation.
- **Rstack Ecosystem Integration:** All templates leverage the powerful Rstack ecosystem (Rsbuild/Rspack/Rslib) for optimal build performance.
- **Code Quality Assurance:** Templates ship with Husky, lint-staged, and ESLint integration for consistent code quality.
- **Cross-Runtime Support:** Works with Node.js, Deno, and Bun out of the box.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **Language:** TypeScript (v5.9.x)
- **Build Tool:** tsup
- **CLI Framework:** yargs
- **Interactive Prompts:** `@clack/prompts`
- **Logging:** `consola` + `rslog`
- **HTTP Client:** `ofetch`
- **Template Download:** `giget`
- **Utilities:** `destr`, `ufo`, `picocolors`
- **Ecosystem:** `@trapar-waves/captain`

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

```bash
pnpm create trapar-waves
```

Alternative package managers:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

### Usage

Create a new project interactively:

```bash
pnpm create trapar-waves
```

Follow the interactive prompts to name your project, pick a template, and configure the setup. The latest template tarball is fetched from the npm registry configured on your machine.

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── bin/              # CLI entry point
├── dist/             # Build output
├── src/              # Source code
│   ├── commands/     # CLI command handlers
│   ├── prompts/      # Interactive prompt logic
│   ├── templates/    # Template definitions and metadata
│   └── utils/        # Shared utilities
├── tsup.config.ts    # tsup build configuration
├── tsconfig.json     # TypeScript configuration
├── eslint.config.mjs # ESLint configuration
└── package.json      # Project dependencies and scripts
```

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Choose it when you need |
|---|---|
| React Tailwind | the smallest React + Tailwind base |
| React Mantine Tailwind | ready-made Mantine components plus Tailwind utilities |
| React TanStack | type-safe routing and server-state caching |
| React Ant Design Pro | an enterprise admin or dashboard shell |
| React Three MapLibre | 3D maps on MapLibre |
| React VisGL MapLibre | large-scale geospatial visualisation with Deck.gl |
| Vue Tailwind | a minimal Vue 3 base |
| CLI Template | a Node CLI with bundling and colored logs |
| LLM Template | a typed AI app with tests |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome — see the [organization contributing guide](https://github.com/Trapar-waves/.github/blob/main/CONTRIBUTING.md), and open questions in [Discussions](https://github.com/Trapar-waves/create-trapar-waves/discussions).

![License](assets/readme/headers/license.svg)

MIT License © 2023-Present Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/create-trapar-waves
- **Issues:** https://github.com/Trapar-waves/create-trapar-waves/issues
- **Discussions:** https://github.com/Trapar-waves/create-trapar-waves/discussions
- **Live site:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.
