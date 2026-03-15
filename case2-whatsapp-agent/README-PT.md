# Case 2 — Agente de IA integrado ao WhatsApp (Z-API)

Fluxo n8n que recebe mensagens do WhatsApp via **Z-API**, processa com **Google Gemini** e responde automaticamente na conversa. Registra todos os leads no **Google Sheets**.

---

## 🗺️ Fluxo

```
Webhook (POST /receber-mensagem-zapi)
    └── IF (filtra grupos, newsletters, broadcast e mensagens da própria API)
        ├── [true]  Edit Fields (mapeia connectedPhone, text.message, chatName)
        │               └── Append row in sheet (Google Sheets - Case2)
        │                       └── AI Agent (Google Gemini)
        │                               ├── Simple Memory
        │                               ├── Wikipedia
        │                               └── Calculator
        │                                       └── HTTP Request (Z-API send-text)
        │                                               └── No Operation
        └── [false] No Operation (ignora a mensagem)
```

---

## ⚙️ Configuração

### 1. Importe o JSON no n8n
`Menu → Workflows → Import from file → ChatProjectWithAIandWhatsApp.json`

### 2. Configure as credenciais

| Nó | Credencial necessária |
|----|----------------------|
| Google Gemini Chat Model | Google Gemini (PaLM) API Key |
| Append row in sheet | Google Sheets OAuth2 |
| HTTP Request (Z-API) | Tokens da instância Z-API (ver abaixo) |

### 3. Configure o Google Sheets
- Crie uma planilha com as colunas: `IdChat`, `Nome da Conversa` e `Mensagem`
- No nó **Append row in sheet**, atualize o `documentId` com o ID da sua planilha

### 4. Configure os tokens do Z-API
No nó **HTTP Request**, substitua os placeholders pelos seus dados reais:

```
URL:
https://api.z-api.io/instances/SUA_INSTANCE_ID/token/SEU_TOKEN/send-text

Header:
client-token: SEU_CLIENT_TOKEN
```

> ⚠️ **Nunca suba tokens reais para o GitHub.** Regenere qualquer token exposto imediatamente no painel do Z-API.

Onde encontrar esses valores no Z-API:
- Acesse seu painel em [app.z-api.io](https://app.z-api.io)
- Entre na sua instância → **Credenciais**
- Copie: Instance ID, Token e Client-Token

Documentação oficial do endpoint `send-text`:
👉 https://developer.z-api.io/message/send-text

---

## 🌐 Expondo o n8n local com ngrok

O Z-API precisa de uma URL pública para chamar seu webhook. Se o n8n estiver rodando localmente, use o **ngrok**:

### Instalação
Baixe em: https://ngrok.com/download

### Uso
```bash
ngrok http 80
```

Copie a URL gerada (ex: `https://abc123.ngrok-free.app`) e configure no Z-API:

**Painel Z-API → Webhooks → Ao receber:**
```
https://abc123.ngrok-free.app/webhook/receber-mensagem-zapi
```

### ⚠️ Atenção às URLs do n8n

| Situação | URL a usar |
|----------|-----------|
| Testando (workflow aberto) | `.../webhook-test/receber-mensagem-zapi` |
| Em produção (workflow ativo) | `.../webhook/receber-mensagem-zapi` |

> A URL com `-test` só funciona enquanto o workflow está aberto no editor e em modo de escuta. Para uso contínuo, ative o workflow com o toggle e use a URL sem `-test`.

### Limitação do ngrok gratuito
A URL muda toda vez que você reinicia o ngrok. Para evitar isso:
- Use o plano pago do ngrok (URL fixa)
- Ou use o **Cloudflare Tunnel** sem conta: `cloudflared tunnel --url http://localhost:80`
- Ou hospede o n8n em um servidor com IP fixo

---

## 📦 Payload do Z-API — Campos utilizados

Quando uma mensagem chega, o Z-API envia um JSON no body. Os campos usados neste fluxo são:

| Campo | Uso no fluxo |
|-------|-------------|
| `body.connectedPhone` | ID da sessão de memória e destino da resposta |
| `body.text.message` | Texto da mensagem recebida |
| `body.chatName` | Nome do contato ou grupo |
| `body.isGroup` | Filtragem — `true` se for grupo |
| `body.isNewsletter` | Filtragem — `true` se for newsletter |
| `body.broadcast` | Filtragem — `true` se for lista de transmissão |
| `body.fromApi` | Filtragem — `true` se a mensagem veio da própria API |

---

## 👥 Adaptação para Grupos

Por padrão, o nó **IF** bloqueia mensagens de grupos (`isGroup is false`).

**Para receber mensagens de grupos**, altere a condição `isGroup` de `is false` para `is true` — ou remova essa condição para processar ambos.

**Campo de destino da resposta em grupos:**

Em conversas individuais, `body.connectedPhone` contém o número do contato. Em grupos, ele retorna o número do próprio bot. O campo correto para responder no grupo é `body.phone` ou `body.chatId`, que contém o ID do grupo (ex: `120363xxxxxx@g.us`).

Atualize o nó **Edit Fields** para grupos:
```
IdChat: {{ $json.body.phone }}   ← use este para grupos
```

E no nó **HTTP Request**, o campo `phone` do body também deve usar esse valor.

> ⚠️ Mantenha sempre a condição `fromApi is false` para evitar que o bot responda às próprias mensagens e entre em loop infinito.

---

## ⚠️ Limitações deste fluxo

- **Criado para testes com número próprio**: o fluxo foi desenvolvido para o criador testar o agente enviando mensagens para si mesmo via WhatsApp. Em produção, o número conectado ao Z-API não deve ser o mesmo número que está testando.
- **Memória volátil**: o histórico de conversa é perdido ao reiniciar o n8n.
- **Apenas texto**: o fluxo não processa áudios, imagens ou documentos — apenas `text.message`.
- **Sem tratamento de erros**: se o Gemini ou o Z-API falharem, o fluxo para sem notificação.
- **ngrok gratuito**: a URL muda a cada reinício, exigindo atualização manual no Z-API.

---

## 🔗 Links úteis

- Documentação Z-API: https://developer.z-api.io
- Documentação n8n: https://docs.n8n.io
- ngrok: https://ngrok.com
- Cloudflare Tunnel (sem conta): https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare
- Google Gemini API: https://ai.google.dev