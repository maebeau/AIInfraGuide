# Issue Tracker — Local Markdown

本项目使用本地 Markdown 文件管理需求、调研、
规划和实施任务，所有工作文件保存在 `.scratch/`。

## 目录约定

每个独立任务或优化主题使用一个目录。

- `.scratch/<feature-slug>/spec.md` — 需求与验收标准
- `.scratch/<feature-slug>/research.md` — 调研记录与参考资料
- `.scratch/<feature-slug>/plan.md` — 实施计划
- `.scratch/<feature-slug>/map.md` — 探索过程与决策进展
- `.scratch/<feature-slug>/issues/NN-<slug>.md` — 独立任务

所有文件按需创建。

任务编号从 01 开始，每个实施任务使用独立文件，
不将所有任务合并为单个 tickets 文件。

## 任务格式

每个普通任务文件顶部使用 `Status:` 记录分类状态。

状态名称遵循 `triage-labels.md`。

任务应按需要说明背景、目标、范围、验收标准、
依赖关系和验证方法。

后续讨论追加至文件末尾的 `## Comments`。

## 发布任务

当 Skill 要求将内容发布到 Issue Tracker 时，
在对应的 `.scratch/<feature-slug>/` 下创建本地文件。

不创建远程 Issue 或 Pull Request。

## 获取任务

当 Skill 要求读取任务时，
根据用户提供的文件路径、任务主题或编号定位对应文件。

## Wayfinder

使用 Wayfinder 时遵循以下约定。

- 使用 `map.md` 保存 Notes、Decisions so far 和 Fog。
- 每个子任务使用独立的 `issues/NN-<slug>.md`。
- 使用 `Type:` 标记 research、prototype、grilling 或 task。
- 使用 `Blocked by:` 记录前置任务编号。
- 所有前置任务均 resolved 后，当前任务才解除阻塞。
- 优先选择编号最小且未阻塞、未领取的开放任务。
- 开始处理前设置 `Status: claimed`。
- 完成后在 `## Answer` 下记录答案，并设置 `Status: resolved`。
- 将结论摘要和文件链接补充到 map.md 的 Decisions so far。

Wayfinder 的领取与完成状态独立于普通任务的分类标签。

## Git 与权限

`.scratch/` 通过本地 Git 排除规则忽略。

不提交其中的文件，不主动同步至远程仓库。

任务状态仅表示任务的准备情况，
不代表用户已经授权修改、提交或发布。
