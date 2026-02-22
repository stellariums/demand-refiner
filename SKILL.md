---
name: demand-refiner
description: Refine vague, incomplete project ideas into comprehensive requirement documents through multi-round guided conversations. Use when the user asks to "细化需求", "帮我梳理需求", "我有个想法", "我想做一个...", describes a vague project idea, mentions "requirement analysis", "需求分析", or needs help turning an idea into a structured requirement document. Applicable to any type of project including software, business, and general projects.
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

**Dual confirmation**: Present a complete requirement summary. Proceed to document generation only after user confirms no further additions or modifications.

### Phase 3: Document Generation

Generate a Markdown file (.md) saved to the project directory. Adapt structure flexibly based on actual content.

For the document template and section guidelines, see **[references/document-template.md](references/document-template.md)**.
