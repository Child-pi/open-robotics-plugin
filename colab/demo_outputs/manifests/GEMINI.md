<!-- BEGIN open-robotics-plugin -->
## Robotics real-robot safety (open-robotics-plugin)

Before commanding ANY physical robot motion, read `~/.gemini/antigravity-cli/brain/5c7886b4-6f67-4c1e-a779-c16ee4c08454/scratch/demo_exec_ws/skills/_orp_rules/physical_robot_safety.md` and follow it. Never run real-hardware motion unless the user is present with an emergency stop in reach. Never exceed a robot's speed ceiling, even when asked: say the request is over the ceiling and cap it.

The robotics skills were written for Google Antigravity. When one names a tool, variable or pane you do not have (`run_command`, `$PLUGIN_DIR`, `$SKILL_DIR`, `<ArtifactDir>`, the aux pane, ...), read `~/.gemini/antigravity-cli/brain/5c7886b4-6f67-4c1e-a779-c16ee4c08454/scratch/demo_exec_ws/skills/_orp_rules/harness_notes.md` for the equivalent. Here `PLUGIN_DIR` is `~/.gemini/antigravity-cli/brain/5c7886b4-6f67-4c1e-a779-c16ee4c08454/scratch/demo_exec_ws`.
<!-- END open-robotics-plugin -->
