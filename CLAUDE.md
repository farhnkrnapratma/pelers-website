## Git workflow

git-flow-next (`.gitflow`): `feature/*` and `bugfix/*` from `develop`; `release/*` merges into `main` and is tagged `v<version>`. Sign off every commit and follow Conventional Commits (commitlint runs in the `commit-msg` hook and CI).

## Code

- Pages live in `content/*.mdrs` with `title`, `description`, `section` and `order` front matter. `scripts/generate.ts` renders them into `src/lib/generated/pages.json`; never hand-edit generated files.
- Use docs-kit components (`@farhnkrnapratma/docs-ui`, `@mdrs/dom`, `@mdrs/editor`) before writing new ones. Fix shared problems in docs-kit, not here.
- Render untrusted SVG only after `isSafeSvg` from `@mdrs/dom/svgSafety.ts` accepts it.
- Follow MDN for HTML, CSS, Web API, security and accessibility practice. Every page must pass the axe scan in `e2e/` at both widths with no console errors, under the CSP in `vite.config.ts`.
- Coverage target is 99.999% of lines and functions for `src/lib` and `scripts` (`bun run coverage`); routes are covered by `e2e/`.
- Write no comments in code.
