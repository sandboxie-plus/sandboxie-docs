---
name: sandboxie-docs-author
description: "Create, update, review, audit, or translate Sandboxie documentation in sandboxie-docs. Verify settings, guides, CLI/API references, SBIE messages, and navigation."
---

# Sandboxie Docs Author

## Scope and constraints

Use for `sandboxie-docs`; read applicable repository instructions. Reviews/plans are read-only; export only to the requested destination. Preserve unrelated work. Do not build, commit, push, publish, or synchronize source files without explicit authorization.

Application code, setting metadata, and Qt catalogs belong to the separate [Sandboxie code repository](https://github.com/sandboxie-plus/Sandboxie), not the docs repository.

## Task routing

Load only the references for the task and their applicable sections, not every linked file. Mixed tasks use the union of their routes.

| Task | References |
| --- | --- |
| Standalone/grouped setting creation, technical update, or rewrite | [Baselines], [Source verification], [General conventions], [Setting conventions], [Validation] |
| Architecture, how-to, SBIE message, troubleshooting, CLI/API | [Baselines], [Source verification], [General conventions], [Validation] |
| Translation/sync | [Baselines], [Localization], [General conventions], [Validation] |
| Technical documentation review | [Baselines], [Source verification], [General conventions], [Validation] |
| Navigation/anchor repair | [General conventions], [Validation]; [Localization] if locales are affected |
| Adding/changing relative links or heading fragments, including English-only edits | [General conventions], [Localization], [Validation] |
| Formatting-only edit | [General conventions] and applicable [Validation] sections |

Also load [Setting conventions] for setting reviews/translations and [Localization] for localized text, localized GUI names, or cross-locale fragments. During translation, load [Source verification] only when technical claims, GUI mappings, or implementation-dependent terminology need investigating.

For new pages/full rewrites only, load the relevant starter: [setting](assets/setting-reference.md), [grouped controls](assets/grouped-reference.md), [architecture](assets/architecture-reference.md), [how-to](assets/how-to-guide.md), [SBIE message](assets/sbie-message.md), or [troubleshooting](assets/troubleshooting.md). Follow existing CLI/API references. Starters are optional layouts, not instructions to reshape indexes, forwarding pages, tables, or archives.

## Workflow

1. Select content/behavior targets and evidence locations through [Baselines] when the task needs them; do not silently change the target.
2. Inspect existing pages and relevant evidence before authoring or reviewing. Apply the routed references and preserve focused-edit scope. For rewrites, follow [General conventions]'s content/media reuse rules.
3. Inspect pending changes and run applicable, authorized [Validation] checks. Report missing evidence or unavailable checks rather than inventing proof.

## Mandatory safeguards

- For interface instructions, Classic references and contextual help, apply [General conventions]'s **Manager and offline help coverage** and [Source verification]'s GUI cross-check. A Classic mention alone is not a defect.
- Verify technical claims being established or corrected against the selected implementation, not metadata alone.
- Follow [Localization]'s English-source prerequisite and anchor repair rules when applicable.
- Formatting requirements never justify invented syntax, versions, or behavior.
- Preserve published paths/fragments, translator credits, and deliberate locale differences.

## Reporting

Name content/behavior baselines, evidence locations, changed files (or review findings), and unresolved claims. For localized UI wording, name the upstream catalog commit and editorial/English fallback. State source/Markdown, rendered, external-link, and runtime check limits separately.

For reviews, list actionable findings in severity order with file/section, discrepancy, evidence, and suggested correction. Distinguish confirmed inaccuracies, outdated content, unverified claims, convention violations, and optional editorial improvements; do not present uncertainty or style as a confirmed technical defect. If none, say so and retain validation limitations.

[Baselines]: references/baselines.md
[Source verification]: references/source-verification.md
[General conventions]: references/repository-conventions.md
[Setting conventions]: references/setting-conventions.md
[Localization]: references/localization.md
[Validation]: references/validation.md
