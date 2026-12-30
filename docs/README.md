# Pixsift | Web system design

**Planning baseline · One-week university release**  
Pixsift helps reviewers find images by measurement, inspect why each matched and export processed copies. These pages describe intended behavior and supersede the earlier desktop design. They do not claim a working deployment or measured throughput.

## Repository map

- **pixsift/pixsift** owns the Python Core, API, workers, infrastructure, canonical contracts and system design.
- [pixsift/web](https://github.com/pixsift/web) is the independent repository for the React application, browser tests, mock adapter and web build. It can run without a sibling checkout.

## Start here

| Question | Read |
|---|---|
| Who uses Pixsift and how do we test it? | [Analysis, requirements and use cases](requirements.md) |
| Where do pixels, metadata and jobs go? | [Component view and infrastructure](architecture.md) |
| How can teams work independently? | [Contracts and mock examples](contracts.md) |
| What happens over time? | [Sequence diagrams](sequences.md) |
| What should we deliver this week? | [Milestone descriptions](milestones.md) |

## Overall view

A reviewer filters 8-bit images for mean intensity below 60 and standard deviation below 30. An intentional silhouette also matches. The reviewer removes it, previews normalization on one remaining item and exports only the approved copies. A separate CSV preserves the evidence for every candidate.

```mermaid
flowchart TD
 A[Upload JPEG and PNG files] --> B[Analyze each readable image]
 B --> C[Explore tags and histograms]
 C --> D{Review decision}
 D -->|Measurements only| E[Download CSV]
 D -->|Select a subset| F[Preview recipe]
 F -->|Adjust| F
 F -->|Approve| G[Run batch on frozen selection]
 G --> H[Compare saved copies with originals]
 H --> I[Download PNG files and manifest]
```

## System context

```mermaid
flowchart LR
 R[Dataset reviewer] -->|Images, filters and recipes| P[Pixsift web platform]
 P -->|Evidence, progress and downloads| R
 P -->|CSV and image copies via reviewer| T[External analysis tools]
 O[Demo operator] -->|Resource limits and storage settings| P
 P -->|Job errors and queue health| O
```

External analysis tools consume exported files. There is no training or annotation integration in this release. The demo runs on a trusted host with a single workspace. Network access to that host can be local. Images leave the browser for server processing.

**First team decision** — agree on the [example payloads](contracts.md) before building screens. Frontend can then use mock responses while Core works with arrays and Platform builds the transport.
