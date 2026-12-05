# Adding or updating a skill

Apply these conventions to every skill in this repository. Include the agent instructions, the reader's guide, and the catalog entry in the same change.

## Agent instructions

Create a folder for each skill directly at the repository root and place its instructions in `<skill-name>/SKILL.md`. Use a lowercase, hyphen-separated folder name and the same value for `name` in the YAML front matter. Give the skill a `description` that says what it does and when to use it. In the body, tell the agent what inputs it needs, how to do the work, and what a complete result looks like. Write the workflow so people can use it with different agents. Identify any tools or capabilities the workflow actually requires.

## Reader's guide

Add `README.md` beside each `SKILL.md`. Write it for someone deciding whether to use the skill. Include:

- The problem it solves, when to use it, and what the user should provide.
- Copyable project and global install commands using the actual skill name. Start with `npx skills add gvsrusa/skills --skill <skill-name>` and add `--global --agent '*'` for a user-wide install across supported agents.
- At least one realistic example prompt and the result the user can expect from it.
- Relative links to `SKILL.md` and back to `../README.md`.

See the [Product UX Redesign guide](product-ux-redesign/README.md) for a worked example.

## Repository catalog

Keep the [main README](README.md) useful across all skills. Add one row per skill to its catalog. Link the display name to the per-skill README, add a separate link to the agent instructions, and explain when to use the skill and what the agent delivers. Keep detailed examples in the skill's own guide.

Before finishing, compare the catalog with the skill folders at the repository root. Check that every skill has both files, the install command uses its declared name, and the documentation links resolve. When renaming or removing a skill, update its catalog row and affected links in the same change.
