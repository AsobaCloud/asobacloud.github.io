---
title: "Architecture"
layout: default
nav_order: 2
parent: "Edge Deployment"
---

# Edge Architecture

The Ona Platform edge stack runs entirely on a single Ubuntu 22.04 machine. Docker Compose runs the core stack. Platform Health and optional interactive JupyterLab run as host systemd services. There are no cloud dependencies — no AWS, no external APIs except for the optional Huawei FusionSolar and Visual Crossing integrations.

---

## High-Level Architecture

<img src="{{ site.baseurl }}/assets/images/edge-platform-architecture.svg" alt="Ona Platform high-level architecture — containers, storage, and external systems" style="max-width: 100%; height: auto; display: block; margin: 1.5rem 0;" />

## Four Operational Flows

| Flow | Path |
|---|---|
| **Training pipeline** | PostgreSQL telemetry → `lstm-prep` (45+ features) → `lstm-train` (Gate 4 auto-promote) → `anomaly-train` (JEPA) → local artifact store |
| **Nowcast ingestion** | Huawei API → `huaweiRealTime` → PostgreSQL → `anomalyModel` → OODA detection event |
| **Weather refresh** | Visual Crossing → `weatherCache` → artifact store (every 15 minutes) |
| **Forecast generation** | API call → `forecastingApi` → load model + weather → 30-day LSTM inference → kWh forecast |

## Platform Data Flow

<img src="{{ site.baseurl }}/assets/images/edge-platform-data-flow.svg" alt="Ona Platform data flow — edge deployment container interactions" style="max-width: 100%; height: auto; display: block; margin: 1.5rem 0;" />

---

The diagram shows the core Compose data plane. The opt-in notebook runner also runs in Compose and writes status to the host-mounted workspace. Host services provide interactive authoring through JupyterLab and display notebook status through Platform Health. See [Notebook Service](./notebooks) for the operator procedure.

## Service Reference

| Service | Container | Port | Role |
|---|---|---|---|
| **nginx** | ona-nginx | 80 | Edge proxy + web UI |
| **terminalApi** | ona-terminal-api | 8001 | OODA workflow, nowcast, assets, detections |
| **forecastingApi** | ona-forecasting-api | 8002 | LSTM/TCN forecast inference |
| **pvInsightService** | ona-pvinsight | 8003 | Agentic retrieval loop over pgvector O&M chunks and Nehanda LLM synthesis (`POST /analyze`) |
| **weatherCache** | ona-weather-cache | 8004 | Weather ingest and 15-min cache |
| **anomalyModelService** | ona-anomaly-model | 8005 | JEPA world model anomaly detection |
| **solarResourceService** | ona-solar-resource | 8006 | P50/P90 PSH yield estimation |
| **listHuaweiCustomers** | ona-list-huawei-customers | 8007 | Huawei customer/plant discovery |
| **gapDetectionService** | ona-gap-detection | 8008 | Telemetry gap scanning |
| **dataStandardizationService** | ona-data-standardization | 8009 | CSV → normalized total_load.csv |
| **assetIntelligenceService** | ona-asset-intelligence | 8010 | KPI rollups, soiling, prognostics |
| **huaweiRealTime** | ona-huawei-realtime | 8011 | Live Huawei inverter ingest |
| **huaweiHistorical** | ona-huawei-historical | 8012 | Historical Huawei backfill |
| **userManagement** | ona-user-management | 8013 | Auth, RBAC, JWT, MFA |
| **postgres** | ona-postgres | 5432 | PostgreSQL — telemetry, control, auth, RAG |
| **redis** | ona-redis | 6379 | TTL cache, session storage |
| **Platform Health** | Host systemd (`ona-platform-health`) | 3000 | Host hardware metrics, container health, training runs, and managed notebook status |
| **lstm-prep** | ona-lstm-prep | — | One-shot: feature engineering + sequences |
| **lstm-train** | ona-lstm-train | — | One-shot: LSTM/TCN model training |
| **anomaly-model-train** | ona-anomaly-model-train | — | One-shot: JEPA world model training |
| **notebook-execution** | ona-notebook-execution | — | Opt-in, one-shot notebook runner |
| **JupyterLab** | Host systemd | 8888 (loopback) | Optional interactive notebook authoring |

`lstm-prep`, `lstm-train`, and `anomaly-model-train` are started with `--profile ml-train`. They run to completion and exit.

---

## Data Planes

| Data Type | Store | Key Env Var |
|---|---|---|
| 5-min kWh telemetry | PostgreSQL `ona_telemetry` | `TELEMETRY_BACKEND=postgres` |
| Customers, assets, detections | PostgreSQL `ona_control` | `CONTROL_PLANE_BACKEND=postgres` |
| Users, roles, groups, audit | PostgreSQL `ona_auth` | `AUTH_BACKEND=postgres` |
| RAG embeddings | PostgreSQL + pgvector `pvinsight` | — |
| ML artifacts, model tarballs, weather | Local filesystem volume | `ARTIFACT_BACKEND=local`, `ARTIFACT_LOCAL_ROOT=/var/ona/artifacts` |
| TTL cache, sessions | Redis | — |

Shared utility modules (`control_store.py`, `telemetry_store.py`, `artifact_store.py`) live at `services/base/utils/` and are copied into service containers at install time.

---

## FastAPI Wrapper Pattern

On AWS cloud the platform services run as Lambda functions. On edge, each Lambda handler is wrapped in a lightweight FastAPI `server.py` that exposes it as an HTTP service on a fixed port:

![Uvicorn passes an HTTP request to the FastAPI wrapper, which builds a proxy event for the shared Lambda handler.]({{ '/assets/images/edge-fastapi-wrapper.svg' | relative_url }})

Uvicorn serves the FastAPI wrapper. The wrapper translates HTTP requests into the API Gateway proxy event format and calls the shared Lambda handler in `app.py`.

The SDK's `ONA_MODE=edge` setting takes advantage of this: instead of invoking Lambda via boto3, the SDK sends HTTP POST requests directly to the service ports. See [SDK Edge Mode](./sdk) for details.

---

## Model Observatory

The terminal API exposes `POST /terminal/model-observatory` to surface the promoted production model and its backtest metrics from the local artifact store. The response includes the production model ID, any challenger models, and historical evaluation windows — available on edge without any cloud connectivity.

```python
obs = client.terminal.get_model_observatory(customer_id="Sibaya")
print(obs["production_model_id"])
# e.g. "lstm_sibaya_v3"
for m in obs["challengers"]:
    print(m["model_id"], "R²:", m["r2"], "nRMSE:", m["nrmse"])
```

```javascript
const obs = await sdk.terminal.getModelObservatory({ customer_id: 'Sibaya' });
console.log(obs.production_model_id);
```

---

## Memory Management

The training CLI automatically stops non-essential containers before ML operations and restarts them afterward:

| Operation | Memory Required |
|---|---|
| Forecast inference | ~3.5 GB |
| Data preparation (prep) | ~6 GB |
| Model training (train) | ~7 GB |

Manual stop before training if needed:

```bash
docker compose stop ona-pvinsight ona-anomaly-model ona-huawei-realtime ona-huawei-historical
```

---

## Next Steps

- [Training CLI](./training-cli) — train site-specific LSTM and JEPA models
- [Security](./security) — auth model and network isolation
- [SDK Edge Mode](./sdk) — connect the Python and JavaScript SDKs
