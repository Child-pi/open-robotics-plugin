# 🤖 Google Colab + Google Drive End-to-End Demo

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Child-pi/open-robotics-plugin/blob/main/colab/open_robotics_plugin_demo.ipynb)

This directory contains an interactive **Google Colab Demo Notebook** ([`open_robotics_plugin_demo.ipynb`](open_robotics_plugin_demo.ipynb)) and pre-verified reference outputs ([`demo_outputs/`](demo_outputs/)) demonstrating **open-robotics-plugin** in a headless cloud simulation environment with **Google Drive OAuth persistence**.

---

## 🚀 Quick Launch & Google Drive Authentication (認證與啟動步驟)

1. **Click to Open in Google Colab**:
   - Direct Notebook Link: <https://colab.research.google.com/github/Child-pi/open-robotics-plugin/blob/main/colab/open_robotics_plugin_demo.ipynb>
   - Sign-In + Redirect Link (if not yet logged into Google): <https://accounts.google.com/ServiceLogin?passive=true&continue=https%3A%2F%2Fcolab.research.google.com%2Fgithub%2FChild-pi%2Fopen-robotics-plugin%2Fblob%2Fmain%2Fcolab%2Fopen_robotics_plugin_demo.ipynb>
2. **Authenticate Google Drive (`步驟 1`)**:
   - Run Cell 1 (or `Runtime -> Run all`).
   - Click **"Connect to Google Drive / 連線至 Google 雲端硬碟"** in the Colab OAuth prompt and grant access.
   - All generated reports, 10-panel physics contact sheets, and `.mp4` simulation videos are automatically persisted to an isolated folder in your Google Drive:
     ```text
     /content/drive/MyDrive/open_robotics_plugin_demo/
     ├── manifests/          # orp.py unit test report + Gemini/Claude install manifests
     ├── audit_out/          # good_block & flawed_block 10-scenario scorecards + contact sheets
     ├── showcase/           # 360° BEFORE vs AFTER turntable MP4 video
     ├── motion_planning/    # 6-DoF I2RT YAM obstacle avoidance Bi-RRT MP4 + trajectory JSON
     └── logs/               # Google Drive OAuth verification timestamp
     ```

---

## 📸 Pre-Verified Demo Previews (`colab/demo_outputs/`)

### 1. `tools/orp.py` Multi-Harness Installer & Safety Rule Verification
Runs all 23 unit tests (`tests/test_orp.py`) and installs the 27 robotics skills into isolated Gemini CLI (`.agents/skills` + `GEMINI.md`) and Claude Code (`.claude/skills` + `CLAUDE.md`) workspaces while enforcing `physical_robot_safety.md`.
- Output report: [`demo_outputs/manifests/orp_installer_report.txt`](demo_outputs/manifests/orp_installer_report.txt)

### 2. `mujoco-audit`: 10-Scenario Quantitative & Visual Physics Audit
Compares `good_block` (clean 50 g cube → `PASS`) against `flawed_block` (deliberate `z=0.3` root offset and `83.5 kg` / `668 g/cm³` density defect → `FAIL` caught automatically).

| `good_block` (PASS) | `flawed_block` (FAIL — root offset & density flagged) |
| :---: | :---: |
| ![good_block 10 scenarios](demo_outputs/audit_out/good_block_scenarios.png) | ![flawed_block 10 scenarios](demo_outputs/audit_out/flawed_block_scenarios.png) |

### 3. `mujoco-showcase-shot`: 360° Studio Turntable Comparison (`BEFORE vs AFTER`)
Renders a synchronized side-by-side 360° turntable video pulsing collision geometry (`group=3`) with physical telemetry HUD overlays:
- Video file: [`demo_outputs/showcase/before_vs_after_showcase.mp4`](demo_outputs/showcase/before_vs_after_showcase.mp4)

### 4. `motion-planning`: 6-DoF I2RT YAM Collision-Free Bi-RRT-Connect Trajectory
Introspects the 6-DoF I2RT YAM arm from MuJoCo Menagerie via `mp.describe_robot`, solves collision-free IK at Pick (green) and Place (blue) targets, plans a smooth trajectory over a central red barrier via `RobotArmPlanner.plan_arm`, and renders the execution in MuJoCo:

<div align="center">
  <img src="demo_outputs/motion_planning/yam_obstacle_avoidance.gif" alt="I2RT YAM 6-DoF Obstacle Avoidance Trajectory" width="560" />
</div>

- Video file: [`demo_outputs/motion_planning/yam_obstacle_avoidance.mp4`](demo_outputs/motion_planning/yam_obstacle_avoidance.mp4)
- Trajectory metrics: [`demo_outputs/motion_planning/yam_trajectory_report.json`](demo_outputs/motion_planning/yam_trajectory_report.json)
