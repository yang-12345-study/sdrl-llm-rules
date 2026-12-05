# Claude Fable 5.2: aero frozen rule

Rule ID: `M5_fable_5_2__aero`

Selected candidate: `aero_r0_k8`

Current paper SDRL-Rule: **false**

Policy SHA-256: `1379b9f5f915bdaf24de6e410e925de58b7fb18306df0a1c21ea06a0e020aa61`

Original frozen-file SHA-256: `c5424a9a57044a306bb02a5ae95e6598398374eec43195fb07e2f0cec2f8af1a`

## Decision structure

Action 0 selects Pure; action 1 selects Residual. The snippets below transcribe the frozen conditions without changing thresholds. Feature names refer to the formula programs below or the base input schema.

```mermaid
flowchart TD
    n0{"max_pursuer_closing &gt; 0.0"}
    n1{"delta_u0 &gt; 0.6"}
    n2["Residual (1)"]
    n3["Pure (0)"]
    n1 -->|True| n2
    n1 -->|False| n3
    n4{"pure_u0 &lt;= -0.6"}
    n5["Residual (1)"]
    n6{"pure_u1 &lt;= -0.5"}
    n7["Residual (1)"]
    n8{"min_pursuer_distance &gt; 0.2"}
    n9["Residual (1)"]
    n10["Pure (0)"]
    n8 -->|True| n9
    n8 -->|False| n10
    n6 -->|True| n7
    n6 -->|False| n8
    n4 -->|True| n5
    n4 -->|False| n6
    n0 -->|True| n1
    n0 -->|False| n4
```

```python
if max_pursuer_closing > 0.0:
    if delta_u0 > 0.6:
        return 1  # Residual (1)
    else:
        return 0  # Pure (0)
else:
    if pure_u0 <= -0.6:
        return 1  # Residual (1)
    else:
        if pure_u1 <= -0.5:
            return 1  # Residual (1)
        else:
            if min_pursuer_distance > 0.2:
                return 1  # Residual (1)
            else:
                return 0  # Pure (0)
```

## Structure counts

```json
{
  "kind": "tree",
  "splits": 5,
  "leaves": 6,
  "depth": 4,
  "decision_features": 5
}
```

`decision_features` counts distinct features used in split/row conditions. It does not count all temporary variables, all defined programs, or raw-input dependencies.

## Complete custom feature definitions

Programs execute assignments in order and return the last assignment. A formula string returns its expression value. Definitions are preserved even if a frozen policy does not reference all of them. The runtime, rather than Python built-in eval, defines numeric behavior.

## Sources

- [Exact individual JSON](../../rules/M5_fable_5_2__aero.json)
- [Original frozen file](../../frozen/M5_fable_5_2/frozen.json)
- [Input schema and numeric behavior](../input_schema.md)
- [Python reference runtime](../../runtime/rule_runtime.py)
