# Changelog

All notable changes are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) with zero-based pre-releases.

## [Unreleased]

## [0.1.0-alpha.1] - 2027-01-02

The first release of the Pelers website at [pelers.fkp.my.id](https://pelers.fkp.my.id): the documentation for Pelers and a playground that renders Mermaid diagrams in the browser.

### Added

- A home page and documentation pages for the API (JavaScript, TypeScript and Rust), compatibility with Pele and Mermaid, theming with CSS, and rendering untrusted diagrams safely. Pages are written in MDRS and rendered at build time, with their Mermaid diagrams drawn by Pelers.
- A full-width playground that renders Mermaid to SVG with the Pelers WebAssembly build, with sample diagrams, copy and download of the SVG, and share links that carry the diagram in the URL. On small screens the editor and the output become two tabs.
- Light and dark themes, accessibility settings, highlighted code blocks and the editor from docs-kit.
- A static build served by Cloudflare Workers static assets.

[Unreleased]: https://github.com/farhnkrnapratma/pelers-website/compare/v0.1.0-alpha.1...develop
[0.1.0-alpha.1]: https://github.com/farhnkrnapratma/pelers-website/releases/tag/v0.1.0-alpha.1
