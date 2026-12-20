# 1 · Architettura

## 1.1 Vista d'insieme

```
┌──────────────────────────── browser ────────────────────────────┐
│  hub.html (single file: HTML+CSS+JS, nessuna dipendenza)        │
│  fetch ogni 1.5 s →  /api/status      fetch ogni 1.2 s → /api/log│
└───────────────┬───────────────────────────────────────────────┘
                │ HTTP su 127.0.0.1:8098 (DASH_PORT)
┌───────────────▼───────────────────────────────────────────────┐
│  hub.py — Python 3 stdlib (http.server.ThreadingMixIn)         │
│  ┌────────────┐  ┌──────────────┐  ┌───────────────────────┐   │
│  │ Catalogo    │  │ Stato/storia  │  │ Adattatori di motore  │   │
│  │ MODELS[]    │  │ hub_state.json│  │ basalt / llama / …    │   │
│  │ ENGINES{}   │  │ hub_ctx.json  │  │ build_cmd(m, ctx)     │   │
│  │             │  │ hub_kv.json   │  │ probe / parse log     │   │
│  │             │  │ hub_think.json│  │ do_start / do_stop    │   │
│  └────────────┘  └──────────────┘  └─────────┬─────────────┘   │
└───────────────────────────────────────────────┼────────────────┘
                                                │ Popen (processo figlio)
                                     ┌──────────▼──────────┐
                                     │ motore (un modello  │  HTTP 127.0.0.1:8088 (MODEL_PORT)
                                     │ per volta)          │◄──── API OpenAI-compatibile
                                     └─────────────────────┘
```

- **Un solo processo motore alla volta** sulla porta `MODEL_PORT`.
- **`hub.log`** è il log del motore attivo: viene troncato a ogni avvio e alimenta sia il pannello "Log server" sia il parsing dello stato (richiesta in corso, ultima richiesta, throughput, attività).
- Lo stato runtime (`pid`, modello attivo, contesto, comando) vive in `hub_state.json`; le preferenze per modello (contesto, KV, thinking) in tre file JSON separati.
- Nessun database, nessuna dipendenza esterna: solo libreria standard Python (`http.server`, `urllib`, `subprocess`, `socket`, `json`, `ctypes`, `threading`, `time`).

## 1.2 File dell'applicazione (versione di riferimento)

```
hub.py                  server + catalogo + adattatori + stato
hub.html                interfaccia completa (CSS+JS inline)
hub_state.json          stato runtime (creato/aggiornato a start/stop)
hub_ctx.json            contesto scelto per ciascun modello
hub_kv.json             KV cache scelta per ciascun modello
hub_think.json          thinking scelto per ciascun modello
hub.log                 log del motore attivo (troncato a ogni start)
hub_bg.jpg              sfondo opzionale della UI
icona.ico / icona_preview.png   icona opzionale
```

Nomi configurabili: `PORT = env DASH_PORT (8098)`, `API_PORT = env MODEL_PORT (8088)`, `MODELS_ROOT` (radice pesi), `ENGINES_ROOT` (radice eseguibili motori, default `./engines`).

## 1.3 Flusso di una richiesta di avvio

1. L'utente seleziona un modello nella card **Modelli** (la riga diventa `sel`) e poi preme **Avvia** (oppure Avvia direttamente: il modello selezionato è implicito nel pulsante della riga).
2. `POST /api/start {"model": "<id>", "context": <N>}`.
3. `do_start`:
   - valida l'id contro il catalogo e il contesto contro `ctx_allowed` (altrimenti `ctx_default`); salva il contesto in `hub_ctx.json`;
   - verifica che eseguibile e file del modello (e `mmproj` se previsto) esistano;
   - se c'è già un server attivo: stesso modello caricato → errore; modello diverso → `do_stop()` e attesa fino a 10 s che la porta sia libera;
   - `build_cmd(m, ctx)` produce `(cmd, cwd, exe)` → `subprocess.Popen(cmd, cwd=cwd, stdout=logf, stderr=STDOUT)` con flag Windows per niente finestra;
   - salva `{pid, ctx, model_id, engine, started, cmd}` in `hub_state.json`;
   - risponde `{"ok": true, "started": pid, "context": ctx, "model": id, "name": ..., "engine": ...}`.
4. La UI, entro 1,5 s, vede `loading: true` (motore che si inizializza) e poi `loaded: true`; il pannello log inizia a mostrare l'output del motore.
5. **Ferma** → `POST /api/stop {}`: chiude l'albero di processo (pid salvato → processi noti → listener sulla porta), attende 1 s, azzera `hub_state.json`. Non tocca altri processi.

## 1.4 Stato e storici per modello

| File | Forma | Uso |
|---|---|---|
| `hub_state.json` | `{}` o `{"pid": int, "ctx": int, "model_id": str, "engine": str, "started": epoch, "cmd": [..]}` | processo motore attivo, mostrato in UI (`pid`, uptime) |
| `hub_ctx.json` | `{"<model-id>": <token>}` | contesto selezionato per modello |
| `hub_kv.json` | llama: `{"<id>": {"k": "q8_0", "v": "q8_0"}}`; motori single-KV: `{"<id>": {"kv": "int8"}}` | scelta KV persistente |
| `hub_think.json` | `{"<id>": "auto" \| "low" \| "high" \| "max"}` | reasoning effort per modelli che lo supportano |

Scritture atomiche consigliate (scrivi su file temporaneo e rinomina) per non corrompere i JSON mentre la UI legge.

## 1.5 Sonde e parsing

`status_payload()` compone la risposta combinando:

- **stato del processo** (`hub_state.json`) e **sondaggio del motore** (endpoint HTTP locale con timeout corti: 1–1,5 s massimo, per non bloccare il poll);
- **`/api/status` del motore** o **`/props` + `/health` + `/slots` + `/metrics`** a seconda del motore (vedi `docs/03-catalogo-motori.md`);
- **parsing del log** (`hub.log`) per: linea "richiesta in corso" (prompt/generazione, tok/s, ttft), ultima richiesta completata, attività migliore, throughput recente, righe di caricamento (`placed cuda0 … GiB`, `loaded …`) e percentuali di load;
- **telemetria di macchina**: GPU (via `nvidia-smi` con query in CSV) e RAM (Windows `MEMORYSTATUSEX` via `ctypes`, oppure `/proc/meminfo` su Linux).

Regola d'oro: **nessuna sonda deve poter bloccare** il ciclo di polling. Timeout bassi, eccezioni ignorate (valore `null`), e ogni campo del payload deve degradare in modo morbido.

## 1.6 UI: principi di design

- Una sola pagina, tema scuro "glass", card con bordo e accento colorato, layout a griglia che si adatta alla finestra.
- Due ritmi di aggiornamento: **stato ogni 1,5 s**, **log ogni 1,2 s**; i log si chiedono in modo incrementale con `since` (offset in byte) per non riscaricare tutto.
- **Nessun flicker**: la lista modelli viene ri-renderizzata a ogni poll ma lo stato (modello selezionato, gruppi collassati, zoom) vive fuori dal DOM (variabili JS + `localStorage`).
- **Banner interfaccia vecchia**: `hub.py` legge `const UI_REV = "..."` da `hub.html` e lo espone in `/api/status` come `ui_rev`; se la pagina aperta ha una `UI_REV` diversa mostra in basso un avviso cliccabile «⚠ Interfaccia vecchia in memoria — clic o Ctrl+F5 per ricaricare».
- **Accessibilità**: i controlli sono `<button>` o elementi con `role="button"`, `tabindex="0"`, `aria-expanded` per i gruppi collassabili e `:focus-visible` visibile.
- Comandi a tastiera e etichette in italiano (la UI di riferimento è in italiano; adattare la lingua se serve).

## 1.7 Cosa NON fare

- Non usare framework o bundler: il valore di questa GUI è che sia un singolo file HTML più un singolo script Python.
- Non costruire comandi shell come stringhe concatenate (`shell=True`): lista di argomenti.
- Non legare la dashboard a `0.0.0.0` senza motivo: è uno strumento locale di controllo processo. Se serve da LAN, aggiungere prima un token di accesso.
- Non dare per scontato che tutti i motori espongano gli stessi endpoint: ogni motore ha il suo adattatore (comando, sonda, formato log).
