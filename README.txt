SHRAV CRICKET ACADEMY — Starter Web App

FILES
- index.html: app interface and functionality
- manifest.webmanifest + sw.js: installable/offline PWA support

RUN
1. Unzip this folder.
2. Open index.html in a modern browser to preview (some install/offline features require hosting over HTTPS).
3. For a free public link, create a Netlify account and use Add new site > Deploy manually, then drag the unzipped folder into the upload area.
4. Open the resulting HTTPS link on your phone; use the browser menu > Add to Home Screen / Install app.

IMPORTANT DATA & PRIVACY LIMITS
- This is a zero-cost local-first starter. Records are stored in that browser/device's local storage.
- Export backup regularly using the Export backup button. Browser data can be lost if site data is cleared.
- This version does NOT yet provide secure separate Admin/Coach/Parent accounts, cloud sync, or private parent-only access. The Parent view is a preview on the same device and must not be shared as a secure portal.
- To add real multi-device accounts and private parent access, connect a backend such as Supabase or Firebase and configure authentication + database security rules. That setup needs a project owned by the academy; free tiers may be sufficient for a small pilot but limits can change.
