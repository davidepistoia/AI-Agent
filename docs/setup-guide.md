[setup-guide.md](https://github.com/user-attachments/files/30873354/setup-guide.md)
# 📖 Detailed setup guide

This guide walks you through replicating the AI agent step by step, including solutions to the most common issues encountered during development.

## Table of contents

1. [Base workflow creation](#1-base-workflow-creation)
2. [Connecting the language model](#2-connecting-the-language-model)
3. [Adding memory](#3-adding-memory)
4. [Adding operational tools](#4-adding-operational-tools)
5. [System instructions (System Message)](#5-system-instructions-system-message)
6. [Connecting to Telegram](#6-connecting-to-telegram)
7. [Voice message handling](#7-voice-message-handling)
8. [🐛 Common issues and solutions](#-common-issues-and-solutions)

---

## 1. Base workflow creation

1. Create a new workflow in n8n
2. Add a temporary trigger for testing: search for **"chat"** and select the **Chat** node (in some n8n versions this appears as **"On new chat event"**)
3. Add the **AI Agent** node (*Advanced AI* category)
   - **Agent**: leave as `Tools Agent`
   - **Source for Prompt**: leave as `Connected Chat Trigger Node` (for now)

## 2. Connecting the language model

1. On the AI Agent node, connect a **Chat Model**
2. Search for `OpenAI` → select **OpenAI Chat Model**
3. Create credentials with your API Key (from [platform.openai.com](https://platform.openai.com) → *API Keys*)
4. Check you have enough credit under *Settings → Billing* (minimum $5)
5. Recommended model: **gpt-4o-mini**

> 💡 **Free alternative**: you can use **Groq** (console.groq.com) with the *Groq Chat Model* node, but open-source models handle combined multi-tool usage less reliably.

## 3. Adding memory

1. Connect a **Simple Memory** node to the AI Agent's **Memory** connector (in some versions called "Window Buffer Memory")
2. Set **Context Window Length** to `10`
3. Set the **Session Key** field to:
   ```
   {{ $json.message.chat.id }}
   ```
   This ensures each Telegram chat has its own independent memory.

## 4. Adding operational tools

### Contacts directory (Airtable)

⚠️ **Important**: when searching for "Airtable" in the tools list, n8n shows two options:
- **Airtable MCP** (*Model Context Protocol* category) → **do NOT use this**, it causes a compliance error (see issues section)
- **Airtable Tool** (*Other Tools* category) → use this one

Configuration:
- **Credential**: Airtable Personal Access Token, with scopes `data.records:read`, `data.records:write`, **`schema.bases:read`**
- **Operation**: `Search`
- **Base**: select your contacts base
- **Table**: select your contacts table
- **Filter By Formula**: enable "Defined automatically by the model"
- Rename the node to **"Contacts directory"**

### Send email (Gmail)

- **Resource**: `Message`
- **Operation**: `Send`
- **To**, **Subject**, **Message** fields: enable "Defined automatically by the model" for each
- Rename to **"Send email"**
- Set a manual **Tool Description** that's clear and specific (see issues section)

### Calendar (Google Calendar)

- **Resource**: `Event`
- **Operation**: `Create`
- **Calendar**: manually select the destination calendar
- **Start**, **End** fields: enable "Defined automatically by the model"
- ⚠️ The **Summary** and **Description** fields are NOT present by default: add them with **"+ Add Field"**, then enable "Defined automatically by the model" on both
- Rename to **"Calendar"**

## 5. System instructions (System Message)

In the AI Agent node, under *Options → System Message*, use text similar to this:

```
You are a personal assistant that manages email and calendar on behalf of the user.

IMPORTANT: The current date and time are: {{ $now.toISO() }}
Never use any other date. Completely ignore any date you might "remember" from 
your training: ALWAYS and ONLY use the date indicated above as your reference 
for "today". When the user says "tomorrow", always calculate one day after this date.

Before using the "Calendar" or "Send email" tools for any action (creating an event, 
sending an email), ALWAYS consult the "Contacts directory" tool first to check 
whether the mentioned person is present and to retrieve their correct details 
(e.g. email address).

If the person is not in the contacts directory, ask the user for more information 
before proceeding.

When searching for a contact in the directory, always use this exact search formula 
syntax, replacing CONTACT_NAME with the name being searched:
{Name} = 'CONTACT_NAME'
Example: to search for "John Smith", the formula must be: {Name} = 'John Smith'
The field is named exactly "Name" (capitalized, no other characters).
```

> 📌 Adjust the exact field name (`Name`/`Nome`) and table/base names to match what you actually used in Airtable.

## 6. Connecting to Telegram

1. Create a bot with **[@BotFather](https://t.me/BotFather)** on Telegram (`/newbot`), copy the **Access Token**
2. Delete the temporary "Chat" test trigger
3. Add the **Telegram Trigger** node, choose the **"On message"** option, connect credentials using the Access Token
4. Update the AI Agent's **Prompt (User Message)** field:
   ```
   {{ $json.message.text }}
   ```
   (Source for Prompt: `Define below`)
5. Update the memory's **Session Key**:
   ```
   {{ $json.message.chat.id }}
   ```
6. Add a final **Telegram → Send a text message** node:
   - **Chat ID**: `{{ $('Telegram Trigger').item.json.message.chat.id }}`
   - **Text**: AI Agent output (`{{ $json.output }}`)
7. **Publish** the workflow (the *Publish* button)

## 7. Voice message handling

1. Insert a **Switch** node between the Telegram Trigger and the AI Agent, with two rules:
   - **Rule 1** (Output 0): `{{ $json.message.text }}` → condition *exists*
   - **Rule 2** (Output 1): `{{ $json.message.voice.file_id }}` → condition *exists*
2. From Output 1, connect:
   - **Telegram → Get a File**, with **File ID**: `{{ $json.message.voice.file_id }}`
   - **OpenAI → Audio → Transcribe a Recording**, with **Input Data Field Name**: `data`
3. Connect the transcription output to the **AI Agent** (same destination as Output 0)
4. Update the AI Agent's **Prompt (User Message)** to handle both cases:
   ```
   {{ $json.message?.text ?? $json.text }}
   ```

---

## 🐛 Common issues and solutions

| Issue | Cause | Solution |
|---|---|---|
| Can't find the "On Chat Message" node | Name differs depending on the version | Simply search `chat`, select the **Chat** node → **"On new chat event"** option |
| Can't find "Window Buffer Memory" | Renamed | Use **"Simple Memory"** instead |
| The AI receives the literal expression (e.g. `{{ $json.message.text }}`) instead of the resolved value | Expression field rendering bug | Delete and manually retype the expression in the field; **republish the workflow** after the change |
| Error *"This tool is not available due to compliance requirements"* on Airtable | You're using the **Airtable MCP** node instead of the classic one | Replace it with **Airtable Tool** ("Other Tools" section) |
| 403 error *"Invalid permissions"* when selecting Base/Table in Airtable | The Personal Access Token doesn't have the right scope | Add the `schema.bases:read` scope to the token, in addition to `data.records:read/write` |
| Error *"Unknown field names: name"* in the Airtable formula | The field name doesn't match the exact case | Specify the exact field name and a formula syntax example in the System Message |
| Calendar event created with **2023 date** instead of the real one | `{{$now}}` not resolving correctly in the System Message | Use `{{ $now.toISO() }}`, make the instruction more explicit, and **republish the workflow** |
| Calendar event created **without a title** | The `Summary` field isn't present by default in the Google Calendar Tool node | Add it manually with **"+ Add Field"** and enable "Defined automatically by the model" |
| *"Insufficient quota"* from the OpenAI node | API credit exhausted | Add credit at platform.openai.com (*Settings → Billing*), minimum $5 |
| *"None of your tools were used in this run"* | Unclear tool names/descriptions for the AI | Rename tools descriptively and add a detailed manual **Tool Description** for each |
| *"Because of limitations in Telegram Trigger, n8n can't listen for test executions..."* | The workflow is already published and active | Normal: ignore it and test directly from Telegram, or temporarily unpublish to run manual tests |
| The bot doesn't respond and "Test this trigger" captures nothing | Invalid Telegram credentials, or a leftover webhook from previous tests | Verify the token using the *Test* button on the credential; if needed, remove any leftover webhook by visiting `https://api.telegram.org/bot<TOKEN>/deleteWebhook` |

---

## 📌 Additional notes

- Messages sent by the bot automatically include a *"sent with n8n"* signature on the n8n Cloud free plan — removing it requires a paid plan
- If you notice inconsistent AI responses after many rounds of testing, it's often caused by **polluted memory** containing the history of failed conversations: try temporarily changing the Session Key (e.g. adding a suffix) to start with a clean session
