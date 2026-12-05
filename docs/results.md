# Evaluation results

## Original frozen-rule Common Hard evaluation

All seven model comparisons use the archived original Gym expert binding. Each rule/domain entry has 1,000 cases. These are evaluations of particular frozen policies, not averages over multiple independent RL or LLM training runs. Model display names are preserved from the experiment archive.

| Model | Domain | Goal reached | Teacher success | Rule-only / NN-only success | Mean switches |
|---|---|---:|---:|---:|---:|
| Claude Opus 5.5 | 3d | 670/1000 (67.0%) | 636/1000 | 101 / 67 | 13.169 |
| Claude Opus 5.5 | aero | 912/1000 (91.2%) | 897/1000 | 58 / 43 | 13.936 |
| Claude Fable 5 | 3d | 658/1000 (65.8%) | 636/1000 | 98 / 76 | 16.254 |
| Claude Fable 5 | aero | 884/1000 (88.4%) | 897/1000 | 52 / 65 | 16.101 |
| Claude Fable 5.2 | 3d | 590/1000 (59.0%) | 636/1000 | 56 / 102 | 22.408 |
| Claude Fable 5.2 | aero | 842/1000 (84.2%) | 897/1000 | 56 / 111 | 14.576 |
| GPT-6.1 | 3d | 640/1000 (64.0%) | 636/1000 | 84 / 80 | 20.307 |
| GPT-6.1 | aero | 879/1000 (87.9%) | 897/1000 | 51 / 69 | 5.553 |
| GPT-6 | 3d | 618/1000 (61.8%) | 636/1000 | 73 / 91 | 16.648 |
| GPT-6 | aero | 879/1000 (87.9%) | 897/1000 | 54 / 72 | 19.747 |
| GPT-5.6 | 3d | 632/1000 (63.2%) | 636/1000 | 90 / 94 | 15.276 |
| GPT-5.6 | aero | 840/1000 (84.0%) | 897/1000 | 40 / 97 | 46.677 |
| DeepSeek-v4.1-flash | 3d | 618/1000 (61.8%) | 636/1000 | 69 / 87 | 17.501 |
| DeepSeek-v4.1-flash | aero | 807/1000 (80.7%) | 897/1000 | 31 / 121 | 33.478 |

## Current Opus campaign: selected summary rows

The complete campaign table contains 180 rows and is retained as [CSV](../results/campaign/evaluation_summary.csv) and [JSON](../results/campaign/evaluation_summary.json). Its experiment bindings must not be silently merged with other archived tables. `opus_hold` makes the initial Opus choice and holds it for the episode.

| Domain | Group | Method | Goal reached | Mean switches | Teacher agreement on rule states |
|---|---|---|---:|---:|---:|
| 3d | common_hard | opus | 670/1000 (67.0%) | 13.169 | 56.20% |
| 3d | common_hard_hold | opus_hold | 428/1000 (42.8%) | 0.000 | — |
| 3d | common_medium | opus | 907/1000 (90.7%) | 13.882 | — |
| 3d | independent_hard | opus | 662/1000 (66.2%) | 13.353 | — |
| 3d | independent_hard | nn | 677/1000 (67.7%) | 51.132 | — |
| 3d | independent_hard | pure | 482/1000 (48.2%) | 0.000 | — |
| 3d | independent_hard | pn_residual | 413/1000 (41.3%) | 0.000 | — |
| aero | common_hard | opus | 912/1000 (91.2%) | 13.936 | 69.23% |
| aero | common_hard_hold | opus_hold | 731/1000 (73.1%) | 0.000 | — |
| aero | common_medium | opus | 991/1000 (99.1%) | 15.237 | — |
| aero | independent_hard | opus | 896/1000 (89.6%) | 13.281 | — |
| aero | independent_hard | nn | 888/1000 (88.8%) | 53.971 | — |
| aero | independent_hard | pure | 673/1000 (67.3%) | 0.000 | — |
| aero | independent_hard | pn_residual | 755/1000 (75.5%) | 0.000 | — |

`teacher_agreement_on_rule_states_percent` is a visited-state decision agreement, not a random-state offline fidelity estimate. Paired comparisons, noise, opponent-policy changes, guard experiments, and 13 leaf-action interventions are retained under `results/`. Historical extraction ablations are separately labeled in `results/extraction_archive/`; their round and budget differences must be read from the original protocol.

## C00–C15 scenario coverage

C15 is the matching Common Hard group and may be reused by bank identity rather than duplicated as another evaluation. The complete per-cell summaries are in [scenario16_mean_variance_quantiles.json](../results/campaign/scenario16_mean_variance_quantiles.json).

| Domain | Cells | Equal-weight mean success | Across-cell sample SD (pp) | Minimum / maximum |
|---|---:|---:|---:|---:|
| 3d | 16 | 83.8875% | 13.9353 | 58.5% / 98.0% |
| aero | 16 | 89.8438% | 11.9959 | 68.5% / 100.0% |

## Separate backend-transfer and deployment bindings

These results use the same frozen Gym rule on different bindings. They are not new V14-trained rules and must not replace the original Gym results above.

| Binding | Cases | Opus goal rate |
|---|---:|---:|
| 3D MuJoCo V14, confirm Hard | 2000 | 34.65% |
| Aero MuJoCo V14, confirm Hard | 2000 | 28.30% |
| Final Aero Gym deployment binding | 1000 | 90.8% |

These values are transcribed from the canonical campaign README; the mirrored derived final table is preserved under `results/backend_transfer/`. The lower zero-shot transfer scores are included. The final Aero archive uses Gym even though it is stored beside MuJoCo assets.

## Timing scopes

The clean-host rule-only wrapper timing includes NumPy pointer creation, physical/custom features and routing. It excludes expert networks, gate-observation packing and simulation. It is not full-system latency or a board measurement.

| Model | Domain | Wrapper mean (µs) | Median (µs) | p95 (µs) |
|---|---|---:|---:|---:|
| Claude Opus 5.5 | 3d | 1.960 | 1.480 | 2.200 |
| Claude Opus 5.5 | aero | 2.178 | 2.020 | 2.240 |
| Claude Fable 5 | 3d | 2.048 | 2.150 | 2.230 |
| Claude Fable 5 | aero | 1.293 | 1.190 | 1.260 |
| Claude Fable 5.2 | 3d | 1.331 | 1.200 | 1.410 |
| Claude Fable 5.2 | aero | 1.264 | 1.180 | 1.250 |
| GPT-6.1 | 3d | 1.366 | 1.280 | 1.360 |
| GPT-6.1 | aero | 1.492 | 1.390 | 1.490 |
| GPT-6 | 3d | 1.349 | 1.250 | 1.310 |
| GPT-6 | aero | 2.325 | 1.250 | 1.380 |
| GPT-5.6 | 3d | 1.445 | 1.340 | 1.420 |
| GPT-5.6 | aero | 1.394 | 1.290 | 1.371 |
| DeepSeek-v4.1-flash | 3d | 1.385 | 1.280 | 1.350 |
| DeepSeek-v4.1-flash | aero | 1.368 | 1.280 | 1.360 |

The clean-host protocol reports AMD EPYC 9A75, CPU0, one thread, batch size 1, 200 warmups and 3 × 1,000 timed calls per rule. Means retain scheduling outliers. Raw samples and original scope labels are included.

The separate same-boundary NN comparison contains router-only and full-decision scopes. For the current Opus rules:

| Domain | Scope | NN mean (µs) | Rule mean (µs) | Mean latency reduction |
|---|---|---:|---:|---:|
| 3d | router_only | 37.161 | 3.945 | 89.38% |
| 3d | full_decision | 191.344 | 154.000 | 19.52% |
| aero | router_only | 39.051 | 4.269 | 89.07% |
| aero | full_decision | 197.588 | 158.631 | 19.72% |

Original [same-boundary comparison CSV](../timing/vs_sdrl_nn/comparison_vs_sdrl_nn.csv) and [clean rule-only CSV](../timing/clean_rule_only/deployment_boundary_summary.csv) are separate experiments. Do not combine their values into one speedup. The benchmark records are historical measurements; publishing them does not constitute a new timing run.
