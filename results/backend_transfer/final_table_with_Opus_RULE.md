# Final panel with frozen Opus RULE

| Backend | Pure Medium | Residual Medium | SDRL-NN | Current Opus RULE | Historical RF16 |
|---|---:|---:|---:|---:|---:|
| 3D MuJoCo V14 (2000) |48.8|51.1|67.0|34.65|69.0|
| Aero original Gym deployment (1000) |64.2|69.3|89.0|90.8|87.4|

True Aero MuJoCo V14 Opus zero-shot transfer:566/2000=28.30%, separate from the Gym panel.

48M (3D) and 24M (Aero) Medium checkpoints were chosen after seeing per-checkpoint Hard curves; equal-budget endpoints: 3D 80M 51.2/65.0, Aero 82M 36.6/59.3

Paired bootstrap intervals and exact McNemar/Holm tests: final_table_with_Opus_RULE.json. Original final table and checkpoints were not modified.
