# Box Presentation and Actions

`BoxIcon`, `CustomColor`, `DblClickAction`, and `PinToTray` are per-box SandMan presentation and interaction settings. They share a configuration surface but have different purposes: icon presentation, color preservation during preset changes, double-click actions, and tray-list filtering. They are not sandbox-isolation controls, and a box's color or icon is not proof of its security preset.

The current SandMan consumers read these values directly from the sandbox section. They do not request `GlobalSettings` fallback, enabled-template inheritance, or expanded effective-policy lookup, and do not support process/image or ProcessGroup selectors for these settings. A value present only in a template or `GlobalSettings` is not used here. A workflow that copies a value into the sandbox section creates a direct value that these consumers can use; this limitation does not apply to Sandboxie's configuration system generally.

The current Sandboxie Control Classic code has no dedicated consumers or equivalent controls for these four setting names. Their presence in an INI file does not provide the same Classic UI behavior.

## Custom box icons

[BoxIcon](BoxIcon.md): Choose a custom icon for one sandbox in SandMan. Without `BoxIcon`, SandMan chooses an icon for the display surface.

## Keeping a custom color

[CustomColor](CustomColor.md): Keep the current border color when switching the box type preset in SandMan. This per-box flag is off by default.

## Double-click actions

[DblClickAction](DblClickAction.md): Choose what SandMan does when you double-click this sandbox. The default action opens Sandbox Options.

## Pinning boxes to the tray

[PinToTray](PinToTray.md): Keep this sandbox in the pinned subset of SandMan’s tray list. Pinning is off by default.

## Applying changes

Apply changes in SandMan, or reload the configuration after editing it externally. These settings do not require restarting sandboxed applications.

- Changed `BoxIcon` values can appear when SandMan reloads/rebuilds the relevant presentation surface. Loaded icons are cached: replacing an external icon file without changing its configured path/string can leave the old icon visible. Restarting SandMan forces its icon caches to be rebuilt.
- Reopen Sandbox Options after external changes to `CustomColor` or the other settings so its controls reflect the new direct values. Color preservation applies when changing the preset in that interface.
- `DblClickAction` is read for each applicable sandbox double-click; the next gesture after applying/reloading the configuration can use the new action. Icon caching is separate from action dispatch.
- `PinToTray` is evaluated when the tray list/menu is rebuilt. Reopen it after applying/reloading changes; no SandMan restart is normally needed for pinning.

## Related pages

- [Border Color](BorderColor.md)
- [Box Alias](BoxAlias.md)
- [RunCommand](RunCommand.md)
- [File Recovery Architecture](RecoveryArchitecture.md)
- [Box Preset Comparison](../PlusContent/box-preset-comparison.md)
