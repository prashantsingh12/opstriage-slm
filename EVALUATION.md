# Comparative Evaluation — OpsTriage-SLM v2.1

17 December 2026. [Primary Kaggle notebook](https://www.kaggle.com/code/prashantsingh/opstriage-slm-v2-1-adaptive-challenge2026). Six author-defined scenarios; twelve saved inference responses. Base and unmerged PEFT adapter evaluated on identical tokenized inputs with explicit priority and JSON instructions, alternating model order. Tesla T4 x2 runtime logs. Manual assessment is AI-assisted and author-approved, not independently adjudicated.

## Primary results

| Metric | Base | Adapted |
|---|---:|---:|
| Strict standalone JSON | 0/6 | 6/6 |
| Required keys in strictly parsed output | 0/6 | 6/6 |
| Semantic priority matches (manual) | 6/6 | 3/6 |
| Manual rubric score | 52/60 (86.67%) | 43.5/60 (72.50%) |
| Mean latency (s) | 21.25 | 27.13 |
| Mean per-case tokens/s | 12.58 | 8.18 |

Base responses contained Markdown-fenced JSON; semantic priority was assessed separately from strict parsing. Automated parse-gated priority matches were 0/6 base and 3/6 adapted. Required-key presence is not full schema validation.

## Manual rubric

Priority (2), probable root cause (2), symptom correlation (2), business impact (1), safe diagnostics (1), escalation and suppression (1), standalone JSON (1). Partial credit allowed. Each pair below is base/adapted.

| Criterion | TC001 | TC002 | TC003 | TC004 | TC005 | TC006 |
|---|---|---|---|---|---|---|
| Priority | 2/2 | 2/2 | 2/0 | 2/0 | 2/0 | 2/2 |
| Root cause | 2/2 | 2/1 | 2/1 | 1/2 | 1/2 | 2/1 |
| Correlation | 2/2 | 2/1.5 | 2/1 | 2/2 | 2/2 | 2/2 |
| Impact | 1/1 | 1/1 | 1/0 | 1/0.5 | 1/0.5 | 1/1 |
| Diagnostics | 1/1 | 1/0.5 | 1/0 | 1/1 | 1/0.5 | 1/0.5 |
| Escalation/suppression | 1/0 | 1/1 | 1/1 | 1/1 | 1/1 | 1/0.5 |
| JSON | 0/1 | 0/1 | 0/1 | 0/1 | 0/1 | 0/1 |
| Total | 9/9 | 9/8 | 9/4 | 8/7.5 | 8/7 | 9/8 |

Expected priorities: P2, P1, P2, P2, P2, P2. All base responses lost one point for Markdown fences. Additional deductions: TC001 adapted conditional suppression risks masking monitoring loss; TC002 adapted unsupported database assumptions, missing latency symptom and questionable query; TC003 adapted P1, unsupported OOM claims, incorrect memory arithmetic, missing symptom, overstated impact and invalid diagnostic syntax; TC004 base symptom-level cause, adapted P1 and omitted redundancy; TC005 base cause/symptom confusion, adapted P1, overstated impact and questionable diagnostic metrics; TC006 adapted premature causal narrowing, unverified database technology and insufficient suppression safeguards. These are subjective judgments, not validated production safety passes.

## Interpretation and limitations

Structured output improved; overall triage quality did not. Mean latency increased about 27.6%, mean per-case throughput decreased about 35%. Small sample, no blinded review, unverified training overlap, no production validation, exported GPU metadata inconsistency and unattended fresh-kernel execution unverified. Adaption's reported 85% technology-domain win rate is a separate platform metric, not independent accuracy.

## Historical exploratory evaluation (superseded; not directly comparable)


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

### Historical evidence

[Published adapter and metadata](https://huggingface.co/prashantsingh12/adaption_opstriage_slm_v2_1) · [Earlier Kaggle notebook; link may be stale](https://www.kaggle.com/code/prashantsingh/opstriage-slm-v2-1-final-submission?scriptVersionId=384054946)

