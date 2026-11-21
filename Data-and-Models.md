# Data and models

![Data composition](images/data_composition.png)

| | |
|---|---|
| **Generators** | 9, from 80M to 14B parameters, 5 families, 2 architectures |
| **Domains** | 2 independent content domains |
| **Controlled grid** | Typed noise: irrelevant, contradictory, distractor, mixed, closed-book |
| **Naturalistic check** | SQuAD with real BM25 and dense retrieval, plus natural-noise runs |
| **Judging** | LLM-judge relabeling and a human annotation sheet |

Folders in the repository: `data/controlled`, `data/naturalistic`, `data/judged`, `data/reports`. Record schema: see `docs/DATA_CARD.md`.
