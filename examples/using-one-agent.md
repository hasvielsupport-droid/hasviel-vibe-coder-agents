# Example: Using One Agent

You do not need a multi-agent setup to benefit. Start with one agent, one job, one clear output.

## Scenario
You vibe-coded a landing page for a local business and want it checked before launch.

## Step 1 — Pick the agent
For a launch check, start with `agents/security-auditor.md` if the site has forms or login, or `agents/seo-geo-specialist.md` if it is a public marketing page.

## Step 2 — Load it
- **Claude Code / Codex:** save the file in your project's agent/skill folder, or paste its contents at the start of the session.
- **Cursor / Windsurf:** add it as a rule or reference it with `@security-auditor.md`.
- **ChatGPT / Claude chat:** paste the agent file, then paste your page URL or code.

## Step 3 — Give it a concrete task
```text
Use the security-auditor agent. Review this project before launch.
Focus on the contact form and the admin page.
Output: verdict, findings table, and one copy-ready fix prompt.
Do not change code yet — report first.
```

## Step 4 — Act on the output
1. Read the findings table. Fix Critical and High items first.
2. Paste the agent's fix prompt into your coding tool.
3. Re-run the same agent and ask: "Which findings are now resolved, and what remains?"

## Tips
- One agent per session keeps the output focused.
- Always ask for a report before code changes on a live site.
- Combine agents in sequence (security, then SEO, then performance), not all at once.
