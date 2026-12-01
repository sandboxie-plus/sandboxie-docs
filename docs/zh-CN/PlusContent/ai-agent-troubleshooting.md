# AI Agent 故障排除

本页有两种用法：配合已连上的 Agent 排查沙盒问题，或者把连不上的连接修好。请先看 Sandboxie 消息日志；只有日志说不清问题时，才需要打开资源跟踪。 [^1]

## 排查沙盒问题

1. 先告诉 Agent 这几件事：沙盒名称、涉及的程序、你期望的结果，以及问题大概出现在什么时候。
2. 让它先查消息日志。比如可以这样说：*看看 BrowserBox 最近的 Sandboxie 消息。程序启动失败时 Sandboxie 报了什么，还有哪些地方没确定，都告诉我。先不要改设置。* 查消息日志不需要开资源跟踪。 [^1]
3. 需要看清资源访问细节时，再在 SandMan 里打开[跟踪日志](TraceLog.md)，重现一次问题，然后让 Agent 只看那段时间的记录。跟踪关着的时候发生的事，事后是补不回来的。取完证据就把跟踪关掉。 [^1]

“访问被拒绝”只能当作线索，不能当成程序失败的证据。对 Agent 提出的规则改动，先审阅再决定是否应用；更不要为了让日志里少一条记录就放宽隔离。

## 客户端连不上

- **客户端提示 Sandboxie-Plus 不接受 Agent 连接。** 先确认 SandMan 正在运行，且 **选项 > AI Agent Connection (MCP)** 已打开。如果用了自定义管道，把客户端的管道名和 [`AiAgentEndpoint`](../Content/AiAgentEndpoint.md) 对一下，看是否一致。 [^2]
- **菜单项是灰的，或者监听打不开。** 检查 **全局设置 > 常规选项 > AI Agent**，再看看 SandMan 的消息日志。如果管理员设了 [`AllowAiAgent=n`](../Content/AllowAiAgent.md)，只能去找管理员；用户这边的设置盖不过它。 [^3]
- **设置时找不到 `SbieMcp.exe`。** 打开 **帮助 > Troubleshoot with an AI Agent** 检查安装。设置对话框要求桥接程序就放在 SandMan 旁边。 [^4]
- **SandMan 说客户端在沙盒里，拒绝连接。** 这是正常现象。请用沙盒外的可信客户端，同时让正在排查的那个程序继续留在沙盒里。 [^5]

<div id="the-agent-can-read-documentation-but-not-my-sandboxes"></div>

## Agent 能查文档，却看不到我的沙盒

能查文档，并不说明客户端已经配对。请让它去配对：配对码显示在 **选项 > AI Agent Session Window** 里，只给这一个客户端。配对码过期了，就让同一个客户端重新申请。之后再让它列一下沙盒、或者检查某个沙盒，确认能读到。 [^6]

## Agent 能查看，但改不了

先看同意模式，以及 **AI Agent Session Window** 里有没有待处理的提示。在 **Look, do not touch** 下，需要批准的改动会被直接拒绝，连问都不会问你。管理员也可以在用户选了较宽松模式的情况下强制要求确认。这和配对是两件事，重连也不会解除限制。 [^7]

## 离线文档用不了

如果 Agent 说找不到离线文档包，请到 Sandboxie Plus 安装目录下，看 `SandMan.exe` 旁边有没有 `docs.7z`。这个包只影响查文档，不影响 Agent 连接本身。 [^8]

1. 登录 GitHub，打开 [Sandboxie CI 工作流页面](https://github.com/sandboxie-plus/Sandboxie/actions/workflows/main.yml)，找最近一次成功的运行记录。如果能找到你所用版本对应的记录，优先用它。
2. 在 **Artifacts** 里下载 **Assets**（`Assets.zip`）。如果里面没有 `docs.7z`，换一个近期成功的记录再试。 [^9]
3. 从 ZIP 里解出 `docs.7z`，复制到 `SandMan.exe` 旁边。`docs.7z` 本身保持压缩状态，不要再解开。 [^8]
4. 如果 **选项 > AI Agent Connection (MCP)** 本来是开着的，请关掉再打开，让它重新加载文档包。然后让 Agent 查一个 Sandboxie 设置，看是否正常。 [^8]

## 另请参阅

- [AI Agent 连接（MCP）](ai-agent-connection.md)
- [AI Agent 管理](ai-agent-administration.md)
- [已知冲突](../Content/KnownConflicts.md)

[^1]: [消息日志与跟踪工具](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpTools.cpp#L303-L320)。
[^2]: [客户端连接错误](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SbieMcp/main.cpp#L628-L637) 以及[监听启动与端点选择](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3145-L3176)。
[^3]: [菜单状态与提示](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3213-L3233) 以及[监听启动警告](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3259-L3264)。
[^4]: [设置菜单项操作](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L793-L798) 以及[缺少桥接程序的提示](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConnectDialog.cpp#L100-L108)。
[^5]: [沙盒化客户端检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L250-L271)。
[^6]: [会话窗口操作](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L928-L934)、[配对码显示](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/SandMan.cpp#L3374-L3384) 以及[工具访问与配对码处理](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L731-L789)。
[^7]: [实际生效的同意模式与只读拒绝](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpConsent.cpp#L39-L102)。
[^8]: [SandMan 查找该压缩包的位置](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpDocs.cpp#L33-L51) 以及[监听启动时加载文档包](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/SandMan/Mcp/McpServer.cpp#L149-L158)。
[^9]: [Sandboxie CI 文档包与构件步骤](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/.github/workflows/main.yml#L187-L205) 以及 [GitHub 构件下载说明](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)。
