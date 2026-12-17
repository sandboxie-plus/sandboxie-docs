# Box Icon

Choose a custom icon for one sandbox in SandMan. Without `BoxIcon`, SandMan chooses an icon for the display surface.[^1]

## Syntax

```ini
BoxIcon=<resource-path>,<index>
BoxIcon=<image-path>
```

Set this directly in the sandbox section of `Sandboxie.ini`. SandMan does not inherit this value from global settings or templates.

## Usage

`BoxIcon` can specify a Windows icon resource as `path,index`:

```ini
[DefaultBox]
BoxIcon=C:\Windows\System32\shell32.dll,0
```

Alternatively, configure an absolute image path manually:

```ini
[DefaultBox]
BoxIcon=C:\Icons\box.png
```

Direct images use Qt image handling; supported formats depend on the image support available in the build. `BoxIcon` is used in SandMan's main sandbox list/tree, Run Sandboxed box picker, Sandbox Options preview, and system-tray box list/menu, subject to the relevant icon-display preferences.

Custom icons, color-generated icons, box-type icons, and status overlays are separate presentation layers. If a custom icon cannot be loaded, fallback behavior differs by surface. The tray can try the target icon of a non-built-in `DblClickAction` before using the normal color/type icon; the main sandbox tree does not use that same fallback. An icon choice does not change the box type, security preset, or runtime enforcement.

Under **Sandbox Options > General Options > Box Border**, open the color button's menu and select **Custom icon**. The icon picker stores a Windows resource selection as `path,index`; it is not a dedicated image-path editor. The color reset control resets the color, not `BoxIcon`.

> [!NOTE]
> Older SandMan layouts place the color controls under **General Options > Box Options > Appearance**. See [Border Color](BorderColor.md#sandman-interface) for the dedicated tab's layout.

See [Box Presentation and Actions](BoxPresentation.md) for interactions and when changes take effect.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/OptionsGeneral.cpp#L404-L413)
