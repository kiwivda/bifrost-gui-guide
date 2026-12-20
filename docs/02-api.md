# 2 · Contratto API (server della dashboard)

Tutte le risposte sono JSON (`Content-Type: application/json; charset=utf-8`) tranne `/`, `/icon.ico`, `/bg.jpg`. Sempre `Cache-Control: no-store`, `Content-Length` esplicito, niente chunked. Metodi: `GET` e `POST` (JSON nel body). Esecuzioni concorrenti: server threaded (`ThreadingMixIn`).

Base: `http://127.0.0.1:8098` (`DASH_PORT`).

## 2.1 Pagina e asset

| Metodo | Path | Risposta |
|---|---|---|
| GET | `/` o `/index.html` | `hub.html` (text/html) |
| GET | `/icon.ico` | icona (404 se assente) |
| GET | `/bg.jpg` o `/hub_bg.jpg` | sfondo opzionale (404 se assente) |

## 2.2 Stato

`GET /api/status` → payload completo (esempio ridotto):

```json
{
  "now": 1797763000,
  "ui_rev": "2026-12-21.1000-mgroups-collapse-total",
  "server_up": true,
  "loaded": true,
  "loading": false,
  "engine": "basalt",
  "engine_label": "Basalt 0.10.0",
  "load": {"percent": 62, "raw": "..."},
  "health": {"status": "ok"},
  "v1": {"activity": {"requests": 12}, "concurrency": {"running": 0, "queued": 0}, "uptime_s": 340},
  "now_req": {"...": "stato richiesta in corso (motori con /status)"},
  "props": {"...": "proprietà del server motore (context, model_path, ecc.)"},
  "state": {"pid": 36140, "ctx": 32768, "model_id": "mistral5-basalt", "engine": "basalt", "started": 1797762668},
  "models": [ {"...": "vedi docs/03"} ],
  "active_model": "mistral5-basalt",
  "alias": "mistral5-basalt",
  "active_ctx": 32768,
  "ctx_requested": 32768,
  "ctx_allowed": [8192, 32768, 65536, 131072, 262144],
  "api_port": 8088,
  "api_base": "http://127.0.0.1:8088/v1",
  "model_file": "<MODELS_ROOT>/.../pack.basalt",
  "log": "<path>/hub.log",
  "log_size": 123456,
  "last": {"kind": "chat", "pp": 9470.9, "tg": 180.1, "ttft": 1.9, "tokens": 44},
  "activity": {"max_tg": 190.2, "decoded_tokens": 12450},
  "gpu": {"used_mib": 21574.0, "total_mib": 32607.0, "used": 22513975296, "total": 34190917632, "util": 3.0, "temp": 45.0, "power": 60.0, "plimit": 600.0},
  "ram": {"total": 68578459648, "avail": 8216588288, "used": 60361871360, "load": 88},
  "engines": {
    "basalt": {"name": "Basalt", "version": "0.10.0", "exe": "<ENGINES_ROOT>/.../basalt.exe", "exists": true},
    "llama":  {"name": "llama.cpp", "version": "b13526", "exe": ".../llama-server.exe", "exists": true},
    "strata": {"name": "Strata", "version": "0.2.35", "exe": ".../strata.cmd", "exists": true}
  }
}
```

Note di semantica:

- `server_up`: la porta del motore risponde o c'è un processo in caricamento.
- `loaded`: il motore è pronto a servire (health ok / modello caricato); `loading`: sta caricando. Entrambi false = fermo.
- `load`: se il motore espone una percentuale di caricamento, riempirla (la UI mostra «caricamento N%»).
- `v1`/`now_req`/`props`: dipendono dal motore; possono essere `null`. La UI deve gestire i campi mancanti senza errori.
- `last`, `activity`: derivano dal parsing del log (ultima richiesta/valori migliori/attività); `null` se assenti.
- `models`: catalogo pubblico (solo metadati, niente oggetti interni python). Ogni voce include almeno `id`, `name`, `family`, `engine`, `engine_label`, `tag`, `sub`, `weights_by`, `file`, `exists`, `size`, `size_gb`, `kv`, `kvtext`, `ramtext`, `ctx_allowed`, `ctx_default`, `ctx_saved`, `think_opts`, `think_val`, `alias`, `accent`, eventuali campi VRAM (`vram_base_gib`, `kv_bpt_f16`, `kv_allowed`, `kv_val`).
- `gpu`/`ram`: `null` se la lettura fallisce; `gpu.used_mib`/`total_mib` in MiB, `ram` in byte.

## 2.3 Log incrementale

`GET /api/log?since=<byte>` →

```json
{"text": "…nuovo output…", "size": 131072, "total": 250000, "since": 131072}
```

- `since` = offset in byte. Se `since` non valido (<0 o oltre `total`) si riparte da 0.
- Si legge al massimo ~256 KiB per chiamata; la UI avanza `since = size`.
- `GET /api/log/size` → `{"size": int, "file": "..."}`.

## 2.4 Preferenze per modello

| Metodo | Path | Body / Query | Risposta |
|---|---|---|---|
| GET | `/api/context?model=<id>` | — | `{"model", "tokens", "allowed", "default"}` |
| POST | `/api/context` | `{"model": "<id>", "tokens": 131072}` | `{"ok": true, "model", "tokens"}` (tokens non ammessi → default) |
| GET | `/api/kv?model=<id>` | — | llama: `{"model","engine":"llama","k","v","allowed":[..],"default_k","default_v","kv":null,"kv_opts":[],"default_kv":null}` · single-KV: `{"model","engine","k":null,"v":null,"allowed":[],"default_k":null,"default_v":null,"kv":"int8","kv_opts":["fp8","int8"],"default_kv":"fp8"}` |
| POST | `/api/kv` | llama: `{"model","k":"q8_0","v":"q8_0"}` · single: `{"model","kv":"int8"}` | `{"ok": true, "model", ...}` oppure `{"ok": false, "error": "..."}` |
| GET | `/api/think?model=<id>` | — | `{"model", "opts": ["auto","low","high","max"], "val": "auto"}` |
| POST | `/api/think` | `{"model": "<id>", "value": "high"}` | `{"ok": true, ...}` oppure `{"ok": false, "error": "..."}` |

Validare sempre: modello in allowlist, `tokens` in `ctx_allowed` (fallback al default), KV tra le opzioni del modello/motore, thinking tra `think_opts` (o `auto`). Le scelte valgono **dal prossimo avvio** (la UI lo dice nei messaggi di conferma).

## 2.5 Avvio e arresto del motore

`POST /api/start`

```json
// request
{"model": "mistral5-basalt", "context": 32768}
// risposta ok
{"ok": true, "started": 36140, "context": 32768, "model": "mistral5-basalt", "name": "Mistral 5 Nano Basalt MXFP4", "engine": "basalt"}
// errore (sempre HTTP 200 con ok:false per semplicità di fetch)
{"ok": false, "error": "pack non trovato: <path>"}
```

Errori tipici: `modello sconosciuto: ...`, `X è già caricato`, `il server precedente non si è fermato (porta ... occupata)`, `<motore> non trovato: <path>`, `pack non trovato: <path>`, `mmproj non trovato: <path>`, `avvio fallito: ...`.

`POST /api/stop` → `{"ok": true, "steps": [{"step": "...", "ok": true, "out": "..."}, ...]}`.

Note: l'arresto chiude l'albero di processo del pid salvato, i processi noti dei motori e il listener della porta API; azzera lo stato. Deve essere sicuro da chiamare anche quando è già tutto fermo.

## 2.6 Esempi `curl`

```bash
curl -s http://127.0.0.1:8098/api/status
curl -s -X POST http://127.0.0.1:8098/api/start -H "Content-Type: application/json" -d '{"model":"<id>","context":32768}'
curl -s "http://127.0.0.1:8098/api/log?since=0"
curl -s -X POST http://127.0.0.1:8098/api/context -H "Content-Type: application/json" -d '{"model":"<id>","tokens":65536}'
curl -s -X POST http://127.0.0.1:8098/api/stop -H "Content-Type: application/json" -d '{}'
```

## 2.7 Gestione errori e sicurezza

- Body non JSON → `{}`; path sconosciuto → 404 testo/JSON.
- Nessun path esprimibile dall'esterno: l'utente sceglie solo un `id` del catalogo; il server mappa id → percorsi e flag.
- Bind su `127.0.0.1`; nessuna CORS aperta; nessun endpoint che esegua comandi arbitrari.
- Timeout brevi in tutte le sonde interne del server (1–1,5 s) e `probe_server` compatto: `/api/status` deve rispondere in meno di ~2 s anche a motore fermo o appena avviato.
