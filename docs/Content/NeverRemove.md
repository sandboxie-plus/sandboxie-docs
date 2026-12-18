# Never Remove

<div id="neverremove"></div>

`NeverRemove` protects a sandbox definition from SandMan's normal manual **Remove Sandbox** action. Separate removal protection was introduced in 1.10.1 / 5.65.1.

## Syntax

```ini
NeverRemove=y|n
```

The default is `n`. SandMan reads the box directly when processing manual removal, without global or template fallback. This is not filesystem protection.

## Usage

```ini
[DefaultBox]
NeverRemove=y
NeverDelete=n
```

The definition is protected against ordinary manual removal, but **Delete Contents** remains available. This corresponds to the partially checked protection option. For separate content protection, see [NeverDelete](NeverDelete.md).

> [!WARNING]
> [AutoRemove](AutoRemove.md) runs after cleanup without checking `NeverRemove`. Turn off automatic removal to keep the definition. Manual handling can also unmount an image before checking this switch.

See also: [Sandbox Deletion and Removal Lifecycle](SandboxRemoval.md).
