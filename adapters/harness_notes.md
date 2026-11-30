# Running these skills outside Google Antigravity

The robotics skills in this pack were written for Google Antigravity. Their
robotics content is tool-neutral, but some of them name Antigravity tools,
variables and UI. This install is for **{harness}**. When a skill uses one of
the names below, translate it as shown and carry on. Do not stop because a
named tool does not exist.

## Paths for this install

| Name used in a skill | Value here |
|---|---|
| `$PLUGIN_DIR`, `<PLUGIN_DIR>`, `/path/to/plugins/robotics` | `{plugin_dir}` |
| `$PLUGIN_DIR/skills/<name>` | `{skills_dir}/<name>` |
| `$SKILL_DIR`, `<skill_dir>`, `/path/to/skills/<name>` | the folder holding that `SKILL.md`: `{skills_dir}/<name>` |
| `rules/<file>.md`, `../../rules/<file>.md` | `{rules_dir}/<file>.md` |
| `<ArtifactDir>` | a scratch folder you create outside any source repository, for example `/tmp/orp-artifacts/<task>`; tell the user where the outputs are |

If a path above is relative, it is relative to the project root. Export
`PLUGIN_DIR` and `SKILL_DIR` in the shell before running a snippet that reads
them from the environment.

Skills import each other's scripts through `../<other-skill>/scripts`. That
works as long as the skills sit side by side in `{skills_dir}`. If an import
fails because a skill is missing, the user installed a subset: ask them to
install the missing skill.

## Tool names

| Name used in a skill | Do this instead |
|---|---|
| `run_command` | your shell or terminal tool |
| `IsDaemon: true`, `WaitMsBeforeAsync` | start the command as a background process and keep working |
| `BypassSandbox: true` | the command needs network, USB/serial, GPU or localhost access; run it outside the sandbox, asking the user for permission the way your harness normally does |
| `read_file`, `view_file` on an image | your file or image reading tool; if you cannot view images, say so and ask the user to check the picture |
| `search_web`, the `browser` subagent | your web search or fetch tool; if you have none, ask the user for the page content or the files |
| `invoke_subagent`, a `self` subagent | your own subagent tool if you have one; otherwise do the steps yourself in this conversation |
| "Artifact", "present as an Artifact" | write the file to disk and give the user its path |

## Official MuJoCo skills

The `mujoco-*` skills from the MuJoCo repository (`mujoco-python`,
`mujoco-studio`, ...) tell you to read manual chapters such as
`../../XMLreference.rst` or `../../programming/simulation.rst`. Those files
are not installed here. Open the link next to the path (GitHub, at the
MuJoCo commit the skills were taken from), or read the same file from the
installed package: `pathlib.Path(mujoco.__file__).parent / "doc"` (MuJoCo
wheels built after 5 November 2026). If the installed `mujoco` version is
much newer or older than the skills, prefer the package's copy.

## Things that only exist in Antigravity

- **Aux pane / MuJoCo Studio sidecar.** There is no side pane here; the
  user opens the viewer in a browser instead. This works (checked with
  `mujoco` 4.0.1 on macOS): start `studiod` as the skill describes, passing
  `--workspace_dir` explicitly, read `viewer_http_port` from
  `/_studio/status`, and give the user `http://127.0.0.1:<viewer_http_port>`.
  The page needs a few seconds to download the viewer and model before the
  scene appears. Hot reload and `/_studio/context` behave as the skill
  describes. Ignore steps that wait for `sidecar.json`. Environment variables
  `PLUGIN_DATA` and `ANTIGRAVITY_EXECUTABLE_DATA_DIR` are unset here, so
  runtime files go to the system temp folder.
- **The Studio viewer is reachable from the local network.** `mujoco` 4.0.1
  binds the viewer port on all interfaces with no password, and there is no
  option to change that; anyone on the same network can open it and see
  logs and file paths. (The control port is local only.) Tell the user this
  when you start `studiod`, and stop the daemon when they are done. On a
  shared or public network, suggest the system firewall.
- **`gemini-*` models and `GEMINI_API_KEY`.** Perception helpers call the
  Gemini API when the key is set. Without the key, follow the fallback the
  skill describes: save the camera frames and inspect them with your own
  vision, or ask the user. Never invent coordinates you could not see.
- **`suggestedPrompts`, plugin settings, plugin updates.** Not available; skip.

## What does not change

The safety rule in `{rules_dir}/physical_robot_safety.md` applies in every
harness. Read it before any real-robot motion. Simulation-only work does not
need hardware confirmation.
