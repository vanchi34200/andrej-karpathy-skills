# 在 Cursor 中使用本仓库

本项目已内置 **Cursor 项目规则**，使 Karpathy 启发的行为准则在你工作时自动生效。

## 在本仓库中使用

1. 用 Cursor 打开该文件夹。
2. 规则文件 [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc) 已提交至仓库，并设置了 `alwaysApply: true`，无需额外安装步骤。
3. 在 Cursor 中，可通过 **Settings → Rules**（或项目规则界面）确认，`karpathy-guidelines` 应出现在列表中。

## 在其他项目中使用相同准则

**Cursor（推荐方式）：** 将 `.cursor/rules/karpathy-guidelines.mdc` 复制到目标项目的 `.cursor/rules/` 目录下（如不存在，手动创建即可）。可根据需要调整或与现有规则合并。

**其他工具：** 如果某个工具链只支持根目录下的指令文件，可将 [`CLAUDE.md`](CLAUDE.md) 复制到该项目中（或将其内容合并到已有的指令文件里）。

## 可选：个人 Agent Skills

如果你希望将相同内容作为可复用技能存放在 `~/.cursor/skills` 下，可使用 [`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)。将其复制或以符号链接的方式加入你的个人技能目录；布局方式与你其他技能保持一致即可。

## Claude Code 与 Cursor 的区别

- **Claude Code：** 通过插件市场安装，并参考 [`README.md`](README.md) 中的说明；插件会暴露本仓库中的技能。单个项目也可直接依赖 `CLAUDE.md`。
- **Cursor：** 使用已提交的 `.cursor/rules/` 文件，方法如上所述。Cursor 默认不读取 `.claude-plugin/` 或 `CLAUDE.md`。

## 给贡献者

修改四条核心原则时，请同步更新 **[`CLAUDE.md`](CLAUDE.md)** 和 **[`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc)**。如果已发布的技能/插件文本也需同步，请一并更新 **[`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)**。
