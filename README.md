# PAGI Community

**PAGI** (PAGI-Substrate) is a Rust-oriented bare-metal runtime standard for decentralized **MESH** and **COMPUTE** infrastructure. This repository holds **specifications**, **process documentation**, and the **pagi.community** website source.

- **Website (source):** [`/website`](./website/) — static site (Hugo); builds to `public/` for GitHub Pages / Netlify.
- **Specifications:** [`/specs`](./specs/) — drafts, published finals, and errata (Git is the source of truth).
- **Governance & contribution:** [`GOVERNANCE.md`](./GOVERNANCE.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`spec-process.md`](./spec-process.md).

## Quick links

| Resource | Description |
|----------|-------------|
| [Source (GitHub)](https://github.com/c04ch1337/pagi-community) | Specs, site source, and contribution entry |
| [Live site](https://pagi.community) | Homepage (when deployed) |
| [Specifications](./specs/) | PAG documents and lifecycle |
| [Submit a proposal](./spec-process.md) | How to propose a new PAG |
| [Code of Conduct](./CODE_OF_CONDUCT.md) | Community norms |

## Repository layout

```
pagi-community/
├── README.md
├── LICENSE
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── spec-process.md
├── GOVERNANCE.md
├── specs/           # drafts, final, errata (canonical spec text)
├── website/         # Hugo site → run `npm run build` (copies final specs in)
├── implementations/
├── test-suites/
└── meeting-notes/
```

## Building the website locally

Canonical FINAL specs live in `specs/final/`. The build copies them into `website/content/specs/published/` before running Hugo (see `website/package.json`).

```bash
cd website
npm install
npm run build    # outputs to website/public/
npm run serve    # local preview (runs sync then hugo server)
```

Requires Node.js (uses `hugo-bin`). Alternatively install [Hugo](https://gohugo.io/), run `npm run sync-specs` from `website/`, then `hugo` from `website/`.

## License

Specification text and site content in this repository are licensed under **CC-BY-4.0** unless otherwise noted. See [`LICENSE`](./LICENSE).
