# Console e pipeline

Manuali completi, consultabili anche dalla console (pulsante **Guida**):
[Manuale utente](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/manuale-utente.html) ·
[Percorso guidato](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/percorso-guidato.html), un caso reale dall'inizio alla fine.

## Le pagine

| Pagina | A cosa serve |
|---|---|
| `/` | home dei progetti (recenti, ricerca, nuovo, apri cartella esistente), poi la dashboard del progetto con le domande al corpus |
| `/pipeline` | dalla domanda alla modifica: Explore → Canvas → Propose → Drift → Archivia |
| `/intake` | unico ingresso di nuova conoscenza: generazione, import documenti, import progetti |
| `/analysis` | mappa del grafo, Semantic Map, Impact Ripple |
| `/eval` | andamento nel tempo della qualità del retrieval |
| `/infografica` | il flusso di interrogazione illustrato |
| **Impostazioni** | lingua, tema e scelta dei modelli LLM (vedi [Configurazione](Configurazione)) |

## Le domande (`/ask`)

Ogni risposta porta le fonti, il peso che le ha fatte vincere e il codice che implementa le
sezioni recuperate. La console tiene un filo breve per progetto con le citazioni accumulate.
Non è un chatbot generico: non interroga più progetti insieme e non ha permessi per utente.
Le domande strutturali sul grafo ricevono risposta senza LLM (vedi [Concetti chiave](Concetti-chiave)).

## La pipeline

| Step | Cosa fa |
|---|---|
| **Explore** | intervista ed esplorazione del corpus ancorata al Graph-RAG |
| **Canvas** | il canvas della modifica, generato dalle norme pertinenti. Il dry-run mostra le sorgenti senza chiamare il modello; il canvas impara dalle review archiviate |
| **Propose** | la Spec con scenari Gherkin, i **punti aperti** e la validazione del contratto |
| **Drift** | confronto fra contratto (Canvas + Spec) e codice: rilievi JSON verificati in Python, riesame mirato, verdetto calcolato |
| **Archivia** | archiviazione della feature e review del canvas |

Il **tipo di sviluppo** è una sottocartella di `code/` del progetto (es. `frontend`, `backend`):
la tendina elenca quelle esistenti, **Aggiungi** ne crea una nuova.

**L'agente parte in modalità agentic solo dopo una validazione superata del contratto corrente**:
Canvas, Spec e decisioni sono congelati nel record e ricontrollati dal server prima dell'avvio.
Suggest e oneshot restano disponibili anche quando il gate blocca agentic. Un guasto del
retrieval restituisce un errore e non avvia la generazione.

Dettagli: [gate della pipeline](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/PIPELINE_GATE.md) · [check drift](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/grafo-e-code-index.md).

## Runner dell'agente

| Runner | Modalità | Accesso al contesto |
|---|---|---|
| Claude Code (`claude`) | suggest, oneshot, agentic | tre tool MCP locali |
| Ollama (`local`) | suggest, oneshot, agentic | lettura e ricerca locali; scritture confinate in agentic |
| Codex CLI (`codex`) | export del prompt | esecuzione integrata disabilitata: isolamento delle letture non verificato |
| Cursor CLI (`cursor`) | export del prompt | come Codex |

Claude e i client esterni possono inviare il contesto al proprio provider. Dettagli:
[Agenti, MCP e verifica multi-progetto](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/agenti-e-mcp.md).

## Intake & Import

Principio non negoziabile: **staging con review**. Nulla entra in `docs/` o nell'indice senza
un'approvazione esplicita; dopo la review, **Aggiorna indice** avvia l'indicizzazione.

| Formato | Motore (tutto locale) |
|---|---|
| `.md` | nativo |
| `.pdf` | Docling (se abilitato), altrimenti MarkItDown |
| `.xlsx`, `.xls` | lettura diretta con openpyxl / xlrd, senza ricalcolare le formule |
| DOCX, PPTX, HTML, TXT, CSV, JSON, XML, EPUB, MSG | MarkItDown |
| DOC, PPT | LibreOffice headless → formato moderno (già incluso nell'immagine Docker) |

Per i PDF scarica e verifica prima i pesi Docling (da `rag/`):

```bash
uv run python scripts/docling_models.py
uv run python scripts/docling_models.py --verifica
```

**Genera con LLM** scrive documenti markdown ancorati al Graph RAG del progetto. Dal 3 novembre
2026 ha uno scopo LLM proprio, **Generazione documenti (Intake)** in Impostazioni → per attività,
quindi può usare un modello cloud; senza un override segue la scelta del Canvas. Su un progetto mai
indicizzato genera senza grounding invece di fermarsi.

Le tendine della categoria, in Genera e in Approva, elencano le **cartelle reali di `docs/`**, e
**Nuova cartella docs/** ne crea una. Un documento approvato in una cartella personalizzata prende
la classe `METHODOLOGY`, la più prudente: non scavalca mai le fonti normative nel ranking.

Dettagli: [Intake & Import](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/intake.md).

## Mappe

Semantic Map e Impact Ripple vanno dalla norma all'endpoint del backend fino alla pagina del
frontend che lo chiama. Lavorano sul codice indicizzato: in un clone pubblico `templates/code/`
contiene solo segnaposto, quindi restano spente finché non importi codice nel progetto.

Impact Ripple mostra un **impatto potenziale**: ogni anello è un passo nel grafo, non un effetto
accertato. Il tratto di ogni arco dice la sua natura — strutturale (file o parser), curata
(frontmatter, non una certificazione), inferita (congettura, come gli `IMPLEMENTS` fra codice e
sezioni) o non specificata (grafo vecchio). Peso e affidabilità sono etichette dell'arco, non
probabilità calibrate, e un arco strutturale in fondo al percorso non verifica il percorso intero.
