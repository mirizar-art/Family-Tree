# Mi árbol

A private, single-page family tree editor. It runs in the browser (built for Safari on iPad) and needs no server, account or build step.

**This repository is public. Never commit family data, backups and document packages (`*.json`, `*.zip`), GEDCOM files or documents here.** The site ships empty; `.gitignore` blocks those files.

- `index.html`: the whole application. Data lives in the browser's IndexedDB on the user's device. The content security policy (`connect-src 'none'`) stops the page from sending data in the background.
- `icono.png`: Home Screen icon.

Features: ascending tree with paternal and maternal sides, evidence grade for each parent link, person and relationship editing, short biographies, photos and documents attached to people, undo, backup and restore (JSON, or an uncompressed ZIP when there are attachments), document packages that merge without overwriting, GEDCOM import, and a FamilySearch link that opens a search for the selected person.

To run locally: `python3 -m http.server`, then open `http://localhost:8000`.
