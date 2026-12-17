# Custom Process Command Line

`CustomProcessCommandLine`, introduced in **1.19.1 / 5.74.1**, lets you add, remove or replace arguments that a sandboxed application sees at startup.[^1] Sandboxie changes the command line inside the new process, not the executable Windows starts. By default, the application sees the same changes through `GetCommandLineW`, `GetCommandLineA` and the Process Environment Block (PEB).[^2]

## Syntax

```ini
CustomProcessCommandLine=<selector>,<action>[;<field>=<value>...]
```

```ini
CustomProcessCommandLine=<selector>,Id=<name>;Disabled=y
```

Use one line per rule in `Sandboxie.ini`. An enabled rule needs exactly one action. The second form suppresses a named rule without performing an action.

- The first comma separates the required selector from the fields. Later commas are part of the value.
- Separate fields with `;`. Write `;;` for a literal semicolon, even inside quotes. Only the first `=` in a field separates its name from its value.
- Field names ignore case. Boolean fields accept `y`, `yes`, `true` or `1` and `n`, `no`, `false` or `0`. `UpdatePEB` has its own list of values.
- Unknown fields, missing required values, repeated single-value options and options incompatible with the action invalidate the rule.[^3]

## Usage

To open a document in read-only mode whenever a particular viewer starts in `DefaultBox`, add this rule and restart the viewer:

```ini
[DefaultBox]
CustomProcessCommandLine=viewer.exe,Add=--read-only;At=Start
```

If the original command line is `viewer.exe "My notes.txt"`, the viewer reads `viewer.exe --read-only "My notes.txt"`. The switch must be one the viewer understands. If it is already present, Sandboxie does not add a second copy or move the existing one.

Use a sandbox section for one box or `[GlobalSettings]` for all boxes. Templates can also supply rules. Without a matching rule, this setting makes no change. Rules run once during process initialization, so editing the configuration does not change a running application.

## Selectors

Choose the process by **executable name**, not by its installation path or the text of the first command-line token. Argument matching options do not affect this choice.[^3]

| Selector | Target |
| --- | --- |
| `viewer.exe`, `view*.exe` | A filename or a filename pattern. |
| `<Viewers>` | Members of the named [ProcessGroup](ProcessGroup.md). |
| `*` | All eligible processes. |
| `!viewer.exe` | All eligible processes except the viewer. Prefix a selector with `!` to invert it. |
| `<Special:Chrome>`, `<Special:Firefox>`, `<Special:Thunderbird>` | The corresponding Sandboxie image classification. |
| `<Special:Browser>`, `<Special:Mail>`, `<Special:Plugin>` | Other web browsers, other mail clients or plugin containers, respectively. |

The special classifications are distinct. For example, `<Special:Browser>` does not include processes classified as Chrome or Firefox.[^4] Sandboxie excludes its recognized components and executables under its installation directory, even with `*`.[^2]

## Actions

Choose an action based on how the application accepts its options. For example, `--mode=old` is one argument, but `--mode old` is two. Use a sequence to change both parts together.

| Action | Result |
| --- | --- |
| `Clear=Arguments` | Keep only the executable token. |
| `Set=<arguments>` | Replace everything after the executable token. Use `Clear=Arguments` instead of an empty value. |
| `Remove=<pattern>` | Delete matching arguments. |
| `RemoveSequence=<sequence>` | Delete matching runs of consecutive arguments. |
| `Replace=<pattern>;With=<arguments>` | Substitute one or more arguments for each match. |
| `ReplaceSequence=<sequence>;With=<arguments>` | Substitute one or more arguments for each matching run. |
| `Add=<arguments>` | Insert arguments without removing existing ones. |

### Argument fragments and quoting

Write `Add`, `Set`, `With` and sequences as command-line fragments. Quote each argument that contains spaces. For example, `Set=--profile "Work files"` supplies two arguments, whereas `Set="--profile Work files"` supplies one.

Sandboxie compares decoded arguments. For example, `Remove=Work files` matches the single quoted argument `"Work files"`. In contrast, `RemoveSequence=Work files` matches two consecutive arguments. The executable token follows separate quoting rules: quotes group spaces, but backslashes remain literal. No action edits that token.[^5]

### Add placement and duplicates

Use at most one placement option:

- `At=End` appends the arguments (default).
- `At=Start` inserts them immediately after the executable token.
- `Before=<pattern>` or `After=<pattern>` inserts them next to the first matching argument. If there is no match, nothing is added.

By default, `Duplicate=Skip` checks for the **entire sequence** anywhere in the current arguments. For example, `Add=--profile Work` still adds both arguments if only `--profile Personal` is present. Use `Duplicate=Allow` to allow another copy. Both duplicate and placement checks use the rule's argument matching options.

### Removal and replacement occurrences

For either removal or replacement action, use `Occurrences=First|Last|All`. The default, `All`, processes non-overlapping matches from left to right. `Last` finds the rightmost match, including overlapping candidates. For example, `ReplaceSequence=a a;With=X;Occurrences=Last` changes `app.exe a a a` to `app.exe a X`, not `app.exe X a`.[^5]

## Variable Expansion

By default, Sandboxie expands variables in `Add`, `Set` and the `With` part of either replacement action. It checks the process environment first, then tries [Sandboxie variables](ExpandableVariables.md) for remaining references. Quote paths yourself because expansion does not add quotes.[^6]

```ini
[DefaultBox]
CustomProcessCommandLine=app.exe,Add=--profile "%USERPROFILE%\My Profile"
CustomProcessCommandLine=app.exe,Add=--label=%SANDBOX%;Expand=n
```

The first rule supplies an expanded path as one argument. The second passes the literal text `--label=%SANDBOX%`. Use `Expand=y` or `Expand=n` only with these four actions. Selectors, search patterns, conditions, IDs and placement anchors are never expanded.

Expansion takes place after field parsing but before conditions. A semicolon introduced by expansion does not start another field. Unresolved variables can remain literal. A fatal expansion error discards all changes, even if a condition would later have skipped that rule.

## Other Rule Fields

Use conditions to limit when an action runs. Each row shows the positive and negative forms.

| Require a match | Skip on a match | What to test |
| --- | --- | --- |
| `If=<condition>` | `Skip=<condition>` | A reserved condition below, or an argument pattern if the value is not reserved. |
| `IfArg=<pattern>` | `SkipArg=<pattern>` | One argument, even when its text is a reserved condition. |
| `IfSequence=<sequence>` | `SkipSequence=<sequence>` | Consecutive arguments, such as `--profile "Work files"`. |
| `IfParent=<pattern>` | `SkipParent=<pattern>` | The immediate parent's executable name. |

### Argument-State Conditions

`If=Empty` requires no arguments after the executable token. `If=NotEmpty` requires at least one. To look for the word `Empty` instead, use `IfArg=Empty`.

Compare counts with `=`, `<`, `<=`, `>` or `>=` followed by a nonnegative integer. `If=ArgCount>=2` requires at least two arguments in the selected list. `Skip=InputArgCount>8` skips the rule if the original launch had more than eight. Neither count includes the executable.

### Process-State Conditions

These names in `If` and `Skip` test process flags, not arguments. They do not change the process's privileges or sandbox mode.[^7]

| Condition | What Sandboxie checks |
| --- | --- |
| `Forced` | Sandboxie forced the process into the sandbox. |
| `ForcedChild` | **Always false in current upstream code.** `If=ForcedChild` prevents the action and `Skip=ForcedChild` never skips it. |
| `ParentWasStartExe` | Sandboxie recorded Start.exe as the parent. |
| `DropRights` | The drop-rights flag is set. This does not confirm a change in privileges. |
| `FakeAdmin` | The process uses fake administrator mode. |
| `OpenAllWinClass` | All window classes are open, not just an individual exception. |
| `AppCompartment` | The process runs in application compartment mode. |
| `ProcessInAppPkg` | Sandboxie detected an application package. This is separate from compartment mode. |
| `PCA` | The process is flagged as running in a Program Compatibility Assistant job. |

### Parent-Name Conditions

`IfParent` and `SkipParent` match the recorded parent's filename using case-insensitive wildcard patterns. They do not match paths, groups or special classifications. `ParentSameName=y` requires identical parent and child filenames, even in different directories. Use `ParentSameName=n` to require different names.

```ini
[DefaultBox]
CustomProcessCommandLine=viewer.exe,Add=--preview;IfParent=launcher.exe
```

The rule adds `--preview` only when the recorded parent is named `launcher.exe`. If Sandboxie needs the parent name and cannot obtain it, it discards **all** command-line changes for that process, not just the conditional rule.[^7]

### Combining Conditions

All positive conditions must match (AND), and any matching skip condition vetoes the action (OR). Sandboxie checks positive conditions first and stops checking as soon as the outcome is known.

```ini
[DefaultBox]
CustomProcessCommandLine=app.exe,Add=--verbose;If=Forced;If=NotEmpty;SkipArg=--quiet
```

This adds `--verbose` only to a forced process with at least one argument and no `--quiet` argument.

### Condition Source and Matching

`ConditionSource=Current` (default) tests the arguments left by earlier actions. `ConditionSource=Input` tests the original arguments instead. This affects argument and sequence conditions, `Empty`, `NotEmpty` and `ArgCount`. Actions always operate on the current arguments.

| Option | Argument comparison |
| --- | --- |
| `Match=Exact` | Match the entire decoded argument (default). |
| `Match=Pattern` | Use Sandboxie wildcard patterns, one per argument in a sequence. |
| `Match=Text` | Look for a substring within an argument. |
| `CaseSensitive=y\|n` | Respect case by default. Use `n` to ignore case. |

Even with `Match=Text`, removal and replacement affect the **whole argument**. For example, `Replace=old;With=new;Match=Text` changes `--mode=old` to `new`, not `--mode=new`. Parent names, process flags and rule IDs are independent of these argument options.

## Identity and Ordering

Sandboxie chooses which rules to keep before deciding when to run them.[^8]

1. Collect valid rules matching the process from the sandbox and its templates, then from `[GlobalSettings]`.
2. Keep every unnamed rule. For each case-insensitive `Id=<name>`, keep only the first matching definition. If it has `Disabled=y`, remove it too. A failed condition does not bring back a later definition.
3. Run the remaining rules in ascending `Order`, retaining collection order for ties. Use `Order=0` through `Order=9999` to override the defaults below.

| Default order | Actions |
| --- | --- |
| 100 | `Clear`, `Set` |
| 200 | `Remove`, `RemoveSequence` |
| 300 | `Replace`, `ReplaceSequence` |
| 400 | `Add` |

For example, this adds a flag in other boxes but suppresses it in `DefaultBox`:

```ini
[GlobalSettings]
CustomProcessCommandLine=app.exe,Id=Logging;Add=--verbose

[DefaultBox]
CustomProcessCommandLine=app.exe,Id=Logging;Disabled=y
```

Use `Stop=y` to end processing after the action applies. A skipped duplicate, missing placement anchor or unsuccessful search does not stop later rules.

## Applied-ID Conditions

Use `If=Id:<name>` to run an action only if a named rule has already applied, or `Skip=Id:<name>` to do the opposite. Give the dependent rule a different ID or leave it unnamed. A reference does not change the execution order.

```ini
[DefaultBox]
CustomProcessCommandLine=app.exe,Id=Work;Remove=--work
CustomProcessCommandLine=app.exe,Add=--profile Work;If=Id:Work
CustomProcessCommandLine=app.exe,Add=--profile Personal;Skip=Id:Work
```

With `app.exe --work`, the removal applies first and the result is `app.exe --profile Work`. With `app.exe`, nothing is removed, so the result is `app.exe --profile Personal`.

Missing, disabled, skipped or not-yet-run rules do not count. An action can count even when the text stays the same, such as replacing an argument with itself. To match the literal argument `Id:Work`, use `IfArg=Id:Work`.

## PEB Publication

Some programs read the command line directly from the PEB instead of calling a command-line API. Use `UpdatePEB` to control what those programs see.[^9]

| Value | Effect when the action applies |
| --- | --- |
| `UpdatePEB=y` | Include the action in both the API and PEB results (default). |
| `UpdatePEB=n` | Include the action in the API result only. |
| `UpdatePEB=KeepOriginal` | Leave the entire PEB command line unchanged, overriding every other rule's PEB choice. |

```ini
[DefaultBox]
CustomProcessCommandLine=app.exe,Add=--api-only;UpdatePEB=n
CustomProcessCommandLine=app.exe,Add=--visible
```

For a launch of `app.exe`, the APIs return `app.exe --api-only --visible`, while the PEB contains `app.exe --visible`.

Sandboxie evaluates conditions, IDs and `Stop` once using the full API result as it develops. If an applied rule uses `n` and none uses `KeepOriginal`, Sandboxie starts again with the original arguments and repeats only the applied `y` actions for the PEB. It searches for matches again but does not retest conditions. A replacement therefore cannot find an argument introduced solely by an omitted action.

## Notes

- These rules do not change how Windows chose the executable or how Sandboxie decided where to run it. Do not rely on argument rewriting to enforce access restrictions.
- For processes classified as Chrome, [CustomChromiumFlags](CustomChromiumFlags.md) supplies a compatibility action before ordinary rules are collected. It inserts literal flags at the start, allows duplicates and uses order 400. It skips processes whose original arguments match `--type=*`.[^8]

## Limits and Diagnostics

- Sandboxie collects up to **128** valid rules matching the process, including the Chromium compatibility action. This limit applies before duplicate IDs and disabled entries are removed. Later rules are ignored.
- Each rule allows up to **eight positive conditions** (including `ParentSameName`) and **eight skip conditions**.
- A parsed command line or fragment can contain up to **512 tokens**, including the executable token or an internal placeholder for it.[^3]

An invalid or oversized rule is ignored individually. In contrast, a fatal error while preparing, evaluating or applying rules, or preparing either output, leaves both command lines unchanged. For example, Sandboxie will not append an argument inside an unclosed quote. Discarding the changes does not itself prevent the program from starting.

Look for `CustomProcessCommandLine:` in the monitor trace. Messages distinguish ignored rules, the rule limit, expansion failures and discarded changes. Expansion messages indicate whether some variables stayed literal or the entire result was discarded.[^8][^9]

## Examples

Each row is a separate rule for a sandbox section.

| Goal | Rule |
| --- | --- |
| Replace a single option | `CustomProcessCommandLine=app.exe,Replace=--mode=old;With=--mode=new` |
| Change only the last matching option and value | `CustomProcessCommandLine=app.exe,ReplaceSequence=--profile old;With=--profile new;Occurrences=Last` |
| Remove an option with its following value | `CustomProcessCommandLine=ping.exe,RemoveSequence=-w *;Match=Pattern` |
| Insert a switch before the first text file | `CustomProcessCommandLine=viewer.exe,Add=--read-only;Before=*.txt;Match=Pattern` |
| Supply defaults only when no arguments are present | `CustomProcessCommandLine=app.exe,Set=--mode clean;If=Empty` |
| Clear the list unless the launch supplied more than eight arguments | `CustomProcessCommandLine=app.exe,Clear=Arguments;Skip=InputArgCount>8` |

To use an argument as a condition after removing it, test the original input:

```ini
[DefaultBox]
CustomProcessCommandLine=app.exe,Remove=--role=worker
CustomProcessCommandLine=app.exe,Add=--worker-mode;IfArg=--role=worker;ConditionSource=Input
```

This changes `app.exe --role=worker` to `app.exe --worker-mode`. With the default `ConditionSource=Current`, the second rule would see no arguments and the result would be just `app.exe`.

## Version history

- **Changed in 1.19.2 / 5.74.2:** Added `IfParent`, `SkipParent` and `ParentSameName`. Earlier versions of the setting ignore a rule containing one of these unknown fields.[^10]

## Related Settings

- [CustomChromiumFlags](CustomChromiumFlags.md)
- [ProcessGroup](ProcessGroup.md)
- [Expandable Variables](ExpandableVariables.md)

[^1]: [Release 1.19.1 / 5.74.1](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1), [DLL build](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/Sandboxie/core/dll/SboxDll.vcxproj#L625) and [startup hooks](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/Sandboxie/core/dll/kernel.c#L183-L218).
[^2]: [Process exclusions, PEB update and command-line hooks](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/kernel.c#L183-L218).
[^3]: [Limits](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L23-L28), [selectors, fields and validation](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L185-L597).
[^4]: [Special image classifications and group matching](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/config.c#L141-L164).
[^5]: [Argument parsing and matching](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L600-L928) and [action implementation](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L1189-L1412).
[^6]: [Environment and Sandboxie variable expansion](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/custom.c#L1167-L1256) and [rule preparation](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L1651-L1680).
[^7]: [Parent lookup, process flags and condition evaluation](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L969-L1159).
[^8]: [Chromium compatibility and configuration sources](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L1443-L1511), [collection, overrides and sorting](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L1563-L1650).
[^9]: [Action results, stopping and selective PEB updates](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/cmdline.c#L1693-L1785).
[^10]: Compare the [1.19.1 parser](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/Sandboxie/core/dll/cmdline.c#L349-L531) with the [1.19.2 parent fields](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.2/Sandboxie/core/dll/cmdline.c#L404-L443) and [release record](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.2).
