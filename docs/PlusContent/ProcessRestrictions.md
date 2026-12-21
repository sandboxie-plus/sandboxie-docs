# Process Restrictions

In SandMan, open **Sandbox Options > Network Options > Process Restrictions** to choose which programs in a sandbox can use the network. To restrict a program to particular addresses, ports or protocols instead, use [Network Firewall](WFPSupport.md) and its [Network Access rules](../Content/NetworkAccess.md).

## Choose a default

**Set network/internet access for unlisted processes** controls what happens to programs that have no entry in the list.

| Default | Effect |
| --- | --- |
| **Allow access** | Leave network access available to unlisted programs. Add the programs you want to block. |
| **Block using Windows Filtering Platform** | Block unlisted programs through [AllowNetworkAccess](../Content/AllowNetworkAccess.md). This choice requires [WFP support](WFPSupport.md) to be enabled. |
| **Block by denying access to Network devices** | Use [ClosedFilePath](../Content/ClosedFilePath.md) to deny access to the network devices represented by `InternetAccessDevices`. This option does not require WFP. |

## Set exceptions

1. Select **Add Program** and choose a program. A new entry starts with **Allow**.
2. Double-click the program's row and choose **Allow**, **Block (WFP)** or **Block (NDev)** in the **Access** column. The two blocking methods work like the corresponding defaults. **Block (WFP)** appears only when WFP is enabled.
3. Select **Apply** to save the changes.

For example, to allow only a browser to connect, choose a blocking default and add the browser with **Allow**. If the browser uses a separate executable for network requests, that process also needs access. SandMan stores the lists using [process groups](../Content/ProcessGroup.md).

**Allow** exempts a program from the default block. It does not override independent firewall rules or other restrictions. Conversely, adding an Allow rule in Network Firewall does not remove a blanket process block.

## Prompts and messages

With a blocking default, you can ask SandMan to [prompt for an exemption](../Content/PromptForInternetAccess.md) or [report denied access](../Content/NotifyInternetAccessDenied.md) with [SBIE1307](../Content/SBIE1307.md). Disabling the message does not grant access.

## Check or undo a change

Reopen Process Restrictions and check the default and the program's **Access** entry. If a connection is denied, check which executable made the request and whether a separate firewall rule applies. To return a program to the default, select its entry, choose **Remove** and apply the change. If you changed the default, restore its previous value as well.
