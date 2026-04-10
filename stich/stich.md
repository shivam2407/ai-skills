---
description: Analyze your CLAUDE.md using the STICH framework and split it into the right containers (Skills, Tools, Instructions, Commands, Hooks).
argument-hint: [path-to-claude-md (optional, defaults to CLAUDE.md in project root)]
---

# /stich — Sort your AI guidance into the right containers

You are applying the STICH framework to analyze and decompose a CLAUDE.md (or similar instruction file) into five distinct container types. Each container has a specific purpose and loading behavior:

- **Instruction** — Identity, defaults, constants. Loads every turn. Should be 5-10 lines max.
- **Skill** — Multi-step workflow for a specific task. Loads only when trigger matches.
- **Tool** — A capability the agent doesn't have natively. Requires MCP or external integration.
- **Command** — A deliberate action the user triggers explicitly (slash commands).
- **Hook** — A structural guardrail enforced outside the LLM. Cannot be reasoned around.

## Input

Read the file at `$ARGUMENTS`. If no path is provided, look for `CLAUDE.md` in the current project root. If that doesn't exist, look for `.claude/CLAUDE.md`. If nothing is found, ask the user to provide a path.

Read the file now. Do not proceed until you've read it.

## Analysis phase

Go through the file line by line (or block by block for multi-line entries). For each piece of guidance, ask these questions in order:

1. Does this apply on every single session, regardless of task? → **Instruction**
2. Is this a multi-step workflow tied to a specific type of task? → **Skill**
3. Does this require a capability the agent doesn't currently have? → **Tool** (flag it, but you can't build it here)
4. Is this something the user should trigger deliberately, not automatically? → **Command**
5. Should this be enforced structurally, where the agent cannot reason its way around it? → **Hook**
6. Is this a one-time or session-specific note? → Flag for removal (doesn't belong in a persistent file)

For lines that are ambiguous, use this tiebreaker:
- If the cost of the agent ignoring it once is HIGH (broken deploy, leaked secrets, team disruption) → Hook
- If it only matters for ~20% of sessions → it's not an Instruction, even if it feels like one
- If it says "when [doing X], do [Y steps]" → almost certainly a Skill
- If it's a single-line rule that applies broadly → Instruction is fine

## Output phase

After analysis, generate the following files. Do not ask for confirmation — just produce them. The user can review and adjust.

### 1. New CLAUDE.md

Write a trimmed CLAUDE.md containing ONLY instruction-level content. This should be short — identity, stack, style rules, universal constraints. Aim for under 10 lines.

Write this to `CLAUDE.md` (overwriting the original — the original content is preserved in your analysis output).

### 2. Skill files

For each identified skill, create a file at `skills/[descriptive-name].md` using this template:

```
# [Skill Name] -- [One-line description]

## Trigger
[Exact conditions — one sentence, specific]

## What this skill does
[One paragraph]

## Steps

### Step 1: [Name]
[Specific action — a verb, not "consider" or "think about"]

### Step 2: [Name]
[...]

## Success criteria
[How does the agent know it's done?]

## Don't use this skill when
[At least one counter-indication]
```

Every step must be an executable action. Do not write vague steps like "think carefully about the architecture." Write "Read 2-3 existing implementations in src/ and note the common patterns."

If you have enough context to include a Common Failures section, add one. If not, skip it rather than making one up.

### 3. Command files

For each identified command, create a file at `.claude/commands/[name].md`:

```
---
description: [One-line description]
---

# /[name] -- [Description]

## Steps
1. [Action]
2. [Action]
3. [Action]
```

### 4. Hooks

For each identified hook, collect them into a single `.claude/hooks.json` file. Use the PreToolUse event with appropriate matchers (Bash, Edit, Write). Each hook should:

- Match the right tool (Bash for git/command operations, Edit/Write for file modifications)
- Echo a clear BLOCK message explaining why
- Exit with code 1 to block the action

If a `.claude/hooks.json` already exists, read it first and merge your new hooks into the existing structure. Do not overwrite existing hooks.

Some hooks are hard to implement as simple grep-based checks (e.g., "always run the linter before committing" requires verifying a lint step ran before a commit, which a simple string match can't do). If you categorize something as a Hook but cannot write a reliable implementation for it, list it under "Hook gaps" in your summary with an explanation of why it's hard to enforce and what the user could do instead (e.g., a pre-commit git hook outside of Claude).

### 5. Tool flags

If any lines require capabilities the agent doesn't have (database access, internal API, Jira, etc.), list them at the end of your output as "Tool gaps." Don't try to build these — just flag them so the user knows what MCP servers or tools they'd need to set up.

### 6. Removal candidates

If any lines are session-specific, outdated, or don't belong in a persistent file, list them as "Removal candidates" with a brief explanation of why.

## Summary

After generating all files, print a summary table:

```
STICH Analysis Complete
═══════════════════════

Original: [N] lines in CLAUDE.md

  Instructions:  [N] lines  → CLAUDE.md
  Skills:        [N] files  → skills/
  Commands:      [N] files  → .claude/commands/
  Hooks:         [N] rules  → .claude/hooks.json
  Tool gaps:     [N] flagged
  Removals:      [N] suggested

Files created:
  - CLAUDE.md (rewritten)
  - skills/[name].md
  - skills/[name].md
  - ...
  - .claude/commands/[name].md
  - .claude/hooks.json
```

## Important

- Do NOT ask for permission before creating files. Create them all, then let the user review.
- Do NOT add content that wasn't in the original file. You are sorting, not inventing.
- Do NOT write skills for things that are just one-line rules. A skill needs at least 3 steps to justify its existence.
- If a line is too vague to produce 3 concrete, actionable steps (e.g., "think carefully about architecture"), absorb it into the closest related skill rather than creating a thin standalone file. A skill with filler steps is worse than no skill.
- Do NOT create a hook for something that's merely a preference. Hooks are for things where getting it wrong once has real consequences.
- If the original file is already clean and well-organized (under 10 lines, all identity-level), say so and don't force a decomposition.
