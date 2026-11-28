## Summary
<!-- Briefly describe what this PR fixes or improves and why. -->

## Related Issue / Discussion
<!-- Link any related GitHub Issue or Discussion (e.g., Fixes #12), or write N/A. -->

## Validation Checklist
<!-- If using an AI coding agent, ensure it followed AGENTS.md -->
- [ ] Ran `node --test test/*.test.mjs` locally (Node 20+) and confirmed **0 failures**
- [ ] If `src/css/app.css`, `src/js/*.js`, or `serviceWorker.js` changed: updated `?v=` query strings across HTML pages, bumped `CACHE_NAME` in `serviceWorker.js`, and updated matching assertions in `test/app-structure.test.mjs`
- [ ] If UI/CSS changed: verified layout & text legibility at `320×568` (narrow mobile), `375×812`, and `1440×900` in both **Light** and **Dark** themes with `0px` horizontal overflow
- [ ] If grade scales or formulas changed: included official university regulation reference and unit tests in `test/math.test.mjs`
- [ ] If FAQ text changed: kept visible `<details class="faq-item">` answers 1:1 in sync with `FAQPage` JSON-LD
