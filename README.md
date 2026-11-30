# whaletalent `.github`

Default community files and the project standard for my portfolio repositories.

GitHub uses the files at the root of this repo and in `.github/` as **fallbacks** for any of my public repositories that don't ship their own: the security policy, the contributing guide, and the issue and pull request templates. A repository's own copy always wins.

`templates/` holds the base files to copy into a new repository, so every project starts with the same layout and tooling.

## Projects

| Project                                           | What it is                                                  | Stack                                                                                                                   | Live                                              |
| ------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [Jabuti](https://github.com/whaletalent/jabuti)   | Logo-style programming game for kids: blocks drive a turtle | Vite, Phaser 4, Blockly, JS-Interpreter, Vitest                                                                         | [Play](https://whaletalent.github.io/jabuti/)     |
| [Scrawl](https://github.com/whaletalent/scrawl)   | Realtime multiplayer party drawing game                     | Next.js (static export), React 19, Tailwind CSS 4, Node WebSocket server (`ws`), Supabase, Playwright, Docker on Render | [Play](https://whaletalent.github.io/scrawl/)     |
| [Gymward](https://github.com/whaletalent/gymward) | Gym workout tracker with XP, streaks and friends            | Expo + React Native, expo-router, TanStack Query, Zustand, Supabase, i18next; Vite + React landing page                 | [Landing](https://whaletalent.github.io/gymward/) |

## The standard

| Area         | Rule                                                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Repository   | Public, MIT license, default branch `main`, description, topics and homepage set.                                                                       |
| Runtime      | Node 24 LTS, pinned in `.nvmrc` and `package.json#engines`. npm, with the lockfile committed.                                                           |
| Language     | TypeScript in `strict` mode (plain JavaScript only for small projects).                                                                                 |
| Code style   | `.editorconfig`, ESLint flat config (`typescript-eslint` + React hooks rules), Prettier (`{}`), with `eslint-config-prettier` so the two don't fight.   |
| Scripts      | `dev`, `build`, `lint`, `format`, `format:check`, `typecheck`, `test` in every project, run from the repository root. They mirror what CI runs.         |
| Layout       | One package at the root, or a monorepo with npm workspaces under `apps/*` when there is more than one deployable (web + server).                        |
| CI           | `ci.yml`: lint, format check, typecheck, tests, build on every push and pull request. End-to-end tests in their own workflow when the project has them. |
| Deploy       | Only from CI. Web front ends go to GitHub Pages (`deploy.yml`); servers go to Render as a Docker image, deployed only after CI passes on `main`.        |
| Config       | Public values (API URLs, Supabase publishable key) in GitHub repository variables; secrets in the host's dashboard. Only `.env.example` is committed.   |
| Dependencies | Dependabot, monthly, minor and patch updates grouped.                                                                                                   |
| Flow         | Branch from `main`, open a pull request, wait for green CI, merge commit. Never push straight to `main`.                                                |
| Commits      | [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`…), checked on the pull request title.                           |
| Languages    | UI in English and Brazilian Portuguese, following the browser and switchable. Code, commits and docs in English.                                        |
| README       | What it is, live link, screenshot, CI/Deploy badges, how it works, tech stack, how to run, scripts.                                                     |

## Templates

Copy the base into the new repository, then add the extras the project type needs:

```bash
# from the new repository's root
cp -r ../.github/templates/. . && rm -rf extras
```

Fill in the placeholders (`<project>`), delete what doesn't apply and add the repository's `LICENSE`. Dev dependencies the base expects:

```bash
npm i -D eslint @eslint/js typescript-eslint eslint-plugin-react-hooks eslint-config-prettier globals prettier typescript
```

### Base

| File                             | Purpose                                                |
| -------------------------------- | ------------------------------------------------------ |
| `.editorconfig`                  | Editor basics: UTF-8, LF, 2 spaces, final newline.     |
| `.gitignore`                     | Node, build output, env files, editor and OS noise.    |
| `.nvmrc`                         | Node version used locally and in CI.                   |
| `.prettierrc`, `.prettierignore` | Prettier with default settings.                        |
| `eslint.config.mjs`              | ESLint flat config for TypeScript and React.           |
| `tsconfig.base.json`             | Strict compiler options that each app extends.         |
| `.env.example`                   | Documents the environment variables the app reads.     |
| `.github/dependabot.yml`         | Monthly grouped updates for npm and Actions.           |
| `.github/workflows/ci.yml`       | Lint, format check, typecheck, test, build.            |
| `.github/workflows/deploy.yml`   | GitHub Pages deploy on push to `main`, with base path. |
| `.github/workflows/pr-title.yml` | Conventional Commits check on the PR title.            |
| `README.md`                      | README skeleton with the standard sections.            |
| `CLAUDE.md`                      | Instructions for AI coding agents.                     |

### Extras by project type

| Project type                   | Example         | Take from `templates/extras/`                                                                                                                     |
| ------------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vite single-page app on Pages  | Jabuti          | `vite.config.ts` (reads `BASE_PATH` so assets work under `/<project>/`).                                                                          |
| Next.js static export on Pages | Scrawl          | Set `output: "export"` and `basePath: process.env.NEXT_PUBLIC_BASE_PATH`; pass `NEXT_PUBLIC_BASE_PATH` in `deploy.yml` and upload `apps/web/out`. |
| Web + Node server (monorepo)   | Scrawl          | `server/Dockerfile`, `server/.dockerignore`, `server/render.yaml`. Add a `docker` entry to Dependabot.                                            |
| Browser end-to-end tests       | Scrawl          | `workflows/e2e.yml` (Playwright, traces uploaded on failure).                                                                                     |
| Supabase on the free plan      | Scrawl, Gymward | `workflows/supabase-keepalive.yml` (a daily read so the project isn't paused).                                                                    |
| Expo mobile app + landing page | Gymward         | `dependabot-expo.yml` (leaves the SDK-pinned packages to `npx expo install --fix`); CI also runs `npx expo config` in `app/`.                     |

## Repository settings

Set once per repository, in **Settings**:

- **General → Pull Requests:** allow merge commits, enable "Automatically delete head branches".
- **Branches → `main` ruleset:** require a pull request, require the `CI` check to pass, block force pushes.
- **Pages:** source "GitHub Actions".
- **Code security:** enable Dependabot alerts, secret scanning and push protection, and private vulnerability reporting.
