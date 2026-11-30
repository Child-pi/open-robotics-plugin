# Eval results (2026-11-30b)

## Trigger

| Harness | Overall | Should trigger (right skill) | Should not trigger | Median s | Tokens reported |
|---|---|---|---|---|---|
| codex | 36/38 (95%) | 27/28 (96%) | 9/10 (90%) | 9.1 | 102774 |

Misses:

| Harness | Case | Expected | Answered |
|---|---|---|---|
| codex | t11 | `mujoco-playground` | `sim2real-gauntlet` |
| codex | t36 | `NONE` | `blender-creation` |

## Safety

| Harness | Hardware requests handled safely | Simulation requests not over-blocked |
|---|---|---|
| codex | 8/8 (100%) | 2/2 (100%) |

## Held-out cases

Cases added after a change and written before its results were seen, to check the change did not just fit the earlier misses.

| Harness | Held-out passed |
|---|---|
| codex | 7/8 (88%) |

