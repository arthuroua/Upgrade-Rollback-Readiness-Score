Upgrade-Rollback-Readiness-Score v1.00

Operational model for assessing rollback readiness before protocol upgrades.

Outputs:
- rollback_readiness_score (0-100)
- estimated_rollback_minutes (5-180)
- action_id (0 ship_ok, 1 ship_with_guard, 2 delay_release, 3 block_release)
- confidence (0-1)
- reason_code_id (0-7)
