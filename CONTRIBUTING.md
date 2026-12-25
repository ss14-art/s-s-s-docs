# Contributing to Space Station Social Documentation

All changes to `ss14-art/s-s-s-docs` follow the same branch, Pull Request, and quality discipline as the main repository (`ss14-art/s-s-s`).

## Never Push Directly to `main`

- Do **not** commit directly to `main`, run `git push origin main`, or force-push to `main`.
- Every change — including documentation updates, ADR revisions, navigation edits, and CI tweaks — must be delivered through a dedicated topic branch and a Pull Request against `main`.

## How to Open a Pull Request

1. Start from up-to-date `main` (`git checkout main && git pull --ff-only origin main`) with a clean working tree.
2. Create a short English topic branch (1–3 words, `PascalCase` or `kebab-case`, no `feature/` or `fix/` prefixes; e.g., `DocsPrRules`, `Stage02Plan`).
3. Keep each PR small, focused, and single-purpose.
4. Write all documentation, commit subjects, PR titles, and PR descriptions in **English**.
5. Follow the CI-enforced naming policy:
   - **PR title:** `[Type] Concise English imperative summary` (8–101 characters after `[Type] `, uppercase start, no trailing period). Allowed prefixes: `[Docs]`, `[Feature]`, `[Fix]`, `[Tweak]`, `[Infra]`, `[Security]`, `[Skills]`, `[Refactor]`, `[Chore]`.
   - **Commits:** numbered book-style (`1. ...`, `1.2 ...`), bracketed (`[Docs] ...`), or uppercase English imperative (`>= 8` chars). Never use generic subjects (`fix`, `update`, `wip`, `test`) or Conventional Commits prefixes (`docs(ci): ...`).
6. Fill out [`.github/pull_request_template.md`](.github/pull_request_template.md) completely:
   - Write a self-contained **Summary** explaining what changed, why, and the observable result.
   - Check only actually completed verification items; remove HTML hint comments.
   - Link related PRs in `ss14-art/s-s-s` when applicable.
7. Run local checks where available (`mkdocs build --strict`) and wait for **Docs Strict Validation CI** to pass before merging.
8. Merge **one PR at a time** using **Squash and merge**, delete the merged branch, and sync the `docs` submodule pointer in `ss14-art/s-s-s` via a Pull Request.

## Documentation & Public Hygiene Bar

- Verify every cited file path, symbol, version, command, and commit SHA against real checkouts or executed runs; never fabricate test results or statuses.
- Keep `mkdocs.yml` navigation and internal relative links valid under `mkdocs build --strict`.
- Because this repository is public (for GitHub Pages), never commit secrets, tokens, live credentials, personal data, private URLs, or unlicensed third-party assets.
