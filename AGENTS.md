# hatch-lab: rules for agents

Hatch Lab is 15 skills that help Claude act as a product strategy guide. It is Markdown only: there is no app to
build and no test suite. `CONTRIBUTING.md` has the full detail. This file holds the rules.

## Where things are

- `skills/<name>/SKILL.md`: one skill per folder
- `SKILLS_CATALOG.md`: what each skill does
- `SKILLS_DEPENDENCY_MAP.md`: how the skills connect and which comes next
- `.archive/`: old plans. Do not edit them or treat them as current.

## Rules for skills

- Every `SKILL.md` starts with frontmatter that has a `name` and a `description`. The `name` is lowercase, uses
  hyphens and matches the folder name exactly.
- Write descriptions of 50 to 200 characters. Some older ones are slightly longer.
- New skills follow the structure in `CONTRIBUTING.md`. Most older skills do not have every section it lists. Do not
  restructure them unless asked.
- When you add, rename or remove a skill, update `README.md` (including the skill count), `SKILLS_CATALOG.md`,
  `SKILLS_DEPENDENCY_MAP.md` and any other skill that mentions it.
- Never invent market figures, sources or customer quotes. Mark made-up examples as examples.

## Before you commit

- Use pnpm, not npm. The version is pinned in `package.json`, which also sets the lowest Node version.
- Run `pnpm install --frozen-lockfile` once, then `pnpm lint` and `pnpm format:check`. Both must pass. No CI runs
  them for you.
- Stage the files you changed by name. Do not use `git add -A`.
- Commit, push, open a pull request or merge only when the owner asks.
