# Block Port

`BlockPort` was removed in 0.9.0 / 5.51.0. If an older [Sandboxie.ini](SandboxieIni.md) contains custom entries, replace them with [NetworkAccess](NetworkAccess.md) rules. Changing the setting name alone does not convert the rule.

## Syntax

> [!NOTE]
> These examples show the retired format, not rules to add to a current sandbox.

```ini
BlockPort=137-139,445
BlockPort=*,80,8080
```

The first example blocked the listed ports, including the range from 137 through 139. The second blocked all ports **except** 80 and 8080. Treating those two numbers as a block list would reverse the intent of the old rule.

## Migrate a port list

For example, this historical entry listed ports associated with Windows file sharing:

```ini
BlockPort=137,138,139,445
```

The corresponding rule in the `[Template_BlockPorts]` section of `Templates.ini` is:

```ini
NetworkAccess=*,Block;Port=137,138,139,445
```

Here the leading `*` selects all programs. It does not mean "all ports except" as it did in the second historical example. Check whether the sandbox already uses the template before adding a duplicate rule.

In Sandboxie Plus, see [Network Firewall](../PlusContent/WFPSupport.md) for configuring network rules. Older versions of Sandboxie Control exposed a predefined list under [Sandbox Settings > Applications > Miscellaneous](ApplicationsSettings.md#misc).
