# Repository Guidelines

## Project Structure & Module Organization
- `index.html` hosts the full app: semantic HTML markup, Tailwind CDN styles, and the vanilla JS logic that handles prompt splitting, language persistence, and modal state.
- Keep UI copy inside the `translations` object grouped by locale (`es`, `ca`, `gl`, `eu`, `en`). When adding languages, mirror every key (including nested `deferredInstructions`) to avoid runtime fallbacks.
- Reuse the helper functions already defined (for example `splitText`, `generateDeferredFragments`, `renderFragments`) instead of duplicating logic when extending behaviours.

## Build, Test, and Development Commands
- `python -m http.server 8000` — serve the static site locally from the repository root for cross-browser testing.
- `npx serve .` — alternative lightweight static server if Node.js tooling is preferred.
- Open `index.html` directly in a browser for quick UI checks; disable cached assets to ensure Tailwind CDN changes are reflected.

## Coding Style & Naming Conventions
- Follow the existing 4-space indentation in HTML, JS, and embedded CSS. Keep attribute lists aligned to aid diff reviews.
- Prefer `const` for DOM references and helper constants; use `let` only where reassignment is required (see `currentLanguage`).
- Maintain camelCase for function names and event handlers, and descriptive uppercase snake case for constants (`COPY_BUTTON_BASE_CLASS`).
- When updating Tailwind classes, group utilities by layout → spacing → colors to match current order and keep dark-mode variants coupled with their base class.

## Testing Guidelines
- Manual QA: verify prompt splitting at different lengths (under limit, at limit, overflow) and both immediate and deferred modes.
- Confirm language switching updates all UI strings, localStorage persistence, and that unsupported locales fall back gracefully.
- Exercise copy buttons and tab navigation with keyboard focus to ensure accessible states remain intact.

## Commit & Pull Request Guidelines
- Use Conventional Commit prefixes (e.g., `feat:`, `fix:`, `docs:`) with concise, present-tense descriptions. Reference issue IDs when available.
- Describe user-facing changes, testing performed, and localization updates in the PR body. Attach before/after screenshots or GIFs for notable UI adjustments.
- Keep PRs scoped: isolate content updates, logic changes, and styling tweaks into separate commits when practical.

## Localization & UX Notes
- Update help text and deferred-instruction strings in every locale block together; run a quick regression in each language to confirm typography and layout still fit.
- Any new persistent setting should use a dedicated key and wrap `localStorage` access in `try/catch`, matching the defensive pattern already used.
