WINGER PRO 2.0 — INSTALLABLE WEB APP

Files:
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline app shell
- icon-192.png and icon-512.png: home-screen icons

IMPORTANT:
An iPhone requires the app to be hosted at an HTTPS address before Safari can add it to the Home Screen. Opening index.html directly from Files is not enough for full PWA installation.

Quick deployment:
1. Create a private repository on GitHub and upload all five files (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png).
2. In the repository, open Settings > Pages.
3. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub Pages to publish the HTTPS site.
5. On iPhone, open the published HTTPS address in Safari.
6. Tap Share > Add to Home Screen > Add.

Security and limitations:
- App data is encrypted locally using AES-GCM with a key derived from your password using PBKDF2.
- Your password is not stored. If you forget it, the encrypted data cannot be recovered.
- Data is not synced to another device. Export a backup from inside the app and store it securely.
- Browser storage can be cleared by device/browser cleanup. Export backups regularly.
- Reminder checks run while the app is open; background notifications are not guaranteed by this prototype.
- Use HTTPS. Do not publish personal data in the repository; the repository contains only the app code.
