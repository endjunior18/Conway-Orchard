# Conway Orchard — iPhone PWA

This folder is a ready-to-host Progressive Web App version of the supplied orchard dashboard.

## Publish for free with GitHub Pages
1. Create a GitHub repository (for personal use, a private repository is fine, but GitHub Pages availability/visibility depends on your GitHub plan and repository settings).
2. Upload the **contents** of this folder to the repository's publishing root.
3. In the repository, open **Settings → Pages** and select deployment from the `main` branch and `/ (root)`.
4. Wait for GitHub Pages to provide the HTTPS website address.

A public GitHub Pages URL is accessible to anyone who has or discovers the URL. Do not put private journal content into the hosted HTML itself. The orchard records are stored in browser storage on the device.

## Install on iPhone
1. Open the published HTTPS address in **Safari**.
2. Tap **Share**.
3. Choose **Add to Home Screen** (if needed, scroll the share sheet).
4. Enable **Open as Web App** if that option appears, then tap **Add**.

## Saving and backups
- The dashboard continues to auto-save orchard data in browser `localStorage`.
- The app asks the browser to retain persistent storage when supported.
- The service worker caches the app shell for offline startup after the first successful online load.
- Use **Export JSON** regularly and save the backup in the iPhone Files app or iCloud Drive.
- To restore, use **Import JSON** and select the backup file.

IMPORTANT: Browser storage is local to the installed app's website origin and device. Deleting website data or removing the app may delete locally stored entries. Export backups regularly. This version does not sync entries between devices or to a cloud account.
