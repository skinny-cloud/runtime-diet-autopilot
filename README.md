# Claude Code Runtime Diet Autopilot

**One command. See what can weigh on your Claude Code session before you type anything.**

I was on git `main`. Claude was on a three-day session branch.  
That mistake cost 389,169 tokens at session start before I typed a real prompt.

Most of that load was invisible to me. This script makes it visible.

---

## What it does

Scans your local Claude Code context surfaces. It only reads them, sends nothing anywhere, and writes its report into a new folder:

- `~/.claude/projects/` transcript store
- `CLAUDE.md` files
- Hooks, skills, rules
- Recent session branches

Outputs a **Runtime Diet Card**: your visible context load, ranked by size, with a next-session hygiene rule generated for your specific setup.

```
$ bash scripts/claude-runtime-diet-report.sh /path/to/your/project

Runtime Diet Report written to:
  runtime-diet-report-20261224-103131

Open first:
  my-runtime-diet-card.md
  NEXT-SESSION-RULE.md
```

---

## Install

No install. Clone it, read it, run it. You need bash and jq.

```bash
git clone https://github.com/skinny-cloud/runtime-diet-autopilot
cd runtime-diet-autopilot
bash scripts/claude-runtime-diet-report.sh /path/to/your/project
```

---

## What you get

- `scripts/claude-runtime-diet-report.sh` — one-command report generator
- `scripts/claude-runtime-static-baseline.sh` — read-only local baseline
- `docs/389k-case-study.md` — the real incident: how 389K tokens were burned before the real work began
- `docs/context-surfaces-checklist.md` — every surface that can inflate your context
- `docs/session-hygiene-playbook.md` — `/clear`, `/compact`, fresh sessions, MCP discipline
- `templates/runtime-diet-card.md` — the card to fill in. Take out project names and private paths before you share it.

---

## Privacy

Read-only. Nothing leaves your machine. No account, no email, no telemetry.

---

## The receipts

One restart, a two-word prompt, and the bill showed 389,169 cache-creation input tokens. What happened, and what I cannot prove: [docs/389k-case-study.md](docs/389k-case-study.md).

The agents that win aren't the ones with the most context.  
They're the ones that know what not to load.

→ **[skinny.cloud](https://skinny.cloud)** — lean AI ops, real receipts, no fluff.

---

## License

Apache-2.0. Use it, fork it, build on it.
