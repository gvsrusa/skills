# Product UX Redesign

Use this skill to rethink how someone completes a task in an existing website or app. For example, if returning from an item clears the user's search, the agent can explore keeping the results visible alongside the item or restoring the search when the user goes back.

## Install

Run this from the project you want to redesign, then select your coding agent if prompted.

```sh
npx skills add gvsrusa/skills --skill product-ux-redesign
```

For a chat-based design review, attach the [skill instructions](SKILL.md) and screenshots of successive steps. For implementation, give the agent access to the codebase and a way to run the app.

## Try it

Name the user, their task, and how far you want the agent to take the work. Here are two prompts for the same journey.

**Explore the flow**

> Use Product UX Redesign to review how a shopper compares two items from search results on a phone. Map the current steps, then sketch two ways to compare the items while keeping the search filters. Show where the price, differences, and purchase action would appear in each. Stop after the sketches.

**Implement a direction**

> Implement the side-by-side comparison we selected. Adapt it for narrow screens and preserve the shopper's search when they return to the list. Walk the journey with a keyboard and with reduced motion enabled. Show the before-and-after steps and tell me what you verified.

## What to expect

A review gives you the current journey, specific points of friction, two alternative screen arrangements, and a recommendation with tradeoffs. You can scope it to one flow or ask for a whole-product redesign.

When you request implementation, the agent builds a complete journey first, checks it on desktop and mobile, then applies the direction to the remaining screens in scope. Its report identifies observed changes, checks performed, and any paths it could not verify.

[Agent instructions](SKILL.md) · [All skills](../../README.md)
