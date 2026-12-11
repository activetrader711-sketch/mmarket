# MIDAS MARKET v2.0

A lightweight PWA online store on **Node.js + Express.js**, **split-deployable** across Render (API) + Netlify (PWA shell).

## What's new in v2.0

1. **Split deployment** — Render hosts the Node.js API (`server.js`), Netlify hosts the static PWA shell (`netlify/`). The shell reads `window.MM_API_BASE` from `netlify/config.js` to know where the API lives. Monolithic deploy still works (server serves everything).
2. **2-second loading screen** on the Netlify `index.html` — animated logo + spinner, then fades to reveal the app.
3. **Launcher script** (`launcher.sh`) — interactive menu: first-time setup, start, dev, Docker, ngrok tunnel, health check, bug detect, fix missing files.
4. **Local QR generation** — `/api/qr?data=...` endpoint generates PNGs server-side via the `qrcode` package. No more external dependency on api.qrserver.com.
5. **Compression middleware** — gzip on all responses.
6. **Rate limiting** — 5 orders/tickets per minute per IP (in-memory).
7. **Settings tabs** — admin Settings page now uses a top navbar with 5 tabs (Branding / Marquee & Footer / Crypto Wallets / Admin Contact / Auto-Payment). Each section is collapsible (`<details>`).
8. **Code.gs copy + download** — admin Google Sheet view has "📋 Copy code", "⬇ Download Code.gs", and "👁 Show preview" buttons. Fetches source from `/api/apps-script`.
9. **Admin-set SMTP + Telegram bot token** — configure email + Telegram delivery directly in the admin Notifications tab (no need to edit `.env`). Values stored in memory; `.env` values still work as fallback.
10. **Customer order tracking** — `/api/order-tracking?id=<orderId>&contact=<partial>` endpoint lets buyers look up their order status by ID + contact (masked response).
11. **Lightweighting** — deferred JS loading, inlined critical CSS in the Netlify index.html head, aggressive cache headers, gzip.
12. **Render blueprint** (`render.yaml`) + **Netlify config** (`netlify/netlify.toml`) — one-click deploy to either platform.
13. **Health check script** — `npm run healthcheck` curls all endpoints and reports pass/fail.
14. **Version 2.0.0** auto-displayed from `APP_VERSION` env var.

---

## Deployment options

### Option A: Monolithic (simplest — one host)
Run everything from one server. Best for local dev or single-host deploy.

```bash
unzip midas-market-v2.0.zip
cd midas-market-v2.0
cp .env.example .env        # edit values
npm install && npm start
# → http://localhost:3030/
```

Or use the launcher: `bash launcher.sh`

### Option B: Split deploy (Render API + Netlify PWA) — RECOMMENDED for production
Best performance: static PWA on Netlify's global CDN, API on Render.

**Step 1: Deploy the API to Render**
1. Go to https://render.com → New → Blueprint
2. Connect your repo (or upload the project), select `render.yaml`
3. Set the secret env vars in the Render dashboard (ADMIN_PASSWORD, SESSION_SECRET, MERCHANT_USDC_ADDRESS, etc. — marked `sync: false` in render.yaml)
4. Deploy. Note the URL: `https://midas-market-api.onrender.com`

**Step 2: Deploy the PWA shell to Netlify**
1. Go to https://app.netlify.com → Add new site → Deploy manually (or connect repo)
2. Drag-and-drop the `netlify/` folder (or use `netlify deploy --dir=netlify`)
3. Open the deployed site once to confirm it loads (you'll see the 2s loading screen)
4. Edit `netlify/config.js` — set `window.MM_API_BASE = 'https://midas-market-api.onrender.com'`
5. Redeploy. Your PWA now talks to the Render API.

**Step 3 (optional): Use ngrok for local API dev**
1. Run the API locally: `npm start`
2. In another terminal: `ngrok http 3030` → get `https://abc-123.ngrok-free.app`
3. Edit `netlify/config.js`: `window.MM_API_BASE = 'https://abc-123.ngrok-free.app'`
4. Or override at runtime without editing: append `?api=https://abc-123.ngrok-free.app` to the page URL

### Option C: Docker + ngrok
```bash
cp .env.example .env       # set NGROK_AUTHTOKEN at minimum
docker compose up -d --build
# → http://localhost:3030/  +  ngrok URL at http://localhost:4040
```

---

## Quick start (local)

```bash
unzip midas-market-v2.0.zip
cd midas-market-v2.0
bash launcher.sh     # interactive menu - pick option 1 for first-time setup
```

Or manually:
```bash
cp .env.example .env
npm install
npm start
```

| URL | What |
|---|---|
| http://localhost:3030/ | 🛍️ Customer store |
| http://localhost:3030/admin.html | 🔐 Admin (admin / midas2026) |

---

## Before going live

Set these in `.env` (or in the Render dashboard):
- `ADMIN_PASSWORD` (default: midas2026)
- `SESSION_SECRET` (default: change-me-...)
- `MERCHANT_USDC_ADDRESS` (default: placeholder)
- `ADMIN_TELEGRAM` (e.g. @your_username)
- `POLYGONSCAN_API_KEY` + `BSCSCAN_API_KEY` (free, for auto-payment verification)
- `SMTP_*` and/or `TELEGRAM_BOT_TOKEN` — OR set them in admin → Notifications tab

> **See [ROADMAP.md](ROADMAP.md) for the v3 roadmap and debug guide.**
