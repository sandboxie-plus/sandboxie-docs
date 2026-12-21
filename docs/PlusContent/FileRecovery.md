# File Recovery

In Sandboxie Plus, open **Sandbox Options > File Options > File Recovery** to choose where SandMan looks for files and when it offers to recover them. Adding a folder does not save files to the host automatically.

## Choose where to look

Under **Quick Recovery**, add the [folders](../Content/RecoverFolder.md) where your sandboxed programs save files. For example, add **Downloads** if you want to recover browser downloads. SandMan also checks subfolders.

## Choose when to recover files

- **Quick Recovery:** Open the recovery window when you are ready to review saved files. This works even if Immediate Recovery is off.
- **Immediate Recovery:** Enable the [recovery prompt](../Content/AutoRecover.md) to receive offers as programs save eligible files in the configured folders. [Exclude folders or file extensions](../Content/AutoRecoverIgnore.md) to avoid prompts for temporary files.

If a file is missing from Quick Recovery, check whether Immediate Recovery is set to [apply the same exclusions to Quick Recovery](../Content/UseAutoRecoverIgnoreForQuick.md).

## Recover a file

Select the file and choose its original location or another folder on the host. SandMan moves the file out of the sandbox. Before deleting the sandbox contents, check that the file is in the destination you chose.

See [File Recovery Architecture](../Content/RecoveryArchitecture.md) for details on detection, scanning and recovery.
