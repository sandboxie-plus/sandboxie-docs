# 复制设备组

<div id="copydevicegroups"></div>

当令牌构造器支持设备组时，`CopyDeviceGroups` 用于请求在令牌重建过程中保留设备组信息。设置目录将该选项标注为自 1.17.0 / 5.72.0 起可用。

## 语法

```ini
CopyDeviceGroups=(y|n)
```

这是一项作用于整个沙盒的开关，不接受程序名称。修改后需重启受影响的沙盒内进程，更改才会应用到新构造的令牌。

默认值为 `CopyDeviceGroups=n`。

## 用法

```ini
[DefaultBox]
CopyDeviceGroups=y
```

*CopyDeviceGroups* 请求在现代令牌重建过程中保留源令牌的 `TokenDeviceGroups`。这是一项按沙盒生效的布尔设置：适用的已启用模板和 `GlobalSettings` 回退均可影响最终生效配置，但不支持按可执行文件名限定。

它适用于[令牌处理阶段](AdvancedTokenSettings.md#token-processing-stages)中所述的现代重建路径，而不适用于旧版过滤路径或由 *UnrestrictedToken* 选择的复制路径。无需显式设置 `UseCreateToken=y`：现代路径也可以由 *SandboxieAllGroup* 启用，或在旧版过滤器不可用时自动选用。启用 *CopyDeviceGroups* 本身不会触发现代路径的选择。

即使显式配置了 `CopyDeviceGroups=n`，*ReplicateToken* 仍会启用设备组复制决策。这两项设置并非别名：*CopyDeviceGroups* 仅请求保留这一可选字段，而非执行 *ReplicateToken* 所做的更广泛保留。

设备组信息的获取采取尽力而为策略。Sandboxie 需要可用的源令牌句柄，并成功查询和分配内存来保存设备组信息。如果句柄不可用、内存分配失败或查询无法取得信息，令牌构造仍可继续执行而不包含该字段。

传递过程也取决于可用的令牌构造器：扩展路径 `ZwCreateTokenEx` 支持接收设备组，而较旧的回退路径 `ZwCreateToken` 不支持。扩展构造器失败时不会自动在不带设备组的情况下重试，因此启用该设置并不保证在所有受支持的系统上都能成功保留。

设备组不同于普通令牌组（`TokenGroups`）、令牌安全属性（`TokenSecurityAttributes`）以及 AppContainer 功能（Capabilities），也不是硬件设备列表。此设置不控制普通组成员资格或仅拒绝（Deny-Only）转换、*SandboxieAll* 组插入、用户 SID 替换、完整性级别降低、特权削减或单独的 *CopyTokenAttributes* 操作。

保留设备组信息本身不会恢复管理员权限、更改设备 ACL、禁用 Sandboxie 设备限制或文件与注册表虚拟化、绕过其他安全控制，也不会授予不受限的宿主机设备访问权限，且不保证应用程序兼容性。

请参阅[高级令牌设置](AdvancedTokenSettings.md)。
