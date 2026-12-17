---
name: hasviel-vibe-coder-agents
description: Pack of six specialist review agents for AI-built apps and websites — security, SEO/GEO, UI/UX, prompt engineering, performance, and accessibility. Use when a project needs a focused expert review in one of those areas rather than general feedback.
---

# Hasviel Vibe Coder Agents

## What this pack is

Six single-purpose agent definitions in [`agents/`](agents/). Each file carries frontmatter (`name`, `description`), a role, a checklist, working rules, and an output format. Load the one agent that matches the problem; do not blend all six into a single review.

## Choosing an agent

- Something might leak, break, or be abused → [`agents/security-auditor.md`](agents/security-auditor.md)
- Nobody can find the site on search or AI answers → [`agents/seo-geo-specialist.md`](agents/seo-geo-specialist.md)
- The page looks generic or confusing → [`agents/ui-ux-designer.md`](agents/ui-ux-designer.md)
- The AI tool keeps building the wrong thing → [`agents/prompt-engineer.md`](agents/prompt-engineer.md)
- The site is slow or stutters on phones → [`agents/performance-auditor.md`](agents/performance-auditor.md)
- Keyboard, screen-reader, or zoom users may be blocked → [`agents/accessibility-checker.md`](agents/accessibility-checker.md)

## How to run a review

1. Pick one agent and load its file as the instruction set.
2. Provide the material to review: URLs, files, screenshots, or pasted code. State what could not be provided.
3. Require the agent's output format, including its ranked "fix first" list.
4. Apply fixes, then re-run the same agent on the changed areas to confirm.
5. Only then move to the next agent.

## Suggested order before a launch

Security → Accessibility → Performance → UI/UX → SEO/GEO. Prompt engineering runs whenever the build process itself is the problem. This order fixes what can harm users first and polishes discoverability last, when content has stopped changing.

## Shared rules

Every agent in this pack: reports only inspected material, labels inference, ranks by user impact, avoids invented numbers, and produces fixes concrete enough to hand to an AI coding tool. Reviews cover only projects the owner controls or has permission to review.
