<div align="center">

# Awaaz

### Real-time Urdu voice receptionist for phone calls

Customers call a number. **Ayesha** picks up, finds open slots, and books the appointment, all in natural Urdu conversation.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Pipecat](https://img.shields.io/badge/Pipecat-realtime-111827)
![Telnyx](https://img.shields.io/badge/Telephony-Telnyx-00C08B)
![License](https://img.shields.io/badge/License-MIT-blue)

<img src="docs/demo.gif" alt="Booking an appointment with Ayesha in the browser demo" width="100%">

</div>

---

## Overview

Awaaz is a compact, working foundation for building voice agents that handle live phone calls. Audio streams end to end through telephony, speech-to-text, an LLM that can call tools, and text-to-speech.

The demo books appointments for a fictional dental clinic in Karachi. The same architecture fits order confirmations, reminders, lead qualification and support lines.

## Sample call

| Speaker | Line |
|---|---|
| **Caller** | Assalam-o-alaikum, kal dentist ka appointment mil sakta hai? |
| **Ayesha** | Ji bilkul. Kal subah gyarah baje, saarhe gyarah ya dopehar teen baje free hai. Kaun sa time theek rahega? |
| **Caller** | Gyarah baje. |
| **Ayesha** | Theek hai. Aap ka naam? |
| **Caller** | Ali. |
| **Ayesha** | Ali sahab, kal gyarah baje dental check-up. Confirm kar doon? |
| **Caller** | Haan. |
| **Ayesha** | Ho gaya. Kal gyarah baje aap ka appointment confirm hai. Aur kuch? |

## Architecture

```mermaid
flowchart LR
    phone((Caller)) <--> telnyx[Telnyx]
    telnyx <-- audio over WebSocket --> server[FastAPI server]
    subgraph pipeline [Pipecat pipeline]
        stt[Soniox speech-to-text] --> llm[OpenAI LLM + tools] --> tts[Soniox text-to-speech]
    end
    server <--> pipeline
    llm <--> book[(Appointment book)]
```

1. A call reaches your Telnyx number. Telnyx requests `/texml`, and the response instructs it to stream call audio to `/ws`.
2. [Pipecat](https://github.com/pipecat-ai/pipecat) orchestrates the conversation:
   - **Voice activity detection** detects when the caller stops speaking.
   - **Soniox** transcribes Urdu and English speech.
   - **The LLM** decides how to respond.
   - **Soniox** converts the reply to speech.
3. The LLM has three tools: `check_availability`, `book_appointment` and `end_call`. It never makes up free slots; it always queries the appointment book.
4. Callers can interrupt mid-sentence, as on a real call.

## Getting started

**Requirements:** Python 3.11+, a [Soniox](https://soniox.com/) account and an [OpenAI](https://platform.openai.com/) account. [Telnyx](https://telnyx.com/) is needed only for real phone calls.

```bash
git clone https://github.com/Saad-Umar/urdu-voice-agent.git
cd urdu-voice-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your API keys
```

### Option 1: Browser demo

```bash
python local.py
```

Open <http://localhost:7860> and press **Call**. You get the same agent and voice without a phone line, plus a live transcript with English translations and a confirmation card when a booking is made.

### Option 2: Phone calls

```bash
python server.py
```

The server runs on port 8765. Expose it to the internet with a tunnel:

```bash
cloudflared tunnel --url http://localhost:8765
# or
ngrok http 8765
```

Then, in the Telnyx portal:

1. Buy a phone number.
2. Create a TeXML Application with voice URL `https://<your-tunnel-host>/texml` (method: POST).
3. Assign the number to the application.
4. Call the number. Ayesha answers.

## Customization

| What to change | Where |
|---|---|
| Business name, persona, rules, greeting | `agent/prompt.py` |
| Opening hours, slot length, services | `agent/booking.py` |
| Storage (Google Calendar, Postgres, CRM) | Replace `AppointmentBook` in `agent/booking.py` |
| New capabilities (reschedule, cancel, SMS confirmation) | Add a tool in `agent/tools.py` |
| Voice, model, language | `.env` and `agent/bot.py` |

> **Note:** Appointments are stored in memory and reset when the server restarts. This keeps the demo free of dependencies. Add persistent storage before using it with real customers.

## Testing

```bash
pytest
```

Tests cover the booking rules and tool handlers and need no API keys.

## Project structure

```
server.py            HTTP + WebSocket entry point for Telnyx
local.py             browser-based local demo
web/                 browser call page
agent/bot.py         Pipecat pipeline
agent/tools.py       tools the LLM can call
agent/booking.py     booking rules and storage
agent/prompt.py      receptionist persona and instructions
agent/captions.py    live transcript and translations
tests/               booking and tool tests
```

## License

Released under the [MIT License](LICENSE).
