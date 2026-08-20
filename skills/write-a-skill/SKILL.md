---
name: Write a skill
description: Use this when you need to create or rewrite a SKILL.md that an agent will follow. Keep it short, triggered, and testable.
---

# Write a skill

A skill is a SKILL.md with YAML frontmatter and a short body. Agents load it when the description matches the task.

## Frontmatter

name: Short title
description: Use this when <the trigger>. Do not use it for <the near-miss>.

The description is the only thing the agent sees when deciding. Write the trigger, not a slogan.

## Body

1. One paragraph: what done looks like.
2. Numbered steps the agent can run without asking.
3. A do-not list for the two or three ways this skill gets misused.
4. Nothing else.

## Checks

- A stranger could follow it without the chat that produced it.
- It names files, commands, or outputs.
- It is under 80 lines.
