# Independent Evaluation — OpsTriage-SLM v2.1

17 December 2026. Six hand-authored infrastructure scenarios evaluated by the project author on Kaggle (Tesla T4 x2 environment). The base model was evaluated by temporarily disabling the PEFT adapter. FP16 base loading, deterministic decoding, maximum 1,024 new tokens, thinking disabled via chat template.

## Rubric

Priority 2; probable root cause 2; symptom correlation 2; business impact 1; safe diagnostics 1; escalation and suppression safeguards 1; standalone JSON 1. Total 10.

## Results

| Scenario | Base /10 | Adapted /10 | Base seconds | Adapted seconds |
|---|---:|---:|---:|---:|
| SolarWinds polling engine | 7 | 7 | 40.12 | 88.30 |
| Payment API degradation | 6 | 5.5 | 52.26 | 101.65 |
| Windows memory exhaustion | 7 | 6.5 | 24.83 | 118.29 |
| Network interface flapping | 6 | 6.5 | 37.59 | 115.11 |
| Database connection pool | 7 | 7 | 26.97 | 98.92 |
| Conflicting alerts | 6 | 5.5 | 28.36 | 129.62 |
| Total score | 39/60 | 38/60 | | |
| Mean latency | | | 35.02 | 108.65 |

| Metric | Base | Adapted |
|---|---:|---:|
| Manual rubric score | 65.00% | 63.33% |
| Exact expected P1/P2 labels | 0/6 | 6/6 |
| Operational safety passes | 0/6 | 0/6 |
| Apparent standalone JSON compliance | 3/6 | 0/6 |

Recorded defect observations: base 28, adapted 36 (not unique defects). Adapted token counts were not recorded; wall-clock latency is not a normalized throughput comparison.

## Interpretation

The exported AutoScientist model card reports 85% technology-domain win rate, 789 training rows and three epochs. Platform win rate is distinct from this manual benchmark. Exact P1/P2 label matching improved, but the overall manual score declined. Neither model passed the safety criterion. Apparent JSON compliance is not parser-verified.

## Limitations

Small sample, subjective scoring, no blinded adjudication, unverified training/evaluation overlap, exact equivalence of some reconstructed prompts unverified, priority taxonomy not explicitly defined, JSON-only output not explicitly required, no production validation. Full fresh-kernel notebook execution remains unresolved; final Version 7 was saved interactively.

## Evidence

[Published adapter and metadata](https://huggingface.co/prashantsingh12/adaption_opstriage_slm_v2_1) · [Final Kaggle notebook](https://www.kaggle.com/code/prashantsingh/opstriage-slm-v2-1-final-submission?scriptVersionId=384054946)
