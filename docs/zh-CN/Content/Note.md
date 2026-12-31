# 备注

在 SandMan 中为沙盒保存纯文本备注。备注仅供管理沙盒的人员阅读，不会对沙盒内运行的应用程序产生任何影响。[^1]

## 语法

```ini
Note=<line>
Note=_
```

## 用法

```ini
[DefaultBox]
Note=Browser compatibility tests
Note=_
Note=Keep this box until Friday.
```

SandMan 会在上述两行之间显示一个空行。保存时每行对应一条记录，空行会被替换为 `_`；因此，原本仅包含单个 `_` 的文本行在读回时会被视为空行。由于 SandMan 仅在累积到文本内容后才插入换行，开头的空行可能会被移除。

保存备注会覆盖原有列表；清空文本则会移除所有备注条目。没有任何条目时，备注栏显示为空。

[^1]: [Sandboxie 上游源码](https://github.com/sandboxie-plus/Sandboxie/blob/ada37785cedd7541eea4fb790b4736e17e3aae13/SandboxiePlus/SandMan/Windows/OptionsGeneral.cpp#L534-L544)
