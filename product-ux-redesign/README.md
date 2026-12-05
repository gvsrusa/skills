# Product UX Redesign

Use this skill to rethink how someone completes a task in an existing website or app. For example, if returning from an item clears the user's search, the agent can explore keeping the results visible alongside the item or restoring the search when the user goes back.

## Install

### Install in one project

Run this from the project you want to redesign, then select your coding agent if prompted.

```sh
npx skills add gvsrusa/skills --skill product-ux-redesign
```

### Install across projects

To make Product UX Redesign available across your projects for every coding agent supported by the installer, run this once for your user account.

```sh
npx skills add gvsrusa/skills --skill product-ux-redesign --global --agent '*'
```

Keep the quotes around `'*'` so your shell passes the wildcard to the installer. To choose specific agents, omit `--agent '*'` and select them when prompted.

For a chat-based design review, attach the [skill instructions](SKILL.md) and screenshots of successive steps. For implementation, give the agent access to the codebase and a way to run the app.

## Try it

To have the agent redesign and implement an entire journey in your project, paste this prompt:

> Use the product-ux-redesign skill to redesign this website. Walk through the main task a returning user comes here to complete. Sketch two ways to organize the screens and actions, explain the tradeoffs on desktop and mobile, and implement the stronger option. Preserve existing functionality, use motion to clarify state changes, and show the flow before and after.

You can also split exploration and implementation into separate requests.

**Explore the flow**

> Use Product UX Redesign to review how a shopper compares two items from search results on a phone. Map the current steps, then sketch two ways to compare the items while keeping the search filters. Show where the price, differences, and purchase action would appear in each. Stop after the sketches.

**Implement a direction**

> Implement the side-by-side comparison we selected. Adapt it for narrow screens and preserve the shopper's search when they return to the list. Walk the journey with a keyboard and with reduced motion enabled. Show the before-and-after steps and tell me what you verified.

## What to expect

A review gives you the current journey, specific points of friction, two alternative screen arrangements, and a recommendation with tradeoffs. You can scope it to one flow or ask for a whole-product redesign.

When you request implementation, the agent builds a complete journey first, checks it on desktop and mobile, then applies the direction to the remaining screens in scope. Its report identifies observed changes, checks performed, and any paths it could not verify.

[Agent instructions](SKILL.md) · [All skills](../README.md)
