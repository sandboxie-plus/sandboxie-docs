# IContextMenu CLSID

`IContextMenuClsid` 决定哪些 shell 扩展会在沙盒化的 Windows 资源管理器中获得数据对象兼容包装。该值标识扩展的 COM 类；它既不会注册该类，也不会放开原本被阻止的访问。[^1]

## 语法

`IContextMenuClsid={<extension-clsid>}`

在 [Sandboxie.ini](SandboxieIni.md) 中，把扩展的类 ID 连同花括号一起写进去。每个类各写一条。Sandboxie 会检查当前沙盒的清单，其中包括从模板和 `[GlobalSettings]` 继承来的条目。[^1] [^2]

## 用法

下面的例子采用旧版 Microsoft Security Essentials 模板中的类 ID，在一个沙盒里为这个扩展添加包装。它并不会启用该模板的其它内容。[^3]

```ini
[DefaultBox]
IContextMenuClsid={09A47860-11B0-4DA5-AFA5-26D86198A780}
```

重新加载配置并重启沙盒化的资源管理器，就能用新建的扩展对象来验证。包装只在资源管理器成功为所列的类创建了支持 `IContextMenu` 接口的对象之后才生效。它包装的是传给 `IShellExtInit::Initialize` 的 `IDataObject`，不会改变其它右键菜单类。[^1]

## 另请参阅

- [使用伪 Shell Dispatch](UseFakeShellDispatch.md)

[^1]: [COM 激活检查](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/com.c#L693-L701)以及[shell 扩展包装与 CLSID 查询](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/dll/sh.c#L2126-L2207)。
[^2]: [在沙盒、模板和全局设置中的查询](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L1443-L1468)。
[^3]: [Microsoft Security Essentials 兼容模板](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/install/Templates.ini#L2546-L2554)。
