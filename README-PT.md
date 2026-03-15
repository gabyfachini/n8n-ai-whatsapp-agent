# 🤖 n8n AI WhatsApp Agent

Dois fluxos de automação com IA construídos no **n8n**, usando **Google Gemini** como modelo de linguagem e **Google Sheets** para registro de conversas.

| Case | Descrição |
|------|-----------|
| `case1-web-agent` | Agente de IA acessível via link na web (sem WhatsApp) |
| `case2-whatsapp-agent` | Agente de IA integrado ao WhatsApp via Z-API |

---

## 📁 Estrutura do Repositório

```
n8n-ai-whatsapp-agent/
│
├── README.md                        ← Este arquivo
├── .gitignore
│
├── case1-web-agent/
│   ├── ChatProjectWithAI.json       ← Importar no n8n
│   └── README.md
│
└── case2-whatsapp-agent/
    ├── ChatProjectWithAIandWhatsApp.json  ← Importar no n8n
    └── README.md
```

---

## ⚙️ Pré-requisitos Gerais

- [n8n](https://n8n.io/) instalado (local ou cloud)
- Conta Google com acesso ao **Google Gemini API**
- Conta **Google Sheets** para registro dos logs
- Para o Case 2: conta no **Z-API** e **ngrok** (para o caso de estar usando o n8n localmente)

---

## ⚠️ Segurança — Leia antes de fazer qualquer commit

Os JSONs exportados do n8n podem conter **tokens e credenciais reais**. Antes de subir para o GitHub:

- Substitua todos os tokens do Z-API por placeholders (ex: `SUA_INSTANCE_ID`, `SEU_TOKEN`)
- Revogue e regenere qualquer token que tenha sido exposto
- Nunca suba arquivos `.env` com credenciais reais