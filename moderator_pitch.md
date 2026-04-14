Upgrade-Rollback-Readiness-Score focuses on a blind spot in protocol safety: recovery readiness.

Most upgrade models estimate whether an upgrade is risky. This model estimates whether the protocol can roll back quickly and safely when an upgrade fails in production.

It converts operational readiness signals?rollback script coverage, drill success, signer quorum availability, canary rollout coverage, monitoring quality, governance delay, and change complexity?into actionable outputs.

Why it matters:
- Incident losses are often amplified by slow rollback execution, not only by code defects.
- Teams need a pre-release operational gate, not just static contract risk analysis.
- Governance and multisig bottlenecks can turn a minor defect into a major outage.

Primary outputs:
- rollback_readiness_score
- estimated_rollback_minutes
- action recommendation (ship_ok / ship_with_guard / delay_release / block_release)
- dominant bottleneck reason code

Use cases:
- release management go/no-go checks
- change advisory boards for DeFi upgrades
- multisig/governance incident readiness monitoring
- quarterly operational resilience scoring for protocol teams

This model is action-oriented and operationally useful, complementing existing upgrade risk models instead of duplicating them.