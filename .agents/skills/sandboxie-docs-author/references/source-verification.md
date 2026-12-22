# Verifying Sandboxie behavior

Use when technical claims need verification, including suspected inaccuracies discovered during localization. Follow only paths that can change the answer; select the target and evidence locations through [Baselines](baselines.md).

## Where to look

Paths below are relative to the **Sandboxie source checkout**, not the docs checkout; see [Repository roots](baselines.md#repository-roots) for its upstream and local location.

| Claim | Start here | Verify against |
| --- | --- | --- |
| Runtime behavior | `Sandboxie/core/drv/` (driver), `Sandboxie/core/dll/` (process-side hooks), `Sandboxie/core/svc/` (service) | The parser and the component that makes the final decision; follow calls across component boundaries when needed. |
| Plus or Classic GUI | `SandboxiePlus/SandMan/`, `SandboxiePlus/QSbieAPI/`, `Sandboxie/apps/control/` | Visible label, read path and write/reset path in the edition being documented. |
| Command or API | `Sandboxie/apps/start/` for Start.exe; the declaring header, export list and implementation for an API | Argument order, quoting, and what an exit status means (launch vs. completion); for an API, signature, calling convention, architecture and ownership. |
| SBIE message | `Sandboxie/msgs/` | Emitting branches for that code: conditions, substitutions, severity, status values, destination and suppression where applicable. The definition alone does not identify the cause. |
| Defaults or availability | `Sandboxie/install/Templates.ini`, installer/wizard writers, project files, build scripts and workflows | What the selected build ships and enables; what happens without a stored or inherited value. |
| Setting name, syntax or dates | `Sandboxie/install/SbieSettings.ini` | Use catalog fields to find the parser or historical transition, not as proof of a public interface. |

Existing pages, tooltips, labels, comments, issues and commit descriptions help locate evidence. An issue establishes a report, not a cause, fix, or release.

### Implementation intent

When behavior appears unexpected, restrictive, or inconsistent, inspect relevant code comments, design decisions, tests, and developer explanations. Distinguish implemented behavior from intended behavior; do not infer intent without evidence. Do not classify a deliberate limitation or compatibility decision as a defect solely because an alternative implementation is possible.

If implementation conflicts with documented intent, report the discrepancy and its practical consequences. Intent does not establish correctness or security: an intentional implementation may still have a defect, which needs its own supporting execution-path evidence.

## From a key to its effect

1. **Who owns it?** Distinguish runtime configuration in `Sandboxie.ini`, SandMan preferences in `Sandboxie-Plus.ini`, shipped rules and template metadata in `Templates.ini`, and editor metadata in `SbieSettings.ini`. Identify the supported section: global, per-box, per-user, template, or internal. A key written by a component may be generated state, not a knob.
2. **What value reaches the consumer?** Check the reader's flags and parser. Where relevant, trace global fallback, selected and default templates, per-process selectors, groups, negation, wildcards, variable expansion and path normalization. Separate an absent key from an explicit empty or disabled value if their outcomes differ. Distinguish each consumer's fallback from a value written by a wizard or inherited from a template. State a default only for the conditions where it applies. If consumers, sandbox types, or modes use different fallbacks, document them separately.
3. **What wins, and when?** When entries repeat or conflict, find the decision in the consuming subsystem: first match, last match, most specific match, or multiple cumulative rules. Listing entries in a given order does not prove precedence. Follow changes to flags or process classification to the downstream users of that state. Distinguish launch-time decisions from later updates; only promise refresh, reopen, or restart behavior the code supports. For an example of the distinction, see the docs checkout's `docs/Content/UseElectronDetection.md`, then check the targeted revision.
4. **What can the reader observe?** Explain the effect, limits and material interactions. Identify which component, if any, enforces a restriction. A prompt, compatibility hook, or heuristic is not itself an isolation guarantee. Where an exception grants host access, say what access changes and use the narrowest example that illustrates the task. Static source evidence is not a runtime test or proof of security.

**Availability for settings and guides:** Where relevant, verify the Windows version and build, processor architecture (including x86, x64, and ARM64), supporter certificate requirements, sandbox type, operating mode, optional components, and runtime feature detection. Code compiled into a binary may still be unavailable in the reader's environment.

**GUI cross-check:** Verify the navigation path, exact label, visibility gates, and both load and save behavior. Check whether selecting *or clearing* writes a value, writes its inverse, or deletes an override and reveals an inherited value. For an example of potentially inverted checkbox semantics, trace `RpcMgmtSetComTimeout` through SandMan's `OptionsAdvanced.cpp`, its configuration helpers, and the runtime consumer. Shared core support does not imply both UIs expose the option.

Trace the displayed hierarchy beyond the Qt form: check runtime regrouping, renamed tabs, layout modes and advanced-page visibility. Describe alternate paths only when they affect finding the control. For contextual help, check the actual setting, row or popup target separately from the hover overview and window fallback. For messages, verify which component emits the message and which manager implements each suggested action.

## Which release supports the claim?

Exclude local-only `AddedVersion=94.44.99` entries from released guides and coverage gaps. Check shipped behavior against the selected upstream release, not a local version bump. If release evidence is unavailable, flag the gap and omit unconfirmed additions.

Separate first implementation, first release whose build **can use** the feature, first GUI exposure and later changes. An opt-in feature can be available without being enabled by default. Use catalog fields such as `AddedVersion`, `RemovedVersion`, `ReAddedVersion`, `RenamedVersion` and `SupersededBy` as search leads when present. Blank values and sentinels such as `0.0.0` are not release evidence.

With local history, `git log -S "SettingName" -- <path>` finds changes in the occurrence count; `git log -G "SettingName" -- <path>` finds matching changed lines. Inspect the candidate tag with `git show <tag>:<path>`. A result from `git tag --contains <commit>` is a lead, not proof that the build enabled the feature. Check the tagged consumer and relevant build conditions; verify any Plus / Classic release pair in `CHANGELOG.md` or release records. Check if an old spelling still works as an alias before calling it removed. If the evidence is missing, qualify the behavior or omit the date.
