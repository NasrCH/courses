# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Courses Duo": a two-phone shared grocery list PWA. One `index.html` (inline CSS + one ES module script), a service worker, a web manifest, and a Cloudflare Worker that sends FCM push notifications. No framework, no bundler, no package.json, no tests, no linter. Firebase SDK is loaded from the gstatic CDN (v10.7.1, pinned in both `index.html` and `sw.js`; keep them in sync).

UI strings, comments and `NOTIFICATIONS.md` are in French. Keep new UI strings in French to match; code identifiers and new docs in English.

Vocabulary mismatch to keep in mind: the UI says **magasin** (store) for what the data model and code call `category`, and **rayon** (store aisle) for what the code calls `theme`. Do not rename the Firestore fields; both phones must stay compatible across deploys.

## Commands

There is no build step. Edit files and deploy.

```bash
# Serve locally. The app hardcodes the /courses/ path (manifest scope, SW registration,
# cache URLs), so serve from the PARENT directory so that http://localhost:8000/courses/ resolves.
cd /home/nasrc/Nasr && python3 -m http.server 8000

# Deploy the static app: push to main. Hosted on GitHub Pages at <user>.github.io/courses/
# (the repo name is the path prefix, hence /courses/ hardcoded everywhere).
git push origin main

# Deploy the notification Worker
cd cloudflare-worker && wrangler deploy

# One-time Worker secrets (never commit them; see NOTIFICATIONS.md for where to get them)
cd cloudflare-worker && wrangler secret put SERVICE_ACCOUNT_EMAIL
cd cloudflare-worker && wrangler secret put SERVICE_ACCOUNT_PRIVATE_KEY
```

Service workers only register on `localhost` or HTTPS. Push notifications cannot be tested from a plain local server without the deployed Worker URL.

## Architecture

Two independent data paths fan out from a phone that adds an item:

1. **Firestore live sync** (`index.html`): every client holds an `onSnapshot` on the `courses` collection ordered by `createdAt`. The snapshot handler re-renders the whole list from `allDocs` and, after the first load, diffs doc ids against `knownIds` to toast/notify about items whose `deviceId` is not this device's.
2. **Push when the app is closed** (`index.html` -> `cloudflare-worker/worker.js` -> FCM -> `sw.js`): after `addItem` writes to Firestore it POSTs `{itemName, catName, senderDeviceId}` to `WORKER_URL`. The Worker mints a Google OAuth token from a service account JWT (WebCrypto RS256), reads `fcm_tokens` via the Firestore REST API, sends an FCM HTTP v1 message to every device except the sender, and best-effort deletes tokens FCM reports as `UNREGISTERED`/`INVALID_ARGUMENT`. `sw.js` shows the notification via `onBackgroundMessage`.

### Firestore data model (single collection `courses`, no auth, open rules)

| `type` field | Fields | Meaning |
|---|---|---|
| `category` | `name` (uppercased), `createdAt` | A list section |
| `item` | `name`, `category` (category name, not id), `checked`, `deviceId`, `createdAt`, optional `theme` | An entry under a category |
| absent | `name`, `checked`, `createdAt` | Legacy items from before categories; rendered under a synthetic "DIVERS" block |

Items reference categories by **name string**, so renaming a category is not supported and deleting one batch-deletes every item with that `category`. Keep that invariant if you touch category code.

Second collection `fcm_tokens/{deviceId}` holds `{token, deviceId, ...}`. `deviceId` is generated once per browser and persisted in `localStorage`.

Third collection `product_themes/{normalizedName}` holds `{theme, name, updatedAt}`: manual aisle corrections, learned once and reused for every future item with the same normalized name. Firestore rules must open it like the other two (see `NOTIFICATIONS.md`); if the rule is missing the app still works, only learning fails.

### Aisles (`theme`)

`THEMES` in `index.html` is the fixed, ordered list of aisles (store-walk order, `divers` last). Only the `key` is persisted. Resolution order in `themeOf(item)`: `item.theme` set by a manual edit, then `learnedThemes[normalizeName(name)]`, then `detectTheme(name)` (two-word `THEME_PHRASES` first, then single words from `THEME_KEYWORDS`, raw then singularized), then `divers`. Items are never migrated: existing items get an aisle at render time. `renderBlock` groups each store's items by aisle in `THEMES` order and hides aisle labels when everything is `divers`. Keywords are stored normalized (lowercase, no accents, singular); `pates` vs `pate` is a deliberate plural/singular split between pasta and pâté.

### Things that must change together

- `CACHE_NAME` in `sw.js` (currently `courses-duo-v4`): bump it whenever `index.html`, `manifest.json` or icons change, otherwise installed PWAs keep serving the old cached shell. GitHub Pages sets no special cache headers on `sw.js`, so the version bump is the only cache-busting mechanism.
- The SW `fetch` handler deliberately bypasses anything matching firebase/googleapis/gstatic/workers.dev and non-GET requests. Do not cache those.
- `firebaseConfig` is duplicated in `index.html` and `sw.js` (the SW uses the compat SDK, the page uses the modular SDK).
- `WORKER_URL` and `VAPID_KEY` live at the top of the module script in `index.html`. The Firebase web config and VAPID public key are client-side by design; the only real secrets are the Worker's service-account secrets.
- All browser-callable handlers are attached to `window` (`window.addItem`, etc.) because the script is a module and the HTML uses inline `onclick`.
- Any user string going into `innerHTML` goes through `escHtml`; any string going into an `onclick="fn('...')"` argument goes through `jsArg` (JS-escape then HTML-escape). Category names are the main hazard since they are used as both display text and function arguments.
- The edit/move modal (`#editModal`, `openEdit`/`saveEdit`) lives outside `#categoriesContainer` on purpose: `render()` replaces that container's whole innerHTML on every Firestore snapshot. Anything stateful must live outside it, or be saved and restored like the add-item inputs are in `render()`.

## Known state

- `firebase.json` is a leftover from a Firebase Hosting attempt, is not valid JSON, and is not used by GitHub Pages. Ignore it or delete it.
- Firestore rules are fully open (`allow read, write: if true`), there is no auth. The app is private only by obscurity of the project id. Acceptable for a two-person list; do not add anything sensitive.
- `NOTIFICATIONS.md` is the deployment and Firestore-rules runbook (in French). Update it if you change the Worker contract or collections.
