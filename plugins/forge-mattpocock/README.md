# forge-mattpocock

Engineering & productivity skills curated from [mattpocock/skills](https://github.com/mattpocock/skills) — an alternative skill framework to test alongside (or instead of) `forge-superpowers`.

## Attribution

Original author: **Matt Pocock** ([@mattpocock](https://github.com/mattpocock))

Upstream: <https://github.com/mattpocock/skills> (MIT) — pinned at commit `84fdeffd12` on `main` (2026-08-06).

This bundle keeps all upstream content under the upstream MIT license. See `.claude-plugin/customizations.json` for every change applied on top of the original.

## Skills

| Skill | Origin | Adaptation |
|-------|--------|------------|
| `grill-me` | `skills/productivity/grill-me/` | dev-forge fork — upstream gutted it to a `/grilling` pointer; full text retained |
| `grill-with-docs` | `skills/engineering/grill-with-docs/` | dev-forge fork (upstream now a stub); rewired to forge-keeper docs (`CLAUDE.md`, `.claude/rules/`, `docs/glossary.md`, `docs/adr/`, `docs/exemplars.md`) |
| `to-prd` | `skills/engineering/to-spec/` | no issue tracker — outputs a wave-organized plan to `docs/plans/` |
| `tdd` | `skills/engineering/tdd/` | tautological-test anti-pattern + seams framing ported; companion files kept (upstream moved them to `codebase-design`) |
| `diagnose` | `skills/engineering/diagnosing-bugs/` | name kept; Redact / tight-loop / minimise content ported; glossary line stays keeper-flavoured |
| `improve-codebase-architecture` | `skills/engineering/improve-codebase-architecture/` | domain-glossary refs re-pointed at `docs/glossary.md` and `GLOSSARY-FORMAT.md` |

The deliberately excluded skills (and why) are documented in `.claude-plugin/customizations.json`. Headlines: `triage` and `to-issues` are issue-tracker workflows we don't need; `write-a-skill` overlaps with the `claude-plugins-official:skill-creator` we already use; `git-guardrails-claude-code` overlaps with `forge-security` and `forge-hookify`; `setup-pre-commit` is JS-only.

## When to use

- You want a **lighter, more focused** skills set than `forge-superpowers`.
- You prefer Pocock's framing for **diagnose** (build a feedback loop first) and **TDD** (vertical slices, not horizontal).
- You want a **stress-test interview** that updates documentation inline (`grill-with-docs`).
- You want a **PRD-style plan** synthesized from the current conversation, organized by waves you can dispatch in parallel (`to-prd`).
- You want a disciplined **architecture-improvement** flow that finds shallow modules and proposes deepening refactors (`improve-codebase-architecture`).

## Coexistence with forge-superpowers

Both can be installed at the same time. There is no naming collision — Pocock's skills are `grill-me`, `grill-with-docs`, `to-prd`, `tdd`, `diagnose`, `improve-codebase-architecture`; superpowers' are `test-driven-development`, `systematic-debugging`, `writing-plans`, etc. Claude will trigger whichever skill description matches better. If you want only one framework active in a session, use `forge-profiles` to scope the active set.

## Independence

This plugin does not require any other dev-forge plugin. It pairs naturally with:

- **forge-keeper** — `grill-with-docs` writes into the same docs structure forge-keeper maintains.
- **forge-commit** — pairs well for committing after each completed `tdd` cycle.
- **forge-deep-review** — run after a `tdd` cycle.

## License

MIT (matching the upstream `mattpocock/skills` license).
