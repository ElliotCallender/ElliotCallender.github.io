# Repository Notes for Agents

## Site Structure
- `content/` holds the hand-editable HTML body fragments and static assets (`content/static/`).
- `docs/` holds the generated full HTML pages served by GitHub Pages.

## Missing / Gitignored Build Tools (`tools/`)
`tools/` (including `tools/build_site.py`) is listed in `.gitignore` and therefore only exists in the owner's local checkout—it will not be present in fresh clones.

### Important before running `tools/build_site.py`
The **Why Misaligned AI Is Dangerous** page (`content/ai-danger.html` → `docs/ai-danger.html`), its **AI Danger** top-level nav link across `docs/`, and the **Rationality** page (`content/rationality.html` → `docs/rationality.html`, linked from `content/bio.html`, not in top-level `NAV`) were added manually without updating `tools/build_site.py`.

If you are working in a checkout that has `tools/build_site.py`, update it **before** rebuilding so it does not overwrite or drop these pages/nav links:
1. Add `("AI Danger", "ai-danger.html")` to `NAV` (after `Confusion`).
2. Add a build step that renders `content/ai-danger.html` to `docs/ai-danger.html` with page title `"Why Misaligned AI Is Dangerous"` and heading `<h2>Why Misaligned AI Is Dangerous</h2>`.
3. Add a build step that renders `content/rationality.html` to `docs/rationality.html` with page title `"Rationality"` and heading `<h2>Rationality</h2>` (with no active `NAV` item).
