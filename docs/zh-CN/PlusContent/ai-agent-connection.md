# AI Agent 连接（MCP）

Sandboxie Plus 允许把本机的 AI Agent 接到 SandMan 上，帮你排查沙盒问题。配对之后，Agent 可以读取沙盒设置、正在运行的进程，以及最近的 Sandboxie 消息。建议先让它诊断，确认思路之后再让它动手修改。该功能从 Sandboxie Plus 1.19.1 / 5.74.1 起提供。 [^1]

> [!NOTE]
> "关于界面名称"
> 该功能的界面目前还没有简体中文翻译。文中的一级菜单用中文（帮助、选项、全局设置），其下的条目名保留英文原文，方便你在界面上对应。

## 连接 Agent

1. 在 SandMan 中打开 **帮助 > Troubleshoot with an AI Agent**，再按你的 MCP 客户端对应的步骤操作。客户端要可信，而且要运行在任何沙盒之外——SandMan 不接受沙盒内进程发起的连接。 [^2]
2. 如果 **选项 > AI Agent Connection (MCP)** 还没打开，先打开它。 [^3]
3. 让客户端检查某一个指定的沙盒。如果它索要配对码，打开 **选项 > AI Agent Session Window**，把窗口里显示的配对码只告诉你想连的那个客户端。 [^3] [^4]
4. 确认 Agent 能认出这个沙盒，并说清它最近的消息。如果它能查文档、却看不到你的沙盒，请参阅[配对与连接问题](ai-agent-troubleshooting.md#the-agent-can-read-documentation-but-not-my-sandboxes)。 [^1] [^4]

## 配对与批准

配对只解决“能不能看”，不代表“能不能改”。客户端要修改配置、启动程序时，SandMan 会另外走一遍同意流程。如果这次只想诊断，请选 **Look, do not touch**：凡是需要批准的请求，一律直接拒绝。 [^4] [^5]

连接只在本机进行。但 AI 客户端仍可能把对话内容和工具返回的结果发给它的模型服务商。分享敏感诊断信息之前，先确认该客户端的数据处理设置。

## 断开连接

用完后关闭 **选项 > AI Agent Connection (MCP)**。监听会停止，已建立的连接也会断开。 [^3]

## 另请参阅

- [AI Agent 管理](ai-agent-administration.md)
- [AI Agent 故障排除](ai-agent-troubleshooting.md)

[^1]: [Sandboxie Plus 1.19.1 / 5.74.1 发行版](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.19.1) 以及[诊断工具](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpTools.cpp#L282-L320)。
[^2]: [设置菜单项](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L793-L798)、[客户端设置对话框](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConnectDialog.cpp#L100-L153) 以及[本地客户端检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L250-L271)。
[^3]: [选项菜单操作](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L928-L934)、[监听开关](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3259-L3264) 以及[监听关闭](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L192-L223)。
[^4]: [会话窗口中的配对码](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3374-L3384) 以及[工具端的配对检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L731-L750)。
[^5]: [同意模式与决策](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConsent.cpp#L54-L110) 以及[操作处理程序](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpOperate.cpp)。
