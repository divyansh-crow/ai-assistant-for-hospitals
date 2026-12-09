# RuntimeHospitals

Voice-first AI hospital receptionist, built by team Runtime Error for CODERED'26.
It speaks English, Hindi and Hinglish; books, checks and cancels appointments; gives queue, report and bill
status; answers questions from approved hospital documents; and escalates possible emergencies to a nurse desk.

> **This is a demonstration prototype, not a clinically validated medical system.** It never diagnoses,
> prescribes or suggests treatment, and it cannot reliably detect every emergency. All data is fictional.

**The AI handles language. Checkable code handles decisions.**

## Run it (Windows)

You need [Python 3.11 or newer](https://www.python.org/downloads/) (tick "Add python.exe to PATH") and
Chrome or Edge. Node.js is **not** needed to run it.

1. Unzip the folder.
2. Double-click **`run.bat`**. The first run installs packages and takes a minute or two. If Windows warns
   about a downloaded file, choose "More info" and then "Run anyway".
3. The browser opens at <http://localhost:8000>. Keep the black window open while you use the app.

macOS / Linux: `./run.sh`

Manual start, if you prefer:

```bat
cd backend
py -3 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python seed.py
uvicorn main:app --port 8000
```

## Add the Claude API key

Without a key the app runs in **offline mode**: a keyword parser does the language understanding. The call
screen says so. The parser handles the demo phrases and common variations, but not free speech the way
Claude does, so add a key before presenting.

The key is your own; none is included. API use is billed separately from a Claude app plan (Max, Ultra and Team
plans include some monthly API credit that you can claim).

1. Create a key at <https://platform.claude.com/settings/keys> and copy it.
2. Double-click **`connect-claude.bat`**, paste the key (right-click) and press Enter. Nothing shows as you paste.
   It saves the key to `backend\.env` and checks it with a few real calls.
3. Close and start `run.bat` again. The call screen should now say "Claude connected".

On macOS / Linux run `./run.sh` once, then `cd backend && .venv/bin/python scripts/set_key.py`. You can also just
edit `ANTHROPIC_API_KEY=` in `backend/.env` yourself.

Never commit or share `.env`. The key stays on the server and is never sent to the browser.

The default model is `claude-haiku-5-5` (quick, which matters on a call). Set
`CLAUDE_MODEL=claude-sonnet-5-5` for stronger understanding.

## Staff sign-in

| Role | Demo PIN | Can do |
|---|---|---|
| nurse | 1111 | Emergency alerts, queue, check-in, follow-up calls |
| reception | 2222 | Book, cancel, remind, queue, requests (no emergency patient details) |
| admin | 3333 | Everything, plus the audit log API |

Change the PINs in `backend\.env`.

## Voice

* Speech recognition and speech output use the browser (Web Speech API). Use **Chrome or Edge**.
* Recognition needs **internet**: Chrome sends audio to its own cloud speech service.
* Allow the microphone when asked. Open the app as `http://localhost:8000`; browsers block the microphone on
  plain `http://` addresses such as `http://192.168.x.x`, so a phone on your Wi-Fi can type but not talk.
* Hindi replies are spoken only if the computer has a Hindi voice. On Windows: Settings, Time and language,
  Speech, Add voices, Hindi (India). Without one, Hindi replies appear as text.
* If your Hinglish is heard badly, try the "Mic hears" setting under the microphone.
* Typing works everywhere, so the demo never depends on the microphone.

## Test

```bat
cd backend
.venv\Scripts\python -m pytest -q
```

The tests cover the safety phrases, the five demo scenarios, Hindi and English, double booking (including six
simultaneous attempts), staff access control, the reply guard, and the Claude integration with a stand-in
client. They do not call the real Claude API; `scripts\check_claude.py` does.

## Change the frontend (optional)

Needs Node 20.19 or newer. With the backend running:

```bat
cd frontend
npm install
npm run dev      &  rem http://localhost:5173 with live reload
npm run build    &  rem writes frontend\dist, which the backend serves
```

## What is simulated

| Part | In this prototype |
|---|---|
| WhatsApp, SMS, one-time code | Shown in the "patient's phone" panel. Nothing is sent. |
| Phone line (Twilio, Exotel) | Not included. The call happens in the browser. |
| Hospital system (HIS, FHIR) | A local SQLite database with fictional data. |
| Emergency indicator list | Written for the demo. **Not approved by a clinician.** |

## Settings you can edit

* `backend/safety/red_flags.yaml`: emergency indicators and priorities.
* `backend/knowledge/approved_faq.yaml`: the only source for general hospital answers.
* `backend/seed.py`: departments, doctors and demo patients. Run `python seed.py` to rebuild the database.

In demo mode the data reloads fresh when the date changes, so "today's queue" is always today. Bookings made
while practising disappear the next day.

## Project layout

```
backend/
  main.py  config.py  database.py  models.py  schemas.py  seed.py
  ai/         Claude client and the offline rule parser
  safety/     emergency rules and the reply guard (no AI)
  services/   conversation state machine, booking, queue, alerts, messages
  routes/     REST API
  utils/      access control, audit, redaction, live updates
  knowledge/  approved hospital information
  scripts/    set_key.py, check_claude.py
  tests/
frontend/
  src/pages  src/components  src/voice (swappable speech providers)  src/lib
  dist/      built web app
```

See [ARCHITECTURE.md](ARCHITECTURE.md) and [DEMO_GUIDE.md](DEMO_GUIDE.md). API docs: <http://localhost:8000/docs>.

## Troubleshooting

| Problem | Fix |
|---|---|
| Browser says it cannot connect | Wait a few seconds and reload; check the black window for errors. |
| "Address already in use" | Another copy is running. Close it, or change the port in `run.bat`. |
| Microphone button greyed out | Use Chrome or Edge. |
| "Offline mode" although you added a key | Restart `run.bat`. Check the key is in `backend\.env`, not `.env.example`. |
| "Claude unavailable" on the call screen | Run `connect-claude.bat` again, or `scripts\check_claude.py`, to see why (key, credit, model name, internet). |
| Demo data looks messy | Staff, Demo controls, Reset demo data. |
