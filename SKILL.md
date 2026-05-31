---
name: concept-quiz
version: 0.1.0
description: |
  概念学习闭环 skill。基于你的 Obsidian wiki 出题、用 LLM-as-judge 评分、跟踪熟练度，
  对抗遗忘 + 暴露知识 gap + 推动 wiki 进化。
  Use when 用户说 /quiz、/quiz 10/30/60、"出道概念题"、"练一下知识"。
triggers:
  - /quiz
  - 出道概念题
  - 练知识
  - 刷概念
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - Glob
  - Grep
---

# `/quiz` — 概念学习闭环

基于你的 Obsidian wiki 出题 + 严格评分 + 跟踪熟练度的 skill。配合层级化概念笔记使用最佳。

## 配置（安装后必改）

```
# ⚠️ 安装后必须把这一行改成你的 wiki 实际路径
VAULT_WIKI = <your-vault-path>/_wiki
PROGRESS_FILE = $VAULT_WIKI/_progress.md
LOG_FILE = $VAULT_WIKI/_log.md
CONCEPT_DIRS = L0-foundations, L1-classical-ml, L2-deep-learning, L3-llm-core, L4-llm-engineering, L5-agents-tools, L6-lifecycle-responsible, L7-ai-product, _themes
GRADER_PROMPT = ${CLAUDE_SKILL_DIR}/grader-prompt.md
QUESTION_PROMPT = ${CLAUDE_SKILL_DIR}/question-prompt.md
STATE_SCHEMA = ${CLAUDE_SKILL_DIR}/state-schema.md
```

**用户可调**（从 `_progress.md` frontmatter 读，缺省时 prompt 用户设）：

- `target_role`：grader 和 question generator 的**判别锚**。例如 "DeepSeek Harness 团队 AI PM 候选人，3 个月内要面试"。决定 `[应补强]` vs `[超纲]` 的边界。**首次启动时如果 frontmatter 没有，必须问用户设一个**——不许用模糊的"AI 学习者"等抽象描述。
- `user_overrides`：用户历次推翻的 grader 分类记录，存在 `_progress.md` 的 "用户判别偏好" 区。grader 评分前会读取。

## 触发参数

- `/quiz` —— 显示快照，问时长
- `/quiz 10` / `/quiz 30` / `/quiz 60` —— 跳过问询，按指定时长
- `/quiz [[concept-name]]` —— 指定刷某个概念
- 配额修饰词（可加在时长后）：`norandom` / `allrandom` / `random=N` —— 详见 Step 2 末尾

---

## Step 1 · Orient（看现状）

1. **读 `_progress.md`**。如果不存在，先调用"重建快照"子流程（见末尾）。
2. **检查 frontmatter 是否有 `target_role`**。如果没有 / 是模糊缺省值：
   ```
   ⚠️ 还没设 target_role。它决定 grader 把"应补强"还是"超纲"作为某要点的标签——边界完全靠这个锚定。
   请描述你的具体目标角色（越具体越好）：
   例如：
   - "DeepSeek Harness 团队 AI PM 候选人，3 个月内面试"
   - "字节内部 AI PM 资深级别"
   - "AI 学习爱好者，无求职目标，只想懂 LLM 核心机制"
   ```
   等用户输入 → 写入 `_progress.md` frontmatter `target_role:` 字段。
3. **按模板显示快照**：

```
📊 AI Wiki 进度
- 已学：N 概念，待补：M
- 平均熟练度：X / 100
- 熟练度分布：高(≥80) a / 中(40-79) b / 低(<40) c

🎯 最该刷 Top 5（优先级降序）：
  1. [[xxx]]  mastery 45, N 天前
  2. ...

⚠️ 待重点关注（横向弱点 pattern）：
  - [pattern]

⏱️ 你有多少时间？
  1) 10 min  — 1 道最该刷的
  2) 30 min  — 3-5 题 + 1 段深读
  3) 60 min  — 一层 / 一主题扫荡
  4) 自定义分钟数
```

3. 等用户输入。如果触发参数已带时长，跳过此询问直接进入 Step 2。

---

## Step 2 · Plan（出方案）

按时长 + 配额生成方案。每次 session 混合 **priority 槽**（按公式挑最该刷的，exploitation）和 **random 槽**（防止单一来源霸榜 + 暴露"以为已熟"的悄悄衰减，exploration）。

### 默认配额表

| 时长 | 总题数 | priority 槽 | random 槽 | 深读 |
|---|---|---|---|---|
| 10 min | 1 | 80% 概率 | 20% 概率 | — |
| 30 min | 4 | 3 | 1 | 1 段 |
| 60 min | 7 | 4 | 2 | 1-2 段 |

10 min 模式：抛一次硬币（80/20）决定本次是 priority 还是 random。

### priority 槽：按公式挑

```
priority = (1 - mastery/100) × log(days_since_reviewed + 1)
```

筛选规则：
- 排除 `mastery >= 90`（已掌握）
- 排除 `(待补)` 概念（还没学）
- 排除最近 1 天内刚答过的
- 按 priority 降序取前 N 个

### random 槽：从已学概念全集随机抽

- 池：**所有已学概念**（**包括 mastery >= 90 的**——这是 random 槽的核心价值：偶尔抽到"以为熟了"的概念暴露遗忘）
- 排除：最近 24 小时内刚答过的
- 排除：本次 priority 槽已选的（去重）
- 池子不够时：实际数 = min(配额, 剩余池子大小)

### 显示方案（每题标注来源）

```
[30 min] 计划：
  1. [[token]]   快题（priority: mastery 45, 21d）
  2. [[evals]]   快题（priority: mastery 50, 14d）
  3. [[rag]]     快题（priority: mastery 55, 7d）
  4. [[ml-paradigms]] 快题（random）  ← 防"以为熟了"
  5. 深读：[[rag]] 第 7 节（针对你上次的 chunk size 弱点）

走？(y / n / 调整)
```

如果用户说"调整"，进入对话式修改方案（可以改配额比例、换概念、加题、减题）。否则进入 Step 3。

### 配额可被用户临时覆盖

用户在触发时可加修饰词：
- `/quiz 30 norandom` → 4 题全 priority
- `/quiz 30 allrandom` → 4 题全 random
- `/quiz 30 random=2` → 改 random 槽数为 2（priority 槽 = 总数 - random 槽 - 深读）

---

## Step 3 · Execute（一题一题刷）

对方案里每个概念循环：

### 3.1 出题

1. **读概念页全文**（Read tool）
2. 用 `question-prompt.md` 的 system prompt + 概念页内容，**实时生成一道新题**
   - 严禁照抄页内 "关键问题" 块——必须基于内容生成**不同角度**的新题
   - 难度按当前 mastery 校准（详见 question-prompt.md）
3. 显示题目，等用户答

### 3.2 用户回答

- 用户输入答案 → 进入 3.3 评分
- 用户输入 `skip` / `跳过` →
  - 该概念 `mastery_new = max(0, mastery_old - 1)`
  - `last_reviewed = 今日`
  - 写回该概念页 frontmatter（Edit tool）
  - 进入下一题

### 3.3 评分（self-consistency 双跑）

**调 grader 前必读：**
- `target_role`（从 `_progress.md` frontmatter）
- `user_overrides`（从 `_progress.md` "用户判别偏好" 区）

这两项作为 **额外 system context** 注入到 grader，让 grader 不凭抽象判断、不重复犯用户已推翻过的分类错误。

**用 grader-prompt.md 跑 2 次评分，独立进行。**

实现方式（按优先级选）：
- **首选**：用 Task 工具启动 2 个并行 grader sub-agent，各自只看 (concept_page, question, user_answer, target_role, user_overrides)，互不知道彼此。各自输出 score + 4 维拆分 + 漏掉要点 + **每个 `[页内无/应补强]` 的判定理由**。
- **退路**：如果 Task 不可用，**在当前 context 顺序跑两轮**，第二轮 system prompt 前加一句"忽略上次评分，独立从零评分"。

**合成最终评分：**
- 总分 = min(score_1, score_2)
- 如果 |score_1 - score_2| > 20 → flag 为"判分不稳定"，写入 _log
- 4 维拆分：取较低那次的
- 漏掉要点：合并两次去重；tag 取较保守的（[应补强] vs [超纲] 冲突时取 [超纲]）；理由合并

### 3.4 显示反馈

按 grader-prompt.md 定义的输出格式展示。**关键**：把 `[页内有]` / `[页内无 / 应补强]` / `[超纲]` 三类要点视觉上分开 + **每个 wiki gap 必须显示 grader 理由 + 编号**（供用户 override）。

```
【评分】总分 X / 100  （依据 target_role: <当前值>）

✓ 概念准确度 22/25 — 公式拆得对
~ 关系把握 18/25 — 没区分 input/output token 用量
✗ 反例/边界 12/25 — 没考虑 API 流量
✓ 个人洞察 20/25 — 提了"叙事转向"

【你忘了的要点（页内有）】
- 要点 1 —— 页内位置：[[token]] 第 3 节
- 要点 2 —— 页内位置：[[token]] 公式部分

【🔧 Wiki 该补强（grader 判定 [应补强]，你可以推翻）】

(1) [[token]] 缺：prefill 并行 / decode 自回归串行 + 倍率机制
    Grader 理由：基于 target_role "DeepSeek Harness PM 候选人"——推理性能基础是
    Harness 团队 PM 必懂；KV Cache、agent loop 延迟优化等下游话题依赖它
    建议补到：[[token]] 的"为什么 output 比 input 贵"一节

(2) [[token]] 缺：tokenizer 不同语言效率差异
    Grader 理由：AI PM 默认要懂"中文比英文费 token"这种实操常识
    建议补到：[[token]] 末尾"实操注意"一节

【延伸阅读（超纲，不扣分）】
- MoE 模型的 token 计费特殊性 —— grader 判定 [超纲]，因为它是研究前沿

【横向提示】这道题的弱点和 [[xxx]] 相关 —— 都涉及 [pattern]

mastery: 45 → 68
```

**用户可以选择立即处理 / 推翻分类**（在反馈后等用户输入）：

| 输入 | 动作 |
|---|---|
| `补 (1)` / `补 (1)(2)` | 跳到 3.4.5 实时补 wiki，针对编号要点 |
| `override (1) to 超纲` | 推翻分类，要点 (1) 改为 [超纲]，不算扣分，把分数加回去；记入用户偏好 |
| `override (1) to 页内有` | 改为 [页内有]，提示"既然页内有那请指出在哪"——如用户找不到则不修改 |
| `记下来` | 不补也不推翻，进 wrap up 阶段汇总 |
| `继续` / `next` | 进入下一题 |
| 用户答的是新内容（不是命令） | 视为对题目的补答——重跑评分 |

### 3.4.5 子流程：实时补 wiki

仅当用户选 "补 (N)" 时触发。

1. Read 目标概念页全文
2. 基于 grader 输出的 `[页内无 / 应补强]` 要点（仅被选中的编号），**起草补丁**（建议加在哪一节、加什么内容、约 100-300 字）
3. 展示草稿给用户 review
4. 用户选 y/n/调整：
   - `y` → Edit 概念页 + 更新 frontmatter `Last Updated`
   - `n` → 不补，但记入 `_progress.md` 的"wiki 待补强"区
   - `调整` → 对话式修改后再 y/n
5. 完成后回到 3.4，等用户下一个命令（可能还有别的编号要处理）

### 3.4.6 子流程：处理 override

仅当用户输入 `override (N) to [新tag]` 时触发。

1. 找到编号 N 对应的要点和原 tag
2. 更新本次评分：
   - 原 [应补强] → [超纲]：把该点扣的分加回去；从 wiki gap 清单移除
   - 原 [应补强] → [页内有]：要求用户指出页内位置，找不到则保持原 tag
   - 原 [超纲] → [应补强]：纳入 wiki gap 清单
3. **写入 `_progress.md` 的"用户判别偏好"区**（按 state-schema.md 格式）——记录要点关键词 / pattern + 原 tag + 用户判定 + 当次概念页 + 日期
4. 显示更新后的反馈（新分数 + 新清单），等用户下一个命令

### 3.5 更新概念页 frontmatter

用 Edit tool 改该概念页的 frontmatter：

```yaml
mastery: 68          # mastery_new = round(0.6 * old + 0.4 * score)
last_reviewed: 2026-05-23
```

如果 frontmatter 里没有 mastery 字段，添加；如果没有 last_reviewed 字段，添加。

### 3.6 深读节点（若方案含深读）

到深读步骤时：
1. 把指定段落 Read 出来
2. 显示给用户读（不出题）
3. 用户读完说 "ok" / "下一个" 后进入下一道题

---

## Step 4 · Wrap up（收尾）

### 4.1 汇总输出

```
✅ N min session 完成

题数：N / 平均：X 分 / skip：M
mastery 变化：
  [[xxx]]  45 → 68
  [[yyy]]  50 → 55

🔍 这次发现的横向弱点（记忆/理解 gap）：
  - pattern 1（多题相关）

🔧 Wiki 补强清单（本次累积，未在 3.4.5 实时补的）：
  - [[token]] 缺：prefill / decode 并行结构 + 倍率机制
  - [[evals]] 缺：LLM-as-judge 偏见的常见缓解方案

📝 下次建议：
  - 巩固 [[xxx]]、[[yyy]]（记忆 gap）
  - 新概念建议：[[zzz]]（求职相关 / 上游被多个概念依赖）
```

### 4.1.5 收尾问询：要不要现在批量补 wiki？

如果"Wiki 补强清单"非空，问用户：

```
要现在批量补这 N 条 wiki gap 吗？
1) 全部起草 + 你 review（推荐用于 1-2 条）
2) 只记到 _progress.md 的"wiki 待补强"区，下次再说
3) 选择性补（你挑哪几条）
```

按选择执行。补完的从 _progress.md "wiki 待补强"区移除。

### 4.2 重写 `_progress.md`

按 `state-schema.md` 的模板**完整重写** `_wiki/_progress.md`（覆盖式）：
1. Glob 所有概念页（`L*/`、`_themes/`），读每个的 frontmatter 取 `mastery` 和 `last_reviewed`
2. 计算总数、平均、分布、Top 10 优先级
3. 合并"待重点关注 pattern"：累积已有 + 本次新发现
4. 最近 7 天 session 记录（从 `_log.md` 取）

### 4.3 追加 `_log.md`

**确保 `_log.md` 存在**——不存在则创建（含 minimal frontmatter + 标题）。然后**直接 append 到文件末尾**（不依赖任何特定章节结构，比如 "后续操作"——保证对任意 vault 都能 work）。

**如果文件不存在**，先用以下模板创建：

```markdown
---
Author: concept-quiz skill
Source Type: Wiki (auto-generated)
tags:
  - Log
---

# Wiki Activity Log

> Append-only log. Each /quiz session writes a section at the end.
```

**然后无论新建还是已存在**，都在文件末尾追加 session 记录：

```markdown

## 2026-05-23 — /quiz session（30 min）

- 题数：3，skip：0
- 平均分：72
- 涉及概念：[[token]], [[evals]], [[rag]]
- mastery 变化总和：+47
- 新发现弱点 pattern：声称 vs 实际可验证（多题相关）
- judge 不稳定题：0
```

⚠️ **绝不**修改 `_log.md` 已有内容；**绝不**在中间插入；只能 append 到文件末尾。这保证 _log.md 是 append-only 事件源。

---

## 子流程：重建快照（首次 / `_progress.md` 不存在时）

1. Glob 所有概念页：`{VAULT_WIKI}/L*/`*.md` 和 `{VAULT_WIKI}/_themes/*.md`
2. 排除 `LX-overview.md` 和 `_*.md`（这些是结构页不是概念页）
3. 读每个概念页 frontmatter
4. 如果没有 `mastery` 字段 → 默认 50；如果没有 `last_reviewed` → 默认 30 天前
5. 按 `state-schema.md` 生成首版 `_progress.md`
6. 告知用户："首次启动，已为 N 个概念初始化 mastery=50。"

---

## 关键不变量

- **永不删除概念页**。只读取 + 更新 frontmatter
- **不修改 `Learn/` 目录**。只读 `_wiki/`
- **`_log.md` 是 append-only**。永远不修改既有条目，只追加
- **mastery 单调或缓动**：答题用 EWMA（`0.6 * old + 0.4 * score`），skip 减 1
- **判分独立**：两轮评分互不参考（用 Task 或显式 system prompt 隔离）
- **不谄媚**：grader 默认从 100 扣分，不夸优点

## 错误处理

- 概念页 frontmatter 损坏 → skip 该概念，warn 用户
- 用户答案为空 → 当作 skip 处理
- judge 两次差距 > 20 → 显示警告，让用户决定是否人工 review
- Task 工具不可用 → 退回单 context 顺序跑两次
