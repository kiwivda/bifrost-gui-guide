# 7 · Prompt pronto per l'agente

Incolla il testo qui sotto all'agente (adattando i segnaposto `⟨…⟩`). L'agente deve leggere il resto del repo prima di scrivere codice.

---

## Prompt

Sei un ingegnere software sul PC di ⟨NOME UTENTE⟩. Devi costruire una **GUI web locale per gestire più motori di inferenza LLM** (per esempio llama.cpp, Basalt, Strata) partendo dalla documentazione di questo repository (`README.md` + `docs/01…06`). Il risultato deve essere una dashboard come **Bifröst**.

**Dove costruire:** ⟨CARTELLA_PROGETTO⟩ (es. `~/apps/local-hub`).
**Hardware:** ⟨CPU/RAM/GPU⟩.
**Motori installati e percorsi:**
- ⟨motore 1, eseguibile in …⟩
- ⟨motore 2, eseguibile in …⟩
**Modelli da mettere nel catalogo:** ⟨radice dei pesi, formati, es. GGUF/…⟩.
**Porte:** dashboard `⟨8098⟩`, API motore `⟨8088⟩` (configurabili via env `DASH_PORT` / `MODEL_PORT`).

### Obiettivo
Un'applicazione locale con due file principali:
1. `hub.py` — server HTTP Python 3 **solo libreria standard** (nessun framework) che serve `hub.html`, espone le API `/api/status`, `/api/log`, `/api/context`, `/api/kv`, `/api/think`, `/api/start`, `/api/stop`, gestisce catalogo modelli, avvio/arresto del processo motore, file di stato JSON e telemetria GPU/RAM.
2. `hub.html` — singolo file con HTML+CSS+JS inline, **zero dipendenze/CDN**, che mostra: stato modello, log live, telemetria (richiesta in corso, throughput, contesto, VRAM, RAM), lista modelli raggruppata per famiglia (gruppi collassabili con totale `N modelli · somma GB`), selezione modello, pulsanti contesto, KV, thinking, pulsanti avvia/ferma/annulla.

### Documentazione da seguire (letto prima di iniziare)
- `docs/01-architettura.md` (componenti, flusso, file di stato)
- `docs/03-catalogo-motori.md` (schema catalogo, adattatori di motore, comandi di esempio)
- `docs/02-api.md` (contratto API e payload)
- `docs/04-ui-spec.md` (specifica della UI)
- `docs/05-checklist-collaudo.md` (criteri di accettazione)
- `docs/06-trappole.md` (da rileggere prima di dichiarare finito)
- `skills/bifrost-model-onboarding/SKILL.md` (procedura obbligatoria per aggiungere/rimuovere modelli: da caricare come skill o leggere come documento)

### Vincoli non negoziabili
- Solo stdlib Python; nessuna dipendenza JS; nessuna build step.
- Ascolto su `127.0.0.1`; comandi come liste di argomenti; niente `shell=True`.
- Un solo motore attivo alla volta; stop pulito (albero processo + listener porta); attesa che la porta sia libera prima di un nuovo start.
- Una sola fonte di verità per i modelli (catalogo); la UI riceve solo metadati pubblici da `/api/status`.
- Niente segreti/percorsi personali nel codice o nella documentazione finale; nessun percorso inventato: chiedi all'utente se manca un'informazione.
- La UI non ricarica la pagina; polling stato 1,5 s / log 1,2 s; nessun flicker; stato gruppi collassati/zoom/selezione fuori dal DOM (localStorage dove serve).

### Metodo di lavoro
1. Esplora il sistema: verifica eseguibili dei motori, versioni, percorsi dei modelli e porte libere. Se qualcosa non torna, fermati e chiedi.
2. Scrivi il catalogo con i modelli reali dell'utente (id, famiglia, motore, file, `ctx_allowed`/`ctx_default`, flag, tag, note) e verifica che ogni `file` esista.
3. Implementa `hub.py` per gradi: stato/file JSON → catalogo → `build_cmd` per ogni motore → start/stop → sonde → parsing log → API. Testa ogni grado con `curl`.
4. Implementa `hub.html` secondo le specifiche: struttura, polling, card, gruppi collassabili, controlli contesto/KV/thinking, banner `UI_REV`.
5. Collauda davvero: avvia e ferma almeno un modello per motore, preferibilmente con due motori diversi; verifica log live, salvataggio preferenze, gruppo collassabile persistente, pack mancante, errore su modello sconosciuto, stop idempotente. Esegui la checklist di `docs/05-checklist-collaudo.md` e riporta l'esito voce per voce.
6. Consegna: percorsi dei file, comandi di avvio, screenshot (opzionale), cosa è stato testato con dati reali e cosa no.

### Criteri di "fatto"
- `python hub.py` avvia la dashboard su Web e il browser mostra la GUI popolata.
- Le API rispondono come da contratto e la UI si aggiorna a ogni poll senza errori console.
- Start→loaded→inferenza→stop funziona per almeno 2 motori con nomi reali; la lista mostra i totali corretti; i gruppi si comprimono e restano compressi.
- Checklist di collaudo compilata; nessuna regressione aperta.

---

## Note per chi passa il prompt
- Se Giovanni ha un solo motore, chiedi di non inventare gli altri: il catalogo avrà un solo `engine` e la GUI resta identica.
- Se i percorsi dei motori sono in Posta/segreti, non mandarli: l'agente li chiede e li scrive solo in locale, mai nel repo/documentazione.
- Se l'agente vuole pubblicare il risultato, chiedi prima un controllo privacy come in `docs/06-trappole.md` §6.6.
