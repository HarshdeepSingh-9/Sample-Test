# 5-minute demo script
**Setup:** `node server/server.js`, open on a phone (or desktop; it renders as a phone). Keep `samples/` handy on the device.

1. **Hook (30s)** — "AI can now clone a bank's voice and write perfect emails. Clients can't tell. DefenTD gives them one place to ask: *is this really TD?*"
2. **Find it (20s)** — Accounts → ⚙ → Settings → **DefenTD (New)**. Mention the home-screen shortcut card too.
3. **Phone (45s)** — type `1-888-555-0199` → 🚫 Not TD, "AI-voice scam". Then `1-866-222-3456` → ✅ Verified. Point out "hang up and call the number on your card".
4. **Typo-squat (45s)** — `td.sewcure.com` (listed) then `td-login.xyz` (not listed, caught by rules).
5. **Pasted message (45s)** — paste the fraud-team text from SAFE_UNSAFE_LIST. Show **tone chips** and risk level.
6. **QR (45s)** — tap ▦, upload `qr-unsafe-sewcure.png` → decoded URL shown → 🚫. Then `qr-safe-td.png` → ✅. Say "quishing".
7. **Screenshot (45s)** — tap 📎, upload `sms-fake-td-suspended.png` → text extracted → combined verdict + tone.
8. **Registry (20s)** — tap 📋 to show the backend list. "In production this is TD's live verified-sender registry."
9. **Close (30s)** — "Next: auto-check incoming calls, voice-clone detection, real threat feeds." (see REALISM_ROADMAP)

**Tips:** Do the demo online so real OCR/QR scripts load. If the AI key is set, a short "AI second opinion" appears under each verdict — mention it's server-side. If something fails, the sample files always work.
