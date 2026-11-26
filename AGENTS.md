# Agent Guide

## Runtime & Verification
- Self-contained static Framer export (no `package.json`, build, lint, or type-check step).
- Local route-aware server: `python server.py` (`http://127.0.0.1:8787/`, optional port arg).
- Automated tests: `node --test test/work-card-guard.test.cjs test/route-links.test.cjs test/route-activation.test.cjs test/cms-compat.test.cjs test/page-metadata.test.cjs`.
- Verify UI/routing changes in a real browser against both local-root and `/seiya-digital-atelier` GitHub Pages prefix.

## Implementation & Git Boundaries
- Preserve static export structure and checked-in `assets/`; keep `work-card-guard.js` disabling narrow to its tested destinations; do not add dependencies or rewrite generated HTML/assets for unrelated changes.
- Use conventional commit prefixes (`fix:`, `docs:`). Never use reset/restore/clean or force-push; commit, merge, push, and deploy require explicit task authorization.
