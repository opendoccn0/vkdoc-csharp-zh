# 10. JavaScript 互操作性

有时确实无法避免使用 `JavaScript`。例如，Blazor 本身就借助 JavaScript 将 Blazor 组件中的更新反映到浏览器的 `DOM` 上。本章将学习如何与 JavaScript 进行互操作，并以此为基础构建一个 Blazor 组件库，该库使用一个流行的开源 JavaScript 库来显示地图。学习本章需要你具备一些基础的 JavaScript 知识。

## 从 C# 调用 JavaScript

浏览器提供了许多你可能想在 Blazor 网站中使用的功能，例如使用浏览器的 `local storage` 来保存一些数据。得益于 Blazor 的 JavaScript 互操作能力，这很容易实现。

### 提供粘合函数

要调用 JavaScript 功能，你首先需要编写一个 JavaScript 粘合函数。我喜欢将这些函数称为粘合函数（这是我自己的命名习惯），因为它们充当了 .NET 与 JavaScript 之间的粘合剂。粘合函数就是普通的 JavaScript 函数。一个 JavaScript 粘合函数可以接受任意数量的参数，前提是这些参数是 `JSON 可序列化` 的（也就是说，只能使用能够转换为 JSON 的类型，包括属性可 JSON 序列化的类）。这是因为参数和返回值需要在 .NET 和 JavaScript 运行时之间以 JSON 格式传递。然后，你需要将此函数添加到 JavaScript 的 `全局作用域` 对象中，在浏览器中即 `window` 对象。稍后你会看到一个例子，请继续阅读。之后，你就可以从 Blazor 组件中调用这个 JavaScript 粘合函数了。

### 使用 IJSRuntime 调用粘合函数

回到 .NET 这边。要从 C# 调用 JavaScript 粘合函数，你需要使用通过依赖注入提供的 .NET `IJSRuntime` 实例。该实例提供了泛型方法 `InvokeAsync<T>`，它接受粘合函数名称及其参数，并返回类型为 `T` 的值，该类型是粘合函数的 .NET 返回类型。如果你的 JavaScript 方法没有返回值，也可以使用 `InvokeVoidAsync` 方法。如果这听起来有些令人困惑，我们马上来看一个例子。

`InvokeAsync` 方法是异步的，以支持所有异步场景，这也是推荐调用 JavaScript 的方式。如果你需要同步调用粘合函数，可以将 `IJSRuntime` 实例向下转换为 `IJSInProcessRuntime`，然后调用其同步方法 `Invoke<T>`。该方法的参数与 `InvokeAsync<T>` 相同，约束也一样。

**不建议**使用同步调用来进行 JavaScript 互操作！服务器端 Blazor 必须使用异步调用，因为调用会通过 SignalR 序列化到客户端。

## 通过互操作在浏览器中存储数据

是时候看一个例子了，我们先从 JavaScript 粘合函数开始。打开提供的 JSInterop 解决方案（或者你可以新建一个 Blazor WebAssembly 项目）。打开 JSInterop 项目下的 `wwwroot` 文件夹，添加一个名为 `scripts` 的子文件夹。在 `scripts` 文件夹中新建一个 JavaScript 文件 `interop.js`，并添加清单 [10-1] 中的粘合函数。这会将 `blazorLocalStorage` 对象添加到全局 `window` 对象中，该对象包含三个粘合函数。通过这些粘合函数，你可以访问浏览器的 `localStorage` 对象，从而在客户端的计算机上存储数据，以便之后访问——即使用户重启了浏览器或计算机，数据依然存在。

```javascript
window.blazorLocalStorage = {
  get: key => key in localStorage ? JSON.parse(localStorage[key]) : null,
  set: (key, value) => { localStorage[key] = JSON.stringify(value); },
  delete: key => { delete localStorage[key]; },
};
```

**清单 10-1**

`blazorLocalStorage` 粘合函数

你的 Blazor 网站需要包含此脚本，因此请打开 `wwwroot` 文件夹下的 `index.html` 文件，在 Blazor 脚本之后添加脚本引用，如清单 [10-2] 所示。

**Visual Studio 提示**

你可以将 `interop.js` 文件从解决方案资源管理器拖放到 `index.html` 文件中，剩下的工作由 Visual Studio 完成。

***清单 10-2.*** 在 HTML 页面中包含脚本引用

![../images/469993_3_En_10_Chapter/469993_3_En_10_Figa_HTML.gif](img/469993_3_En_10_Figa_HTML.gif)

现在让我们来看看如何调用这些 `set` / `get` / `delete` 粘合函数。打开 `Counter.razor` Blazor 组件，将其修改为清单 [10-3] 所示的样子。修改后的 Counter 组件将使用本地存储来记住计数器的上一个值。即使重启浏览器，计数器的值也不会丢失，因为本地存储是持久化的。为此，我们使用了一个 `CurrentCount` 属性，在该属性的 setter 中调用粘合函数来存储最新的值。Counter 组件重写了 `OnInitializedAsync` 方法，通过 `window.blazorLocalStorage.get` 粘合函数从本地存储中获取上次保存的值。由于可能还没有存储任何值，因此我们需要捕获这种情况下抛出的异常。我尝试使用了可为 null 的 `int`，但 `IJSRuntime` 在将 JavaScript 的 `null` 转换为值类型时会报错。

```csharp
@page "/counter"
@inject IJSRuntime js

<h3>Counter</h3>

<p>Current count: @CurrentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
  private int currentCount = 0;

  public int CurrentCount
  {
    get => currentCount;
    set
    {
      if (currentCount != value)
      {
        currentCount = value;
        js.InvokeVoidAsync("blazorLocalStorage.set",
          nameof(CurrentCount), currentCount);
      }
    }
  }

  private void IncrementCount()
  {
    CurrentCount++;
  }

  protected override async Task OnInitializedAsync()
  {
    try
    {
      int c = await js.InvokeAsync<int>(
        "blazorLocalStorage.get", nameof(CurrentCount));
      currentCount = c;
    }
    catch { }
  }
}
```

**清单 10-3**

从 Blazor 组件中调用粘合函数

运行解决方案并修改 Counter 的值。现在刷新浏览器，你会看到 Counter 的上一个值。Counter 现在可以在不同会话间保持状态了！你可以退出浏览器再重新打开，仍然会看到 Counter 显示着上次的值。

## 向 JavaScript 传递引用

有时 JavaScript 需要访问你的某个 HTML 元素。你可以将元素保存在一个 `ElementReference` 中，然后将这个 `ElementReference` 传递给粘合函数。

> **注意**
>
> 切勿使用 JavaScript 互操作来修改 DOM，这会干扰 Blazor 的渲染过程！如果你需要修改浏览器的 DOM，请使用 Blazor 组件。

你应该将这个 `ElementReference` 当作一个不透明的句柄来使用，这意味着你只能将它传递给一个 JavaScript 胶水函数，该函数会将其作为对元素的 JavaScript 引用来接收。你甚至不能把这个 `ElementReference` 传递给另一个组件。这是有意为之的设计，因为每个组件都是独立渲染的，这可能导致 `ElementReference` 指向一个已经不复存在的 DOM 元素。

让我们通过一个使用互操作设置输入元素焦点的例子来看一下。说实话，Blazor 中有一个内置的方法可以实现这一点，但我想将此作为一个简单的示例。请继续阅读，后面我会展示如何在不使用互操作的情况下让输入元素获得焦点。

首先，在 `Counter` 组件的 `@code` 区域中添加一个类型为 `ElementReference` 的属性，如代码清单 10-4 所示。

```
private ElementReference? inputElement;
Listing 10-4
Adding an ElementReference Property
```

然后添加一个带有 `@ref` 属性的输入元素，用来设置 `inputElement` 字段，如代码清单 10-5 所示。我们之前见过 `@ref` 语法；你可以用它来获取对 Blazor 组件的引用，也可以获取对 HTML 元素的引用。

```
Listing 10-5
Setting the inputElement
```

现在再添加一个 JavaScript 文件 `focus.js`，其中包含代码清单 10-6 中的胶水函数。不要忘记将脚本引用添加到 `index.html` 中。

```
window.blazorFocus = {
set: (element) => { element.focus(); }
}
Listing 10-6
Adding the blazorFocus.set Glue Function
```

接下来是“棘手”的部分。Blazor 会创建你的组件，然后调用生命周期方法，例如 `OnInitializedAsync`。如果你在 `OnInitializedAsync` 中调用 `blazorFocus.set` 胶水函数，此时 DOM 尚未更新输入元素，这会导致运行时错误，因为胶水函数将收到一个 `null` 引用。你需要等待 DOM 更新完成，这意味着你应该只在 `OnAfterRender` / `OnAfterRenderAsync` 方法中将 `ElementReference` 传递给胶水函数！

重写 `OnAfterRenderAsync` 方法，如代码清单 10-7 所示。由于渲染已完成，我们可以预期 `inputElement` 已被设置，然后调用 `blazorFocus.set` 胶水函数。但为了安全起见，我会检查 `inputElement` 是否为 `null`。

```
protected override async Task OnAfterRenderAsync(bool firstRender)
{
if (inputElement is not null)
{
await js.InvokeVoidAsync("blazorFocus.set", inputElement);
}
}
Listing 10-7
Passing the ElementReference in OnAfterRenderAsync
```

运行你的解决方案，你应该会看到输入元素自动获得焦点，如图 10-1 所示。

![`../images/469993_3_En_10_Chapter/469993_3_En_10_Fig1_HTML.jpg`](img/469993_3_En_10_Fig1_HTML.jpg)

图 10-1

计数器输入元素自动获得焦点

## 从 JavaScript 调用 .NET 方法

你也可以从 JavaScript 调用 .NET 方法。例如，你的 JavaScript 代码可能想通知组件发生了一些有趣的事情，比如用户在浏览器中点击了什么。或者你的 JavaScript 代码可能想向 Blazor 组件询问它需要的一些数据。你可以调用 .NET 方法，但有若干条件。首先，你的 .NET 方法的参数和返回值必须是 *JSON 可序列化* 的，方法必须是公有的，并且你需要为该方法添加 `JSInvokable` 特性。该方法可以是静态方法或实例方法。

要调用静态方法，你可以使用 JavaScript 的 `DotNet.invokeMethodAsync` 或 `DotNet.invokeMethod` 函数，传入程序集名称、方法名称及其参数。要调用实例方法，你需要将实例包装成 `DotNetObjectRef` 传递给一个 JavaScript 胶水函数，然后该胶水函数可以使用 `DotNetObjectRef` 的 `invokeMethodAsync` 或 `invokeMethod` 函数来调用 .NET 方法，传入 .NET 方法的名称及其参数。如果你希望你的组件能在 Blazor Server 中工作，你需要使用异步函数。

### 添加接受 .NET 实例的胶水函数

让我们继续前面的示例。当你对本地存储进行更改时，存储会触发一个 JavaScript 存储事件，传递旧值和新值（以及更多信息）。这使你可以注册其他浏览器标签页或窗口中的更改，并用它来更新页面上 localStorage 中的最新数据。

打开前面示例中的 `interop.js`，添加一个 `watch` 函数，如代码清单 10-8 所示。`watch` 函数接受一个 `DotNetObjectRef` 实例的引用，并在存储发生变化时调用该实例上的 `UpdateCounter` 方法。你可以通过注册 JavaScript 的 `storage` 事件来检测存储的变化。

```
window.blazorLocalStorage = {
get: key => key in localStorage ? JSON.parse(localStorage[key]) : null,
set: (key, value) => { localStorage[key] = JSON.stringify(value); },
delete: key => { delete localStorage[key]; },
watch: async (instance) => {
window.addEventListener('storage', (e) => {
instance.invokeMethodAsync('UpdateCounter');
});
}
};
Listing 10-8
The watch Function Allows You to Register for Local Storage Changes
```

当任何人或任何事物更改此网页的本地存储时，浏览器会触发 `storage` 事件，然后我们的 JavaScript 互操作将调用我们 C# Blazor 组件中的 `UpdateCounter` 方法（我们接下来将实现它）。

现在该添加 `UpdateCounter` 方法了。打开 `Counter.razor`，在 `@code` 区域中添加 `UpdateCounter` 方法，如代码清单 10-9 所示。

```
[JSInvokable]
public async Task UpdateCounter()
{
int c = await js.InvokeAsync("blazorLocalStorage.get", nameof(CurrentCount));
currentCount = c;
this.StateHasChanged();
}
Listing 10-9
The UpdateCounter Method
```

此方法会触发 UI 使用 `CurrentCounter` 的最新值进行更新。请注意，此方法遵循 .NET 的 *异步模式*，返回一个 `Task` 实例，因为 JavaScript 互操作将使用代码清单 10-8 中的 `invokeMethodAsync` 函数异步调用它。为了完善这个示例，请添加代码清单 10-10 中所示的 `OnAfterRenderAsync` 生命周期方法。`OnAfterRenderAsync` 方法将 `Counter` 组件的 `this` 引用包装在 `DotNetObjectRef` 中，并将其传递给 `blazorLocalStorage.watch` 胶水函数。

```
protected override async Task OnAfterRenderAsync(
bool firstRender)
{
if (inputElement is not null)
{
await js.InvokeVoidAsync("blazorFocus.set", inputElement);
}
var objRef = DotNetObjectReference.Create(this);
await js.InvokeVoidAsync("blazorLocalStorage.watch", objRef);
}
Listing 10-10
The OnAfterRenderAsync Method
```

要实际体验，请在您的网站上并排打开两个浏览器标签页。当您在一个标签页中更改值时，另一个标签页应自动更新为相同的值！您可以像我们这里所做的那样，用它来在同一浏览器的两个标签页之间进行通信。

### 使用服务进行互操作

前面的示例并不是我推荐的使用 JavaScript 进行互操作的方式，因为我们的组件与`IJSRuntime`紧密耦合。有一个更好的方法，那就是将`IJSRuntime`代码封装在一个`service`中。这样可以隐藏与 JavaScript 交互的所有繁琐细节，并便于维护。在未来的 Blazor 版本中，某些功能可能直接内置，届时我们只需更新服务实现即可。服务在单元测试期间也很容易被替换。

## 构建 LocalStorage 服务

在客户端项目中添加一个新的 Services 文件夹。在此文件夹内添加一个新接口，命名为`ILocalStorage`，并向其中添加代码清单 10-11 中的三个方法。

```csharp
using System.Threading.Tasks;
namespace JSInterop.Services
{
public interface ILocalStorage
{
ValueTask<T> GetProperty<T>(string propName);
ValueTask SetProperty<T>(string propName, T value);
ValueTask WatchAsync<T>(T instance) where T : class;
}
}
```

代码清单 10-11

构建`ILocalStorage`服务接口

这些方法与`interop.js`中的胶水函数相对应。

现在在同一 Services 文件夹中添加一个新类，命名为`LocalStorage`。该类应实现`ILocalStorage`接口，如代码清单 10-12 所示。看到这个类是如何隐藏执行 JavaScript 互操作的所有细节了吗？而且这还只是一个简单的例子！

```csharp
using Microsoft.AspNetCore.Components;
using Microsoft.JSInterop;
using System.Threading.Tasks;
namespace JSInterop.Services
{
public class LocalStorage : ILocalStorage
{
private readonly IJSRuntime js;
public LocalStorage(IJSRuntime js)
{
this.js = js;
}
public ValueTask<T> GetProperty<T>(string propName)
=> js.InvokeAsync<T>("blazorLocalStorage.get", propName);
public ValueTask SetProperty<T>(string propName, T value)
=> js.InvokeVoidAsync("blazorLocalStorage.set", propName, value);
public ValueTask WatchAsync<T>(T instance) where T : class
=> js.InvokeVoidAsync("blazorLocalStorage.watch",
DotNetObjectReference.Create(instance));
}
}
```

代码清单 10-12

实现`LocalStorage`服务类

组件将通过`依赖注入`获取此服务，因此请将其添加为`单例`，如代码清单 10-13 所示。

```csharp
using JSInterop.Services;
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
namespace JSInterop
{
public class Program
{
public static async Task Main(string[] args)
{
var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");
builder.Services
.AddScoped(sp => new HttpClient
{
BaseAddress =
new Uri(builder.HostEnvironment.BaseAddress)
});
builder.Services
.AddSingleton<ILocalStorage, LocalStorage>();
await builder.Build().RunAsync();
}
}
}
```

代码清单 10-13

在依赖注入中注册`LocalStorage`服务

回到 Counter 组件，将对`IJSRuntime`（通过`blazorLocalStorage`调用）的每次调用替换为`LocalStorage`服务。首先添加`ILocalStorage`服务的注入指令，如代码清单 10-14 所示。

```csharp
@page "/counter"
@inject JSInterop.Services.ILocalStorage localStorage
```

代码清单 10-14

将`ILocalStorage`服务注入到 Counter 组件中

现在来看`OnInitialiazedAsync`方法，我们从 local storage 中获取值。将`IJSRuntime`调用替换为`LocalStorage`调用，如代码清单 10-15 所示。

```csharp
protected override async Task OnInitializedAsync()
{
try
{
await localStorage.WatchAsync(this);
int c = await localStorage
.GetProperty<int>(nameof(CurrentCount));
currentCount = c;
}
catch { }
}
```

代码清单 10-15

实现`OnInitializedAsync`

对代码清单 10-16 中的`UpdateCounter`方法也做同样的处理。

```csharp
[JSInvokable]
public async Task UpdateCounter()
{
int c = await localStorage
.GetProperty<int>(nameof(CurrentCount));
currentCount = c;
this.StateHasChanged();
}
```

代码清单 10-16

使用`LocalStorage`服务的`UpdateCounter`方法

更新`CurrentCount`属性的 setter，如代码清单 10-17 所示。

```csharp
private int currentCount = 0;
public int CurrentCount
{
get => currentCount;
set
{
if (currentCount != value)
{
currentCount = value;
localStorage
.SetProperty(nameof(CurrentCount), currentCount);
}
}
}
```

代码清单 10-17

记住计数器的值

最后，更新`OnAfterRenderAsync`方法，如代码清单 10-18 所示。该方法现在也使用内置的`FocusAsync`方法来设置输入框的焦点。无需 JavaScript 互操作。此方法需要您添加一个`@using`语句，因为`FocusAsync`是一个扩展方法：

```csharp
private ElementReference inputElement = default!;
protected override async Task OnAfterRenderAsync(bool firstRender)
{
if (firstRender)
{
await inputElement.FocusAsync();
}
}
```

代码清单 10-18

Counter 组件的`OnAfterRenderAsync`方法

```csharp
@using Microsoft.AspNetCore.Components
```

这并不难，对吧？

## 使用模块动态加载 JavaScript

我们的应用程序已经添加了一些 JavaScript，并将其添加到了`index.html`页面中。这意味着即使我们不使用它（因为没有人点击 Counter 链接），我们的 JavaScript 也会被下载。这并不好。此外，我们的 JavaScript 还会在 JavaScript 的`window`对象上添加另一个标识符。这同样不好，因为另一个组件可能会意外地选择相同的名称。在此，我们将研究如何使用模块动态下载 JavaScript，只在需要时才下载。

### 使用 JavaScript 模块

早期使用 JavaScript 是为了实现小而直接的功能。后来 JavaScript 的使用开始爆炸式增长，导致程序变得复杂且难以维护。从那时起，人们尝试在 JavaScript 中引入“库”，以便将其包含在程序中。如今，JavaScript 拥有一个模块机制，我们可以在 Blazor 中使用它。您可以将 JavaScript 模块比作.NET 库，可以动态加载。在我们一直在构建的当前 JSInterop Blazor 应用程序中，复制`interop.js`文件，将其命名为`localstorage.js`，并修改为如代码清单 10-19 所示。我们不是将`get`、`set`和`watch`函数添加到全局`window`对象，而是使用 JavaScript 模块`导出`这些函数（类似于 C#中使用`public`关键字使类在库外部可用）。模块还充当命名空间，使`get`、`set`和`watch`函数相对于模块，从而不会污染全局 JavaScript`window`对象。

```javascript
let get = key => key in localStorage ? JSON.parse(localStorage[key]) : null;
let set = (key, value) => { localStorage[key] = JSON.stringify(value); };
let watch = async (instance) => {
window.addEventListener('storage', (e) => {
instance.invokeMethodAsync('UpdateCounter');
});
};
export { get, set, watch };
```

代码清单 10-19

localStorage JavaScript 模块

### 将模块加载到 Blazor 服务中

一旦模块准备就绪，我们就可以使用`IJSRuntime`实例将其导入到 Blazor 组件或服务中。它的工作方式与任何其他 JavaScript 互操作类似，都使用`InvokeAsync<T>`方法，但这次我们使用`IJSObjectReference`类型作为`T`，调用由 Blazor 提供的`import`函数。

## 为 PizzaPlace 添加地图

许多实体店会使用地图来向人们展示其所在位置。如果能用地图来装点 PizzaPlace 应用，显示你当前的位置以及 PizzaPlace 餐厅的位置，那岂不是很好？接下来我们就来做这件事。

### 选择地图 JavaScript 库

我们将使用哪个地图库？有很多 JavaScript 库可供选择，例如 Google 地图、Bing 地图等。作者有特权选择地图库，我选择了 Leaflet 开源库，它轻量级、具有众多自定义选项，并被一些领先公司使用，如 GitHub、Flickr、Etsy 和 Facebook。你可以在 [`https://leafletjs.com`](https://leafletjs.com) 找到该库的网站。

### 添加 Leaflet 库

打开`index.html`页面，并像清单 10-24 那样添加 Leaflet 样式和 JavaScript 脚本。最简单的方法是从 Leaflet 快速入门页面 [`https://leafletjs.com/examples/quick-start/`](https://leafletjs.com/examples/quick-start/) 复制这些内容。这样做也能确保你使用最新版本（但需承担可能发生破坏性变更的风险）。

`清单 10-24.` 添加 Leaflet 库

![../images/469993_3_En_10_Chapter/469993_3_En_10_Figb_HTML.gif](img/469993_3_En_10_Figb_HTML.gif)

![../images/469993_3_En_10_Chapter/469993_3_En_10_Figc_HTML.gif](img/469993_3_En_10_Figc_HTML.gif)

> `注意：` 我们使用 `子资源完整性（SRI）检查` 来下载这个库，以确保我们使用的是正确的库。最近，英国航空公司（BA）遭到黑客攻击（[`https://gbhackers.com/british-airways-hacked/`](https://gbhackers.com/british-airways-hacked/)），超过 38 万张支付卡信息被泄露。那么这是如何发生的？假设 BA 使用了某个外部 JavaScript 库。如果黑客能够篡改这个外部源，并在库中添加自己的代码，那么窃取用户在网站上输入的任何信息都轻而易举。那么如何避免这种攻击？`子资源完整性（SRI）检查` 会向 `<script>` 标签添加一个哈希值（文件的校验和），这样如果外部源被修改，浏览器就会拒绝加载和执行它。

### 构建 Leaflet 地图 Razor 库

你可以在许多应用中使用地图，因此我认为将其构建为一个 Razor 库是很有意义的。你可以找到提供地图组件的 Blazor 组件库（例如 [`https://github.com/fis-sst/BlazorMaps`](https://github.com/fis-sst/BlazorMaps)），但在这里我们将自行构建一个作为练习。在解决方案中添加一个新的 Razor 类库，并将其命名为`Leaflet.Map`。

删除该项目中除`_Imports.razor`文件和`wwwroot`文件夹之外的所有文件。在`wwwroot`中添加一个新的`map.js` JavaScript 文件，如清单 10-25 所示。为了减少输入（和拼写错误），建议你从提供的源代码中复制。

```javascript
let showOrUpdate = (elementId, zoom, markers) => {
let elem = document.getElementById(elementId);
if (!elem) {
throw new Error('No element with ID ' + elementId);
}
// Initialize map if needed
if (!elem.map) {
elem.map = L.map(elementId).setView([50.88022, 4.29660], zoom);
L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=***ACCESSTOKEN***', {
attribution: 'Map data &copy; OpenStreetMap contributors, Imagery © Mapbox',
maxZoom: 18,
id: 'mapbox/streets-v11',
tileSize: 512,
zoomOffset: -1,
accessToken: '***ACCESSTOKEN***'
}).addTo(elem.map);
}
export { showOrUpdate };
```

清单 10-25

地图 JavaScript 模块

要完成清单 10-25，我们还需要做一件事。那就是`ACCESSTOKEN`占位符，你需要用自己的令牌替换它，我们接下来就会做。

### 在地图提供商处注册

Leaflet 将从地图提供商下载其地图，这里我们将使用 `MapBox`，你可以在开发中免费使用。你可以在 [`www.mapbox.com/maps`](http://www.mapbox.com/maps) 找到他们的网站。你需要在该网站注册以获取访问令牌。注册后，你应该进入自己的账户并创建一个访问令牌。复制该令牌，并在清单 10-25 中（两处）将`ACCESSTOKEN`替换为你的令牌。

### 创建地图组件

现在，向`Leaflet.Map`库项目中添加一个新的 Razor 组件，并将其命名为`Map`。如代码清单 10-26 所示实现该组件。该组件使用一个`div`元素，Leaflet 会将其替换为地图。这个`div`需要一个唯一的`id`，我们使用 .NET 中的`Guid`类型生成，并设置其`style`以填充父元素。代码清单 10-25 中的 JavaScript 模块使用该`id`从 DOM 中获取`div`：

```
let elem = document.getElementById(elementId);
```

然后，`Map` 组件使用指向 `wwwroot` 中静态 `map.js` 资源的路径来加载 `map.js` 模块。此操作只需执行一次，因此我们在 `OnInitializedAsync` 方法中完成。最后，当 `Map` 组件渲染完成后，我们在 `OnAfterRenderAsync` 方法中通过自定义模块调用 Leaflet 库。但由于 `OnInitializedAsync` 方法尚未执行完毕，我们需要检查模块是否已加载。当 `OnInitializedAsync` 方法完成后，组件会再次渲染，随后 `showOrUpdate` JavaScript 方法将被调用。

```
@using Microsoft.JSInterop
@inject IJSRuntime JSRuntime

@code {
string elementId = $"map-{Guid.NewGuid().ToString("D")}";
[Parameter] public double Zoom { get; set; } = 17.0;
private IJSObjectReference leaflet;
protected override async Task OnInitializedAsync()
{
leaflet = await JSRuntime.InvokeAsync<IJSObjectReference>("import", "./_content/Leaflet.Map/map.js");
}
protected async override void OnAfterRender(bool firstRender)
{
if (leaflet is not null)
{
await leaflet.InvokeVoidAsync("showOrUpdate", elementId, Zoom/*, Markers*/);
}
}
}
```

代码清单 10-26 `Map` 组件

## 使用 `Map` 组件

在 `PizzaPlace.Client` 项目中，添加对 `Leaflet.Map` 组件库的项目引用。

在 `PizzaPlace.Client` 项目的 `_Imports.razor` 文件中添加 `@using Leaflet.Map`，如代码清单 10-27 所示。这将方便使用该库。

```
@using System.Net.Http
@using System.Net.Http.Json
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.AspNetCore.Components.WebAssembly.Http
@using Microsoft.JSInterop
@using PizzaPlace.Client
@using PizzaPlace.Client.Shared
@using PizzaPlace.Shared
@using Leaflet.Map
```

代码清单 10-27 在 `_Imports.razor` 中添加 `@using`

打开 `Index.razor`，在 `CustomerEntry` 组件下方添加 `Map` 组件，如代码清单 10-28 所示。我们还需要设置 `Zoom` 参数，实践中发现将 `Zoom` 设为 17 足以显示道路等位置细节。您可以根据需要自行尝试调整该参数。

```
代码清单 10-28
添加 Map 组件
```

在客户端项目的 `Pages` 文件夹中新建一个名为 `Index.razor.css` 的文件，并添加地图类样式，如代码清单 10-29 所示。

```
.map {
width: 550px;
height: 550px;
}
```

代码清单 10-29 为地图容器设置样式

运行 `PizzaPlace` 应用程序。您应该会看到如图 10-2 所示的地图。如图所示，地图显示了笔者工作地点的位置。您也可以根据需要，将代码清单 10-25 中的坐标修改为您居住或工作的地点。

![../images/469993_3_En_10_Chapter/469993_3_En_10_Fig2_HTML.png](img/469993_3_En_10_Fig2_HTML.png)

图 10-2 显示位置的地图

## 向地图添加标记

仅显示地图是不够的。让我们添加一些标记来显示 `PizzaPlace` 的位置和您的位置。首先，向 `Leaflet.Map` 项目中添加一个名为 `Marker` 的新类，如代码清单 10-30 所示。该类将序列化为 Leaflet 库使用的 JavaScript 对象。在 Leaflet 库网站上，您可以找到有关添加圆形、多边形和弹出窗口的更多信息。由于与标记非常相似，我们在此不展开。

```
namespace Leaflet.Map
{
public class Marker
{
public string Description { get; set; }
public double X { get; set; }
public double Y { get; set; }
public bool ShowPopup { get; set; }
}
}
```

代码清单 10-30 `Marker` 类

向 `Map` 组件添加一个名为 `Markers` 的新参数，如代码清单 10-31 所示。

```
[Parameter] public List Markers { get; set; }
= new List();
```

代码清单 10-31 `Map` 组件的 `Markers` 参数

更新 `showOrUpdate` 方法以传递 `Markers` 参数，如代码清单 10-32 所示。

```
protected async override void OnAfterRender(bool firstRender)
{
if (leaflet is not null)
{
await leaflet.InvokeVoidAsync("showOrUpdate", elementId, Zoom, Markers);
}
}
```

代码清单 10-32 将 `Markers` 参数传递给 JavaScript

目前我们的 JavaScript 尚未对这些标记执行任何操作，因此我们需要更新 JavaScript 模块。更新 `map.js` 文件，如代码清单 10-33 所示。代码量较大，建议从提供的源码中复制。别忘了更新 `***ACCESSTOKEN***` 占位符。
```

# 代码清单 10-33 更新后的 `map.js` 模块

```javascript
let showOrUpdate = (elementId, zoom, markers) => {
let elem = document.getElementById(elementId);
if (!elem) {
throw new Error('No element with ID ' + elementId);
}
// 如需则初始化地图
if (!elem.map) {
elem.map = L.map(elementId).setView([50.88022, 4.29660], zoom);
elem.map.addedMarkers = [];
L.tileLayer('https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=***ACCESSTOKEN***', {
attribution: 'Map data &copy; OpenStreetMap contributors, Imagery © Mapbox',
maxZoom: 18,
id: 'mapbox/streets-v11',
tileSize: 512,
zoomOffset: -1,
accessToken: '***ACCESSTOKEN***'
}).addTo(elem.map);
}
// 添加标记
let map = elem.map;
if (map.addedMarkers.length !== markers.length) {
// 标记数量发生变化，重置
map.addedMarkers.forEach(marker => marker.removeFrom(map));
map.addedMarkers = markers.map(m => {
return L.marker([m.y, m.x]).bindPopup(m.description).addTo(map);
});
// 自动适配视图
var markersGroup = new L.featureGroup(map.addedMarkers);
map.fitBounds(markersGroup.getBounds().pad(0.3));
// 显示适用的弹出窗口。需要在视图自动适配后才能执行。
markers.forEach((marker, index) => {
if (marker.showPopup) {
map.addedMarkers[index].openPopup();
}
});
} else {
// 标记数量相同，更新位置/文本，不改变视图范围
markers.forEach((marker, index) => {
animateMarkerMove(
map.addedMarkers[index].setPopupContent(marker.description),
marker,
4000);
});
}
};
let animateMarkerMove = (marker, coords, durationMs) => {
if (marker.existingAnimation) {
cancelAnimationFrame(marker.existingAnimation.callbackHandle);
}
marker.existingAnimation = {
startTime: new Date(),
durationMs: durationMs,
startCoords: { x: marker.getLatLng().lng, y: marker.getLatLng().lat },
endCoords: coords,
callbackHandle: window.requestAnimationFrame(() => animateMarkerMoveFrame(marker))
};
}
let animateMarkerMoveFrame = (marker) => {
var anim = marker.existingAnimation;
var proportionCompleted = (new Date().valueOf() - anim.startTime.valueOf()) / anim.durationMs;
var coordsNow = {
x: anim.startCoords.x + (anim.endCoords.x - anim.startCoords.x) * proportionCompleted,
y: anim.startCoords.y + (anim.endCoords.y - anim.startCoords.y) * proportionCompleted
};
marker.setLatLng([coordsNow.y, coordsNow.x]);
if (proportionCompleted < 1) {
marker.existingAnimation.callbackHandle = window.requestAnimationFrame(() => animateMarkerMoveFrame(marker));
}
}
export { showOrUpdate };
```

现在，让我们为我们 `PizzaPlace` 应用添加一些标记。在 `Index.razor` 组件中新增一个列表，如代码清单 10-34 所示。你可以随意将坐标更新为离你较近的位置。

# 代码清单 10-34 添加一些标记

```csharp
private List<Marker> Markers = new List<Marker> {
    new Marker {
        X = 4.29660,
        Y = 50.88022,
        Description = "Pizza Place" },
    new Marker {
        X = 4.27638,
        Y = 50.87136,
        Description = "You",
        ShowPopup = true },
};
```

将此列表数据绑定到 `Map` 组件的 `Markers` 参数，如代码清单 10-35 所示。

# 代码清单 10-35 将标记传递给 `Map` 组件

构建并运行 `PizzaPlace` 应用。现在你应该能看到地图上的标记，如图 10-3 所示。点击标记时，会显示一个弹出框。

![../images/469993_3_En_10_Chapter/469993_3_En_10_Fig3_HTML.png](img/469993_3_En_10_Fig3_HTML.png)

图 10-3 地图显示标记

### 小结

在本章中，你了解了如何使用 `IJSRuntime.InvokeAsync<T>` 方法从 Blazor 组件调用 JavaScript。这需要你先注册一个 JavaScript 胶水函数，将该函数添加到浏览器的 `window` 全局对象中；或者你也可以暴露一个 JavaScript 模块，然后动态加载该模块。

你可以从 JavaScript 调用 .NET 的静态方法或实例方法。首先，为 .NET 方法添加 `JSInvokable` 特性。如果是静态方法，则使用 JavaScript 的 `DotNet.invokeMethodAsync` 函数（若调用是同步的，则使用 `DotNet.invokeMethod`），并传入程序集名称、方法名称及其参数。如果是实例方法，需要将 .NET 实例包装在 `DotNetObjectRef` 中传递给胶水函数，然后胶水函数可以使用 `invokeMethodAsync` 方法，并传入方法名称及其参数来调用该方法。

最后，通过向 `PizzaPlace` 应用添加地图来应用所学知识。你构建了一个 Blazor 组件库，该库使用 JavaScript 模块调用 Leaflet 库，并添加了一个类来传递地图标记。

何时应该使用 JavaScript 互操作？每当需要使用 WebAssembly 不支持的浏览器功能（例如本地存储或地理位置 API）时，你就必须借助 JavaScript 互操作。有很多热心的开发者已经完成了相关工作，并以 Blazor 组件库的形式提供实现，这能为你节省大量时间。所以，先在网上搜索一下吧！