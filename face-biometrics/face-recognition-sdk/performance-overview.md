---
description: "Measure 1:1 face matching accuracy and latency across representative image pairs at a chosen similarity threshold."
icon: chart-line
---

# Face Recognition Performance Testing

Evaluate **1:1 face comparison** across representative image pairs. For 1:N gallery search, use the separate [Face Identification workflow](../../build-a-workflow/implement-1-n-face-identification.md) and its identification metrics.

## Prepare the evaluation

1. Build same-person and different-person pairs with known labels. Keep identities separate between development and final testing, and avoid placing frames from the same capture sequence in both sets.
2. Cover the conditions your product will encounter, including camera type, lighting, pose, image quality, and the age of the reference photo. Record pair counts for each condition.
3. Choose a threshold on development data, freeze it, and record how the SDK handles scores equal to it. Compare the final false match and false non-match rates at that operating point.

Run the [Linux sample](desktop-and-server/linux/sample-application.md) with a known-good input to confirm the expected response. Record the SDK build, hardware, OS, and settings used for the benchmark.

## Measure accuracy and reliability

<table><thead><tr><th width="260">Metric</th><th>How to calculate or report it</th></tr></thead><tbody><tr><td>False match rate (FMR)</td><td>Different-person pairs scored as matches ÷ scored different-person pairs.</td></tr><tr><td>False non-match rate (FNMR)</td><td>Same-person pairs scored as non-matches ÷ scored same-person pairs.</td></tr><tr><td>Failure to compare</td><td>Attempted pairs without a usable score ÷ all attempted pairs. Break down missing faces, invalid images, and SDK errors.</td></tr></tbody></table>

Report FMR and FNMR at the same threshold, with numerator, denominator, and confidence interval. For threshold comparisons, use a DET curve or report several FMR/FNMR pairs. Account for repeated identities when estimating uncertainty.

## Measure latency

* **Cold start.** Time the first request separately. State whether timing begins at process launch, SDK initialization, or submission of the first input.
* **Warm processing.** After warm-up, report p50 and p95 latency in milliseconds, with sample count, image sizes, and concurrency.
* **End-to-end timing.** If you use a demo API or camera workflow, state whether timing includes capture, decoding, upload, and retries. Report timeouts and failures alongside latency so readers can interpret the percentiles.

## Record benchmark results

<table><thead><tr><th width="195">Record</th><th>Include</th></tr></thead><tbody><tr><td>Environment</td><td>SDK and app versions, hardware, OS, camera or input source, and processing settings</td></tr><tr><td>Test set</td><td>Number of inputs, labels, capture conditions, and separation from development data</td></tr><tr><td>Operating point</td><td>Threshold if applicable, recapture policy, and treatment of missing results</td></tr><tr><td>Results</td><td>Error counts and rates with denominators, usable output rate, and cold and warm latency</td></tr></tbody></table>

Use this protocol to produce results for your deployment. Publish measured values with the corresponding test configuration and sample counts.

See [NIST FRTE 1:1 Verification](https://pages.nist.gov/frvt/html/frvt11.html) for terminology and examples of threshold-based reporting.
