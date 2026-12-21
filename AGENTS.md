# AGENTS.md

## Overview

`@thelabnyc/standards` provides shared linting, formatting, and commitlint configurations for thelab projects, published to GitLab's NPM package registry (`https://gitlab.com/api/v4/groups/269576/-/packages/npm/`).

## Build and Checks

TypeScript compiles `.mts` / `.ts` source files to `.mjs` / `.js` and declaration files (`npm run build` must run before lint checks or publishing; `prepack` runs it automatically):

```bash
npm ci
npm run build
npm run check          # commitlint + ESLint + Oxlint
prek run --all-files
```

See `package.json` for individual check scripts (`check:lint-commits`, `check:lint-js`, `check:lint-oxlint`).

## Package Structure

- `commitlint.mts` — Conventional commits config (disables default ignores so `fixup!`/`squash!` fail; ignores only `Merge` and `Revert` prefixes).
- `eslint.mts` — ESLint flat config exporting `configs`, `recommended`, and `getTSConfig({ parserOptions, configs })` (enables `projectService: true` and ignores `*.d.ts` / `*.d.mts`).
- `oxlint.mts` — Oxlint config (`correctness` rules plus selected ESLint equivalents) for projects using Oxlint instead of ESLint.
- `prettier.config.ts` — Prettier config with `@trivago/prettier-plugin-sort-imports` ordering (`node:*`, third-party, `@reactivated`, `@thelabnyc`, relative, CSS modules, stylesheets).
- `stylelint.config.ts` and `rules/stylelint/` — Stylelint SCSS/CSS modules config and custom rules.
- `.editorconfig`, `.markdownlint.json` — Symlinked into consuming repos by `bin/install.sh`.
- `bin/install.sh` (`npx install-thelab-standards [--oxlint]`) — Installs `@thelabnyc/standards`, symlinks `.editorconfig` and `.markdownlint.json`, and scaffolds `.commitlintrc.ts`, `prettier.config.js`, `.stylelintrc.json`, and either `eslint.config.mjs` or `oxlint.config.mts`.

## Consuming & Publishing

- Consuming projects route `@thelabnyc` to GitLab's registry in `.npmrc`:
  `@thelabnyc:registry=https://gitlab.com/api/v4/groups/269576/-/packages/npm/`
- GitLab CI (`.gitlab-ci.yml`) runs `lint` (`npm run build && npm run check`) and `precommit` on MRs, protected branches, and tags, and publishes releases via `thelab-ci-components` (`NPM_CONFIG_PROVENANCE` is `"false"` until self-hosted runners support sigstore provenance).
- Default branch is `master`. Conventional commits are enforced by commitlint in CI and commitizen locally.
