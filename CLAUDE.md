# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Public repository for the project team’s Knowledge Hub for the SocialAI research project (FFG Laura Bassi 4.0, February 2026 to January 2029). Five consortium partners collaborate on AI equity in social work. The hub is a docsify-based documentation site hosted on GitHub Pages.

## Tech Stack

- **Docsify v4** -- no build step, client-side Markdown rendering, all config in `index.html`
- **GitHub Pages** -- deployed from repo root on `main` branch (not `/docs`)
- The site loads browser libraries via CDN. Previewing it requires no local npm package installation. The PDF converter uses Docling.

## Local Preview

```bash
npx docsify-cli serve .
# or any HTTP server at repo root
```

## Scripts

- `python scripts/check-links.py` -- validates all internal Markdown links (docsify-aware path resolution)
- `python scripts/convert_pdfs.py` -- converts PDFs in `docs/sources/pdf/` to Markdown via docling
- `scripts/sync-glossar.py` reads `glossar/README.md` and strips editorial notes only in the separate workshop copy. The source remains visible in this repository.

## Architecture

### Docsify Site (repo root)

Content served by docsify lives at the repo root:

- `index.html` -- docsify config, plugins, Obsidian compatibility hooks (frontmatter stripping, `%%comment%%` removal)
- `_sidebar.md` -- navigation using **absolute paths** (`/projekt/uebersicht.md`), shared across all subdirectories via alias redirect
- `README.md` -- docsify homepage
- `projekt/` -- project overview, work packages (APs), collaboration agreements
- `glossar/` -- terminology definitions
- `wissen/` -- knowledge articles, papers (cleaned of Obsidian syntax)
- `recht/` -- legal/compliance (AI Act, DSGVO)
- `assets/` -- images, surveys

### Project documentation

The sidebar omits the planning documents under `docs/`. Tracked files remain accessible in the public repository. Local material under `docs/intern/` is git-ignored.

- `docs/knowledge.md` -- authoritative project knowledge distilled from PDFs and meetings
- `docs/requirements.md` -- epics and user stories
- `docs/architecture.md` -- tech decisions and conventions
- `docs/implementation.md` -- phased implementation plan with context-loading guide
- `docs/journal.md` -- session journal tracking decisions and progress
- `docs/sources/` -- converted source PDFs and originals

## Conventions

### Language & Formatting

- All content in **German**
- Gender-inclusive: Doppelpunkt notation (Forscher:innen, Fachkräfte)
- Never use em dashes or double hyphens. Use German Gedankenstriche (` – `, en dash with spaces) or restructure sentences

### Markdown

- Obsidian-compatible: callouts (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`), YAML frontmatter (gets stripped)
- Avoid Obsidian-only features: wikilinks (`[[Link]]`, plugin removed 06/2026 – use standard Markdown links), block references, dataview queries, inline `#tags`
- Images go in `assets/` and are referenced as `![](assets/img/file.png)`
- Glossary entries (`glossar/README.md`): tag line of inline-code chips directly under each `###` heading (`` `Technik` `Recht` `Sozialwissenschaft` `Soziale Arbeit` ``); a docsify plugin in `index.html` renders filter buttons and an A-Z jump bar from these. Entries are sorted alphabetically within letter sections. `glossar/technisch.md` was retired and deleted (06/2026); all terms live in the main glossary

### Navigation

- When adding new pages, update `_sidebar.md` manually
- Sidebar uses absolute paths from root (e.g., `/projekt/uebersicht.md`)
- Links within content pages also use **absolute root paths** (`/glossar/README.md`, `/glossar/README.md#anchor`), not `../`-relative paths. docsify runs without `relativePath`, so every link resolves from the site root; a `../` link from a subfolder (e.g. `/workshops/`) points above the root and 404s on the live site. Run `scripts/check-links.py` from the repo root (where the docsify-aware resolver applies) to catch these.

### Link Checking

- `scripts/check-links.py` distinguishes docsify files (root-resolved) from docs/ files (relative-resolved)
- Does not check external URLs or anchor links
