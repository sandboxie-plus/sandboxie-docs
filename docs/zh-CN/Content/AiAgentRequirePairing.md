# AI Agent 要求配对

`AiAgentRequirePairing` 不允许用户对尚未获得授权的 AI 代理客户端免除 SandMan 的配对码要求。它是 Sandboxie Plus 的全局设置，自 1.19.1 / 5.74.1 起提供。[^1]

## 语法

`AiAgentRequirePairing=(y|n)`

在 [Sandboxie.ini](SandboxieIni.md) 的 `[GlobalSettings]` 中设置。设为 `y` 时，SandMan 一旦连接到 Sandboxie API 就要求配对。设为 `n`（默认值）时，SandMan 遵循 `Sandboxie-Plus.ini` 中当前用户的 `Options/McpRequirePairing` 偏好。该偏好本身就默认要求配对，所以 `n` 并不会主动关掉配对。[^2]

## 用法

即使用户选择了免除配对，也要继续要求配对码：

```ini
[GlobalSettings]
AiAgentRequirePairing=y
```

未获授权的客户端必须提供配对码，才能使用需要配对的工具。SandMan 不会撤销已有的授权，也不会让已记住的客户端重新输入配对码。公开工具（例如查阅文档和设置架构）仍然不需要配对。[^3]

## 另请参阅

- [允许 AI Agent](AllowAiAgent.md)
- [AI Agent 端点](AiAgentEndpoint.md)
- [AI Agent 要求确认](AiAgentRequireConfirmation.md)

[^1]: [1.19.1 / 5.74.1 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1)以及[该版本的配对策略](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L244-L250)。
[^2]: [全局与当前用户两级配对策略](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L244-L251)。
[^3]: [客户端授权](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L359-L389)、[工具调用时的配对检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L731-L750)以及[公开工具清单](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpTools.cpp#L371-L388)。
