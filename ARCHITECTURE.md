# Architecture

**The AI handles language. Checkable code handles decisions.**

```
 Browser (React)                         Server (FastAPI)
 ───────────────                         ─────────────────────────────────────────────────
 mic → speech-to-text ── text ─────────► 1 safety rules ──(red flag)──► emergency workflow ─► nurse desk
                                           │ no flag                        (alert, fixed script,    (WebSocket)
                                           ▼                                 task stopped)
                                         2 understand   Claude: sentence → fields   [or offline rules]
                                           ▼
                                         3 state machine  asks, verifies, decides
                                           ▼
                                         4 gated tools    SQLite hospital data / approved documents
                                           ▼
                                         5 word reply     fixed script, template, or Claude
                                           ▼
 speaker ◄─ text-to-speech ◄─ reply ──── 6 reply guard    rejects advice, invented figures or names
                                           ▼
                                         7 audit log
```

The call screen shows these steps for every reply ("How this answer was decided").

## Why the AI cannot do harm by itself

| Rule | Where it is enforced |
|---|---|
| The model has no tools and no database access. It returns a fixed JSON shape. | `ai/claude_client.py` |
| Every returned value is validated; anything malformed is dropped. | `_validate` |
| Actions run only in the right conversation state (verified phone, read-back, clear yes). | `Dialogue.gate` |
| If the model says "yes" and the rules hear "no", nothing happens. | `Dialogue._understand` |
| Safety rules run before the model. The model may raise an alarm, never cancel one. | `Dialogue.handle` |
| Emergency, confirmation, code and refusal wording is fixed text. | `FIXED` |
| Other drafted wording is checked and discarded if it adds advice, numbers or names. | `safety/output_guard.py` |
| Phone numbers and codes are read by the server and removed before text goes to the model. | `Dialogue._understand`, `utils/redact.py` |

## Understanding without a key

`ai/nlu_rules.py` is a keyword parser producing the same fields. It keeps the demo working offline and takes
over if Claude fails mid-call. It is much narrower than Claude.

## Emergency handling

`safety/red_flags.yaml` holds categories with priorities (P1, P2). Matching is plain code. Negation is ignored
on purpose ("no chest pain" still alerts), trading false alarms for fewer misses. A match saves an alert with a
three-line summary and the actions taken, pushes it to open staff screens, plays a fixed message with the
emergency number, and stops the current task for the rest of the call.

**Limit:** a keyword list only catches wordings someone thought of. During development the first version missed
most newly invented phrasings until it was widened. Passing the test phrases does not show it will catch what a
real caller says. A real deployment needs a clinician-owned list, evaluation on real call data, and staff who
remain the safety net.

## Data

`patients, departments, doctors, appointments, queue, reports, bills, emergency_alerts, conversation_logs,
turns, messages, waitlist, service_requests, audit_log`

Double booking is blocked by unique indexes in the database itself (one live appointment per doctor and slot,
and per patient and slot), not only by a check in code.

## Security and privacy

* The API key is read from `backend/.env` on the server only.
* Staff routes need a signed token; roles limit who sees emergency details; wrong PINs are rate limited.
* All input is validated (Pydantic); database access goes through SQLAlchemy, so no hand-built SQL.
* Records are given only after a one-time code to the registered number.
* Transcripts are stored only with consent, with numbers and codes removed. Emergency alerts are recorded
  with or without consent.
* Important actions are written to the audit log.

This is prototype-level security: shared PINs, no HTTPS, no per-user accounts, SQLite. A hospital deployment
would need all of those addressed, plus legal review under India's data protection law.

## Swapping providers

* Speech: write an object shaped like `frontend/src/voice/browserStt.js` or `browserTts.js` and export it from
  `voice/index.js` (for example Sarvam or Deepgram).
* Messages: replace `send` in `services/notifications.py` with Twilio, Exotel or WhatsApp Business.
* Hospital system: replace the functions in `services/hospital.py` and `booking.py` with HIS or FHIR calls.

## Proposal vs. prototype

| In the proposal / video | Here |
|---|---|
| Own state machine, state-gated tools, safety outside the AI, output guard, audit | Built |
| OTP check, confirmations, wait list, no-show flag, follow-up call, patient timeline, role access | Built (messages simulated) |
| Hybrid retrieval over approved documents | Keyword (BM25) plus character-similarity search. No embedding model. |
| Kannada | **Not built.** English, Hindi and Hinglish only. |
| Telephony (WebRTC, Twilio, Exotel), Sarvam or Deepgram speech | Not built. Browser speech only. |
| PostgreSQL, Redis, FHIR/HL7 adapter | Not built. SQLite. |
