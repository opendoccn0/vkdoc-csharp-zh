# 此错误信息的具体内容取决于事件处理方法的定义方式。

你可能会看到一条警告，提示缺少形式参数，或者 `void` 无法转换为 `EventCallback`。在指定处理方法时，你只需指定事件名称，如下所示：

```
...
...
```

你也可以将方法名称指定为 Razor 表达式，如下所示：

```
...
...
```

一些开发者认为这种方式更易于解析，但结果是一样的。使用 lambda 函数时，适用另一套规则，该函数必须在 Razor 表达式内定义，如下所示：

```
...
...
```

在 Razor 表达式内部，lambda 函数的定义方式与在 C# 类中相同，即先定义参数，接着是“goes to”箭头，然后是函数体，如下所示：

```
...
 HandleEvent(e, local))">
...
```

如果你不需要使用 `EventArgs` 对象，则可以在 lambda 函数中省略该参数，如下所示：

```
...
 IncrementCounter(local))">
...
```

当你开始使用 Blazor 时，即使这些规则起初看起来不一致，你也会很快习惯它们。

```
@for (int i = 0; i < ElementCount; i++)
{
    int local = i;
    <button @onclick="@(() => IncrementCounter(local))">
        Increment Counter #@(i + 1)
    </button>
    <div>
        Counter Value: @GetCounter(i)
    </div>
}
@code {
    public int ElementCount { get; set; } = 4;
    public Dictionary<int, int> Counters { get; } = new Dictionary<int, int>();
    public int GetCounter(int index) =>
        Counters.ContainsKey(index) ? Counters[index] : 0;
    public void IncrementCounter(int index) =>
        Counters[index] = GetCounter(index) + 1;
}
```

关于事件处理器，需要理解的关键点是，`@onclick` lambda 函数直到服务器从浏览器接收到 `click` 事件时才会被评估。这意味着必须注意不要将循环变量 `i` 作为 `IncrementCounter` 方法的参数，因为它始终会是循环产生的最终值，在本例中为 `4`。相反，你必须将循环变量捕获到一个局部变量中，如下所示：

```
...
int local = i;
...
```

然后，在属性中使用该局部变量作为事件处理方法的参数，如下所示：

```
...
<button @onclick="@(() => IncrementCounter(local))">
...
```

局部变量为每个生成的元素固定了 lambda 函数的值。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/pages/blazor`，将产生如图 33-7 所示的响应。所有 `button` 元素产生的 `click` 事件都由同一个方法处理，但 lambda 函数提供的参数确保了正确的计数器被更新。

## 无需处理方法处理事件

简单的事件处理可以直接在 lambda 函数中完成，而无需使用处理方法，如清单 33-14 所示。

```
@for (int i = 0; i < ElementCount; i++)
{
    int local = i;
    <button @onclick="@(() => IncrementCounter(local))">
        Increment Counter #@(i + 1)
    </button>
    <button @onclick="@(() => Counters.Remove(local))">
        Reset
    </button>
    <div>
        Counter Value: @GetCounter(i)
    </div>
}
@code {
    public int ElementCount { get; set; } = 4;
    public Dictionary<int, int> Counters { get; } = new Dictionary<int, int>();
    public int GetCounter(int index) =>
        Counters.ContainsKey(index) ? Counters[index] : 0;
    public void IncrementCounter(int index) =>
        Counters[index] = GetCounter(index) + 1;
}
```

复杂的处理器应定义为方法，但对于简单的处理器，这种方法更为简洁。重启 ASP.NET Core 并请求 `http://localhost:5000/pages/blazor`。Reset 按钮从 `Counters` 集合中移除值，而无需依赖组件 `@code` 部分中的方法，如图 33-8 所示。

## 阻止默认事件与事件传播

Blazor 提供了两个属性来改变浏览器中事件的默认行为，如表 33-5 所述。这些属性，其名称格式为事件名后跟冒号和关键字，被称为*参数*。

| 名称 | 描述 |
| --- | --- |
| `@on{event}:preventDefault` | 此参数决定是否触发元素的默认事件。 |
| `@on{event}:stopPropagation` | 此参数决定事件是否传播到其祖先元素。 |

清单 33-15 演示了这些参数的作用以及它们为何有用。

```
@for (int i = 0; i < ElementCount; i++)
{
    int local = i;
    <button @onclick="@(() => IncrementCounter(local))"
            @onclick:preventDefault="EnableEventParams">
        Increment Counter #@(i + 1)
    </button>
    <button @onclick="@(() => Counters.Remove(local))">
        Reset
    </button>
    <div>
        Counter Value: @GetCounter(i)
    </div>
}

<div @onclick="@(() => IncrementCounter(1))">
    <button @onclick="@(() => IncrementCounter(0))"
            @onclick:stopPropagation="EnableEventParams">Propagation Test</button>
</div>

<label>
    <input type="checkbox" @bind="EnableEventParams" />
    Enable Event Parameters
</label>

@code {
    public int ElementCount { get; set; } = 4;
    public Dictionary<int, int> Counters { get; } = new Dictionary<int, int>();
    public int GetCounter(int index) =>
        Counters.ContainsKey(index) ? Counters[index] : 0;
    public void IncrementCounter(int index) =>
        Counters[index] = GetCounter(index) + 1;
    public bool EnableEventParams { get; set; } = false;
}
```

此示例创建了两种浏览器中事件默认行为可能导致问题的场景。第一种是由添加 `form` 元素引起的。默认情况下，包含在表单中的 `button` 元素在被点击时会提交该表单，即使存在 `@onclick` 属性也是如此。这意味着每当点击一个 Increment Counter 按钮时，浏览器都会将表单数据发送到 ASP.NET Core 服务器，服务器将响应 `Blazor.cshtml` Razor 页面的内容。

第二个问题通过一个父元素也定义了事件处理器的元素来演示，如下所示：

```
...
<div @onclick="@(() => IncrementCounter(1))">
    <button @onclick="@(() => IncrementCounter(0))"
...
```

事件在浏览器中经历一个定义良好的生命周期，其中包括沿着祖先元素链向上传递。在示例中，这意味着点击`button`将导致两个计数器被更新，一次由`button`元素的`@onclick`处理器处理，另一次由外层`div`元素的`@onclick`处理器处理。

要查看这些问题，请重启`ASP.NET Core`并请求`http://localhost:5000/pages/blazor`。点击一个`Increment Counter`按钮；你会看到表单被提交，页面基本上被重新加载。点击`Propagation Test`按钮，你会看到两个计数器被更新。图 33-9 展示了这两个问题。

清单 33-15 中的复选框切换了应用表 33-5 所述参数的属性，其效果是表单不会被提交，并且只有按钮元素上的处理器接收到事件。要查看效果，请勾选复选框，然后点击一个`Increment Counter`按钮和`Propagation Test`按钮，将产生如图 33-10 所示的结果。

## 使用数据绑定

事件处理程序和 Razor 表达式可用于在 HTML 元素和 C# 值之间创建双向关系，这对于允许用户进行更改的元素（例如`input`和`select`元素）非常有用。将一个名为`Bindings.razor`的 Razor 组件添加到`Blazor`文件夹中，其内容如清单 33-16 所示。

```
City:

City Value: @City
 City = "Paris")">Paris
 City = "Chicago")">Chicago
@code {
public string? City { get; set; } = "London";
public void UpdateCity(ChangeEventArgs e) {
City = e.Value as string;
}
}
清单 33-16
Blazor 文件夹中 Bindings.razor 文件的内容
```

`@onchange`属性将`UpdateCity`方法注册为`input`元素的`change`事件的处理程序。这些事件使用`ChangeEventArgs`类来描述，该类提供了一个`Value`属性。每次接收到`change`事件时，`City`属性都会使用`input`元素的内容进行更新。

`input`元素的`value`属性在另一个方向上创建了关系，因此当`City`属性的值发生变化时，元素的`value`属性也会随之变化，从而改变显示给用户的文本。要应用新的 Razor 组件，请更改 Razor 页面中的`component`属性，如清单 33-17 所示。

```
@page "/pages/blazor"
Events

清单 33-17
在 Pages 文件夹的 Blazor.cshtml 文件中使用 Razor 组件
```

要查看清单 33-16 中绑定定义的双向关系，请重启`ASP.NET Core`，导航到`http://localhost:5000/pages/blazor`，然后编辑`input`元素的内容。`change`事件仅在`input`元素失去焦点时触发，因此编辑完成后，按 Tab 键或单击`input`元素外部；您将看到通过`div`元素中的 Razor 表达式显示您输入的值，如图 33-11 左侧所示。单击其中一个按钮，`City`属性将更改为`Paris`或`Chicago`，并且所选值将同时由`div`元素和`input`元素显示，如图右侧所示。

![](img/338050_9_En_33_Fig11_HTML.png)

图 33-11

在元素和属性之间创建双向关系

涉及`change`事件的双向关系可以表示为数据绑定，这允许使用单个属性同时配置值和事件，如清单 33-18 所示。

```
City:

City Value: @City
 City = "Paris")">Paris
 City = "Chicago")">Chicago
@code {
public string? City { get; set; } = "London";
//public void UpdateCity(ChangeEventArgs e) {
//    City = e.Value as string;
//}
}
清单 33-18
在 Blazor 文件夹的 Bindings.razor 文件中使用数据绑定
```

`@bind`属性用于指定在触发`change`事件时将更新的属性，并且在该属性更改时将更新`value`属性。清单 33-18 中的效果与清单 33-16 相同，但表达更简洁，并且无需处理程序方法或 lambda 函数来更新属性。

### 更改绑定事件

默认情况下，绑定中使用`change`事件，这为用户提供了合理的响应性，同时不需要服务器进行过多的更新。绑定中使用的事件可以通过使用表 33-6 中描述的属性进行更改。

表 33-6

用于指定事件的绑定属性

| 属性 | 描述 |
| --- | --- |
| `@bind-value` | 此属性用于选择数据绑定的属性。 |
| `@bind-value:event` | 此属性用于选择数据绑定的事件。 |

这些属性用于替代`@bind`，如清单 33-19 所示，但只能与使用`ChangeEventArgs`类表示的事件一起使用。这意味着至少在当前版本中，只能使用`onchange`和`oninput`事件。

```
City:

City Value: @City
 City = "Paris")">Paris
 City = "Chicago")">Chicago
@code {
public string? City { get; set; } = "London";
}
清单 33-19
在 Blazor 文件夹的 Bindings.razor 文件中为绑定指定事件
```

这种属性组合为`City`属性创建了一个绑定，该绑定在触发`oninput`事件时更新，该事件在每次按键后发生，而不仅仅是在`input`元素失去焦点时。要查看效果，请重启`ASP.NET Core`，导航到`http://localhost:5000/pages/blazor`，然后开始在`input`元素中键入内容。`City`属性将在每次按键后更新，如图 33-12 所示。

![](img/338050_9_En_33_Fig12_HTML.png)

图 33-12

更改数据绑定中的事件

### 创建 DateTime 绑定

Blazor 对为`DateTime`属性创建绑定提供了特殊支持，允许使用特定的区域性设置或格式字符串来表达它们。此功能使用表 33-7 中描述的参数进行应用。

表 33-7

DateTime 参数

| 名称 | 描述 |
| --- | --- |
| `@bind:culture` | 此属性用于选择一个`CultureInfo`对象，该对象将用于格式化`DateTime`值。 |
| `@bind:format` | 此属性用于指定一个数据格式字符串，该字符串将用于格式化`DateTime`值。 |

提示

如果您使用了`@bind-value`和`@bind-value:event`属性来选择事件，那么您必须改用`@bind-value:culture`和`@bind-value:format`参数。

清单 33-20 展示了这些属性与`DateTime`属性的使用。

注意

这些示例中使用的格式字符串在[`https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.datetime%253Fview%253Dnet-6.0)中有描述。

```
@using System.Globalization

City:

City Value: @City
 City = "Paris")">Paris
 City = "Chicago")">Chicago

Time:

Time Value: @Time

Culture:

en-US
en-GB
fr-FR

@code {
public string? City { get; set; } = "London";
public DateTime Time { get; set; } = DateTime.Parse("2050/01/20 09:50");
public CultureInfo Culture { get; set; } = CultureInfo.GetCultureInfo("en-us");
}
```

清单 33-20
在 Blazor 文件夹的 `Bindings.razor` 文件中使用 `DateTime` 属性

有三个用于显示相同 `DateTime` 值的输入元素，其中两个已使用表 33-7 中的属性进行了配置。第一个元素已配置了区域性设置和格式字符串，如下所示：

```
...

...
```

`DateTime` 属性使用在 `select` 元素中选择的区域性设置进行显示，并使用显示缩写月份名称和数字日期的格式字符串。第二个 `input` 元素仅指定了区域性设置，这意味着将使用默认的格式字符串。

```

...

...
```

要查看日期的显示方式，请重启 ASP.NET Core，请求 `http://localhost:5000/pages/blazor`，然后使用 `select` 元素选择不同的区域性设置。可用的设置代表美国使用的英语、英国使用的英语以及法国使用的法语。图 33-13 显示了每种设置产生的格式。

![](img/338050_9_En_33_Fig13_HTML.png)

图 33-13

格式化 `DateTime` 值