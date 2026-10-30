# Architettura

Dettaglio: [rag/README.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/README.md) e le pagine di [rag/docs/](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/README.md).

## Lo stack

| Componente | Ruolo |
|---|---|
| **FastAPI** | console web, API HTTP, pagine server-side (porta 8000, bind `127.0.0.1`) |
| **Qdrant** | vector store; un'istanza ospita i namespace di tutti i progetti |
| **BGE-M3** | embedding denso, lessicale e multivettore (ColBERT); su CPU per le query |
| **NetworkX** | grafo di documenti, sezioni, entità e simboli di codice |
| **Ollama** | LLM locale (`qwen3.5:9b`, variante `qwen3.5:9b-text`); provider cloud facoltativi |
| **Docling / MarkItDown / openpyxl / LibreOffice** | conversione locale dei documenti in Intake |

## Il flusso di `/ask`

1. **Router**: le domande strutturali vanno al grafo, senza LLM.
2. **Retrieval ibrido**: denso + lessicale, poi **rerank ColBERT**.
3. **Moltiplicatore di autorità** per documento e peso di sezione.
4. **Contesto dal grafo** con fiducia sul cammino (al massimo `graph_context_max_chunks` = 3 chunk).
5. **Codice implementante** delle sezioni recuperate, dal code index.
6. **Generazione** con fonti e citazioni; risposta in JSON o in streaming NDJSON.

## Struttura di `rag/`

| Cartella / file | Cosa contiene |
|---|---|
| `core/` | logica pura, senza FastAPI: retrieval, router, chunking, grafo, indicizzazione, pipeline, drift, intake, LLM. Le risorse (grafo, Qdrant, modello) arrivano come parametri, mai da globali. Configurazione in `core/config.py` |
| `core/indexing/` | full rebuild, piano e applicazione del delta, manifest, integrità |
| `api/` | solo HTTP: `routes_*.py` sottili che iniettano lo `state` nelle funzioni core; sicurezza in `api/deps.py` |
| `server.py`, `index.py` | shim di avvio (server e CLI di indicizzazione): nessuna logica |
| `mcp_server.py` | adattatore MCP stdio di sola lettura |
| `rag_config.yaml` | parametri di retrieval e LLM, molti calibrati |
| `eval/` | golden set, runner dell'eval, calibrazione |
| `templates/`, `static/` | pagine della console, JS per pagina, CSS Tailwind precompilato, manuali |
| `adr/` | decisioni architetturali |
| `docs/` | guida operativa (fuori dal corpus indicizzato) |
| `tests/` | suite pytest e test browser `.cjs` |

**Perché `rag/docs/` e non `docs/`**: `docs/` nella root di un progetto è il **corpus** del
Graph-RAG. Mettere lì guida operativa o ADR li farebbe entrare nel retrieval.

## Indicizzazione

- **Chunking per sezione**: un chunk per sezione (`doc#NN-slug`), con frontmatter e gerarchia.
- **Code index**: parsing AST del codice in `code/` → simboli, archi `IMPLEMENTS` verso le sezioni
  e, dal 29 ottobre 2026, archi `CALLS` dalle chiamate HTTP del frontend agli endpoint Minimal API
  del backend. Vedi [Grafo, drift e code index](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/grafo-e-code-index.md).
- **Delta copy-on-write**: una nuova collection riceve i punti invariati del padre e si
  ri-embeddano solo i sorgenti cambiati.
- **Blue/green**: ogni build è una versione in `database/versions/`; la promozione è uno swap
  atomico dell'alias Qdrant, preceduto dall'eval gate. Rollback istantaneo.
- **Embedding su GPU solo per il reindex**: un worker a vita breve; un full rebuild scarica Ollama
  per liberare VRAM. `/ask` resta su CPU, perché la GPU è riservata all'LLM.

Dettaglio: [Artefatti dell'indice ed embedding](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/indice-e-embedding.md) ·
[Reindex automatico](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/reindex.md).

## Decisioni architetturali

| ADR | Titolo | Stato |
|---|---|---|
| [0001](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/0001-multi-agent-scartato.md) | Multi-agent supervisor scartato | scartato, con trigger di riapertura |
| [0002](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/0002-autorita-dichiarata-e-fiducia-sul-cammino.md) | Autorità dichiarata e fiducia sul cammino del grafo | accettato e attuato |

Altri registri e piani (distribuzione, gate della pipeline, scalabilità): [rag/adr/](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/README.md).
