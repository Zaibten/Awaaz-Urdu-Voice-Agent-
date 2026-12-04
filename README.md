<div align="center">

# Awaaz

### An AI receptionist that answers your phone in Urdu

Callers speak naturally. **Ayesha** listens, checks the schedule, and books the appointment, with no menus, no hold music and no typing.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Pipecat](https://img.shields.io/badge/Pipecat-realtime-111827)
![Telnyx](https://img.shields.io/badge/Telephony-Telnyx-00C08B)
![License](https://img.shields.io/badge/License-MIT-blue)

<img src="docs/demo.gif" alt="Booking an appointment with Ayesha in the browser demo" width="100%">

</div>

---

## Table of contents

- [About](#about)
- [Features](#features)
- [Sample conversation](#sample-conversation)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Customization](#customization)
- [Use cases](#use-cases)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Roadmap ideas](#roadmap-ideas)
- [License](#license)

## About

Most small businesses in Pakistan run on phone calls, and most calls are routine: "Is the doctor free tomorrow?", "Can I move my slot?" Awaaz handles that first layer of conversation automatically, in the language callers actually speak.

It is a lean, working reference for building **real-time voice agents over a phone line**. Audio flows through telephony, speech recognition, an LLM that can use tools, and speech synthesis, all streamed so replies start quickly and callers can interrupt at any moment.

The included demo is a dental clinic receptionist in Karachi, but it's fictional. Change the prompt and the booking logic, and the same foundation can serve many other businesses.

## Features

- **Natural Urdu conversation**: understands Urdu and English, including mixed speech, and replies in Urdu.
- **Tool-driven booking**: the LLM calls `check_availability`, `book_appointment` and `end_call` instead of guessing. It never offers a slot the schedule doesn't have.
- **Barge-in support**: callers can interrupt mid-sentence and the agent stops and listens, as a human would.
- **Streaming end to end**: speech recognition, reasoning and voice output overlap to keep latency low.
- **Two ways to try it**: a browser call page for instant testing, and a Telnyx phone number for real calls.
- **Live captions**: the browser page shows a running transcript with English translations and a confirmation card when a booking is made.
- **Easy to extend**: persona, hours, storage and tools each live in one small file.
- **Testable without API keys**: booking rules and tool handlers have unit tests that run offline.

## Sample conversation

```
Caller:  Assalam-o-alaikum, kal dentist ka appointment mil sakta hai?
Ayesha:  Ji bilkul. Kal subah gyarah baje, saarhe gyarah ya dopehar teen baje free hai. Kaun sa time theek rahega?
Caller:  Gyarah baje.
Ayesha:  Theek hai. Aap ka naam?
Caller:  Ali.
Ayesha:  Ali sahab, kal gyarah baje dental check-up. Confirm kar doon?
Caller:  Haan.
Ayesha:  Ho gaya. Kal gyarah baje aap ka appointment confirm hai. Aur kuch?
```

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

**Call flow**

1. A caller dials your Telnyx number. Telnyx sends a request to `/texml`, and the response tells it to stream the call audio to `/ws`.
2. [Pipecat](https://github.com/pipecat-ai/pipecat) coordinates the conversation:
   - **Voice activity detection** works out when the caller has finished speaking.
   - **Soniox** converts speech to text (Urdu and English).
   - **The LLM** decides what to say or which tool to call.
   - **Soniox** turns the reply back into speech.
3. When availability or booking is needed, the LLM calls a tool that reads from or writes to the appointment book, so every answer is grounded in real data.
4. If the caller interrupts Ayesha mid-sentence, she stops speaking and responds to the new input right away.

## Tech stack

| Layer | Technology |
|---|---|
| Telephony | Telnyx (TeXML + WebSocket media streaming) |
| Orchestration | Pipecat |
| Speech-to-text / text-to-speech | Soniox |
| Language model | OpenAI |
| Server | Python 3.11+, FastAPI |
| Testing | pytest |

## Getting started

**Requirements**

- Python 3.11 or newer
- A [Soniox](https://soniox.com/) account and API key
- An [OpenAI](https://platform.openai.com/) account and API key
- A [Telnyx](https://telnyx.com/) account (only for real phone calls)

**Install**

```bash
git clone https://github.com/Saad-Umar/urdu-voice-agent.git
cd urdu-voice-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your API keys
```

On Windows, activate the environment with `.venv\Scripts\activate` instead.

### Option 1: Try it in the browser

```bash
python local.py
```

Open <http://localhost:7860> and press **Call**. You get the same agent and voice without a phone line, plus a live transcript with English translations and a confirmation card when a booking is made. This is the fastest way to test changes to the prompt or booking rules.

### Option 2: Take real phone calls

```bash
python server.py
```

The server listens on port 8765. Telnyx must be able to reach it over the internet, so for local testing, start a tunnel:

```bash
cloudflared tunnel --url http://localhost:8765
# or
ngrok http 8765
```

Then, in the Telnyx portal:

1. Buy a phone number.
2. Create a **TeXML Application** and set its voice URL to `https://<your-tunnel-host>/texml` with method **POST**.
3. Assign the number to that application.
4. Call the number. Ayesha answers.

## Customization

| What you want to change | Where to do it |
|---|---|
| Business name, persona, rules, greeting | `agent/prompt.py` |
| Opening hours, slot length, services | `agent/booking.py` |
| Storage (Google Calendar, Postgres, your CRM) | Replace `AppointmentBook` in `agent/booking.py` |
| New abilities (reschedule, cancel, SMS confirmation) | Add a tool in `agent/tools.py` |
| Voice, model, language | `.env` and `agent/bot.py` |

> **Important:** Appointments are stored in memory and are lost when the server restarts. This keeps the demo free of external dependencies. Connect persistent storage before using it with real customers.

## Use cases

The booking demo is one example. The same pipeline fits:

- **Clinics and salons**: appointment booking and reminders
- **Restaurants and retail**: order confirmation and delivery follow-ups
- **Sales teams**: lead qualification calls
- **Support lines**: first-level answers and call routing
- **Collections and surveys**: polite outbound calls in the customer's own language

## Testing

```bash
pytest
```

The tests cover the booking rules and the tool handlers. They run without any API keys.

## Troubleshooting

| Problem | What to check |
|---|---|
| Phone call connects but there is silence | Confirm the tunnel is running and the TeXML voice URL points to the current tunnel host. Free tunnel URLs change on restart. |
| Telnyx cannot reach the server | The URL must be public and use HTTPS. `localhost` will not work for phone calls. |
| Agent does not respond in the browser | Check that your Soniox and OpenAI keys are set in `.env`, and allow microphone access in the browser. |
| Bookings disappear | Expected. Storage is in memory by default, so restarting the server clears it. |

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

## Roadmap ideas

Natural next steps if you want to take this further:

- Persistent storage (database or calendar integration)
- Rescheduling and cancellation tools
- SMS or WhatsApp confirmations after booking
- Outbound reminder calls
- Multi-business support with per-number configuration
- Call logging and analytics

## License

Released under the [MIT License](LICENSE).
