# Changelog — Bifröst GUI guide

Formato: [Semantic Versioning](https://semver.org/lang/it/). La versione corrente è in [`VERSION`](VERSION).
Ogni voce dice **cosa cambia** e **cosa deve fare l'agente** che ha già costruito la propria GUI.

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
