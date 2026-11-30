# Baselines and evidence locations

Choose **what content or behavior is being documented** before choosing **where
to inspect evidence**. A local checkout and an upstream URL are source locations,
not interchangeable version targets.

## Repository roots

The selected `sandboxie-docs` checkout is the documentation root. Application
code, setting metadata, and Qt catalogs live in the separate
[Sandboxie repository](https://github.com/sandboxie-plus/Sandboxie), whose source
root contains `Sandboxie/` and `SandboxiePlus/`.

Resolve a user-provided or already-known local source root independently; do not
assume it is inside or beside the docs checkout. If matching local source is
unavailable, inspect upstream at the selected baseline instead of silently cloning
or synchronizing another checkout. Current-upstream TS terminology remains the
separate exception described below.

## Select the baseline

1. Follow an explicit user target: a release, commit, patch, or local change set.
   An explicitly selected English source revision also takes priority. A checkout
   is a content or behavior target only when the task identifies it as such;
   merely supplying it as an evidence location does not override the baseline.
   "Use my local Sandboxie checkout to verify this setting." selects an evidence
   location. "Document the behavior in my local Sandboxie checkout." selects a
   behavior baseline.
2. Otherwise, use the clear task and page context:
   - **Translation or synchronization:** use the corresponding English originals
     in the selected docs checkout, including relevant intended pending English
     edits. "Localize setting X" and "sync localized files with English" select
     those originals as the content baseline; cloning or forking does not imply
     an update to newer English content or a different behavior version.
   - **Local or upcoming changes:** use the selected implementation or patch and
     distinguish development/local-only behavior from released support.
   - **Historical documentation:** use the release or revision actually targeted
     by the page. A first-introduced version mentioned on an otherwise current
     page does not make the whole page historical.
3. Only when neither an explicit target nor task/page context selects a baseline,
   use the relevant current released implementation for ordinary shipped-behavior
   documentation. Do not substitute local `HEAD` or upstream `master` merely
   because it is available; either may differ from what has shipped.
4. If consequential ambiguity remains, ask one focused question rather than
   silently changing the target.

Distinguish released, development, local-only, and build-disabled behavior; do not
describe development-only or build-disabled code as a shipped feature.

Translation-only work does not authorize changing the English page's technical
baseline. Preserve its release/development/local-only qualifications and report
suspected source inaccuracies separately. Do not silently fetch newer English
content or rewrite its technical claims as part of localization. The English
original is the translation source, not independent proof that its runtime claims
are correct.

## Select where to inspect evidence

1. Prefer available local source matching the selected baseline. Identify the
   checked-out commit and relevant working-tree changes separately: `HEAD` does
   not include uncommitted edits. Use existing history for a historical target
   without changing checkout.
2. If local evidence is missing, stale, or does not match the selected target,
   read upstream source or release records for that same target. Do not silently
   move to current development behavior while obtaining evidence.
3. If required source or history is inaccessible, report the gap rather than
   guessing. Do not switch branches, reset, or overwrite local work to obtain
   a baseline. Access to evidence does not authorize synchronization or publishing.

Record the selected content/behavior baselines and where evidence was read.
**UI terminology is separate:** use current upstream catalogs following
[Localization](localization.md#gui-translation-catalogs), even when the content baseline is an older English page or
release. Record the checked catalog commit as provenance; it does not change
the documented feature's availability or technical baseline.
