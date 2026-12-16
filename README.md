# IA-Api: clientes Gemini e Groq em Node.js

Dois módulos Node.js que enviam um prompt de texto para LLMs (Google Gemini e Groq/Llama) e devolvem a resposta como string. Usam apenas o `fetch` nativo do Node, sem SDKs nem dependências. Serviram de base para a skill [alexa-smart-brain](https://github.com/CesarOncala/alexa-smart-brain).

> 🇺🇸 English version below.

## Funcionalidades

- `callGemini(prompt)` (`gemini-ia.js`): chama o modelo `gemini-2.5-flash` pela API REST do Gemini, com uma instrução de sistema (persona de assistente pessoal) e `temperature` 0.7. Em caso de falha, devolve uma frase de erro em vez de lançar exceção.
- `callGroq(prompt)` (`groq-ia.js`): chama o modelo `llama-3.3-70b-versatile` pelo endpoint compatível com OpenAI da Groq.
- Histórico de conversa em memória no cliente Groq: guarda as últimas mensagens (descarta as mais antigas quando passa de 11 entradas) para manter o contexto entre perguntas. `resetChatHistory()` limpa o histórico.
- Se a chamada à Groq falhar, a última pergunta é removida do histórico e o erro é repassado.

## Tecnologias

Node.js · JavaScript (CommonJS) · Fetch API · Google Gemini API · Groq API (Llama 3.3 70B)

## Configuração

As chaves de API são lidas de variáveis de ambiente. Copie `.env.example` para `.env` e preencha:

| Variável | Uso |
|---|---|
| `GEMINI_API_KEY` | Chave da API do Google Gemini (`gemini-ia.js`) |
| `GROQ_API_KEY` | Chave da API da Groq (`groq-ia.js`) |

O arquivo `.env` está no `.gitignore` e não deve ser versionado.

## Como rodar

Requisitos: Node.js 20 ou mais novo (por causa do `fetch` nativo e da flag `--env-file`). Não há dependências para instalar.

O `index.js` só importa os dois módulos; não há servidor HTTP nem script de exemplo. Para testar direto pelo terminal:

```bash
cp .env.example .env   # e preencha as chaves

node --env-file=.env -e "require('./groq-ia').callGroq('Qual a capital do Brasil?').then(console.log)"
node --env-file=.env -e "require('./gemini-ia').callGemini('Qual a capital do Brasil?').then(console.log)"
```

Para usar em outro projeto, importe as funções:

```js
const { callGemini } = require('./gemini-ia');
const { callGroq } = require('./groq-ia');
```

---

## 🇺🇸 English

Two small Node.js modules that send a text prompt to an LLM and return the answer as a string: `callGemini` (Google Gemini `gemini-2.5-flash`, with a system instruction) and `callGroq` (Groq `llama-3.3-70b-versatile`, with an in-memory chat history trimmed to the most recent messages). They use only Node's native `fetch`, with no SDK or dependencies, and were the base for the `alexa-smart-brain` Alexa skill.

**Configuration:** set `GEMINI_API_KEY` and `GROQ_API_KEY` (copy `.env.example` to `.env`).

**Run (Node 20+):** `index.js` only imports the modules, so call them directly:

```bash
node --env-file=.env -e "require('./groq-ia').callGroq('Hello').then(console.log)"
```
