# Box Alias Display Mode

Choose whether display surfaces show a sandbox’s alias, real name or both. This global setting was introduced in 1.18.2 / 5.73.2. It never changes the name used for paths or rules.[^1]

## Syntax

```ini
BoxAliasDisplayMode=(0|1|2)
```

## Usage

```ini
[GlobalSettings]
BoxAliasDisplayMode=0
```

| Value | Display behavior |
| --- | --- |
| `0` | Shows the alias when one is active; otherwise shows the sandbox name. |
| `1` | Shows the real sandbox name. |
| `2` | In normal, non-compact displays, shows `Alias (RealBoxName)` when a non-empty alias differs from the real name. Compact displays may show only the alias. |

The setting is consumed by several current display paths, including SandMan, Start.exe, sandboxed window titles, borders, tooltips, recovery logs, and messages. It does not guarantee identical formatting in every interface and does not change operational sandbox identifiers.

> [!NOTE]
> Current components do not all use the same fallback when _BoxAliasDisplayMode_ is absent. SandMan's main display and border paths use mode `2`, while Start.exe and sandboxed window-title handling use mode `0`. For an explicitly consistent mode across consumers, configure _BoxAliasDisplayMode_ directly.
>
> SandMan's Settings interface currently saves **Sandbox alias and name** by removing the explicit key instead of writing `2`. This is the current UI behavior and leaves the component-specific absent-key fallbacks in effect.

## Global interface setting

The global control is available under:

**Global Settings > Interface Config > User Interface > Interface Options**

The **Sandbox name display:** selector provides:

| Choice | Stored value |
| --- | --- |
| **Sandbox name** | `1` |
| **Sandbox alias** | `0` |
| **Sandbox alias and name** | `2`, represented by an absent key when saved through the current SandMan interface |

This selector controls global display behavior. The alias text itself remains a per-sandbox setting.

See [Box Alias](BoxAlias.md) to assign the text.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/SettingsWindow.cpp#L2282-L2288)
