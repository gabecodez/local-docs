# Contributing to Local Docs

## Setup

Use Node.js 22 and `npm ci`. Run `npm run dev` for the browser or `npm run dev:electron` for desktop. See the [development guide](docs/DEVELOPMENT.md) for configuration and packaging.

## Validation

`client/` owns editing and export UI, `src/` owns the Express API and document store, and `electron/` owns desktop IPC. Run `npm run typecheck` and `npm run build`. For an export change, compare a sample document in the editor, preview, PDF and DOCX.

## Pull requests

For editor or export changes, include a small example document and note which formats you checked. In your pull request, describe what changed and which checks you ran.
