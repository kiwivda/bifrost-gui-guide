# 8 · Versionamento e aggiornamenti

Questo repository è **versionato**: ogni miglioramento concreto fatto a Bifröst (API, adattatori di motore, specifica UI, trappole, checklist) viene riportato qui con una nuova versione. Così l'agente di Giovanni può chiedere aggiornamenti senza ricostruire da zero.

## 8.1 Regole di versionamento (Semantic Versioning)

| Cambio | Quando | Esempi |
|---|---|---|
| **MAJOR** `X.0.0` | Cambio incompatibile nel contratto API/catalogo/UI: un'implementazione esistente **deve** modificare codice per restare allineata | rinomina endpoint, cambio forma del payload di `/api/status`, cambio schema catalogo obbligatorio |
| **MINOR** `0.X.0` | Nuova capacità o comportamento documentato, retrocompatibile | nuova card/sezione UI, nuovi endpoint opzionali, nuovo adattatore motore, nuova regola di comportamento |
| **PATCH** `0.0.X` | Correzioni di documentazione, chiarimenti, refusi, precisazioni di collaudo senza nuovi comportamenti | fix di un esempio `curl`, chiarimento di una trappola |

La versione della guida è nel file [`VERSION`](../VERSION) (testo semplice, es. `1.1.0`). Ogni rilascio ha una sezione in [`CHANGELOG.md`](../CHANGELOG.md) con data, voci Aggiunto/Cambiato/Corretto, **Impatto sull'implementazione locale** e **Azione richiesta**. I rilasci sono taggati `vX.Y.Z` su git.

La guida è allineata a una versione di Bifröst; la corrispondenza è indicata nel `CHANGELOG.md` (campo `UI_REV di riferimento`, la costante `UI_REV` di `hub.html`).

## 8.2 Come si aggiorna l'agente di Giovanni

L'agente non deve riscrivere l'app da zero: legge il delta e lo applica alla propria implementazione locale (che può avere catalogo, percorsi, modelli e motori diversi).

**Flusso:**
1. Leggi `VERSION` e `CHANGELOG.md` dal repository pubblico (`https://github.com/kiwivda/bifrost-gui-guide`).
2. Confronta con la versione registrata nel tuo progetto (es. file `GUIDE_VERSION` o commento in testa a `hub.py`). Se coincide, sei a posto.
3. Per ogni versione successiva: leggi la voce di changelog + i documenti modificati (in genere solo 1–2). Applica solo ciò che serve al tuo caso, **senza toccare** percorsi locali, catalogo modelli e configurazione hardware.
4. Ri-collauda con `docs/05-checklist-collaudo.md` (almeno le voci impattate) e aggiorna `GUIDE_VERSION`.

**Prompt pronto per l'agente** (da incollare, o da richiamare con un messaggio breve tipo «controlla aggiornamenti Bifröst»):

> Controlla se ci sono aggiornamenti della guida Bifröst su `https://github.com/kiwivda/bifrost-gui-guide`.
> La mia versione della guida è ⟨X.Y.Z⟩ (nel mio progetto, file `GUIDE_VERSION`), l'app è in ⟨CARTELLA_PROGETTO⟩.
> 1. Leggi `VERSION` e `CHANGELOG.md` dal repo. Se `VERSION` è uguale, rispondi che sono aggiornato e fermati.
> 2. Se è più recente, leggimi cosa cambia e applica alla mia implementazione locale SOLO i delta necessari, senza sovrascrivere il mio catalogo modelli, i miei percorsi, porte e scelte hardware.
> 3. Se un cambiamento è incompatibile (MAJOR), spiega cosa devo decidere prima di procedere.
> 4. Al termine esegui le voci impattate di `docs/05-checklist-collaudo.md`, aggiorna `GUIDE_VERSION` e riporta cosa hai cambiato con i risultati reali dei test.
> Non modificare file fuori da ⟨CARTELLA_PROGETTO⟩ finché non te lo chiedo.

## 8.3 Come si mantiene allineato questo repo (per chi sviluppa Bifröst)

Regola: **nessuna modifica silenziosa**. Quando si modifica Bifröst (`hub.py`, `hub.html`), prima di chiudere il lavoro:

1. **Aggiorna il documento interessato**:

   | Modifica a Bifröst | Documenti da aggiornare |
   |---|---|
   | Endpoint, payload `/api/status`, semantica dei campi | `docs/02-api.md` (e `docs/01-architettura.md` se cambia il flusso) |
   | Catalogo (campi, famiglie, tag), comandi motore, KV/thinking, sonde/log | `docs/03-catalogo-motori.md` |
   | Card, pulsanti, layout, polling, localStorage, banner `/api/status` | `docs/04-ui-spec.md` |
   | Nuovi test o criteri di accettazione | `docs/05-checklist-collaudo.md` |
   | Nuova trappola/vincolo imparato | `docs/06-trappole.md` |
   | Cambio al prompt di costruzione | `docs/07-prompt-agente.md` |
   | Workflow di aggiornamento/versionamento | `docs/08-aggiornamenti.md` |

2. **Bumpa la versione** secondo `docs/08-aggiornamenti.md` §8.1 (`VERSION`).
3. **Scrivi la voce in `CHANGELOG.md`** (data, Aggiunto/Cambiato/Corretto, *Impatto sull'implementazione locale*, *Azione richiesta*, `UI_REV di riferimento`).
4. Se c'è un esempio/catalogo nuovo aggiornalo (`examples/catalog.example.json`) e ricontrolla la privacy (nessun percorso personale, nessun token, nessun IP privato).
5. **Commit + push + tag**:

   ```bash
   cd <questo repo>
   git add -A
   git -c user.name="kiwivda" -c user.email="kiwi.vda@outlook.com" commit -m "<tipo: spec> — <sintesi>"
   git tag -a vX.Y.Z -m "Bifröst GUI guide vX.Y.Z"
   git push origin master --follow-tags
   ```

6. Opzionale: `gh release create vX.Y.Z --notes-file <(sed -n '/## \[X.Y.Z\]/,/## \[/p' CHANGELOG.md | head -40)` o equivalente.

## 8.4 Stato attuale

- Versione guida: **1.3.0** (`VERSION`).
- Allineata a Bifröst `UI_REV = 2026-12-21.1000-mgroups-collapse-total` (hub multi-motore Basalt/llama.cpp/Strata, gruppi famiglia collassabili con totali); motori di riferimento Basalt 0.11.0, llama.cpp b13526, Strata 0.2.40.
- Prossimo passo: a ogni miglioramento reale del hub si applica il flusso §8.3; chi ha già la GUI usa il prompt §8.2.

## 8.5 Skill per l'agente (aggiunta/rimozione modelli)

Le procedure operative che non stanno bene in una specifica (checklist da eseguire quando si tocca il catalogo) vivono nella cartella [`skills/`](../skills/README.md):

- `skills/bifrost-model-onboarding/SKILL.md` — quando l'agente **aggiunge, sostituisce o rimuove un modello**: tutti i campi da toccare, verifica motore e verifica finale, pulizia in rimozione, trappole.
- È in formato Hermes (`SKILL.md` con frontmatter `name`/`description`), ma il corpo è autosufficiente e leggibile da qualunque agente.
- **Come passarla**: (A) copiare la cartella nella directory delle skill del profilo Hermes dell'agente (e chiedergli di caricarla quando modifica il catalogo); (B) incollargli il prompt in `skills/README.md` con il link al file; (C) passargli direttamente il file.
- **Aggiornamenti**: le skill sono versionate con la guida (stesso `VERSION`/`CHANGELOG`); l'agente che si riallinea legge i delta come in §8.2. Quando cambia la procedura di onboarding (nuovi campi, motori, trappole) si aggiorna `skills/bifrost-model-onboarding/SKILL.md` e si bumpa la guida.
