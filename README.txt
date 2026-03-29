MotorParts Mobile Inventory

Files:
- index.html: the mobile inventory app
- manifest.json: install metadata for supported browsers
- sw.js: offline cache service worker
- icon-192.png, icon-512.png: app icons

How to use:
1. Open index.html in a modern browser.
2. Add parts, search inventory, and record stock movements.
3. Use Export JSON Backup regularly to keep a copy of your data.
4. Use Export CSV when you need a spreadsheet copy of your parts list.

Notes:
- Data is stored in local browser storage on the device.
- If you open the app directly as a file, the main inventory features work, but install/offline caching via service worker may require serving it over HTTP/HTTPS.
- For a full production app with multi-user sync, login, barcode scanning, and cloud backup, this can later be connected to a backend such as Firebase or Supabase.
