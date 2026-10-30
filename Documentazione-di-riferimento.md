# Documentazione di riferimento

I file del repository sono la fonte canonica. Italiano canonico; README e INSTALL hanno anche la
versione inglese.

## Presentazione e installazione

| Documento | Contenuto |
|---|---|
| [README.md](https://github.com/Silver1V8/VibeCraft/blob/main/README.md) | presentazione, numeri, avvio rapido (IT + EN) |
| [INSTALL.md](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.md) · [INSTALL.en.md](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.en.md) | installazione, progetti, aggiornamenti, scalabilità, configurazione, MCP, sicurezza |
| [Percorso guidato](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/percorso-guidato.html) · [EN](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/percorso-guidato.en.html) | un caso reale dall'inizio alla fine |
| [Manuale utente](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/manuale-utente.html) · [EN](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/manuale-utente.en.html) | i controlli della console, capitolo per capitolo |
| [templates/docs/README.md](https://github.com/Silver1V8/VibeCraft/blob/main/templates/docs/README.md) | la baseline di governance inclusa |

## Guida operativa (`rag/docs/`)

| Pagina | Tema |
|---|---|
| [rag/README.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/README.md) | indice e stato documentato |
| [Progetti separati](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/progetti.md) | root, ID e isolamento dei progetti |
| [LLM: layer unico, provider per step](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/llm.md) | provider e modello per scopo, menu Impostazioni, budget |
| [Reindex automatico](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/reindex.md) | coda, journal, writer lock, webhook |
| [Intake & Import](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/intake.md) | conversione, staging, import di progetti |
| [Eval del retrieval e CI](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/eval-e-ci.md) | golden set, eval gate, CI, giudice di attribuzione |
| [Benchmark baseline](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/benchmark.md) | latenza e delta |
| [Streaming e repliche locali](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/streaming-repliche.md) | streaming, repliche opt-in, limiti |
| [Artefatti dell'indice ed embedding](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/indice-e-embedding.md) | blue/green, bge-m3, embedding su GPU |
| [Grafo, drift e code index](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/grafo-e-code-index.md) | drift, entità, parser, ponte `CALLS` |
| [Agenti, MCP e verifica multi-progetto](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/agenti-e-mcp.md) | runner dell'agente, MCP di sola lettura |

## Decisioni e registri (`rag/adr/`)

| Documento | Contenuto |
|---|---|
| [Indice degli ADR](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/README.md) | tutte le decisioni e le altre tracce |
| [ADR 0001](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/0001-multi-agent-scartato.md) | multi-agent supervisor scartato |
| [ADR 0002](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/0002-autorita-dichiarata-e-fiducia-sul-cammino.md) | autorità dichiarata e fiducia sul cammino |
| [DISTRIBUTION.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/DISTRIBUTION.md) | packaging, Python 3.14, forcelle |
| [PIPELINE_GATE.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/PIPELINE_GATE.md) | gate operativo della pipeline, ciclo end-to-end |
| [SCALABILITA_SIDECAR_DELTA_MATRICE.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/SCALABILITA_SIDECAR_DELTA_MATRICE.md) | scalabilità: matrice finale e decisioni |

## Sicurezza e progetto

| Documento | Contenuto |
|---|---|
| [rag/SECURITY_SURFACE.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/SECURITY_SURFACE.md) | ogni route HTTP e tool MCP con le sue protezioni |
| [SECURITY.md](https://github.com/Silver1V8/VibeCraft/blob/main/SECURITY.md) | versioni supportate e segnalazione delle vulnerabilità |
| [CONTRIBUTING.md](https://github.com/Silver1V8/VibeCraft/blob/main/CONTRIBUTING.md) | ambiente, controlli, regole |
| [CODE_OF_CONDUCT.md](https://github.com/Silver1V8/VibeCraft/blob/main/CODE_OF_CONDUCT.md) | codice di condotta |
| [LICENSE](https://github.com/Silver1V8/VibeCraft/blob/main/LICENSE) | Apache-2.0 |

## Evidenze

| Documento | Contenuto |
|---|---|
| [rag/eval/results/](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/results/README.md) | risultati delle eval e dei gate |
| [archive/README.md](https://github.com/Silver1V8/VibeCraft/blob/main/archive/README.md) | evidenze storiche delle misure: non è il prodotto |

## Fuori dal repository

| Risorsa | |
|---|---|
| [Release](https://github.com/Silver1V8/VibeCraft/releases) | versioni pubblicate |
| [Immagine GHCR](https://github.com/Silver1V8/VibeCraft/pkgs/container/vibecraft) | `ghcr.io/silver1v8/vibecraft` |
| `/infografica` e `/docs` | con il server acceso: il flusso illustrato e l'OpenAPI (solo su loopback) |
