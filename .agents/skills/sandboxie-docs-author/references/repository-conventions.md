# Repository conventions

Read applicable sections for formatting, citations, navigation, and page structure.
Paths below are relative to the docs checkout root, not this skill directory.

## Page structure

Search `docs/Content` and `docs/PlusContent`, including grouped references, before
creating a page. Preserve existing structure for focused edits. For new pages or
full rewrites, choose a starter by the reader's question and omit unused sections,
comments, and placeholders. Do not reshape indexes, forwarding pages, comparison
tables, or archives to fit a starter, or expand stubs out of scope.

Before a full rewrite, review the existing page for useful explanations, examples,
warnings, supporting evidence, and custom images, screenshots, or diagrams.
Reuse or adapt accurate, relevant material where it fits the new document; a new
layout is not a reason to discard it. Preserve applicable citations, footnotes,
and attribution when reusing or adapting content; keep them attached to the claims
they support. Check that retained images still match the documented behavior/UI
and keep image references working. Do not delete underlying media assets merely
because the page is being rewritten. Do not carry forward inaccurate or obsolete
material just to preserve it; explain significant omissions or replacements when
reuse is unsuitable.

Content examples, not mandatory layouts: `docs/Content/AlertBeforeStart.md`
(settings), `docs/Content/RpcCompatibility.md` (grouped reference),
`docs/Content/TemplateArchitecture.md` (architecture),
`docs/PlusContent/applying-supporter-certificate.md` (how-to),
`docs/Content/SBIE1301.md` (message), and `docs/Content/KnownConflicts.md`
(troubleshooting). Follow the existing reference for CLI/API pages.

## Promoting forwarding placeholders

When authorized to convert a forwarding placeholder into a substantive standalone
reference, inspect the placeholder, its target grouped page, citations, and incoming
links. Reuse or adapt accurate explanations, examples, warnings, media, and evidence
under [Page structure](#page-structure) and the applicable authoring/source-verification
requirements.

Treat the standalone page as the primary reference for detailed subject-specific
behavior and, where applicable, syntax, accepted values, usage, defaults, availability,
limitations, GUI mapping, and version history. Keep the grouped page authoritative
for architectural context, comparisons, interactions, and material needed to
understand the grouped topic.

Where appropriate, replace redundant subject-specific details in the grouped page
with a concise explanation and a link to the standalone reference. Retain overlapping
information when needed for the grouped topic to remain understandable independently;
do not require elimination of all duplication.

Preserve published paths, headings, and fragments, including the original grouped-page
target. Inspect affected incoming links, indexes, navigation, redirects, and localized
references. Do not expand unrelated placeholders or restructure unrelated sections.

Report significant content moved, retained, or removed, and explain deliberate
duplication.

## Callouts, related pages and evidence

Use ordinary prose unless a callout changes what the reader should notice or
do. Start a GitHub alert with `> [!NOTE]` (context), `> [!TIP]` (optional
advice), `> [!IMPORTANT]` (required information), `> [!WARNING]` (risk to
address before proceeding), or `> [!CAUTION]` (possible harm or loss). Prefix
each content line with `>`.

Use one Markdown bullet per link for multiple related pages. Use footnotes for
evidence, not navigation. Prefer a commit permalink for a non-obvious behavior
or limitation, or the release tag for a historical claim. Check the file **and
line range at the linked revision**; local line numbers can differ. A local-only
change needs to be identified as such, not cited to an upstream line that lacks it.

Place `[^1]` beside the claim and all definitions (`[^1]: Source`) at the very
bottom, after related links. Number by first use. Several claims may reuse one
definition when it supports them all. After moving or deleting a citation,
remove unused definitions and renumber both sides together without changing
the source of a claim. Preserve an existing label if incoming links depend on it.

## Navigation and links

Resolve the following paths from the **docs checkout root**, irrespective of
where this skill is installed. For added, moved, renamed, or retired pages,
search incoming links and inspect `docs/Content/AllPages.md`, the relevant topic
or grouped index (e.g. `docs/Content/AdvancedTopics.md`), and `mkdocs.yml` nav
and redirects. For message codes also check `docs/Content/SBIEMessages.md`.
Change only affected entries; not every setting belongs in the main menu.
Keep published URLs and fragments working using existing redirect, forwarding
page, or anchor conventions.
