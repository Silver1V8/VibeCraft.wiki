# Progetti e indice

Dettaglio: [Progetti separati](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/progetti.md) ·
[Reindex automatico](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/reindex.md) ·
[Artefatti dell'indice ed embedding](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/indice-e-embedding.md) ·
[INSTALL.md § Aggiornare senza perdere l'indice](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.md#aggiornare-senza-perdere-lindice).

## Progetti separati

Ogni progetto ha una root con `project.yaml`, `code/`, `docs/`, `changes/` e `database/`, sotto
`VIBECRAFT_PROJECTS_DIR` (default `<installazione>/projects`). L'indice legge soltanto `docs/` e
`code/` della root del progetto selezionato.

- **Nuovo progetto** crea la root vuota: importi codice e documenti da Intake, poi indicizzi.
- **Apri progetto esistente** registra una root VibeCraft senza copiarla. In Docker monta la
  cartella sotto `/app/projects/<cartella>`.
- Il progetto iniziale `legacy` (`projects/legacy/`) riceve al primo avvio una copia verificata
  della baseline di `templates/`.
- Rinomina cambia solo il nome visualizzato: id, cartella e namespace Qdrant restano invariati.

Un solo Qdrant, namespace distinti: alias `vibecraft_<id>` e collection `vibecraft_<id>__<versione>`.
Cache, grafo, staging, job, gate e storico sono per progetto. Cambiare progetto in console non
cambia il target di un lavoro già avviato.

| Dove | Come si sceglie il progetto |
|---|---|
| console | `?project=<id>` o il selettore (vale per scheda) |
| API | header `X-VibeCraft-Project: <id>`; senza header, `legacy` |
| CLI | `uv run python index.py --project <id> …` |
| MCP | `VIBECRAFT_PROJECT_ID=<id>` nell'ambiente del client, fisso per sessione |

Non sono previsti ricerca cross-project né ACL per progetto.

## Indicizzare

Da `rag/` (in Docker: `docker compose --profile cpu run --rm app-cpu python index.py …`):

```bash
uv run python index.py --project <id>                 # full rebuild
uv run python index.py --project <id> --incremental   # delta: no-op se nulla è cambiato
uv run python index.py --project <id> --index-status
uv run python index.py --project <id> --check-integrity
uv run python index.py --project <id> --rollback      # versione precedente (o NOME_VERSIONE)
```

- **Delta copy-on-write** (default, `VIBECRAFT_DELTA_MODE=cow`): nuova collection con i punti
  invariati del padre, ri-embedding dei soli sorgenti cambiati. Se il padre non è riusabile si
  ripiega sul full rebuild e il motivo resta in `fallback_reason` del job.
- **Blue/green**: ogni build è una versione; la promozione è uno swap atomico dell'alias, dopo
  l'**eval gate** (vedi [Eval e qualità](Eval-e-qualita#eval-gate)). Versioni conservate: 5
  (`VIBECRAFT_INDEX_KEEP`).
- **Full rebuild dopo modifiche al codice di indicizzazione**: riavvia il server *prima* di
  lanciarlo, altrimenti il rebuild gira con il codice vecchio.

## Reindex automatico

- `POST /api/reindex` avvia un reindex incrementale in background e risponde `202` con un
  `job_id`; `GET /api/reindex/{job_id}` ne riporta lo stato.
- Coda con coalescing: al massimo un job in esecuzione e uno in attesa; i `changed_paths` delle
  richieste accodate vengono fusi.
- Lo storico dei job è persistente ai riavvii (journal `database/reindex_jobs.jsonl`); i job
  interrotti da un crash vengono marcati `interrupted`.
- Un job notturno e uno settimanale tengono l'indice allineato: vedi [Reindex automatico](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/reindex.md).

## Dopo un aggiornamento

Chiedi al sistema se l'indice è ancora valido invece di reindicizzare per abitudine:

```bash
uv run python index.py --index-status
uv run python index.py --check-integrity
```

| Cosa è cambiato | Cosa serve |
|---|---|
| sorgenti di un progetto | `--incremental` |
| il **modello di embedding** | **full rebuild** obbligatorio: il manifest registra il modello, la differenza è rilevata |
| il **formato degli artefatti** | ColBERT NPZ versionato → `--migrate-colbert-npy`; indici solo pickle → rebuild |

## Migrare un'installazione con dati storici

Se l'apertura restituisce `project_migration_required`, ferma server e altri writer e, da `rag/`:

```bash
uv run --frozen python -m scripts.migrate_project_layout
```

Conserva l'id `legacy`, gli originali e le vecchie collection; è riprendibile dopo
un'interruzione (`--repair` per un alias incompleto). Dettagli:
[INSTALL.md § Migrare un'installazione esistente](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.md#migrare-uninstallazione-esistente).

## Backup coerente

Registry, manifest, `code/ docs/ changes/ database/` di ogni root (anche esterne), volume legacy e
`qdrant_storage` con le collection corrispondenti; i volumi dei modelli se vuoi evitare i
download. Ferma le scritture durante il backup.
