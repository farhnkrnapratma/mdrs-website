# mdrs-website

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/stZqvYiNAK17m5zy7ERCb/13MGP3NH695BASUCvQCpkT/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/circleci/stZqvYiNAK17m5zy7ERCb/13MGP3NH695BASUCvQCpkT/tree/main) [![codecov](https://codecov.io/gh/farhnkrnapratma/mdrs-website/graph/badge.svg)](https://codecov.io/gh/farhnkrnapratma/mdrs-website) [![Website](https://img.shields.io/website?url=https%3A%2F%2Fmdrs.fkp.my.id)](https://mdrs.fkp.my.id) [![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org) [![Built with Nix](https://img.shields.io/badge/built_with-Nix-5277C3?logo=nixos&logoColor=white)](https://nixos.org) [![Checked with Biome](https://img.shields.io/badge/Checked_with-Biome-60a5fa?style=flat&logo=biome)](https://biomejs.dev) ![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)

The website for [MDRS](https://github.com/farhnkrnapratma/mdrs), at [mdrs.fkp.my.id](https://mdrs.fkp.my.id): the documentation and a full-width playground that renders MDRS to sanitized HTML in the browser with the MDRS WebAssembly build.

- Pages are MDRS files in [`content/`](content), rendered to HTML at build time by [`@mdrs/core`](https://github.com/farhnkrnapratma/mdrs), which draws their Mermaid diagrams.
- Layout, editor and code blocks come from [docs-kit](https://github.com/farhnkrnapratma/docs-kit).
- The site is static (SvelteKit with `adapter-static`) and is served by Cloudflare Workers static assets.

## Documentation

[Development](docs/01-development.md): install, dev server, checks and tests.

## License

MIT OR Apache-2.0.
