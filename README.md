# Habit Tracker Pro

Free mobile-first habit/task/mindset tracker. No account, backend, subscription or API key.

## Deploy using GitHub website
1. Create a **new public repository** named `habit-tracker-pro` at https://github.com/new.
2. Extract this ZIP on your device.
3. Upload the six files inside this folder (not the ZIP) to the repository root: `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
4. Commit the files to `main`.
5. Open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for the Pages URL shown there. It will resemble `https://YOUR-USERNAME.github.io/habit-tracker-pro/`.

## Android upload
Open github.com in Chrome, enable **Desktop site** if needed, create the repository, then Add file → Upload files. Upload extracted files and commit. Laptop is usually easier for selecting multiple files.

## Features
Dashboard, habit tracking, 7-day checkboxes, current streaks, task priorities/due dates/edit/delete, mood + notes, 14-day analytics, JSON export/import, responsive layout, PWA install/offline cache.

## Data limitation
Data is saved in localStorage in each browser. Phone and laptop do not auto-sync. Export a JSON backup on one and import it on the other. The service worker caches the app after its first successful online load.
