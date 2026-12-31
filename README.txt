MY 2027 LIFE DASHBOARD — PWA starter

Files:
- index.html: app UI and logic
- manifest.webmanifest: installable app metadata
- service-worker.js: basic offline shell caching
- icon-192.png / icon-512.png: app icons

Run locally:
Open index.html in a browser for a basic preview. PWA installation and service-worker features require HTTPS hosting (or localhost).

Suggested free personal hosting:
1. Create a GitHub account and a NEW PUBLIC repository named my-2027-life-dashboard.
2. Upload all files in this folder to the repository root.
3. In repository Settings > Pages, enable deployment from the main branch / root.
4. Wait for GitHub Pages to publish the site. Use the HTTPS URL it gives you.
5. On iPhone, open that URL in Safari > Share > Add to Home Screen. Enable Open as Web App if offered.

Important:
GitHub Pages is suitable for this personal static dashboard, but do not use it for sensitive transactions or put private personal data in the repository. App data is stored in localStorage in the browser, not in the repository. Export a JSON backup regularly. This version does not provide encrypted cloud sync or password protection.
