# NEXORA — fixed deployment package

This package fixes a JavaScript startup error that prevented the interface from rendering. It keeps the Planner, reminders, section reports, Word export, print-to-PDF, CSV and JSON backup features.

## Update the existing GitHub repository
1. Download and extract this ZIP.
2. Open `vamshiarts/Nexora` on GitHub and make sure you are on the `main` branch.
3. Upload the **contents** of the extracted folder to the repository root (not the folder itself).
4. Replace the existing `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and `README.md` when GitHub asks.
5. Commit the changes to `main`.
6. Wait for GitHub Pages to finish deploying, then open `https://vamshiarts.github.io/Nexora/` and refresh.

The startup fix removes references to two report-export function names that did not exist. Those references caused a `ReferenceError` before `nav()` and `render()` could run, explaining the blank page.

Data remains in this browser's local storage. Export a JSON backup before changing versions or clearing site data.
