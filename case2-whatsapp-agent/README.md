# Case 2 — AI Agent Integrated with WhatsApp (Z-API)

An n8n workflow that receives WhatsApp messages via **Z-API**, processes them with **Google Gemini**, and automatically replies in the conversation. All leads are logged to **Google Sheets**.

---

## 🗺️ Workflow

```
Webhook (POST /receber-mensagem-zapi)
    └── IF (filters groups, newsletters, broadcasts, and API-originated messages)
        ├── [true]  Edit Fields (maps connectedPhone, text.message, chatName)
        │               └── Append row in sheet (Google Sheets - Case2)
        │                       └── AI Agent (Google Gemini)
        │                               ├── Simple Memory
        │                               ├── Wikipedia
        │                               └── Calculator
        │                                       └── HTTP Request (Z-API send-text)
        │                                               └── No Operation
        └── [false] No Operation (message is ignored)
```

---

## ⚙️ Setup

### 1. Import the JSON into n8n
`Menu → Workflows → Import from file → ChatProjectWithAIandWhatsApp.json`

### 2. Set up credentials

| Node | Required credential |
|------|---------------------|
| Google Gemini Chat Model | Google Gemini (PaLM) API Key |
| Append row in sheet | Google Sheets OAuth2 |
| HTTP Request (Z-API) | Z-API instance tokens (see below) |

### 3. Configure Google Sheets
- Create a spreadsheet with the columns: `IdChat`, `Nome da Conversa`, and `Mensagem`
- In the **Append row in sheet** node, replace `YOUR_SPREADSHEET_ID` with your actual document ID

> Your spreadsheet ID is found in the URL: `https://docs.google.com/spreadsheets/d/YOUR_SPREADSHEET_ID/edit`

### 4. Configure Z-API tokens
In the **HTTP Request** node, replace the placeholders with your real credentials:

```
URL:
https://api.z-api.io/instances/YOUR_INSTANCE_ID/token/YOUR_TOKEN/send-text

Header:
client-token: YOUR_CLIENT_TOKEN
```

Where to find these values in Z-API:
- Go to your dashboard at [app.z-api.io](https://app.z-api.io)
- Open your instance → **Credentials**
- Copy: Instance ID, Token, and Client-Token

Official `send-text` endpoint documentation:
👉 https://developer.z-api.io/message/send-text

> 🔴 **Never commit real tokens to GitHub.** Regenerate any exposed token immediately in the Z-API dashboard.

---

## 🌐 Exposing Local n8n with ngrok

Z-API needs a public URL to call your webhook. If n8n is running locally, use **ngrok**:

### Installation
Download at: https://ngrok.com/download

### Usage
```bash
ngrok http 80
```

Copy the generated URL (e.g. `https://abc123.ngrok-free.app`) and paste it into Z-API:

**Z-API Dashboard → Webhooks → On receive:**
```
https://abc123.ngrok-free.app/webhook/receber-mensagem-zapi
```

### ⚠️ n8n Webhook URL reference

| Situation | URL to use |
|-----------|-----------|
| Testing (workflow open in editor) | `.../webhook-test/receber-mensagem-zapi` |
| Production (workflow active) | `.../webhook/receber-mensagem-zapi` |

> The `-test` URL only works while the workflow is open in the editor and in listening mode. For continuous use, activate the workflow with the toggle and use the URL without `-test`.

### ngrok Free Plan Limitation
The URL changes every time you restart ngrok. To avoid this:
- Use a paid ngrok plan (static URL)
- Or use **Cloudflare Tunnel** with no account required: `cloudflared tunnel --url http://localhost:80`
- Or host n8n on a server with a fixed IP or domain

---

## 📦 Z-API Payload — Fields Used

When a message arrives, Z-API sends a JSON body. The fields used in this workflow are:

| Field | Usage |
|-------|-------|
| `body.connectedPhone` | Session memory key and reply destination |
| `body.text.message` | The received message text |
| `body.chatName` | Contact or group name |
| `body.isGroup` | Filter — `true` if the message is from a group |
| `body.isNewsletter` | Filter — `true` if from a newsletter channel |
| `body.broadcast` | Filter — `true` if from a broadcast list |
| `body.fromApi` | Filter — `true` if the message was sent by the API itself |

---

## 👥 Adapting for Groups

By default, the **IF** node blocks group messages (`isGroup is false`).

**To receive messages from groups**, change the `isGroup` condition from `is false` to `is true` — or remove that condition entirely to process both individual and group messages.

**Reply destination field in groups:**

In individual chats, `body.connectedPhone` contains the contact's number. In groups, it returns the bot's own number. The correct field for replying to a group is `body.phone` or `body.chatId`, which contains the group ID (e.g. `120363xxxxxx@g.us`).

Update the **Edit Fields** node for groups:
```
IdChat: {{ $json.body.phone }}   ← use this for groups
```

The `phone` field in the **HTTP Request** body must also use this value.

> ⚠️ Always keep the `fromApi is false` condition to prevent the bot from responding to its own messages and causing an infinite loop.

---

## ⚠️ Limitations

- **Built for self-testing**: this workflow was designed for the creator to test the agent by messaging their own number via WhatsApp. In production, the number connected to Z-API should not be the same number used for testing.
- **Volatile memory**: conversation history is lost when n8n restarts.
- **Text only**: the workflow does not process audio, images, or documents — only `text.message`.
- **No error handling**: if Gemini or Z-API fails, the workflow stops silently with no notification.
- **ngrok free plan**: the URL changes on every restart, requiring a manual update in Z-API.

---

## 🔗 Useful Links

- Z-API Documentation: https://developer.z-api.io
- n8n Documentation: https://docs.n8n.io
- ngrok: https://ngrok.com
- Cloudflare Tunnel (no account): https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare
- Google Gemini API: https://ai.google.dev