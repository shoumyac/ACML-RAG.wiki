# Limitations

| Limitation | Why it matters |
|---|---|
| Exact-match labels undercount paraphrase hallucination | Reported risk is a lower bound on true risk for paraphrased answers |
| One poisoning recipe, no adaptive attacker | Robustness to a strategic adversary is untested |
| Blind to mutually corroborating, independently worded false passages | A consistent falsehood looks safe to the estimator |
| Generators up to 14B parameters | Larger models are untested |
| Guarantee needs bin-measurable shift | Within-bin shift is only covered by the monitor |

**Citation:** see the README, or use the "Cite this repository" button.
