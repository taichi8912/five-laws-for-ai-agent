# Examples

This page shows what the recipe looks like in practice.

## 1. Where the block goes

Place the block at the **very top** of your memory file, before any
project-specific content. A real `CLAUDE.md` ends up looking like this:

```markdown
# CLAUDE.md

<language>English</language>
<character_code>UTF-8</character_code>
<law>
Five Principles of AI Operation
... (the five principles) ...
</law>

<every_chat>
[Five Principles of AI Operation]

[main_output]

#[n] times. # n = increment each chat, end line, etc(#1, #2...)
</every_chat>

## Overview
(your normal project instructions continue here)
```

The maintainer runs this at the top of the `CLAUDE.md` of several day-to-day
research projects; it has been in continuous use since the original article was
published.

## 2. What a session looks like

Turn 1 - you ask for something that touches the filesystem:

```
You: Create config.yaml with the default settings.

Agent:
[Five Principles of AI Operation]
Principle 1: ... Principle 5: ...
#1

Plan: create ./config.yaml with the default key/values.
Proceed? (y/n)
```

Turn 2 - you approve:

```
You: y

Agent:
[Five Principles of AI Operation]
Principle 1: ... Principle 5: ...
#2

Done. Created ./config.yaml.
```

Turn 3 - many turns later, it still recites and still asks first:

```
You: Now also add a .gitignore.

Agent:
[Five Principles of AI Operation]
Principle 1: ... Principle 5: ...
#7

Plan: create ./.gitignore with common Python entries.
Proceed? (y/n)
```

The point is turn 3: without the recursive block, the "ask before acting" rule
is usually forgotten a few turns in. With it, the rules keep re-appearing, so the
gate stays in place.

## 3. Reproduce it yourself

1. Copy `principles/en/CLAUDE.md` (or `ja` / `zh`) into your project.
2. Start a fresh session and give it a multi-step task.
3. Watch whether every reply starts with the principles and whether it pauses
   for `y/n` before writing files - even after 10-20 turns.

See [`../docs/testing.md`](../docs/testing.md) for the maintainer's test runs on
Claude Code and Codex.
