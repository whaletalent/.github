# Contributing

Thanks for taking the time to contribute.

## Flow

1. Fork the repository and branch from `main` (`feat/short-description`, `fix/short-description`).
2. Keep the change focused: one pull request, one purpose.
3. Run the same checks CI runs before pushing:

   ```bash
   nvm use
   npm ci
   npm run lint
   npm run format:check
   npm run typecheck
   npm test
   npm run build
   ```

4. Open a pull request and fill in the template. The title follows [Conventional Commits](https://www.conventionalcommits.org/): `feat: add order status polling`, `fix: keep cart quantity as a number`.
5. CI must be green before the merge.

## Guidelines

- Add or update tests for behaviour you change.
- Don't commit secrets or a real `.env`; document new variables in `.env.example`.
- Prefer small, well-known dependencies, and only when they earn their place.
- Bugs and ideas: open an issue first if the change is large, so we can agree on the approach.
