# INI 位置

`IniLocation` 是 Sandboxie 驱动程序提供的只读查询。它返回驱动程序认定的主 [Sandboxie.ini](SandboxieIni.md) 位置，或者某个配置节关联的是哪个导入的 INI 路径。它不能用来设置这两种路径。[^1]

## 语法

没有对应的 INI 赋值。要在沙盒外查询主位置，请在不指定配置节的情况下请求 `IniLocation`。要查询导入的路径，请把 `IniLocation` 当作具名配置节的属性来请求（`CONF_GET_PROPERTY`），而不是把它当成该节里的设置。[^1]

## 查询结果

| 查询方式 | 结果 |
| --- | --- |
| 主位置 | `H` 表示 Sandboxie 主目录，`W` 表示 Windows 目录；驱动程序从注册表使用自定义 INI 路径时，则返回该路径。 |
| 配置节属性 | 该配置节关联的导入 INI 路径（如果存在），否则没有值。 |

Sandboxie 服务用主位置的结果来解析文件路径。但只有这个结果，并不能证明 Sandboxie 确实从那里加载了配置文件。[^1] [^2]

## 另请参阅

- [Sandboxie.ini](SandboxieIni.md)
- [导入沙盒](ImportBox.md)
- [Is Virtual](IsVirtual.md)

[^1]: [主位置与配置节属性的查询](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L1379-L1442)。
[^2]: [服务中的 INI 路径解析](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/svc/sbieiniserver.cpp#L1339-L1388)。
