# NEXORA v3 — Personal Operating System

## Included
- Tasks can optionally include a start time. A timed task is also added to the Planner automatically.
- Planner and Reminders use the same editable schedule record. Date, start/end time, category/type, reminder lead time, alarm toggle and notes can be changed.
- Reminders can request browser notification permission. While the app is open, it checks due reminders and can issue a notification and vibration.
- Goals support Short-term / Long-term / Ongoing classification and a target date.
- Liabilities support Short-term / Long-term classification and a target closure date.
- PIN lock uses a fully opaque screen.
- Removed the quote-rotation caption.
- Existing local data schema is retained and new fields are additive.

## Deploy to GitHub Pages
1. Open the `vamshiarts/Nexora` repository.
2. Before replacing files, export a NEXORA JSON backup from the app.
3. In the repository root (`main` branch), upload and commit all five files in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `README.md`. Replace existing files when GitHub asks.
4. Keep GitHub Pages configured to deploy from `main` and `/ (root)`.
5. Open `https://vamshiarts.github.io/Nexora/` and refresh. If the old version remains cached, close the installed app/browser tab and reopen; then clear only the site's cached files if necessary. Do not clear site storage unless you have a backup.

## Alarm limitations
Browser notifications require permission. NEXORA can check reminders while the app is open or active; Android may delay background timers, and a static GitHub Pages app cannot guarantee exact-time alarms when Chrome is fully closed or the phone restricts background activity. For critical renewals, EMIs or appointments, also create a native Android Clock/Calendar alarm. No reminder is sent to a remote server and no cloud sync is included.

## Data and privacy
Data is stored in this browser's local storage. The PIN is a screen lock, not encryption. Export backups regularly and keep them private.
