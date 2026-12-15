# Working on Local Docs

- See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup.
- `client/` owns editing and export UI, `src/` owns the Express API and document store, and `electron/` owns desktop IPC. Run `npm run typecheck` and `npm run build`. For an export change, compare a sample document in the editor, preview, PDF and DOCX.
