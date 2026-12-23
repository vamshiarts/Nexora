# NEXORA V3.4.2 — My Daily Routine

A mobile-first Progressive Web App for personal planning, goals, tasks, habits, finance, assets, liabilities, reminders, ideas and media.

## Deploy to GitHub Pages
1. Extract this ZIP.
2. Upload **all files inside `NEXORA_V3`** to the root of your existing `Nexora` repository (replace the older versions).
3. Commit the changes to the `main` branch.
4. In repository Settings → Pages, keep **Deploy from a branch**, `main`, and `/(root)`.
5. Open `https://vamshiarts.github.io/Nexora/` after GitHub Pages finishes deploying.
6. On Android Chrome, open the live URL, use Chrome menu → **Add to Home screen** / **Install app**.

## V3.4.2 additions
- My Routine inside Planner, with Home Day and Field Day templates.
- Editable activities, time blocks, ordering, per-activity alarms, task/goal/habit links and weekday/weekend recurrence.
- Home Day nap setting (30 or 90 minutes); the later afternoon blocks adjust automatically for the 90-minute option.
- Start, Complete, Skip and Reschedule actions, actual start/end capture, daily adherence and daily review notes.
- Home dashboard Today’s Routine card with current/next activity, completion and up to three pending priority tasks.
- Routine activity summaries are included in Planner/All reports for dates with saved routine records.
- Routine data is added under the existing `nexora_data` object; existing task, finance, habit, goal, schedule and media stores are retained.

## V3.4 additions
- Ideas & Notes: pinned notes, idea/plan type, status, target date, next action, steps and needs/resources.
- Voice notes: record and play voice notes attached to ideas using the device microphone.
- My Album: add and view photos, videos and audio. Media files are stored locally in IndexedDB; individual items can be downloaded or deleted.
- Hybrid album approach: store media on this device and optionally save an external shared folder URL (for example a cloud-drive folder). Uploading to the cloud is manual in this release; this app does not directly upload to Google Drive/OneDrive.
- Alarm engine: in-app sound, vibration, reminder overlay, snooze and dismiss; configurable alarm sound and volume; notification permission and diagnostics.

## Alarm limitations — important
- Routine and local alarm checks run while the NEXORA page is open and active; checks may be delayed by Android/browser background throttling. Android/browser background throttling can delay alarms when the app is in the background.
- Browser notifications may work in the background if permission is granted, but this build does **not** provide guaranteed scheduled alarms after the app is fully closed, the phone is restarted, or the browser is force-stopped.
- Reliable closed-app push alerts require a push-notification backend and server-side scheduling, or a native Android app with Android alarm/notification APIs. This GitHub Pages-only build has no backend.
- For best results, allow Chrome notifications, allow notifications for the installed NEXORA PWA, and review Android battery restrictions. Test sound from Settings while the app is open.

## Data and backup
- Tasks, notes, settings and records are stored in browser localStorage.
- Photos, videos and audio are stored separately in IndexedDB on this device. They are **not included** in the JSON data backup in this release. Download important media individually from My Album and keep a separate copy.
- Clearing site data, uninstalling the PWA, or changing browser profile can remove local data and media. Export JSON backups regularly.
- The PIN is an access lock, not encryption. Do not store passwords, bank credentials or other secrets.
- This app does not connect to banks or cloud storage accounts.
