# 6 · Trappole e lezioni imparate

Lista di problemi reali incontrati costruendo e usando una GUI come questa; sono i punti dove un agente rischia di perdere ore.

## 6.1 Processi e porte
- **Un motore alla volta**: `do_start` deve fermare il server precedente e attendere che la porta sia chiusa (poll ogni 0,5 s, max ~10 s) prima di lanciare il nuovo processo; altrimenti il motore nuovo fallisce con "porta occupata" o si sovrappone.
- **Albero di processo**: su Windows `llama-server.exe` è figlio di un eventuale wrapper; killare il pid radice non basta. Usare `taskkill /F /T` e verificare chi tiene la porta API (netstat/PID) e killare anche quello. Su Linux usare il gruppo di processi o i figli.
- **Non uccidere altro**: chiudere solo il pid salvato, i processi noti dei motori e il listener della porta API. Mai processi arbitrari.
- **Log troncato all'avvio**: aprire il file log in scrittura (`"wb"`) a ogni start; se la UI usa un offset `since` e il file si accorcia, resettare a 0 (altrimenti si perde l'inizio del nuovo log).
- **Avvii ravvicinati**: se l'utente clicca due volte, il secondo `/api/start` deve accorgersi che c'è già qualcosa in caricamento (stesso alias) e rifiutare o fermare, non lanciare un terzo processo.
- **Motore "fantasma"**: se il processo muore, lo stato `hub_state.json` resta; il probe deve dire `server_up=false`, non fidarsi del solo pid.

## 6.2 Comandi dei motori
- **CLI diverse tra motori (e tra versioni)**: non assumere `--host`/`--port`/`-c` uguali per tutti. Basalt usa `serve <pack> --max-context N --kv X`; llama.cpp usa `-m`, `--mmproj`, `-c`, `-ctk/-ctv`; Strata ha un wrapper `launch --family … --context 32k …`. Tenere i flag nel catalogo (`args`) e/o in `build_cmd` per motore.
- **Versioni**: due build dello stesso motore possono cambiare flag o comportamento. Tenere `dirs` multipli in `ENGINES` e leggere la versione; nei log/debug mostrare sempre motore+versione.
- **KV per modello**: alcuni pack accettano solo un sottoinsieme di valori KV (es. solo `fp8`/`int8`) o rifiutano `fp16`; la lista va per-motore/modello e gli errori del motore vanno riportati in UI, non ingoiati.
- **Flag di reserve/VRAM**: i motori con auto-fit della memoria possono cambiare allocazione a gradini in base alla VRAM libera. Un reserve troppo basso dà più esperti in VRAM ma può far fallire la crescita del KV pool su prompt lunghi; un reserve troppo alto fa crollare il pool di esperti e mandare il modello quasi tutto in RAM (più lento). Testare con prompt corti **e** lunghi (10k+ token), non solo con un "ok" iniziale. Se un modello si comporta a gradini, documentare il valore valido nel catalogo e liberare VRAM inutile prima delle misure.

## 6.3 Sonda e stato
- **Timeout corti**: ciò che il server fa dentro `/api/status` deve stare entro 1–1,5 s per sonda; un motore lento o morto non deve bloccare il polling.
- **Campi mancanti**: `v1`, `props`, `now_req`, `gpu`, `ram` possono essere `null` o avere sotto-campi diversi tra motori. La UI usa optional chaining e mostra `—`.
- **Percentuale di load**: non tutti i motori la espongono; se manca, mostrare "caricamento…" senza percentuale.
- **Health a 503 durante il load**: non è un errore, è "loading". Distinguere `loading` da `loaded`/fermo.
- **Log come fonte**: il parsing del log (richiesta in corso, tok/s, TTFT) non è standard tra motori; rendere i parser tolleranti e mai bloccanti (righe parziali, codifiche strane).

## 6.4 UI
- **Lista re-renderizzata ogni 1,5 s**: se si registrano listener sui singoli nodi, spariscono o si duplicano. Usare delega sul contenitore e stato in variabili JS.
- **State collassato perso**: il re-render cancella le classi; lo stato dei gruppi deve stare in un `Set` (con `localStorage`) e essere riapplicato in `renderModels`.
- **Click sul pulsante dentro la card**: senza `stopPropagation` parte anche la selezione del modello; il pulsante Ferma non deve selezionare.
- **Intestazioni di gruppi**: click su `.mghead` intercettato prima del ramo `.mbtn/.mrow`; supportare tastiera (`role=button tabindex=0 aria-expanded`).
- **Numeri e sorting**: se in HTML si scrivono numeri per il sort, usare attributi dati RAW (`"1391.1"`, punto decimale, niente migliaia) perché `parseFloat("1.391,1")` o `"1.391.1"` si rompe. La formattazione visiva (virgola, punti) sta nel testo, non in `data-*`.
- **Tabella/griglia troppo stretta**: allineare a sinistra le intestazioni, larghezza minima delle colonne, `white-space` appropriato; con molte colonne meglio pagina larga che tante righe schiacciate.
- **Cache del browser**: servire l'HTML con `Cache-Control: no-store` e tenere il banner `UI_REV` come rete di sicurezza per chi ha la pagina vecchia in memoria.
- **localStorage**: chiavi con prefisso; gestire `try/catch` (modalità private/quote).
- **Flicker del log**: aggiornare solo la parte nuova e non scrollare l'utente a ogni poll.
- **Fullscreen/zoom**: se c'è lo zoom via `body.style.zoom`, salvare il valore e riapplicarlo al load prima del primo render.

## 6.5 Windows / ambiente
- Lanciare processi con `creationflags=CREATE_NO_WINDOW` (e `startupinfo`) per non aprire finestre console; aprire il log come file e passarlo a stdout/stderr del figlio.
- `shell=True` è vietato: usa liste di argomenti, evita problemi di quoting.
- I file di stato vanno scritti con rename atomico: il polling della UI può leggere a metà scrittura.
- Per la telemetria: `nvidia-smi` in CSV può fallire se i driver sono aggiornati in quel momento → ritorna `null`, non eccezione; RAM su Windows via `GlobalMemoryStatusEx` (`ctypes`), su Linux `/proc/meminfo`.

## 6.6 Sicurezza/privacy
- La dashboard controlla processi: **bind solo su 127.0.0.1**. Non esporla in rete senza autenticazione. Se serve accesso remoto, usare un tunnel (SSH/Tailscale) e/o token.
- Nessun parametro esterno deve diventare un percorso di file o un argomento di comando: si accetta solo un `id` del catalogo e valori in allowlist.
- Nei repo pubblici: nessun percorso locale, nessun IP privato, nessun nome utente personale, nessun log o dump di stato personale. Se qualcosa è già finito in commit precedenti, la storia git la conserva: va riscritta esplicitamente (force-push) se richiesto.

## 6.7 Aggiornamenti dei motori (lezioni dicembre 2026)

- **Basalt nuova versione (0.11.0)**: zip ufficiale in `engines/basalt-<ver>/basalt-v<ver>-windows-x64/` con le 3 DLL CUDA 13 copiate dalla build precedente in `bin/` e `.venv` creato con `uv sync --frozen` nella radice del pack; aggiungere la nuova dir **in testa** a `ENGINES['basalt']['dirs']` lasciando la vecchia come fallback, riavviare l'hub e verificare che `/api/status` mostri `engine_label = Basalt <ver>`. Testare almeno un pack per volta con start/chat/stop reali.
- **`--spec` e `--kv-disk` sono opt-in**: `--spec 32` su Qwen4-35B migliora poco il decode su fixture generico (~+3%): non promettere i numeri del fixture di release senza rimisurare. `--kv-disk DIR` richiede `--kv int8`, `--kv-resident N` e una sola conversazione; il minimo di `--kv-resident` dipende dalla finestra di verifica dello spec (`--spec 32` a 131072 richiede 65792, non 20480) e la conversazione non può essere parcheggiata (`conversation parking skipped`). Il file KV va su disco veloce; misurarlo, non darlo per gratis.
- **Strata update**: da 0.2.35 in poi servono **due passate** di `strata update --yes`; **non usare `--quiet`** (crash `_QuietCapture has no attribute isatty`). La seconda passata “refreshing untouched defaults” può richiedere minuti e verifica/ricrea i default di famiglie già installate: non lanciare altri comandi Strata in parallelo e non usare `--start-again` (a fine update nessun modello deve restare caricato). Controllare la versione CLI (`strata --version`) e rifare una regressione minima del modello Strata già in catalogo.
- **Strata `strata-glimmer`**: engine separato (~556 MB) scaricato al primo lancio della famiglia `glimmer`; nomi modello completi con prefisso (`GSQ-RCO-IQ2_XS`, …). Se il downloader non risolve Hugging Face (DNS/offline), il lancio fallisce con `could not connect to huggingface.co`: pre-scaricare modello + mmproj + dflash con `curl --doh-url …` nella cartella `<data_dir>/models/glimmer` e rilanciare; lo step successivo `checking them: N of N GB` conferma i file locali.
- **Strata glimmer e vision**: il messaggio `Pictures could not be switched on…` può essere un falso negativo del wrapper CLI: verificare il log engine (`[glimmer] vision encode: … backend=gpu`) e fare una richiesta vision reale con budget ampio prima di dichiarare la vision assente.
- **VRAM con KV fp16 a 256K**: un quant piccolo (es. IQ2_XS 10,2 GiB) non garantisce VRAM contenuta se l'engine sceglie `kv_global=fp16` a contesto 256K: leggere `device bytes` / `rank 0 device bytes` nel log (~24,4 GiB in un caso reale) prima di promettere “liberiamo VRAM”; provare eventuali formati KV più compressi (`q8_0`, `nvfp4`) solo se supportati e misurati.
