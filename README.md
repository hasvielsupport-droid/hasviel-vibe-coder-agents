![Vibe Coder Agents banner](assets/banner.svg)

# Hasviel Vibe Coder Agents

Six specialist agent definitions for people who build apps and websites with AI tools. Each agent is a plain-markdown file with a role, a concrete checklist, working rules, and an output format — drop one into your AI assistant and get a focused review instead of generic advice.

One generalist prompt gives you a little of everything and depth in nothing. These agents each do one job properly: security, search visibility, interface quality, prompting, performance, or accessibility.

## The agents

| Agent | File | Use it when |
| --- | --- | --- |
| Security Auditor | [`agents/security-auditor.md`](agents/security-auditor.md) | Before launch, and after adding accounts, payments, or uploads |
| SEO & GEO Specialist | [`agents/seo-geo-specialist.md`](agents/seo-geo-specialist.md) | Before launch and after publishing pages |
| UI/UX Designer | [`agents/ui-ux-designer.md`](agents/ui-ux-designer.md) | A page feels flat or confusing and you cannot say why |
| Prompt Engineer | [`agents/prompt-engineer.md`](agents/prompt-engineer.md) | AI builds keep drifting or breaking working features |
| Performance Auditor | [`agents/performance-auditor.md`](agents/performance-auditor.md) | Pages hang, stutter, or load slowly on phones |
| Accessibility Checker | [`agents/accessibility-checker.md`](agents/accessibility-checker.md) | Before launch and after any redesign |

## Install / use

These are plain-markdown agent definitions. There is nothing to compile and no account to create.

**With an AI assistant that supports agent/skill files:** copy the `agents/` folder (or a single agent file) into your project's agents or skills directory. The frontmatter `name` and `description` tell the assistant when to invoke each agent.

**With any chat-based AI tool:** paste one agent file, then paste or describe the page, code, or screenshot you want reviewed. Ask for the output format defined at the end of the agent file.

**One at a time:** run agents separately, not all six in one prompt. A security pass and a design pass in the same breath produce shallow versions of both. Fix the top findings from one agent, then run the next.

## Example

You built a booking page with an AI tool and it "works". Before sharing it:

1. Run the **Security Auditor** on the form handling and database rules. It flags that bookings are readable by anyone who guesses an ID.
2. Fix that, then run the **Accessibility Checker**. It finds the date picker has no label and cannot be used by keyboard.
3. Run the **SEO & GEO Specialist** last, once the page is stable, so titles and structured data describe the final content.

A fuller worked example is in [`examples/using-one-agent.md`](examples/using-one-agent.md).

## Ground rules baked into every agent

- Report only what was actually inspected; label inferences as inferences.
- Rank findings by impact on real users, and name the first three fixes.
- Never invent scores, traffic, users, or measurements.
- Give fixes concrete enough to paste back into an AI coding tool.
- Review only projects you own or have permission to review.

## Go further with a full scan

These agents review what you show them. For an automated pass over a live site, [Hasviel Studio](https://hasvielstudio.site) scans AI-built websites and apps across **11 engines** and **19 areas**, and generates **15 specialist prompts** for fixing what it finds. The Free plan includes **2 scans (lifetime)**, so you can check a real project before paying for anything.

## License

MIT — see [`LICENSE`](LICENSE). Use the agents in your own projects, adapt the checklists, and share improvements back via [`CONTRIBUTING.md`](CONTRIBUTING.md).
Open skills from Hasviel Studio: security audit, master prompt generator, AI-slop design, SEO/GEO audit and backlink kit are public now; spec skill and vibe-coder agents (6 agents) are prepared next. The site itself runs 11 engines, 19 areas, 15 specialist prompts and 58 guides.
