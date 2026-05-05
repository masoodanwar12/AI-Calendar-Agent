# 📅 AI Calendar Agent — n8n Workflow

> **Talk to your Google Calendar and Gmail using plain English. No clicking. Just say what you need.**
> Powered by n8n + OpenAI + Google Calendar + Gmail

---

## 💡 What It Does

| Feature | Description |
|--------|-------------|
| 📅 **View Schedule** | Fetches today's or any day's calendar events |
| ➕ **Create Events** | Creates Google Calendar meetings from plain text |
| 📧 **Send Emails** | Sends Gmail emails on command |
| 🤖 **AI Decision Making** | Agent decides which tool to use automatically |
| ⚡ **No Confirmation** | Takes action instantly — no back and forth |

---

## 🏗️ Architecture

```
Frontend / API Client
        │
        ▼
POST /webhook/calendar-agent
{ "prompt": "Schedule a meeting tomorrow at 3pm" }
        │
        ▼
AI Agent (GPT-4o-mini)
├── 📅 Get Calendar Events  → reads schedule
├── ➕ Create Calendar Event → creates meeting
└── 📧 Send Email (Gmail)   → sends email
        │
        ▼
Respond to Webhook ✅
```

---

## 📁 Project Structure

```
ai-calendar-agent/
├── README.md
├── workflow/
│   └── ai-calendar-agent.json   ← Import this into n8n
└── .gitignore
```

---

## 🚀 Quick Start

### 1. Import Workflow into n8n

```
Open n8n → Workflows → Import from file
→ Select: workflow/ai-calendar-agent.json
```

---

### 2. Connect Credentials

- ✅ **OpenAI API key** — for GPT-4o-mini
- ✅ **Google Calendar OAuth2** — to read and create events
- ✅ **Gmail OAuth2** — to send emails

---

### 3. Activate Webhook

Click **Publish** in n8n ✅

```
Webhook URL: https://YOUR_N8N/webhook/calendar-agent
```

---

## 📞 Webhook API

**Endpoint:** `POST /webhook/calendar-agent`

**Example Requests:**

```json
{ "prompt": "What's on my calendar today?" }
```
```json
{ "prompt": "Schedule a team meeting tomorrow at 3pm for 1 hour" }
```
```json
{ "prompt": "Send an email to john@example.com about the project update" }
```
```json
{ "prompt": "Show me today's schedule and email it to me" }
```

---

## 🤖 Agent Behavior

| User Request | Action Taken |
|-------------|--------------|
| "What's my schedule?" | Fetches Google Calendar events |
| "Book a meeting at 5pm" | Creates Google Calendar event |
| "Email my team the agenda" | Sends Gmail directly |
| "Show schedule and email me" | Fetches calendar + sends email |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| ⚙️ Workflow Automation | n8n |
| 🤖 AI Model | OpenAI GPT-4o-mini |
| 📅 Calendar | Google Calendar OAuth2 |
| 📧 Email | Gmail OAuth2 |

---

## 🔐 Security Notes

```
✅ Credential IDs removed from public workflow
✅ No real API keys committed
✅ Google OAuth handled securely by n8n
```

---

## 📄 License

**MIT** — free to use and modify.
