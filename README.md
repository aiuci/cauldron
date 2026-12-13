# Cauldron

![Two collaborators combine botanical specimens at the Cauldron workbench](assets/cauldron-hero.png)

**Find the ingredients. Compare the recipes. Decide what to build.**

Cauldron is an agent skill for turning software research into product options. The garden is open-source code you can inspect and may be able to reuse. The apothecary is paid software you can learn from. The agent is the wizard at the workbench, combining those ingredients into different ways to solve the same problem.

## What comes back

- **An ingredient list:** relevant repositories pinned to a version, along with commercial workflows and what was actually observed.
- **Competing recipes:** what each option borrows, what it can reuse, and what you still have to build.
- **A recommendation you can test:** the smallest check that could prove a proposed connection works or rule it out.

For example, ask about a searchable archive for recorded interviews. One recipe starts with an existing archive tool. Another combines transcription, full-text search, and a small review interface. Cauldron compares who owns the data, how corrections propagate, and whether you can reopen a transcript at the original timestamp. It does not call a commercially advertised feature proven or treat inspection as permission to copy code.

## What it looks like

These three screenshots show one sports-domain exploration: a map of candidate applications, the features inside them, and the combinations Cauldron proposed. They illustrate the research method; the skill does not install this interface and isn't specific to sports.

[Connection map](assets/connection-map.png) · [Application candidates](assets/application-candidates.png) · [Proposed combinations](assets/proposed-combinations.png)

![A Cauldron map linking candidate applications to proposed combinations](assets/connection-map.png)

[See the supplied brand artwork and screenshots](GALLERY.md).

## Install

From your project root, clone the repository into the agent's project skill directory. While this repository is private, GitHub access is required.

```sh
# Codex
git clone https://github.com/aiuci/cauldron.git .agents/skills/cauldron

# Claude Code
git clone https://github.com/aiuci/cauldron.git .claude/skills/cauldron
```

In Codex, invoke `$cauldron`. In Claude Code, invoke `/cauldron`.

> Explore options for a searchable interview archive. Compare an existing app with a modular build. Show exactly what we can reuse, what we'd only learn from, and one test that would change the recommendation. Don't implement yet.

[Read the skill](SKILL.md) · [Composition guide](references/composition-guide.md) · [REA evidence guide](references/rea-mapping.md)

The skill can work from public documentation, source code, and studies you supply. REA is optional for runtime inspection; this repo does not install its engine or the optional Interview and Reflect companion skills. Cauldron does not authorize purchases, bypassing access controls, or implementation.
