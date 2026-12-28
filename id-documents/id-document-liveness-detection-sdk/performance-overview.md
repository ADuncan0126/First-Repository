---
description: "Measure document liveness errors and latency for genuine captures and authorized presentation attack tests."
icon: chart-line
---

# Document Liveness Performance Testing

Evaluate the document-image liveness signal on bona fide captures and authorized presentation-attack samples. Pair it with separate document validation when your workflow requires an authenticity decision.

## Prepare the evaluation

1. Label the expected result for each sample. Keep source documents and acquisition sessions separate between development and final testing.
2. Cover the supported document types, cameras, and image quality conditions. Record the pre-processing settings, including resize configuration, and use the same settings throughout the benchmark.
3. Set the threshold and recapture policy on development data. Freeze them before testing and score each authorized attack category separately.

Run the [Linux sample](desktop-and-server/linux/sample-application.md) with a known-good input to confirm the expected response. Record the SDK build, hardware, OS, and settings used for the benchmark.

## Measure accuracy and reliability

| Metric | How to calculate or report it |
| --- | --- |
| Attack acceptance rate | Attack captures classified as bona fide ÷ attack captures with a decision, reported by category. |
| Bona fide rejection rate | Bona fide captures classified as attacks ÷ bona fide captures with a decision. |
| Recapture and no-decision rates | Report each outcome as a share of attempted captures, with bona fide and attack counts shown separately. |
| Technical error rate | Worker, timeout, and SDK processing failures ÷ attempted captures. |

Report rates by document type, attack category, and capture condition with the counts behind each rate. Include resize settings and whether the latency includes worker startup. Record first-attempt performance separately from performance after recapture.

## Measure latency

- **Cold start.** Time the first request separately. State whether timing begins at process launch, SDK initialization, or submission of the first input.
- **Warm processing.** After warm-up, report p50 and p95 latency in milliseconds, with sample count, image sizes, and concurrency.
- **End-to-end timing.** If you use a demo API or camera workflow, state whether timing includes capture, decoding, upload, and retries. Report timeouts and failures alongside latency so readers can interpret the percentiles.

## Record benchmark results

| Record | Include |
| --- | --- |
| Environment | SDK and app versions, hardware, OS, camera or input source, and processing settings |
| Test set | Number of inputs, labels, capture conditions, and separation from development data |
| Operating point | Threshold if applicable, recapture policy, and treatment of missing results |
| Results | Error counts and rates with denominators, usable output rate, and cold and warm latency |

Use this protocol to produce results for your deployment. Publish measured values with the corresponding test configuration and sample counts.
