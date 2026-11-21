# Quickstart

![Flow](images/reproduce_flow.png)

```bash
git clone https://github.com/shoumyac/ACML-RAG.git
cd ACML-RAG
pip install -e ".[dev]"
python examples/reproduce_headline.py
pytest
```

## Use it on your own scores

```python
from ncsrag import RiskBinnedCRC

crc = RiskBinnedCRC(alpha=0.10, n_bins=10).fit(cal_scores, cal_labels)
print(crc.summary())
answer = crc.answer_mask(new_scores)      # True = answer, False = abstain
```

## Library layout

![Library](images/library_map.png)

A fresh run lands within a few hundredths of the paper's table because gradient boosting drifts slightly across scikit-learn versions. The qualitative result is identical.
