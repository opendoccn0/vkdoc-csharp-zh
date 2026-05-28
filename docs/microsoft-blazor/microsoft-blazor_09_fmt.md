# 构建并运行 PizzaPlace 应用程序

除了一个小问题外，其他一切应如往常般工作。还记得上一章中的调试提示吗？当你更改客户姓名时，该提示不会正确更新。只有点击按钮后才会更新。我们来修复这个问题。

## 使用级联属性

问题如下：每当用户编辑客户的属性时，我们希望 `CustomerEntry` 组件触发 `CustomerChanged` 事件回调。这样，UI 中的其他组件就会因为客户数据的变更而更新。但我们如何检测这些变更？如果使用的是 `<input>` 元素，我们可以使用 `onchanged` 事件，但遗憾的是 `InputText` 组件没有这个事件。它确实有 `ValueChanged` 事件，但我不想在这里使用它（否则我就无法向你展示级联属性的用法了）。

再看一下 `CustomerEntry` 组件。你会看到一个包含嵌套 `InputText` 组件的 `EditForm`。`EditForm` 提供了一个类型为 `EditContext` 的级联值，而 `InputText` 组件则利用这个 `EditContext` 来完成验证等工作。

**注意**

如果你愿意，由于 Blazor 是开源的，Blazor 中 `InputText` 及其他组件的所有源代码都可以在 GitHub 上找到（[`https://github.com/dotnet/aspnetcore/tree/master/src/Components`](https://github.com/dotnet/aspnetcore/tree/master/src/Components)）。我就是通过查阅这些源码才找到问题解决方案的。

当任何一个 `Input` 组件发生变化时，它会调用 `EditContext.NotifyFieldChanged` 方法。有趣之处就在这里，因为 `EditContext` 有一个 `OnFieldChanged` 事件，每当模型的属性发生变化时，该事件就会被触发。

让我们构建一个组件，利用 `EditContext` 的 `OnFieldChanged` 事件来通知我们变更的发生。这样，我们就不必为每个 `Input` 都实现 `ValueChanged` 事件了。

在客户端项目的 `Pages` 文件夹中添加一个新类，命名为 `InputWatcher`，其实现如代码清单 [3-49] 所示。`InputWatcher` 类有一个类型为 `EventCallback<string>` 的参数 `FieldChanged`。`InputWatcher` 会接收到与 `InputText` 组件相同的 `EditContext` 实例（作为级联参数）。通过订阅 `EditContext` 的 `FieldChanged` 事件，所有工作都将由 `EditContext` 实例完成。

```csharp
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Forms;
namespace PizzaPlace.Client.Pages
{
public class InputWatcher : ComponentBase
{
private EditContext editContext = default!;
[CascadingParameter]
public EditContext EditContext
{
get => this.editContext;
set
{
this.editContext = value;
EditContext.OnFieldChanged += async (sender, e) =>
{
await FieldChanged.InvokeAsync(e.FieldIdentifier
.FieldName);
};
}
}
[Parameter]
public EventCallback FieldChanged { get; set; }
public bool Validate()
=> EditContext?.Validate() ?? false;
}
}
```

代码清单 3-49 `InputWatcher` 组件

当 `EditContext` 属性被设置时，`InputWatcher` 会注册 `FieldChanged` 事件，并调用自身的 `FieldChanged` 事件回调。

现在我们在 `CustomerEntry` 组件中使用 `InputWatcher`。在 `EditForm` 组件内部添加 `InputWatcher` 组件，并添加一个 `FieldChanged` 事件回调，如代码清单 3-50 和 3-51 所示。`InputWatcher` 组件会调用 `FieldChanged` 方法，从而触发 `CustomerChanged` 回调。

```
代码清单 3-51
带有 CustomerChanged 回调的 CustomerEntry 组件
```

```csharp
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
namespace PizzaPlace.Client.Pages
{
public partial class CustomerEntry
{
...
[Parameter]
public EventCallback CustomerChanged { get; set; }
private void FieldChanged(string fieldName)
{
CustomerChanged.InvokeAsync(Customer);
}
}
}
```

代码清单 3-50 使 `Customer` 参数支持双向绑定

为了完成整个过程，在 `Index` 组件中对 `Customer` 属性使用双向数据绑定，如代码清单 [3-52] 所示。

```
代码清单 3-52
为 Customer 使用双向数据绑定
```

构建并运行。当你对客户信息进行更改，并且从控件中切换出去（例如通过 Tab 键）时，你应该会看到调试提示中的客户信息得到更新。嘿，这并不难嘛！

### 禁用提交按钮

你可能希望在存在验证错误时禁用 `Submit` 按钮。我们新引入的 `InputWatcher` 可以帮我们实现这一点。查看代码清单 [3-49] 中的 `Validate` 方法。该方法调用了 `EditContext.Validate` 方法。我们将利用它来启用/禁用 `Submit` 按钮。

首先，按照代码清单 [3-53] 和 [3-54] 进行修改。首先，我们需要添加对 `InputWatcher` 的引用，因为每次字段变更时我们都需要调用 `Validate` 方法。同时，添加一个布尔字段 `isInvalid`，并将其绑定到按钮的 `disabled` 属性上，从而禁用按钮。最后，每次字段变更时，我们通过调用 `Validate` 方法来更新 `isInvalid`。

```razor
@Title

姓名：

<InputText @bind-Value="Customer.Name" />

街道：

<InputText @bind-Value="Customer.Street" />

城市：

<InputText @bind-Value="Customer.City" />

<button type="submit" disabled="@isInvalid">@ButtonTitle</button>
```

代码清单 3-54 禁用提交按钮

```csharp
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
namespace PizzaPlace.Client.Pages
{
public partial class CustomerEntry
{
...
private void FieldChanged(string fieldName)
{
CustomerChanged.InvokeAsync(Customer);
isInvalid = !inputWatcher.Validate();
}
private InputWatcher inputWatcher = default!;
bool isInvalid = true;
}
}
```

代码清单 3-53 禁用提交按钮

运行你的应用程序，并让某些 `Customer` 属性保持无效状态（比如留空）。当你按下 `Submit` 按钮（也就是 `Checkout` 按钮）时，你会看到验证错误，并且按钮会自身禁用。当你修复验证错误后，`Submit` 按钮会重新启用。如果你希望按钮一开始就处于启用状态，请将 `isInvalid` 的初始值改为 `false`。

### 小结

在本章中，我们介绍了如何构建 Blazor 组件。我们讨论了组件如何通过参数和数据绑定进行通信。我们了解了组件如何引用子组件。级联值是在组件层次结构中共享数据的一种非常好的方式。最后，我们了解了 Blazor 组件拥有的生命周期钩子，它们允许我们拦截组件生命周期中的重要事件。


通过将 `PizzaPlace` 应用程序中原本庞大的 `Index` 组件拆分成更小的组件，我们对这些知识进行了实践应用。
