# Ops Knowledge Base

A searchable knowledge base for a payments operations team: error codes and step-by-step procedures, grouped by category, with favourites and recently viewed entries. The sample content (26 entries across six categories) is fictional.

Everything runs in the browser. Favourites and history are kept in the device's local storage, and the app has no backend, no build step and no dependencies. The entry list can be downloaded as an Excel file.

| Home | Browse |
|---|---|
| ![Home](docs/home.png) | ![Browse](docs/browse.png) |

## Features

- Search across codes, titles, procedures and steps
- Categories: Settlement, Onboarding, Limits and Risk, Payouts, Reconciliation, Disputes
- Filter by error code or procedure
- Favourites and recently viewed
- Download as Excel
- Installable as a PWA and works offline

## Add your own content

Entries live in `data.js`. Edit that file to document your own codes and procedures; no other change is needed.

## Run it

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

The folder is static, so any static host works. For Cloudflare Workers static assets: `npx wrangler deploy`.

## Android

The Releases page has a ready-to-install APK with the same files packaged for offline use. Android asks you to allow installing from your browser or file manager the first time.

## Licence

MIT. See `LICENSE`.
