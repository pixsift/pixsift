# Runtime sequences

[API and job states](contracts.md) · [Acceptance cases](requirements.md)

In these diagrams Platform includes FastAPI and its database, Worker includes the Core library and Web includes reviewer actions. Dispatch goes through Redis.

## S1 · Upload and analyze

```mermaid
sequenceDiagram
 participant Web
 participant Platform
 participant Store
 participant Queue
 participant Worker
 Web->>Platform: Create dataset and register files
 Platform-->>Web: Image IDs and signed URLs
 Web->>Store: PUT originals with bounded concurrency
 Web->>Platform: Confirm successful uploads
 Platform->>Store: Verify and pin source versions
 Platform-->>Web: 202 with job ID
 Platform->>Queue: Dispatch persisted item IDs
 loop Per admitted item
 Queue->>Worker: Deliver item
 Worker->>Store: Fetch pinned original
 alt Readable image
 Worker->>Worker: Orient, analyze and tag
 Worker->>Store: Save thumbnail
 Worker->>Platform: Commit measurements and status
 else Invalid image
 Worker->>Platform: Record item error
 end
 Platform-->>Web: SSE progress after commit
 end
```

## S2 · Inspect and select across pages

```mermaid
sequenceDiagram
 actor Reviewer
 participant Web
 participant API
 participant Catalog
 Reviewer->>Web: Filter dark and low contrast
 Web->>API: Query page
 API->>Catalog: Read cached metrics and revision
 Catalog-->>API: Rows and total
 API-->>Web: Page and revision
 Reviewer->>Web: Inspect histogram and exclude silhouette
 Web->>API: Freeze matching set with exclusions
 API->>Catalog: Check revision and pin versions
 alt Revision changed
 API-->>Web: 409 refresh and reconfirm
 else Stable
 API-->>Web: Selection ID and count
 end
```

## S3 · Preview from original

```mermaid
sequenceDiagram
 participant Web
 participant Platform
 participant Worker
 participant Store
 Web->>Platform: Request preview with version and recipe
 alt Invalid parameters
 Platform-->>Web: 422 with field and reason
 else Valid
 Platform-->>Web: 202 with job ID
 Platform->>Worker: Queue preview
 Worker->>Store: Read original
 Worker->>Worker: Validate dimensions and run Core
 Worker->>Store: Write temporary preview
 Worker->>Platform: Commit reference and warnings
 Platform-->>Web: SSE completion
 Web->>Platform: Read result URL
 Web->>Store: GET preview
 end
```

Discard stale preview responses when a newer recipe is active. Preview objects never replace originals.

## S4 · Batch, compare and export

```mermaid
sequenceDiagram
 participant Web
 participant Platform
 participant Worker
 participant Store
 opt Process selection
 Web->>Platform: Apply recipe to frozen selection
 Platform-->>Web: 202 with batch ID
 Platform->>Worker: Queue item IDs
 loop Until terminal
 alt Cancellation requested
 Worker->>Platform: Mark pending items cancelled
 else Item claimed
 Worker->>Store: Read immutable source
 Worker->>Worker: Run same transform as preview
 Worker->>Store: Save copy and optional edge map
 Worker->>Store: Reopen saved copy
 Worker->>Platform: Commit measured pair or error
 end
 Platform-->>Web: SSE counts
 end
 Web->>Platform: Fetch pairs for comparison
 end
 Web->>Platform: Request CSV with optional batch outputs
 Platform-->>Web: 202 with export ID
 Platform->>Worker: Queue export
 Worker->>Store: Write manifest and selected artifacts
 Worker->>Platform: Commit export references
 Platform-->>Web: Completion event
 Web->>Platform: Fetch signed download links
 Web->>Store: Download results
```

If the stream drops, recover from the durable job snapshot. The metadata-only path skips the entire optional processing block. Failed verification prevents publication of the affected pair.
