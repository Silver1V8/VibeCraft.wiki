# Eval e qualità

Dettaglio: [Eval del retrieval e CI](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/eval-e-ci.md) ·
[Benchmark baseline](https://github.com/Silver1V8/VibeCraft/blob/main/rag/docs/benchmark.md) ·
evidenze storiche in [rag/eval/results/](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/results/README.md) e [archive/](https://github.com/Silver1V8/VibeCraft/blob/main/archive/README.md).

## Le tre misure

| Suite | Cosa misura | Comando (da `rag/`, server acceso) |
|---|---|---|
| [golden set](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/golden_set.yaml) | recall@k e MRR del retrieval, con casi **avversariali** | `uv run python -m eval.run` |
| [multihop](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/golden_multihop.yaml) | domande strutturali: enumerare, navigare, combinare 2–3 documenti; retrieval puro contro query sul grafo | `uv run python -m eval.run_multihop` |
| [attribuzione](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/golden_attribution.yaml) | a quale fonte la risposta attribuisce il vincolo, letta da un giudice LLM | `uv run python -m eval.attribution --live` |

Un caso **avversariale** è costruito apposta: una fonte a bassa autorità (una nota di metodologia,
un file storico) somiglia alla domanda più della norma che risponde. Ognuno è verificato eseguendo
la query. È il test che un RAG generico sbaglia per costruzione.

## Ultima misura

30 ottobre 2026, 58 casi, corpus di esempio (50 documenti, 384 chunk):

| | recall@1 | recall@2 | recall@5 | recall@10 | MRR | avversariali al primo posto |
|---|---|---|---|---|---|---|
| Autorità quasi spenta (α 0,1) | 0,690 | 0,828 | 0,966 | 0,983 | 0,802 | 2 su 5 |
| **Autorità calibrata (α 0,3)** | **0,724** | 0,828 | 0,948 | 0,983 | **0,818** | **5 su 5** |

L'autorità vince in cima e a k=5 costa un caso. Il quinto avversariale si è recuperato correggendo
il corpus (la regola ora dichiara il suo default), non il ranking.

Il giudice di attribuzione `claude-opus-5-5` concorda con il verdetto umano su tutte le 24 risposte
d'archivio, comprese le 7 sbagliate (R29). È facoltativo e, come ogni modello cloud, manda quelle
risposte al provider. Non è un gate: costa chiamate LLM e i numeri vanno letti.

**I numeri di un gate restano quelli del giorno in cui sono stati misurati.**

## Quando /ask deve astenersi

3 novembre 2026, 83 domande sul progetto `legacy` (66 con risposta nel corpus, 17 senza): il
modello si astiene su **15 delle 17** senza risposta e su **1 delle 66** con risposta. Un gate di
rispondibilità prima del LLM (un cross-encoder locale) è stato misurato in shadow: a zero positivi
persi non prende nessun negativo, con latenza p95 di 19,8 s su CPU. Esito **NO-GO**: il gate resta
spento e l'astensione del modello regge da sola. Per riprovarci serve un giudice diverso, non una
soglia diversa. Piano e numeri in [adr/2026-11-03-gate-rispondibilita-plan.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/2026-11-03-gate-rispondibilita-plan.md).

## Link audit, governance, corpus esterno

Tre strumenti del 31 ottobre 2026, rivisti il 1° e il 5 novembre. Link audit e trasferimento
esterno hanno una misura; il rilevamento dei cambi di autorità resta «rileva, non approva».

| Strumento | Cosa fa | Stato |
|---|---|---|
| [link audit](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/LINK_AUDIT.md) | campione stratificato degli archi `IMPLEMENTS`, schede senza punteggi, precisione stretta pesata per strato | **misurato** il 5 novembre dopo la doppia annotazione (accordo 10 su 16): precisione sulla popolazione **0,196**, intervallo al 95% largo e accettato. Non è recall né conformità normativa. [Evidenze](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/results/link_audit_2026-11-01/evidence/README.md) |
| [rilevamento dei cambi di autorità](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/GOVERNANCE_APPROVAL.md) | confronta base e head di una PR per parsing (`authority`, `classification`, `status`, precedenze, config) | rileva, non approva; l'enforcement su GitHub (CODEOWNERS, review obbligatoria) è un residuo accettato finché c'è un solo collaboratore |
| [trasferimento esterno](https://github.com/Silver1V8/VibeCraft/blob/main/rag/eval/EXTERNAL_TRANSFER.md) | Recall@k e MRR su un corpus di terzi, configurazione congelata | **misurato, non validato** su OWASP ASVS 4.0.3: Recall@5 e @10 **1,0**, MRR **0,883** (set facile) e **0,933** (set difficile), astensione 2 su 2 |

Nessuno cambia ranking, α, soglie di linking o affidabilità.

Lo stesso giorno sono stati chiusi tre esperimenti, tutti senza cambiare la produzione: il
passaggio correttivo `follow_ref` resta spento ([ADR](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/2026-11-05-exp-b-closure.md)), il
router deterministico di `/ask` è confermato sui casi etichettati, e l'orchestrazione agentica su
`/ask` e la multimodalità restano **NO-GO** finché mancano evidenze
([ADR](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/2026-11-05-gates-agentic-multimodal.md)).

## Eval gate

Ogni delta non vuoto, copy-on-write o rebuild, passa dall'eval gate **prima della promozione**
blue/green. Oggi asserisce `recall@2 ≥ 0,75` (`eval_gate` in
[rag_config.yaml](https://github.com/Silver1V8/VibeCraft/blob/main/rag/rag_config.yaml)). Il golden set del progetto è
`<root-progetto>/eval/golden.yaml`; se manca, la promozione può passare come non valutata.

Il guardrail asserisce sempre sulla `k` del gate: una soglia su una metrica satura (recall@10 = 1,000)
non è severa, è cieca. È questo il motivo per cui `k` è sceso da 10 a 2.

Lancia `uv run python -m eval.run` prima di ogni merge che tocca chunking, ranking o pesi di autorità.

## Calibrazione

`boost_alpha` (0,3), `graph_context_max_chunks` (3) e `section_restatement_weight` (0,92) sono
**accoppiati** (S11, 7 settembre 2026). Non se ne cambia mai uno da solo: si ricalibrano insieme,
con la griglia congiunta a k=1 e poi `eval/calibrate_graph_context.py`. Si calibra sempre a una `k`
dove la metrica non è satura.

I commenti in `rag_config.yaml` raccontano ogni valore: quando è stato scelto, su quali dati, con
quale guadagno fuori campione e a quale costo dichiarato. Leggili prima di cambiare un numero.

## CI

```bash
cd rag
bash scripts/ci.sh        # uv sync --frozen, ruff, pytest: identico alla CI
pwsh -File scripts/ci.ps1 # equivalente Windows
```

- Qdrant e Ollama possono restare spenti: la suite li simula.
- I **5 test Qdrant reali** si saltano senza `VIBECRAFT_TEST_QDRANT_URL`: un verde locale non li
  copre, la CI sì. Eseguili su un Qdrant di test dedicato prima di toccare il blue/green.
- **CSS Tailwind precompilato**: dopo nuove classi in template o script di pagina, rilancia
  `bash scripts/build_css.sh` e committa il CSS. La CI lo rigenera e fallisce se differisce.
