# Case 1 — Agente de IA via Link na Web

Fluxo n8n com um agente de IA acessível diretamente pelo navegador, sem necessidade de WhatsApp ou integrações externas. Ideal para testar o comportamento do agente antes de conectar ao WhatsApp.

---

## 🗺️ Fluxo

```
Chat Trigger (Web UI)
    └── Edit Fields (mapeia sessionId e chatInput)
        └── Append row in sheet (Google Sheets - Case1)
            └── AI Agent (Google Gemini)
                ├── Simple Memory (contexto por sessão)
                ├── Wikipedia (ferramenta)
                └── Calculator (ferramenta)
                    └── No Operation
```

---

## ⚙️ Configuração

### 1. Importe o JSON no n8n
`Menu → Workflows → Import from file → ChatProjectWithAI.json`

### 2. Configure as credenciais

| Nó | Credencial necessária |
|----|----------------------|
| Google Gemini Chat Model | Google Gemini (PaLM) API Key |
| Append row in sheet | Google Sheets OAuth2 |

### 3. Configure o Google Sheets
- Crie uma planilha com as colunas: `IdChat` e `Mensagem`
- No nó **Append row in sheet**, atualize o `documentId` com o ID da sua planilha

### 4. Ative o workflow
- Clique no toggle **Active** no canto superior direito
- Acesse o link gerado pelo nó **When chat message received** no navegador

---

## 🧠 Comportamento do Agente

O agente está configurado para ser um assistente de suporte, com as seguintes características:
- Respostas educadas e bem-humoradas
- Uso de emojis para humanizar a conversa
- Memória de sessão (lembra o contexto da conversa atual)
- Acesso à Wikipedia para buscar informações
- Calculadora para operações matemáticas

Para alterar o comportamento, edite o campo `systemMessage` no nó **AI Agent**.

---

## ⚠️ Limitações

- A memória é **volátil** — reiniciar o n8n apaga o histórico de conversas
- Cada sessão é identificada pelo `sessionId` gerado automaticamente pelo n8n
- Este case **não envia respostas para o WhatsApp** — é apenas para teste via interface web