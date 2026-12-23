# Life OS 2027

A local-first personal productivity dashboard for iPad and desktop. Built as a static web app for GitHub Pages.

## Features
- Nine-domain ornamental mandala with editable progress
- Daily task list and completion pulse
- Quick capture and searchable-by-browser knowledge vault (initial release stores notes locally)
- Weekly reflection prompts
- Responsive iPad layout and standalone web-app manifest
- Service-worker caching for offline app shell

## Privacy and storage
User-entered tasks, notes, progress and reviews are stored in the browser's localStorage on the device. They are not committed to this repository or sent to a server. Clearing website data can erase them. Export/backup and cross-device sync are not included in this initial release.

## Publish with GitHub Pages
In repository Settings → Pages, choose **Deploy from a branch**, select **main** and **/(root)**, then Save. The app will be published at:
https://ashwaxthama-create.github.io/ArchRa/

After publication, open the URL in Safari on iPad → Share → Add to Home Screen → enable Open as Web App → Add.

## Release 2.1 storage and backup
- Structured app state is stored in IndexedDB in the current browser profile.
- On first load, the app attempts a one-time migration from the previous `localStorage` key `lifeos-2027-v1`.
- Use Data → Export backup to download a JSON snapshot. Restore replaces the current local dataset after confirmation.
- Backups are manual. No cloud sync or automatic backup is provided.
- Keep exported backups private; the app source repository should not contain personal records.

## Offline note
Open the app once while online to install the service worker and cache the app shell. Data is device-local and remains available offline in the same browser profile.
