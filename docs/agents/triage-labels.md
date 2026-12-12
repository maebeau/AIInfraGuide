# Triage Labels

本项目使用默认的五种任务分类标签。

| Skill 角色 | 本地标签 | 含义 |
|---|---|---|
| needs-triage | needs-triage | 等待维护者评估 |
| needs-info | needs-info | 等待补充必要信息 |
| ready-for-agent | ready-for-agent | 需求明确，可交由 Agent 实施 |
| ready-for-human | ready-for-human | 需要人工判断或实施 |
| wontfix | wontfix | 已决定不处理 |

## 使用规则

- 普通任务通过文件顶部的 `Status:` 行记录分类标签。
- Skill 提及对应角色时，使用表中的原始标签字符串。
- 新发现且尚未评估的问题使用 `needs-triage`。
- 信息不足时使用 `needs-info`。
- 已决定不处理的问题保留原因说明。

`ready-for-agent` 仅表示任务已经具备实施条件。

实际修改仍需遵循 AGENTS.md 中的用户确认要求。

本项目使用 Local Markdown，不在 GitHub 创建或同步标签。
