# Automazione del repository

[← Home](../README.md)

| Workflow | Evento | Effetto |
| :-- | :-- | :-- |
| [Validate](workflows/validate.yml) | Push, pull request o manuale | Metadati, link, test di navigazione e matrice PostgreSQL 14–18 |
| [Refresh navigation](workflows/navigation.yml) | Push su `main` con modifiche a script, procedure, generatore, workflow o home; avvio manuale disponibile | Rigenera alberi, indici e catalogo; committa solo se cambiano. Nessun timer. |
| [Copy of main](workflows/main-copies.yml) | Push to `main`, Mondays and Thursdays, manual | Keeps a copy of `main` in a branch for a week |

Il validatore usa token in sola lettura. Solo i workflow di navigazione e di copia ricevono `contents: write`, e girano sul codice del ramo principale. Nessun `pull_request_target`, password di produzione o segreto esterno. Le prove PostgreSQL usano database effimeri nel runner.
