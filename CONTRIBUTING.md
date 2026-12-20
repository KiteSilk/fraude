# Contributing to ClaudeMail

ClaudeMail is a bilingual, source-grounded evidence inbox. The repository keeps one canonical dataset at `data/threads.json`; the deployed app imports that file directly and mirrors it at `public/data/threads.json`.

## Submit an item

Open one of the structured GitHub Issue templates:

- **Primary evidence** for court filings, official notices, policy pages, and other original documents.
- **Community report** for public personal experiences, account bans, research blocks, and developer feedback.

Please include an HTTPS source URL, the relevant date, a short bilingual summary when possible, and only attachments that can be shared publicly. Do not include private information.

## Review and sync

Maintainers verify the source, bilingual fields, attachment paths, and links. Accepted changes are merged through a pull request that updates `data/threads.json` and, when needed, `public/evidence/`. Every push to `main` runs `npm run verify`, builds the Vite app, and deploys `dist/` to GitHub Pages.

## Local checks

```bash
npm ci
npm run verify
npm run build
```
