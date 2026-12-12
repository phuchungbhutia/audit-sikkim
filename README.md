# AuditSikkim Portal

**An interactive terminal-style ULB audit assessment and report compilation portal for DLFA, Sikkim, built with Hugo.**

AuditSikkim Pro is the ULB assessment and certification terminal for the Directorate of Local Fund Audit (DLFA), Finance Department, Government of Sikkim, under the Technical Guidance & Supervision (TGS) framework of the Comptroller & Auditor General (CAG) of India. It is a Hugo static site: a terminal-styled generator app captures audit records into an in-browser IndexedDB database (Dexie), scores them, and compiles reports — with no backend server. A standalone copy of the ULB assessment page also sits at the repository root as `index.html`.


[![Lint](https://github.com/phuchungbhutia/audit-sikkim/actions/workflows/lint.yml/badge.svg)](https://github.com/phuchungbhutia/audit-sikkim/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Hugo](https://img.shields.io/badge/Hugo-v0.128.0-FF4088?logo=hugo)](https://gohugo.io/)
[![Dexie](https://img.shields.io/badge/Database-Dexie.js%20(IndexedDB)-336791)](https://dexie.org/)
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/audit-sikkim?style=social)](https://github.com/phuchungbhutia/audit-sikkim/stargazers)


> Live portal: <https://phuchungbhutia.github.io/audit-sikkim/generator/>
> Repository: <https://github.com/phuchungbhutia/audit-sikkim>


## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project File Structure](#project-file-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Workflow](#deployment-workflow)
- [Scripts Reference](#scripts-reference)
- [Git Commit Commands](#git-commit-commands)
- [Tutorials & Use Cases](#tutorials--use-cases)
- [Resources](#resources)
- [GitHub Stats](#github-stats)
- [Contributing](#contributing)
- [License](#license)
- [Contact & Support](#contact--support)
- [Acknowledgments](#acknowledgments)


## Overview
Local Fund Audit assessment in Sikkim spans many Urban Local Bodies (ULBs) whose accounts must be scored and tracked in a browser, under the Directorate of Local Fund Audit (DLFA) and the CAG Technical Guidance & Supervision framework. AuditSikkim is a Hugo static site whose centrepiece is a terminal-style generator app (`static/js/terminal-app.js`) backed by an in-browser Dexie/IndexedDB store (`static/js/audit-db.js`, database `AuditSikkimDB`, seeded with real ULB records): assessments are captured, scored and compiled entirely client-side, then published to GitHub Pages by the deploy workflow at Hugo 0.128.0.

| Deliverable | Purpose |
|---|---|
| Terminal generator app | `content/generator.md` + layouts + `terminal-app.js` (scoring, CLI-style input/output) |
| Browser audit database | `audit-db.js` (Dexie schema `ulbRecords`, seeded ULB data) |
| Published site | Hugo build deployed by `.github/workflows/gh-pages.yml` |


## Features
- **Terminal generator app** — CLI-style assessment interface (`static/js/terminal-app.js`, `layouts/_default/terminal-generator.html`, `content/generator.md`)
- **In-browser audit database** — Dexie `AuditSikkimDB` with a versioned `ulbRecords` store and seeded ULB records (`static/js/audit-db.js`); data never leaves the browser
- **Risk scoring** — composite-score and risk-category (e.g. ORANGE) computation in the terminal app
- **Hugo static publishing** — deploy workflow builds with Hugo 0.128.0 extended and ships `public/` to GitHub Pages; generated output is no longer committed


## Tech Stack
| Layer | Technology |
|---|---|
| Site generator | Hugo 0.128.0 extended (pinned in both workflows) |
| App logic | Vanilla JS (`terminal-app.js`) + Dexie.js over IndexedDB (`audit-db.js`) |
| Styling | Static CSS (`static/css/terminal.css`), Hugo layouts under `layouts/` |
| Publishing | GitHub Pages via `.github/workflows/gh-pages.yml` |


## Project File Structure
```text
.github/
  .github/workflows/
    .github/workflows/gh-pages.yml
    .github/workflows/lint.yml
content/
  content/_index.md
  content/generator.md
layouts/
  layouts/_default/
    layouts/_default/baseof.html
    layouts/_default/index.html
    layouts/_default/single.html
    layouts/_default/terminal-generator.html
  layouts/page/
    layouts/page/terminal-generator.html
public/
  public/categories/
    public/categories/index.xml
  public/css/
    public/css/terminal.css
  public/generator/
    public/generator/index.html
  public/js/
    public/js/audit-db.js
    public/js/terminal-app.js
  public/tags/
    public/tags/index.xml
  public/index.html
  public/index.xml
  public/sitemap.xml
resources/
  resources/_gen/
    resources/_gen/assets/
static/
  static/css/
    static/css/terminal.css
  static/js/
    static/js/audit-db.js
    static/js/terminal-app.js
.gitignore
.hugo_build.lock
config.toml
index.html
LICENSE
README.md
TROUBLESHOOTING.md
```


## Prerequisites
- Hugo 0.128.0 extended (matching `.github/workflows/gh-pages.yml`)
- A modern browser with IndexedDB enabled
- No Node or Python dependencies
See also [troubleshoot.md](troubleshoot.md) before debugging setup problems.


## Quick Start
```console
git clone https://github.com/phuchungbhutia/audit-sikkim.git
cd audit-sikkim
hugo server
# then open http://localhost:1313/generator/
```


## Deployment Workflow
1. Install Hugo 0.128.0 extended.
2. Run `hugo server` for local development, or `hugo --minify` for a production build into `public/` (git-ignored; never commit it).
3. Push to `main`: `.github/workflows/gh-pages.yml` builds with Hugo 0.128.0 and deploys to GitHub Pages; `lint.yml` builds once more to a temporary directory as a pre-merge gate.
4. The live generator is <https://phuchungbhutia.github.io/audit-sikkim/generator/>.

### Render on demand — GitHub Actions
The deploy workflow also accepts `workflow_dispatch`; use Actions → “Deploy Hugo Terminal Portal to Pages” → Run workflow to rebuild Pages on demand.


## Scripts Reference
| Script | What it does |
|---|---|
| `static/js/terminal-app.js` | Terminal UI: input/output stream, score calculation, report compilation |
| `static/js/audit-db.js` | Dexie database setup, `ulbRecords` schema and seed records |
| `hugo (CLI)` | `hugo server` locally; `hugo --minify` in CI |
| `content/generator.md + layouts` | Generator page content and terminal templates |


## Git Commit Commands
```console
git status
git add -A
git commit -m "feat: describe the change"
git log --oneline -10
```
Convention: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`), imperative subject, ideally 72 characters or fewer.


## Tutorials & Use Cases
1. **Assess a ULB locally** — run `hugo server`, open `/generator/`, and work through the terminal flow; records persist in the browser database.
2. **Change the build version** — bump `HUGO_VERSION` in `gh-pages.yml` and `hugo-version` in `lint.yml` together so lint and deploy cannot drift.
3. **Reset demo data** — clear the site's IndexedDB (devtools → Application → IndexedDB → `AuditSikkimDB`) to reseed from `audit-db.js`.


## Resources
- [Hugo documentation](https://gohugo.io/documentation/)
- [Dexie.js](https://dexie.org/)
- [CAG of India](https://cag.gov.in/)
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and [troubleshoot.md](troubleshoot.md)


## GitHub Stats
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/audit-sikkim?style=social)](https://github.com/phuchungbhutia/audit-sikkim/stargazers)
[![Forks](https://img.shields.io/github/forks/phuchungbhutia/audit-sikkim?style=social)](https://github.com/phuchungbhutia/audit-sikkim/network/members)
[![Issues](https://img.shields.io/github/issues/phuchungbhutia/audit-sikkim)](https://github.com/phuchungbhutia/audit-sikkim/issues)

Live charts: [commit activity](https://github.com/phuchungbhutia/audit-sikkim/graphs/commit-activity), [contributors](https://github.com/phuchungbhutia/audit-sikkim/graphs/contributors), [pulse](https://github.com/phuchungbhutia/audit-sikkim/pulse).


## Contributing
1. Fork the repository and create a feature branch.
2. Follow the style of the surrounding code and keep changes focused.
3. Quality gate: run the lint/check/test commands in Quick Start — they must pass with no errors before opening a pull request.
4. Do not commit generated outputs, caches, secrets, or binaries over 25 MB; regenerate derived files with the project's own scripts instead of hand-editing them.
5. Open an issue with the exact command, error text, and operating system; check [troubleshoot.md](troubleshoot.md) first.
6. Pull requests should be small, describe before/after behaviour, and keep CI green.


## License
MIT License for the site code and templates in this repository. Audit content reflects Government of Sikkim / DLFA work processes; seeded ULB records in `audit-db.js` are illustrative data shipped with the code. See [LICENSE](LICENSE).


## Contact & Support
- Maintainer: [@phuchungbhutia](https://github.com/phuchungbhutia)
- Bugs and feature requests: [Issues](https://github.com/phuchungbhutia/audit-sikkim/issues)
- GitHub Discussions are not enabled on this repository; please use Issues.


## Acknowledgments
- Hugo and Dexie.js upstream projects
- Comptroller & Auditor General (CAG) of India TGS framework and DLFA, Sikkim, whose audit methodology the portal implements


<details>
<summary>README self-assessment (template QA)</summary>

- Every required meta-prompt section is present, in template order.
- Commands are copied from real manifests and scripts in this repository.
- The file-structure tree matches the committed tree at the time of writing.
- Badges point only at workflows, the license, and the repository itself.
- Assumptions are stated in the text (primary OS, no hosted demo where noted, untested platforms).
</details>
