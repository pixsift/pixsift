# System analysis and requirements

[Overview](README.md) · [Test flows](sequences.md)

## Problem and scope

Manual inspection makes it hard to find consistently defined subsets and reproduce edits. Students, dataset curators, ML engineers and researchers share the reviewer role. The operator runs the demo. A tag describes a measurement. It cannot establish that an image is defective or that editing improves model accuracy.

The first release accepts 8-bit grayscale and RGB JPEG/PNG. Report unsupported alpha, depth and corrupt input explicitly. Exclude semantic classification, model training, user accounts, multi-tenancy and public deployment. Preserve the path relative to the chosen folder for display only.

## Use case view

```mermaid
flowchart LR
 R[Reviewer]
 subgraph Pixsift
 U1([UC01 Import dataset])
 U2([UC02 Inspect evidence])
 U3([UC03 Filter and select])
 U4([UC04 Preview recipe])
 U5([UC05 Run or cancel batch])
 U6([UC06 Compare versions])
 U7([UC07 Export files or CSV])
 V([Validate recipe])
 U4 -.->|include| V
 U5 -.->|include| V
 end
 R --- U1
 R --- U2
 R --- U3
 R --- U4
 R --- U5
 R --- U6
 R --- U7
```

## Functional requirements and acceptance cases

Each row is a planned test. Record actual results against the ID. S1–S4 refer to the [sequence diagrams](sequences.md).

| ID | Use case and condition | Required result | Exception or boundary test |
|---|---|---|---|
| FR01 | UC01 / S1 · choose files | Register each upload and verify its object before analysis | Two identical filenames in different folders stay distinct. Missing upload gets a reason |
| FR02 | UC01 / S1 · decode inputs | Generate oriented dimensions, thumbnail, histogram, metrics and tags | Two valid files and one broken JPEG give two readable rows and one error |
| FR03 | UC02 / S2 · open a ready record | Inspector shows original, grayscale view, histogram, rule, threshold and measured value | Uniform gray 42 has mean 42 and deviation 0. Both dark and low contrast match |
| FR04 | UC03 / S2 · query ready records | Combine filename, tags and numeric bounds with AND. Sort and paginate with stable ID tie-breaker | Mean 60 fails dark. Show zero matches and disable Apply when empty |
| FR05 | UC03 / S2 · choose all matches | Select across pages, allow exclusions and show selected count | Changing criteria clears selection. Later analysis results cannot silently join it |
| FR06 | UC04 / S3 · preview one source | Validate crop, fit resize, grayscale, normalization, Gaussian and optional Canny settings. Restart from original | Reject invalid crop and even kernel. Constant input skips normalization with a warning |
| FR07 | UC05 / S4 · apply | Freeze source versions, recipe and count. Show progress, partial failures and cancellation | Cancel between items. Preserve completed copies and mark remaining work cancelled |
| FR08 | UC05 / S4 · write outputs | Save PNG copies and optional separate edge maps under unique keys | Replayed task publishes one result. Verify originals byte for byte |
| FR09 | UC06 / S4 · compare | Remeasure decoded saved copy. Show paired images and histograms with identical axes | Missing copy gets an error. Keep before and after tags distinct |
| FR10 | UC07 / S4 · download | Offer selected outputs and CSV or a metadata-only CSV for all candidates | CSV quotes filenames with commas. Metadata-only creates no processed images |

## Quality requirements

| ID | Verification before demo |
|---|---|
| N01 Isolation | Run Core tests with synthetic arrays and no services. Run frontend against mock data without Python |
| N02 Responsiveness | While a batch runs, open results and cancel without waiting for the batch to finish |
| N03 Memory | Record peak worker memory on representative large inputs. Enforce configured pixel and concurrency limits before increasing load |
| N04 Recovery | Reconnect mid-job, fetch authoritative counts and verify no duplicate outputs after replay |
| N05 Repeatability | Record engine version, parameters, thresholds and input versions. Same decoded input and settings produce identical pixels in the pinned environment |
| N06 Safety | Reject unsupported files, oversize dimensions and foreign dataset IDs. Keep storage private and credentials out of the browser |
| N07 Usability | Complete selection and preview by keyboard. Pair every color status with text. Provide empty, retry and partial-result states |
| N08 Deployment | Rehearse a clean start, mixed-file upload and export on the presentation host. Record elapsed time, hardware, successful count and errors |

Use a deliberate silhouette to demonstrate a false positive. For optional MSE, PSNR or SSIM use aligned images with a meaningful reference. Do not interpret changed brightness or sharpness as proof of improvement.
