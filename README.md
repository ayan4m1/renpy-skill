# renpy-skill

An agent skill that gives AI coding agents expert knowledge of the
[Ren'Py](https://www.renpy.org/) visual novel engine.

## What are agent skills?

Agent skills are packaged folders of instructions and reference material that
an AI coding agent can load on demand. Each skill has a `SKILL.md` file whose
description tells the agent when the skill is relevant. When a task matches,
the agent reads the skill's instructions and pulls in its bundled references
as needed, so it gets specialized know-how without that context being loaded
all the time.

## What this skill does

This skill helps an agent write, debug, and ship Ren'Py games: `.rpy` scripts,
dialogue and characters, menus and branching, images and sprites, transforms
and ATL, transitions, screen language and GUI customization, audio,
save/load/rollback, translation, Python inside Ren'Py, testing, and building
for PC, Android, iOS, and web.

It bundles a Markdown mirror of the official Ren'Py documentation in
`references/docs/` and instructs the agent to ground its answers in those docs
rather than relying on possibly outdated memory of the engine's APIs.

## Installation

```sh
npx skills add ayan4m1/renpy-skill
```

Once installed, the skill activates automatically whenever you work on a Ren'Py
project or mention Ren'Py, `.rpy` files, screens, ATL, and so on.

## More information

See [SKILL.md](SKILL.md) for the full instructions the agent follows, including
how it uses the bundled docs and a topic map of the reference pages.
