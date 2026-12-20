# Mediaholic Recruitment System (case study)

A hiring platform built for **MediaHolic Agency** (Dubai). It takes candidates from the careers page through screening, tasks, interviews and offers, with HR working in a desktop app.

> The source code belongs to MediaHolic and stays private. This page describes the system and my part in it.

## The problem

HR ran hiring from a shared Google Sheet and WhatsApp. Applications, task deadlines, reviewer feedback and follow-ups were tracked by hand, and nothing stopped edits from breaking the sheet.

## What was built

| Part | Tech | What it does |
|---|---|---|
| Careers page | WordPress plugin (PHP, JS) | Job listings and the application form at mediaholic.ae/careers, plus a wp-admin Careers screen |
| API server | Node.js | Auth with tokens, roles for HR and reviewers, file uploads, backups, email, WhatsApp, data import and migrations |
| Desktop app | Electron + React (Vite) | HR's app on Windows: pipeline, candidate profiles, reviewer feedback, interviews. Updates itself |
| Automations | Google Apps Script | Intake, task sending, follow-ups, WhatsApp auto-marking, reviewer access, exports |
| CI / release | GitHub Actions | Runs the API tests on every push; a version tag builds the installer and publishes it |

## Highlights

- Moved the system off a fragile spreadsheet onto its own API and database without losing history (importer and go-live switch)
- Role-based access so outside reviewers see only the candidates assigned to them
- Automatic desktop updates through electron-updater
- Test suites for auth, security, imports and interviews, run in CI

## My role

Designed and built the system end to end: WordPress plugin, Node.js API, desktop app, Apps Script automations and the release pipeline.

## Screenshots

Candidate names and salaries are blurred.

**Pipeline**: every candidate from new application to hire, with overdue tasks flagged
![Pipeline](pipeline.png)

**Dashboard**: hiring funnel, applications by month and results per position
![Dashboard](dashboard.png)

**Careers page**: HR chooses which roles show on the website and edits each job page
![Careers page](careers-page.png)

**System**: scheduled automations, nightly backups, health checks and self-updating app
![System](system.png)
