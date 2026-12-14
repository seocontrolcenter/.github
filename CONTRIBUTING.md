# Contributing to SEO Control Center

Thank you for helping build **SEO Control Center**!

## Engineering Principles
- **Zero-bloat architecture:** PHP 8.5+ with strict types, PDO, PSR-7, and native modern web standards (HTML5 `<dialog>`, `<details>`, `<progress>`, CSS `light-dark()`, vanilla ES modules).
- **Tenant & security first:** Every database query on tenant-owned tables must be scoped by `workspace_id`. Never trust external SEO data (crawled HTML, SERP snippets, backlink anchors, GSC queries) as executable HTML, CSV formulas, or LLM instructions.
- **Accessible, clean UI:** Follow WCAG AA contrast in both Light and Dark modes, visible `:focus-visible` outlines, native semantic controls (`<button>`, `<a>`, `<label>`), and `prefers-reduced-motion` support.

## Local Development Workflow
1. Fork the repository and create a focused branch from `main` (e.g., `feat/...` or `fix/...`).
2. Write or update tests for your changes (unit, HTTP, and tenant-isolation tests where applicable).
3. Run quality checks before opening a pull request:
   - `composer test` / `vendor/bin/phpunit`
   - `vendor/bin/phpstan analyse` (Level 8)
   - `node tests/Ui/assistant-format.test.mjs` (when touching frontend JS)
4. Open a Pull Request referencing the related issue (`Closes #<id>`).

## Issue & PR Labels
Use the organization label taxonomy (`type:*`, `priority:*`, `area:*`, `status:*`) so issues stay easy to triage across all milestones.
