# Concetti chiave

## Il problema

In un corpus normativo il testo che **spiega** una regola (una nota di metodologia, un
riepilogo, una checklist) usa lo stesso vocabolario di quello che la **stabilisce**, ed è più
discorsivo e più denso di parole chiave. Vince il confronto semantico e perde quello che conta:
un RAG generico cita lui al posto della norma.

VibeCraft aggiunge al retrieval tre segnali dichiarati, misurati e calibrati.

## 1. Autorità dichiarata

Ogni documento dichiara nel frontmatter la sua `classification` e un peso `authority`. Il peso
entra nella formula del ranking, non solo nell'interfaccia:

```
moltiplicatore = (1 − α) + α · peso        con α = boost_alpha = 0,3
```

Pesi per classe ([rag_config.yaml](https://github.com/Silver1V8/VibeCraft/blob/main/rag/rag_config.yaml), blocco `authority:`):

| Classe | Peso |
|---|---|
| `IRON_MEMORY` | 1,0 |
| `AUTHORIZATION_POLICY` | 0,9 |
| `DATA_DICTIONARY` | 0,7 |
| `METHODOLOGY` | 0,5 |
| classi non elencate (es. requisiti, spec) | 0,7 |

Gli stati `ARCHIVED`, `DEPRECATED`, `HISTORICAL` e `OBSOLETE` moltiplicano il peso per 0,3.
**La freschezza non è autorità**: una data recente non fa vincere nessuno.

### Peso di sezione

Fra sezioni sorelle dello stesso documento il peso di documento è identico, quindi α non può
separarle. Una sezione che **cita** un codice di regola (in una tabella, una checklist, uno
scenario Gherkin) senza dichiararlo nel proprio titolo è una riformulazione e pesa
`section_restatement_weight` = 0,92. Chi **enuncia** il vincolo resta a peso pieno.

## 2. Precedenza

Quando due documenti della stessa classe e autorità si contraddicono, vince quello indicato da
una relazione esplicita nel frontmatter (`precedence_relation: "SUPERA_IN_PRIORITÀ"`). È il
segnale più preciso: risponde per coppia specifica, non per classe.

## 3. Fiducia sul cammino del grafo

Ogni arco del grafo ha una **natura** e un'affidabilità:

| Natura | Affidabilità | Esempio |
|---|---|---|
| strutturale | 1,0 | sezione → documento (`PART_OF`), documento → entità (`MENTIONS`) |
| curata | 0,9 | relazione dichiarata da un umano nel frontmatter |
| inferita | 0,6 | codice → sezione (`IMPLEMENTS`, per similarità coseno) |

Una fonte raggiunta per un cammino fragile pesa meno di una raggiunta per un cammino solido.

## Il grafo risponde da solo

Le domande strutturali («quali relazioni ha X», «cosa impatta se modifico Y», «quali entità
esistono») vanno direttamente al grafo tramite un router deterministico, senza chiamare l'LLM.

## Perché questi numeri e non altri

α non è stato scelto a intuito (S11, 7 settembre 2026): griglia congiunta di 2.160 punti,
5-fold × 5 seed, vincitore confermato fuori campione. La moltiplicazione piena (α 1), quella che
la norma prescriveva, costava 15 punti di recall@5: **si è emendata la norma, non i numeri**.

`boost_alpha`, `graph_context_max_chunks` e `section_restatement_weight` sono **accoppiati**:
non se ne cambia mai uno da solo. Vedi [Eval e qualità](Eval-e-qualita#calibrazione).

Storia completa: [ADR 0002 — Autorità dichiarata e fiducia sul cammino](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/0002-autorita-dichiarata-e-fiducia-sul-cammino.md).

## Il corpus di esempio

La [baseline di governance](https://github.com/Silver1V8/VibeCraft/blob/main/templates/docs/README.md) inclusa è organizzata per livelli:

| Cartella | Contenuto |
|---|---|
| `00_meta_governance` | regole su come si scrivono e si governano i documenti |
| `01_architecture_norms` | norme architetturali |
| `02_specs_normative` | specifiche normative |
| `03_changes_historical` | modifiche storiche; nel seme c'è solo `fe1-canvas-review.md`, distrattore dei casi avversariali del golden set |
| `04_knowledge_informative` | conoscenza informativa (metodologie, note) |
| `05_project_specs` | spec di progetto |
