---
name: product-ux-redesign
description: Redesign an existing website or app when its user flows, navigation, screen layouts, visual hierarchy, or motion need structural changes. Use for a whole-product redesign or a specific journey.
---

# Product UX redesign

Work in the existing codebase. You may reorganize navigation, merge or
split screens, move actions, replace layouts, and redesign transitions.
Preserve user capabilities, stored data, permissions, and the meaning
of consequential actions.

## 1. Understand how the product works today

Inventory the routes, shared layouts, entry points, and user roles.
Walk the main journeys in the running product when available. For each,
record the user's goal, the steps they take, and how they know they
have finished.

Identify friction with concrete evidence. For example, “Returning
from an item clears the search and forces the user to find it again.”
Label assumptions and use existing research when available.

## 2. Explore different ways to organize the experience

Choose a journey central to the product. Sketch two substantially
different ways to complete it, using real labels and content. Show the
screen sequence and rough placement of information and actions.

Compare what users must remember, when they have enough information
to act, and what each option feels like on a phone. Select one and
explain the tradeoff. Map existing capabilities to their destinations
in the proposed structure, including less common and role-specific tasks.

## 3. Give the screens a visual direction

For each key screen, identify what the user should notice first,
what they need to read together, and where they will be ready to act.
Use typography, alignment, whitespace, density, and grouping to create
that reading order. Compose the narrow-screen version around the same task.

Give each animation a purpose. When a row expands, for example, keep
its heading anchored so the relationship between the row and its new
details stays visible. Define the trigger, end state, and reduced-motion
behavior. Keep controls responsive during transitions.

## 4. Implement across the product

When implementation is requested, build one complete journey using
real data and actions. Inspect it at desktop and phone widths, refine
it, then apply the direction throughout the requested routes. Reuse
working business logic and accessible controls. Handle relevant empty,
loading, error, success, and permission states.

## 5. Verify the redesign

Repeat the original tasks. Check keyboard and focus order, reduced
motion, direct links, browser Back, refresh, and recovery from errors.
Run the project's relevant checks.

Show one concrete before-and-after journey, explain the main layout
decisions, and report any paths you could not verify. Distinguish
measured changes from improvements that still need user testing.