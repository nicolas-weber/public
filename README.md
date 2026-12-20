<!-- Created: 2026-12-20 15:52 · Last changed: 2026-12-20 15:52 -->

<p align="center">
  <img src="assets/banner.svg" alt="public: working notes, tools and skills, shared in the open" width="100%">
</p>

This repository collects things from my own work that others may find useful. Everything here is free to copy, change and build on.

## What is here

| Path | What it holds |
|---|---|
| [`skills/`](skills/) | Skills for Claude: reusable instructions for recurring work. The first set holds ten skills for screening early-stage deals and analysing companies. |
| [`hello-world.md`](hello-world.md) | The first file in this repository. |

## Skills in one minute

A skill is a folder with one file named `SKILL.md`. Claude reads the short description at its top and loads the skill when a task matches it. To use the skills from this repository in Claude Code:

```sh
git clone https://github.com/nicolas-weber/public.git
rsync -a --exclude README.md public/skills/ ~/.claude/skills/
```

Then start a new session, attach a pitch deck and say "analyze this deal". What each skill does, how they work together and what to adapt is described in [skills/README.md](skills/README.md).

## How this repository is organised

- One top-level folder per kind of content, each with a README that lists what is inside.
- Plain Markdown and text files, readable without any tool.
- No private or client data. Examples are generic.

## Licence

[MIT](LICENSE). Use it, change it, share it.
