# Cauldron Skills

**Find the ingredients. Compare the recipes. Decide what to build.**

Cauldron is an agent skill you can [install today](#install). Give it a problem or a domain and it will research existing software, explain what you can reuse or learn from, and compare different things you could build.

**Cauldron App is coming soon.** [Preview the full app, interface screenshots, and artwork](APP.md).

## What the skill returns today

- **Ingredients:** relevant repositories pinned to a version, plus commercial workflows and the evidence behind them.
- **Recipes:** different ways to solve the problem, with what you can reuse, what you'd only learn from, and what you'd need to build.
- **A recommendation you can test:** the smallest check that could confirm or rule out the proposed connection.

## Install

From your project root, clone the repository into the agent's project skill directory.

```sh
# Codex
git clone https://github.com/aiuci/cauldron-skills.git .agents/skills/cauldron

# Claude Code
git clone https://github.com/aiuci/cauldron-skills.git .claude/skills/cauldron
```

In Codex, invoke `$cauldron`. In Claude Code, invoke `/cauldron`.

> Explore options for a searchable interview archive. Compare an existing app with a modular build. Show exactly what we can reuse, what we'd only learn from, and one test that would change the recommendation. Don't implement yet.

[Read the skill](SKILL.md) · [Composition guide](references/composition-guide.md) · [REA evidence guide](references/rea-mapping.md)

The skill can work from public documentation, source code, and studies you supply. REA is optional for runtime inspection; this repo does not install its engine or the optional Interview and Reflect companion skills. Cauldron does not authorize purchases, bypassing access controls, or implementation.
