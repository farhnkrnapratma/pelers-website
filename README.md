# pelers-website

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/stZqvYiNAK17m5zy7ERCb/13MGP3NH695BASUCvQCpkT/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/circleci/stZqvYiNAK17m5zy7ERCb/13MGP3NH695BASUCvQCpkT/tree/main) [![codecov](https://codecov.io/gh/farhnkrnapratma/pelers-website/graph/badge.svg)](https://codecov.io/gh/farhnkrnapratma/pelers-website) [![Website](https://img.shields.io/website?url=https%3A%2F%2Fpelers.fkp.my.id)](https://pelers.fkp.my.id) [![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org) [![Built with Nix](https://img.shields.io/badge/built_with-Nix-5277C3?logo=nixos&logoColor=white)](https://nixos.org) [![Checked with Biome](https://img.shields.io/badge/Checked_with-Biome-60a5fa?style=flat&logo=biome)](https://biomejs.dev) ![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)

The website for [Pelers](https://github.com/farhnkrnapratma/pelers), at [pelers.fkp.my.id](https://pelers.fkp.my.id): the documentation and a full-width playground that renders Mermaid diagrams in the browser with the Pelers WebAssembly build.

- Pages are MDRS files in [`content/`](content), rendered to HTML at build time by [`@mdrs/core`](https://github.com/farhnkrnapratma/mdrs), which draws their Mermaid diagrams with Pelers.
- Layout, editor and code blocks come from [docs-kit](https://github.com/farhnkrnapratma/docs-kit).
- The site is static (SvelteKit with `adapter-static`) and is served by Cloudflare Workers static assets.

## Develop

```sh
bun install
bun run dev          # generate the pages and start Vite
bun run check        # Biome and svelte-check
bun run coverage     # unit tests with the coverage gate
bun run build && bun run test:e2e   # Playwright and axe on every page, desktop and mobile
```

## License

MIT OR Apache-2.0.
