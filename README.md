# Agent Skills

A collection of reusable workflows for AI agents. Each entry links to a usage guide with examples and to the instructions your agent follows.

## Skill catalog

| Skill | When to use it | What the agent does |
| --- | --- | --- |
| [Product UX Redesign](product-ux-redesign/README.md) · [Agent instructions](product-ux-redesign/SKILL.md) | An existing website or app makes a task difficult to complete, or its screens need a different layout, navigation structure, or motion. | Maps the current journey and identifies friction, sketches two ways to reorganize it, and explains the tradeoffs on desktop and mobile. When asked to implement, the agent builds the chosen flow, checks keyboard navigation, reduced motion, direct links, and error recovery, and reports what changed. |

## Install

### Install in one project

From your project directory, run the skills installer and select the skill and coding agent you want when prompted.

```sh
npx skills add gvsrusa/skills
```

To install a specific skill directly, pass its folder name with `--skill`. For example:

```sh
npx skills add gvsrusa/skills --skill product-ux-redesign
```

### Install across projects

To make Product UX Redesign available across your projects for every coding agent supported by the installer, run this once for your user account.

```sh
npx skills add gvsrusa/skills --skill product-ux-redesign --global --agent '*'
```

Keep the quotes around `'*'` so your shell passes the wildcard to the installer. To choose specific agents, omit `--agent '*'` and select them when prompted.

For requirements and supported coding agents, see the [skills CLI documentation](https://github.com/vercel-labs/skills#install-a-skill).

## Use a skill

Mention the skill by name, describe the task, and specify the result you want. For example:

> Use the product-ux-redesign skill to redesign this website. Walk through the main task a returning user comes here to complete. Sketch two ways to organize the screens and actions, explain the tradeoffs on desktop and mobile, and implement the stronger option. Preserve existing functionality, use motion to clarify state changes, and show the flow before and after.

If your assistant accepts files or text instructions, you can also open the agent instructions from the catalog and attach or paste the `SKILL.md` contents. For a design review, include screenshots of the flow. For implementation, give the agent access to the project.

## Add a skill

Include the agent instructions, a usage guide, and a catalog entry together. Follow the [skill contribution checklist](AGENTS.md).
