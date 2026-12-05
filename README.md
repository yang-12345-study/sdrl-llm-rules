# SDRL LLM-Extracted Rules

Complete frozen high-level expert-selection rules and result artifacts for 1v2 reach–avoid tasks in 3D kinematics and Aero dynamics. This repository publishes **14 frozen policies from seven archived LLM runs**, including every custom feature formula, exact thresholds, original frozen files and result summaries.

## Current paper rules

The designated SDRL-Rule is **Claude Opus 5.5**, with independently frozen 3D and Aero policies:

- [3D full rule and formulas](docs/rules/M5_claude__3d.md): `3d_r3_k0`, 4 splits, 5 leaves.
- [Aero full rule and formulas](docs/rules/M5_claude__aero.md): `aero_r1_k1`, 7 splits, 8 leaves.

`current_sdrl_rule: true` marks these two entries in [rules.json](rules.json). Original policy and frozen-file SHA-256 identities are preserved. The files were copied from the designated paper archive; no thresholds were refitted and no training or LLM API calls were made for this release.

## Rule gallery

| Archived model label | Domain | Current paper rule | Structure | Original Common Hard result | Readable rule |
|---|---|---|---|---:|---|
| Claude Opus 5.5 | 3d | **Yes** | tree | 670/1000 (67.0%) | [Full rule](docs/rules/M5_claude__3d.md) |
| Claude Opus 5.5 | aero | **Yes** | tree | 912/1000 (91.2%) | [Full rule](docs/rules/M5_claude__aero.md) |
| Claude Fable 5 | 3d | No | tree | 658/1000 (65.8%) | [Full rule](docs/rules/M5_fable_5__3d.md) |
| Claude Fable 5 | aero | No | tree | 884/1000 (88.4%) | [Full rule](docs/rules/M5_fable_5__aero.md) |
| Claude Fable 5.2 | 3d | No | tree | 590/1000 (59.0%) | [Full rule](docs/rules/M5_fable_5_2__3d.md) |
| Claude Fable 5.2 | aero | No | tree | 842/1000 (84.2%) | [Full rule](docs/rules/M5_fable_5_2__aero.md) |
| GPT-6.1 | 3d | No | tree | 640/1000 (64.0%) | [Full rule](docs/rules/M5_gpt_6_1__3d.md) |
| GPT-6.1 | aero | No | table | 879/1000 (87.9%) | [Full rule](docs/rules/M5_gpt_6_1__aero.md) |
| GPT-6 | 3d | No | table | 618/1000 (61.8%) | [Full rule](docs/rules/M5_gpt_6__3d.md) |
| GPT-6 | aero | No | tree | 879/1000 (87.9%) | [Full rule](docs/rules/M5_gpt_6__aero.md) |
| GPT-5.6 | 3d | No | table | 632/1000 (63.2%) | [Full rule](docs/rules/M5_gpt_5_6__3d.md) |
| GPT-5.6 | aero | No | tree | 840/1000 (84.0%) | [Full rule](docs/rules/M5_gpt_5_6__aero.md) |
| DeepSeek-v4.1-flash | 3d | No | tree | 618/1000 (61.8%) | [Full rule](docs/rules/M5_deepseek__3d.md) |
| DeepSeek-v4.1-flash | aero | No | table | 807/1000 (80.7%) | [Full rule](docs/rules/M5_deepseek__aero.md) |

## Results and execution

- [Evaluation and timing tables](docs/results.md): seven-model Common Hard comparison, current-rule campaign, C00–C15, separate backend transfer, and distinct timing scopes.
- [Archived model and extraction-ablation rows](docs/extraction_archive.md).
- [Input schema](docs/input_schema.md): input order, action IDs and numeric behavior.
- [Exact machine-readable model comparison](results/model_comparison.csv).
- [Original Python runtime](runtime/rule_runtime.py) and [feature expression evaluator](runtime/featexpr.py).
- [Original Linux native source](native/rules_native.cpp) and [archived binary](native/rules_native.so).

Action **0 = Pure**, **1 = Residual**. The selector itself requires no neural network, no fitting, no online LLM, and no API key. Its input still includes two expert candidate actions. The complete controller therefore still requires the experts or equivalent action providers. This repository does not include expert weights, a simulator, or the full extraction workbench.

## Try a frozen rule

```bash
python -m pip install -r requirements.txt
python tools/predict_rule.py --rule M5_claude__3d --input examples/3d_inputs.npy --limit 10
python tools/verify_release.py
```

Input examples are archived real Medium-state feature vectors, not newly generated simulations. The reference tree router expects one state at a time; the CLI loops over rows. The shipped `.so` is a Linux artifact and is not a Windows DLL. Recompile the supplied C++ source for other systems if needed.

```bash
g++ -O3 -std=c++17 -shared -fPIC native/rules_native.cpp -o native/rules_native.so
```

The original parity record reports 1,024/1,024 matched decisions per rule, across all 14 rules, plus custom-feature checks. This is sampled implementation parity, not proof for all possible inputs.

## Reading the evidence

The 67.0% (3D) and 91.2% (Aero) current-rule scores refer to the original Gym Common Hard expert binding, 1,000 cases per domain. Other reports may use different expert/backend bindings; those are labeled separately. Campaign results describe particular frozen policies, not independent-training-seed averages. No aggregate performance should be inferred from selected demonstration videos. Historical ablations remain historical; their budgets are not assumed equal.

Model names are the experiment archive's display labels. These labels are not a substitute for provider API-version records. Full private conversations, API configuration, scheduler logs, and intermediate rollout shards are outside this result-display release.

## Repository contents

```text
rules.json                 All 14 exact frozen policy entries
rules/                     One JSON entry per rule
frozen/                    Seven original frozen.json files
docs/rules/                Complete trees/tables and formula programs
docs/results.md            Human-readable result tables
runtime/                   Original NumPy reference interpreter
native/                    Archived C++ implementation and Linux binary
examples/                  Archived 3D and Aero input vectors
results/                   Evaluation, ablation and diagnostic summaries
timing/                    Timing tables, raw samples and parity records
tools/                     Prediction and integrity-check helpers
provenance/                Source identities and imported-file hashes
SHA256SUMS                 Published-file checksums
```

## Related repositories

- [Gym comparison videos](https://github.com/yang-12345-study/SDRL-Gym-Comparison-Videos)
- [MuJoCo and real-robot videos](https://github.com/yang-12345-study/SDRL-MuJoCo-RealRobot-Videos)
- [SDRL Gymnasium](https://github.com/yang-12345-study/SDRL-1v2-Gymnasium)
- [SDRL MuJoCo](https://github.com/yang-12345-study/SDRL-1v2-MuJoCo)
