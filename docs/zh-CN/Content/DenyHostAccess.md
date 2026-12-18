# 拒绝宿主访问

限制指定的宿主程序访问此沙盒中的进程和线程。此设置引入于 1.3.3 / 5.58.3，匹配的是**宿主调用方**，而不是沙盒内的目标。[^1]

<div id="syntax"></div>

## 语法

```ini
DenyHostAccess=[<host program or group>,](y|n)
```

<div id="usage"></div>

## 用法

```ini
[DefaultBox]
DenyHostAccess=monitor.exe,y
DenyHostAccess=audiodg.exe,n
```

驱动程序限制 `monitor.exe` 请求的权限。在对象过滤路径中，它可以在创建或复制句柄时剥离权限，而不是直接拒绝该操作。因此，成功的调用可能返回一个没有任何可用访问权限的句柄。在普通沙盒中，它检查对受限进程或线程权限的请求，而不是每一次只读查询。在 [保密沙盒](ConfidentialBox.md) 中，该检查还涵盖其他访问请求，并默认为拒绝。其他情况下默认值为 `n`。匹配的 `n` 只会禁用这项特定的拒绝，而不影响其他访问检查。

第二行将音频宿主排除在此检查之外，与 **Less Confidential Box** 模板中的做法相同。不带选择器的值提供沙盒范围的默认值。[程序名称前缀](ProgramNamePrefix.md) 支持通配符和组。肯定匹配优先于否定匹配，其次是 `*`，最后是不带限定的默认值。同一层级中最后一条匹配的条目生效。[^2]

系统组件和 Sandboxie 组件、受保护进程以及某些系统映像享有例外。启动目标的程序在初始化期间也享有例外。[仅允许管理员访问](ProtectAdminOnly.md) 会影响会话主进程例外。这不是用于隐藏窗口、文件或进程名称的规则。

[NotifyBoxProtected](NotifyBoxProtected.md) 可以将拒绝报告为 [SBIE1318](SBIE1318.md)。

[^1]: [Sandboxie 上游源代码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/thread.c#L1241-L1297)
[^2]: [选择器优先级](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/Sandboxie/core/drv/process_util.c#L317-L401)
