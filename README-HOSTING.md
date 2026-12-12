# AI Fuel Scout — web version (install on iPhone via Safari)

This folder is a complete standalone web app. No build step, no server code,
no accounts. All data (pool, drops log, API keys) stays in the phone
browser's local storage.

## Put it online (pick one, all free)
A storage link (Google Drive / Dropbox file link) will NOT work: those serve
a preview page, not a website. You need a static web host over HTTPS:

1. **Netlify Drop** — app.netlify.com/drop — drag this folder onto the page,
   get an https URL. (Account needed to keep the site permanently.)
2. **Cloudflare Pages** — dash.cloudflare.com → Workers & Pages → Create →
   Pages → Upload assets → upload this folder.
3. **GitHub Pages** — put these files in a repo, Settings → Pages → deploy
   from branch. URL: https://<user>.github.io/<repo>/

## Install on the iPhone
1. Open the https URL in Safari.
2. Share button → **Add to Home Screen** → Add.
3. The Fuel Scout icon opens full-screen. It works offline after first load
   (service worker caches the app; key tests still need network).

## First connect — credentials
- Provider API keys: added inside the app, one per provider, in the claim
  flow (Discover → provider → open official key page → paste key → Test →
  Save). Keys never leave the phone except the provider's own test request.
- Google / Dropbox / Notion service credentials are NOT used by this web
  version. Drops are download/share of `fuel_<provider>.json` /
  `remove_<provider>.json` in the exact native contract.

## Limits vs the native iOS app
- Keys are in browser local storage, not the iOS Keychain.
- No background morning check or push notifications (web platform limit);
  expiry warnings show when you open My Pool.
- Some providers block browser key-test calls (CORS); the app says
  "could not confirm" and lets you save as unverified rather than faking it.
- Catalog is curated data (Dec 2026); update `CATALOG` in index.html when
  providers change free limits.
