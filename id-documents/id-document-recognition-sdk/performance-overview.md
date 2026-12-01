---
description: >-
  How to benchmark Truverion ID Document Recognition for accuracy, reliability,
  and latency.
icon: chart-line
---

# Performance Overview

Evaluate document classification and field extraction separately. Establish the expected document types, sides, and fields for the engine release before collecting test results. See [Supported Documents](/broken/pages/h6RomteMrNBl64g1wl06).

## Prepare the evaluation

1. Create ground truth for each authorized capture, including document type, side, expected fields, and correct values. Keep documents and people separate between development and final testing.
2. Cover supported issuing regions and document types, capture devices, and conditions such as glare, blur, perspective, and partial framing. Keep unsupported documents in a separate test group.
3. Define normalization rules before testing. For example, specify whether dates are compared as parsed values and whether case or whitespace differences count. Keep raw and normalized results distinguishable.

Run the [Linux sample](desktop-and-server/linux/sample-application.md) with a known-good input to confirm the expected response. Record the SDK build, hardware, OS, and settings used for the benchmark.

## Measure accuracy and reliability

| Metric                        | How to calculate or report it                                                                                                      |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Document type accuracy        | Correctly classified supported captures ÷ supported captures evaluated. State how you count unknown types and no-result responses. |
| Field exact-match rate        | Correct field values after agreed normalization ÷ expected field instances. Count missing expected fields as misses.               |
| Field coverage                | Populated expected fields ÷ expected field instances. Report separately from correctness.                                          |
| Unsupported document handling | Report how many unsupported test captures were rejected, returned unknown, or were assigned a supported type.                      |

Break down results by document type and field. Report capture failures, recapture requests, and SDK errors separately. Include classification and extraction timing separately when the SDK exposes both measurements.

## Measure latency

* **Cold start.** Time the first request separately. State whether timing begins at process launch, SDK initialization, or submission of the first input.
* **Warm processing.** After warm-up, report p50 and p95 latency in milliseconds, with sample count, image sizes, and concurrency.
* **End-to-end timing.** If you use a demo API or camera workflow, state whether timing includes capture, decoding, upload, and retries. Report timeouts and failures alongside latency so readers can interpret the percentiles.

## Record benchmark results

| Record          | Include                                                                                 |
| --------------- | --------------------------------------------------------------------------------------- |
| Environment     | SDK and app versions, hardware, OS, camera or input source, and processing settings     |
| Test set        | Number of inputs, labels, capture conditions, and separation from development data      |
| Operating point | Threshold if applicable, recapture policy, and treatment of missing results             |
| Results         | Error counts and rates with denominators, usable output rate, and cold and warm latency |

Use this protocol to produce results for your deployment. Publish measured values with the corresponding test configuration and sample counts.
