# Life OS 2027

A local-first personal productivity dashboard for iPad and desktop. Built as a static web app for GitHub Pages.

## Features
- Eight life pillars and editable progress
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

## Offline note
Open the app once while online to install the service worker and cache the app shell. Data is device-local and remains available offline in the same browser profile.
