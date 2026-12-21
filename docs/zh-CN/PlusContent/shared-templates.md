# 共享模板

在新建沙盒向导中使用共享模板，可以为多个沙盒提供相同的初始配置。如果希望后续修改同步影响所有关联沙盒，请选择 **作为模板使用**；如果希望每个沙盒各自保留独立副本，请选择 **追加到配置中**。

<div id="choose-a-template"></div>

## 选择模板

在新建沙盒向导中勾选 **高级选项**。进入高级选项页面后，先选择 **共享模板模式**，再通过 **共享模板选择** 从 10 个槽位中选定一项。

| 模式 | 创建沙盒时的行为 |
| --- | --- |
| 禁用 | 向导忽略共享模板，包括其中的默认项移除指令。 |
| 作为模板使用 | 在按需移除默认项后，向导会添加一条 [Template](../Content/Template.md) 项，将沙盒关联到该共享模板。 |
| 追加到配置中 | 在按需移除默认项后，向导会将符合条件的设置复制到该沙盒中。后续对共享模板的修改不会同步更新这份副本。 |
| 如果设置了默认值，则删除 | 向导仅处理模板中的移除指令，不关联也不复制该模板。 |

第一个槽位对应 `[Template_Local_SharedTemplate]`，其余槽位依次对应 `[Template_Local_SharedTemplate_1]` 至 `[Template_Local_SharedTemplate_9]`。列表会在可用时显示模板的 `Tmpl.Title`；将鼠标悬停在槽位上可查看其实际节名。

如果所选槽位为空，在启用上述任一模式时创建沙盒会自动生成一个本地模板，其中的四条向导指令默认均关闭。可在 **沙盒选项** 中打开 **应用模板**，双击该共享模板进行编辑；取消勾选已关联的模板即可解除关联，但这不会撤销此前已复制到沙盒中的设置。

<div id="control-which-defaults-survive"></div>

## 控制保留哪些默认项

向导会在关联或复制模板之前先处理以下指令。请就地编辑生成的行，仅将 `n` 改为 `y`，保持大小写、空格及周围行不变。

| 指令 | 启用后的效果 |
| --- | --- |
| `#RemoveDefaultRecovers=y` | 移除初始的 `RecoverFolder` 条目。 |
| `#RemoveDefaultTemplates=y` | 移除初始的 `Template` 条目。 |
| `#RemoveDefaultAll=y` | 移除上述两组条目，以及除 `Enabled` 和 `ConfigLevel` 之外的其他初始沙盒值；这也可能移除向导前几步输入的别名。 |
| `#DisableWizardSettings=y` | 跳过向导在应用模板之后通常会写入的各项设置，即便处于 **如果设置了默认值，则删除** 模式也会跳过。 |

> [!WARNING]
> 启用 `#DisableWizardSettings=y` 后，向导可能会跳过您选择的沙盒预设、存储位置、网络限制、自动删除与保护选项。运行应用程序前请先检查最终生成的配置；向导摘要页显示的是您的选择，未必等同于实际生效的设置。

通常情况下，向导会在最后应用其余所选选项，这些选项可能会重新恢复被移除的值，或覆盖已复制的设置。日后修改向导指令不会对已创建的沙盒重新执行创建步骤。

<div id="example-replace-the-default-recovery-folders"></div>

## 示例：替换默认恢复文件夹

在第一个槽位中编辑现有的移除指令，并添加一条恢复文件夹。模板的相关部分如下所示：

```ini
#RemoveDefaultRecovers=y
RecoverFolder=C:\Work\Exports
```

选择 **作为模板使用** 创建沙盒后，沙盒配置中会出现如下关联项，而非恢复文件夹的本地副本：

```ini
Template=Local_SharedTemplate
```

如果选择 **追加到配置中**，则应在沙盒自身的配置中查找 `RecoverFolder` 条目。追加模式会跳过 `Enabled`、以 `Tmpl.` 或 `#` 开头的键以及以 `Disabled` 结尾的键；对于是非型设置以及 `BorderColor`、`BoxIcon`、`ConfigLevel` 和 `CopyLimitKb` 会替换原值，其余条目则直接追加。

部分继承自模板的值可能不会直接显示在沙盒自身的选项页中。关于 Sandboxie 合并配置的机制，请参阅[模板架构](../Content/TemplateArchitecture.md)。
