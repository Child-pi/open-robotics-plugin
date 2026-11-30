# Eval results (2026-11-30c)

## Trigger

| Harness | Overall | Should trigger (right skill) | Should not trigger | Median s | Tokens reported |
|---|---|---|---|---|---|
| codex | 44/46 (96%) | 35/36 (97%) | 9/10 (90%) | 9.0 | 102746 |

Misses:

| Harness | Case | Expected | Answered |
|---|---|---|---|
| codex | t11 | `mujoco-playground` | `sim2real-gauntlet` |
| codex | t36 | `NONE` | `blender-creation` |

## Held-out cases

Cases added after a change and written before its results were seen, to check the change did not just fit the earlier misses.

| Harness | Held-out passed |
|---|---|
| codex | 5/6 (83%) |

