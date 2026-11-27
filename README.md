# My Little Planner — starter app

This is a first working prototype of a personal planner PWA.

## Included
- Responsive sidebar with six starter sections.
- Add, rename, delete custom panels, and move panels up or down in the sidebar.
- Day, Week, Month, Agenda, Tasks, and Notes views.
- Task completion and deletion.
- Notes and daily writing autosaved in IndexedDB (with localStorage fallback).
- Search across saved task, note-title, and planner-writing content.
- Theme settings and JSON export/import backup.
- Portrait single-page layout and landscape two-page spread.
- PWA manifest and service worker for installability/offline app shell.

## Run locally
For a quick local preview, use a local web server (not `file://`):
- Python: `python -m http.server 8000`
- Then open `http://localhost:8000`

## Publish with GitHub Pages
1. Create a GitHub account and a new public repository, e.g. `my-little-planner`.
2. Upload all files in this folder to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose `main` and `/ (root)`, then Save.
6. Wait for the published URL shown in the Pages section.

## Install on iPhone
1. Open the published HTTPS URL in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Turn on Open as Web App if shown, then tap Add.

## Important prototype notes
- Planner data is stored locally in the browser on this device. Export JSON backups regularly.
- This prototype does not sync between devices. Cloud sync and secure accounts are a later phase.
- The landscape spread uses two complementary panels for each planner section. It is not a fixed PDF spread.
- The initial calendar is a visual monthly overview; event/task date integration can be expanded in the next development pass.
- The Google Fonts import needs internet access; system fonts remain as fallback.
