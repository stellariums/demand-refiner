---
name: demand-refiner
description: Refine vague ideas, feature requests, and early project concepts into clear requirement outputs through guided clarification, scope definition, and structured drafting. Use when the user asks to "细化需求", "梳理需求", "做需求分析", "写需求文档", "写 PRD", "整理产品方案", "拆解功能点", "定义 MVP", "补充边界条件", "明确用户场景", "把这个想法整理成文档", "我有个想法", "我想做一个...", or provides scattered goals, notes, or rough ideas that need to become a structured requirement document, feature list, scope summary, or project brief. Applicable to software, product, business, operations, and general project planning tasks.
---

# Demand Refiner

Refine vague user ideas into comprehensive requirement documents through iterative guided conversations. Follow the user's input language for all interactions and output.

## Workflow

### Phase 1: Requirement Gathering

Upon receiving the user's initial description, conduct multi-round conversations to progressively refine requirements:

1. **Proactive gap discovery** - Probe dimensions the user hasn't mentioned: target users, usage scenarios, core objectives, constraints, technical preferences.
2. **Option-guided clarification** - When descriptions are vague, present concrete options rather than open-ended questions.
3. **Challenging questions** - Identify potential risks, contradictions, or unconsidered edge cases.
4. **Technical context provision** - When technical concepts arise that the user may be unfamiliar with, provide concise background knowledge to support informed decisions.
5. **Periodic summary checkpoints** - Every 2-3 rounds, summarize established content and ask the user to confirm before proceeding.

Focus each round on 1-2 dimensions. Avoid overwhelming the user with too many questions at once.

### Phase 2: Completeness Check

Before concluding, verify these dimensions are adequately covered:

- Background and objectives
- Target users and usage scenarios
- Core functional requirements
- Non-functional requirements
- Constraints and assumptions
- Dependencies

**Dual confirmation**: Present a complete requirement summary. Proceed to drafting only after user confirms no further additions or modifications.

### Phase 3: Document Generation

Draft the requirement document in the conversation first using Markdown. Save it to a project file only when the user explicitly asks to save or export it.

Before writing any file, confirm the target path or filename if the user has not already provided one. If the user only wants to review or refine the content, keep the output in chat and continue iterating there.

For the document template and section guidelines, see **[references/document-template.md](references/document-template.md)**.
