# Dynamic Image Detection

Allow Sandboxie to recognize a previously unclassified application from the DLLs it loads. Detection is enabled by default and can be changed for individual programs.[^1]

## Syntax

```ini
DynamicImageDetection=[<program>,](y|n)
```

## Usage

```ini
[DefaultBox]
DynamicImageDetection=example.exe,n
```

Start a new instance of `example.exe` after saving this change. Sandboxie will not use this late detection step for that process. Existing classifications and the separate early [Electron check](UseElectronDetection.md) are unaffected.

With detection enabled, loading `mozglue.dll` can identify a Firefox-family application. `chrome_elf.dll` or a qualifying renamed `_elf.dll` can identify a Chromium-family application. The loader checks the executable basename or characteristic exports for renamed modules. These classifications select compatibility behavior; they do not verify a program’s identity.

An initial [Special Image](SpecialImage.md) value of `none` leaves the process unclassified, so late detection can still apply.

[^1]: [Sandboxie upstream source](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/dll/ldr.c#L1128-L1168)
