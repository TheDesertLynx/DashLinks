# DashLinks — Dash Site Wizard

Static build of the Dash Site Wizard, hosted with GitHub Pages at:

https://thedesertlynx.github.io/DashLinks/

Files:
- `index.html` — wizard UI (snapshot / auto-sync Yappr import, link editor, palette, download, Dash.Site publishing).
- `assets/dash-sites-publish.js` — browser client bundle: Dash Platform SDK, Dash.Site publish client, pure-JS wallet App Connect crypto, QR helpers, and browser-side Yappr profile reader.

GitHub Pages cannot run the local helper's `/api` endpoints, so the wizard falls back to reading the public Yappr/DashPay profile directly from Dash Platform mainnet in the browser. Wallet sign-in and publishing run client-side in the same bundle. HTTPS is required for `crypto.subtle`, which GitHub Pages provides.

To rebuild the bundle, run `node build-publish-client.mjs` in `/home/manuelote/dash-site-wizard` and copy `vendor/dash-sites-publish.js` here as `assets/dash-sites-publish.js`.
