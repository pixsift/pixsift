# Interfaces for parallel development

[Components](architecture.md) · [Runtime flows](sequences.md)

This is the proposed v1 agreement. Before connecting services, turn the examples into shared fixtures and a checked OpenAPI description. Use changes to the contract as the review point between teams. Add optional fields compatibly and version breaking changes.

## Cross-repository handoff

1. Platform maintains the canonical OpenAPI document, SSE schema and fixtures under contracts/ in pixsift/pixsift. Publish them together as a versioned release asset.
2. Frontend pins a snapshot and its source version in pixsift/web. Commit generated TypeScript types and mock fixtures there. Local setup and CI use that snapshot without cloning the backend or fetching a moving branch.
3. Upgrade through a frontend pull request. Validate fixtures, regenerate types, run browser tests and check the live adapter against the matching API. Configure the API origin at runtime. Keep credentials out of the web build.
4. For breaking changes, deploy the new API alongside the old one, upgrade the web client and retire the old route after verification. Record both build versions in the demo runbook.

## Core boundary

| Function | Input | Output |
|---|---|---|
| analyze | Oriented uint8 array H×W or H×W×3 RGB, rule configuration | Dimensions, intensity histogram, metrics, tag evidence |
| validate | Recipe and source dimensions | Validated ordered steps or field errors |
| transform | Original array and validated recipe | New pixels, optional edge mask, warnings |
| compare | Two measurement records | Paired values and deltas |

Core does not mutate input. The worker converts BGR to RGB if necessary. Compute grayscale by rounding 0.299R + 0.587G + 0.114B. Use population standard deviation and 256 bins. Use floating-point signed Laplacian response with four axial neighbors, center −4 and reflected borders excluding the edge pixel. Record the variance. Avoid a universal blur cutoff.

| Rule | Default | Test |
|---|---|---|
| dark / bright | mean < 60 / mean > 195 | Equality matches neither boundary |
| low-contrast | deviation < 30 | Gray 42 matches both dark and low contrast |
| small | either dimension < 512 | 512 × 512 is square and passes |
| edge density | nonzero Canny count / total pixels | Report as fraction in [0,1] with low/high thresholds 50 and 150 |

Apply enabled operations in order. Crop uses fractional x, y, width and height inside the unit square, flooring start and ceiling end. Fit resize preserves aspect ratio. Convert to grayscale before min–max. Round 255 × (x − min)/(max − min) to uint8. For zero range preserve the input and emit CONSTANT_INPUT. Gaussian requires odd positive kernel and positive sigma. Save optional Canny output separately. Record exact values and library versions.

**Fixture checks** — equal counts of 0 and 255 give mean and deviation 127.5. The grayscale row [20,30,45,55] normalizes to [0,73,182,255]. Subtracting 60 with clipping collapses all four to zero. Use these tests without a running API.

## HTTP surface

Prefix all routes with /api/v1. IDs are opaque strings. Mutating job requests use an Idempotency-Key scoped to workspace and route. Repeating an identical request returns its existing job. Reusing a key with changed input returns 409.

| Method and path | Request → result |
|---|---|
| POST /datasets | name → 201 dataset ID |
| POST /datasets/{id}/uploads | bounded list of names, MIME types and sizes → image IDs and short-lived signed PUT URLs |
| POST /datasets/{id}/analyze | uploaded IDs → verify and pin immutable source versions, 202 job ID |
| GET /datasets/{id}/images | mean_lt, std_lt, tag, q, sort, cursor, limit → matches, next cursor, catalog revision |
| GET /images/{id} | source version → histogram, measurements, evidence and temporary URLs |
| POST /datasets/{id}/selections | filter, revision, excluded IDs or explicit version IDs → immutable selection ID and count |
| POST /previews | one source version, recipe, quality → 202 preview job |
| POST /batches | selection ID and recipe → 202 batch job |
| GET /jobs/{id} | durable snapshot, warnings, result references and latest event ID |
| GET /jobs/{id}/events | SSE progress snapshots for that job |
| POST /jobs/{id}/cancel | cooperative cancel request → current state |
| POST /exports | dataset ID and optional batch ID → 202 job with eventual download references |

Use 422 for recipe validation, 409 for stale selection revisions and 413 for exceeded size limits. Never rerun a changed query on Apply. A preview at reduced resolution must be labeled approximate. Full preview uses the exact batch recipe.

## Mock responses

List result for a 640 × 640 constant grayscale fixture. Detail adds a 256-entry histogram with 409600 at bin 42 and zero elsewhere.

```json
{"revision":7,"total":1,"next_cursor":null,"items":[
  {"id":"i1","version":"v1","filename":"gray.png","width":640,"height":640,
   "mean":42,"std":0,"laplacian_variance":0,"edge_density":0,
   "tags":["dark","low-contrast"],"thumbnail_url":"/fixtures/gray.png"}
]}
```

Batch request after the API returns selection s1.

```json
{"selection_id":"s1","recipe":{"grayscale":true,"normalize":true,
 "gaussian":{"kernel":3,"sigma":1},"canny":{"low":50,"high":150}}}
```

A successful item can carry a warning. Count it once.

```json
{"job_id":"j1","event_id":3,"state":"completed","total":1,"succeeded":1,
 "failed":0,"cancelled":0,"warnings":[{"version":"v1","code":"CONSTANT_INPUT"}]}
```

Invalid Gaussian input returns HTTP 422.

```json
{"error":{"code":"INVALID_KERNEL","field":"recipe.gaussian.kernel","message":"Choose a positive odd integer.","retryable":false}}
```

### Job lifecycle

```mermaid
stateDiagram-v2
 [*] --> queued
 queued --> running
 queued --> cancelled
 running --> cancelling
 cancelling --> cancelled
 running --> completed
 running --> partial
 running --> failed
```

Publish monotonically increasing event IDs after database commit. SSE uses event name progress, id matching event_id and a JSON snapshot as data. Ignore older IDs. On reconnect retrieve the current job and resume from its event ID. Completed means all items succeeded, partial means both successes and failures, failed means no successful items or a fatal job error. Cancellation keeps already completed items. At termination succeeded + failed + cancelled equals total. If every item finished before cancellation, keep its existing terminal outcome.

Job messages carry job_id and item_id. Atomically claim items with a recoverable lease. Retry transient storage failures with capped backoff. Permanent decode failures end only that item. Publish a single verified output reference per item and artifact kind before incrementing counters. Reclaim expired leases and clean abandoned temporary objects.

CSV fields include image ID, relative path, source version, selected, status, error, before and after metrics and tags, recipe, engine version and output key. Use blank output fields for skipped items. Protect spreadsheet users from formula-like filenames.
