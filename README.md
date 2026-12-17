# OpsTriage-SLM v2.1

Domain-specialized small language model for enterprise incident triage, observability and AIOps.

**Research prototype — human-reviewed advisory only.**

[Hugging Face adapter](https://huggingface.co/prashantsingh12/adaption_opstriage_slm_v2_1) · [Kaggle evaluation](https://www.kaggle.com/code/prashantsingh/opstriage-slm-v2-1-adaptive-challenge2026) · [Evaluation report](EVALUATION.md) · [Safety and limitations](LIMITATIONS.md)

## Problem and approach

NOC, observability and SRE engineers must correlate noisy alerts, assess business impact and identify appropriate escalation paths. This project explores adapting a small language model to assist first-response triage. Given alerts, dependencies and business context, it attempts to generate priority labels, probable root causes, symptom correlation, diagnostic checks and escalation recommendations.

## Model and training

| Parameter | Value |
|---|---|
| Base | Qwen/Qwen3-4B-Base |
| Platform | Adaption AutoScientist |
| Method | LoRA supervised fine-tuning |
| Augmented dataset | 1,000 examples |
| Exported training rows | 789 |
| Exported epochs | 3 |
| LoRA rank / alpha | 16 / 32 |
| Learning rate | 5e-5 |
| Artifact | PEFT LoRA adapter, not standalone merged weights |

The exported model card reports an **85% technology-domain win rate** against the base model. This is a platform-reported metric, not independent accuracy.

## Comparative evaluation

Six author-defined scenarios, twelve saved responses, identical tokenized inputs and explicit priority policy. Manual scores are AI-assisted, author-approved and not independently adjudicated.

| Metric | Base | Adapted |
|---|---:|---:|
| Strict standalone JSON | 0/6 | 6/6 |
| Required keys in strictly parsed output | 0/6 | 6/6 |
| Semantic priority matches (manual) | 6/6 | 3/6 |
| Manual rubric score | 52/60 (86.67%) | 43.5/60 (72.50%) |
| Mean latency (s) | 21.25 | 27.13 |
| Mean per-case tokens/s | 12.58 | 8.18 |

Fine-tuning improved standalone JSON compliance by 100 percentage points but reduced semantic priority accuracy and manual quality. Required-key presence is not full schema validation. See [EVALUATION.md](EVALUATION.md) for details and historical results.

## Safety

Neither model is validated for production. Do not automatically execute commands, suppress alerts, change configurations or perform remediation. Qualified human review is required. No live production integration has been implemented.

## Proposed roadmap (not implemented)

Improve factual grounding and uncertainty handling; define priority policy; enforce JSON schema; add deterministic safety checks and human approval; expand held-out evaluation and optimize inference.

## Author

Prashant Kumar Singh — Adaption Adaptive Intelligence Challenge, December 2026.

## Licensing

No new repository license is granted here. The exported adapter metadata lists license: other. Verify applicable base-model, adapter and dataset terms before redistribution or commercial use.
