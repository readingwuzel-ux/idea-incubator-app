# Idea Incubator App

Standalone SvelteKit app for capturing rough ideas, incubating them into sharper concepts, and promoting the strongest ones into implementation plans.

## Current state

- Standalone app, no longer embedded inside the OpenClaw monitor
- UI + API built with SvelteKit
- State layer uses SQLite `:memory:` for now
- On startup, the app optionally seeds itself from `/root/.openclaw/workspace/idea-incubator/ideas`
- New edits live only in memory for the current process

## Run locally

```bash
npm install
npm run dev
```

Preview production build:

```bash
npm run build
npm run preview
```

## API

### `GET /api/incubator`
Returns the current incubator snapshot.

### `POST /api/incubator`
Supported actions:

- `{"action":"capture","rawIdea":"..."}`
- `{"action":"incubate","sourcePath":"db://ideas/inbox/my-idea"}`
- `{"action":"promote","sourcePath":"db://ideas/incubating/my-idea"}`

## Notes

This version uses an in-memory SQLite database intentionally, so it is ideal for rapid UI iteration and flow testing.
The next obvious step is swapping `:memory:` for a file-backed SQLite database while keeping the same API and UI contract.
