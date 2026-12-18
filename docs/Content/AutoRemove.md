# Auto Remove

<div id="autoremove"></div>

`AutoRemove` asks SandMan to remove a sandbox definition after content cleanup. The settings catalog lists this option from 1.7.1.

## Syntax

```ini
AutoRemove=y|n
```

The default is `n`. SandMan checks the box directly at cleanup completion, without global or template fallback. This does not start cleanup. With [AutoDelete](AutoDelete.md) off, closing the last process alone does not remove the box, but a later manual cleanup can still trigger removal.

## Usage

```ini
[DefaultBox]
AutoDelete=y
AutoRemove=y
```

The New Box Wizard's **Remove after use** option writes **both** `AutoDelete=y` and `AutoRemove=y`. With ordinary cleanup that leaves storage empty, this pairs content cleanup with definition removal. Snapshot-retaining cleanup may leave storage present, in which case the underlying removal operation refuses to remove the definition.

Do not treat cleanup and removal as an all-or-nothing transaction. A failed queued cleanup job does not reach the `BoxCleaned` completion transition; the non-queued waiting path can attempt the `AutoRemove` transition even when its cleanup progress reports an error. The underlying ordinary removal still rejects a box whose storage is not empty. Check the actual result before assuming the definition or data is gone.

> [!WARNING]
> The automatic path does not check [NeverRemove](NeverRemove.md). Do not enable automatic removal if you need to keep the definition.

See also: [Sandbox Deletion and Removal Lifecycle](SandboxRemoval.md).
