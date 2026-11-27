# My Little Planner — Phase 1 sage planner-book foundation

This is a first working prototype of a personal planner PWA.

## Included
- Responsive sidebar with six starter sections.
- Add, rename, delete custom panels, and move panels up or down in the sidebar.
- Day, Week, Month, Agenda, Tasks, and Notes views.
- Task completion and deletion.
- Notes and daily writing autosaved in IndexedDB (with localStorage fallback).
- Search across saved task, note-title, and planner-writing content.
- Sage-first theme settings and JSON export/import backup.
- Planner-book visual treatment with persistent right-edge navigation tabs.
- Subtle page-turn transitions and responsive single-/two-page layouts.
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
- Cloud synchronization, secure accounts, external calendar connections and reliable scheduled push reminders are not implemented in Phase 1.
- The landscape spread uses two complementary interactive panels for each planner section. Phase 1 establishes the book-style foundation; later phases will expand the page layouts and interaction model.
- The initial calendar is a visual monthly overview; event/task date integration can be expanded in the next development pass.
- The Google Fonts import needs internet access; system fonts remain as fallback.
