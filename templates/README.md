# <Project>

<One sentence: what it is and who it's for.>

[![CI](https://github.com/whaletalent/<project>/actions/workflows/ci.yml/badge.svg)](https://github.com/whaletalent/<project>/actions/workflows/ci.yml)
[![Deploy](https://github.com/whaletalent/<project>/actions/workflows/deploy.yml/badge.svg)](https://github.com/whaletalent/<project>/actions/workflows/deploy.yml)

**▶ Live: https://whaletalent.github.io/<project>/**

![<What the screenshot shows>](docs/screenshot.png)

## What it is

<A short paragraph on the problem, the main features and anything that makes it interesting.>

## How it works

<The architecture in a few steps or a small diagram: main modules, data flow, external services.>

## Tech stack

| Layer    | Tools                                                         |
| -------- | ------------------------------------------------------------- |
| Frontend |                                                               |
| Backend  |                                                               |
| Tooling  | TypeScript (strict), ESLint, Prettier, Vitest, GitHub Actions |

## Running locally

Requires Node 24 (`nvm use`).

```bash
npm ci
cp .env.example .env   # if the project needs environment variables
npm run dev
```

## Scripts

| Script                 | What it does          |
| ---------------------- | --------------------- |
| `npm run dev`          | Start the dev server  |
| `npm run build`        | Production build      |
| `npm run lint`         | ESLint                |
| `npm run format`       | Format with Prettier  |
| `npm run format:check` | Check formatting (CI) |
| `npm run typecheck`    | TypeScript, no emit   |
| `npm test`             | Run the tests         |

## License

[MIT](LICENSE)
