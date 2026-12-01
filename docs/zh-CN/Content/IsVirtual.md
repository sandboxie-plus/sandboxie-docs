# Is Virtual

`IsVirtual` 用来查询 Sandboxie 驱动程序是否把某个配置节标记为虚拟。它是只读的配置节属性，自 1.16.0 / 5.71.0 起提供。[^1]

## 语法

没有对应的 INI 赋值。请把 `IsVirtual` 当作具名配置节的属性来查询。对虚拟配置节，驱动程序返回 `Y`；对已存在的非虚拟配置节返回 `N`。如果配置节不存在，查询没有返回值。[^2]

## 用途

当一次内存中的配置更新创建了某个配置节时，驱动程序会把该节标记为虚拟。Plus 的配置 API 读取这个属性，据此判断后续写入是直接发给驱动程序，还是仍走 INI 服务。[^2] [^3]

要判断 SandMan 是否正在暂存改动，参见 [Is Shadow](IsShadow.md)。要查某个导入配置节的路径，参见 [INI 位置](IniLocation.md)。这两个问题都光靠 `IsVirtual` 回答不了。[^2]

## 另请参阅

- [导入沙盒](ImportBox.md)

[^1]: [1.16.0 / 5.71.0 版本](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v1.16.0)以及[该版本的驱动程序配置节属性查询](https://github.com/sandboxie-plus/Sandboxie/blob/v1.16.0/Sandboxie/core/drv/conf.c#L1475-L1511)。
[^2]: [驱动程序中的配置节属性查询](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L1379-L1405)以及[虚拟配置节的创建](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/Sandboxie/core/drv/conf.c#L1900-L1912)。
[^3]: [Plus 配置 API 的属性查询](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/QSbieAPI/Sandboxie/SbieIni.cpp#L30-L36)以及[写入的分发](https://github.com/sandboxie-plus/Sandboxie/blob/affd54ff7a4575a2c811e64dba80593cffe7e52e/SandboxiePlus/QSbieAPI/Sandboxie/SbieIni.cpp#L370-L378)。
