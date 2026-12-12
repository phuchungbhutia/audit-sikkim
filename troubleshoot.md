# Troubleshooting — AuditSikkim Portal

Every problem hit while building or running AuditSikkim Portal, with cause and the fix that shipped. Read this before debugging — most traps are environment-specific and repeat.

## 1. Setup & environment

### 1.1 README saved with a UTF-8 BOM and a duplicated title
- **Problem:** Problem: `README.md` began with `\ufeff# AuditSikkim Pro` printed twice, and badge URLs wrapped in angle brackets broke rendering.
- **Cause:** Cause: the file was assembled by concatenating an upload over itself in a Windows editor.
- **Fix:** Fix: rewrote the README as clean UTF-8 (no BOM, single title) in the standard template; see the rewritten file in this repository.

### 1.2 Hugo version drift between local, lint and deploy
- **Problem:** Problem: a site that builds locally can fail in the deploy workflow if Hugo versions differ.
- **Cause:** Cause: version was only pinned in the deploy workflow's download step.
- **Fix:** Fix: pin Hugo 0.128.0 extended in both `gh-pages.yml` and the new `lint.yml`; bump both together.

## 3. Build & typecheck

### 3.1 Hugo output (`public/`, `resources/`, `.hugo_build.lock`) committed to git
- **Problem:** Problem: generated HTML/CSS/JS and cache files were tracked, so source edits produced noisy diffs and stale output could be mistaken for source.
- **Cause:** Cause: no `.gitignore` existed; Hugo's defaults were committed on first upload.
- **Fix:** Fix: added `.gitignore` (`public/`, `resources/`, `.hugo_build.lock`) and untracked the generated files with `git rm -r --cached`; CI regenerates them on every deploy.

## 7. Publishing & repo

### 7.2 Generator page builds to the wrong URL
- **Problem:** Problem: historically `generator.md` did not land at `/generator/index.html` (see `TROUBLESHOOTING.md` for the full history).
- **Cause:** Cause: Hugo content/layout wiring for the terminal template.
- **Fix:** Fix: layouts and content were corrected (`fix: ensure generator.md builds to /generator/index.html`); the lint workflow now asserts both `index.html` and `generator/index.html` exist after a build.

### 7.3 No LICENSE
- **Problem:** Problem: repository had no license file despite a badge claiming one.
- **Cause:** Cause: initial-import hygiene gap.
- **Fix:** Fix: added the standard MIT LICENSE (Copyright 2026 phuchungbhutia).

---
*Last updated 2026-12-12 alongside the githubfixer repair pass. Add an entry whenever a problem costs more than 15 minutes to diagnose.*
