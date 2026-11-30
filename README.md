# whaletalent `.github`

Default community files and the project standard for my portfolio repositories.

GitHub uses the files at the root of this repo and in `.github/` as **fallbacks** for any of my public repositories that don't ship their own: the security policy, the contributing guide, and the issue and pull request templates. A repository's own copy always wins.

`templates/` holds the base files to copy into a new repository, so every project starts with the same layout and tooling.

## The standard

| Area         | Rule                                                                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Repository   | Public, MIT license, default branch `main`, description, topics and homepage set.                                                                            |
| Runtime      | Node 24 LTS, pinned in `.nvmrc` and `package.json#engines`.                                                                                                  |
| Code style   | `.editorconfig`, ESLint flat config, Prettier (`{}`); `eslint-config-prettier` so the two don't fight. TypeScript in `strict` mode when the project uses it. |
| Scripts      | `dev`, `build`, `lint`, `format:check`, `test` exist in every project and mirror what CI runs.                                                               |
| CI           | `ci.yml` runs lint, format check, tests and build on every push and pull request.                                                                            |
| Deploy       | Only from CI. Static front ends go to GitHub Pages (`deploy.yml`); back ends deploy from `main` to their host.                                               |
| Dependencies | Dependabot, monthly, minor and patch updates grouped; the lockfile is committed and CI installs from it.                                                     |
| Flow         | Branch from `main`, open a pull request, wait for green CI, merge. Never push straight to `main`.                                                            |
| Commits      | [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`…), checked on the pull request title.                                |
| Secrets      | Never committed. Real values live in GitHub secrets or the host; only `.env.example` is in the repo.                                                         |
| README       | What it is, live link, screenshot, CI/Deploy badges, tech stack, how to run, scripts.                                                                        |

## Templates

Copy what the project needs from `templates/` into the new repository:

| File                             | Purpose                                             |
| -------------------------------- | --------------------------------------------------- |
| `.editorconfig`                  | Editor basics: UTF-8, LF, 2 spaces, final newline.  |
| `.gitignore`                     | Node, build output, env files, editor and OS noise. |
| `.nvmrc`                         | Node version used locally and in CI.                |
| `.prettierrc`, `.prettierignore` | Prettier with default settings.                     |
| `eslint.config.js`               | ESLint flat config with Prettier compatibility.     |
| `.env.example`                   | Documents the environment variables the app reads.  |
| `.github/dependabot.yml`         | Monthly grouped updates for npm and Actions.        |
| `.github/workflows/ci.yml`       | Lint, format check, test, build.                    |
| `.github/workflows/deploy.yml`   | GitHub Pages deploy on push to `main`.              |
| `.github/workflows/pr-title.yml` | Conventional Commits check on the PR title.         |
| `README.md`                      | README skeleton with the standard sections.         |
| `CLAUDE.md`                      | Instructions for AI coding agents.                  |

```bash
# from the new repository's root
cp -r ../.github/templates/. .
```

Then fill in the placeholders (`<project>`), delete what doesn't apply (no Pages deploy for a back end, for example) and add the repository's `LICENSE`.

## Repository settings

Set once per repository, in **Settings**:

- **General → Pull Requests:** allow merge commits, enable "Automatically delete head branches".
- **Branches → `main` ruleset:** require a pull request, require the `CI` check to pass, block force pushes.
- **Code security:** enable Dependabot alerts, secret scanning and push protection, and private vulnerability reporting.
