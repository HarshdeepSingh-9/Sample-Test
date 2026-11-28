# DefenTD – lower-environment demo

Mock TD-style mobile app with **Settings → DefenTD**: check a phone number, email, link, QR code, screenshot or pasted message to see if it is really TD.
Demo only. Not affiliated with TD. All data is fictional except TD EasyLine (1-866-222-3456).

## Open it
Double-click `index.html` (Chrome or Edge). No install, no server. Keep the `samples` folder next to it.
Stay online for screenshot OCR on your own images (the 4 sample screenshots work offline).

## Demo steps
1. Accounts → ⚙ → Settings → **DefenTD**
2. Tap a button (Phone, Email, Link, Paste text) and type, or tap **▦ QR** / **📎 Screenshot** and upload from `samples/`
3. Tap 📋 (top right) to show the safe / unsafe list

## Safe list ✅
| Type | Value |
|---|---|
| Phone | 1-866-222-3456 · 1-800-555-0142 |
| Email | alerts@td.com · noreply@td.com |
| Domain | td.com · tdcanadatrust.com (and subdomains) |

## Unsafe list 🚫
| Type | Value |
|---|---|
| Phone | 1-888-555-0199 · 1-416-555-0123 |
| Email | security@td-secure.com · support@td.sewcure.com |
| Domain | td.secure · td.sewcure.com · td-canadatrust-login.com · tdcanadatrust.support |

Not listed but caught by rules: `td-login.xyz`, `tdcanadatrus.com` → 🚫 · `bit.ly/…`, unknown numbers or sites → ⚠️ can't verify.

## Sample files
| File | Result |
|---|---|
| samples/qr/qr-safe-td.png | ✅ Verified TD |
| samples/qr/qr-unsafe-sewcure.png | 🚫 Not TD |
| samples/qr/qr-unknown-shortener.png | ⚠️ Can't verify |
| samples/screenshots/sms-real-td-deposit.png | ✅ Verified TD |
| samples/screenshots/sms-fake-td-suspended.png | 🚫 Not TD (high risk) |
| samples/screenshots/email-fake-td-secure.png | 🚫 Not TD |
| samples/screenshots/sms-prize-giftcard.png | 🚫 Not TD (high risk) |

Try pasting: *"Hi, this is TD fraud team. Your account is frozen. Read me the code we just texted you."* → high risk.

## Edit the lists
In `index.html`, search for `const DB=` and add or change entries.
