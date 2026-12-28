# 🕗 Changelog

## Release 9.9.9 (28/12/2026) `PU_v9.9.9`

### 🚀 Novità principali

- Non è possibile identificare novità: non sono state fornite release note.

### ✅ Bug Fix

- Non è possibile identificare correzioni: non sono state fornite release note.

### ⚠️ Impatti operativi

- Non è possibile valutare gli impatti operativi: non sono state fornite release note.

### 📋 Release Manifest

ℹ️ Tutti i componenti inclusi nella release sono versionati, oltre che tramite il proprio tag applicativo,
anche tramite il tag di piattaforma `PU_v9.9.9`,
utilizzabile per identificare la release di appartenenza e per reperire le corrispondenti immagini Docker.

#### 📍 Core

| Tier | Repository | Versione | Container Image | Release Notes | Diff release precedente |
|------|------------|----------|-----------------|---------------|-------------------------|
| BE: inbound/outbound | [p4pa-auth](https://github.com/pagopa/p4pa-auth/tree/v1.1.0) | v1.1.0 | [ghcr.io/pagopa/p4pa-auth:v1.1.0](https://github.com/pagopa/p4pa-auth/pkgs/container/p4pa-auth/831898243?tag=v1.1.0) | [link](https://github.com/pagopa/p4pa-auth/releases/tag/v1.1.0) | - |

---

## Release 1.0.0 (25/05/2026) `PU_v1.0.0`

### 🚀 Novità principali
Prima versione dell'applicativo rilasciata in produzione.

### 📋 Release Manifest

ℹ️ Tutti i componenti inclusi nella release sono versionati, oltre che tramite il proprio tag applicativo,
anche tramite il tag di piattaforma `PU_v1.0.0`,
utilizzabile per identificare la release di appartenenza e per reperire le corrispondenti immagini Docker.

#### 📍 DB Schema

| Tier | Repository                                               | Versione | Container Image | Release Notes                                                 |
|------|----------------------------------------------------------|----------|-----------------|---------------------------------------------------------------|
| -    | [p4pa-db](https://github.com/pagopa/p4pa-db/tree/v1.0.0) | v1.0.0   | -               | [link](https://github.com/pagopa/p4pa-db/releases/tag/v1.0.0) |

#### 📍 Core

| Tier                 | Repository                                                                               | Versione | Container Image                                                                                                                                                | Release Notes                                                                 |
|----------------------|------------------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| FE                   | [p4pa-pu-fe](https://github.com/pagopa/p4pa-pu-fe/tree/v1.0.0)                           | v1.0.0   | -                                                                                                                                                              | [link](https://github.com/pagopa/p4pa-pu-fe/releases/tag/v1.0.0)              |
| BE: inbound          | [p4pa-pu-bff](https://github.com/pagopa/p4pa-pu-bff/tree/v1.0.0)                         | v1.0.0   | [ghcr.io/pagopa/p4pa-pu-bff:v1.0.0](https://github.com/pagopa/p4pa-pu-bff/pkgs/container/p4pa-pu-bff/832019517?tag=v1.0.0)                                     | [link](https://github.com/pagopa/p4pa-pu-bff/releases/tag/v1.0.0)             |
| BE: inbound          | [p4pa-migration](https://github.com/pagopa/p4pa-migration/tree/v1.0.0)                   | v1.0.0   | [ghcr.io/pagopa/p4pa-migration:v1.0.0](https://github.com/pagopa/p4pa-migration/pkgs/container/p4pa-migration/831985786?tag=v1.0.0)                            | [link](https://github.com/pagopa/p4pa-migration/releases/tag/v1.0.0)          |
| BE: inbound/outbound | [p4pa-pu-sil](https://github.com/pagopa/p4pa-pu-sil/tree/v1.0.0)                         | v1.0.0   | [ghcr.io/pagopa/p4pa-pu-sil:v1.0.0](https://github.com/pagopa/p4pa-pu-sil/pkgs/container/p4pa-pu-sil/832004523?tag=v1.0.0)                                     | [link](https://github.com/pagopa/p4pa-pu-sil/releases/tag/v1.0.0)             |
| BE: inbound/outbound | [p4pa-auth](https://github.com/pagopa/p4pa-auth/tree/v1.1.0)                             | v1.1.0   | [ghcr.io/pagopa/p4pa-auth:v1.1.0](https://github.com/pagopa/p4pa-auth/pkgs/container/p4pa-auth/831898243?tag=v1.1.0)                                           | [link](https://github.com/pagopa/p4pa-auth/releases/tag/v1.1.0)               |
| BE: inbound/outbound | [p4pa-fileshare](https://github.com/pagopa/p4pa-fileshare/tree/v1.0.0)                   | v1.0.0   | [ghcr.io/pagopa/p4pa-fileshare:v1.0.0](https://github.com/pagopa/p4pa-fileshare/pkgs/container/p4pa-fileshare/831958528?tag=v1.0.0)                            | [link](https://github.com/pagopa/p4pa-fileshare/releases/tag/v1.0.0)          |
| BE: inbound/outbound | [p4pa-citizen](https://github.com/pagopa/p4pa-citizen/tree/v1.0.0)                       | v1.0.0   | [ghcr.io/pagopa/p4pa-citizen:v1.0.0](https://github.com/pagopa/p4pa-citizen/pkgs/container/p4pa-citizen/831989641?tag=v1.0.0)                                  | [link](https://github.com/pagopa/p4pa-citizen/releases/tag/v1.0.0)            |
| BE: inbound/outbound | [p4pa-pagopa-payments](https://github.com/pagopa/p4pa-pagopa-payments/tree/v1.0.0)       | v1.0.0   | [ghcr.io/pagopa/p4pa-pagopa-payments:v1.0.0](https://github.com/pagopa/p4pa-pagopa-payments/pkgs/container/p4pa-pagopa-payments/831953408?tag=v1.0.0)          | [link](https://github.com/pagopa/p4pa-pagopa-payments/releases/tag/v1.0.0)    |
| BE: outbound         | [p4pa-io-notification](https://github.com/pagopa/p4pa-io-notification/tree/v1.2.0)       | v1.2.0   | [ghcr.io/pagopa/p4pa-io-notification:v1.2.0](https://github.com/pagopa/p4pa-io-notification/pkgs/container/p4pa-io-notification/831942885?tag=v1.2.0)          | [link](https://github.com/pagopa/p4pa-io-notification/releases/tag/v1.2.0)    |
| BE: outbound         | [p4pa-pdnd-services](https://github.com/pagopa/p4pa-pdnd-services/tree/v1.0.0)           | v1.0.0   | [ghcr.io/pagopa/p4pa-pdnd-services:v1.0.0](https://github.com/pagopa/p4pa-pdnd-services/pkgs/container/p4pa-pdnd-services/831935320?tag=v1.0.0)                | [link](https://github.com/pagopa/p4pa-pdnd-services/releases/tag/v1.0.0)      |
| BE: outbound         | [p4pa-send-notification](https://github.com/pagopa/p4pa-send-notification/tree/v1.0.0)   | v1.0.0   | [ghcr.io/pagopa/p4pa-send-notification:v1.0.0](https://github.com/pagopa/p4pa-send-notification/pkgs/container/p4pa-send-notification/831969945?tag=v1.0.0)    | [link](https://github.com/pagopa/p4pa-send-notification/releases/tag/v1.0.0)  |
| BE: domain           | [p4pa-organization](https://github.com/pagopa/p4pa-organization/tree/v1.0.0)             | v1.0.0   | [ghcr.io/pagopa/p4pa-organization:v1.0.0](https://github.com/pagopa/p4pa-organization/pkgs/container/p4pa-organization/831936415?tag=v1.0.0)                   | [link](https://github.com/pagopa/p4pa-organization/releases/tag/v1.0.0)       |
| BE: domain           | [p4pa-debt-positions](https://github.com/pagopa/p4pa-debt-positions/tree/v1.0.1)         | v1.0.1   | [ghcr.io/pagopa/p4pa-debt-positions:v1.0.1](https://github.com/pagopa/p4pa-debt-positions/pkgs/container/p4pa-debt-positions/832064349?tag=v1.0.1)             | [link](https://github.com/pagopa/p4pa-debt-positions/releases/tag/v1.0.1)     |
| BE: domain           | [p4pa-classification](https://github.com/pagopa/p4pa-classification/tree/v1.0.0)         | v1.0.0   | [ghcr.io/pagopa/p4pa-classification:v1.0.0](https://github.com/pagopa/p4pa-classification/pkgs/container/p4pa-classification/832034344?tag=v1.0.0)             | [link](https://github.com/pagopa/p4pa-classification/releases/tag/v1.0.0)     |
| BE: domain           | [p4pa-process-executions](https://github.com/pagopa/p4pa-process-executions/tree/v1.0.0) | v1.0.0   | [ghcr.io/pagopa/p4pa-process-executions:v1.0.0](https://github.com/pagopa/p4pa-process-executions/pkgs/container/p4pa-process-executions/831957823?tag=v1.0.0) | [link](https://github.com/pagopa/p4pa-process-executions/releases/tag/v1.0.0) |
| BE: domain           | [p4pa-registries](https://github.com/pagopa/p4pa-registries/tree/v1.0.0)                 | v1.0.0   | [ghcr.io/pagopa/p4pa-registries:v1.0.0](https://github.com/pagopa/p4pa-registries/pkgs/container/p4pa-registries/831757304?tag=v1.0.0)                         | [link](https://github.com/pagopa/p4pa-registries/releases/tag/v1.0.0)         |
| BE: batch            | [p4pa-iam-sync](https://github.com/pagopa/p4pa-iam-sync/tree/v1.0.0)                     | v1.0.0   | [ghcr.io/pagopa/p4pa-iam-sync:v1.0.0](https://github.com/pagopa/p4pa-iam-sync/pkgs/container/p4pa-iam-sync/831902657?tag=v1.0.0)                               | [link](https://github.com/pagopa/p4pa-iam-sync/releases/tag/v1.0.0)           |
| BE: batch            | [p4pa-workflow-hub](https://github.com/pagopa/p4pa-workflow-hub/tree/v1.0.0)             | v1.0.0   | [ghcr.io/pagopa/p4pa-workflow-hub:v1.0.0](https://github.com/pagopa/p4pa-workflow-hub/pkgs/container/p4pa-workflow-hub/832067624?tag=v1.0.0)                   | [link](https://github.com/pagopa/p4pa-workflow-hub/releases/tag/v1.0.0)       |
| BE: batch            | [p4pa-workflow-worker](https://github.com/pagopa/p4pa-workflow-worker/tree/v1.0.0)       | v1.0.0   | [ghcr.io/pagopa/p4pa-workflow-worker:v1.0.0](https://github.com/pagopa/p4pa-workflow-worker/pkgs/container/p4pa-workflow-worker/831939655?tag=v1.0.0)          | [link](https://github.com/pagopa/p4pa-workflow-worker/releases/tag/v1.0.0)    |

#### 📍 Analytics

| Tier        | Repository                                                                                             | Versione | Container Image                                                                                                                                                                     | Release Notes                                                                        |
|-------------|--------------------------------------------------------------------------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| BE: inbound | [p4pa-superset](https://github.com/pagopa/p4pa-superset/tree/v1.0.0)                                   | v1.0.0   | [ghcr.io/pagopa/p4pa-superset:v1.0.0](https://github.com/pagopa/p4pa-superset/pkgs/container/p4pa-superset/850141249?tag=v1.0.0)                                                    | [link](https://github.com/pagopa/p4pa-superset/releases/tag/v1.0.0)                  |
| BE: batch   | [p4pa-analytics-data-ingestion](https://github.com/pagopa/p4pa-analytics-data-ingestion/tree/v1.0.0)   | v1.0.0   | [ghcr.io/pagopa/p4pa-analytics-data-ingestion:v1.0.0](https://github.com/pagopa/p4pa-analytics-data-ingestion/pkgs/container/p4pa-analytics-data-ingestion/850201230?tag=v1.0.0)    | [link](https://github.com/pagopa/p4pa-analytics-data-ingestion/releases/tag/v1.0.0)  |
| BE: batch   | [p4pa-analytics-data-processing](https://github.com/pagopa/p4pa-analytics-data-processing/tree/v1.0.0) | v1.0.0   | [ghcr.io/pagopa/p4pa-analytics-data-processing:v1.0.0](https://github.com/pagopa/p4pa-analytics-data-processing/pkgs/container/p4pa-analytics-data-processing/850172972?tag=v1.0.0) | [link](https://github.com/pagopa/p4pa-analytics-data-processing/releases/tag/v1.0.0) |

#### 📍 Cittadino

| Tier        | Repository                                               | Versione | Container Image                                                                                                | Release Notes                                                 |
|-------------|----------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| FE          | [arpu-fe](https://github.com/pagopa/arpu-fe/tree/v1.5.0) | v1.5.0   | -                                                                                                              | [link](https://github.com/pagopa/arpu-fe/releases/tag/v1.5.0) |
| BE: inbound | [arpu-be](https://github.com/pagopa/arpu-be/tree/v1.7.0) | v1.7.0   | [ghcr.io/pagopa/arpu-be:v1.7.0](https://github.com/pagopa/arpu-be/pkgs/container/arpu-be/832756257?tag=v1.7.0) | [link](https://github.com/pagopa/arpu-be/releases/tag/v1.7.0) |

---
