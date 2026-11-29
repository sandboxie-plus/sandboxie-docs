# AI Agent 端点

`AiAgentEndpoint` 指定 SandMan 用来接受本机 AI 代理连接的命名管道。它是 Sandboxie Plus 的全局设置，自 1.19.1 / 5.74.1 起提供。[^1]

## 语法

`AiAgentEndpoint=<pipe-name>`

把管道名写在 [Sandboxie.ini](SandboxieIni.md) 的 `[GlobalSettings]` 中。只写名称，不要带管道路径，也不要留首尾空格。名称要以 `SbieMcp` 开头（不区分大小写），长度不超过 64 个字符，且只能使用 ASCII 字母、数字、下划线、连字符和句点。[^2]

## 用法

要使用自定义名称：

```ini
[GlobalSettings]
AiAgentEndpoint=SbieMcp_Custom
```

用 SandMan 的 **AI Agent Connection (MCP)** 关掉监听再重新打开，并把客户端的配置也改成同一个管道名。已经在运行的监听会继续使用原来的名称。[^3]

SandMan 在启动监听、并且已连接到 Sandboxie API 时读取这个全局值。如果全局值为空或不可用，SandMan 改用当前用户的 `Sandboxie-Plus.ini` 中的 `Options/McpEndpoint`，默认为 `SbieMcp`。如果选定的名称未通过校验，监听不会启动，SandMan 也不会再尝试其它名称。[^3]

## 另请参阅

- [允许 AI Agent](AllowAiAgent.md)
- [AI Agent 要求配对](AiAgentRequirePairing.md)
- [AI Agent 要求确认](AiAgentRequireConfirmation.md)

[^1]: [1.19.1 / 5.74.1 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1)以及[该版本的 SandMan 源码](https://github.com/sandboxie-plus/Sandboxie/blob/v1.19.1/SandboxiePlus/SandMan/SandMan.cpp#L3158-L3175)。
[^2]: [端点名称校验](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpProtocol.cpp#L9-L47)。
[^3]: [端点选择](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3163-L3176)、[打开监听前的校验](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L124-L143)以及[监听开关](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3259-L3264)。
