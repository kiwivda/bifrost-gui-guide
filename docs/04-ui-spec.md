# 4 · Specifica dell'interfaccia (hub.html)

Un solo file HTML con `<style>` e `<script>` inline. Nessuna risorsa esterna: niente font remoti, niente CDN, niente immagini da internet (sfondo opzionale servito da `/bg.jpg`, icona da `/icon.ico`). Tema scuro, leggibile, con accento per card.

## 4.1 Struttura della pagina

```
<header>  titolo, stato (pallino + testo), modello/alias, link API /v1, zoom (- + %), note
<main class="wrap">  griglia responsive di card:
  1. Richiesta in corso   (live: prompt/gen tok/s, TTFT, progresso)
  2. Throughput           (tok/s recenti, picco, token totali)
  3. Contesto             (usato/limite, barra, %)
  4. Memoria video        (VRAM usata/totale, barra, %, temp, power)
  5. RAM di sistema       (usata/totale, barra, %)
  6. Stato modello        (pallino: caricato/caricamento/fermo, pid, uptime,
                           motore + versione, contesto, pack, porta API, file)
  7. Log server           (log live incrementale, Pausa, Pulisci, copia, altezza bloccata)
  8. Modelli              (lista modelli raggruppata per famiglia + controlli contesto / KV / THINKING + nota)
<footer>  nota alias e scorciatoie
```

Le card hanno intestazione cliccabile per **comprimerle** (classe `.collapsed`, persistita in `localStorage` per titolo). La card `Log server` sincronizza la propria altezza con `Stato modello` (`ResizeObserver`), così il log scorre dentro e il layout non balla.

## 4.2 Card "Stato modello"

- Pallino di stato + testo: `modello caricato` / `caricamento` (con `%` se nota) / `server attivo · modello scarico` / `avvio in corso…` / `fermo`.
- Dettagli: modello attivo, alias, `pesi <weights_by>`, pid (link "killa" solo se attivo), uptime, contesto, motore (nome + versione), pack, porta API, eventuale path file (solo per debug locale).
- Campi assenti → `—`.

## 4.3 Card "Log server"

- Polling incrementale di `/api/log?since=<offset>` ogni 1,2 s; `since` salvato in JS. Se il file si tronca (nuovo avvio), `total < since` → reset a 0.
- Visualizzazione: **righe più recenti in alto**, orari di arrivo, colori per errori/warning.
- Controlli: **Pausa** (smette di aggiornare, non cancella), **Pulisci** (svuota la vista, non il file), **Copia**.
- Il pannello non supera l'altezza della card Stato modello.

## 4.4 Card "Modelli"

### Gruppi per famiglia
- I modelli sono raggruppati per `family`, in un `.mgroup` con attributo `data-fam="<famiglia>"`.
- Intestazione `.mghead`: *(freccia ▾ aperto / ▸ chiuso)* + nome famiglia uppercase + meta `N modelli · <somma GB>`.
  - **Sempre il totale**: numero di modelli del gruppo e **somma** delle `size_gb` (formattata con una decimale, virgola decimale, es. `11 modelli · 495,9 GB`). Non mostrare intervalli min–max.
  - I modelli dentro il gruppo sono ordinati per `size_gb` crescente, poi per ordine motore (`basalt`, `llama`, `strata`).
- **Collassabili**: click sull'intestazione (o Enter/Spazio con focus) → `collapsed` sul gruppo, `.mgrid` nascosto; freccia ▾/▸; `aria-expanded`.
  - Lo stato dei gruppi chiusi vive in un `Set` JS + `localStorage` (chiave es. `…-mgroups-collapsed`): deve sopravvivere al re-render del polling (la lista viene riscritta ogni 1,5 s!) e al reload.
  - Delega eventi unica sul contenitore: controllare `.mghead` **prima** di `.mbtn` / `.mrow`.

### Card modello (`.mrow[data-id]`)
- Intestazione: nome modello + badge motore (`BASALT`, `LLAMA.CPP`, `STRATA` con colori diversi).
- Badge tag (`STANDARD`, `UNCONSERVED`/`UNCENSORED`, `ABLITERATED`) con stile dedicato.
- Badge disponibilità a destra: `disponibile` / `caricato` (verde) / `caricamento` (ambra) / `pack mancante` (grigio).
- Riga descrittiva `sub`; piede: `size GB · contesto <K/M>` + pulsante azione.
- Pulsante:
  - non esiste il file → `—` disabilitato;
  - modello attivo e caricato → `■ Ferma` (danger, chiama `/api/stop` con conferma);
  - attivo in caricamento/avvio → `⏳ Annulla` (chiama `/api/stop`);
  - altrimenti → `▶ Avvia` (`/api/start` con `{model: id, context: ctx_saved||ctx_default}`);
  - il pulsante ferma **stop** non deve selezionare il modello (stopPropagation).
- Click sulla card (non sul pulsante) → seleziona il modello: classe `sel`, aggiorna i controlli sotto.

### Controlli sotto la lista (per il modello selezionato)
- **Contesto**: un pulsante per ogni valore di `ctx_allowed`; quello salvato è evidenziato; click → `POST /api/context` e messaggio «Contesto <nome>: N — vale al prossimo avvio». Se il modello è caricato, evidenziare anche il contesto attivo.
- **KV**: per llama due gruppi `KV K` e `KV V` con i valori ammessi; per motori single-KV un solo gruppo (`fp8`, `int8`, …). Click → `POST /api/kv` e messaggio di conferma.
- **THINKING**: compare solo se `think_opts` non è vuoto; pulsanti `auto`, `low`, `high`, `max`; click → `POST /api/think` e messaggio.
- Nota in fondo: «Clic su una riga per selezionare il modello; clic su un valore di contesto per salvarlo (vale al prossimo avvio).»
- Feedback errori/azioni in un'area messaggi (`#msg`).

## 4.5 Telemetria e formattazione

- VRAM: `used_mib / total_mib` → barra con percentuale; mostra anche temperatura (°C) e potenza (W) se presenti.
- RAM: `used/total` → barra e percentuale.
- Contesto: `%` usato = contesto attivo / limite (se il motore lo espone in `v1`/`props`/`now_req`).
- Richiesta in corso: prompt tok/s, gen tok/s, TTFT, token generati; barra se disponibile percentuale.
- Throughput: ultimi valori di `tg` (tok/s) da `activity`, picco e token totali.
- Unità: `GiB` = 1024³, `GB` = 10⁹ (per le dimensioni dei file si usa GB decimale e virgola italiana). Tempi in secondi con una decimale.
- Se un dato manca: mostrare `—`, mai `NaN`/`undefined`.

## 4.6 Aggiornamento e stato del browser

- `status()` ogni **1500 ms**; `logs()` ogni **1200 ms**; chiamate al primo caricamento immediato.
- Errori di rete transitori: inghiottiti, si riprova al giro dopo (niente popup).
- `selected` in JS; se non esiste più → primo modello esistente o attivo.
- `models` ri-renderizza `#mlist` a ogni poll: **nessun listener registrato direttamente sui nodi** (si usa delega su `#mlist`) e **nessuno stato nel DOM** (selezione, gruppi collassati, zoom in JS/`localStorage`).
- Zoom: pulsanti `-` / `+` e percentuale, valore applicato con `body.style.zoom`, persistito in `localStorage`.
- **Banner di versione stantia**: in `hub.html` una costante `const UI_REV = "AAAA-MM-GG.NNNN-descrizione";`; il server la legge dal file e la restituisce come `ui_rev` in `/api/status`. Se `s.ui_rev !== UI_REV`, mostra in basso una pillola ambra: «⚠ Interfaccia vecchia in memoria — clic o Ctrl+F5 per ricaricare» (click → `location.reload()`), una sola volta.
- Salvataggio stato card/zoom/gruppi: chiavi `localStorage` con prefisso univoco (es. `…-zoom`, `…-col-<nome>`, `…-mgroups-collapsed`).

## 4.7 Stile consigliato (token CSS)

- Variabili: `--bg`, `--fg`, `--mut`, `--line`, `--card`, accenti `--violet`, `--cyan`, `--amber`, `--red`, `--green`.
- Card: sfondo semitrasparente, bordo `--line`, angoli 16–18 px, leggera ombra; accenti colorati per bordo/titolo.
- Griglia: `repeat(auto-fit, minmax(300px, 1fr))`; `#modcard` a tutta larghezza (`grid-column: 1 / -1`).
- Lista modelli: `display:grid; grid-template-columns: repeat(auto-fill, minmax(310px, 1fr)); gap:10px`.
- Font di sistema (`ui-sans-serif, system-ui, "Segoe UI"`), monospace per numeri e log.
- Pallini di stato con animazione leggera solo durante il caricamento.
- Niente animazioni che causino reflow continuo; righe della lista stabili.

## 4.8 Accessibilità e lingua

- Tutti i pulsanti sono `<button type="button">`; i gruppi `.mghead` hanno `role="button" tabindex="0" aria-expanded="true|false"` e gestiscono Enter/Spazio.
- `:focus-visible` evidente su ogni controllo.
- Contrasto sufficiente del testo secondario; font ≥ 11,5 px.
- Testi in italiano; nomi tecnici (modelli, motori, flag) nella lingua originale.
- Nessuna emoji obbligatoria; icone ammesse se inline (SVG/emoji di sistema).
