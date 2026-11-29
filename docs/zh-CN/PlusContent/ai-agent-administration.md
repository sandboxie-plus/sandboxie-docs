# AI Agent 管理

AI Agent 的行为由 [Sandboxie.ini](../Content/SandboxieIni.md) 里的几个全局设置决定：SandMan 能不能开启监听、用哪个命名管道、用户能不能跳过配对或确认。它们写在 `[GlobalSettings]` 段里，对单个沙盒无效。SandMan 连上 Sandboxie API 时会读取这些策略。 [^1] [^2] [^3]

## 该用哪个设置

| 想达到的效果       | 设置                                                                       | 具体表现                                                                                                |
| ------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 不让监听打开       | [`AllowAiAgent=n`](../Content/AllowAiAgent.md)                             | 新的监听开不起来；但已经在跑的监听不受影响。 [^1]                                                       |
| 固定管道名称       | [`AiAgentEndpoint`](../Content/AiAgentEndpoint.md)                         | 只要在全局设置了非空名称，启动监听时就以它为准，覆盖用户自己的选择。客户端必须用同一个名称。 [^1]       |
| 不让用户跳过配对码 | [`AiAgentRequirePairing=y`](../Content/AiAgentRequirePairing.md)           | 未获授权的客户端必须输入配对码。已授权的不会被撤销，记住过的客户端也不会被清掉。 [^2]                   |
| 强制保留确认       | [`AiAgentRequireConfirmation=y`](../Content/AiAgentRequireConfirmation.md) | 把较宽松的同意模式一律当成 **Ask before every change**。用户选的 **Look, do not touch** 仍然有效。 [^3] |

如果不想让用户改动 `Sandboxie.ini` 里的这些策略，请配合使用[配置保护](../Content/ConfigurationProtection.md)。

## 只诊断，不自动改动

诊断时请保持配对开启，并选 **Look, do not touch**。这两件事管的不是一回事：配对管“能不能读取本机实时信息”，同意模式管“SandMan 怎么处理需要批准的请求”。配对之后照样能读诊断信息。另外，改写临时副本，和被批准后应用到原沙盒，是两回事。 [^2] [^3] [^4]

如果希望用户逐项批准改动、又不允许他们关掉确认，请设置 `AiAgentRequireConfirmation=y`。它只负责抬高确认的下限，不会改动用户自己保存的偏好。 [^3]

## 立刻切断访问

监听已经开着的话，用 **选项 > AI Agent Connection (MCP)** 关掉，或者直接退出 SandMan。想让它以后都开不起来，就设置 `AllowAiAgent=n`。如果想换端点，改完设置后要关掉监听再重新打开，同时把客户端的配置一起改过来。 [^1] [^5]

## 另请参阅

- [AI Agent 连接（MCP）](ai-agent-connection.md)
- [AI Agent 故障排除](ai-agent-troubleshooting.md)

[^1]: [监听启动策略与端点选择](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3145-L3176)。
[^2]: [配对策略](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L239-L249)、[已记住的客户端](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L359-L389) 以及[工具端的配对检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L731-L750)。
[^3]: [策略与实际生效的同意模式](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConsent.cpp#L39-L61) 以及[同意决策](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConsent.cpp#L83-L110)。
[^4]: [写入暂存副本](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpOperate.cpp#L480-L505) 以及[应用到原沙盒前的批准](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpOperate.cpp#L575-L602)。
[^5]: [停止并清除监听](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3179-L3200) 以及[监听开关](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3259-L3264)。
