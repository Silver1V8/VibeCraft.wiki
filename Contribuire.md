# Contribuire

Guida canonica: [CONTRIBUTING.md](https://github.com/Silver1V8/VibeCraft/blob/main/CONTRIBUTING.md) ·
[Codice di condotta](https://github.com/Silver1V8/VibeCraft/blob/main/CODE_OF_CONDUCT.md).

## Prima di iniziare

Per tutto ciò che va oltre una piccola correzione, apri prima una
[issue](https://github.com/Silver1V8/VibeCraft/issues) per concordare l'approccio. Leggi
[Architettura](Architettura) e gli [ADR](https://github.com/Silver1V8/VibeCraft/blob/main/rag/adr/README.md): molte scelte che sembrano strane
hanno una misura dietro.

## Ambiente di sviluppo

Il codice vivo è in `rag/`. Servono Python 3.14 e [uv](https://docs.astral.sh/uv/).

```bash
cd rag
uv sync
uv run python scripts/doctor.py   # controlla Qdrant, Ollama, modelli e stampa i rimedi
uv run python server.py           # http://127.0.0.1:8000
```

Il server non ha reload: dopo una modifica Python va riavviato.

**Su Windows**: usa `rag/.venv/Scripts/python.exe` o `uv run` (il `python` del PATH può aprire il
Microsoft Store e restare appeso); negli heredoc Python di Git Bash usa `-X utf8`; molti file
(template, test `.cjs`) sono CRLF, preserva i terminatori.

## Prima di una pull request

```bash
cd rag
bash scripts/ci.sh   # uv sync --frozen, ruff, pytest: gli stessi passi della CI
```

Se tocchi chunking, ranking o pesi di autorità, lancia anche l'eval (vedi
[Eval e qualità](Eval-e-qualita)). Se aggiungi classi Tailwind, rigenera il CSS con
`bash scripts/build_css.sh`.

## Regole del progetto

| Regola | Perché |
|---|---|
| `rag/core/` è logica pura, senza FastAPI e senza globali; `rag/api/` è solo HTTP; `server.py` e `index.py` sono shim | testabilità e un solo posto per ogni cosa |
| ogni route HTTP o tool MCP nuovo o cambiato va in [`rag/SECURITY_SURFACE.md`](https://github.com/Silver1V8/VibeCraft/blob/main/rag/SECURITY_SURFACE.md) | la superficie di sicurezza è mappata rotta per rotta |
| `boost_alpha`, `graph_context_max_chunks`, `section_restatement_weight` non si cambiano uno alla volta | sono calibrati insieme (S11) |
| `uv.lock` cambia solo con `uv add` / `uv lock` | installazione riproducibile |
| mai committare `rag/.env.local` o altri segreti | contengono la chiave API |
| commenti e documentazione in italiano; il commento spiega il *perché* | l'italiano è la lingua canonica |
| commit in inglese con prefisso convenzionale: `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:` | storia leggibile |
| guida operativa in `rag/docs/`, decisioni in `rag/adr/`, mai in `docs/` | `docs/` è il corpus indicizzato |

## Pull request

Crea il branch da `main`, tieni ogni PR su una sola modifica, compila il
[template](https://github.com/Silver1V8/VibeCraft/blob/main/.github/pull_request_template.md) e verifica che la CI sia verde.
