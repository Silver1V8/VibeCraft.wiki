# FAQ

**I miei documenti escono dalla macchina?**
No, con Ollama, che è il default. I modelli si scelgono dal menu **Impostazioni**: tutto locale,
tutto in cloud o per attività. Un'attività su un modello cloud manda il suo contesto a quel
provider. Vedi [Configurazione](Configurazione#modelli-llm).

**Funziona senza GPU?**
Sì. Le domande restano veloci quanto l'LLM; è il reindex completo che passa da secondi a minuti
(oltre 16 minuti su CPU per il corpus di esempio).

**Perché non basta un RAG normale?**
Perché in un corpus normativo il testo che spiega una regola usa lo stesso vocabolario di quello
che la stabilisce, ed è più discorsivo. Vince il confronto semantico e perde quello che conta.
Vedi [Concetti chiave](Concetti-chiave).

**I miei documenti sono scritti male. Li sistema?**
No. VibeCraft li rende trovabili, non li migliora. Documenti scritti male, risposte scritte male.

**Posso fidarmi ciecamente delle risposte?**
No, e diffida di qualunque sistema che ti dica il contrario. Le risposte portano le fonti apposta:
controllale.

**Posso interrogare più progetti insieme?**
No. Ogni domanda resta in un solo progetto, e non ci sono permessi per utente o per progetto.

**Mi servono documenti miei per provarlo?**
No: il progetto iniziale contiene una baseline di governance pronta da indicizzare. Vedi
[Installazione](Installazione).

**Perché Semantic Map e Impact Ripple sono vuote?**
Lavorano sul codice indicizzato, e in un clone pubblico `templates/code/` contiene solo segnaposto.
Importa codice nel progetto da Intake e reindicizza.

**Dopo un aggiornamento devo reindicizzare?**
Solo se serve. Lancia `index.py --index-status` e `--check-integrity`: il full rebuild è
obbligatorio solo se cambia il modello di embedding. Vedi
[Progetti e indice](Progetti-e-indice#dopo-un-aggiornamento).

**Ho cambiato il codice di indicizzazione e il full rebuild non ne tiene conto.**
Il server non ha reload: riavvialo *prima* di lanciare il full rebuild.

**Qualcosa non parte. Da dove comincio?**
Da `rag/`: `uv run python scripts/doctor.py`. Controlla Python, Qdrant, Ollama e il modello, disco,
GPU, LibreOffice e porta, e per ogni problema stampa il rimedio.

**Perché Python 3.14?**
Non per le feature: la suite passa anche su 3.12. Su Windows un lock a `>=3.12` biforca
`onnxruntime` e gonfia il lockfile. uv scarica da sé la 3.14. Decisione in
[DISTRIBUTION.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/DISTRIBUTION.md).

**Posso usarlo su macOS?**
Su Apple Silicon sì, anche nativo. Su macOS Intel PyTorch non pubblica più wheel: usa Docker.
Docker su macOS non espone Metal, quindi conviene tenere Ollama sull'host con il profilo
`host-ollama`.

**Posso incorporare la console in un iframe?**
No: ogni risposta lo vieta, per difesa dal clickjacking. Vedi [Sicurezza](Sicurezza).

**Che licenza ha?**
[Apache-2.0](https://github.com/Silver1V8/VibeCraft/blob/main/LICENSE). I pesi dei modelli scaricati a runtime (`bge-m3`, `qwen3.5`) hanno
ciascuno la propria licenza: verificala prima di un uso commerciale.
