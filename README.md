# Rolebook

A private, local-first personal ATS tracker. This is a dependency-free HTML, CSS, and JavaScript MVP, so it can run without a package install, backend, account, or AI API key.

## Run it

Open `index.html` in a modern browser. For a local server, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## What works

- Add, edit, duplicate, and remove CV versions. Plain text import is supported up to 1 MB; PDF and DOCX text can be pasted after extraction. Always review pasted/imported text before saving.
- Add and edit applications with stage, job description, source URL, location, work mode, salary, deadline, next action, contact, and notes.
- Search and filter applications; switch between a list and stage board.
- Compare saved CV text with a job description. The report shows a configurable weighted estimate, direct term evidence, missing or partial terms, and the scoring method.
- Browse a general technology role skills guide.
- Set a weekly application intention, toggle a dark theme, export all data as JSON, and restore a JSON backup.

## Privacy and storage

All records are kept in this browser profile using `localStorage`. The site makes no network requests and has no AI provider connection. Your CV text, notes, job descriptions, and reports stay on this device, but another person using the same browser profile can view them. Clearing site data or losing the device can remove your records. Export a JSON backup regularly and store it somewhere private.

The scoring report is a simple heuristic based on term coverage and text signals. It can miss synonyms and context, and is not a hiring probability or outcome prediction. It does not infer qualifications or automatically change a CV. Validate every finding yourself. AI drafting, reminders/calendar integration, authentication, server-side PDF/DOCX parsing, database migrations, and multi-device sync are not connected in this local MVP.

## Structure

- `index.html` — semantic application shell
- `styles.css` — responsive light/dark interface
- `app.js` — local data model, UI, tracker flows, heuristic comparison, skills guide, backup/restore

## Deployment notes

This build is intended for local personal use. Do not deploy it as a shared multi-user service: it has no authentication or server-side access controls. A hosted version that stores personal records should add authenticated user scoping, server-side validation, private file storage, migrations, rate limits, and secure secret management before launch. No secrets or provider keys belong in browser JavaScript.
