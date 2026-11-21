# The problem

## Calibrate on one kind of noise, deploy into another

![Shift](images/shift_concept.png)

Conformal risk control certifies a threshold on calibration data. That certificate is valid only if deployment looks like calibration. In RAG it usually does not: retrieval noise changes with the corpus, the query mix and the attacker.

## Retrieval noise drives hallucination

![Dose response](images/dose_response.png)

Hallucination rises steadily as irrelevant passages are added and jumps to 100% when the only context is contradictory.

## Three regularities of noisy RAG

![Regularities](images/regularities.png)

Models do not signal these failures themselves, which is why the risk has to be **estimated from outside the model** rather than read off its confidence.

Next: [How it works](How-It-Works)
