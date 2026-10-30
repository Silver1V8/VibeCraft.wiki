# Sicurezza

Dettaglio: [INSTALL.md § Sicurezza](https://github.com/Silver1V8/VibeCraft/blob/main/INSTALL.md#sicurezza) ·
mappa rotta per rotta in [rag/SECURITY_SURFACE.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/SECURITY_SURFACE.md) ·
politica di segnalazione in [SECURITY.md](https://github.com/Silver1V8/VibeCraft/blob/main/SECURITY.md).

## Il modello

VibeCraft nasce per girare **in locale o su una rete controllata**. Non ha utenti né permessi per
progetto: la chiave API è condivisa e non certifica l'identità di chi decide
(`origin_verified: false` sulle decisioni della pipeline).

| Situazione | Cosa succede |
|---|---|
| bind su `127.0.0.1` (default, installazione nativa) | raggiungibile solo da questa macchina, senza chiave |
| Docker | `VIBECRAFT_API_KEY` obbligatoria: il browser non arriva al server come loopback |
| bind non-loopback (`VIBECRAFT_HOST`) | **imposta `VIBECRAFT_API_KEY`**. Le funzioni sensate solo in locale (selettore di cartelle nativo, scansione di percorsi arbitrari) si spengono da sole; il resto lo protegge la chiave |

La console chiede la chiave al primo accesso e la conserva nel browser; non la scrive mai nella
pagina, che è servita senza autenticazione.

## Difese sempre attive

- **Header `Host` verificato** contro il DNS rebinding: accettati `127.0.0.1`, `localhost`, `::1`,
  l'host di `VIBECRAFT_HOST` se specifico, l'host di `VIBECRAFT_BASE_URL` e
  `VIBECRAFT_ALLOWED_HOSTS` (nessuna wildcard). Gli altri ricevono **400**.
- **Niente iframe**: `X-Frame-Options: DENY` e `frame-ancestors 'none'`.
- **Content-Security-Policy** senza `unsafe-inline` né `unsafe-eval` per gli script e senza fonti
  esterne. Template senza `<script>` né handler inline: il codice di ogni pagina sta in
  `rag/static/pages/<pagina>.js`, le azioni si dichiarano con `data-click` / `data-change` /
  `data-input`. `rag/tests/test_csp.py` lo verifica.
- `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`.
- **Rate limit** sulle GET che costano CPU e limiti di concorrenza su `/ask` e sui job LLM (429 oltre soglia).
- **MCP di sola lettura**, stdio, backend solo loopback.
- **Agentic** solo dopo una validazione superata; Codex e Cursor integrati disabilitati finché
  l'isolamento delle letture non è verificato.

## Dati e provider cloud

Con Ollama, il default, i documenti non escono dalla macchina. Un'attività assegnata a un modello
cloud (menu Impostazioni) o un runner esterno (Claude Code, client MCP) manda il suo contesto a quel
provider.

## Per chi contribuisce

Ogni rotta HTTP o tool MCP nuovo o cambiato va riportato in
[rag/SECURITY_SURFACE.md](https://github.com/Silver1V8/VibeCraft/blob/main/rag/SECURITY_SURFACE.md), con autenticazione, limiti e
comportamento fuori da loopback. Un pulsante nuovo segue lo schema CSP sopra: un handler inline
verrebbe bloccato in silenzio.

## Segnalare una vulnerabilità

**Non aprire una issue pubblica.** Usa la
[segnalazione privata GitHub](https://github.com/Silver1V8/VibeCraft/security/advisories/new) o il
canale email indicato in [SECURITY.md](https://github.com/Silver1V8/VibeCraft/blob/main/SECURITY.md). Ricevono correzioni l'ultima release e
`main`. Esporre il server in rete senza `VIBECRAFT_API_KEY` è fuori dal modello supportato, non una
vulnerabilità; uno scarto fra `SECURITY_SURFACE.md` e il codice invece rientra nell'ambito.
