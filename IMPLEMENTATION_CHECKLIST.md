# Implementation Checklist

> Items to do, sourced from conversations / issues / design decisions.
> Format: `- [ ]` (checkbox) + verb-start + specific file/component + verifiable完成标准
> Done items: `- [x]`. Reversed-after-consensus: `- [~]` with reason.

---

## v0.2 — Portability fixes（让别人 clone 后能真正用）

源：2026-05-31 跟用户的设计对话，三项 friction 暴露但当时只修了 _log.md 不存在的 bug，其他放到这里。

### 让 skill 不依赖 DG.D 特定的 wiki 结构

- [ ] `SKILL.md` 配置段：把 `CONCEPT_DIRS = L0-foundations, L1-..., _themes` 换成"自动 glob `$VAULT_WIKI/` 下所有非 `_` 开头的子目录"逻辑 → 完成标准：clone 到一个没有 L0-L7 结构的 vault 后 /quiz 能正确发现概念页

- [ ] `SKILL.md` Step 1 bootstrap：读概念页 frontmatter 时如果没有 `mastery` 字段就静默加默认 50；没有 `last_reviewed` 加默认 today-30d；**整页没 frontmatter 就给它加一个 minimal 的**（不要假定用户已经按 Obsidian 习惯写 frontmatter）→ 完成标准：clone 到一个没有 frontmatter 的 .md vault 后首次 /quiz 不报错

- [ ] `state-schema.md` "各层进度" 表：把硬编码的 L0-L7 行换成"按实际发现的 CONCEPT_DIRS 动态生成行"模板 → 完成标准：non-layered vault 的 `_progress.md` 不再出现 L0-L7 字样

- [ ] `state-schema.md` 重生成算法：把"读 `_index.md` 取 gap 数"这一步改为可选——如果用户 vault 没有 `_index.md` 就跳过 gap 计数显示，不报错 → 完成标准：vault 里没有 `_index.md` 时 /quiz wrap-up 正常完成

### README 增强

- [ ] `README.md` 加新 section "Adapting to your wiki structure" → 完成标准：明确告诉非 L0-L7 用户：(a) 改 `CONCEPT_DIRS` 自动模式 / (b) 改 `_progress.md` 模板 (c) frontmatter 字段名约定可改

- [ ] `README.md` 加 "What gets written to your vault" section（细化版）→ 列出 skill 会创建/修改的所有文件 + 字段 + 不会动什么 → 完成标准：用户读完知道这玩意会不会污染他的 wiki

### 测试

- [ ] 在一个**空 vault**（只有几个 .md，没 frontmatter，没层级结构）下完整跑一遍 /quiz → 4 步流程不报错，输出文件结构合理

- [ ] 在一个**已有结构但跟 L0-L7 完全不同**的 vault（比如按 PARA 法组织：Areas/Projects/Resources/Archive）下跑一遍 → CONCEPT_DIRS 自动发现机制能 work

---

## 后续想到的 / 来自 issues 的（按出现追加）

（待新增）

---

## 记录

- 2026-05-31：v0.1 发布。本 checklist 创建。fix (c) _log.md 不存在时报错的 bug 已修。
