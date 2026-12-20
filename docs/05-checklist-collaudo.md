# 5 · Checklist di collaudo

Da usare come criteri di accettazione: ogni voce va verificata con esito reale, non "a occhio". Annotare i risultati.

## 5.1 Server/API (con `curl` o browser)

- [ ] `GET /` restituisce `hub.html` con `Content-Type: text/html; charset=utf-8` e `Cache-Control: no-store`.
- [ ] `GET /api/status` risponde in < 2 s: da fermo (`server_up=false`, `loaded=false`), in caricamento, a modello caricato.
- [ ] `POST /api/start` con id inesistente → `{"ok": false, "error": "modello sconosciuto: …"}`.
- [ ] `ctx` non ammesso → fallback a `ctx_default` (verifica in `hub_ctx.json`).
- [ ] `/api/kv` e `/api/think` accettano solo valori ammessi; valori fuori elenco non corrompono il file di stato.
- [ ] `POST /api/start` due volte sullo stesso modello caricato → `{"ok": false, "error": "… già caricato"}`.
- [ ] `POST /api/start` su modello B mentre A è caricato → A viene fermato, la porta si libera entro ~10 s, B parte.
- [ ] `POST /api/stop` da fermo → `ok: true` (idempotente), nessun errore 500.
- [ ] `/api/log?since=<size>` dopo il troncamento del log riparte correttamente da 0.
- [ ] `/api/status` tiene `ui_rev` uguale a `UI_REV` di `hub.html`; modificando `UI_REV` in `hub.html` il server lo riflette al primo poll (senza riavvio).

## 5.2 Ciclo del motore (per almeno 2 motori diversi se installati)

- [ ] Avvio → stato `loading` → `loaded`; il log mostra l'output del motore.
- [ ] La richiesta di prova all'API OpenAI-compatibile (`/v1/chat/completions`) risponde; la UI mostra "richiesta in corso" e poi l'ultima richiesta/throughput.
- [ ] Stop → il processo non è più nella lista processi; la porta API è libera; `hub_state.json` è `{}`; `server_up=false`.
- [ ] Avvio di un secondo modello su un altro motore: funziona senza riavviare `hub.py`.
- [ ] Pack mancante: la card mostra «pack mancante», pulsante disabilitato, `do_start` risponde con errore `pack non trovato` (non crasha).
- [ ] Motore non installato: errore chiaro `<motore> non trovato: <path>`.

## 5.3 UI (browser, viewport 1440×900 e 1280×800)

- [ ] Tutte le card si popolano con dati reali entro ~3 s; nessun `undefined`/`NaN`.
- [ ] Polling stabile: la lista non lampeggia, la selezione resta sulla stessa riga, i gruppi chiusi restano chiusi dopo 5 s di poll.
- [ ] Collasso gruppi: click su intestazione → chiude; riclick → apre; sopravvive a F5 (localStorage); freccia ▾/▸ e `aria-expanded` coerenti; Enter/Spazio da tastiera funzionano.
- [ ] Meta gruppi: «N modelli · <somma GB>» = somma delle dimensioni delle card del gruppo (arrotondata a 1 decimale); nessun intervallo min–max.
- [ ] Click Avvia/Ferma: stato aggiornato entro 1,5 s; il pulsante cambia etichetta; nessun doppio avvio.
- [ ] Selezionando un modello cambiano i pulsanti Contesto; il contesto salvato è evidenziato; messaggio di conferma; il valore resta dopo reload.
- [ ] KV K/V (llama) e KV singolo (Basalt) evidenziano il valore salvato; THINKING appare solo se supportato.
- [ ] Log: scorre, Pausa ferma l'aggiornamento, Pulisci svuota solo la vista, il nuovo avvio riparte.
- [ ] Banner «Interfaccia vecchia in memoria»: con `UI_REV` diverso tra pagina e server, compare in basso; click ricarica; non si duplica.
- [ ] Zoom: `+`/`-` aggiornano la percentuale e restano dopo reload.
- [ ] Layout: nessun overflow orizzontale a 1280 px; a 1920 la griglia si distribuisce bene; prima colonna leggibile.
- [ ] Il pulsante Ferma non cambia modello selezionato (stopPropagation).
- [ ] Ricerca errori in console: zero eccezioni dopo 30 s di poll con modello caricato.

## 5.4 Persistenza/robustezza

- [ ] Riavvio di `hub.py` a motore acceso: `/api/status` riconosce lo stato da `hub_state.json` e dai probe; si può fermare il motore dalla UI.
- [ ] `hub_state.json` corrotto/accontentato: il server non crasha (torna `{}`).
- [ ] `hub.log` assente: il server risponde con log vuoto senza errore.
- [ ] Doppio click ravvicinato su Avvia: un solo processo motore attivo (il secondo start riceve errore o attende lo stop).
- [ ] Naviagazione con un solo tab: nessun leak di memoria evidente (ore di poll) — i setInterval sono due, non crescono.

## 5.5 Test rapido automatico (facoltativo, curl + python)

```bash
python - <<'PY'
import json, urllib.request, time
B="http://127.0.0.1:8098"
def get(p): return json.load(urllib.request.urlopen(B+p, timeout=10))
def post(p, b): 
    r=urllib.request.Request(B+p, data=json.dumps(b).encode(), headers={"Content-Type":"application/json"})
    return json.load(urllib.request.urlopen(r, timeout=30))
s=get("/api/status"); assert "models" in s and "ui_rev" in s
print("fermo:", not s["server_up"], "modelli:", len(s["models"]))
mid=s["models"][0]["id"]
r=post("/api/start", {"model": mid, "context": s["models"][0]["ctx_default"]}); print("start:", r)
time.sleep(2); print("dopo 2s:", {k:get("/api/status").get(k) for k in ("server_up","loading","loaded","engine")})
print("stop:", post("/api/stop", {}).get("ok"))
PY
```

## 5.6 Prima di consegnare

- [ ] Nessun percorso personale, token, password o IP privato nel repo.
- [ ] `README` e documentazione aggiornati con eventuali scostamenti decisi in corsa.
- [ ] Almeno uno screenshot reale della UI funzionante (opzionale, senza dati sensibili).
- [ ] Nota finale all'utente: cosa è stato testato con dati reali e cosa no (es. motori non installati).
