# Contributing to ARA 2832 — Archivist · Coins

Thank you for helping this local-first, trilingual (EN/PT/ES) history and heritage agent grow.

## Principles
- **Local-first:** `index.html` works offline, no account, server, tracking or required network. Catalogue data stays on device unless exported.
- **i18n parity:** user-facing strings and documents land in EN, PT and ES together; keep the three READMEs aligned and mirror guide/scenario sections.
- **Archival integrity:** stable accession IDs, honest provenance gaps, condition separate from wear, and image metadata/checksums kept consistent.
- **Privacy and security:** respect donor restrictions, never publish precise storage locations or private recent-owner details.

## Development
1. Open `index.html` in a browser — no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

   It checks required files, README i18n parity and page references.
3. Small commits, semantic HTML, keyboard access and contrast preserved.

## Pull requests
Describe changes, languages updated, and paste the `node tests/run.mjs` result. CI runs the same command on push and pull requests.
