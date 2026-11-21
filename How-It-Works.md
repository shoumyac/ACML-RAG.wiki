# How it works

![Pipeline](images/pipeline.png)

## Step 1. Estimate risk from observable signals

| Signal family | Examples |
|---|---|
| Retrieval descriptors | score margin, conflict flag, number of claims |
| Model-internal | log-probability, entropy |
| Closed-book contrast | how the answer changes without the context |

![AUROC](images/auroc.png)

## Step 2. Certify bins, not a single threshold

Split calibration scores into bins. A bin is certified only if the Clopper-Pearson upper bound on its hallucination rate is below the target. The system answers inside certified bins and abstains elsewhere.

![Bins](images/bin_certification.png)

## Step 3. Guarantee and monitor

- **Guarantee.** With probability at least `1 - B * delta`, risk among answered queries is at most the target for every deployment that only reweights bins.
- **Monitor.** A label-free check flags bins where a held-out covariate drifts, covering the one failure mode the guarantee does not.

Next: [Results](Results)
