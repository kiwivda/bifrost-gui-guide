# Skill per l'agente

Qui dentro ci sono le **skill** pronte da dare all'agente che usa la GUI Bifröst (formato Hermes `SKILL.md`, ma il contenuto è una procedura leggibile da qualunque agente: può anche essere passato come semplice documento).

| Skill | Quando si usa |
|---|---|
| [`bifrost-model-onboarding/SKILL.md`](bifrost-model-onboarding/SKILL.md) | Quando l'agente **aggiunge, sostituisce o rimuove un modello** nel catalogo Bifröst: elenca tutti i campi da toccare (scheda in `MODELS`, contesto massimo e colori VRAM, thinking, KV cache, famiglia/autore, verifica reale, pulizia in rimozione) così non restano voci mancanti o rotte in UI. |

## Come passarla a Giovanni / al suo agente

**Opzione A — Hermes (skill installata).**
Copiare la cartella `bifrost-model-onboarding/` dentro la cartella delle skill del profilo dell'agente, riavviare la sessione e chiedergli di caricarla quando modifica il catalogo:

```
<HERMES_PROFILE_SKILLS>/
  bifrost-model-onboarding/
    SKILL.md
```

**Opzione B — agente senza sistema di skill.**
Incollargli questo prompt:

> Leggi `https://github.com/kiwivda/bifrost-gui-guide/blob/master/skills/bifrost-model-onboarding/SKILL.md` (o il raw: `https://raw.githubusercontent.com/kiwivda/bifrost-gui-guide/master/skills/bifrost-model-onboarding/SKILL.md`) e usalo come procedura obbligatoria ogni volta che aggiungi, sostituisci o rimuovi un modello nel catalogo Bifröst: hai il dovere di toccare tutti i punti elencati e di eseguire la verifica finale con prove reali. Leggi anche `docs/03-catalogo-motori.md` per il formato del catalogo e gli adattatori di motore.

**Opzione C — skill come file di testo.**
Passargli direttamente il file `skills/bifrost-model-onboarding/SKILL.md` (allegato o nel progetto): il corpo è autosufficiente.

## Aggiornamenti

Anche questa skill è versionata insieme al resto della guida: quando cambia la procedura (nuovi campi nel catalogo, nuovi motori, nuove trappole) viene aggiornata qui, con nuova versione della guida in [`VERSION`](../VERSION) e voce in [`CHANGELOG.md`](../CHANGELOG.md). L'agente che vuole riallinearsi segue [`docs/08-aggiornamenti.md`](../docs/08-aggiornamenti.md).

> Se l'agente di Giovanni usa Hermes, chiedigli di riconoscere la skill con nome `bifrost-model-onboarding`: in quel modo si attiva da sola quando deve aggiungere o rimuovere un modello. In questo repo la skill è generica (segnaposto, nessun percorso o dato personale).
