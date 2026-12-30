# 3 · Catalogo modelli e adattatori di motore

## 3.1 Catalogo (`MODELS`)

Una lista di dizionari, uno per modello/variante. Esempio (placeholder: nessun percorso reale):

```python
MODELS = [
  {
    "id": "qwen4-35b",                       # univoco, usato in API
    "engine": "basalt",                      # chiave in ENGINES
    "name": "Qwen4-35B-A3B",                 # nome mostrato
    "family": "Qwen4 · 35B-A3B MoE",         # gruppo nella UI (mostrato uppercase)
    "tag": "standard",                       # "standard" | "abliterated" | "uncensored" | ...
    "sub": "NVFP4 · DSpark + vision · effort xhigh",  # riga descrittiva
    "weights_by": "Qwen · pack jesdga",      # attribuzione pesi
    "alias": "qwen4-35b",                    # alias servito dall'API OpenAI-compatibile
    "file": os.path.join(MODELS_ROOT, "qwen4-35b", "pack.basalt"),
    "mmproj": None,                          # solo per motori con vision separata
    "kv": "int8",                            # default single-KV (o None se a due lati)
    "ctx_allowed": [32768, 131072, 262144, 524288, 1048576],
    "ctx_default": 262144,
    "args": ["--vram-reserve-mib", "5200", "--vision", "dynamic"],  # flag extra del motore
    "kvtext": "KV int8",                     # testo breve mostrato nella card
    "ramtext": "41,7 GB · pack jesdga",      # nota su ingombro/pesi
    "accent": "vio",                         # colore accento UI
  },
  # ...
]
```

Regole:

- `id` univoco; `alias` stabile (è quello che il client usa come `"model"` nelle chiamate OpenAI-compatibili).
- `ctx_allowed` è l'elenco dei soli contesti realmente gestibili per quel modello/pack/GPU; la UI genera un pulsante per ciascuno. `ctx_default` deve essere ∈ `ctx_allowed`.
- `args` contiene i flag specifici del modello (reserve VRAM, vision, ecc.).
- `kv`: per i motori "single-KV" (Basalt) valore unico; per llama si usano due lati K/V con default e opzioni (vedi §3.4).
- `size` non si scrive a mano: si calcola a runtime con `os.path.getsize(file)`; la UI lo mostra in GB decimali (`size_gb = round(size/1e9, 1)`).
- `exists` calcolato a runtime; se falso la card mostra «pack mancante» con pulsante disabilitato.
- Campi opzionali per il pianificatore di contesto: `vram_base_gib` (stima pesi in VRAM), `kv_bpt_f16` (byte/token a fp16), `kv_val`/`kv` (tipo KV effettivo), `kv_allowed` (motori con opzioni). Servono alla UI per colorare il contesto (verde/giallo/rosso) in base a `vram_base + KV(ctx)` vs VRAM totale.

`models_public()` costruisce per la UI solo campi serializzabili (senza funzioni/oggetti interni) e aggiunge `exists`, `size`, `size_gb`, `ctx_saved`, `engine_label`, `think_opts`, `think_val`, opzioni KV.

## 3.2 Motori (`ENGINES`)

```python
ENGINES = {
  "basalt": {"name": "Basalt",     "exe_rel": "bin/basalt.exe",   "dirs": [<ENGINES_ROOT>/basalt-0.12.0/basalt-v0.12.0-windows-x64, <ENGINES_ROOT>/basalt-0.11.0/basalt-v0.11.0-windows-x64, <ENGINES_ROOT>/basalt-0.10.0/basalt-v0.10.0-windows-x64, <ENGINES_ROOT>/basalt-0.9.0/basalt-v0.9.0-windows-x64]},
  "llama":  {"name": "llama.cpp",  "exe_rel": "llama-server.exe", "dirs": [<ENGINES_ROOT>/llama-b13833, <ENGINES_ROOT>/llama-b13805, <ENGINES_ROOT>/llama-b13759, <ENGINES_ROOT>/llama-b13526, <ENGINES_ROOT>/llama-b13504]},
  "strata": {"name": "Strata",     "exe_rel": "strata.cmd",       "dirs": [<STRATA_DIR>/control/bin]},
}
```

- `dirs` in ordine di preferenza: si sceglie la prima cartella che contiene `exe_rel`; altrimenti la prima.
- `engine_version(eng)` prova a ricavare la versione (es. `llama-server --version`, nome cartella, `package.json`), usata nell'etichetta `"llama.cpp b13833"` e in `/api/status`.
- Aggiungere un motore = aggiungere una voce qui + un ramo in `build_cmd`, `probe_server` e nei parser di log/attività.
- **Versioni di riferimento verificate (dicembre 2026):** Basalt **0.12.0** in testa a `dirs` (0.11.0/0.10.0/0.9.0 fallback; zip `basalt-v0.12.0-windows-x64.zip` + 3 DLL CUDA 13 + `.venv` con `uv sync --frozen`), llama.cpp **b13833** (b13836 pubblicata incompleta senza asset Windows CUDA; fallback b13805/b13759/b13526/b13504; zip piatto + 3 DLL CUDA 13), Strata **0.2.47** (Control/engine 0.1.99 per NemoChonk, Qwen4 e Muse-Glimmer). La versione di Strata si legge dal Control più recente (`components/control/<ver>/strata_cli/__init__.py` / `strata --version`), non dall'app desktop.
- **Basalt 0.11.0 — flag nuovi da conoscere (non di default):** `--spec 32` per Qwen4-35B (drafter più lungo; guadagno modesto sul fixture generico, +3% decode, verificare acceptance/JSON), `--kv-disk <DIR>` con `--kv-resident N` (KV INT8 su file invece che RAM pinned; una sola conversazione; con `--spec 32` e ctx 131072 il minimo è 65792, altrimenti errore `requires >=65792 for this run's verify windows`; il parking conversazione non è supportato). Tenere questi flag fuori dal default del catalogo salvo necessità documentata.
- **Strata 0.2.40 — famiglia `glimmer` (Muse Glimmer 1.5 30B):** `strata launch --family glimmer --model GSQ-RCO-IQ2_XS` (nomi completi con prefisso `GSQ-RCO-`: IQ2_XS, IQ2_S, IQ3_XXS, IQ3_S, più NVFP4, UD-*, Q8_0, BF16); contesto fino a 1M; `--vision gpu|cpu|off`; l'update richiede **due passate** di `strata update --yes` (senza `--quiet`). Per questa famiglia l'engine scarica a parte `strata-glimmer`; se il downloader non risolve il dominio HF, pre-scaricare modello + mmproj + dflash nella cartella modelli Strata e rilanciare.

## 3.3 Comandi di avvio (riferimento; adattare alla propria versione)

**Basalt** (pack `.basalt`, single-KV):

```
basalt.exe serve <file.basalt> --host 127.0.0.1 --port <MODEL_PORT>
  --alias <alias> --kv <fp8|int8> --max-context <ctx> [args del modello]
```

**llama.cpp** (GGUF + mmproj opzionale):

```
llama-server.exe -m <file.gguf> [--mmproj <mmproj.gguf>]
  --host 127.0.0.1 --port <MODEL_PORT> --alias <alias> -c <ctx>
  [-ctk q8_0 -ctv q8_0] [--reasoning-effort <auto|low|high|max>] --metrics
```

**Strata** (CLI wrapper):

```
strata.cmd launch --family <famiglia> --model <sotto-modello>
  --context <32k|64k|128k|256k|512k|1m> --tune skip --access local
  --port <MODEL_PORT> --vision <gpu|cpu|off> --no-tui --yes [args] --restart
```

Note: gli esempi sono indicativi. La versione esatta dei flag dipende dalla build installata: leggere `--help` al momento dell'integrazione e scrivere i flag nel catalogo, non nel codice dell'interfaccia. Per Strata `--vision` va scelto per modello (`cpu` per Mistral/nemochonk, `gpu` per `strata-glimmer` su GPU con ≥24 GB VRAM): se si aggiunge un modello glimmer al catalogo, esporre il valore per-modello invece di cablare `cpu` in `build_cmd`.

## 3.4 KV cache e thinking per modello

- **llama.cpp**: due lati K e V, valori tipici `f16, q8_0, q5_0, q4_0`; default per lato (`kv_defaults(m)`), salvati in `hub_kv.json` come `{k, v}`; mappa `KV_OPTS_BY_ID` per override per-modello.
- **Basalt**: un solo `--kv` (`fp8`, `int8`); opzioni da `kv_opts_for(m)` (override `KV_OPTS_BY_ID` → `KV_SINGLE[engine]`); salvato come `{kv: "..."}`. Attenzione: alcuni pack accettano solo un sottoinsieme (es. `["fp8","int8"]`).
- **thinking**: `think_opts(m)` restituisce `["auto","low","high","max"]` solo per motori/modelli che lo supportano; in `build_cmd` si applica con `apply_think_args` (`--reasoning-effort` per llama; flag specifico per gli altri). In UI la riga THINKING compare solo se ci sono opzioni.
- Le scelte valgono **al prossimo avvio** (la UI mostra un messaggio di conferma).

## 3.5 Sonde del motore (contratto interno, per adattatore)

`probe_server(state)` deve produrre almeno:

```python
{"up": bool, "loaded": bool, "loading": bool, "engine": "<key>",
 "alias": str|None, "ctx": int|None, "load": {"percent": int|None, ...}|None,
 "health": dict|None, "props": dict|None, "v1": dict|None}
```

Strategia tipica:

- se esiste `state["pid"]` e il processo è vivo: `up=True`, `loading=True` finché gli endpoint di salute non dicono "loaded";
- **llama.cpp**: `/health` (200 = caricato, 503 con percentuale durante load), `/props` (n_ctx, model_path), `/v1/models`, `/slots` (concorrenza), `/metrics`.
- **Basalt/Strata**: `/health` + `/status` (stato della richiesta corrente) e parsing del log per `loaded` / righe `placed ...` / percentuali di load.
- In caso di dubbio: l'API OpenAI-compatibile `GET /v1/models` risponde quando il server è pronto.

## 3.6 Parsing del log (perché serve)

Il log del motore è l'unica fonte per molte metriche che l'API del motore non espone in modo uniforme:

- **richiesta in corso**: righe del motore con token prompt/generati, tok/s, TTFT, percentuale;
- **ultima richiesta**: `pp` (prompt tok/s), `tg` (generation tok/s), token, durata, esito;
- **attività/throughput**: storico dei `tg` recenti, token totali generati, picco;
- **caricamento**: `placed cuda0 X GiB`, `placed ram Y GiB`, `loaded Z GiB`, oppure `load_model: ...` con percentuale;
- **errori**: righe con `error` / `failed` da mostrare nel pannello.

Regole: leggere il file in modo incrementale (`since` in byte), gestire righe parziali, decodificare con `errors="replace"`, tenere il parsing difensivo (regex tolleranti, nessuna eccezione).

## 3.7 Aggiungere un nuovo motore: checklist

1. Voce in `ENGINES` con `exe_rel` e `dirs`.
2. Ramo in `build_cmd` che restituisce `(cmd, cwd, exe)` — lista di argomenti, nessuna shell.
3. Regole KV/thinking se il motore ha opzioni proprie.
4. Sonde in `probe_server` con timeout corti.
5. Parser di log (se il formato log è nuovo) e mapping ai campi `last`, `activity`, `now_req`.
6. Una voce di catalogo di prova con `engine` nuovo; test di start/stop e di load reale.
