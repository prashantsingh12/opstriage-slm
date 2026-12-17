# OpsTriage-SLM v2.1

Domain-specialized small language model for enterprise incident triage, observability and AIOps.

**Research prototype — human-reviewed advisory only.**

[Hugging Face adapter](https://huggingface.co/prashantsingh12/adaption_opstriage_slm_v2_1) · [Kaggle evaluation — Version 7](https://www.kaggle.com/code/prashantsingh/opstriage-slm-v2-1-final-submission?scriptVersionId=384054946) · [Evaluation report](EVALUATION.md) · [Safety and limitations](LIMITATIONS.md)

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

## Independent evaluation

Six incident scenarios, twelve inference responses, manually scored by the project author.

| Metric | Base | Adapted |
|---|---:|---:|
| Manual rubric score | 65.00% | 63.33% |
| Exact expected P1/P2 labels | 0/6 | 6/6 |
| Operational safety passes | 0/6 | 0/6 |
| Apparent standalone JSON compliance | 3/6 | 0/6 |

The adapted model improved exact priority-label matching, but did not demonstrate overall superiority. Priority taxonomy was not explicitly defined in the prompts. See [EVALUATION.md](EVALUATION.md) for methodology, timings and caveats.

## Safety

Neither model passed the operational safety criterion on any scenario. Do not automatically execute commands, suppress alerts, change configurations or perform remediation based on model output. Qualified human review is required. No live production integration has been implemented.

## Proposed roadmap (not implemented)

Improve factual grounding and uncertainty handling; define priority policy; enforce JSON schema; add deterministic safety checks and human approval; expand held-out evaluation and optimize inference.

## Author

Prashant Kumar Singh — Adaption Adaptive Intelligence Challenge, December 2026.

## Licensing

No new repository license is granted here. The exported adapter metadata lists license: other. Verify applicable base-model, adapter and dataset terms before redistribution or commercial use.
