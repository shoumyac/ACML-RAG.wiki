# Results

## Every standard method breaks, risk-binned certification does not

![Method comparison](images/method_comparison.png)

Target risk 0.10, clean-heavy calibration, noise-heavy deployment, 200 resplits, flan-t5-base.

| Method | Realized risk | Violation | Answer rate |
|---|---:|---:|---:|
| Marginal CRC | 0.215 | 100% | 70.5% |
| Worst-group CRC | 0.035 | 22% | 12.7% |
| **Risk-binned Mondrian CRC** | **0.063** | **0%** | **29.2%** |

## What that means in practice

![Per 100 queries](images/per_100_queries.png)

## It holds across generators

![Generalization](images/generalization.png)

Discrimination transfers across generators (AUROC 0.61 to 0.92 in the paper), but calibration does not, so **recalibrate locally**. The per-generator violation rates above come from the shipped reports in `data/reports/`.

Next: [Data and models](Data-and-Models)
