# Changelog — Bifröst GUI guide

Formato: [Semantic Versioning](https://semver.org/lang/it/). La versione corrente è in [`VERSION`](VERSION).
Ogni voce dice **cosa cambia** e **cosa deve fare l'agente** che ha già costruito la propria GUI.

## [1.3.1] — 2026-12-28

### Aggiornato
- `docs/03-catalogo-motori.md`: versioni di riferimento verificate — Basalt **0.11.0**, llama.cpp **b13759** (b13526/b13504 come fallback; asset `llama-b<NNNNN>-bin-win-cuda-13.5-x64.zip` piatto + 3 DLL CUDA copiate dalla build precedente), Strata **0.2.44** (Control 0.1.96, engine NemoChonk 0.1.96 con DMTP-5 di default; engine 0.1.94 per Qwen4/Glimmer).
- `docs/02-api.md`: esempio `/api/status.engines` allineato alle versioni correnti.
- `docs/08-aggiornamenti.md`: stato attuale guida `1.3.1` e motori di riferimento.
- `skills/bifrost-model-onboarding/SKILL.md`: nota aggiornamento llama.cpp (zip piatto + copia DLL CUDA) e Strata (due passate).

### Impatto sull'implementazione locale
Nessun cambio obbligatorio di API o UI. Chi aggiorna llama.cpp aggiunge `llama-b13759` in testa a `ENGINES['llama']['dirs']` copiando le 3 DLL CUDA 13 dalla cartella precedente; chi aggiorna Strata esegue `strata update --yes` (senza `--quiet`, eventualmente due passate) e verifica `strata --version`.

### Azione richiesta
- Aggiornare il proprio `GUIDE_VERSION` a `1.3.1`.
- Nessuna modifica UI richiesta: `UI_REV` invariato.

### UI_REV di riferimento
`2026-12-21.1000-mgroups-collapse-total`

## [1.3.0] — 2026-12-23

### Aggiunto
- `docs/03-catalogo-motori.md`: versioni di riferimento verificate (Basalt 0.11.0 in testa a `ENGINES['basalt']['dirs']`, llama.cpp b13526, Strata 0.2.40 / Control 0.1.92 / engine 0.1.91 + `strata-glimmer 0.1.91`), flag opt-in Basalt 0.11 (`--spec 32`, `--kv-disk` + `--kv-resident`), famiglia Strata `glimmer` (`GSQ-RCO-*`, contesto 1M, `--vision gpu|cpu|off`) e nota per-modello sulla vision Strata.
- `docs/06-trappole.md` §6.7: aggiornamento motori — nuova build Basalt (zip + DLL CUDA + venv, dir in testa, fallback), vincoli `--spec`/`--kv-disk`, `strata update` in due passate senza `--quiet`, `strata-glimmer` separato con download DoH di riserva, warning vision fuorviante, VRAM con KV fp16 a 256K.
- `skills/bifrost-model-onboarding/SKILL.md`: trappola “upgrade motore” (nuova dir engine, doppia passata Strata, engine glimmer).

### Impatto sull'implementazione locale
Nessun cambio obbligatorio di API o UI. Chi ha una build Basalt precedente può aggiungere `basalt-0.11.0` in testa a `dirs` mantenendo la vecchia come fallback; chi usa Strata deve aspettarsi due passate di update e un engine separato per la famiglia `glimmer`. I flag `--spec 32` e `--kv-disk` restano opt-in e non vanno messi di default nel catalogo.

### Azione richiesta
- Aggiornare il proprio `GUIDE_VERSION` a `1.3.0`.
- Rileggere `docs/03` §3.2–3.3 e `docs/06` §6.7 se si aggiornano i motori.
- Nessuna modifica UI richiesta: `UI_REV` invariato.

### UI_REV di riferimento
`2026-12-21.1000-mgroups-collapse-total`

## [1.2.0] — 2026-12-20

### Aggiunto
- `skills/bifrost-model-onboarding/SKILL.md`: skill (formato Hermes) per **aggiungere, sostituire o rimuovere modelli** nel catalogo Bifröst — scheda `MODELS`, contesto massimo, colori VRAM (`MODEL_VRAM`), thinking, KV cache (K/V e single), famiglia/autore, verifica motore, verifica finale con prove reali, pulizia in rimozione e trappole note.
- `skills/README.md`: come passare/installare la skill all'agente (Hermes, prompt, file di testo) e come resta versionata.

### Impatto sull'implementazione locale
Nessun cambio obbligatorio di codice. Per chi ha già costruito la GUI: copiare la skill nel profilo Hermes dell'agente (o leggere il file come procedura) e usarla quando si modifica il catalogo. Nessun percorso o dato personale: la skill usa segnaposto.

### Azione richiesta
- Aggiornare il proprio `GUIDE_VERSION` a `1.2.0`.
- Installare `skills/bifrost-model-onboarding/` (opzionale ma consigliato) prima della prossima aggiunta/rimozione di un modello.

### UI_REV di riferimento
`2026-12-21.1000-mgroups-collapse-total`

## [1.1.0] — 2026-12-20

### Aggiunto
- `VERSION` (versione della guida) e questo `CHANGELOG.md`.
- [`docs/08-aggiornamenti.md`](docs/08-aggiornamenti.md): politica di versionamento, flusso di aggiornamento per un agente che ha già costruito la GUI, prompt pronto «Aggiornamento Bifröst».
- Riferimento alla versione di Bifröst: `UI_REV` di riferimento = `2026-12-21.1000-mgroups-collapse-total` (gruppi famiglia collassabili con totali).

### Impatto sull'implementazione locale
Nessuna modifica di comportamento richiesta. Chi ha già costruito la GUI può semplicemente registrare nel proprio progetto la versione della guida (es. `GUIDE_VERSION = "1.1.0"`) per poter confrontare gli aggiornamenti futuri.

## [1.0.0] — 2026-12-20

### Aggiunto
- Rilascio iniziale: `README.md`, `docs/01-architettura.md`, `docs/02-api.md`, `docs/03-catalogo-motori.md`, `docs/04-ui-spec.md`, `docs/05-checklist-collaudo.md`, `docs/06-trappole.md`, `docs/07-prompt-agente.md`, `examples/catalog.example.json`.

### Impatto sull'implementazione locale
Prima versione: costruzione completa della GUI seguendo `docs/07-prompt-agente.md`.
