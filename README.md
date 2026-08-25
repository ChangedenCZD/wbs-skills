# wbs-skills

用于需求澄清、方案设计、阶段划分和验收门禁规划的 Agent Skill。

## 安装

推荐使用多数 Agent 兼容的 `.agents/skills`：

```bash
# 当前项目
git clone https://github.com/ChangedenCZD/wbs-skills.git .agents/skills/wbs-skills

# 全局
git clone https://github.com/ChangedenCZD/wbs-skills.git ~/.agents/skills/wbs-skills
```

也可以使用各 Agent 的原生目录：

| Agent | 项目内 | 全局 |
| --- | --- | --- |
| Codex | `.agents/skills/wbs-skills` | `~/.agents/skills/wbs-skills` |
| OpenCode | `.opencode/skills/wbs-skills` | `~/.config/opencode/skills/wbs-skills` |
| Claude Code | `.claude/skills/wbs-skills` | `~/.claude/skills/wbs-skills` |
| pi | `.pi/skills/wbs-skills` | `~/.pi/agent/skills/wbs-skills` |
| DeepSeek Harness（dsh） | `.dsh/skills/wbs-skills` | `~/.dsh/skills/wbs-skills` |
| ZCode | 通过 Settings → Skills 导入到 Project | `~/.zcode/skills/wbs-skills` |
| Hermes | `.hermes/skills/wbs-skills` | `~/.hermes/skills/wbs-skills` |
| Cursor | `.cursor/skills/wbs-skills` | `~/.cursor/skills/wbs-skills` |
| Gemini CLI | `.gemini/skills/wbs-skills` | `~/.gemini/skills/wbs-skills` |
| GitHub Copilot | `.github/skills/wbs-skills` | `~/.copilot/skills/wbs-skills` |

Hermes 项目级安装后，首次使用需在项目内执行：

```bash
hermes skills trust
```

## 配置

`SKILL.md` 是 Skill 入口。如需自定义，可修改其中的 `name`、`description` 和正文规则；目录名应与 `name` 保持一致。

## 使用

Agent 会根据 `description` 自动选择该 Skill，也可以按客户端语法显式调用：

```text
Codex / ZCode:       $wbs-skills 请基于当前项目制定实施计划。
Claude / Hermes:     /wbs-skills 请分析需求变更的影响范围。
pi:                  /skill:wbs-skills 在已有方案上增加候选方案。
其他 Agent:          请使用 wbs-skills 将需求拆分为里程碑和验收门禁。
```

未识别到新安装的 Skill 时，重新启动对应 Agent 会话。

## License

[MIT](LICENSE)
