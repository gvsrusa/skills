# Agent Skills

A collection of reusable workflows for AI agents. Each entry links to a usage guide with examples and to the instructions your agent follows.

## Skill catalog

| Skill | When to use it | What the agent does |
| --- | --- | --- |
| [Product UX Redesign](skills/product-ux-redesign/README.md) · [Agent instructions](skills/product-ux-redesign/SKILL.md) | An existing website or app makes a task difficult to complete, or its screens need a different layout, navigation structure, or motion. | Maps the current journey and identifies friction, sketches two ways to reorganize it, and explains the tradeoffs on desktop and mobile. When asked to implement, the agent builds the chosen flow, checks keyboard navigation, reduced motion, direct links, and error recovery, and reports what changed. |

## Install

From your project directory, run the skills installer and select the skill and coding agent you want when prompted.

```sh
npx skills add gvsrusa/skills
```

To install a specific skill directly, pass its folder name with `--skill`. For example:

```sh
npx skills add gvsrusa/skills --skill product-ux-redesign
```

For requirements and supported coding agents, see the [skills CLI documentation](https://github.com/vercel-labs/skills#install-a-skill).

## Use a skill

Mention the skill by name, describe the task, and specify the result you want. For example:

> Use Product UX Redesign to walk through checkout on mobile. Sketch two ways to arrange the order summary and payment form, and explain what the shopper can see before they commit to paying.

If your assistant accepts files or text instructions, you can also open the agent instructions from the catalog and attach or paste the `SKILL.md` contents. For a design review, include screenshots of the flow. For implementation, give the agent access to the project.

## Add a skill

Include the agent instructions, a usage guide, and a catalog entry together. Follow the [skill contribution checklist](AGENTS.md).
