# Knowledge check 0.19.3

Version: 0.19.3
Since: v0.19.2

## Changelog entries

- `ddd-web link-skills` (and the Composer twin `ddd-link-skills` of `mgamadeus/ddd`) linked a skill from a nested,
  older copy of a package (a second npm or Composer root below the repository) because the copies were ordered by
  path. The copy whose install folder lies closest to the repository root (the app's own install) now wins, at the
  same depth the higher version; the skipped copy is printed as a `copy` note (not a problem, `--check` passes).
  — README › "Vendor skill links — behaviour" (Discovery, point 2: the copy rule and the `copy` note), updated in the
  same commit; the section "Agent skills (`link-skills`)" describes usage only and needed no change

## New symbols

None: no public symbol is new since v0.19.2 (`isPreferredCopyOverOther` and `compareVersions` in
`src/codegen/link-skills.ts` are internal helpers, not exported).

## Knowledge pass (a fresh session, not the one that built the change)

- Checked by: a fresh session that did not build the change; read `git show HEAD` and the README sections.
- Skills new or updated, their `description` triggers: none; the skill `ddd-web-specialist` does not describe the
  order of duplicate package copies.
- References and READMEs updated: README › "Vendor skill links — behaviour" (the same package installed twice, two
  Composer or npm roots: the copy closest to the root, then the higher version; the skipped copy is a `copy` note).
- Stale knowledge removed (renamed or removed symbols, contradictions, packages that link here): none found; the
  Composer twin (`mgamadeus/ddd`) README carries the same rule.
- Trigger questions (1–2 per feature, a fresh session picks the right skill):
  1. "`ddd-web link-skills` linked a skill from an older copy of a package under a nested `node_modules`; which copy
     wins and what is the `copy` line?" → README › "Vendor skill links — behaviour"; answer: the copy closest to the
     repository root, then the higher version; the skipped copy is a note, `--check` passes.

## Open points

None.
