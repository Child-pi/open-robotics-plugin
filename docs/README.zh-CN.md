# open-robotics-plugin(中文)

把机器人 agent 技能(MuJoCo 仿真、感知、运动规划、sim2real、真机 bring-up)一次安装到多种 agent 工具里:Claude Code、Antigravity、Codex、Gemini CLI、Cursor、Windsurf、Cline、Copilot、任意读 AGENTS.md 的工具,以及 ChatGPT(仅限仿真和代码,手动上传)。

技能内容来自 Google DeepMind 的 robotics-antigravity-plugin(Apache-2.0),详见 NOTICE。本项目与 Google 无关联。

```bash
python3 tools/orp.py list
python3 tools/orp.py install --target claude --scope user --dry-run
python3 tools/orp.py install --target claude --scope user
```

常用选项:`--scope user|project`、`--dest DIR`、`--skills a,b,c`(自动补齐依赖的技能,`--no-deps` 关闭)、`--force`、`--dry-run`。

各工具的安装位置(项目级 / 用户级)见 [harnesses.md](harnesses.md)。除 ChatGPT 外,表中所有工具现在都原生加载 `SKILL.md`,所以装进去的是真正的 skill,而不是指向 skill 的规则文件。Roo Code、opencode、Zed 读 `.agents/skills`,用 `--target codex` 即可。

安装器的保证:
- 只删除自己装的东西。每个目标各有一份 `.orp-manifest.<target>.json`,同一项目装多个目标互不影响。
- 不覆盖你的文件。遇到不是本工具装的同名文件(例如你自己的同名 skill)会直接停止,不写入任何内容;`--force` 可强制覆盖。
- 对 `CLAUDE.md`、`AGENTS.md` 等共享文件的改动只在 `BEGIN/END open-robotics-plugin` 标记块内。
- 项目级安装只写相对路径,生成的文件可以提交给同事使用。
- 每个装好的 `SKILL.md` 顶部带一段说明:真机技能链接安全规则,所有技能链接 `harness_notes.md`(把 Antigravity 专有的工具名、`$PLUGIN_DIR`、侧边面板翻译成当前工具的做法)。

注意:
- 真机技能会移动机械臂。安装会同时带上安全规则;务必人在现场并能随时断电。
- ChatGPT 访问不到 USB/串口,不能控制真机。Custom GPT 最多 20 个知识文件,打包结果正好控制在 20 个以内。
- 除 Claude Code 外,其他工具的安装路径取自各家官方文档(2026 年 11 月),没有在产品里实测;版本不同时用 `--dest` 覆盖。
- MuJoCo Studio sidecar 只适用于 Antigravity;其他工具直接运行 `studiod.py`。
- 调用 Gemini 感知的技能需要 `GEMINI_API_KEY`。
- Codex 的技能列表有约 8000 字符上限,19 个技能的描述刚好在这个量级,被截断时用 `--skills` 只装需要的。
