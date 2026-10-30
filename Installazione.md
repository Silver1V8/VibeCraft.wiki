# Installazione

Guida completa: [INSTALL.md](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.md) · [INSTALL.en.md](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.en.md). Qui il
percorso più breve e le decisioni che contano.

## Requisiti

| | |
|---|---|
| Download | circa **11 GB**: `bge-m3` 4,3 GB + `qwen3.5:9b` 6,6 GB, più i modelli Docling per i PDF |
| Disco consigliato | ~20 GB |
| GPU NVIDIA | facoltativa: il reindex completo passa da **oltre 16 min** su CPU a **~1 min 45 s** (RTX 3070 Ti, corpus di esempio) |
| Docker | con Compose; per l'installazione nativa servono anche Python 3.14, [uv](https://docs.astral.sh/uv/) e [Ollama](https://ollama.com) |

Senza GPU funziona tutto: una domanda costa ~0,25 s di embedding e mezzo secondo di retrieval,
dentro i 7–12 s che l'LLM locale impiega a rispondere.

## Avvio rapido con Docker (consigliato)

```bash
git clone https://github.com/Silver1V8/VibeCraft.git
cd VibeCraft

# In Docker la chiave API è obbligatoria. Se .env esiste già, aggiungi solo la variabile.
docker run --rm python:3.14-slim python -c "import secrets; print('VIBECRAFT_API_KEY=' + secrets.token_urlsafe(32))" > .env

docker compose --profile cpu up -d qdrant ollama
docker compose exec ollama ollama pull qwen3.5:9b      # 6,6 GB, una volta sola
# La variante usata dalla configurazione: stessi pesi senza proiettore vision
docker compose exec ollama sh -c "ollama show --modelfile qwen3.5:9b | awk '/^FROM/ && ++n==2 {next} 1' > /tmp/qwen-text.Modelfile && ollama create qwen3.5:9b-text -f /tmp/qwen-text.Modelfile"
docker compose --profile cpu up -d
```

Apri **http://127.0.0.1:8000**: la console chiede la chiave al primo accesso e la ricorda in
quel browser.

Per provarlo non servono documenti tuoi: il progetto iniziale contiene una
[baseline di governance](https://github.com/Silver1V8/VibeCraft/blob/main/templates/docs/README.md) pronta da indicizzare.

```bash
docker compose --profile cpu run --rm app-cpu python index.py   # scarica bge-m3, 4,3 GB
```

| Profilo | Servizi di supporto | Applicazione | Quando |
|---|---|---|---|
| `cpu` | `qdrant ollama` | `app-cpu` | default, nessuna GPU |
| `gpu` | `qdrant ollama-gpu` | `app-gpu` | NVIDIA con Container Toolkit |
| `host-ollama` | `qdrant` | `app-host-ollama` | Ollama sull'host (su macOS Docker non espone Metal) |

Console e indicizzazione sono indipendenti: la console parte anche senza indice. Non puntare lo stack Docker a un Qdrant già usato da un'installazione nativa: ognuna considera orfane le collection dell'altra.

## Installazione nativa

Sintesi di [INSTALL.md § Avvio rapido — installazione nativa](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.md#avvio-rapido--installazione-nativa):
Qdrant in Docker su `127.0.0.1:6333`, Ollama sull'host con `qwen3.5:9b` e la variante
`qwen3.5:9b-text`, poi da `rag/`:

```bash
uv sync --frozen
uv run python server.py
```

Il backend nativo legge `rag/.env.local` (da `rag/.env.example`) e da loopback non richiede
la chiave.

**Su Windows** usa sempre `rag/.venv/Scripts/python.exe` o `uv run`: il `python` del PATH può
aprire il Microsoft Store e restare appeso.

| Piattaforma | `uv sync` |
|---|---|
| Linux x86-64 / ARM64, Windows x86-64, macOS Apple Silicon | ✅ |
| macOS Intel, Windows ARM64 | ❌ PyTorch non pubblica wheel: usa Docker (target `cpu`) |

## Se qualcosa non parte

Chiedi al preflight invece di indovinare: controlla Python, Qdrant, Ollama e il modello, disco,
GPU, LibreOffice e porta, e per ogni problema stampa il rimedio.

```bash
cd rag
uv run python scripts/doctor.py
```

## Immagine pronta

```bash
docker pull ghcr.io/silver1v8/vibecraft:latest
```

È il target **CPU** `linux/amd64`. Con GPU NVIDIA o Apple Silicon costruisci in locale:
`docker build --target gpu -t vibecraft:gpu .` oppure `--target cpu`.

## Clone leggero

`archive/` contiene le evidenze storiche delle misure, non il prodotto. Per non scaricarne i blob:

```bash
git clone --filter=blob:none --sparse https://github.com/Silver1V8/VibeCraft.git
cd VibeCraft
git sparse-checkout set '/*' '!archive/eval-results'
```

## Aggiornare

```bash
# Docker: i volumi (indice, pesi, Qdrant) sopravvivono
git pull && docker compose --profile cpu build && docker compose --profile cpu up -d
# Nativa
git pull && cd rag && uv sync --frozen
```

Poi verifica l'indice invece di reindicizzare per abitudine: vedi
[Progetti e indice](Progetti-e-indice#dopo-un-aggiornamento).
