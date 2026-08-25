# wbs-skills

用于需求澄清、方案设计、阶段划分和验收门禁规划的 Agent Skill。

## 安装

将仓库克隆到对应目录：

```bash
git clone https://github.com/ChangedenCZD/wbs-skills.git TARGET_DIR
```

| Agent | 项目内安装 | 全局安装 |
| --- | --- | --- |
| Codex | `.agents/skills/wbs-skills` | `~/.agents/skills/wbs-skills` |
| OpenCode | `.opencode/skills/wbs-skills` | `~/.config/opencode/skills/wbs-skills` |
| Claude Code | `.claude/skills/wbs-skills` | `~/.claude/skills/wbs-skills` |

## 配置

`SKILL.md` 是 Skill 入口。如需自定义，可修改其中的 `name`、`description` 和正文规则；目录名应与 `name` 保持一致。

## 使用

Agent 会根据 `description` 自动选择该 Skill，也可以显式指定：

```text
Codex:      $wbs-skills 请基于当前项目制定实施计划。
OpenCode:   请使用 wbs-skills 在已有方案上增加候选方案。
Claude Code: /wbs-skills 请分析需求变更的影响范围。
```

未识别到新安装的 Skill 时，重新启动对应 Agent 会话。

## License

[MIT](LICENSE)
