# Archived extraction and ablation results

All 69 rows of the original extraction table are preserved here, including historical additional models and ablations beyond the seven-model gallery. These are not all designated paper rules. Budgets and round counts differ across archived configurations. Missing fields are displayed as a dash. Token fields in the JSON are run-level archival records and should not be added across domains.

| Run | Domain | Selected tag | Hard success (%) | Structure | Features (archive field) | Dev Medium successes | Confirmation successes | Mean switches (rounded) |
|---|---|---|---:|---|---:|---:|---:|---:|
| M5_claude | 3d | `3d_r3_k0` | 67.0 | 4 splits, 5 leaves | 3 | 132 | 136 | 13.2 |
| M5_claude | aero | `aero_r1_k1` | 91.2 | 7 splits, 8 leaves | 4 | 150 | 149 | 13.9 |
| M5_deepseek | 3d | `3d_r0_k8` | 61.8 | 4 splits, 5 leaves | 2 | 126 | 135 | 17.5 |
| M5_deepseek | aero | `aero_r2_k1` | 80.7 | 5 rules, 10 conditions | 2 | 150 | 150 | 33.5 |
| M5_fable_5 | 3d | `3d_r2_k1` | 65.8 | 3 splits, 4 leaves | 2 | 133 | 128 | 16.3 |
| M5_fable_5 | aero | `aero_r0_k6` | 88.4 | 6 splits, 7 leaves | 1 | 150 | 150 | 16.1 |
| M5_fable_5_2 | 3d | `3d_r3_k9` | 59.0 | 9 splits, 10 leaves | 7 | 128 | 135 | 22.4 |
| M5_fable_5_2 | aero | `aero_r0_k8` | 84.2 | 5 splits, 6 leaves | 0 | 150 | 148 | 14.6 |
| M5_glm | 3d | `3d_r2_k9` | 55.9 | 6 rules, 13 conditions | 3 | 122 | 131 | 28.7 |
| M5_glm | aero | `aero_r1_k0` | 82.6 | 4 rules, 4 conditions | 3 | 150 | 148 | 28.4 |
| M5_gpt_5_6 | 3d | `3d_r3_k8` | 63.2 | 3 rules, 5 conditions | 3 | 129 | 136 | 15.3 |
| M5_gpt_5_6 | aero | `aero_r1_k4` | 84.0 | 5 splits, 6 leaves | 3 | 150 | 148 | 46.7 |
| M5_gpt_6 | 3d | `3d_r1_k10` | 61.8 | 2 rules, 5 conditions | 1 | 139 | 135 | 16.6 |
| M5_gpt_6 | aero | `aero_r2_k0` | 87.9 | 17 splits, 18 leaves | 4 | 150 | 148 | 19.7 |
| M5_gpt_6_1 | 3d | `3d_r2_k7` | 64.0 | 4 splits, 5 leaves | 3 | 128 | 135 | 20.3 |
| M5_gpt_6_1 | aero | `aero_r0_k10` | 87.9 | 7 rules, 22 conditions | 7 | 150 | 147 | 5.6 |
| M5_grok_4_5 | 3d | `3d_r1_k3` | 61.4 | 4 rules, 8 conditions | 3 | 130 | 128 | 18.6 |
| M5_grok_4_5 | aero | `aero_r1_k11` | 74.2 | 4 rules, 7 conditions | 4 | 150 | 146 | 32.7 |
| AB5_no_confirm | 3d | `3d_r2_k0` | 61.7 | 2 splits, 3 leaves | 2 | 133 | None | 14.9 |
| AB5_no_critical | 3d | `3d_r2_k0` | 64.9 | 7 rules, 12 conditions | 7 | 133 | 140 | 17.1 |
| AB5_no_dagger | 3d | `3d_r0_k4` | 58.7 | 3 splits, 4 leaves | 2 | 127 | 133 | 10.2 |
| AB5_no_feature_tools | 3d | `3d_r0_k3` | 49.6 | 6 rules, 7 conditions | 0 | 121 | 117 | 11.1 |
| AB5_no_field_notes | 3d | `3d_r2_k10` | 63.3 | 7 rules, 11 conditions | 4 | 134 | 132 | 11.0 |
| AB5_no_focus | 3d | `3d_r1_k11` | 66.1 | 7 rules, 13 conditions | 7 | 134 | 138 | 15.8 |
| AB5_no_history | 3d | `3d_r2_k1` | 65.5 | 4 splits, 5 leaves | 4 | 131 | 139 | 17.1 |
| AB5_no_offline_eval | 3d | `3d_r2_k4` | 69.0 | 4 splits, 5 leaves | 4 | 136 | 141 | 13.4 |
| AB5_no_physics_brief | 3d | `3d_r1_k0` | 65.1 | 2 splits, 3 leaves | 1 | 130 | 134 | 14.7 |
| AB5_no_program_tool | 3d | `3d_r2_k3` | 60.9 | 10 rules, 19 conditions | 10 | 129 | 126 | 10.8 |
| AB5_no_snippets | 3d | `3d_r2_k11` | 65.1 | 6 rules, 13 conditions | 6 | 134 | 143 | 15.2 |
| AB5_no_subset_stats | 3d | `3d_r2_k4` | 63.2 | 6 rules, 7 conditions | 5 | 133 | 139 | 16.4 |
| AB5_no_teacher_stats | 3d | `3d_r2_k4` | 68.6 | 3 splits, 4 leaves | 3 | 132 | 139 | 43.0 |
| AB5_no_threshold_scan | 3d | `3d_r2_k4` | 63.6 | 7 rules, 15 conditions | 9 | 133 | 136 | 18.9 |
| AB5_single_worker | 3d | `3d_r0_k1` | 63.2 | 7 rules, 10 conditions | 5 | 131 | 133 | 12.2 |
| ABC_no_confirm | 3d | `3d_r1_k0` | 59.5 | 9 splits, 10 leaves | 5 | 129 | None | 9.9 |
| ABC_no_confirm | aero | `aero_r1_k1` | 86.3 | 6 splits, 7 leaves | 2 | 150 | None | 18.1 |
| ABC_no_critical | 3d | `3d_r2_k1` | 62.5 | 4 rules, 11 conditions | 5 | 130 | 134 | 12.1 |
| ABC_no_critical | aero | `aero_r0_k10` | 86.8 | 4 splits, 5 leaves | 0 | 149 | 147 | 13.2 |
| ABC_no_dagger | 3d | `3d_r1_k0` | 59.9 | 7 splits, 8 leaves | 4 | 126 | 128 | 11.8 |
| ABC_no_dagger | aero | `aero_r1_k2` | 88.7 | 8 rules, 9 conditions | 1 | 149 | 148 | 9.8 |
| ABC_no_feature_tools | 3d | `3d_r2_k2` | 55.5 | 7 rules, 16 conditions | 0 | 123 | 122 | 15.0 |
| ABC_no_feature_tools | aero | `aero_r1_k1` | 87.9 | 5 rules, 12 conditions | 0 | 150 | 149 | 19.0 |
| ABC_no_field_notes | 3d | `3d_r0_k1` | 66.5 | 3 splits, 4 leaves | 1 | 132 | 133 | 10.7 |
| ABC_no_field_notes | aero | `aero_r1_k0` | 88.0 | 8 splits, 9 leaves | 3 | 150 | 146 | 10.9 |
| ABC_no_focus | 3d | `3d_r1_k0` | 59.0 | 5 splits, 6 leaves | 3 | 127 | 129 | 10.8 |
| ABC_no_focus | aero | `aero_r1_k7` | 86.6 | 6 splits, 7 leaves | 1 | 150 | 148 | 15.5 |
| ABC_no_history | 3d | `3d_r0_k0` | 56.7 | 7 splits, 8 leaves | 4 | 125 | 124 | 10.6 |
| ABC_no_history | aero | `aero_r0_k1` | 87.1 | 8 splits, 9 leaves | 3 | 150 | 147 | 14.2 |
| ABC_no_offline_eval | 3d | `3d_r1_k1` | 53.8 | 5 splits, 6 leaves | 3 | 121 | 125 | 24.7 |
| ABC_no_offline_eval | aero | `aero_r1_k1` | 88.9 | 7 splits, 8 leaves | 1 | 150 | 148 | 19.1 |
| ABC_no_physics_brief | 3d | `3d_r1_k7` | 60.2 | 3 splits, 4 leaves | 1 | 135 | 133 | 15.7 |
| ABC_no_physics_brief | aero | `aero_r1_k0` | 85.3 | 6 splits, 7 leaves | 2 | 150 | 147 | 12.5 |
| ABC_no_program_tool | 3d | `3d_r2_k2` | 59.0 | 6 rules, 15 conditions | 6 | 125 | 133 | 14.9 |
| ABC_no_program_tool | aero | `aero_r1_k10` | 91.4 | 9 rules, 16 conditions | 7 | 150 | 146 | 21.8 |
| ABC_no_snippets | 3d | `3d_r1_k5` | 61.0 | 7 rules, 11 conditions | 6 | 130 | 132 | 17.0 |
| ABC_no_snippets | aero | `aero_r0_k11` | 88.5 | 4 splits, 5 leaves | 0 | 148 | 149 | 10.0 |
| ABC_no_subset_stats | 3d | `3d_r0_k7` | 52.6 | 5 splits, 6 leaves | 3 | 128 | 126 | 10.1 |
| ABC_no_subset_stats | aero | `aero_r0_k8` | 86.2 | 7 splits, 8 leaves | 2 | 150 | 149 | 9.1 |
| ABC_no_teacher_stats | 3d | `3d_r1_k8` | 65.3 | 5 splits, 6 leaves | 5 | 133 | 138 | 17.9 |
| ABC_no_teacher_stats | aero | `aero_r0_k2` | 80.5 | 3 splits, 4 leaves | 3 | 150 | 148 | 55.6 |
| ABC_no_threshold_scan | 3d | `3d_r1_k4` | 63.5 | 7 rules, 11 conditions | 6 | 133 | 133 | 20.8 |
| ABC_no_threshold_scan | aero | `aero_r1_k10` | 88.5 | 4 rules, 13 conditions | 1 | 149 | 148 | 14.8 |
| ABC_single_worker | 3d | `3d_r1_k2` | 60.4 | 4 rules, 6 conditions | 3 | 128 | 129 | 18.0 |
| ABC_single_worker | aero | `aero_r2_k0` | 88.5 | 10 rules, 15 conditions | 1 | 149 | 147 | 15.3 |
| FULL_gpt_6_1_1round | 3d | `—` | 56.6 | — | — | — | — | 6.8 |
| FULL_gpt_6_1_3rounds | 3d | `—` | 64.0 | — | — | — | — | 20.3 |
| FULL_claude_1round | 3d | `—` | 66.6 | — | — | — | — | 13.6 |
| FULL_claude_3rounds | 3d | `—` | 66.5 | — | — | — | — | 13.3 |
| FULL_claude_1round | aero | `—` | 87.1 | — | — | — | — | 14.4 |
| FULL_claude_3rounds | aero | `—` | 91.2 | — | — | — | — | 13.9 |

The source fields retain their archive meanings. The `features` field must not be equated with the distinct split-feature count recomputed from final policies. Full paired results and token fields are retained in [the original table](../results/extraction_archive/table.json).
