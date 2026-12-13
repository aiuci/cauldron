# Cauldron

**Find the ingredients. Compare the recipes. Decide what to build.**

Cauldron is an agent skill you can [install today](#install). Give it a problem or a domain and it will research existing software, explain what you can reuse or learn from, and compare different things you could build.

## What the full app will be

The full Cauldron app is a **visual synthesis workbench**. On the left is a garden of open-source tools you can inspect and, where the license allows, reuse. On the right are paid products whose features you can study. In the middle, you and the agent are the wizards: you choose the problem, the agent works through possible combinations, and you can trace what went into each one before deciding what to build.

**The screenshots below show the full-app direction. This repository installs the research and synthesis skill, not the desktop interface.**

| Part | What it's for |
| --- | --- |
| **The Wild** | Find open-source repositories and inspect the capabilities you might reuse. |
| **The Apothecary** | Study how paid products solve the same problems and separate observed behavior from vendor claims. |
| **Ingredients** | Break the sources down into specific capabilities, workflows, and reusable pieces. |
| **Connections** | Trace how those pieces could work together, where the evidence comes from, and where you'd need to build something new. |
| **Compare** | Weigh different recipes against the same goal and see the tradeoffs before choosing. |
| **Grimoire** | Keep useful findings and recipes you want to return to. |
| **Explorations** | Follow a question across different directions without committing to a product up front. |

### 1. Map: see where the research leads

The map connects candidate applications to proposed combinations. The screenshots use sports as one example of a domain you can explore.

![Cauldron map linking candidate applications to proposed combinations](assets/connection-map.png)

### 2. Apps: see what each direction would do

The Apps view breaks each candidate down into features. The synthesis panel explains which directions the evidence supports and what would be worth testing next.

![Cauldron Apps view showing feature lists and the synthesis panel](assets/application-candidates.png)

### 3. Combinations: see what goes into a recipe

The Combinations view shows which features contribute to a new proposal and which ideas can stand alone.

![Cauldron Combinations view showing how features combine into proposed products](assets/proposed-combinations.png)

## Cauldron artwork

The garden, the apothecary, and the people working out what they can make together. These are brand illustrations.

![Two collaborators connect botanical and gold specimens at the Cauldron workbench](assets/cauldron-hero.png)

![Cauldron campaign illustration showing the synthesis workbench](assets/campaign-workbench.png)

![A collaborative Cauldron workbench surrounded by botanicals and glassware](assets/collaborative-workbench.png)

![Cauldron synthesis workbench with violet light and botanical ingredients](assets/synthesis-workbench.png)

## What the skill returns today

- **Ingredients:** relevant repositories pinned to a version, plus commercial workflows and the evidence behind them.
- **Recipes:** different ways to solve the problem, with what you can reuse, what you'd only learn from, and what you'd need to build.
- **A recommendation you can test:** the smallest check that could confirm or rule out the proposed connection.

## Install

From your project root, clone the repository into the agent's project skill directory.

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
