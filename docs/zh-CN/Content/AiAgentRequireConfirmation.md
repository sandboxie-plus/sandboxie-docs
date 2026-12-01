# AI Agent 要求确认

`AiAgentRequireConfirmation` 让 SandMan 不再自动批准那些经过其同意提示的 AI 代理操作。它是 Sandboxie Plus 的全局设置，自 1.19.1 / 5.74.1 起提供。[^1]

## 语法

`AiAgentRequireConfirmation=(y|n)`

在 [Sandboxie.ini](SandboxieIni.md) 的 `[GlobalSettings]` 中设置。SandMan 连接到 Sandboxie API 后，设为 `y` 会把两种较宽松的同意模式都变成 **Ask before every change**，但只针对要经过同意检查的请求。设为 `n`（默认值）时，SandMan 按用户选定的模式执行。这条设置不会改写用户保存的偏好，也不会把 **Look, do not touch** 变成提示：该模式依旧会拒绝这类请求。[^2]

## 用法

要求在 AI 代理把改动应用到现有沙盒之前先获得确认：

```ini
[GlobalSettings]
AiAgentRequireConfirmation=y
```

SandMan 仍然可以在不询问的情况下，把建议的改动写入临时配置副本。只有当代理要求把这些改动应用到原沙盒时，它才会征求同意。要区分暂存副本和原沙盒，参见 [Is Shadow](IsShadow.md)。[^3]

## 另请参阅

- [允许 AI Agent](AllowAiAgent.md)
- [AI Agent 端点](AiAgentEndpoint.md)
- [AI Agent 要求配对](AiAgentRequirePairing.md)

[^1]: [1.19.1 / 5.74.1 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1)以及[该版本的同意策略](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/Mcp/McpConsent.cpp#L40-L53)。
[^2]: [实际生效的同意模式与操作处理](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConsent.cpp#L40-L113)。
[^3]: [把改动写入暂存副本](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpOperate.cpp#L480-L505)以及[应用到原沙盒前征求同意](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpOperate.cpp#L575-L602)。
