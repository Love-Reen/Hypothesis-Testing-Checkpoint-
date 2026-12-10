# Hypothesis Testing: Is This Salamander Sample a New Species?

A one-sample, one-tailed **z-test** worked through end to end. An ecology lab wants to know whether a sample of 60 salamanders is shorter on average than a known species (μ = 90 mm, σ = 30 mm). It only pays for genetic testing when the evidence clears α = 0.2.

| Step | Result |
|---|---|
| Hypotheses | H₀: x̄ ≥ μ  ·  H₁: x̄ < μ (one-tailed) |
| Type I / Type II error | Unnecessary genetic test / missing a real new species |
| Test statistic | z = (87 − 90) / (30 / √60) = **−0.775** |
| p-value | **0.219** (critical z at α = 0.2 is −0.842) |
| Decision | **Fail to reject H₀.** The 3 mm difference is consistent with chance, so genetic testing isn't justified |

**Notebook:** [`hypothesis_testing_checkpoint.ipynb`](hypothesis_testing_checkpoint.ipynb) · **Tools:** Python, SciPy

*Moringa School data science checkpoint.*
