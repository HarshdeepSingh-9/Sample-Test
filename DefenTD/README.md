# DefenTD — "Is it really TD?" (lower-environment demo)

A clickable mock of a TD-style mobile banking app with one new feature under **Settings → DefenTD**: a chatbot that lets a client
check a phone number, email, link, QR code, screenshot, or pasted message against a TD verified/unsafe registry before sharing anything.

> Concept demo only. Not affiliated with or endorsed by TD. All "verified" and "unsafe" entries except TD EasyLine (1-866-222-3456) are fictional demo data.

## Run it
**Option A – just open it:** double-click `app/index.html` (works offline except real OCR, which needs internet to download its engine).

**Option B – with backend (recommended for the demo):**
```bash
node server/server.js                         # Node 18+, no npm install needed
ANTHROPIC_API_KEY=sk-ant-... node server/server.js   # also turns on the AI second opinion
```
Open http://localhost:3000 (on a phone on the same Wi-Fi: http://<your-laptop-ip>:3000).

## What's inside
| Path | What |
|---|---|
| `app/index.html` | The whole mobile app (HTML/CSS/JS) — TD-style Accounts, Settings, DefenTD chat |
| `server/server.js` | Tiny backend: serves the app, `/api/registry`, `/api/llm` (optional AI second opinion) |
| `server/registry.json` | The safe / unsafe "customer list" the app checks against — edit it live |
| `samples/qr/` | 3 real, scannable QR codes (safe, unsafe, unverified) |
| `samples/screenshots/` | 4 fake text/email screenshots to upload |
| `docs/SAFE_UNSAFE_LIST.md` | Every demo entry and the expected verdict |
| `docs/DEMO_SCRIPT.md` | 5-minute walkthrough |
| `docs/REALISM_ROADMAP.md` | How to turn this into something close to production |

## How the checks work
1. **Extract** every phone, email and URL from whatever the client sends.
2. **Registry lookup** (exact match, incl. subdomains) → verified / known bad.
3. **Look-alike detection** for domains not in the list: a standalone `td` token (`td.secure`), `tdcanada…` names, near-misses of `tdcanadatrust` (edit distance ≤ 3), link shorteners.
4. **Tone/pattern analysis** of the wording: urgency, threats, credential requests, money-movement requests, prizes, click-pressure → Low / Medium / High risk.
5. **Verdict:** ✅ Verified TD · 🚫 Not TD · ⚠️ Can't verify (treat as not TD), plus clear next steps.
6. **Optional:** an LLM second opinion (server-side only, key never reaches the browser).

## Real vs. simulated
| Feature | In this demo |
|---|---|
| QR decode | **Real** (jsQR + BarcodeDetector) — scans any QR image |
| Screenshot text | **Demo-OCR** for the 4 sample files (instant, reliable). Other images → **real OCR** via Tesseract.js when online, else a sample |
| Registry | JSON file behind a mock API (replace with real service) |
| AI opinion | Real Claude call **if** you set a key; otherwise hidden |
| Report / Block buttons | Toasts only |
