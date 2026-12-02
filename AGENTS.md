# Repository Guidelines

## Project Structure

This repository is a static Cerebra neurosurgery institute website. The page markup, CSS, and JavaScript are embedded in standalone HTML files at the repository root:

- `index.html` is the primary page.
- `cerebra_updated.html` and `index_3079e7 (2).html` are alternate page versions; check with the maintainer before treating one as canonical.
- There are no separate source, asset, or test directories. Fonts and Three.js are loaded from external URLs, and some visuals are embedded in the HTML.
- `.env` is local configuration and must not be committed or copied into examples.

## Development and Preview

There is no package manager or build step. The current main page, `cerebra_updated.html`, uses a local Node server so its DeepSeek-backed chat can keep the API key on the server:

```powershell
node server.mjs
```

Then visit `http://localhost:8000/`. The server reads `DEEPSEEK_API_KEY` from the ignored local `.env` file. Stop it with Ctrl+C. `index.html` and `index_3079e7 (2).html` remain standalone alternate versions.

## Style and Editing

Keep the page self-contained unless a change clearly benefits from shared files. Match the target file’s existing formatting: `index.html` is compact, while the other variants use indented markup and styles. Use semantic HTML, accessible names and focus states, responsive CSS, and descriptive identifiers. Keep JavaScript behavior close to the page features it controls. Avoid reformatting an entire large file for a focused change.

## Testing and Review

No automated test framework or lint command is configured. After changes, load the affected page in a browser and check console errors, key interactions, narrow and wide layouts, keyboard focus, and any visual states affected by the edit. Do not claim automated test coverage unless a test suite is added.

## Commits and Pull Requests

Git history is not available in this checkout, so no established commit convention could be confirmed. Use short imperative commit subjects, for example `Improve mobile navigation contrast`. Pull requests should explain the user-visible change, identify the HTML file edited, include before/after screenshots for visual changes, and note the manual browser checks performed. Link a related issue when one exists.

## Configuration and Secrets

Keep API keys and other credentials in local environment configuration; never paste their values into HTML, commits, screenshots, or pull request descriptions. The static page must call the local `/api/chat` endpoint; never put the DeepSeek key in browser code. Cerebra AI can discuss neurological symptoms and explain uploaded medical documents, but must not present a diagnosis as certain or delay emergency care. Appointment requests stay in browser memory and are not transmitted or confirmed. PDF parsing uses DeepSeek's Files API and may incur per-page API charges. If a credential is exposed, rotate it and remove it from tracked files and history as appropriate.
