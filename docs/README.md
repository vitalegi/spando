# Documentazione di spando

Un solo repository con il backend (`spando-be/`) e il frontend (`spando-fe/`).

## Backend

| Documento | Contenuto |
|---|---|
| [data-model.md](data-model.md) | Modello dati: tabelle, vincoli, convenzioni |
| [flows.md](flows.md) | API e flussi: lettura dei giorni, sincronizzazione delle modifiche offline |
| [access-control.md](access-control.md) | Chi può fare cosa, codici di errore |

## Frontend

| Documento | Contenuto |
|---|---|
| [routes.md](routes.md) | Rotte e viste |
| [theme.md](theme.md) | Tema chiaro e scuro |
| [cycle.md](cycle.md) | Logica del ciclo e stima |
| [offline.md](offline.md) | Uso offline e sincronizzazione |
| [auth.md](auth.md) | Autenticazione |

## Comune

| Documento | Contenuto |
|---|---|
| [release.md](release.md) | Rilascio: bump della versione (BE e FE insieme), tag, immagini Docker |

Regola: ogni funzionalità nuova o modificata aggiorna questi documenti nello stesso commit.
