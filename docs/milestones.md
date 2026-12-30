# Proposed GitHub milestones

[Overview](README.md) · [Acceptance cases](requirements.md)

Create M1, M2, M4, M5 and M6 in pixsift/pixsift. M3 groups the web work for planning only. Create W1–W4 in [pixsift/web](https://github.com/pixsift/web) using the [frontend plan](https://github.com/pixsift/web/blob/64f55f1590e06ed544e74883a54d44d4974ebb81/docs/milestones.md). W1–W3 cover the mock workflow. W4 joins M5 and M6 for integration and release. Link dependent work across repositories using full issue URLs. GitHub milestones are repository-specific.

Skip M3 when creating milestones. Copy each remaining milestone heading and its first paragraph into GitHub. The schedule assumes parallel contributors. M2, M3 and M4 can begin together once M1 examples agree. Milestone numbers identify work areas rather than a serial queue.

```mermaid
flowchart TD
 M1[1 Contracts] --> M2[2 Core]
 M1 --> M3[3 Web]
 M1 --> M4[4 Platform]
 M2 --> M5[5 Integration]
 M3 --> M5
 M4 --> M5
 M5 --> M6[6 Demo]
```

## M1 — Shared contracts and fixtures

Agree on image records, recipe validation, selection snapshots, job states and error responses. Publish versioned schemas and fixtures that the browser mocks and platform tests both accept.

**Day 1 · Shared.** Include dark, constant, corrupt, empty, stale-selection and partial-job cases. Review the [contracts](contracts.md) together.

## M2 — Image processing core

Build a standalone Python library for measurement, explainable tags, crop, resize, grayscale, normalization, Gaussian smoothing and separate Canny maps. Prove deterministic results on synthetic arrays without web or infrastructure dependencies.

**Days 1–4 · Core.** Cover FR02, FR03, FR06 and N01. Demonstrate the constant-input guard, threshold equality and unchanged source arrays.

## M3 — Web review workspace (reference only)

Build the React workflow in the independent pixsift/web repository against pinned mock responses. Deliver a standalone install, browser tests, CI and a deployable web build. Support upload, dataset counts, filtering across pages, tag evidence, selection, preview, progress, comparison and export controls. Demonstrate empty, error and cancellation states without running Python.

**Days 1–4 · Frontend.** Cover FR01–FR10 at the UI boundary and N07. Keep the transport adapter replaceable.

## M4 — API, storage and workers

Deliver the FastAPI catalog, verified uploads, immutable selections, queued jobs, durable progress and export storage on a single Compose host. Exercise retries, cancellation and reconnection with a stub processor.

**Days 1–4 · Platform.** Cover FR01, FR04–05, FR07–08, FR10 and N02–04, N06. Start with one execution slot.

## M5 — End-to-end workflow

Deploy a tagged web build from pixsift/web against a compatible API and worker build from pixsift/pixsift. Run a mixed dataset from upload through selection, preview, batch processing, comparison and CSV download. Verify that excluded images and originals remain unchanged.

**Days 5–6 · All teams.** Run S1–S4 with real storage. Confirm metadata-only export, distinct same-name inputs, replay safety and full-resolution preview parity.

## M6 — Validation and presentation

Run the acceptance matrix on the presentation host. Record actual timing, peak memory, failures and limitations. Prepare a reproducible demo with permitted samples, a deliberately dark silhouette and one unreadable file.

**Days 6–7 · All teams.** Close with setup instructions, test results, a sample manifest and a rehearsed walkthrough. Defer advanced charts, extra filters and multi-host scaling before cutting the review workflow.
