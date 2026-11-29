# Is Shadow

`IsShadow` 用来标记 SandMan 暂存改动时使用的临时沙盒或模板配置节。它由 SandMan 自行管理，不是沙盒选项。该标记自 Sandboxie Plus 1.10.0 / 5.65.0 起存在。[^1]

## 语法

存储格式为 `IsShadow=y`。SandMan 写入该标记，用来标识一个暂存的配置节。不要手工添加或删除它。[^2]

## 暂存机制

SandMan 把暂存的改动合并进已有配置节时，不会把该标记留在原配置节里。当它把暂存的配置节保留为新沙盒或新模板时，会从该配置节中删掉这个标记。常规清理会删除没有保留下来的临时配置节。[^2]

现有沙盒的影子副本可以指向与原沙盒相同的文件根目录。丢弃这个影子副本，丢弃的只是暂存的配置改动，文件根目录中已经发生的文件变化不受影响。[^2]

## 另请参阅

- [Is Virtual](IsVirtual.md)

[^1]: [1.10.0 / 5.65.0 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.10.0)以及[该版本的 SandMan 暂存代码](https://github.com/sandboxie-plus/Sandboxie/blob/v1.10.0/SandboxiePlus/SandMan/SbiePlusAPI.cpp#L561-L580)。
[^2]: [影子副本的创建、应用与清理](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Boxes/BoxShadows.cpp#L18-L117)。
