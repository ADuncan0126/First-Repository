---
description: "Measure face liveness errors and latency across genuine captures and authorized presentation attack tests."
icon: chart-line
---

# Face Liveness Performance Testing

Evaluate how reliably the SDK distinguishes bona fide face captures from authorized presentation-attack samples. Measure the liveness decision separately from face matching.

## Prepare the evaluation

1. Label each presentation as bona fide or attack and record attack categories for the evaluation. Keep identities and acquisition sessions separate between tuning and final testing.
2. Cover supported cameras, lighting, distance, pose, and capture quality. Use the capture path and settings you plan to deploy.
3. Set the threshold and recapture policy on development data. Freeze both before measuring final performance, and keep first-attempt results separate from results after retries.

Run the [Linux sample](desktop-and-server/linux/sample-application.md) with a known-good input to confirm the expected response. Record the SDK build, hardware, OS, and settings used for the benchmark.

## Measure accuracy and reliability

| Metric | How to calculate or report it |
| --- | --- |
| Attack presentation classification error rate (APCER) | Attack presentations classified as bona fide ÷ attack presentations with a decision, reported by attack category. |
| Bona fide presentation classification error rate (BPCER) | Bona fide presentations classified as attacks ÷ bona fide presentations with a decision. |
| No-decision rate | Presentations without a usable decision ÷ attempted presentations, reported separately for bona fide and attack samples. |

State how you count missing decisions and retries. Report APCER by attack category, BPCER by capture condition, and the number of presentations behind each rate. Include end-to-end recapture and technical-error rates.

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

See [NIST Face Technology Evaluations](https://www.nist.gov/programs-projects/face-technology-evaluations-frtefate) for background on evaluating face presentation attack detection.
