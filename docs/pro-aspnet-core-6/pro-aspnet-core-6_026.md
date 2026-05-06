# 理解基本的 Razor 组件特性

既然我已经演示了如何使用 Blazor 以及它的工作原理，现在是时候回到基础，介绍 Razor 组件提供的特性了。尽管上一节中的示例展示了如何使用 Blazor 重现标准的 ASP.NET Core 特性，但还有更多可用的特性。

## 理解 Blazor 事件和数据绑定

事件允许 Razor 组件响应用户交互，Blazor 使用持久的 HTTP 连接将事件的详细信息发送到服务器，以便在服务器上进行处理。要查看 Blazor 事件的实际效果，请在 `Blazor` 文件夹中添加一个名为 `Events.razor` 的 Razor 组件，其内容如清单 33-10 所示。

```
Increment
计数器值: @Counter

@code {
public int Counter { get; set; } = 1;
public void IncrementCounter(MouseEventArgs e) {
Counter++;
}
}
```

你可以通过向 HTML 元素添加属性来注册事件处理程序，该属性的名称是 `@on`，后跟事件名称。在示例中，我为 `button` 元素生成的 `click` 事件设置了一个处理程序，如下所示：

```
...
Increment
...
```

分配给该属性的值是在事件触发时将调用的方法的名称。该方法可以定义一个可选参数，该参数是 `EventArgs` 类的实例或从 `EventArgs` 派生的类，用于提供有关事件的附加信息。

对于 `onclick` 事件，处理程序方法接收一个 `MouseEventArgs` 对象，该对象提供附加详细信息，例如点击的屏幕坐标。表 33-4 列出了事件描述事件及其对应的事件。

**表 33-4** EventArgs 类及其表示的事件

| 类 | 事件 |
| --- | --- |
| `ChangeEventArgs` | `onchange`, `oninput` |
| `ClipboardEventArgs` | `oncopy`, `oncut`, `onpaste` |
| `DragEventArgs` | `ondrag`, `ondragend`, `ondragenter`, `ondragleave`, `ondragover`, `ondragstart`, `ondrop` |
| `ErrorEventArgs` | `onerror` |
| `FocusEventArgs` | `onblur`, `onfocus`, `onfocusin`, `onfocusout` |
| `KeyboardEventArgs` | `onkeydown`, `onkeypress`, `onkeyup` |
| `MouseEventArgs` | `onclick`, `oncontextmenu`, `ondblclick`, `onmousedown`, `onmousemove`, `onmouseout`, `onmouseover`, `onmouseup`, `onmousewheel`, `onwheel` |
| `PointerEventArgs` | `ongotpointercapture`, `onlostpointercapture`, `onpointercancel`, `onpointerdown`, `onpointerenter`, `onpointerleave`, `onpointermove`, `onpointerout`, `onpointerover`, `onpointerup` |
| `ProgressEventArgs` | `onabort`, `onload`, `onloadend`, `onloadstart`, `onprogress`, `ontimeout` |
| `TouchEventArgs` | `ontouchcancel`, `ontouchend`, `ontouchenter`, `ontouchleave`, `ontouchmove`, `ontouchstart` |
| `EventArgs` | `onactivate`, `onbeforeactivate`, `onbeforecopy`, `onbeforecut`, `onbeforedeactivate`, `onbeforepaste`, `oncanplay`, `oncanplaythrough`, `oncuechange`, `ondeactivate`, `ondurationchange`, `onemptied`, `onended`, `onfullscreenchange`, `onfullscreenerror`, `oninvalid`, `onloadeddata`, `onloadedmetadata`, `onpause`, `onplay`, `onplaying`, `onpointerlockchange`, `onpointerlockerror`, `onratechange`, `onreadystatechange`, `onreset`, `onscroll`, `onseeked`, `onseeking`, `onselect`, `onselectionchange`, `onselectstart`, `onstalled`, `onstop`, `onsubmit`, `onsuspend`, `ontimeupdate`, `onvolumechange`, `onwaiting` |

Blazor JavaScript 代码在事件触发时接收该事件，并通过持久的 HTTP 连接将其转发到服务器。处理程序方法被调用，组件的状态随之更新。组件视图部分生成的内容的任何更改都将发送回 JavaScript 代码，JavaScript 代码将更新浏览器显示的内容。

在示例中，`click` 事件将由 `IncrementCounter` 方法处理，该方法会更改 `Counter` 属性的值。`Counter` 属性的值包含在组件渲染的 HTML 中，因此 Blazor 将更改发送到浏览器，以便 JavaScript 代码可以更新向用户显示的 HTML 元素。要显示 `Events` 组件，请替换 `Pages` 文件夹中 `Blazor.cshtml` 文件的内容，如清单 33-11 所示。

```
@page "/pages/blazor"
Events
```

清单 33-11 更改了组件元素的 `type` 属性，并移除了自定义 JavaScript 以及我在上一个示例中用于标记元素的 `button` 元素。重启 ASP.NET Core 并请求 `http://localhost:5000/pages/blazor` 以查看新组件。点击 Increment 按钮，`click` 事件将被 Blazor JavaScript 代码接收并发送到服务器，由 `IncrementCounter` 方法进行处理，如图 33-6 所示。

## 处理来自多个元素的事件

为了避免代码重复，来自多个元素的事件可以由单个处理程序方法接收，如清单 33-12 所示。

```
 IncrementCounter(e, 0))">
递增计数器 #1

计数器值: @Counter[0]

IncrementCounter(e, 1))">
递增计数器 #2

计数器值: @Counter[1]

@code {
public int[] Counter { get; set; } = new int[] { 1, 1 };
public void IncrementCounter(MouseEventArgs e, int index) {
Counter[index]++;
}
}
```

Blazor 事件属性可以与 lambda 函数一起使用，这些函数接收 `EventArgs` 对象并使用附加参数调用处理程序方法。在此示例中，我为 `IncrementCounter` 方法添加了一个 `index` 参数，用于确定应更新哪个计数器值。该参数的值在 `@onclick` 属性中定义，如下所示：

```
...
 IncrementCounter(e, 0))">
...
```

当元素以编程方式生成时，也可以使用此技术，如清单 33-13 所示。在此示例中，我使用 `@for` 表达式生成元素，并使用循环变量作为处理程序方法的参数。我还从处理程序方法中移除了未使用的 `EventArgs` 参数。

### 避免处理程序方法名称陷阱

指定事件处理程序方法时最常见的错误是包含括号，如下所示：

```
...
...
```



