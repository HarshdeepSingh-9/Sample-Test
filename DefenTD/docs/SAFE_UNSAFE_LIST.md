# Demo registry & expected results

Edit `server/registry.json` to add entries (restart not needed — the app reloads it on page refresh).

## ✅ Safe list (verified TD)
| Type | Value | Note |
|---|---|---|
| Phone | 1-866-222-3456 | TD EasyLine |
| Phone | 1-800-555-0142 | TD Fraud Prevention (fictional) |
| Email | alerts@td.com | Account alerts |
| Email | noreply@td.com | Notifications |
| Domain | td.com (and any `*.td.com`) | Official |
| Domain | tdcanadatrust.com (and subdomains) | Official |

## 🚫 Unsafe list (known bad)
| Type | Value | Why |
|---|---|---|
| Phone | 1-888-555-0199 | AI-voice scam impersonating TD |
| Phone | 1-416-555-0123 | Spoofed "TD Security" caller |
| Email | security@td-secure.com | Phishing sender |
| Email | support@td.sewcure.com | Typo-squat |
| Domain | td.secure | Not a real TLD / fake |
| Domain | td.sewcure.com | Typo of "secure" — clone site |
| Domain | td-canadatrust-login.com | Phishing |
| Domain | tdcanadatrust.support | Look-alike |

## ⚠️ Not in the list, caught by rules (great to show "it's not just a lookup")
| Input | Result | Rule |
|---|---|---|
| `td-login.xyz` | 🚫 Not TD | standalone `td` token |
| `tdcanadatrus.com` | 🚫 Not TD | 1 typo from `tdcanadatrust` |
| `bit.ly/anything` | ⚠️ Can't verify | link shortener hides destination |
| `1-800-123-4567` | ⚠️ Can't verify | unknown number |
| `example.com` | ⚠️ Can't verify | not a TD domain |

## Sample files → expected verdict
| File | Contains | Verdict |
|---|---|---|
| `samples/qr/qr-safe-td.png` | https://www.td.com/ca/en/personal-banking | ✅ Verified |
| `samples/qr/qr-unsafe-sewcure.png` | https://td.sewcure.com/qr-pay | 🚫 Not TD |
| `samples/qr/qr-unknown-shortener.png` | https://bit.ly/3xParkPay | ⚠️ Can't verify |
| `samples/screenshots/sms-real-td-deposit.png` | TD EasyLine number + alerts@td.com, neutral wording | ✅ Verified |
| `samples/screenshots/sms-fake-td-suspended.png` | fake domain + bad phone + "enter your PIN", urgency | 🚫 Not TD (High risk) |
| `samples/screenshots/email-fake-td-secure.png` | bad sender + look-alike link, threat of lock | 🚫 Not TD |
| `samples/screenshots/sms-prize-giftcard.png` | prize + gift card + shortener | 🚫 Not TD (High risk) |

## Quick one-liners to type
`td.sewcure.com` · `1-866-222-3456` · `1-888-555-0199` · `alerts@td.com` · `https://td.secure/login`

Paste-text test: *"Hi, this is TD fraud team. Your account is frozen. Read me the code we just texted you."* → High risk (urgency, threat, credential request).
