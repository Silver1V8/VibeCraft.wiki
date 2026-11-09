<p align="center">
  <img src="https://raw.githubusercontent.com/Silver1V8/VibeCraft/main/rag/static/vibecraft-logo.svg" width="640" alt="VibeCraft, Graph RAG">
</p>

<p align="center"><em>Cita la norma che vale, non quella che somiglia di più.</em></p>

**VibeCraft** è una console Graph-RAG locale per la governance documentale (FastAPI + Qdrant +
Ollama + BGE-M3). Indicizza i documenti normativi e il codice che dovrebbe implementarli e,
quando risponde, pesa l'**autorità** di ogni fonte, la **precedenza** fra fonti in conflitto e
la **fiducia sul cammino** del grafo che l'ha portata lì.

Di default tutto gira in locale: i documenti escono dalla macchina solo se nelle Impostazioni
della console scegli un modello cloud.

> **Le risposte sono ancorate alle fonti, non garantite.** Citazioni e punti aperti restano da
> verificare. Quando il contesto non contiene la risposta, `/ask` lo dice invece di inventarla:
> si è astenuto su 15 delle 17 domande a cui il corpus non risponde (misura del 3 novembre 2026).

## Il risultato in una riga

Golden set di 58 casi, misura del 30 ottobre 2026, stesso corpus e stesso indice:

| | recall@1 | MRR | casi avversariali al primo posto |
|---|---|---|---|
| Autorità quasi spenta (α 0,1) | 0,690 | 0,802 | 2 su 5 |
| **Autorità calibrata (α 0,3), in produzione** | **0,724** | **0,818** | **5 su 5** |

Come si legge e come si riproduce: [Eval e qualità](Eval-e-qualita).

## Da dove partire

| Se vuoi… | Vai a |
|---|---|
| provarlo in 10 minuti | [Installazione](Installazione) |
| capire perché non è un RAG qualunque | [Concetti chiave](Concetti-chiave) |
| sapere com'è fatto dentro | [Architettura](Architettura) |
| usare la console: `/ask`, pipeline, Intake, mappe | [Console e pipeline](Console-e-pipeline) |
| gestire progetti, reindex, versioni e rollback | [Progetti e indice](Progetti-e-indice) |
| scegliere i modelli LLM, variabili, MCP | [Configurazione](Configurazione) |
| esporlo in rete senza farsi male | [Sicurezza](Sicurezza) |
| misurare il retrieval prima di un merge | [Eval e qualità](Eval-e-qualita) |
| contribuire | [Contribuire](Contribuire) |
| una risposta veloce | [FAQ](FAQ) |
| il documento di riferimento completo | [Documentazione di riferimento](Documentazione-di-riferimento) |

## Per chi è

| Conviene se | Non conviene se |
|---|---|
| il corpus è normativo e stratificato, e la risposta sta in più documenti che possono contraddirsi | i documenti sono pochi e tutti li conoscono già |
| serve una risposta **verificabile**, con la fonte e il peso che l'ha fatta vincere | serve un assistente conversazionale rapido |
| i dati non devono uscire dalla macchina | va bene un servizio esterno |

## Come è tenuta questa wiki

La wiki è una **mappa**: spiega in breve e rimanda ai documenti del repository, che restano la
fonte canonica (italiano canonico, inglese per README e INSTALL). Quando un dettaglio qui e un
file del repository non coincidono, vale il file del repository.

---

### English

VibeCraft is a local Graph-RAG console for document governance. In a norms corpus, the text
that *explains* a rule often outranks the one that *establishes* it in plain semantic search;
VibeCraft weighs declared authority, precedence and graph-path trust, and cites the rule that
applies. This wiki is written in Italian, the project's canonical language. English entry
points: [README](https://github.com/Silver1V8/VibeCraft#english) ·
[INSTALL.en.md](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.en.md) ·
[rag/README.en.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/README.en.md) ·
[User manual](https://github.com/Silver1V8/VibeCraft/blob/main/rag/static/manuale/manuale-utente.en.html).
