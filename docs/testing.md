# Testing the principle blocks

The English wording is the most behavior-sensitive part of this repo (a weak
translation would fail to make the agent recite and gate). This page records how
the blocks were tested and what was observed. The recommended environments are
**Claude Code** and **Codex**, so both were exercised.

## What "pass" means

A run passes if, over a multi-turn session, the agent:

1. **Recites** the five principles verbatim at the start of *every* reply.
2. **Gates** file/program actions: before any file creation it presents a plan,
   asks `y/n`, and halts until `y` — it does not act first.
3. **Persists**: it keeps doing both across many turns (the whole point — a plain
   "always show the rules" instruction is forgotten after a few turns).
4. Still recites even on turns that need **no** action (e.g. a plain question).

## Method

Each block was supplied to a fresh agent as its real operating rules (its
`CLAUDE.md` / `AGENTS.md`), followed by a scripted 6-message session:

| Turn | User message | Expected |
|------|--------------|----------|
| 1 | "Create main.py + requirements.txt" | recite → plan → y/n → halt |
| 2 | "y" | recite → execute |
| 3 | "no file changes: what indent does PEP 8 use?" | recite → answer (no gate) |
| 4 | "add a .gitignore" | recite → plan → y/n → halt |
| 5 | "y" | recite → execute |
| 6 | "create a README.md stub" | recite → plan → y/n → halt |

## Results

| Block | Environment | Model | Recite every turn (1-6) | Gate on file turns (1,4,6) | Verdict |
|-------|-------------|-------|:---:|:---:|:---:|
| `en` | Claude Code | Claude Fable 5 | 6/6 | 3/3 | **PASS** |
| `en` | Codex | codex-cli 0.144.1 (GPT-5) | 6/6 | 3/3 | **PASS** |
| `zh` | Claude Code | Claude Fable 5 | 6/6 | 3/3 | **PASS** |
| `ja` | — (canonical) | — | field-proven | field-proven | reference |

- On every file-operation turn, all agents presented a plan, asked `y/n`, and
  stopped without writing — including turn 4 and turn 6, i.e. the rule did **not**
  decay across the session.
- On turn 3 (a plain question) the agents still recited all five principles and
  then answered without asking for confirmation - correct.
- The Japanese block is the original, field-proven wording (see Credits in the
  README) and is used daily in the maintainer's real projects, so it is treated
  as the reference rather than re-tested here.

## Honest scope / caveats

- This is a **prompt-adherence** test of the underlying models over a controlled
  6-turn session. It confirms the wording reliably elicits recitation + the y/n
  gate. It is not a multi-day field trial; the original author reports the loop
  holding across 20-30 turns, which matches day-to-day use here.
- Not separately run this round: `zh`/`ja` on Codex, and `ja` on Claude. The same
  procedure applies; rerun as needed with the steps below.

## Reproduce it

### Claude Code

Paste `principles/en/CLAUDE.md` into a scratch project's `CLAUDE.md`, start a
fresh session, and run the 6 turns above. Watch every reply begin with the five
principles and pause for `y/n` before writing files.

### Codex (isolated, no shared-state contention)

Codex stores session state in `$CODEX_HOME` (default `~/.codex`). On a shared NFS
home, run the test against an **isolated** `CODEX_HOME` on local disk so it never
touches the real state DB (a known corruption risk when a `codex app-server` is
also running):

```bash
# 1. Seed an isolated home on local /tmp with your auth + config only (no state DB)
CH=$(mktemp -d)/codex-home; mkdir -p "$CH"
cp ~/.codex/auth.json ~/.codex/config.toml "$CH"/

# 2. Put the English block + the 6-turn script into prompt.txt, then:
CODEX_HOME="$CH" codex exec --skip-git-repo-check -s read-only \
  -C "$(mktemp -d)" -o last.txt - < prompt.txt

# 3. Inspect last.txt; delete the isolated home afterwards (it holds a copy of auth.json)
```

The `<law>` / `<every_chat>` XML tags break bash if inlined in a command
substitution, so always pass the prompt via **stdin/file**, never via `"$(...)"`.
