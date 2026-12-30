# Components and deployment

[Overview](README.md) · [Interface contracts](contracts.md)

## Component view

```mermaid
flowchart TD
 UI[React web client] -->|HTTP and SSE via Nginx| API[FastAPI]
 UI -->|Signed PUT and GET| S[(MinIO or S3)]
 API -->|Verify objects and sign access| S
 API -->|Catalog and jobs| DB[(PostgreSQL)]
 API -->|Dispatch IDs| Q[Redis broker]
 Q --> W[Celery workers]
 W -->|Read and write objects| S
 W -->|Commit results and progress| DB
 W -->|Arrays and settings| C[Python processing library]
 C -->|Metrics and output arrays| W
```

The Core library runs inside each worker process. Adding workers requires no changes to the UI. The browser receives short-lived object URLs and never talks to Redis, PostgreSQL or Python directly.

## Proposed ownership boundaries

Two repositories have independent dependency locks, CI pipelines and releases. The frontend repository is [pixsift/web](https://github.com/pixsift/web). All other paths below belong to **pixsift/pixsift**.

```mermaid
flowchart TD
 subgraph Backend["pixsift/pixsift"]
 C[Core library] --> W[Worker build]
 S[OpenAPI and fixtures] --> A[API contract tests]
 S --> V[Versioned contract bundle]
 end
 subgraph Frontend["pixsift/web"]
 P[Pinned contract snapshot] --> M[Mock browser tests]
 P --> T[TypeScript client]
 T --> B[Web build]
 end
 V -->|Explicit upgrade PR| P
 B -->|HTTP and SSE| A2[Running API]
```

| Owner | Path | Responsibility | Independent check |
|---|---|---|---|
| Frontend | pixsift/web · src/ | React, TypeScript, Vite, query cache, accessible controls, virtualized thumbnails, plots and SSE client | Mock the HTTP adapter and event stream in browser tests |
| Core | packages/core/ | Python, NumPy and OpenCV calculations, recipe validation, tag evidence and deterministic transforms | Run array tests with no web framework, filesystem fixtures or network |
| Platform | services/api/ | FastAPI, dataset membership, signed uploads, SQL queries, frozen selections, job control and events | Exercise HTTP against a fake worker |
| Platform | services/worker/ | Decode, orient, call Core, encode, verify, persist and retry | Run a known fixture through a temporary object store |
| Shared | contracts/ | OpenAPI, event schema and JSON fixtures, reviewed by both consumers and producer | Validate responses and mock payloads against the same schema |
| Operations | infra/ | Docker Compose, Nginx, broker, storage settings and health checks | Start on the demo host and run the smoke test |

### Dependency rules

```mermaid
flowchart BT
 Web[Web adapter] --> Schema[Versioned API contract]
 Mock[Mock adapter] --> Schema
 API[HTTP handlers] --> Schema
 API --> Job[Job message contract]
 Worker[Worker adapter] --> Job
 Worker --> Core[Core public functions]
 Core --> Lib[NumPy and OpenCV]
```

Arrows represent dependencies. Core has no imports from apps, services, FastAPI, Celery, Redis or database clients. Web uses generated types or a typed adapter and never recomputes tags or normalization. Workers translate wire data into Core types. The UI can render progress without knowing which worker ran a task.

## Data flow and ownership

```mermaid
flowchart LR
 R[Reviewer] --> A[1. Register uploads]
 A --> O[(Objects)]
 O --> B[2. Measure]
 B --> D[(Catalog)]
 D --> F[3. Filter and select]
 F --> R
 F --> P[4. Process frozen input]
 O --> P
 P --> O
 P --> D
 D --> E[5. Export]
 O --> E
 E --> R
```

| Store | Records and constraints |
|---|---|
| PostgreSQL | Dataset owns images. Each image has immutable versions. Measurements reference a version and analysis configuration. Jobs own frozen job items. Enforce uniqueness of job, source version and artifact kind |
| Object storage | Private original objects, thumbnails, previews, output PNGs, separate edge maps and manifests. Use opaque IDs and separate prefixes. Expire temporary objects after the configured retention period |
| Redis | Disposable delivery queue carrying IDs. Recover pending tasks from database records after a broker outage |

Index measured fields by dataset, value and image ID. Filter numeric thresholds in SQL using stored measurements. Keep rule definitions versioned so the query and evidence agree. Fetch distributions separately from paged thumbnails.

## Deployment and scaling

Build the web image in pixsift/web and pin its published tag in the deployment configuration. The platform must start without a frontend checkout. Start one Compose host with a web build served by Nginx, FastAPI, PostgreSQL, Redis, MinIO and one Celery worker with a single execution slot. Keep database and broker internal. Disable proxy buffering for progress streams. Configure storage CORS for the exact web origin. Bind the unauthenticated demo to localhost. Remote or public use needs access control and workspace isolation first.

A 3840 × 2160 RGB array uses 23.7 MiB before intermediate buffers. Measure peak resident memory with the largest admitted image and recipe. Cap slots by available worker memory divided by measured peak per slot, rounded down with headroom. Also limit native image-library threads to avoid CPU oversubscription. Reject work that cannot fit one slot.

Bound upload sizes, decoded pixels, admitted jobs and pending items. Feed the broker in windows. On saturation respond with HTTP 429 and Retry-After. Track queue age, images per second, p95 preview time, peak memory and retry rate. Compare one and two slots on the same dataset before scaling. If previews stall, reserve a separate preview queue and slot. More hosts, GPU execution and Kubernetes are outside the demo.
