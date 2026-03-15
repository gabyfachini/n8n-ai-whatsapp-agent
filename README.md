# 🤖 n8n AI WhatsApp Agent

Two AI automation workflows built with **n8n**, using **Google Gemini** as the language model and **Google Sheets** for conversation logging.

| Case | Description |
|------|-------------|
| `case1-web-agent` | AI agent accessible via web link (no WhatsApp required) |
| `case2-whatsapp-agent` | AI agent integrated with WhatsApp via Z-API |

---

## 📁 Repository Structure

```
n8n-ai-whatsapp-agent/
│
├── README.md                              ← This file
├── .gitignore
│
├── case1-web-agent/
│   ├── ChatProjectWithAI.json             ← Import into n8n
│   └── README.md
│
└── case2-whatsapp-agent/
    ├── ChatProjectWithAIandWhatsApp.json  ← Import into n8n
    └── README.md
```

---

## ⚙️ General Prerequisites

- [n8n](https://n8n.io/) installed (local or cloud)
- Google account with access to the **Google Gemini API**
- **Google Sheets** account for conversation logging
- For Case 2: a **Z-API** account and **ngrok** (or another tunneling tool)

---

## ⚠️ Security — Read Before Any Commit

JSON files exported from n8n may contain **real tokens and credentials**. Before pushing to GitHub, replace all sensitive values with placeholders:

| Field | Replace with |
|-------|-------------|
| Z-API Instance ID | `YOUR_INSTANCE_ID` |
| Z-API Token | `YOUR_TOKEN` |
| Z-API Client-Token | `YOUR_CLIENT_TOKEN` |
| Google Sheets document ID | `YOUR_SPREADSHEET_ID` |
| Google account email | `YOUR_EMAIL@gmail.com` |
| n8n credential IDs | `YOUR_CREDENTIAL_ID` |
| n8n instance ID | `YOUR_N8N_INSTANCE_ID` |
| n8n workflow ID | `YOUR_WORKFLOW_ID` |