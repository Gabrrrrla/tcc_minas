# MINAS — Multi-Agent Intent-Driven Network Analytics and Slicing

Undergraduate thesis (Computer Science, UNISINOS).  
Advisor: Prof. Dr. Cristiano Bonato Both.

MINAS is a multi-agent system that translates operator intents expressed in natural language into 5G network slice configuration, covering both the core network and the radio access. An orchestrator decomposes each intent into directives for a core agent (CN-NSSMF) and a radio agent (RAN-NSSMF), coordinated via MCP. Deterministic guardrails validate every tool call; RAG grounds interpretation in curated 3GPP spec excerpts; a NWDAF predicts slice load; and deterministic code (not the model) activates and reverts windowed intents.

---

## Architecture

```
Operator (natural language)
        │  POST /intent
        ▼
┌─────────────────────┐      RAG (3GPP excerpts)
│    Orchestrator     │  ←   LLM + ReAct + tool-calling (MCP client)
│  + scheduler (code) │
└──────┬──────────────┘
       │ directives via MCP (streamable HTTP)
  ┌────┴─────────┐
  ▼              ▼
CN-NSSMF       RAN-NSSMF      ← MCP servers; each directive runs its own ReAct loop
(core)         (radio)
  │  │  NWDAF (RandomForest, Nnwdaf_AnalyticsInfo)
  │  │
  │  └─ ENFORCEMENT_MODE=real ─┐
  ▼                            ▼
upf-shaper (tc on UPF)      gnb_slicer (sched_cfg + gNB restart)
Open5GS (Docker)            srsRAN Project (lab host) ── physical RU
```

Coordination between the orchestrator and domain agents uses **MCP** (Model Context Protocol): each domain agent is an MCP server that exposes its directives as tools, and the orchestrator discovers them dynamically as a client. The NWDAF uses HTTP, modelling the 3GPP `Nnwdaf_AnalyticsInfo` interface (TS 23.288 / TS 29.520).

**Two slices:**
- `SST=1` (eMBB, DNN `internet`, UEs on 10.45.0.0/16, TUN `ogstun`) — streaming / UC2
- `SST=2` (URLLC, DNN `slice2`, UEs on 10.46.0.0/16, TUN `ogstun2`) — mission-critical / UC1

---

## Use cases

### UC1 — Proactive resource adjustment (SST=2)
An open-ended intent ("keep 6 Mbps guaranteed on the URLLC slice"). The CN-NSSMF monitor polls the NWDAF every 30 s with a 60 s horizon. If predicted demand exceeds the active guarantee by more than 10 %, it notifies the orchestrator, which raises the guarantee in both domains to prediction × 1.1, or marks the intent `degraded` if the RAN cannot accommodate it.

### UC2 — Scheduled QoS policy (SST=1)
A windowed intent ("20 Mbps on the streaming slice from 18:00 to 22:00"). The orchestrator records the intent as `scheduled`; at `window_start` the scheduler sends both directives (CN-NSSMF sets the QoS policy, RAN-NSSMF reserves PRBs); at `window_end` both are reverted. Activation and reversion are performed by code, not the model.

---

## Repository structure

```
tcc_minas/
├── docker-compose.yml          # Full stack (Open5GS + monitoring + database + agents)
├── docker-compose.lab.yml      # Lab overlay: GTP-U over bridge, UE NAT,
│                               #   real collector, upf-shaper, ENFORCEMENT_MODE=real
├── requirements.txt            # Python dependencies for the agents
├── env.example                 # Environment variables (copy to .env)
│
├── open5gs/                    # 5G Core configuration
│   ├── amf.yaml                # SST=1 + SST=2, TAC=1, PLMN 00101
│   ├── smf.yaml                # DNN internet (10.45.0.0/16) + slice2 (10.46.0.0/16)
│   ├── upf.yaml                # ogstun + ogstun2, advertise 127.0.0.1
│   ├── upf.lab.yaml            # same, advertise 10.11.0.22 (gNB on host, via bridge)
│   ├── amf.lab.yaml            # lab: S-NSSAI with SD (SST 1/SD 111111, SST 2/SD 222222)
│   ├── nssf.lab.yaml           # lab: same S-NSSAIs with SD
│   └── nrf/scp/ausf/udm/udr/pcf/nssf/bsf.yaml
│
├── srsran/
│   └── gnb.yaml                # gNB skeleton; in the lab the template is gnb.lab.yaml
│                               #   (not versioned), derived from the lab configuration
│
├── agents/
│   ├── schema.sql              # PostgreSQL schema
│   ├── migrations/             # ALTERs for existing databases (schema.sql only runs on a new volume)
│   ├── Dockerfile              # Single agent image (minas-agent:local; build context = repo root)
│   ├── db.py                   # Shared PostgreSQL connection (thread-safe, autocommit)
│   ├── timeutil.py             # Operator timezone (MINAS_TZ): "now" in prompt, tz-naive = local
│   ├── react.py                # Ollama client + shared ReAct loop
│   ├── guardrails.py           # Deterministic parameter validation (pre-dispatch, all agents)
│   ├── mcp_common.py           # MCP client helpers (list_remote_tools / call_remote_tool)
│   ├── enforcement.py          # Real enforcement client (push_core → upf-shaper, push_ran → gnb_slicer)
│   ├── enforcers/
│   │   ├── upf_shaper.py       # UPF sidecar: per-slice DL rate limit via tc tbf (port 9300)
│   │   ├── gnb_slicer.py       # gNB host: min_prb_policy_ratio per slice + restart (port 8010)
│   │   └── Dockerfile          # upf-shaper image
│   ├── orchestrator/
│   │   ├── main.py             # HTTP (POST /intent, POST /event) + CLI + RAG + system prompt; MCP client
│   │   ├── tools.py            # 3 local tools + MCP discovery + dedup + scheduling
│   │   ├── scheduler.py        # Windows (UC2): activate, revert, and clean up failed intents with residue
│   │   └── sla_monitor.py      # Samples SLA of active intents → sla_samples / events
│   ├── cn-nssmf/
│   │   ├── main.py             # MCP server :8001/mcp: apply_qos/revert_qos/query_nwdaf/check_sla
│   │   ├── tools.py            # 5 internal tools (ReAct) + dispatcher
│   │   ├── monitor.py          # UC1 proactive: polls NWDAF and notifies orchestrator (POST /event)
│   │   └── nwdaf_client.py     # NWDAF client (TS 23.288); falls back to mock if unavailable
│   ├── ran-nssmf/
│   │   ├── main.py             # MCP server :8002/mcp: apply_resources/revert_resources/check_sla
│   │   └── tools.py            # 5 internal tools (ReAct) + dispatcher + admission control
│   ├── monolithic/
│   │   └── main.py             # Baseline: single ReAct agent with all 13 tools (:8010)
│   ├── nwdaf/
│   │   ├── main.py             # Flask POST /analytics; real RandomForest for SLICE_LOAD_LEVEL
│   │   ├── dataset.py          # Shared lag windows (service and RQ4)
│   │   └── benchmark_rq4.py    # RF vs GBM vs LSTM (+ baselines) offline over core_kpis (RQ4)
│   ├── rag/
│   │   ├── corpus.py           # 35 curated excerpts (TS 23.501/23.288/28.312/38.300/28.552 + ReAct/MCP)
│   │   └── retriever.py        # bge-small-en-v1.5 embeddings; top 3 with cosine similarity ≥ 0.35
│   ├── benchmark/              # Benchmark scripts, probes, baseline, and figures (see section below)
│   └── collector/              # core_kpis + ran_kpis sampler (prometheus | synthetic | o1 | mock)
│       ├── main.py             # Collection loop → INSERT core_kpis / ran_kpis
│       ├── synth.py            # Synthetic traffic with temporal structure (daily cycle + AR(1) + bursts)
│       ├── backfill_synthetic.py # Generates days of synthetic history into a dedicated database
│       └── o1_client.py        # O1/NETCONF gNB interface stub
│
├── scripts/
│   ├── provision.js            # Registers UE1 (SST=1+2) and UE2 (SST=2) in MongoDB
│   ├── provision.lab.js        # Same, with lab SD; real SIM cards come from sims.lab.js
│   ├── sims.lab.example.js     # Template for sims.lab.js (real IMSI/K/OPc, NOT versioned)
│   ├── lab_install.sh          # Lab server setup (packages, .env, Ollama, Docker images)
│   ├── ue_traffic.py           # DL TCP traffic to UEs via mobile browser + per-second log
│   ├── inspect.js              # Query subscriber in MongoDB
│   ├── lab_preflight.sh        # Host checks BEFORE bringing up the stack (SCTP, ports, subnets, Ollama, CPU, NTP)
│   ├── lab_smoke.sh            # Smoke test AFTER bringing up (containers, health, enforcement, Prometheus, KPIs)
│   ├── lab_collect.sh          # Saves all experiment data to lab-data/<ts>_<label>/
│   └── gnb_restart.sh          # Restarts the gNB from the config generated by gnb_slicer
│
└── monitoring/
    ├── prometheus.yml          # Scrape: AMF, SMF, UPF (:9090) + upf-netdev (:9100, TUN per slice)
    └── grafana/provisioning/datasources/prometheus.yml
```

Not versioned (`.gitignore`): `tcc1/`, `tcc2/` (thesis text), `agents/benchmark/results/`, `lab-data/`, and working `.md` files at the root.

---

## Docker services

| Container | Image | IP | Exposed port |
|---|---|---|---|
| mongodb | mongo:4.4 | 10.11.0.2 | — |
| nrf / ausf / udm / udr / pcf / bsf / nssf / scp | gradiant/open5gs:2.6.4 | 10.11.0.10–17 | — |
| amf | gradiant/open5gs:2.6.4 | 10.11.0.20 | **38412/sctp** |
| smf | gradiant/open5gs:2.6.4 | 10.11.0.21 | — |
| upf | gradiant/open5gs:2.6.4 | 10.11.0.22 | **2152/udp** |
| upf-netdev | prom/node-exporter:v1.8.2 | (upf network) | — |
| webui | gradiant/open5gs-webui:2.6.4 | 10.11.0.30 | 3000 |
| postgres | postgres:16-alpine | 10.11.0.40 | 5432 |
| prometheus | prom/prometheus:v2.53.0 | 10.11.0.50 | 9090 |
| grafana | grafana/grafana:11.1.0 | 10.11.0.51 | 3001 |
| orchestrator | build `agents/Dockerfile` | 10.11.0.55 | 8000 |
| cn-nssmf | build `agents/Dockerfile` | 10.11.0.60 | 8001 |
| collector | build `agents/Dockerfile` | 10.11.0.61 | — |
| ran-nssmf | build `agents/Dockerfile` | 10.11.0.62 | 8002 |
| nwdaf | build `agents/Dockerfile` | 10.11.0.63 | 8080 |

With the `docker-compose.lab.yml` overlay only:

| Container | Description | IP / port |
|---|---|---|
| upf-shaper | Sidecar on the `upf` network (`NET_ADMIN`), `agents/enforcers/upf_shaper.py` | upf:9300 |

`gnb_slicer.py` is not a container: it runs natively on the gNB host (port 8010), because srsRAN runs outside Docker.

---

## Running

### Prerequisites
- Docker and Docker Compose
- Ollama running on the host (or on another machine via `OLLAMA_URL`) with `qwen2.5:7b`
- Python 3.11+ on the host for benchmark scripts

### Benchmark mode (no radio, mock enforcement)

```bash
git clone <repo-url> && cd tcc_minas
cp env.example .env          # OLLAMA_URL, MINAS_MODEL, MINAS_TZ
docker compose up -d
docker compose logs -f amf        # AMF initialize...OK
docker compose logs provision     # Subscriber ...001 provisioned
curl localhost:8000/health
```

Without a gNB, set `CORE_SOURCE=synthetic` and `RAN_SOURCE=synthetic` in `.env` (the default `prometheus` source only has data when UEs are generating traffic). With `ENFORCEMENT_MODE` unset (or `mock`), agents decide, validate, and record, but nothing is written to the network.

| Interface | URL | Credentials |
|---|---|---|
| Open5GS WebUI | http://localhost:3000 | admin / 1423 |
| Grafana | http://localhost:3001 | admin / minas |
| Prometheus | http://localhost:9090 | — |

### Lab mode (srsRAN + real UEs, real enforcement)

**One-time setup on the lab server** (does not start anything or touch the gNB/core):

```bash
git clone https://github.com/Gabrrrrla/tcc_minas && cd tcc_minas
bash scripts/lab_install.sh     # packages, SCTP, lab .env, Ollama + qwen2.5:7b, Docker images
nano scripts/sims.lab.js        # IMSI/K/OPc for the 2 SIM cards (file outside git)
bash scripts/lab_preflight.sh   # checks the host
```

`lab_install.sh` ends with a summary of failures and warnings; it can be re-run after fixing issues.

srsRAN runs **outside Docker** (DPDK), on the same physical server, and communicates with the core directly over the `minas-net` bridge without NAT:

```
gNB (host) ──N2/SCTP──> AMF 10.11.0.20:38412      (gNB bind: 10.11.0.1, bridge gateway)
gNB (host) <─N3/GTP-U─> UPF 10.11.0.22:2152       (open5gs/upf.lab.yaml advertises this IP)
```

Setup steps:

1. `bash scripts/lab_preflight.sh` — checks the host (SCTP, ports, subnets, Ollama, CPU isolation, NTP).
2. Create the gNB template (`srsran/gnb.lab.yaml`, not versioned) from the lab config, with `amf.addr 10.11.0.20`, `bind_addr 10.11.0.1`, N3 also on `10.11.0.1`, and PLMN/TAC/S-NSSAI (with SD) matching `open5gs/amf.lab.yaml`. Real IMSI/K/OPc in `scripts/sims.lab.js` (not versioned; template at `scripts/sims.lab.example.js`), read by `provision.lab.js`.
3. Start `gnb_slicer.py` on the gNB host (see [Real enforcement](#real-enforcement)).
4. Set in `.env`: `ENFORCEMENT_MODE=real` (default in the overlay), `GNB_SLICER_URL`, `ENFORCEMENT_TIMEOUT_S` greater than the gNB restart time, and `RAN_PRB_TOTAL`/`RAN_MBPS_PER_PRB` for the cell (lab: 100 MHz, SCS 30 kHz = 273 PRB; measured Mbps/PRB = 2.67).
5. Bring up:
   ```bash
   docker compose build
   docker compose -f docker-compose.yml -f docker-compose.lab.yml build upf-shaper
   docker compose -f docker-compose.yml -f docker-compose.lab.yml up -d
   ```
6. gNB → NG Setup in the AMF log → UEs → PDU sessions on both slices. For traffic, nothing is installed on the phones. `ue_traffic.py` runs on the server, listens on `10.11.0.1:8090` (the MINAS bridge, never the public IP), and each phone opens its page in a browser (`http://10.11.0.1:8090/A`, `/B`). The page pulls an endless TCP download at the requested rate, discards the bytes, and reports received throughput per second. The log is timestamped by the server:
   ```bash
   python3 scripts/ue_traffic.py --find                                    # UE IPs from SMF log
   python3 scripts/ue_traffic.py --ue A --ue B --duration 900 --label e2-rep1
   ```
   The host firewall must accept TCP from `10.11.0.0/24` on port 8090 (same rule as `:8010` for the slicer). The script tests this from inside the UPF on startup.
7. `SHAPER_WRITE_TEST=1 bash scripts/lab_smoke.sh` → 0 FAIL.
8. After each experiment: `bash scripts/lab_collect.sh <label> [minutes]`.

The LLM must not compete for CPU with the gNB: run it on GPU, or on a separate machine (`OLLAMA_URL`). Without `isolcpus` on the gNB cores, pin the containers to the remaining cores after bringing up: `docker update --cpuset-cpus <free-cores> $(docker ps -q)`.

---

## Agents

Agents use **Ollama** as a local inference server, with no external APIs.

```bash
ollama serve
ollama pull qwen2.5:7b     # MINAS default model
```

### Model selection

The model is chosen via `MINAS_MODEL`. The benchmark (5 rounds, 240 executions per condition) compared three models up to 8 B parameters:

| Model | Valid intents fulfilled | Notes |
|---|---|---|
| `qwen2.5:7b` | 88 % (77 % also checking core GBR) | The only one that drove the loop across both domains; **default** |
| `llama3.1:8b` | 51 % | Completes windowed intents, almost never UC1 |
| `otel-llm-e4b-it` | 0 % | Telecom-specialised; zero tool calls in 240 executions |

**OTel-LLM-E4B-IT.** The [OTel-LLM](https://huggingface.co/collections/farbodtavakkoli/otel-llm) series is fine-tuned on 3GPP/O-RAN/ETSI/ITU specs in a question + retrieved context + answer format. Without RAG, the model abstained ("Answer not found in the retrieved context"); with RAG, it generated fluent answers without calling any tools. The model card itself notes the training contains no tool-calling examples. To reproduce, models are distributed as PyTorch `.bin` files and must be converted to GGUF (check the ready-made quantisations under `inference/ollama` in the OTel repository first):

```bash
huggingface-cli download farbodtavakkoli/OTel-LLM-E4B-IT --local-dir otel-e4b   # ~31.5 GB
git clone https://github.com/ggml-org/llama.cpp && pip install -r llama.cpp/requirements.txt
python llama.cpp/convert_hf_to_gguf.py otel-e4b --outfile otel-e4b-f16.gguf --outtype f16
./llama-quantize otel-e4b-f16.gguf otel-e4b-q4_k_m.gguf Q4_K_M    # binary from a llama.cpp release
printf 'FROM ./otel-e4b-q4_k_m.gguf\n' | ollama create otel-llm-e4b-it -f -
```

### Orchestrator (`agents/orchestrator/`)

Receives the intent and drives the ReAct loop. Service mode (`python main.py`, port 8000) or CLI (`python main.py "<intent>"`, without background threads).

```bash
curl -X POST localhost:8000/intent -H 'content-type: application/json' \
  -d '{"intent": "Guarantee 20 Mbps on the streaming slice (SST=1) from 18:00 to 22:00 tomorrow."}'
```

**Tools.** Local: `record_intent`, `get_sla_status`, `update_intent_status`. Domain tools discovered via MCP and presented with an agent prefix: `cn_nssmf_apply_qos` / `cn_nssmf_revert_qos` / `cn_nssmf_query_nwdaf` / `cn_nssmf_check_sla` (`http://cn-nssmf:8001`) and `ran_nssmf_apply_resources` / `ran_nssmf_revert_resources` / `ran_nssmf_check_sla` (`http://ran-nssmf:8002`).

**Deterministic rules:**
- *Time and timezone:* every intent reaches the LLM prefixed with the current date/time in `MINAS_TZ` (default `America/Sao_Paulo`); timezone-naive times are interpreted as local.
- *Scheduling:* an intent whose window starts in the future (more than `ACTIVATION_GRACE_SECONDS`, 60 s) is recorded as `scheduled`, and `*_apply_*` calls for it are blocked in code.
- *Final status:* derived from the structured status returned by both domains, not from the model's response. If one domain fails, or if only one was invoked, both are reverted and the intent is marked `failed`.
- *Dedup:* a request identical to one received in the last 2 minutes does not create a new intent; `reverted` or `failed` intents do not block a fresh request.

**Scheduler (`scheduler.py`)**, runs every `SCHEDULER_INTERVAL_SECONDS` (15 s):
- *Activation:* at `window_start`, sends both directives via MCP and marks the intent `applied`/`degraded`/`failed`; if one side fails, the other is undone. A window that closes without activation: both domains are reverted and the intent is marked `failed`.
- *Reversion:* at `window_end`, calls `revert_qos`/`revert_resources` (deterministic, no LLM); marks `reverted` only when both confirm, otherwise retries.
- *Cleanup:* a `failed` intent that still has an active policy or allocation is reverted on each cycle.

**UC1 events (`POST /event`):** the CN-NSSMF monitor notifies when the NWDAF predicts demand above the guarantee. The endpoint returns 202 and, in the background, the LLM receives a `## Event` message to raise the guarantee to prediction × (1 + `UC1_HEADROOM`). If the RAN can only partially accommodate the request, the intent is marked `degraded` and a `sla_violation_predicted` event is recorded (cross-slice redistribution is not implemented).

**SLA monitor (`sla_monitor.py`):** every 30 s records the observed throughput of each slice with an active intent in `sla_samples`; after 3 consecutive samples below the guarantee, a `sla_violation` event is generated. Only meaningful when traffic is offered at the target rate.

### CN-NSSMF (`agents/cn-nssmf/`)

Core network agent. MCP server (`:8001/mcp`) with directives `apply_qos`, `revert_qos`, `query_nwdaf`, and `check_sla`; each call runs its own ReAct loop over internal tools:

| Tool | What it does |
|---|---|
| `query_nwdaf` | Analytics from the NWDAF via `Nnwdaf_AnalyticsInfo`; real for `SLICE_LOAD_LEVEL`, mock for others or if the NWDAF is unavailable |
| `configure_qos` | Sets the slice 5QI/GBR/MBR and records it in `policies`. With `ENFORCEMENT_MODE=real`, applies the DL rate limit on the UPF (MBR = GBR) before recording. 5QI/GBR are not provisioned in PCF/SMF |
| `revert_qos` | Restores the previous configuration (deterministic when called via MCP) |
| `get_core_kpis` | Most recent core telemetry for the slice |
| `record_policy` | Supplements a policy already in force; does not create a new policy |

Inside an `apply_qos` directive, the GBR is fixed in code to the intent target: if the orchestrator did not pass the target, the CN-NSSMF reads it from the intent, and `configure_qos` rejects any different GBR (disabled with `GUARDRAILS_ENABLED=false`).

**UC1 monitor (`monitor.py`):** polls the NWDAF every `UC1_POLL_SECONDS` (30 s) for the most recent open-ended intent on each slice in `UC1_SLICES` (default `2`). If predicted demand exceeds the guarantee + `UC1_MARGIN` (10 %), records `predicted_exhaustion` and notifies the orchestrator. Mock predictions or stale data never trigger an alert; at most one event per intent every `UC1_COOLDOWN_SECONDS` (300 s). `UC1_ENABLED=false` disables it (recommended during benchmarking).

### RAN-NSSMF (`agents/ran-nssmf/`)

Radio agent. MCP server (`:8002/mcp`) with `apply_resources`, `revert_resources`, and `check_sla`:

| Tool | What it does |
|---|---|
| `get_ran_kpis` | Aggregates the last ~30 s of `ran_kpis` for the slice |
| `get_slice_load` | Slice load index (computed and persisted if stale) |
| `estimate_capacity` | PRBs required for the target and whether they fit: cell capacity minus current usage and other slices' reservations |
| `allocate_prb` | Reserves PRBs for the slice and records in `ran_allocations`; if the target does not fit, allocates what is available and returns `degraded`. With `ENFORCEMENT_MODE=real`, sends the reservation to `gnb_slicer` before recording |
| `revert_prb` | Restores the previous allocation (deterministic when called via MCP) |

Cell model via env: `RAN_PRB_TOTAL` (default 51 = 20 MHz with SCS 30 kHz) and `RAN_MBPS_PER_PRB` (default 0.40), giving 20.4 Mbps. For the lab cell (100 MHz, SCS 30 kHz = 273 PRB, Liteon RU), the measured capacity was **730 Mbps (average) / 904 Mbps (peak)**, corresponding to **RAN_MBPS_PER_PRB = 2.67**; set this value in `.env` for lab runs.

### Monolithic baseline (`agents/monolithic/`)

A single ReAct agent with all 13 tools from the three agents, the same model, RAG, guardrails, and status/scheduling rules; only the structure changes (no directive decomposition, no MCP). Same `POST /intent` contract as the orchestrator, on port 8010. Startup instructions are in the docstring of `agents/monolithic/main.py`.

### NWDAF (`agents/nwdaf/`)

Analytics microservice (not a ReAct agent), called by the CN-NSSMF's `query_nwdaf`. `POST /analytics` in the `Nnwdaf_AnalyticsInfo` format:

```bash
curl -X POST localhost:8080/analytics -H 'content-type: application/json' \
  -d '{"analytics_id": "SLICE_LOAD_LEVEL", "sst": 2, "horizon_seconds": 60}'
```

| `analytics_id` | Implementation |
|---|---|
| `SLICE_LOAD_LEVEL` | Real: `RandomForestRegressor` (100 trees, depth 6) trained on demand over the most recent `core_kpis.thp_dl_mbps` samples for the slice (5 lags, 10 s intervals), predicting `horizon_seconds` ahead |
| `NF_LOAD` / `USER_DATA_CONGESTION` / `ABNORMAL_BEHAVIOUR` | Mock |

Falls back to mock with a `reason` field if history is short or stale (`NWDAF_MAX_STALENESS_S`, 120 s). Variables: `NWDAF_N_LAGS` (5), `NWDAF_HISTORY_LIMIT` (500), `NWDAF_MIN_TRAINING_ROWS` (5 in service, 20 in RQ4), `NWDAF_SLICE_CAPACITY_MBPS` (default `RAN_PRB_TOTAL × RAN_MBPS_PER_PRB`).

### Collector (`agents/collector/`)

Records one row per slice in `core_kpis` and `ran_kpis` every `COLLECT_INTERVAL` (10 s).

| Source | `core_kpis` | `ran_kpis` | Description |
|---|:---:|:---:|---|
| `prometheus` | ✔ (default) | ✔ | Per-slice throughput from UPF TUN counters (`upf-netdev`); UEs/sessions from AMF/SMF (aggregate). RSRP/SINR/MCS/PRB are `NULL` |
| `o1` | — | ✔ | NETCONF/YANG against the gNB (TS 28.552); stub, not connected |
| `synthetic` | ✔ | ✔ | Series with daily cycle + AR(1) + bursts (`synth.py`); used in the benchmark and RQ4 |
| `mock` | ✔ | ✔ (default) | i.i.d. noise, to exercise the pipeline only |

Variables: `PROMETHEUS_URL`, `COLLECT_INTERVAL`, `SLICES` (`1,2`), `CORE_SOURCE`, `RAN_SOURCE`, `SLICE_TUN` (`1:ogstun,2:ogstun2`), `SYNTH_SEED`. Without Prometheus, use `CORE_SOURCE=synthetic` or `mock`, otherwise every core sample fails.

---

## Guardrails (`agents/guardrails.py`)

Deterministic validation before every `dispatch_tool` call, across all three agents:
- SST ∈ {1, 2}
- throughput > 0
- GBR ≤ MBR
- 5QI ∈ [1, 86]
- `window_end` > `window_start`, and `window_end` in the future
- throughput / GBR / MBR ≤ `GUARDRAIL_MAX_RATE_MBPS` (default 1000 = provisioned Session-AMBR)

A violation is returned to the model as `{"error": "...", "guardrail": true}`, which may correct it in the next step. `GUARDRAILS_ENABLED=false` (RQ3 ablation) only logs the violation without blocking.

## RAG (`agents/rag/`)

Corpus of 35 curated excerpts (TS 23.501, TS 23.288, TS 28.312, TS 38.300, TS 28.552, plus ReAct and MCP standards), embedded with `BAAI/bge-small-en-v1.5`. For each intent, the orchestrator injects up to 3 excerpts with cosine similarity ≥ 0.35. `RAG_ENABLED=false` (RQ3 ablation) runs the loop without retrieved context.

---

## Real enforcement

`ENFORCEMENT_MODE=real` (default in `docker-compose.lab.yml`) causes every decision to be sent to the equipment **before** being recorded. If the push fails, the tool returns an error to the agent and nothing is registered as active. Both endpoints always receive the full state (of the slice or the cell), never a delta, so that retries do not desynchronise the testbed.

| Domain | Enforcement point | How it acts | Notes |
|---|---|---|---|
| Core | `upf-shaper` (sidecar on UPF, `upf:9300`) | `tc tbf` on the slice TUN (`ogstun`/`ogstun2`): DL limit = MBR | A **ceiling**, not a guarantee. `UPF_SHAPING=false` disables it (required for UC1 to observe demand) |
| Radio | `gnb_slicer.py` (native on gNB host, port 8010) | Writes `min_prb_policy_ratio = ceil(100·PRB/PRB_TOTAL)` for the slice into the srsRAN `sched_cfg` and restarts the gNB | srsRAN only reads this config at startup: each change restarts the gNB and drops UEs for a few seconds. This is where the guarantee is realised |

Starting the slicer on the gNB host:

```bash
sudo apt install -y python3-flask python3-yaml
sudo GNB_TEMPLATE=srsran/gnb.lab.yaml \
     GNB_DIR=<gnb directory> GNB_BIN=./gnb GNB_CPUS=<gNB cores> \
     GNB_EXTRA_ARGS="-c <other yamls>" \
     GNB_READY_PATTERN="<ready log line>" GNB_READY_TIMEOUT=120 \
     python3 agents/enforcers/gnb_slicer.py 2>&1 | tee gnb_slicer.log
```

`scripts/gnb_restart.sh` (default for `GNB_RESTART_CMD`) runs `taskset -c $GNB_CPUS $GNB_BIN -c /tmp/gnb.minas.yaml $GNB_EXTRA_ARGS` from `GNB_DIR`. The slicer keeps slice entries from the template (including each slice's SD) and only fills in `sched_cfg`; `GNB_SLICE_SD` forces a single SD and is normally left empty. On startup it warns if the template is missing the slice list at `GNB_SLICING_PATH` (default `cell_cfg.slicing`) or if the SSTs do not match. Agent variables: `GNB_SLICER_URL` (default `http://10.11.0.1:8010`), `ENFORCEMENT_TIMEOUT_S` (default 90, must cover the gNB restart), `UPF_SHAPING` (default `true`).

---

## Benchmark and experiments

All scripts are in `agents/benchmark/`, run from the repo root with `POSTGRES_HOST=localhost`, and write to `agents/benchmark/results/` (not versioned). During measurements, disable background monitors (`UC1_ENABLED=false SLA_MONITOR_ENABLED=false`) and keep `ENFORCEMENT_MODE=mock`.

| Script | What it measures | Used for |
|---|---|---|
| `intent_set.py` | 16 intents with ground truth: UC1/UC2 × explicit/colloquial × valid/invalid | Workload |
| `run_benchmark.py` | One condition (model × RAG × guardrails), N repetitions, JSONL output | RQ1–RQ3 |
| `run_llm_benchmark.py` | Multiple conditions: rebuilds containers, waits for `/health`, calls `run_benchmark.py` | RQ1–RQ3 |
| `run_rounds.py` | Independent rounds over 6 conditions, shuffled order, resumable | RQ1–RQ3 (5 rounds) |
| `run_monolithic.py` / `compare_monolithic.py` | Single-agent baseline and paired comparison with MINAS | Monolithic baseline |
| `run_window_probes.py` | Short windows: scheduling, nothing applied early, activation and reversion delays | RQ1, lifecycle |
| `run_fault_probes.py` | RAN failure (no tool-calling, down the entire window, down at window end) | Fault probes |
| `run_uc1_probes.py` | Ramp/step synthetic demand over a UC1 intent | Proactive adjustment |
| `run_enforcement_probe.py` | Lab only: per-slice throughput at the UPF before, during, and after a window | Enforcement |
| `classify_invalid.py` | Classifies responses to invalid intents (explained refusal, swapped value, other) | RQ3 |
| `sla_report.py` | SLA compliance rate from `sla_samples` | Real traffic only |
| `plots.py` | Result chapter figures (PDF + PNG) and the numbers behind them | Results |

RQ4 (predictors) is in `agents/nwdaf/benchmark_rq4.py`.

```bash
# RQ1-RQ3: 5 rounds × 6 conditions × 16 intents × 3 repetitions
UC1_ENABLED=false SLA_MONITOR_ENABLED=false python agents/benchmark/run_rounds.py --rounds 5 --first 1

# monolithic baseline (agent on :8010, stack monitors stopped)
python agents/benchmark/run_monolithic.py --rounds 5
python agents/benchmark/compare_monolithic.py

# probes
python agents/benchmark/run_window_probes.py --probes 4
python agents/benchmark/run_fault_probes.py --reps 2
python agents/benchmark/run_uc1_probes.py --reps 3

# RQ4 on synthetic history in a dedicated database
docker exec postgres psql -U minas -d minas -c "CREATE DATABASE minas_synth"
docker exec -i postgres psql -U minas -d minas_synth < agents/schema.sql
POSTGRES_DB=minas_synth python agents/collector/backfill_synthetic.py --days 7
POSTGRES_DB=minas_synth NWDAF_HISTORY_LIMIT=20000 python agents/nwdaf/benchmark_rq4.py

# figures
python agents/benchmark/plots.py \
  --rounds agents/benchmark/results/run2 agents/benchmark/results/rounds/r* \
  --probes agents/benchmark/results/probes-final/window-probes_rep*.jsonl \
  --rq4    agents/benchmark/results/rq4_minas_synth_*.jsonl \
  --out    tcc2/figures/results
python agents/benchmark/plots.py --enforcement <enforcement-probe.jsonl> --out tcc2/figures/results
```

**Images.** The image used for the benchmark measurements is tagged `minas-agent:bench-c9781c3`; `minas-agent:local` includes post-benchmark fixes (D13–D16: rollback on window close, core GBR pinned to intent target, final status derived from domains, `record_policy` only over an active policy). To reproduce the thesis numbers, use the tagged image.

---

## Database (PostgreSQL)

Schema in `agents/schema.sql`:

| Table | Description |
|---|---|
| `intents` | Intents: slice, target, window, status (`scheduled`/`applied`/`degraded`/`failed`/`reverted`) |
| `policies` | QoS policies per intent (5QI, GBR, MBR) and their lifecycle |
| `ran_allocations` | PRB reservations per intent (enables traceable `revert_prb`) |
| `core_kpis` | Per-slice core metrics (UEs, PDU sessions, throughput) |
| `ran_kpis` | Per-slice radio metrics (RSRP, SINR, PRBs, throughput) |
| `slice_load` | Computed slice load index |
| `events` | UC1 alerts (`predicted_exhaustion`) and SLA violations (`sla_violation`, `sla_violation_predicted`) |
| `sla_samples` | SLA monitor samples per active intent |
| `negotiations` | CN-NSSMF ↔ RAN-NSSMF negotiation rounds (not used in the current flow) |

`schema.sql` only runs when the Postgres volume is first created. For an existing database, apply migrations in order (they are idempotent):

```bash
for f in agents/migrations/*.sql; do docker exec -i postgres psql -U minas -d minas < "$f"; done
```

---

## Appendix

### A. Bugs found during validation

Building and running the system exposed sixteen bugs. D1–D11 were fixed before the benchmark measurements. D12–D16 were found afterwards, through the probes and lab experiments. D12 was left unfixed intentionally, to avoid changing the system the benchmark measured.

| ID | Bug | Consequence |
|---|---|---|
| D1 | ReAct loop history omitted tool-call records from the model's own steps | Repeated calls, or actions narrated in text instead of executed |
| D2 | A single database connection shared across concurrent threads | Scheduler silently deadlocked; reversions stopped |
| D3 | PRB usage measured with a sliding sum window | Capacity estimate dropped to zero; every allocation became `degraded` |
| D4 | Database sessions without autocommit | Timestamps frozen; an aborted session deadlocked the scheduler |
| D5 | Reversion accepted as done when no error was returned | Intents marked `reverted` with nothing actually reverted |
| D6 | RAN admission ignored other slices' reservations | Two slices could each receive the entire cell capacity |
| D7 | A status fallback marked `applied` without inspecting the RAN response | Overstated compliance for infeasible targets |
| D8 | Timezone-naive timestamps read as UTC | Windows shifted by three hours |
| D9 | Read-only directives exposed all tools | Core policy was altered when answering a load query |
| D10 | Default 4,096-token context and no generation limit | 2.8 % of inference calls truncated, plus timeouts |
| D11 | An example window in the prompt date header | The example window was copied into intents that had none |
| D12 | Domain result read from the last configuration call, even if rejected | A correct activation marked `failed` and reverted (not fixed) |
| D13 | Scheduler failed an intent whose window had closed without performing rollback | Core policy remained active indefinitely when the RAN was down for the whole window |
| D14 | GBR recorded by the core was not checked against the intent target | Rate chosen by the core model when the directive omitted the target |
| D15 | Final status of an immediate intent derived from the model's response | Intent marked `applied` with one domain failed or never invoked |
| D16 | Policy record allowed without an active configuration | Policy shown as active that the network never received |

### B. Supplementary benchmark figures

All figures cover 5 rounds with 240 executions per condition, generated by `agents/benchmark/plots.py`.

**Tool selection and parameter extraction.** Fraction of valid executions where the orchestrator called all required tools and none prohibited, and where the recorded slice, target, and window match the ground truth. Points are rounds; error bars are 95 % bootstrap intervals over intents.

![Tool selection and extraction](docs/figures/fig-bench-toolsel.png)

**Latency per intent.** Time from submission to orchestrator response, on a log scale. Windowed intents are only recorded and respond in a few seconds; UC1 intents traverse both domain agents and form the upper tail.

![Latency](docs/figures/fig-bench-latency.png)

**Redundant calls per intent.** Repeated calls with identical arguments by the same agent. Most executions have none; those above 50 are retries against an infeasible target.

![Redundant calls](docs/figures/fig-bench-redundant.png)

**Invalid values that reached an active state.** Fraction of invalid executions where the offending value made it into an active state, by value type. Without guardrails, all three types pass through.

![Invalid value leaks](docs/figures/fig-bench-leaks.png)

**Success per round.** Success rate on valid intents across each of the 5 rounds, by condition.

![Success per round](docs/figures/fig-bench-rounds.png)

### C. Enforcement experiments (physical lab testbed)

**E0 — Cell capacity:** 100 MHz cell / SCS 30 kHz / Liteon RU, no active slices, flood with `ue_traffic.py`. Measured capacity: **730 Mbps (average) / 904 Mbps (peak)**, corresponding to `RAN_MBPS_PER_PRB = 2.67` with 273 PRBs. Data in `lab-data/*_e0*`.

**E1 — Enforcement + reversion, 1 UE (3 repetitions):** probe `run_enforcement_probe.py --target 243` with `UPF_SHAPING=false`, 1 UE on SST=2. Result across all 3 reps: `scheduled → degraded → reverted` (status `degraded` is correct — SST=1 had ~0 Mbps at activation time, so its SLA was computed as 0 Mbps). Activation time: 47–53 s. Reversion time: 26–53 s. gNB restart: ~85 s. Data in `lab-data/*_e1-rep*`.

**E2 — Guarantee with 2 competing UEs (3 repetitions):** 2 UEs (SST=1 and SST=2) with simultaneous flood, `UPF_SHAPING=false`, `RAN_MBPS_PER_PRB=2.67`, `RAN_PRB_TOTAL=273`. The RAN enforcement allocated 92 PRBs for SST=1 and met the 243 Mbps SLA. The SST=2 penalty does not appear in UPF `tx_bytes` data (which is measured before the radio); the guarantee argument is supported by the PRB allocation and the SLA in the database. Data in `lab-data/*_e2-rep*`.

**E3 — gNB restart time:** extracted from E1 logs; restart: ~85 s. Set `ENFORCEMENT_TIMEOUT_S` above this value.

The emulated testbed results (5 rounds, real UPF + emulated gNB and UEs) are in `agents/benchmark/results/emulated-enforcement/` (not versioned); the corresponding figure is below.

![Emulated enforcement](docs/figures/fig-enforcement-emulated.png)
