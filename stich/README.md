# /stich — Sort your CLAUDE.md into the right containers

Analyzes your CLAUDE.md using the STICH framework and splits it into five container types:

- **Skill** — Multi-step workflows that load only when relevant
- **Tool** — Capabilities the agent doesn't have natively
- **Instruction** — Identity and defaults that load every turn
- **Command** — Actions the user triggers deliberately
- **Hook** — Structural guardrails that can't be bypassed

## Quick start

### Option 1: Claude Code command

```bash
cp stich.md ~/.claude/commands/stich.md
```

Then in Claude Code:
```
/stich
```

It reads your CLAUDE.md, analyzes every line, and creates the output files automatically.

### Option 2: Standalone prompt (works in claude.ai)

Open `stich-prompt.md`, copy everything below the instructions line, paste it into Claude, then paste your CLAUDE.md contents after it.

## What it produces

- Rewritten `CLAUDE.md` (trimmed to identity-level only)
- `skills/*.md` files for each identified workflow
- `.claude/commands/*.md` for deliberate actions
- `.claude/hooks.json` for structural guardrails
- List of tool gaps and removal candidates

## Example

An 18-line CLAUDE.md with mixed concerns becomes:

```
Instructions:  4 lines  → CLAUDE.md
Skills:        6 files  → skills/
Commands:      1 file   → .claude/commands/
Hooks:         4 rules  → .claude/hooks.json
```

Full walkthrough: [Part 2 article](https://medium.com/@shivarawat24) (link coming soon)
