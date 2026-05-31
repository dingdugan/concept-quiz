# State Schema — `_progress.md` 格式约定

> SKILL.md 的 Step 4.2 按这个模板**完整重写** `_wiki/_progress.md`。
> `_progress.md` 是单一真相源，每次 session 结束后覆盖式重生成。

---

## 概念页 frontmatter 增量字段

每个概念页（`L*/*.md`、`_themes/*.md`，**排除** `LX-overview.md` 和 `_*.md`）的 frontmatter 增加两个字段：

```yaml
---
Author: Claude
Create Time: ...
Last Updated: 2026-05-23      # 答题时也算 update
Source Type: AI Wiki
tags: [...]
mastery: 68                   # 0-100，缺省视为 50
last_reviewed: 2026-05-23     # YYYY-MM-DD，缺省视为 30 天前
---
```

- `mastery` 缺省 = 50（中性默认）
- `last_reviewed` 缺省 = 今日 - 30 天

---

## `_progress.md` 完整模板

```markdown
---
Author: Claude
Last Updated: 2026-05-23
Source Type: AI Wiki
target_role: DeepSeek Harness 团队 AI PM 候选人，3 个月内面试
tags:
  - Progress
  - AI
---

# AI Wiki 学习进度

> 本文件由 `/quiz` skill 在每次 session 结束后**覆盖式重写**（部分字段）。
> 单一真相源——所有 mastery / 上次复习时间从各概念页 frontmatter 汇总而来。

> **frontmatter `target_role`** 是 grader 和 question generator 的判别锚——决定 `[应补强]` vs `[超纲]` 的边界。可手动编辑。改了之后下次 session 立即生效。

## 整体快照

- 已学概念页：N
- 待补概念（gap）：M
- 平均熟练度：X / 100
- 上次 session：YYYY-MM-DD

## 熟练度分布

- 高（≥80）：a 个
- 中（40-79）：b 个
- 低（<40）：c 个

## 各层进度

> "概念数" 列格式：`已完成数 (+ gap 数)`——gap 从 [[_index]] 进度表读，不要漏。

| 层 | 概念数 | 平均 mastery | 高/中/低 |
|---|---|---|---|
| L0 Foundations | 6 | 65 | 1/4/1 |
| L1 Classical ML | 3 | 70 | 1/2/0 |
| L2 Deep Learning | 1 (+2 gap) | 60 | 0/1/0 |
| L3 LLM Core | 3 (+6 gap) | 55 | 0/2/1 |
| L4 LLM Engineering | 7 (+2 gap) | 62 | 1/5/1 |
| L5 Agents & Tools | 2 (+8 gap) | 70 | 1/1/0 |
| L6 Lifecycle | 5 | 75 | 2/3/0 |
| L7 AI Product | 9 (+1 gap) | 80 | 4/5/0 |
| _themes | 1 | 50 | 0/1/0 |

## 主题进度

| 主题 | 平均 mastery |
|---|---|
| [[agent-engineering]] | 50（含8个待补） |

## 最该刷 Top 10（按优先级降序）

> 公式：`priority = (1 - mastery/100) × log(days_since_reviewed + 1)`
> 已排除 mastery ≥ 90 和 (待补) 的概念

1. [[token]]      — mastery 45, 21 天前
2. [[evals]]      — mastery 50, 14 天前
3. [[rag]]        — mastery 55, 7 天前
4. [[bias-variance]] — mastery 40, 60 天前
5. [[chatbot-vs-agent]] — mastery 60, 30 天前
... (up to 10)

## 待重点关注（横向弱点 pattern）

> 由 grader 在多题答案里识别出的反复出现的弱点关键词 / 思维盲点。
> 每个 pattern 显示：出现次数、最近一次的相关概念。

- **"声称 vs 实际可验证"** — 出现 3 次，最近相关：[[token]]、[[evals]]
- **"模型局限边界"** — 出现 2 次，最近相关：[[rag]]、[[prompting]]

## 🔧 Wiki 待补强清单（累积，从 grader 的 [页内无 / 应补强] 标记收集）

> 每次 session 后追加；用户在 SKILL.md Step 3.4.5 或 4.1.5 选择补完的从这里移除。
> 这是 quiz 的核心副产品——把答题暴露的 wiki gap 变成可操作的补 wiki 行动项。

- [[token]] 缺：prefill / decode 并行结构 + 倍率机制（建议补"为什么 output 比 input 贵"一节）— 提出于 2026-05-31
- [[evals]] 缺：LLM-as-judge 偏见的常见缓解方案（reference answer / multi-judge voting）— 提出于 2026-06-XX
- ...

## 🎯 用户判别偏好（grader 默认 vs 用户 override 累积）

> 每次用户在 SKILL.md Step 3.4.6 通过 `override (N) to [新tag]` 推翻 grader 分类时追加。
> grader 评分前必读——命中条目按用户判定，强制采用 ≥2 次推翻的偏好。
> 这是 quiz 的 RLHF 轻量版——用户的判决持续校准 grader 行为。

| 要点关键词 / pattern | grader 默认 | 用户 override | 次数 | 最近 | 涉及概念 |
|---|---|---|---|---|---|
| Mixture of Experts 计费 | [应补强] | [超纲] | 2 | 2026-05-31 | [[token]], [[fine-tuning]] |
| tokenizer 中文效率差异 | [超纲] | [应补强] | 1 | 2026-06-05 | [[token]] |
| ...新条目按时间追加 ... |

## 最近 7 天 session

> 从 _log.md 取最近 7 天的 /quiz 记录。

- 2026-05-23: /quiz 30 — 3 题，平均 72，涉及 [[token]] [[evals]] [[rag]]
- 2026-05-22: /quiz 10 — 1 题，65，[[bias-variance]]
- 2026-05-15: /quiz 60 — 6 题，平均 68，L4 扫荡
- ...

## 推荐下次

> 系统建议：基于上面 Top 10 + 待重点关注 pattern + 已 1+ 周没碰的层。

- 重点刷：[[token]]、[[evals]]（连续 2 次 session 仍低于 60）
- 补新坑：[[harness]]（[[agent-engineering]] 待补里最高优先级，求职相关）
- 整层扫荡：L3 LLM Core（平均 mastery 仅 55，且含 6 个 gap）

## 判分异常 flag

> grader self-consistency 两次评分差距 > 20 的题，flag 在这里供你手动 review。

- 2026-05-23 [[evals]]：第一轮 75 / 第二轮 50 → 最终取 50。题目和答案见 _log.md 该日期
- ...（若无则写"暂无"）
```

---

## 重生成算法（伪代码）

```
def regenerate_progress():
    # === Part A: 概念页（已完成的部分，从文件系统读）===
    concept_pages = glob([
        f"{VAULT_WIKI}/L*/*.md",
        f"{VAULT_WIKI}/_themes/*.md"
    ])
    # 排除结构页：_*.md 和 L?-overview.md
    concept_pages = [p for p in concept_pages
                     if not basename(p).startswith("_")
                     and "overview" not in basename(p).lower()]

    concepts = []
    for page in concept_pages:
        fm = parse_frontmatter(page)
        concepts.append({
            "name": basename_without_ext(page),
            "path": page,
            "layer": detect_layer_from_path(page),  # L0..L7 or _themes
            "mastery": fm.get("mastery", 50),
            "last_reviewed": fm.get("last_reviewed", today - 30 days),
        })

    # === Part B: 待补概念（gap，从 _index.md 读，不在文件系统）===
    # ⚠️ 不要漏这部分——gap 不是 0
    # 方法 1（推荐）：parse _index.md 的"完成进度"表
    #   - 总 gap = 末行 "**N + M gap**" 里的 M
    #   - 各层 gap = 每行第 4 列数字
    # 方法 2（兜底）：grep '(待补)' 出现次数
    #   gap_total = bash: grep -c '(待补)' {VAULT_WIKI}/_index.md
    
    gap_total = parse_index_progress_total_gap()
    gap_by_layer = parse_index_progress_per_layer_gap()
    # 形如: {"L0": 0, "L1": 0, "L2": 2, "L3": 6, "L4": 2, "L5": 8, "L6": 0, "L7": 1}

    # === Part C: 整体聚合 ===
    avg = mean(c.mastery for c in concepts)
    high = count(c.mastery >= 80)
    mid = count(40 <= c.mastery < 80)
    low = count(c.mastery < 40)
    # 写到 "整体快照"：待补概念（gap）= gap_total，不是 0
    # 写到 "各层进度" 表：每层用 "概念数 + gap 数" 显示，如 "L3 | 3 + 6 gap | ..."

    # === Part D: Top 10 优先级 ===
    def priority(c):
        days = (today - c.last_reviewed).days
        return (1 - c.mastery/100) * log(days + 1)
    top10 = sorted([c for c in concepts if c.mastery < 90],
                   key=priority, reverse=True)[:10]
    # 注意：Top 10 只从已学概念里选；gap 不参与（还没学，无法测）

    # === Part E: pattern + session 历史 ===
    # 横向 pattern：从已有 _progress.md "待重点关注" 读出来累积，本次 session 新发现追加
    # 最近 7 天 session：从 _log.md 解析 ## YYYY-MM-DD — /quiz 段

    # === Part F: 推荐下次 ===
    # 系统建议：基于 Top 10 + 横向 pattern + 各层覆盖度 + gap_total
    # 写回完整 markdown
    ...
```

## 关于不变量

- **frontmatter 只增不删**：永不删除概念页里已有字段（如 `Source Type`、`Author`）
- **`mastery` 范围**：[0, 100]，round 到整数
- **`last_reviewed` 格式**：严格 `YYYY-MM-DD`
- **_progress.md 是衍生数据**：丢了能重建；用户不应手编辑它
- **`_log.md` 是事件源（event log）**：是 truth；_progress 是 view
