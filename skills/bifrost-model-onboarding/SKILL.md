---
name: bifrost-model-onboarding
description: Use when adding or removing a model in Bifröst.
version: 1.1.0
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [Bifröst, ModelHub, hub, checklist, onboarding]
---

# Aggiungere o rimuovere un modello in Bifröst

## Quando usarla
Caricare questa skill ogni volta che si **aggiunge, sostituisce o rimuove** un modello nel catalogo di Bifröst (`hub.py` + `hub.html`): nuova scheda in `MODELS`, nuovo pack/GGUF, cambio motore o quant, pulizia di voci dismesse. Elenca in un colpo tutti i punti da toccare, così l'utente non trova voci mancanti in UI (contesto, thinking, KV, colori, autore).

I percorsi nel testo sono segnaposto: usarne i valori reali del proprio progetto.

## A) Aggiunta (o sostituzione) di un modello

### 1. Scheda in `MODELS`
Riprendere lo schema di `docs/03-catalogo-motori.md` §3.1. Campi obbligatori:
`id`, `name`, `alias`, `tag` (`standard`/`abliterated`/`uncensored`/…), `sub`, `engine`, `family`, `weights_by`, `file`, `mmproj` (solo motori con vision separata), `kv` (default single-KV o `null`), `args`, `ctx_allowed`, `ctx_default`, `kvtext`, `ramtext`, `accent`.

- `id` univoco, stabile; usato da tutte le API e dai file di stato.
- `alias` = nome servito dall'API OpenAI-compatibile (`/v1/chat/completions`), stabile.
- `file`: verificare che il file esista al percorso esatto (`os.path.isfile`); se il modello ha pesi separati di vision, mettere il file visivo in `mmproj` (per llama.cpp).
- `args`: default consigliati per motore:
  - **llama.cpp**: `["--jinja","-lm","none","--parallel","1","-ctk","q8_0","-ctv","q8_0"]` (l'hub aggiunge `--metrics` da solo); per contesti lunghi `--parallel 1` è importante;
  - **Basalt**: flag extra nel catalogo es. `--vision dynamic`, `--ple-io ram`, `--vram-reserve-mib <N>` (valori validi vanno tarati con prove reali: v. §6);
  - **Strata**: es. `["--kv","int8"]` (i flag di launch sono già composti dall'adattatore).

### 2. Contesto massimo sempre selezionabile
- `ctx_allowed` deve arrivare **fino al contesto nativo massimo** del modello, non fermarsi a una soglia arbitraria.
  - GGUF: leggere `general.architecture` e il campo `<arch>.context_length` dall'header.
  - Pack Basalt/Strata: usare il limite dichiarato dal motore (`--max-context` / `--context`), verificato con un load reale.
- `ctx_default`: valore sicuro che entra senza spill (es. `32768`).
- **Verificare che il contesto massimo regga davvero**: un load ok non basta; provare una richiesta con prompt lungo o almeno controllare il planner/VRAM (log `placed cuda0 … GiB`, `… ram … GiB`, errori KV).

### 3. Colori VRAM dei bottoni contesto (obbligatorio)
- Tabella `MODEL_VRAM` in `hub.py`: `{id: {"base": <GiB>, "bpt": <byte/token>}}`
  - `base` = GiB di pesi+overhead in VRAM (calibrato su nvidia-smi con un contesto corto, oppure file+mmproj);
  - `bpt` = byte/token di KV cache a f16 (K+V). Per GGUF si ricava dai metadati: `block_count`, `attention.head_count_kv` (può essere una lista per-layer: va sommata!), `attention.key_length` + `value_length` → `bpt = (sum(kv_heads)*key_len + sum(kv_heads)*value_len)*2`.
- La UI (`ctxVramState`) colora i bottoni contesto: verde `st-ok` ≤95% di `vramTotalGiB` (`gpu.total_mib/1024`), giallo `st-warn` ≤100%, rosso `st-bad` >100%. Fattori KV:
  - llama (due lati): `{f16:1, q8_0:0.53125, q5_0:0.34375, q4_0:0.28125}` (media K/V);
  - single-KV (Basalt/Strata): `{fp16:1, fp8:0.5, int8:0.5, nvfp4:0.28, q4_0:0.28125, k8v4:0.39, k8v5:0.45}`.
- Senza `MODEL_VRAM` i bottoni restano senza colore → manca un campo della procedura.
- I campi `vram_base_gib` e `kv_bpt_f16` devono comparire in `models_public()` → visibili in `/api/status`.

### 4. Thinking (reasoning): SOLO i valori accettati dal modello/engine
- Campo `think_opts` in `MODELS` (lista) = insieme dei livelli effettivamente accettati.
- Esempi di verifica: chiamare l'API con un valore e leggere l'errore (`Unsupported reasoning_effort: … Expected one of: …`); oppure `--help` del motore. Non copiare i livelli di un altro modello della stessa famiglia: cambiano per pack/modello.
- Alcuni motori/modelli non hanno livelli all'avvio (lista vuota: l'effort si passa per richiesta) → la riga THINKING in UI non deve comparire.
- Scelta salvata in `hub_think.json`; `apply_think_args` la traduce in `--reasoning-effort` (Basalt/llama) o `--effort` (Strata). La scelta vale dal prossimo avvio.

### 5. KV cache sempre selezionabile (due forme)
- **llama.cpp** (K e V separati): `KV_ALLOWED` globale `[f16, q8_0, q5_0, q4_0]`, default da `-ctk/-ctv` del modello; salva in `hub_kv.json` come `{"k": "...", "v": "..."}`.
- **Basalt/Strata** (valore unico accorpato): `KV_SINGLE` per motore (es. Basalt `[int8, nvfp4, fp16]`, Strata `[int8, q4_0, k8v4, fp16]`); salva come `{"kv": "..."}`.
- **Override per modello** (`KV_OPTS_BY_ID` + `kv_opts_for(m)`): se un pack accetta solo alcuni valori (es. `fp8`/`int8`, oppure rifiuta `fp16`), NON cambiare il default globale: aggiungere l'id in override. Verificare col motore: un errore tipo `--kv X: invalid value; accepted: …` dice i valori validi.
- Verificare che la UI mostri il gruppo giusto: due gruppi KV K / KV V per llama, gruppo unico KV per Basalt/Strata; il click deve aggiornare anche i colori del contesto (`renderCtxRow`).
- Un modello già caricato non rilegge KV/args: `stop` e `start` per applicare.

### 6. Famiglia, autore dei pesi, raggruppamento
- `MODEL_FAMILY` (hub.py): etichetta del gruppo nella card Modelli (es. `Famiglia · 35B-A3B MoE`). Determina raggruppamento e ordinamento (gruppo → `size_gb` → motore).
- `WEIGHTS_BY` (hub.py): autore dei pesi mostrato nell'header (pill `pesi …`); usare il namespace/autore reale del repository dei pesi.
- `size_gb` è calcolato da file (+mmproj); l'ordinamento nel gruppo richiede che il file esista.
- I meta del gruppo in UI devono essere **totale**: `N modelli · <somma GB>` (somma di `size_gb`, una decimale, virgola italiana), non min–max.

### 7. Verifica motore prima di dichiarare "supportato"
- **Architettura**: per i GGUF controllare `general.architecture` e che il motore la conosca. Se l'engine dà `unknown model architecture`, non è "quasi supportato": serve un'altra build o un altro motore. Controllo rapido: cercare la stringa dell'architettura nei binari/DLL del motore.
- **Build/engine**: aggiornare `ENGINES[...]["dirs"]` mettendo in testa la build nuova (e verificare che contenga l'eseguibile); alcune build richiedono DLL CUDA aggiuntive nella cartella `bin/` e un venv Python a posto (se il motore è Python).
- **Conflitti di flag**: due build diverse possono cambiare nomi/semantica dei flag; tenere i flag nel catalogo (per modello) più che nel codice dell'interfaccia.
- **Pack che si comportano a gradini** (planner VRAM/RAM automatico): un valore di reserve può far passare il modello da "quasi tutto in VRAM" a "quasi tutto in RAM" in pochi MiB. Provare con VRAM libera (chiudere browser/app pesanti), con prompt corti e lunghi, e fissare nel catalogo il valore che si è dimostrato stabile. Se non c'è stabilità, segnalarlo all'utente e proporre il quant più piccolo.
- **Stato "caricato" ≠ funzionante**: dopo `loaded`, fare una chat di prova reale e controllare i log.

### 8. Verifica finale (sempre, con prove reali)
1. `python -m py_compile hub.py`, riavviare l'hub se è in esecuzione.
2. `curl /api/status`: il nuovo `id` è in `models`; `ctx_allowed` arriva al massimo; `weights_by`, `family`, `vram_base_gib`, `kv_bpt_f16`, `kv_opts`/`kv_val`, `think_opts` popolati.
3. Aprire la UI: gruppo giusto con totale corretto, bottoni contesto colorati, THINKING con i valori giusti, KV selezionabile, header `pesi …`.
4. Avvio reale: `POST /api/start {model, context}` → `loaded`; una chat `/v1/chat/completions` con `max_tokens` basso; controllare nella riga di comando (`hub_state.json`/log) che KV e thinking scelti siano passati.
5. Se cambiano nomi/alias: verificare che la UI e i file di stato usino il nuovo alias.
6. Bump di `UI_REV` in `hub.html` a ogni modifica UI (la tab vecchia deve mostrare il banner di ricarica).
7. Se si ha a disposizione una suite di test, lanciare almeno un test rapido di generazione; riportare numeri reali (non "dovrebbe funzionare").

## B) Rimozione di un modello
1. Se il modello è caricato: `POST /api/stop` prima di tutto.
2. Cancellare la voce da `MODELS`.
3. Pulire gli id orfani da `MODEL_FAMILY`, `WEIGHTS_BY`, `MODEL_VRAM`, `KV_OPTS_BY_ID` (e da eventuali mappe per-id).
4. Le chiavi residue in `hub_kv.json`, `hub_ctx.json`, `hub_think.json` non sono obbligatorie da togliere, ma vanno ripulite per igiene.
5. **I file del modello su disco NON si cancellano senza consenso esplicito**: al massimo annotare lo spazio liberabile.
6. Riavviare l'hub e verificare `/api/status`: l'id non compare più, nessun processo è rimasto caricato, la UI non mostra la voce né errori.

## C) Trappole note (controllare prima di dire "fatto")
- Un contesto alto scrubbato in `ctx_allowed` senza VRAM reale: il modello si avvia ma va in spill in RAM o fallisce la crescita KV → rileggere `docs/06-trappole.md` §6.2.
- `KV_OPTS_BY_ID`/`kv_opts_for`: non bypassare gli override per-modello con il default del motore.
- `ctx_default` deve essere contenuto in `ctx_allowed`, altrimenti il server torna al default ma la UI non evidenzia nulla.
- Le scelte KV/thinking/contesto valgono al **prossimo avvio**: messaggio in UI e verifica dopo `stop`/`start`.
- Nella UI, la lista viene ri-renderizzata ogni 1,5 s: se si aggiungono campi/modelli, non registrare listener sui singoli nodi (delega sul contenitore) e non tenere stato nel DOM.
- Un file a metà download esiste già (`os.path.isfile` vero): prima di aggiungere la voce al catalogo verificare la dimensione attesa e l'esito del download.
- In caso di rinomina di un modello già in uso: aggiornare anche i riferimenti nei file di stato e i testi di UI/alias, altrimenti lo storico punta a un id inesistente.
- **Upgrade del motore**: nuova build Basalt (es. 0.11.0) = nuova cartella in `engines/` con le 3 DLL CUDA nella `bin/` e `.venv` (`uv sync --frozen`), poi nuova dir **in testa** a `ENGINES['basalt']['dirs']` tenendo la precedente come fallback; riavviare l'hub e verificare `engine_label` in `/api/status`. llama.cpp: scaricare l'asset giornaliero `llama-b<NNNNN>-bin-win-cuda-13.5-x64.zip`, estrarre piatto in `engines/llama-b<NNNNN>/`, copiare a mano `cublas64_13.dll`, `cublasLt64_13.dll`, `cudart64_13.dll` dalla dir precedente, mettere la nuova dir in testa a `ENGINES['llama']['dirs']` e riavviare l'hub. Strata: `strata update --yes` (mai `--quiet`; può servire una seconda passata), verifica `strata --version`; `strata-glimmer` è un engine separato scaricato al primo lancio (se il downloader non risolve HF, pre-scaricare modello + mmproj + dflash con curl DoH nella cartella `<data_dir>/models/glimmer`).
