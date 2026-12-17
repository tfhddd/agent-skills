---
name: pr-code-quality-evaluator
description: 评估员工在代码仓中提交的 PR 的代码质量评分，用于部门员工考核。10 个评分维度（高效、简洁、可维护性、可靠、可测试、文档、创新、PR描述、功能可用、单个PR的commits<10）每项 0.5 分、总分 5 分。支持单个 PR、按员工批量、多员工横向对比三种评估模式。触发词："PR 质量评分"、"代码质量评分"、"评估员工 PR"、"代码质量考核"。
allowed-tools: Bash(gh pr list:*), Bash(gh pr view:*), Bash(gh pr diff:*), Bash(gh pr checks:*), Bash(gh repo list:*), Bash(gh api:*), Read, Grep, Glob
---

## Your task

评估员工在其负责的代码仓中所提交 PR 的代码质量，输出标准化评分报告：10 个维度、每项 0.5 分、总分 5 分，用于部门代码质量考核。

本技能只读不写：所有数据采集（gh 只读查询、读取 diff）直接执行，无需用户确认；不修改任何代码、不在 PR 上评论、不执行评分以外的动作。

## 评分模型

| # | 维度 | 满分 | 考察点 |
| --- | --- | --- | --- |
| 1 | 高效 | 0.5 | 算法/数据结构合理性，无性能反模式 |
| 2 | 简洁 | 0.5 | 无重复/死代码/过度设计，diff 规模与功能匹配 |
| 3 | 可维护性 | 0.5 | 命名、模块职责、遵循仓库既有风格 |
| 4 | 可靠 | 0.5 | 边界/异常处理、资源释放、并发安全 |
| 5 | 可测试 | 0.5 | 新行为有有效测试，代码结构可测 |
| 6 | 文档 | 0.5 | 文档/注释与变更同步 |
| 7 | 创新 | 0.5 | 优于常规的解法或设计 |
| 8 | PR描述 | 0.5 | 标题准确，描述含背景/方案/验证 |
| 9 | 功能可用 | 0.5 | 实现完整、CI 通过、无明显缺陷 |
| 10 | commits<10 | 0.5 | 单个 PR 的 commit 数 < 10 |

- 定性维度（1~9）打分粒度：0 / 0.25 / 0.5 三档；第 10 项为二值（commit 数 < 10 得 0.5，否则 0）。
- 详细评分锚点与正/负信号必须参照 [references/scoring-rubric.md](references/scoring-rubric.md) 执行，保证不同 PR、不同员工之间口径一致。
- 总分校准：≥4.5 优秀；3.5~4.25 良好；2.5~3.25 合格；≤2.25 待改进。

## 评估流程

### Step 0: 识别输入与范围

支持三种输入模式：

| 模式 | 输入 | 行为 |
| --- | --- | --- |
| A 单 PR | PR URL（`https://github.com/{owner}/{repo}/pull/{number}`）或 `owner/repo#123` | 评估该 PR |
| B 员工+仓库 | 员工用户名 + 仓库名（可选时间范围、PR 状态） | 评估其全部符合条件的 PR |
| C 多员工多仓库（批量考核） | 员工多平台账号（GitHub/GitCode/Gitee）→ 负责仓库列表（表格或文件，格式见下） | 逐人逐仓评估 + 员工综合评分 + 每人约 100 字评价 + 横向对比 |

- 用户给的是姓名而非 GitHub 用户名时，先用 `gh api users/<name>` 或仓库 PR 作者列表匹配确认；找不到时向用户询问，禁止猜测。
- 默认参数（用户未指定时）：PR 状态 = 已合并；时间范围 = 当年 1 月 1 日至今（如 2026-01-01 ~ 2026-12-10，即"今年"）；每仓库最多评估 20 个 PR（用户明确要求"所有/全部已合入 PR"时不设上限，改为执行前复述总量确认）。
- 时间口径（决定"今年"包含哪些 PR，必须在报告中显式标注）：
  - A 合入时间（mergedAt）：合入日期落在范围内即计入；注意发布/合主干流程会把上一年编写的代码计入今年。
  - B 编写时间（commit authoredDate）：按提交编写日期过滤，对应"今年写的代码"语义；提交跨年的 PR 需向用户确认归属。
  - 默认 A；用户表述为"今年写的/今年开发的"时用 B。用 B 时先放宽合入时间粗筛（前移一年），再用 `--json commits` 的 authoredDate 逐 PR 过滤。
- **归属口径（PR 是否属于某员工）**：按 **commit 作者**判定——PR 的任一 commit 作者（`commits[].authors[].login`，含 co-author）为目标员工时，该 PR **整体**计入该员工，无论 PR 由谁创建（机器人账号创建的 PR 同样计入）。报告必须在评估概览标注"归属口径：commit 作者"。
  - 圈定方法：`gh pr list --author` 只匹配 PR 创建者，会漏掉机器人账号创建的 PR。正确采集：`gh pr list --repo OWNER/REPO --state merged --json number,...`（全量，或逐个机器人账号 `--author BOT` 列出），再逐 PR `gh pr view N --json commits` 检查 authors 是否包含目标员工。
  - 时间口径 B（编写时间）与该规则天然一致：用目标员工的 commit authoredDate 判定时间归属。
  - 混合提交：PR 含其他作者的提交时仍按**整个 PR** 评分（含缺陷），但明细中标注"含他人提交 N 个（作者：xxx）"供横向对比参考；合入主干/发布类 PR 会因此对每个有提交的员工重复计入，须在汇总中显式列出此类 PR。
  - PR 创建者 ≠ 目标员工时（如机器人建 PR、本人写 commit），明细标注"PR 创建者：xxx"。

**Mode C 批量考核输入格式**（推荐表格，等价 JSON/口述亦可）：

| 员工 | GitHub | GitCode | Gitee | 负责仓库 |
| --- | --- | --- | --- | --- |
| 张三 | zhangsan-gh | zhangsan | | org/repo-a, org/repo-b |
| 李四 | lisi | | lisi | gitee-org/repo-c |

- 账号按仓库平台取用：GitHub 仓匹配 GitHub 账号、GitCode 仓匹配 GitCode 账号、Gitee 仓匹配 Gitee 账号；无该平台账号或该平台无仓库时留空。
- 评估范围：每员工 × 负责仓库 × 当年已合入（时间口径 A：mergedAt）的全部 PR，再按归属口径（commit 作者）过滤——任一 commit 作者匹配该员工对应平台账号即整 PR 计入（机器人账号创建的 PR 同样计入）。
- 采集顺序：每仓全量列出当年 merged PR → 逐 PR 查 commits 匹配账号 → 计入该员工；GitCode/Gitee 仓改用对应平台 REST API 拉取等价字段（PR 列表/commits/diff/CI），评分流程不变。
- 员工综合评分 = 其全部计入 PR 得分的算术平均（保留两位小数），同时输出分仓明细（仓库 × PR 数 × 均分）。

- Mode B/C 开始前，先向用户复述确认评估范围（人数 × 仓库数 × 预计 PR 数），确认后再批量执行，避免超量消耗。

### Step 1: 数据采集（全部只读）

对每个待评 PR 依次采集四类数据：

```bash
# 1) 按员工 + 时间范围列出 PR（Mode B/C）
# 注意：--author 只匹配 PR 创建者；机器人账号创建 PR 的场景须全量列出后按 commit 作者过滤（见 Step 0 归属口径）
gh pr list --repo OWNER/REPO --author AUTHOR --state merged --limit 20 \
  --search "merged:>=2026-01-01" \
  --json number,title,body,commits,additions,deletions,changedFiles,mergedAt,url

# 2) PR 元数据 + commit 列表
gh pr view NUMBER --repo OWNER/REPO \
  --json title,body,author,commits,files,additions,deletions,baseRefName,state,mergedAt

# 3) PR 完整 diff（代码评分核心输入）
gh pr diff NUMBER --repo OWNER/REPO

# 4) CI 检查状态（"功能可用"依据）
gh pr checks NUMBER --repo OWNER/REPO
```

采集规则：

- diff 中忽略 lock 文件、生成文件、第三方 vendored 目录；超大 PR（>3000 行）只精读核心源码文件，并在评分依据中注明实际覆盖范围。
- 需要上下文（如新增代码与仓库既有风格是否一致）时，用 `gh api repos/OWNER/REPO/contents/PATH?ref=HEAD_SHA` 读取该文件在 PR head 的完整内容。
- `commits` 字段不可用时，改用 `gh api repos/OWNER/REPO/pulls/NUMBER/commits` 统计数量。
- 非 GitHub 仓库（GitCode/GitLab）：改用对应平台 REST API（curl）拉取等价字段（title / body / commits / diff / CI 结论），字段映射不变，后续评分流程相同。
- CI 状态拉不到时，"功能可用"仅依据 diff 判断，并在依据中注明"CI 状态未知"。

### Step 2: 逐 PR 逐维度评分

按固定顺序评分，避免遗漏：

1. 通读 title + body → 评【PR描述】。
2. 统计 commits 数量 → 评【commits<10】（<10 得 0.5，≥10 得 0）。
3. 精读 diff 中新增代码 → 依次评【高效】【简洁】【可维护性】【可靠】【可测试】【文档】【创新】。
4. 结合 CI 结论与实现完整性 → 评【功能可用】。

评分纪律：

- 每一项得分必须附一句可核实的依据（引用具体文件、行号、行为或数字），禁止"良好/一般"式空泛表述。
- 拿不准时倾向中间档 0.25，并在依据中写明存疑点。

特殊规则：

- 纯文档/CI 配置类 PR：【高效】【可靠】【可测试】不适用的项按 0.5 记并标注"N/A（非代码变更）"；同一员工连续多个 PR 均为非代码变更时，在汇总中提示可能存在规避代码评分的情况。
- 未合并（open/draft）PR：照常评分，"功能可用"按当前 CI 与完成度评，并在 PR 明细中标注状态。

### Step 3: 输出报告

严格按照以下结构输出（markdown）：

```
# PR 代码质量评分报告

## 评估概览
- **评估对象**: @zhangsan
- **仓库与范围**: owner/repo（已合并，2026-01-01 ~ 2026-12-10，时间口径：合入时间/编写时间，归属口径：commit 作者），共 5 个 PR
- **评分模型**: 10 维度 × 0.5 分，总分 5 分

## PR 明细

### PR #1024 优化缓存失效逻辑 — 4.25 / 5
（状态：已合并；commits: 4；代码量: +142/-31）

| 维度 | 得分 | 依据 |
| --- | --- | --- |
| 高效 | 0.5 | LRU 淘汰替代全量遍历，复杂度 O(n)→O(1) |
| 简洁 | 0.5 | 无重复逻辑，187 行 diff 与功能匹配 |
| 可维护性 | 0.5 | 放入既有 cache/ 模块，命名与仓库风格一致 |
| 可靠 | 0.25 | 并发淘汰存在未处理竞态（cache.py:88） |
| 可测试 | 0.5 | 新增 12 个单测，覆盖正常/异常分支 |
| 文档 | 0.5 | 同步更新 README 与 docstring |
| 创新 | 0.25 | 常规但干净的实现 |
| PR描述 | 0.5 | 背景/方案/自测结果齐全 |
| 功能可用 | 0.5 | CI 全绿，实现完整 |
| commits<10 | 0.5 | 4 个原子提交 |

**总评**: 一句话，指出最突出的优点与最需改进项。

## 汇总

| PR | 标题 | 总分 |
| --- | --- | --- |
| #1024 | 优化缓存失效逻辑 | 4.25 |

- **平均分**: 4.25 / 5
- **整体评价**: 一句话定性结论（优秀/良好/合格/待改进 + 年度主要特征）
- **最弱维度**: 可靠（平均 0.25）
- **改进建议**: 针对 1~2 个最弱维度给出具体可执行建议
```

Mode C（多员工）在报告末尾追加：

```
## 员工综合评分

| 员工 | 账号（平台） | 负责仓库 | PR 数 | 综合评分 | 评级 |
| --- | --- | --- | --- | --- | --- |
| 张三 | zhangsan-gh (github) | repo-a, repo-b | 12 | 4.13 | 良好 |
| 李四 | lisi (gitee) | repo-c | 3 | 2.75 | 合格 |

分仓明细：张三 repo-a 8 个均分 4.25、repo-b 4 个均分 3.88；李四 repo-c 3 个均分 2.75。

### 员工评价（每人约 100 字）

- **张三（4.13/5，良好）**：今年共交付 12 个 PR（repo-a 8、repo-b 4）。测试纪律突出，新增行为均有单测且覆盖异常分支，提交整理规范（12/12 commit<10）。最弱维度为可靠（0.25，两处边界处理有瑕疵）。建议：对外部调用统一加超时与重试。

## 员工横向对比

| 员工 | PR 数 | 综合评分 | 评级 | 最弱维度 | 最强维度 |
| --- | --- | --- | --- | --- | --- |
| 张三 | 12 | 4.13 | 良好 | 可靠 | 可测试 |
| 李四 | 3 | 2.75 | 合格 | PR描述 | 高效 |
```

## 使用示例

```
/pr-code-quality-evaluator https://github.com/my-org/my-repo/pull/1024

/pr-code-quality-evaluator 评估 zhangsan 今年在 my-org/my-repo 的已合并 PR

/pr-code-quality-evaluator 评估以下员工 2026-01-01 至今的 PR 代码质量：
zhangsan -> my-org/repo-a, my-org/repo-b
lisi -> my-org/repo-c

/pr-code-quality-evaluator 批量考核（今年已合入的全部 PR，按 commit 作者归属）：
| 员工 | GitHub | GitCode | Gitee | 负责仓库 |
| --- | --- | --- | --- | --- |
| 张三 | zhangsan-gh | zhangsan | | my-org/repo-a, my-org/repo-b |
| 李四 | lisi | | lisi | gitee-org/repo-c |
```

## 注意事项

- 评分只基于 PR 内可见证据（diff、commits、描述、CI），不推测作者意图之外的能力。
- 批量评估时逐仓库串行执行，注意 gh API 速率限制。
- 涉及 N/A 与 CI 状态未知的项必须在报告中显式标注，保证分数可解释、可复核。
