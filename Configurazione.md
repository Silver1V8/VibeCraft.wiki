# Configurazione

## Dove sta la configurazione

| File | Cosa contiene |
|---|---|
| [`rag/.env.example`](https://github.com/Silver1V8/VibeCraft/blob/main/rag/.env.example) | le principali variabili d'ambiente; copialo in `rag/.env.local` (gitignorato, caricato all'avvio) |
| `.env` (radice) | `VIBECRAFT_API_KEY` per l'interpolazione di Compose |
| [`rag/rag_config.yaml`](https://github.com/Silver1V8/VibeCraft/blob/main/rag/rag_config.yaml) | parametri di retrieval, autorità, grafo, LLM, eval gate. Molti sono **calibrati**: leggi i commenti prima di toccarli |
| `rag/database/llm_settings.json` | le scelte del menu Impostazioni, sopra i default di `rag_config.yaml` |
| `rag/database/secrets/` | le API key inserite dal menu Impostazioni |

```bash
cp rag/.env.example rag/.env.local
```

## Modelli LLM

Dal menu **Impostazioni** della console (accanto a Guida), per tutti i progetti:

- **Tutto locale**: ogni attività su Ollama;
- **Tutto in cloud**: Anthropic, un endpoint compatibile OpenAI (OpenAI, Mistral, OpenRouter,
  Groq e simili) oppure **Claude con l'abbonamento**;
- **Per attività**: provider e modello per ciascuno scopo (drift, canvas, propose, validate,
  explore, review, ask, judge, intake). Lo scopo `intake` è la generazione documenti dell'Intake:
  senza un override proprio segue il Canvas.

Le chiavi arrivano dal menu o da `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` in `rag/.env.local`, che
hanno la precedenza. Per Claude con l'abbonamento basta il login di Claude Code sulla macchina
(`claude`, poi `/login`). **Un'attività su un modello cloud manda il suo contesto a quel provider.**

Il modello locale è `qwen3.5:9b` (variante `qwen3.5:9b-text`). `ollama_num_ctx: 16384` e
`ollama_think: false` correggono bug silenziosi (prompt troncati, risposte vuote): non sono tuning
e non vanno tolti. Dettagli: [LLM](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/llm.md).

## Variabili d'ambiente principali

| Variabile | Default | A cosa serve |
|---|---|---|
| `VIBECRAFT_HOST` | `127.0.0.1` | bind del server; fuori da loopback imposta anche la chiave |
| `VIBECRAFT_API_KEY` | — | chiave per `/api/*` e `/ask` (header `X-API-Key`); obbligatoria in Docker |
| `VIBECRAFT_ALLOWED_HOSTS` | — | nomi aggiuntivi accettati nell'header `Host`, separati da virgole, senza wildcard |
| `VIBECRAFT_BASE_URL` | — | URL pubblico del server, anche fra gli host accettati |
| `VIBECRAFT_PROJECTS_DIR` | `<installazione>/projects` | registry e nuove root dei progetti |
| `VIBECRAFT_PROJECT_ID` | `legacy` | progetto fisso per MCP e script di manutenzione |
| `VIBECRAFT_ROLE` | `standalone` | `standalone`, `reader` oppure `writer` |
| `VIBECRAFT_INDEX_MODE` | `legacy` | `legacy` oppure `immutable` |
| `VIBECRAFT_DELTA_MODE` | `cow` | delta copy-on-write oppure `rebuild` |
| `VIBECRAFT_INDEX_KEEP` | 5 | versioni dell'indice conservate |
| `VIBECRAFT_REINDEX_DEVICE` | `auto` | acceleratore per gli embedding del reindex (CUDA, Metal, OpenVINO, NPU, CPU) |
| `VIBECRAFT_ASK_MAX_ACTIVE` | 8 | richieste `/ask` attive per processo; oltre, 429 |
| `VIBECRAFT_LLM_CONCURRENCY` | 2 | generazioni `/ask` contemporanee |
| `VIBECRAFT_LOG_LEVEL` | — | livello di log |
| `QDRANT_URL` | — | Qdrant esterno; non condividerlo fra installazione nativa e Docker |

Tabella completa di limiti, ruoli e repliche: [Streaming e repliche locali](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/streaming-repliche.md).

## MCP locale

Un adattatore **stdio** di sola lettura che espone tre tool: `vibecraft_retrieve`,
`vibecraft_code_search` e `vibecraft_graph_query`. Niente scritture, niente avvio di agenti, nessuna
porta nuova. Con il backend avviato e l'indice pronto, da `rag/`:

```bash
uv run --frozen python -B mcp_server.py
```

Su Windows, per Claude Code, `rag/scripts/install_mcp.ps1` sincronizza l'ambiente e registra il
server come `vibecraft` (`-Scope user|local|project`, `-BackendUrl`). `VIBECRAFT_MCP_BACKEND_URL`
accetta solo indirizzi loopback; `VIBECRAFT_API_KEY` va ereditata dall'ambiente del client.
Dettagli: [MCP locale di sola lettura](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/agenti-e-mcp.md#mcp-locale-di-sola-lettura).

## Repliche e streaming

`POST /ask` con `"stream": true` restituisce NDJSON (`meta`, `delta`, `result`). Un writer e più
reader sulla stessa macchina sono supportati in modalità opt-in (`VIBECRAFT_ROLE=reader`,
`VIBECRAFT_INDEX_MODE=immutable`, chiave obbligatoria): vedi
[Streaming e repliche locali](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/streaming-repliche.md).
