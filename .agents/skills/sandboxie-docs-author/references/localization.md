# Localization

Use for translation/synchronization, localized GUI names, and cross-locale links. Paths refer to the docs checkout unless a Sandboxie source path is named.

## English source prerequisite

Localized pages may be created; they must have corresponding substantive English originals. Check the actual canonical source, not another translation or a generated fallback. For example, `docs/ja/Content/BorderLabelFont.md` requires `docs/Content/BorderLabelFont.md`; use the same source-relative path and filename.

If the English page or the technical content being localized is missing, create or complete the verified English original first when that authoring is within the requested scope, then localize it. Otherwise, reject the affected localization step and report the missing English source and what needs to be authored. Reviews and export-only requests remain read-only. Do not create an English stub merely to satisfy this prerequisite, or delete an existing localized page because its original is missing. Preserve deliberate locale-specific notes; this is a source requirement, not a demand for byte-identical translations.

## Locale text and anchors

For localized work, identify the locale and English source page. Follow `tools/README.md` and the translation contribution guide linked from the docs `README.md`. Preserve credits and deliberate differences. Keep keys, paths, commands, product/API names, substitution tokens, and executable example syntax intact. For UI wording, use the catalog rules below; the content baseline remains selected through [Baselines](baselines.md).

Leave untranslated headings alone unless translating them is in scope. Keep published fragments, including inherited English ones, when translating or syncing pages. Preserve translated headings' existing generated IDs as well. Don't create stub locale pages merely to fix navigation: site preparation supplies English fallbacks for missing Simplified Chinese pages.

## GUI translation catalogs

Local Qt `.ts` files can lag behind upstream even when the documentation has been updated. For SandMan labels, read the relevant `SandboxiePlus/SandMan/sandman_<locale>.ts` from the current state of the [Sandboxie code repository](baselines.md#repository-roots), or use a local copy verified against that current upstream file. Default to read-only upstream inspection; synchronizing local TS files is not required to author docs and must not overwrite dirty translations. Only sync the requested files when that source-file change is authorized.

Use current upstream translations even when documenting a released feature: localization may arrive after the release, so its tag is not the default catalog source. Resolve the current upstream branch to a commit and record that commit, locale, and catalog path as provenance, not as a requirement that translations already existed in the release. Still verify behavior, feature availability, and navigation against the documented implementation; newer translations do not prove support in an older release. Match the edition, Qt context, and source text, plus disambiguation or plural forms when present; identical English text in another context is not evidence for this control.

Use a nonempty, finished, active translation when available. Missing, empty, `unfinished`, `obsolete`, or `vanished` entries do not establish a current localized label. For these entries, either keep the English text as a placeholder or write a natural localized description using established terminology from related translations and existing locale docs. Prefer terminology-consistent wording when the meaning is clear; otherwise keep English. Do not present an editorial translation as a confirmed exact application label or predict the eventual TS wording. Add the English source alongside it when that helps users identify the control. This permits useful localized docs without waiting for a TS update; later wording differences may still need reconciliation.

Check path segments individually. If upstream is inaccessible and local freshness is unverified, report that limitation instead of claiming the translation is absent upstream. Catalog inspection verifies source wording, not the installed binary's translation resources or runtime language selection.

## Cross-locale fragment repairs

For each affected `Page.md#fragment` link, resolve the actual target in each affected locale, including links copied from English fallback pages. A fallback source can link to an existing localized target whose headings differ from the English target. Checking only the English source and target misses that failure.

| Localized target state | Repair during authorized documentation edits |
| --- | --- |
| The matching section already exposes the fragment | Keep the link and anchor. |
| The page title needs a fragment | Follow [page titles and anchors](repository-conventions.md#page-titles-and-anchors). Keep the localized H1 first and place additional aliases after it. |
| A matching subsection (H2 or deeper) exists but the fragment is absent | Add an explicit alias such as `<div id="sandman-interface"></div>` immediately before that heading. Retain its existing generated ID; do not replace it with a different explicit heading ID. |
| The matching section is missing or stale | Translate or sync the relevant section from the selected English original, then add the alias at that section. Never attach the fragment to unrelated text just to pass a checker. |
| The localized source file is absent | Check the English source prerequisite first. With a substantive English original, add the localized file when needed for the requested documentation work, preserving its English filename, relative links, examples, and inherited English fragments. Update affected locale indexes. Do not treat an English fallback as proof that its links resolve. |

Limit synchronization to affected files and sections; preserve translator credits, deliberate locale differences, and unrelated edits. Do not overwrite a translation with an English copy or remove `#fragment` to hide a missing localized target. If a repair is outside the authorized scope or cannot be completed, report the gap. Use a clearly labeled link to the corresponding English section only when appropriate to the request, not as a silent substitute for the requested locale.

As a historical example, `BorderLabelFont.md` and `BorderLabelPosition.md` linked to `BorderColor.md#sandman-interface`, but localized targets lacked that fragment. The repair added an alias at the matching Japanese heading, translated the missing Chinese interface section before adding its alias, and supplied missing localized font/position pages while preserving inherited English heading aliases. This is a completed repair pattern, not a list of outstanding edits; inspect the current files before deciding whether any repair is needed.
