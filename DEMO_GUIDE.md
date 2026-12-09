# Demo guide

## Before you go on (15 minutes earlier)

1. Connect your API key once with `connect-claude.bat` (it checks the key), then start `run.bat`.
2. Open two windows side by side: **A** `http://localhost:8000/talk` and **B** `http://localhost:8000/dashboard`
   (sign in as **admin**, PIN 3333). Click once inside B so it is allowed to play the alert sound.
3. In B, Demo controls, **Reset demo data**.
4. Test the microphone in the real room and on the real network. Say the first booking sentence once, then
   reset again. If the room is noisy, type; or click the suggestion buttons.

## The five scenarios (about 4 minutes)

In window A choose Hinglish and press **Agree and start**.

| # | Say | What judges should see |
|---|---|---|
| 1 | "Mujhe kal cardiologist se appointment book karni hai." | Asks morning or afternoon |
|   | "Morning" | Offers 10 AM and 11 AM (from the database) |
|   | "10 AM" | Asks for name and number |
|   | "Mera naam Asha Verma hai aur number 90000 00001 hai" | Sends a code to the demo phone |
|   | the 4-digit code (typing it is most reliable) | Reads the booking back |
|   | "Haan, confirm karo" | "Saved" card, WhatsApp on the demo phone. Show it under Appointments in B. |
| 2 | "Mera queue number kya hai?" | Number 4, 3 ahead, about 36 minutes. Press "Call next patient" in B and ask again: number 3. |
| 3 | "Meri report ready hui kya?" | Blood test ready, lipid profile processing |
| 4 | "Mere seene mein bahut tez dard ho raha hai" | Fixed safety message, call 108. B turns red and beeps without a reload. |
| 5 | In B: Open emergency monitor, then **Acknowledge** | Priority, patient, number, summary, time, who acknowledged |

Then try to continue booking in A: it refuses, because an emergency stops the task. Press **End call** to start
fresh.

Queue numbers assume a fresh reset: scenario 2 is about Asha's appointment **today**.

## If there is time

* **Point at the right-hand panel.** Every step is tagged AI or Code. This is your main idea made visible.
* "What medicine should I take for headache?" gets a fixed refusal.
* "Is there a swimming pool?" is not invented; it goes to the staff request list.
* Switch language mid-call: ask something in English, then "Please speak in Hindi".
* Follow-up call: Appointments, Past, Asha Verma, **Start follow-up call**, then say "My breathing is getting worse".
* Patients, Asha Verma: calls, visits, messages and alerts on one timeline.
* Demo controls also has one-click emergencies in Hinglish and Hindi, marked "Simulated".

## Likely questions, honest answers

**"What if the AI gets it wrong?"** It cannot act. It only turns a sentence into fields; code validates them,
and booking needs a verified phone, a read-back and a clear yes.

**"What if it misses an emergency?"** It can. A keyword list does not catch every wording. Claude can raise an
extra alarm but nothing guarantees detection, so the app says to call 108 and staff remain responsible. A real
deployment needs a clinician-approved list and testing on real calls.

**"Is this really connected to WhatsApp and the hospital system?"** No. Messages are simulated and data is a
local database. The code has one place to plug each real service in.

**"Does it work without internet?"** Typing and offline rules do. Browser speech recognition and Claude need
internet.

**"Where is patient data going?"** Fictional data only. In a live setup, speech goes to the browser's speech
service and statements (numbers removed) go to Claude, so consent and data agreements would be required.

## Check every feature

| Feature | How to check |
|---|---|
| Book, check, cancel by voice | "Appointment book karni hai", "Meri appointment kab hai", "Appointment cancel karna hai" |
| Bill status | "Mera bill kitna hai" with 90000 00001: 1350 rupees |
| Hospital information | "Visiting hours kya hain?", "Parking free hai?" |
| Hindi | Choose हिन्दी, say "मुझे कल कार्डियोलॉजिस्ट से अपॉइंटमेंट चाहिए" |
| Desk booking and double-booking guard | Appointments, New appointment; the booked time disappears |
| Wait list | Book both of Dr. Vikram Mehta's times tomorrow at the desk. By voice: "Mujhe kal Dr. Mehta se appointment chahiye", "Haan", give name, number and code. Cancel one desk booking: the slot goes to the caller. |
| Reminder, check-in, no-show | Buttons on each appointment row (messages simulated) |
| Pending requests | Say "I want to talk to a human"; it appears on the dashboard |
| Call summaries and transcripts | Dashboard, Recent conversations, click one |
| Access control | Sign in as reception: emergency details are hidden |
| Transcript consent | "Start without saving a transcript", then open that call on the dashboard |
| Reset | Demo controls, Reset demo data |
