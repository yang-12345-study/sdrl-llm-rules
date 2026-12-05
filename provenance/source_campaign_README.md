# Current SDRL-RULE: Claude Opus 5.5

The user designated `LLM规则v2_模仿CPS-NN_20261130/llm_runs/M5_claude/frozen.json` as the current SDRL-RULE. `CURRENT_SDRL_RULE.json` pins the independently frozen 3D and Aero policies and their SHA-256 identities. Old RF16, RF256, CART and other LLM policies keep their historical algorithm identities.

## Server locations

Primary complete-paper campaign: `root@124.174.13.117:17880`, `/data/paper_full_project_20261114/02_experiments/LLM_RULE_Opus55_20261201/`.

Idle-host timing and V14 evaluations: `lzhaowang@8.146.234.217:22`, `/data/lzhaowang/cps_v12/llm_rule_replacement_20261201/`. Completed artifacts are mirrored under `lzhaowang_completed/` in the primary campaign. Clean timing has its own mirror `timing_clean_lzhaowang/`.

## Existing results and replacement scope

- Main LLM CommonHard, same frozen original Gym experts: Opus 670/1000 (3D) and 912/1000 (Aero). 69 existing strict-Medium model/ablation result rows are retained under `existing_llm/`; full dialogues and runs remain in the complete-paper LLM snapshot.
- The main campaign adds detailed terminals, absolute episode lengths, dynamic versus initial-choice hold, Medium, independent Hard, C00-C15, observation noise, pursuer policies and paired joint perturbations. Pure, Residual and SDRL-NN are evaluated on the same newly declared perturbation cases. C15 and other exact duplicates are reused by bank identity.
- The common Aero GoalGuard source is copied verbatim. Its eight-condition four-controller campaign is separate from the unguarded campaign.
- The current 4/7-split trees have 5/8 leaves. One leaf action is inverted at a time for the current causal diagnostic. No threshold is refitted; these results are not the old 20-path CART-deletion study.
- Current Opus/NN world-state trajectories are collected separately because old Opus summary rows do not contain absolute positions. Old figure cases and legacy libraries are not relabeled as new Opus results.
- Low-level PPO, SAC/TD3, reward, capacity and NN-input training studies that do not contain a RULE controller require no retraining solely because the router changes. The actual existing frozen expert checkpoints are used; current identical-reward training code does not retroactively change their historical reward profiles.

`EXPERIMENT_REPLACEMENT_MAP.csv` maps all G01-G34 groups and the V14/final-panel extensions. Running, completed, historical and hardware-specific evidence are explicitly separated. Server timing does not replace board measurements.

## Running evaluations

`evaluation_plan.json`: 180 main conditions, 162,000 episodes, 12 single-thread CPU workers.
`guard_evaluation_plan.json`: 32,000 episodes, 2 CPU workers.
`path_evaluation_plan.json`: 13,000 episodes, 2 CPU workers.
`trajectory_evaluation_plan.json`: 4,000 episodes, 2 CPU workers.

These are finite evaluation jobs, not scheduled or recurring tasks. They neither start training nor make LLM API requests. Each owner has a lock and each completed shard has a matching identity and row checksum. Original source and model files are read-only. Consult `<evaluation_folder>/status.json`, `smoke.json`, any `failure.json`/`task_errors.json`, and `COMPLETE.json`. A launch receipt or partial shard is not a completed result table.

`finalize_once.py` is one finite dependent postprocessing job for these four owners, with a24-hour deadline. After all four complete, it derives guard execution occupancy, paired guard/path tests and current trajectory examples, then creates and rereads a SHA-verified archive at `/data/paper_full_project_20261114/98_transfer/Opus_RULE_20261201/complete_results.tar.gz`. `FINALIZE_STATUS.json` records its state; `COMPLETE_BACKUP_RECEIPT.json` confirms an actual archive. It creates no cron or recurring backup job and never restarts an evaluation or uploads HF artifacts.

`summarize.py` runs after the main evaluation. It emits only complete groups to `reports/`, including success/caught/other failures, occupancy/dwell, paired comparisons, McNemar/Holm tests, arrival-time differences, C16 means/sample variances/quartiles, seven-pair factor contrasts, unfiltered opponent means/order contrasts, and joint interactions. It also builds updated figure8 data with the current Opus column and clearly labeled archived reference columns.

## Timing

Authoritative clean-host run: AMD EPYC 9A75, CPU0, single thread, batch1, 200 warmups, 3 batches of 1,000 calls for each of 14 frozen rules: Opus5.5, Fable5, Fable5.2, GPT6.1, GPT6, GPT5.6, DeepSeek-v4.1-flash, each in both domains. All use the same 1,024 real Medium states per domain.

Every rule matches the reference Python output on all 1,024 states. Custom-feature values are also compared; actual closed-loop preflight checks reference decisions on visited states. This is sampled implementation parity, not a mathematical proof for every possible float input.

`timing_clean_lzhaowang/timing/deployment_boundary_summary.csv` is the production NumPy-to-C++ wrapper timing: pointer creation, physical/custom formulas and condition routing are included. Both expert NNs, gate-observation packing, PN composition, the simulator, disk loading and compilation are excluded. `summary.csv` also separates native-only, cached-pointer bridge, and original Python interpreter scopes. Original Python interpretation takes longer; the microsecond results refer to native compiled execution. No online LLM request happens at deployment.

Raw samples, batch means, mean/standard deviation/median/p95, hardware metadata, C++ source, binary and parity receipts are retained. The first 4090 timing is preserved as a loaded-host diagnostic; the clean idle-host run is authoritative. Means include scheduling outliers; do not silently discard them.

## Backend transfer results

The unchanged Gym Opus rules were projected from V14 world states to their original physical feature definitions. The V14 experts still receive their native31-channel observations. Projection was checked against the original Gym observation generator, and native/Python routing was checked during real closed-loop smoke episodes. This is a new zero-shot backend-transfer experiment, not a V14-trained rule.

| Binding | Cases | Opus success |
|---|---:|---:|
| Main LLM 3D Gym | 1000 | 67.0% |
| Main LLM Aero Gym | 1000 | 91.2% |
| 3D MuJoCo V14, confirm Hard | 2000 | 34.65% |
| Aero MuJoCo V14, confirm Hard | 2000 | 28.30% |
| Final archive Aero Gym deployment binding | 1000 | 90.8% |

The final Aero archive is Gym, despite being stored alongside MuJoCo. Its old NN and RF16 values are89.0% and87.4%. Do not substitute the main LLM91.2% result for this binding. The MuJoCo drops are retained; no Hard tuning was performed to improve the transferred rule. Original Hard checkpoint-selection disclosures in the source final archive remain intact.

## Reproduction and preservation

The frozen environment/runtime/weights, C16 banks, rule files and timing inputs are in `runtime/`, `testsets/`, `frozen/` and `timing_inputs/`, checked by `INPUT_SNAPSHOT.json`. The main interpreter is `/data/paper_full_reproduction_20261128/envs/offpolicy_torch270_cpu/bin/python`; V14 uses `/data/lzhaowang/cps_v12/env/bin/python`.

Use completed-shard checks to resume an interrupted evaluation rather than launching overlapping owners. Source archives, old result tables, and the original49-table workflow remain unchanged. No HF upload or board measurement is claimed by this campaign unless a separate verified receipt exists.
