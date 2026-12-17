# Limitations and Operational Safety

OpsTriage-SLM v2.1 is a research prototype, not production-ready.

## Observed defects

- Unsupported incident metadata, recovery estimates, metrics and technology assumptions.
- Unsafe recommendations to suppress active infrastructure or customer-impact alerts.
- Potentially disruptive diagnostic recommendations.
- Overconfident root-cause claims despite missing or conflicting evidence.
- JSON wrapped in Markdown or accompanied by extra prose.
- Higher observed inference latency.

## Safety boundary

Never automatically execute model recommendations, suppress alerts, restart services, change configurations or perform autonomous remediation. Qualified engineers must validate evidence and approve operational actions.

## Evaluation constraints

Six manually scored scenarios; unverified training overlap and exact prompt equivalence; undefined priority taxonomy; formal JSON validation pending; full fresh-runtime notebook reproducibility unresolved. No live production validation.

## Proposed future safeguards (not implemented)

Explicit priority policy, evidence-grounded uncertainty, deterministic schema and safety validation, mandatory human approval, expanded held-out evaluation and audit trail.
