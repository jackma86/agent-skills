# Agent Skills

简体中文 | [English](README.en.md)

面向 coding agent 的开发工作流技能集，涵盖开工评审、代码修改与自检、PR 审查、iOS 界面审查、产品体验与动效优化、UI 回归、fork 上游同步和版本发布。

每个 Skill 以独立的 `SKILL.md` 提供指令，不绑定具体项目或账号。技术栈和适用范围在索引中标注。项目规则由当前工具识别的 `AGENTS.md`、`CLAUDE.md` 或等价说明及贡献规范定义。

## 技能索引

| Skill | 用途 | 适用场景 |
| --- | --- | --- |
| [bug-preflight](bug-preflight/SKILL.md) | 分析并实测 Bug，记录证据并提出修复方案 | Bug 修复前评审。已授权且方案明确时直接修复，项目要求审批或关键问题待定时先确认 |
| [code-change-check](code-change-check/SKILL.md) | 追踪调用路径，选择最小完整改动，结合完整 diff 自检并验证，支持只读 PR 审查 | 修复、功能调整、重构、PR 审查 |
| [development-preflight](development-preflight/SKILL.md) | 核对需求、验收条件、设计和技术方案 | 开工评审、实施范围或关键行为待确认 |
| [fork-upstream-sync](fork-upstream-sync/SKILL.md) | 识别上下游，保留 fork 定制，同步上游并发布可追溯的自有 tag | fork 状态检查、上游合并、正式 tag 或分支快照发布 |
| [ios-ui-review](ios-ui-review/SKILL.md) | 审查运行截图和实际交互，记录可复核的问题 | iOS 界面改动验收和专项审查 |
| [product-ux-motion](product-ux-motion/SKILL.md) | 沿用户任务审查体验、文案和交互动效，实测修改效果 | 全项目体验走查、统一状态过渡和动效性能复验 |
| [ui-regression-check](ui-regression-check/SKILL.md) | 选择最小相关 UI 回归、复用有效构建并识别失败 | iOS / Xcode UI 定向验证，附执行器配置模板和测试 |

## 目录结构

```text
agent-skills/
├── .gitignore
├── AGENTS.md
├── LICENSE
├── README.md
├── README.en.md
├── bug-preflight/
│   └── SKILL.md
├── code-change-check/
│   ├── SKILL.md
│   └── references/
│       └── git-checks.md
├── development-preflight/
│   └── SKILL.md
├── fork-upstream-sync/
│   ├── SKILL.md
│   └── references/
│       ├── release.md
│       └── validation.md
├── ios-ui-review/
│   └── SKILL.md
├── product-ux-motion/
│   └── SKILL.md
└── ui-regression-check/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── scripts/
        ├── run_ui_regression.py
        └── test_ui_regression.py
```

## 安装与使用

将所需 Skill 的完整子目录放入所用工具支持的技能目录，保留目录名与 `SKILL.md`。安装位置和调用方式以对应工具的文档为准。

### Codex

按 [Codex 官方说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)，可以选择以下位置：

* 个人使用：`~/.agents/skills/<skill-name>/SKILL.md`。
* 项目共享：目标项目的 `.agents/skills/<skill-name>/SKILL.md`。

部分现有 Codex 环境及安装器使用 `$CODEX_HOME/skills`，未设置 `CODEX_HOME` 时常见位置为 `~/.codex/skills`。已有技能能被当前工具发现时可沿用该位置，以当前工具列出的路径和安装器说明为准，避免在两个个人目录重复安装同名技能。

只复制需要的完整技能子目录，例如 `fork-upstream-sync/` 及其 `references/`，无需把整个仓库放入技能目录。目标位置已有同名 Skill 时，先比较内容再决定是否更新。

安装后，在目标项目的聊天中显式调用：

```text
$code-change-check 修复当前问题，沿用项目约定并完成必要验证。
```

```text
$fork-upstream-sync 检查当前 fork 的上游变化和自有定制，只报告，不修改或发布。
```

`fork-upstream-sync` 的同步、push、PR 和版本发布按当前任务已授权的范围执行。安装 Skill 不会自动创建定时任务或启动同步。

### Claude Code

按 [Claude Code 官方说明](https://code.claude.com/docs/en/skills)，个人技能放在 `~/.claude/skills/<skill-name>/SKILL.md`，项目技能放在目标项目的 `.claude/skills/<skill-name>/SKILL.md`。复制完整技能目录并确认已被发现后，用 `/code-change-check` 或 `/fork-upstream-sync` 调用。安装到 Codex 的目录不会自动完成 Claude Code 安装。

## 维护约定

* 通用工作流放在 Skill 中，项目专有规则留在目标仓库。
* 文档、脚本、测试、元数据和 PR 描述均不包含真实目标项目名、个人署名、凭据、私有仓库信息、业务记录或本机绝对路径。示例使用明确标注的虚构占位值，公开第三方出处和必要致谢可保留。公开内容约定见 [AGENTS.md](AGENTS.md)。
* 新增或调整 Skill 时，同步更新中英文 README 的索引，并检查本地链接和入口格式。

## 致谢

`code-change-check` 的公开参考项目见其 [参考来源](code-change-check/SKILL.md#参考来源)。

## 许可证

本项目采用 [MIT License](LICENSE)。
