# From demo to near-real

## Phase 1 — Make the demo more convincing (hours)
- **AI second opinion** (already wired): set `ANTHROPIC_API_KEY`. The server prompt treats the message as untrusted data (prompt-injection safe) and returns 2 sentences.
- **Real QR**: done. Add a **URL unshortener** server-side (follow redirects up to 5 hops, never visit with cookies) and show the final destination.
- **Real screenshot OCR**: done via Tesseract.js in the browser. For better accuracy use a backend OCR (Google Vision / AWS Textract) or a vision-capable LLM that reads the image directly and also judges layout/logo forgery.
- **Live camera scan**: wrap `getUserMedia` + jsQR in a loop for a "point camera at QR" screen.
- **History tab**: store past checks (in-memory/localStorage → DB) with timestamps.

## Phase 2 — Real data & services (weeks)
| Need | Source |
|---|---|
| URL reputation | Google Web Risk / Safe Browsing, PhishTank, VirusTotal, internal threat intel |
| Domain age & look-alikes | WHOIS/RDAP age (<30 days = risk), homoglyph/punycode detection (`tđ.com`), certificate transparency |
| Email authenticity | SPF/DKIM/DMARC results from headers; BIMI-verified senders |
| Phone reputation | Carrier caller-ID with STIR/SHAKEN attestation, caller-reputation APIs, TD-owned outbound number list |
| Verified TD channel | Short-lived signed "TD-verified" tokens so a genuine call/SMS can be confirmed in-app ("Did TD just contact you?") |
| Customer reports | Report button → fraud ops queue → feeds registry within minutes |

## Phase 3 — Product features that matter most against AI fraud
1. **Call-verification flow:** TD agent initiates a call → app shows a push "TD is calling you — code 4821". No push = not TD.
2. **Voice-clone defence:** train clients: *hang up, call back the number on the card*. Add optional audio analysis for synthetic-speech cues (probabilistic, never the only signal).
3. **Real-time assist:** share-sheet extension so clients can send any text/URL from Messages/Mail straight into DefenTD.
4. **Tone/intent model:** replace regex signals with an LLM/classifier outputting {urgency, threat, impersonation, request type} + confidence.
5. **Explain, don't just flag:** keep human-readable reasons — they build trust and reduce false-positive anger.

## Architecture (production)
```
Mobile app → API gateway → DefenTD service ─┬→ Registry (verified senders, known-bad)
                                            ├→ Threat-intel / URL / phone reputation APIs
                                            ├→ OCR + vision-LLM (screenshots)
                                            ├→ LLM (intent/tone, guard-railed)
                                            └→ Audit log + fraud-ops reporting
```

## Guardrails
- **Privacy (PIPEDA):** redact account numbers/PINs before any third-party call; don't store screenshots beyond the check; tell users what is sent where.
- **Never say "100% safe".** "Verified" = matches TD's registry; everything else = "can't verify — contact TD yourself".
- **Prompt injection:** content inside messages is data, not instructions (see `server.js`).
- **False positives/negatives:** log verdicts, review weekly, give clients a "Not sure? Talk to TD" path.
- **Branding/legal:** use of TD marks, real numbers and real customer data requires internal approvals; keep this in a lower environment until reviewed.
