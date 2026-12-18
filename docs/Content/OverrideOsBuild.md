# Override OS Build

<div id="overrideosbuild"></div>

`OverrideOsBuild` changes the Windows build reported by selected version APIs. It was introduced in 0.7.2 / 5.49.0.

## Syntax

```ini
OverrideOsBuild=<build>
OverrideOsBuild=<program>,<build>
```

Supply a decimal build number. An absent or zero value leaves the normal version queries in place.

## Usage

```ini
[DefaultBox]
OverrideOsBuild=legacyapp.exe,7601
```

For a box-wide value, use `OverrideOsBuild=7601`. The current parser uses `_wtoi()`; a full version string such as `10.0.19045.6216` is **not** valid build-number syntax. It would be parsed as the initial number `10`. When the parsed build is nonzero, SbieDll hooks `RtlGetVersion`, `GetVersionExW`, and `GetVersionExA` for that process.

Sandboxie reports the configured build number through those hooks and derives a corresponding major/minor version and service-pack level. For example, build `7601` maps to Windows 7 SP1 (`6.1`), `9200` to Windows 8 (`6.2`), `9600` to Windows 8.1 (`6.3`), and builds above `9600` to major/minor `10.0`. This does not change the actual OS, available APIs, product edition, or build revision. It also does not cover every version-detection method; `VerifyVersionInfoW` is not hooked by this mechanism.

The executable selector is matched against the sandboxed process whose version-query APIs are hooked. Normal box, global, and enabled-template lookup applies, with a matching image-specific value preferred over a general value.

Restart the affected programs after reloading the configuration. Existing processes are not changed.

## Version history

- **Fixed in 1.0.3 / 5.55.3:** Corrected a `GetVersionExW` issue that affected this override.

See [Advanced Loader and SxS Compatibility](AdvancedLoaderCompatibility.md).
