# Repository conventions

Read applicable sections for formatting, citations, navigation, and page structure. Paths below are relative to the docs checkout root, not this skill directory.

## Page structure

Search `docs/Content` and `docs/PlusContent`, including grouped references, before creating a page. Preserve existing structure for focused edits. For new pages or full rewrites, choose a starter by the reader's question and omit unused sections, comments, and placeholders. Do not reshape indexes, forwarding pages, comparison tables, or archives to fit a starter, or expand stubs out of scope.

Before a full rewrite, review the existing page for useful explanations, examples, warnings, supporting evidence, and custom images, screenshots, or diagrams. Reuse or adapt accurate, relevant material where it fits the new document; a new layout is not a reason to discard it. Preserve applicable citations, footnotes, and attribution when reusing or adapting content; keep them attached to the claims they support. Check that retained images still match the documented behavior/UI and keep image references working. Do not delete underlying media assets merely because the page is being rewritten. Do not carry forward inaccurate or obsolete material just to preserve it; explain significant omissions or replacements when reuse is unsuitable.

Content examples, not mandatory layouts: `docs/Content/AlertBeforeStart.md` (settings), `docs/Content/RpcCompatibility.md` (grouped reference), `docs/Content/TemplateArchitecture.md` (architecture), `docs/PlusContent/applying-supporter-certificate.md` (how-to), `docs/Content/SBIE1301.md` (message), and `docs/Content/KnownConflicts.md` (troubleshooting). Follow the existing reference for CLI/API pages.

### Page titles and anchors

Keep the page title (`# Heading`) as the first content block. A leading `<div id="..."></div>` can prevent MkDocs from detecting the title and leave the filename in the browser tab. For a stable page fragment, use the enabled `attr_list` syntax on the H1 itself, for example `# 允许覆盖任务栏 {#allowcovertaskbar}`. Do not rely on a generated slug such as `_1` for a translated title.

When changing a title or moving an anchor onto the H1, preserve every other published fragment, including the previous generated heading ID. Put any additional aliases immediately after the H1, separated from it by a blank line. Never repeat the same ID on the heading and an alias.

## Manager and offline help coverage

- Decide whether the task is shared, manager-specific, manual-only or historical. Distinguish Sandboxie Plus (SandMan) from Sandboxie Classic (Sandboxie Control). SandMan's Vintage layout is not Sandboxie Control. Keep literal identifiers such as `SbieCtrl_HideMessage`; their spelling does not establish applicability.
- Keep one canonical setting page under `Content/`. Explain shared behavior once, then give verified Plus instructions before Classic instructions where both apply. Distinguish a shared engine feature from a manager control. Do not add empty edition sections or recast historical procedures as current advice.
- When workflows differ substantially, preserve the Classic page and link to an existing Plus guide or extend it. Create a task-oriented `PlusContent/` counterpart only for an actual gap. Link back where useful and preserve published URLs and fragments.
- Read the destination as someone arriving from F1, hover or search. Start with what the feature does and how to act in the relevant manager. Include the essential steps and outcome in text, without relying on the sidebar, network or optional media. Use relative links for deeper explanations.

## Writing style and punctuation

Apply these rules to newly written or revised documentation, including headings, prose, tables, lists, callouts, captions, and comments.

- Do not manually hard-wrap prose in `sandboxie-docs`. Keep each paragraph on one source line unless Markdown requires a line break. Use editor soft wrapping for readability.
- Use clear, direct, and natural wording. Avoid unnecessarily formal, repetitive, or verbose phrasing.
- Do not use Unicode arrow symbols such as `→`, `←`, or `⇒` as editorial notation. Prefer plain wording or ASCII notation such as `->` when an arrow is useful.
- Do not use em dashes (`—`) or en dashes (`–`) in editorial text. Prefer commas, periods, colons, parentheses, ASCII hyphens (`-`), or clearer wording as appropriate. Express ranges using "to" when this improves readability.
- Avoid the word "Ensure" in instructional prose. Prefer "Make sure", "Verify", "Confirm", or a more direct instruction, depending on the intended meaning. Do not mechanically replace words when rewriting the sentence would be clearer.
- Preserve exact quotations, application labels, message text, identifiers, commands, and executable syntax where these rules would otherwise alter their meaning or accuracy.
- Use natural phrasing and locale-appropriate punctuation in translated documentation while respecting the applicable style restrictions.
- Do not make unrelated stylistic changes during focused technical edits unless requested.

### Examples

| Avoid | Prefer |
| --- | --- |
| Navigate to Options → General. | Navigate to Options > General. |
| Driver → Service → Application | Driver -> Service -> Application |
| This setting is optional — it is disabled by default. | This setting is optional and disabled by default. |
| Ensure that Sandboxie is running. | Make sure Sandboxie is running. |
| Ensure that the configuration is correct. | Verify the configuration. |
| Ensure that the checkbox is selected. | Select the checkbox. |
| Ensure that you restart the application. | Restart the application. |
| Ensure that the setting has been applied successfully. | Confirm that the setting has been applied. |

## Inline code and fenced code blocks

Use inline code for short references in prose or table cells, such as `CustomProcessCommandLine`, `Disabled=y`, and `Sandboxie.ini`. For standalone syntax and examples, use a fenced code block with the appropriate language for highlighting, even for a single line. Use `ini` for Sandboxie configuration.

Group related forms in one block, one per line, when they share an explanation. For example, these are alternative forms, not two rules to apply together:

```ini
CustomProcessCommandLine=<selector>,<action>[;<field>=<value>...]
CustomProcessCommandLine=<selector>,Id=<name>;Disabled=y
```

When each form needs its own introduction or explanation, use separate blocks with the prose between them. Keep explanatory text outside the fences.

## Markdown tables

- Escape every literal pipe inside a table cell as `\|`, including pipes in inline code, option lists and link text. For example, write a table cell as `ParentSameName=y\|n`, not `ParentSameName=y|n`.
- Leave structural column separators unescaped. Check that every row has the same number of columns as the header.
- Apply this escaping only inside tables. Keep configuration syntax in prose and fenced code blocks unchanged.

## Promoting forwarding placeholders

When authorized to convert a forwarding placeholder into a substantive standalone reference, inspect the placeholder, its target grouped page, citations, and incoming links. Reuse or adapt accurate explanations, examples, warnings, media, and evidence under [Page structure](#page-structure) and the applicable authoring/source-verification requirements.

Treat the standalone page as the primary reference for detailed subject-specific behavior and, where applicable, syntax, accepted values, usage, defaults, availability, limitations, GUI mapping, and version history. Keep the grouped page authoritative for architectural context, comparisons, interactions, and material needed to understand the grouped topic.

Where appropriate, replace redundant subject-specific details in the grouped page with a concise explanation and a link to the standalone reference. Retain overlapping information when needed for the grouped topic to remain understandable independently; do not require elimination of all duplication.

Preserve published paths, headings, and fragments, including the original grouped-page target. Inspect affected incoming links, indexes, navigation, redirects, and localized references. Do not expand unrelated placeholders or restructure unrelated sections.

Report significant content moved, retained, or removed, and explain deliberate duplication.

## Callouts, related pages and evidence

Use ordinary prose unless a callout changes what the reader should notice or do. Start a GitHub alert with `> [!NOTE]` (context), `> [!TIP]` (optional advice), `> [!IMPORTANT]` (required information), `> [!WARNING]` (risk to address before proceeding), or `> [!CAUTION]` (possible harm or loss). Prefix each content line with `>`.

Use one Markdown bullet per link for multiple related pages. Use footnotes for evidence, not navigation. Prefer a commit permalink for a non-obvious behavior or limitation, or the release tag for a historical claim. Check the file **and line range at the linked revision**; local line numbers can differ. A local-only change needs to be identified as such, not cited to an upstream line that lacks it.

Place `[^1]` beside the claim and all definitions (`[^1]: Source`) at the very bottom, after related links. Number by first use. Several claims may reuse one definition when it supports them all. After moving or deleting a citation, remove unused definitions and renumber both sides together without changing the source of a claim. Preserve an existing label if incoming links depend on it.

## Navigation and links

Resolve the following paths from the **docs checkout root**, irrespective of where this skill is installed. For added, moved, renamed, or retired pages, search incoming links and inspect `docs/Content/AllPages.md`, the relevant topic or grouped index (e.g. `docs/Content/AdvancedTopics.md`), and `mkdocs.yml` nav and redirects. For message codes also check `docs/Content/SBIEMessages.md`. Change only affected entries; not every setting belongs in the main menu. Keep published URLs and fragments working using existing redirect, forwarding page, or anchor conventions.
