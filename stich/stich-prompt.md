# STICH Prompt — paste this into Claude along with your CLAUDE.md contents

---

**How to use:** Copy everything below the line, paste it into Claude (claude.ai or Claude Code), then paste your CLAUDE.md contents after it.

---

Analyze the following CLAUDE.md file using the STICH framework. Sort every line into the right container type:

- **Instruction** — Identity, defaults, constants that are true every session. Should load every turn. Keep it under 10 lines.
- **Skill** — Multi-step workflow for a specific task type. Only loads when a trigger matches. Needs at least 3 steps to justify being a skill.
- **Tool** — Something that requires a capability the agent doesn't have (database access, API calls, internal tools). Flag these — I'll need to set up MCP servers.
- **Command** — A deliberate action I trigger explicitly (like /review or /plan). Not automatic.
- **Hook** — A structural guardrail that must be enforced no matter what. The agent cannot reason its way around it. Use only when the cost of getting it wrong once is high.

For each line, ask:
1. Every session? → Instruction
2. Multi-step workflow? → Skill
3. Needs new capability? → Tool (flag it)
4. User triggers it? → Command
5. Must be enforced structurally? → Hook
6. One-time or session-specific? → Remove it

Tiebreakers:
- High cost of failure (broken deploy, leaked secrets) → Hook, not instruction
- Only matters 20% of sessions → not an instruction
- "When [X], do [Y steps]" → almost always a Skill

Now produce the full output:

1. **New CLAUDE.md** — only instruction-level lines, under 10 lines
2. **Skill files** — for each skill, write the full file with: Trigger, Steps (action verbs only, no "think carefully"), Success criteria, Don't-use-when
3. **Command files** — for each command, write the slash command definition
4. **hooks.json** — for each hook, write the PreToolUse hook with matcher, BLOCK message, and exit 1
5. **Tool gaps** — list capabilities I'd need to add
6. **Removal candidates** — lines that don't belong in a persistent file

End with a summary table showing the count of each type.

Here is my CLAUDE.md:

```
[PASTE YOUR CLAUDE.md HERE]
```
