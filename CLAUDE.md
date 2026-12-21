## Git workflow

git-flow-next (`.gitflow`): `feature/*` and `bugfix/*` from `develop`; `release/*` merges into `main` and is tagged `v<version>`. Sign off every commit and follow Conventional Commits (commitlint runs in the `commit-msg` hook and CI).

## Code

- Pages live in `content/*.mdrs` with `title`, `description`, `section` and `order` front matter. `scripts/generate.ts` renders them into `src/lib/generated/pages.json`; never hand-edit generated files.
- Use docs-kit components (`@farhnkrnapratma/docs-ui`, `@mdrs/dom`, `@mdrs/editor`) before writing new ones. Fix shared problems in docs-kit, not here.
- Render untrusted SVG only after `isSafeSvg` from `@mdrs/dom/svgSafety.ts` accepts it.
- Follow MDN for HTML, CSS, Web API, security and accessibility practice. Every page must pass the axe scan in `e2e/` at both widths with no console errors, under the CSP in `vite.config.ts`.
- Coverage target is 99.999% of lines and functions for `src/lib` and `scripts` (`bun run coverage`); routes are covered by `e2e/`.
- Write no comments in code.

## Tasks

Common tasks live in `run.toml` and run with [`run`](https://github.com/farhnkrnapratma/easyutils) from easyutils: `run --list` shows them (for example `run check`, `run test`, `run fmt`). Each target wraps the matching `package.json` script or tool command, so the underlying command still works on its own.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
