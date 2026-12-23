# Bifröst GUI — ricetta per costruire un hub locale multi-motore

**Versione guida:** `1.3.0` · vedi [`VERSION`](VERSION) e [`CHANGELOG.md`](CHANGELOG.md). Allineata a Bifröst `UI_REV = 2026-12-21.1000-mgroups-collapse-total` · motori di riferimento Basalt 0.11.0, llama.cpp b13526, Strata 0.2.40.
**Aggiornamenti:** chi ha già costruito la GUI segue [`docs/08-aggiornamenti.md`](docs/08-aggiornamenti.md).

**A cosa serve questo repository.** È il manuale di costruzione di **Bifröst**, la dashboard web locale con cui gestiamo più motori di inferenza LLM (Basalt, llama.cpp, Strata) da un'unica interfaccia: catalogo modelli raggruppato per famiglia, avvio/arresto del motore, contesto e KV cache per modello, modalità di thinking, telemetria (VRAM, RAM, throughput, richiesta in corso) e log dal vivo.

È pensato per essere **passato a un agente** (per esempio l'agente di Giovanni): contiene specifiche, contratti API, comportamento atteso dell'interfaccia, trappole già pagate e una checklist di collaudo. Con questi documenti un agente può costruire una GUI equivalente per il proprio parco modelli/hardware.

> Riferimento reale: `hub.py` ≈ 1.700 righe di Python stdlib, `hub.html` ≈ 840 righe (un solo file, zero dipendenze front-end), 3 adattatori di motore, 4 file di stato JSON. Non serve framework web, né build step, né CDN.

## Indice

| File | Contenuto |
|---|---|
| [`docs/01-architettura.md`](docs/01-architettura.md) | Come è fatta la GUI: componenti, flusso dati, file di stato, scelte tecnologiche |
| [`docs/02-api.md`](docs/02-api.md) | Contratto REST completo (endpoint, payload, semantica, esempi `curl`) |
| [`docs/03-catalogo-motori.md`](docs/03-catalogo-motori.md) | Schema del catalogo modelli e come si scrive un adattatore di motore |
| [`docs/04-ui-spec.md`](docs/04-ui-spec.md) | Specifica della dashboard: card, comportamenti, polling, accessibilità, stato locale |
| [`docs/05-checklist-collaudo.md`](docs/05-checklist-collaudo.md) | Criteri di accettazione e test manuali/automatici |
| [`docs/06-trappole.md`](docs/06-trappole.md) | Lezioni imparate: errori tipici e come evitarli |
| [`docs/07-prompt-agente.md`](docs/07-prompt-agente.md) | Prompt pronto da consegnare all'agente che deve costruire la GUI |
| [`docs/08-aggiornamenti.md`](docs/08-aggiornamenti.md) | Versionamento (SemVer), prompt «Aggiornamento Bifröst» per l'agente, regole di mantenimento del repo |
| [`examples/catalog.example.json`](examples/catalog.example.json) | Catalogo di esempio (percorsi segnaposto, nessun dato personale) |
| [`CHANGELOG.md`](CHANGELOG.md) | Storia delle versioni della guida e impatto sull'implementazione locale |
| [`VERSION`](VERSION) | Versione corrente della guida (`X.Y.Z`) |
| [`skills/`](skills/README.md) | Skill per l'agente: `bifrost-model-onboarding` (aggiunta/rimozione modelli, formato Hermes) |

## Percorso di lettura consigliato per l'agente

1. `docs/01-architettura.md` → capire i pezzi e il flusso.
2. `docs/03-catalogo-motori.md` → definire il catalogo e gli adattatori per i motori che ci sono sulla macchina.
3. `docs/02-api.md` → implementare il server locale.
4. `docs/04-ui-spec.md` → implementare `hub.html`.
5. `docs/05-checklist-collaudo.md` → collaudare tutto con prove reali.
6. `docs/06-trappole.md` → rileggerle prima di dire "fatto".

## Principi non negoziabili

- **Locale e leggero**: server HTTP in Python stdlib (`http.server.ThreadingMixIn`), una sola pagina HTML/CSS/JS senza dipendenze esterne né CDN. Niente Node, niente build.
- **Solo loopback**: la dashboard e l'API del motore ascoltano su `127.0.0.1` (porte di default: dashboard `8098`, API motore `8088`, configurabili da env `DASH_PORT` / `MODEL_PORT`).
- **Un motore alla volta**: prima di avviare un modello si ferma il server attivo e si aspetta che la porta sia libera. Nessun processo zombie.
- **Catalogo come unica fonte di verità**: modelli, famiglie, percorsi, flag, contesti ammessi e opzioni KV stanno in una struttura dati Python (o JSON), mai sparsi nell'HTML.
- **Niente comandi composti da stringhe**: si usa una lista di argomenti (`subprocess.Popen(cmd, ...)`) e si valida l'input (id modello in allowlist, contesto tra i valori ammessi, KV tra le opzioni ammesse).
- **La UI non ricarica la pagina**: tutto via `fetch` + JSON, polling leggero, stato del browser (zoom, gruppi collassati) in `localStorage`.
- **Nessun segreto nel repo**: nessuna password/token, nessun percorso personale. In questo manuale i percorsi sono segnaposto o variabili d'ambiente.

## Avvio rapido (della versione di riferimento)

```bash
# 1) motori e modelli: cartelle locali configurate nel catalogo (env MODELS_ROOT / ENGINES_ROOT)
# 2) server della dashboard
python hub.py            # http://127.0.0.1:8098
# 3) aprire il browser su http://127.0.0.1:8098
```

Variabili d'ambiente utili: `DASH_PORT` (default `8098`), `MODEL_PORT` (default `8088`), `MODELS_ROOT` (radice dei pesi), `ENGINES_ROOT` (radice degli eseguibili dei motori).

## Come usare questo repo con un agente

Incolla all'agente il contenuto di [`docs/07-prompt-agente.md`](docs/07-prompt-agente.md) e forniscigli:

- percorso della cartella dove costruire l'applicazione (es. `~/apps/local-hub-gui`),
- quali motori ha installato e dove sono gli eseguibili,
- dove sono i modelli (percorso radice e file),
- quali porte usare (default `8098` dashboard, `8088` API).

L'agente deve produrre: `hub.py`, `hub.html`, file di stato in JSON, e superare la checklist di collaudo con prove reali (avvio/stop di almeno un modello per motore, salvataggio contesto/KV/thinking, log live, stato vuoto).

## Stato e licenza

Documentazione di progetto, condivisa per costruire una GUI simile. Nessuna garanzia: adatta i comandi dei motori alla tua versione (le CLI cambiano: sono esempi). Nessun dato personale, nessuna credenziale, nessun percorso locale.
