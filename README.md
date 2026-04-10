# AI Skills & Prompts

Open-source collection of prompts, skills, and commands for AI coding agents.

Built for Claude Code but the concepts apply to any AI coding assistant.

## What's here

Each folder contains a self-contained skill or prompt you can use directly.

### STICH Framework

A framework for sorting AI behavior guidance into the right container: **S**kill, **T**ool, **I**nstruction, **C**ommand, **H**ook.

| File | What it does | How to use |
|---|---|---|
| [`stich/stich.md`](stich/stich.md) | Claude Code `/stich` command | Copy to `.claude/commands/stich.md`, then run `/stich` |
| [`stich/stich-prompt.md`](stich/stich-prompt.md) | Standalone prompt for claude.ai | Paste into Claude along with your CLAUDE.md |

**Read the full writeup:**
- [Part 1: The STICH framework + how to write Skills](https://medium.com/@shivarawat24/your-ai-coding-agent-ignores-half-your-rules-you-wrote-them-in-the-wrong-place-678069dc0466)
- [Part 2: Worked example](https://medium.com/p/a643e4881d27)

## How to use

**Claude Code command:**
```bash
# Copy a command to your Claude Code setup
cp stich/stich.md ~/.claude/commands/stich.md

# Then run it
# /stich
```

**Standalone prompt:**
Open the prompt file, copy the contents, paste into Claude, then paste your CLAUDE.md after it.

## Contributing

If you've built a useful skill or prompt, open a PR. Keep each one in its own folder with a README explaining what it does and how to use it.

## License

MIT
