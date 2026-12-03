# lead-executor-method

A Claude Code skill: a working method for building real software with AI agents for an owner who does not program.

- One **lead** session plans, designs, writes narrow briefs and accepts work by re-running it.
- Cheaper **executor** agents write code against tests written first, one brief each, in their own worktree.
- Fresh **checker** agents review each brief before code (elephant / goldfish) and each data-safety diff before merge.
- The owner gets short, honest, plain-language pages: what was proven, what was not checked, and the decisions that are his.
- Every known gap gets a task the day it is found, and a program counts the gaps without one. We learned this the hard way: gaps
  parked under "later" piled up under new code.

Distilled from several weeks of building a large business application this way. Every rule in it exists because its absence once
cost time or money.

## Install

Copy the `lead-executor-method` folder into `~/.claude/skills/` (all projects) or `<project>/.claude/skills/` (one project).
Claude Code picks it up by its description; you can also call it by name.

Pair it with two agent definitions of your own (`.claude/agents/`): an executor (writes code, all tools) and a read-only checker,
ideally on a different model from the lead so blind spots are not shared.

## Credits

Ideas adapted (no text copied) from [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) (Apache-2.0)
and [obra/superpowers](https://github.com/obra/superpowers) (MIT).

## License

MIT — see `LICENSE`.
