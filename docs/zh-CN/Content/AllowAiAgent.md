# 允许 AI Agent

`AllowAiAgent` 让管理员禁止 SandMan 打开它的 AI 代理监听。它是 Sandboxie Plus 的全局设置，自 1.19.1 / 5.74.1 起提供。SandMan 在连接到 Sandboxie API 时会检查这条策略。[^1]

## 语法

`AllowAiAgent=(y|n)`

在 [Sandboxie.ini](SandboxieIni.md) 的 `[GlobalSettings]` 中设置。`n` 会阻止监听启动。`y`（默认值）允许启动，但既不会自动打开监听，也不会推翻用户关闭 AI 代理连接的选择。[^2]

## 用法

即使用户已经启用了 AI 代理连接，也要阻止 SandMan 打开新的监听：

```ini
[GlobalSettings]
AllowAiAgent=n
```

如果监听已经打开，用 **AI Agent Connection (MCP)** 关掉它，或者退出 SandMan。设为 `n` 只影响下一次启动尝试，不会关闭正在运行的监听。[^2] [^3]

## 另请参阅

- [AI Agent 端点](AiAgentEndpoint.md)
- [AI Agent 要求配对](AiAgentRequirePairing.md)
- [AI Agent 要求确认](AiAgentRequireConfirmation.md)

[^1]: [1.19.1 / 5.74.1 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1)以及[该版本的监听启动代码](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L3145-L3163)。
[^2]: [监听启动时的用户与管理员检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3145-L3163)。
[^3]: [关闭监听的操作](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3260-L3272)。
