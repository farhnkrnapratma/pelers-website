# pelers-website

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
