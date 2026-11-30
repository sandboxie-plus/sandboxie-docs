# Setting conventions

The standalone page layout requirements below apply to individual setting
references. Grouped references should explain interactions and comparisons
without forcing each setting into that layout. Syntax accuracy, scope, defaults,
availability, and version-evidence requirements still apply to both.

- Lead with the effect. Work a verified first release into the opening sentence
  or paragraph, not a separate version label. State global-only or per-box-only
  scope. If both work, explain differences only when they matter. Name the owning
  file or component if readers might otherwise edit the wrong configuration.
- Put `## Syntax` immediately after that introduction on new pages and full
  rewrites. For established syntax, begin with an inline-code signature, one per
  distinct accepted form if needed. For example,
  `SettingName=<scope>,(y|n)[;<option>]` uses `<name>`
  for supplied values, `[...]` for optional parts, `|` for alternatives and
  parentheses for grouping. Keep a separator inside its optional group when it
  disappears with that group. Use `...` only for repeatable parts; identify
  literal punctuation such as a pipe delimiter. `Syntax=` in `SbieSettings.ini`
  suggests notation, not accepted input: verify the parser and replace tooltip
  macros (`[sn]`, `[bY]`, `[bN]`) with plain syntax.
- If neither accepted input syntax nor stored format can be established, state
  that limitation under **Syntax**. Do not invent a signature to satisfy the page
  layout or present unverified input as a working **Usage** example.
- Disabling a feature at build time does not erase its verified guarded or
  historical syntax. Show that form when known and add a GitHub NOTE naming the
  checked build or flag and its effect there. If only catalog notation is known,
  label it unverified; do not invent a form or equate a guarded lookup with a
  working feature. For generated or read-only keys, label the signature as the
  stored format, not supported manual input, and explain what is recorded. Never
  give a working Usage example for an inactive or non-configurable key. Omit
  **Usage** when there is no supported manual configuration.
- Use `## Usage` for concrete examples and their results. Where supported, use
  `[GlobalSettings]` for global entries, `[DefaultBox]` for one box and distinct
  names such as `[BrowserBox]` for additional boxes. Use the actual file and
  section for UI, user, or template settings instead. Explain the result and,
  when verified and relevant, effective defaults, precedence, activation timing,
  GUI mapping, and material isolation trade-offs.
- Use `x.y.z / a.b.c` for verified paired Sandboxie releases, Plus first and
  Classic second. Preserve the original notation for historical releases without
  a verified counterpart; never invent a matching version. The pair doesn't
  establish support in both editions. Keep Windows and third-party version
  formats unchanged. Only add **Version history** for verified later
  events; don't repeat the introduction. List applicable **Removed**, **Re-added**,
  **Changed** (including default, syntax or scope), **Renamed**, **Deprecated**
  or **Superseded** events chronologically. Deprecation is not removal; name a
  replacement and the status of the old spelling only when verified.

Starter examples illustrate content, not mandatory layouts. Legacy pages such as
`docs/Content/AutoRecover.md` do not override the Syntax rule for new or fully
rewritten standalone settings. Use the [setting starter](../assets/setting-reference.md)
or [grouped starter](../assets/grouped-reference.md) only for new pages/full rewrites.
