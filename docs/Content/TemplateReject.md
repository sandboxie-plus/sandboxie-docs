# Template Reject

<div id="templatereject"></div>

`TemplateReject` records that a compatibility template was declined in SandMan. It affects recommendations, not the sandbox's effective rules.

## Syntax

```ini
TemplateReject=<name>
```

Use one entry per template in `[GlobalSettings]`, omitting the `Template_` prefix. Matching is case-insensitive. Without an entry the template is not marked rejected by this list. Box-local values do not count.

## Usage

```ini
[GlobalSettings]
TemplateReject=Example
```

If SandMan detects the Example template, it counts the recommendation as configured instead of pending. Saving an unchecked item in the global compatibility list records its rejection and removes its global selection. Checking it reverses that choice.

Manually adding a rejection does not cancel an existing [`Template`](Template.md) selection, disable a default template, or remove rules from another box.[^1]

See [Template Architecture](TemplateArchitecture.md).

[^1]: [Driver template merge order](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/conf.c#L1167-L1218).
