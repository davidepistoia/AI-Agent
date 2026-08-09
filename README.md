# 🤖 AI Agent for Telegram - Email & Calendar Management

An AI agent built on **n8n** that receives commands via Telegram (text or voice messages) and autonomously manages email (Gmail) and calendar (Google Calendar), consulting a contacts directory on Airtable.

![n8n](https://img.shields.io/badge/n8n-workflow-FF6D5A?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=flat-square)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=flat-square)

## 📋 Overview

This project implements a personal assistant accessible via Telegram, able to:

- 💬 Receive and process **text** messages
- 🎙️ Receive and process **voice** messages (automatically transcribed with OpenAI Whisper)
- 📇 Consult a **contacts directory** on Airtable before every action
- 📧 **Send emails** via Gmail on the user's behalf
- 📅 **Create calendar events** with correct date, time, and title
- 🧠 Maintain **conversation context memory** (per chat)

## 🏗️ Workflow architecture

```
Telegram Trigger 
      │
      ▼
   Switch (Rules)
      │
      ├─ Output 0 (text exists) ───────────────────────┐
      │                                                  ▼
      └─ Output 1 (voice.file_id exists)          AI Agent (Tools Agent)
              │                                          │
              ▼                                          │  ├─ Chat Model: OpenAI (gpt-4o-mini)
        Get a File (Telegram)                            │  ├─ Memory: Simple Memory (per chat.id)
              │                                          │  └─ Tools:
              ▼                                          │       ├─ Contacts directory (Airtable)
     Audio Transcription (Whisper) ─────────────────────┘       ├─ Send email (Gmail)
                                                                 └─ Calendar (Google Calendar)
                                                                        │
                                                                        ▼
                                                          Send a text message (Telegram)
```

## ✅ Requirements

| Service | Purpose | Notes |
|---|---|---|
| **n8n** | Automation platform | Cloud or self-hosted |
| **OpenAI** | Language model + voice transcription | Requires API credit (min. $5) |
| **Telegram** | Chat interface | Bot created via [@BotFather](https://t.me/BotFather) |
| **Airtable** | Contacts directory | Free plan is sufficient |
| **Google (Gmail + Calendar)** | Email sending and calendar management | Standard Google account |

## 🚀 Quick setup

1. **Import the workflow**: in n8n, go to *Workflows → Import from File* and select `workflow.json`
2. **Configure credentials** for each service (see table above)
3. **Create the Telegram bot** with BotFather and link the Access Token to the *Telegram Trigger* node
4. **Create the contacts table** on Airtable with at least the fields `Name` and `Email`
5. **Publish the workflow** (the *Publish* button, top right)
6. Message your bot on Telegram to get started!

📖 For the detailed step-by-step guide, see [`docs/setup-guide.md`](docs/setup-guide.md).

## 💡 Usage examples

```
You: Send an email to John Smith to tell him we'll meet tomorrow
Bot: I've sent an email to John Smith letting him know we'll meet tomorrow.

You: Create a calendar event tomorrow at 3pm for a meeting with John
Bot: I've created a calendar event for a meeting with John tomorrow at 3:00 PM.

🎙️ [voice message]: "What day is it today?"
Bot: Today is [current date].
```

## ⚙️ Key workflow components

### "Contacts directory" tool (Airtable)
- Node: **Airtable Tool** (classic, not "Airtable MCP")
- Operation: `Search`
- Automatically consulted before every email or event, to retrieve the correct contact details

### "Send email" tool (Gmail)
- Operation: `Send`
- The `To`, `Subject`, and `Message` fields are filled in automatically by the model

### "Calendar" tool (Google Calendar)
- Operation: `Create Event`
- The `Start`, `End`, `Summary`, and `Description` fields are filled in automatically by the model

### Real date/time handling
The System Message injects the current date via `{{ $now.toISO() }}`, to prevent the model from using its training data's date instead of the real one.

### Voice message handling
A **Switch** node routes voice messages to `Get a File` → `Whisper (Transcribe a Recording)`, so the transcription flows into the same AI Agent Prompt used for text messages.

## 🐛 Known issues and solutions

See [`docs/setup-guide.md`](docs/setup-guide.md#-common-issues-and-solutions) for the full list of issues encountered during development and their solutions (e.g., case-sensitive Airtable formulas, token scopes, unresolved expressions, etc.).

## 📄 License

This project is provided as educational/demonstration material. Feel free to customize it for your own use.

## 🙏 Credits

Built with [n8n](https://n8n.io/), [OpenAI](https://openai.com/), the [Telegram Bot API](https://core.telegram.org/bots/api), and [Airtable](https://airtable.com/).
