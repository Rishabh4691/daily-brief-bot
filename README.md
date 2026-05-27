# daily-brief-bot 🌅

A personal morning automation that sends you a WhatsApp/Telegram message every day at 8am with your full day brief — weather, calendar, top news, and an AI-generated focus tip for the day.

Built with n8n + OpenAI/Groq + weather API. No code needed to run it — just import the workflow and add your API keys.

---

## What it sends you every morning

```
Good morning Rishabh ☀️

🌤 Weather — Schweinfurt
16°C, partly cloudy. Bring a light jacket.

📅 Today's agenda
No events found — free day to deep work.

📰 Top 3 things happening today
1. ECB interest rate decision expected at 2pm
2. Germany vs Italy friendly match tonight
3. New Claude model released by Anthropic

🎯 Today's focus tip
You have no meetings today. Block 9am–12pm for 
your most important task before distractions kick in.

💧 Don't forget to drink water.
```

---

## How it works

```
Every day at 08:00
        ↓
n8n Schedule Trigger
        ↓
┌──────────────────────────────┐
│  Parallel data fetch         │
│  ├── OpenWeatherMap API      │
│  ├── Google Calendar API     │
│  └── NewsAPI (top headlines) │
└──────────────────────────────┘
        ↓
Groq LLM — formats everything into 
a friendly morning brief + generates 
a personalised focus tip
        ↓
Telegram Bot / WhatsApp (via Twilio)
sends the message to your phone
```

---

## Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow orchestration and scheduling |
| OpenWeatherMap API | Daily weather for your city |
| Google Calendar API | Pull today's events |
| NewsAPI | Top headlines |
| Groq LLM | Format brief + generate focus tip |
| Telegram Bot API | Deliver message to phone |

---

## Setup

### 1. Import the workflow
- Open n8n → Workflows → Import from file
- Upload `workflow.json`

### 2. Add your credentials in n8n
- `OPENWEATHERMAP_API_KEY` — free at openweathermap.org
- `GROQ_API_KEY` — free at console.groq.com
- `TELEGRAM_BOT_TOKEN` — create a bot via @BotFather on Telegram
- `TELEGRAM_CHAT_ID` — your personal Telegram chat ID
- `GOOGLE_CALENDAR_CREDENTIALS` — OAuth via Google Cloud Console

### 3. Set your city
In the workflow, find the Weather node and change the city to yours.

### 4. Activate the workflow
Toggle it on in n8n. It will fire every morning at 8am.

---

## n8n workflow overview

```json
Nodes used:
- Schedule Trigger (cron: 0 8 * * *)
- HTTP Request × 3 (weather, calendar, news)
- Groq Chat Model
- AI Agent (formats the brief)
- Telegram node (sends message)
```

Full workflow JSON in `workflow.json` — import directly into n8n.

---

## Customisation ideas

- Change time to 7am or 9am in the Schedule Trigger
- Add a Spotify "song of the day" node
- Add your to-do list from Notion or Todoist
- Send to WhatsApp instead of Telegram via Twilio
- Add a motivational quote from an API
- Include your step count from yesterday via Google Fit

---

## Why I built this

I was spending 15 minutes every morning checking weather, news, and calendar across 4 different apps. This collapses it into one message that arrives before I even get out of bed. The AI formatting makes it feel like a personal assistant wrote it rather than a bot.

---

*Vibe coded with n8n + Groq. Zero backend. Runs on n8n cloud free tier.*
