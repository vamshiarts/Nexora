# NEXORA V3.3 — by Vamshi Arts

NEXORA is a mobile-first personal operating system for tasks, hourly planning, reminders, habits, goals, finance, assets and liabilities.

## V3.3 updates
- Added the VA triangle mark with Core Orbit, Ascend, North Star and Life Matrix symbols as the app identity.
- Added “by Vamshi Arts” to the header and About NEXORA.
- Task entries with a start time now create/update a linked Planner schedule record. Editing the task updates that schedule record; removing its time removes the linked schedule entry.
- Planner Schedule entries of type “Task” also create a linked task record.
- Fixed hourly planner display so activities appear in every hour they overlap, including half-hour start times.
- Uses the device's local calendar date (India/IST when the device timezone is set to India) instead of UTC date strings.
- Checks for midnight rollover every 30 seconds and refreshes the current-day view at 00:00 local time.
- Updated service-worker cache version so GitHub Pages can receive the new app files.

## Deploy to GitHub Pages
1. Extract this ZIP.
2. Upload **all files inside `NEXORA_V3`** to the repository root (not the containing folder).
3. Commit the changes to the branch/folder configured in GitHub Pages.
4. Open the Pages URL. If an older version remains, close the installed PWA/browser tab, then reopen the site after the service worker updates. If needed, clear the site's cached data once.

## Data
App records are stored locally in the browser. Export a JSON backup regularly. Browser notifications require permission and may not fire reliably when the browser/PWA is fully closed; this version does not create native Android clock alarms.


V3.3.2 icon refresh: the Android launcher icon uses the new versioned 192px and 512px PNG files in the manifest. The app header intentionally remains text-only. After deploying, remove the old NEXORA home-screen shortcut/app and install it again from Chrome to replace Android launcher icon metadata.
