# Unfiltered Token

<div id="unfilteredtoken"></div>

`UnfilteredToken` skips preliminary filtering, including the initial administrator-rights filter. It was introduced in 0.2.1 / 5.41.1.

## Syntax

```ini
UnfilteredToken=(y|n)
```

This is a box-wide switch. It does not accept a program name. Restart the affected sandboxed processes to apply the change to new tokens.

The default is `UnfilteredToken=n`.

## Usage

```ini
[DefaultBox]
UnfilteredToken=y
```

The example skips Sandboxie's preliminary token-filtering stage. That stage normally removes a fixed set of sensitive privileges and also applies [`DropAdminRights`](DropAdminRights.md) filtering when configured.

Later restriction or reconstruction still occurs. The resulting token can therefore still receive a substituted token user or lower integrity level, have groups converted to deny-only, lose privileges during reconstruction, and receive Sandboxie-specific token groups.

Sandboxie also consults this behavior during relevant impersonation-token validation and WTS token handling.

Because *DropAdminRights* participates in the preliminary filter, *UnfilteredToken* can bypass that preliminary removal of administrator-related groups and selected privileges. It does not remove the later Sandboxie restrictions.

See [Advanced Token Settings](AdvancedTokenSettings.md).
