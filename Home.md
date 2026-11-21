# Knowing When Not to Answer

![At a glance](images/banner.png)

**A RAG system should answer only when it can bound its own risk of hallucinating. This project makes that bound hold even when retrieval gets noisier after deployment.**

Accepted to the ACML 2026 journal track (*Machine Learning*, Springer).

| | |
|---|---|
| **1. The problem** | Standard guarantees silently break under retrieval noise shift. [The problem](The-Problem) |
| **2. The method** | Estimate risk from observable signals, then certify score bins one by one. [How it works](How-It-Works) |
| **3. The evidence** | 0% violations where every standard method fails. [Results](Results) |
| **4. The scope** | Nine generators, 3,300 controlled records and a naturalistic SQuAD check. [Data and models](Data-and-Models) |
| **5. Try it** | Reproduce the headline table in about 15 seconds. [Quickstart](Quickstart) |

![Per 100 queries](images/per_100_queries.png)

*Derived from the paper's table: answer rate times realized risk, per 100 queries (flan-t5-base).*
