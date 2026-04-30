# Wiki Schema

## Domain
个人认知升级 — 追踪 AI 技术演进、决策框架、信息筛选方法、反焦虑实践，以及与 AI Agent 协作的认知模式变化。

## Conventions
- File names: lowercase, hyphens, no spaces (e.g., `three-knock-decision-framework.md`)
- Every wiki page starts with YAML frontmatter (see below)
- Use `[[wikilinks]]` to link between pages (minimum 2 outbound links per page)
- When updating a page, always bump the `updated` date
- Every new page must be added to `index.md` under the correct section
- Every action must be appended to `log.md`
- **Provenance markers:** On pages that synthesize 3+ sources, append `^[raw/articles/source-file.md]`
  at the end of paragraphs whose claims come from a specific source.
- **AI Agent transcripts** saved in `raw/transcripts/` use filename format: `YYYY-MM-DD-topic-slug.md`
- **Daily notes** saved in `raw/dailynotes/` use filename format: `YYYY-MM-DD.md`
- **User notes** saved in `raw/notes/` — free-form, no strict frontmatter required; AI reads and extracts themes but never modifies the original files

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from taxonomy below]
sources: [raw/transcripts/YYYY-MM-DD-topic-slug.md]
# Optional quality signals:
confidence: high | medium | low
contested: true
contradictions: [other-page-slug]
---
```

## Tag Taxonomy

### AI & Technology
- `ai-model` — 大模型架构、能力、评测
- `ai-agent` — Agent 框架、工具调用、多智能体
- `ai-training` — 训练方法、RL、 fine-tuning
- `ai-inference` — 推理优化、量化、部署
- `llm` — 大语言模型相关通用话题
- `mcp` — Model Context Protocol 相关

### Cognition & Decision
- `decision-framework` — 决策模型、思维框架
- `cognitive-bias` — 认知偏差、心理陷阱
- `information-management` — 信息筛选、知识管理
- `attention-economy` — 注意力管理、抗干扰
- `learning-method` — 学习方法、技能习得

### Practice & Tools
- `obsidian` — 笔记工具、第二大脑实践
- `hermes` — Hermes Agent 使用、配置、skill
- `anti-fomo` — 反信息焦虑、反 FOMO 实践
- `workflow` — 工作流、自动化
- `daily-note` — 每日总结、反思记录

### Meta
- `person` — 人物、研究者、实践者
- `comparison` — 对比分析
- `book` — 书籍、课程、系统内容
- `prediction` — 趋势判断、未来预测
- `controversy` — 争议话题、未决问题

Rule: every tag on a page must appear in this taxonomy. If a new tag is needed,
add it here first, then use it.

## Page Thresholds
- **Create a page** when an entity/concept appears in 2+ sources OR is central to one source
- **Add to existing page** when a source mentions something already covered
- **DON'T create a page** for passing mentions, minor details, or things outside the domain
- **Split a page** when it exceeds ~200 lines — break into sub-topics with cross-links
- **Archive a page** when its content is fully superseded — move to `_archive/`, remove from index

## Entity Pages
One page per notable entity. Include:
- Overview / what it is
- Key facts and dates
- Relationships to other entities ([[wikilinks]])
- Source references

## Concept Pages
One page per concept or topic. Include:
- Definition / explanation
- Current state of knowledge
- Open questions or debates
- Related concepts ([[wikilinks]])

## Comparison Pages
Side-by-side analyses. Include:
- What is being compared and why
- Dimensions of comparison (table format preferred)
- Verdict or synthesis
- Sources

## Daily Notes
Personal daily reflections saved in `raw/dailynotes/`.
- Filename: `YYYY-MM-DD.md`
- No strict structure required — free-form reflection
- Typical content: what was learned, what was tried, what to revisit
- Agent may periodically scan dailynotes to extract recurring themes,
  update concept pages, or identify knowledge gaps
- Individual dailynotes generally do NOT warrant their own wiki page,
  but themes across multiple dailynotes may trigger concept page creation

## User Notes
User-written notes saved in `raw/notes/`, created manually via Obsidian or other editors.
- No strict frontmatter or naming convention required
- Typical content: original thoughts, reading notes, meeting notes, half-baked ideas
- AI reads these notes during periodic scans but **never modifies the original files**
- Good notes may be "promoted" by AI into formal `concepts/` or `entities/` pages
- If a note covers a topic that already has a wiki page, AI may suggest merging
  rather than creating duplicate content

## Update Policy
When new information conflicts with existing content:
1. Check the dates — newer sources generally supersede older ones
2. If genuinely contradictory, note both positions with dates and sources
3. Mark the contradiction in frontmatter: `contradictions: [page-name]`
4. Flag for user review in the lint report
