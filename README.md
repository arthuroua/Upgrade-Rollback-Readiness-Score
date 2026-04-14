# Upgrade-Rollback-Readiness-Score

Action-oriented model for protocol upgrade rollback readiness.

## Why this model
Most upgrade models estimate failure risk. This model estimates whether the team can recover quickly if an upgrade fails.

## Input
Tensor: `float_input` shape `[N, 10]`

Feature order:
1. rollback_script_coverage
2. rollback_drill_success_rate
3. signer_quorum_availability
4. emergency_path_clarity
5. timelock_flexibility
6. canary_rollout_coverage
7. post_upgrade_monitoring_quality
8. dependency_change_complexity
9. governance_delay_norm
10. rollback_state_snapshot_quality

## Output
Per row:
1. rollback_readiness_score (0..100, higher is better)
2. estimated_rollback_minutes (5..180)
3. action_id
   - 0 ship_ok
   - 1 ship_with_guard
   - 2 delay_release
   - 3 block_release
4. confidence (0..1)
5. reason_code_id
   - 0 healthy_readiness
   - 1 missing_rollback_script
   - 2 low_drill_success
   - 3 signer_quorum_risk
   - 4 no_canary_coverage
   - 5 weak_monitoring
   - 6 governance_delay
   - 7 high_change_complexity
