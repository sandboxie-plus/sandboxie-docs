# 模板

<div id="template"></div>

`Template` 用于为沙盒或 `[GlobalSettings]` 选择一组命名的配置条目。

<div id="syntax"></div>

## 语法

```ini
Template=<名称>
```

请填写节名中 `Template_` 之后的部分，而不是显示标题。重复该设置可启用多个模板。未显式选择并不会禁用由 `[DefaultTemplates]` 或全局继承提供的模板。

<div id="usage"></div>

## 用法

```ini
[Template_Local_ExampleSoft]
Tmpl.Title=ExampleSoft
Tmpl.Class=Local
OpenWinClass=ExampleSoft_WindowClass
OpenIpcPath=*\BaseNamedObjects*\ExampleSoft_*

[DefaultBox]
Template=Local_ExampleSoft
```

上述配置会将 `[Template_Local_ExampleSoft]` 中的窗口和 IPC 规则加入 `DefaultBox` 的生效配置。如需全局启用，可写为：

```ini
[GlobalSettings]
Template=Local_ExampleSoft
```

这会将规则合并到全局配置中，而无需逐个写入每个沙盒。以 `Tmpl.` 开头的模板元数据不会被合并。直接条目与继承条目可以共存，最终优先级由消费该配置的设置决定。[`TemplateReject`](TemplateReject.md) 并非用于撤销此处选择的方式。

SandMan 在 **沙盒选项 > 应用模板** 下显示模板列表。更改后请重启受影响的沙盒进程，以加载初始化阶段缓存的设置。

另请参阅[模板架构](TemplateArchitecture.md)。
