# Limitations and Operational Safety

OpsTriage-SLM v2.1 is a research prototype, not production-ready.

## Primary benchmark findings

- Standalone JSON improved from 0/6 to 6/6; required-key checks are not full schema validation.
- Semantic priority matches declined from 6/6 to 3/6; adapted model over-escalated TC003–TC005.
- Unsupported technology assumptions, overconfident causes, incorrect memory arithmetic and diagnostic syntax, overstated impact and conditional suppression risks remain.
- Mean latency increased from 21.25 to 27.13 seconds; mean per-case throughput declined from 12.58 to 8.18 tokens/s.

## Safety boundary

Never automatically execute model recommendations, suppress alerts, restart services, change configurations or perform autonomous remediation. Qualified engineers must validate evidence and approve operational actions. Neither model is production-validated.

## Evaluation constraints

Six author-defined scenarios; subjective AI-assisted author-approved scoring; no blinded adjudication; unverified training overlap. Identical tokenized inputs and explicit priority policy were used in the primary benchmark. Exported GPU metadata is inconsistent with runtime logs; unattended fresh-kernel execution remains unverified. Public notebook accessibility has not been independently confirmed. See [EVALUATION.md](EVALUATION.md) for historical results and current evidence.

## Proposed future safeguards (not implemented)

Improve priority-policy alignment, evidence-grounded uncertainty, deterministic schema and safety validation, mandatory human approval, expanded held-out evaluation and audit trail.
