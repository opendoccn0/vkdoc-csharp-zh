# 9. 单页应用与路由

Blazor 是一个用于构建*单页应用*（SPA）的 .NET 框架，就像你可以使用 Angular、React 和 Vue.js 等流行的 JavaScript 框架一样。那么什么是*单页应用*？在本章中，你将使用路由在 SPA 的不同部分之间跳转，并在不同组件之间传递数据。

## 什么是单页应用？

在 Web 发展初期，只有静态页面。*静态页面* 是服务器上的一个 HTML 文件，当浏览器请求时会将该文件发送回浏览器。此时，服务器实际上只是一个文件服务器，向浏览器返回 HTML 页面。浏览器负责渲染 HTML。那时，与浏览器的唯一交互就是你可以点击链接（`<a>` 锚点 HTML 元素）从服务器获取另一个页面。

后来出现了动态页面。当浏览器请求*动态页面*时，服务器会运行一个程序在内存中构建 HTML，然后将 HTML 发送回浏览器（这个 HTML 不会保存到磁盘；当然，服务器可以将生成的 HTML 存入缓存以便后续快速检索，这也称为*输出缓存*）。动态页面的灵活性在于，同一段代码可以通过从数据库检索数据并用它来构建页面，从而生成成千上万不同的页面。像 [亚马逊](http://amazon.com) 这样的许多商业网站都采用了这种技术。但这里仍存在可用性问题。每次用户点击链接时，服务器都必须从头生成下一个页面，并将其发送给浏览器进行渲染。这会导致明显的等待时间，而且浏览器会重新渲染整个页面。

1995 年，*布兰登·艾克* 发明了 *JavaScript*（如今称为 ECMAScript），以便在浏览器中实现简单的交互。网页开始使用 JavaScript，在用户与 UI 交互时获取页面的部分内容。这项技术的早期示例之一是微软的 *Outlook Web 应用*。这个 Web 应用的外观和操作体验类似于桌面应用 Outlook，支持你期望从桌面应用获得的所有用户交互。谷歌的 Gmail 是另一个例子。它们现在被称为单页应用。SPA 包含网页的多个区域，这些区域会根据用户交互在运行时被替换。如果你点击一封邮件，页面的主区域会被替换为邮件视图；如果你点击收件箱，主区域会被替换为邮件列表；等等。

## 单页应用

SPA 是一种 Web 应用，它会在不重新加载整个页面的情况下替换 UI 的特定部分。SPA 使用 JavaScript 实现对浏览器控件树（也称为文档对象模型，DOM）的操作，而且大多数 SPA 由一个固定的 UI 和一个占位符元素组成，占位符中的内容会根据用户点击的位置被覆盖。使用 SPA 的主要优势之一是你可以让 SPA 具有状态。这意味着你可以将应用加载的信息保留在内存中，就像构建桌面应用一样。在本章中，你将看到一个使用 Blazor 构建的 SPA 示例。

## 布局组件

我们先来看 SPA 的固定部分。每个 Web 应用都包含一些在每个页面上都能找到的 UI 元素，例如页眉、页脚、版权信息、菜单等。将这些元素复制粘贴到每个页面会非常繁琐，而且如果其中某个元素需要更改，则需要更新每一个页面。开发人员不喜欢这样做，因此每个用于构建网站的框架都有相应的解决方案。例如，ASP.NET WebForms 使用母版页，ASP.NET MVC 使用布局页。Blazor 也有一种称为*布局组件*的机制。

### 使用 Blazor 布局组件

布局组件就是 Blazor 组件。普通组件能做的任何事情，布局组件都能做，比如依赖注入、数据绑定和嵌套其他组件。唯一区别在于布局组件必须继承自 `LayoutComponentBase` 类。

`LayoutComponentBase` 类在 `ComponentBase` 的基础上增加了一个 `Body` 属性，如代码清单 9-1 所示。

```
namespace Microsoft.AspNetCore.Components
{
    public abstract class LayoutComponentBase : ComponentBase
    {
        [Parameter]
        public RenderFragment? Body { get; set; }
    }
}
```

代码清单 9-1 `LayoutComponentBase` 类（简化版）

如代码清单 9-1 所示，`LayoutComponentBase` 类继承自 `ComponentBase` 类。这就是为什么它能做和普通组件一样的事情。

让我们来看一个布局组件的示例。打开本章附带的代码中的 `SinglePageApplications` 解决方案。然后，查看 `SPA.Client` 的 Shared 文件夹下的 `MainLayout.razor` 组件，如代码清单 9-2 所示。由于布局组件会被多个组件使用，将其放在 Shared 文件夹中是合理的，尽管没有技术要求必须这样做。

```
@inherits LayoutComponentBase

<div class="sidebar">
    <a href="/">关于</a>
</div>
<div class="main">
    <div class="content px-4">
        @Body
    </div>
</div>
```

代码清单 9-2 来自模板的 `MainLayout.razor`

在第一行，`MainLayout` 组件声明它继承自 `LayoutComponentBase`。然后你会看到一个 `sidebar` 和一个 `main <div>` 元素，其中 `main` 元素数据绑定到了继承的 `Body` 属性。任何使用这个布局组件的组件最终都会被放置在 `@Body` 属性的位置，也就是 `<div class="content px-4">` 内部。

在图 9-1 中，你可以看到左侧的侧边栏（包含指向此单页应用不同组件的链接）以及右侧的主区域，主区域中的 `@Body` 用黑色矩形（我添加到图中的）突出显示。点击侧边栏中的“Home”、“Counter”或“Fetch Data”链接时，`Body` 属性会被替换为选中的组件，从而在不需要重新加载整个页面的情况下更新 UI。

![../images/469993_3_En_9_Chapter/469993_3_En_9_Fig1_HTML.jpg](img/469993_3_En_9_Fig1_HTML.jpg)

图 9-1 `MainLayout` 组件

你可以在 `MainLayout.razor.css` 文件中找到此布局组件使用的 CSS 样式。

### 配置默认布局组件

那么，组件如何知道要使用哪个布局组件呢？一个组件可以更改其自身的布局组件，而一个应用可以设置一个默认布局组件，该默认布局组件将用于所有未显式设置其布局的组件。我们先从应用开始。打开 `App.razor` 文件，如代码清单 9-3 所示。首先要注意的是 `RouteView` 组件，它有一个类型为 `Type` 的 `DefaultLayout` 属性。这就是设置此应用默认布局的地方。此 `RouteView` 组件选中的任何组件默认都将使用 `MainLayout`。如果找不到合适的组件来显示，App 组件会使用一个 `LayoutView` 来显示错误信息。同样，这个 `LayoutView` 也使用了 `MainLayout`，但你当然可以将其更改为任何你喜欢的布局。

```
抱歉，此地址下没有任何内容。
```


**清单 9-3. App.razor 组件**

在内部，`RouteView` 组件使用 `LayoutView` 组件来选择合适的布局组件。`LayoutView` 允许你更改组件任意部分的布局组件。

我们创建一个简单的错误布局组件，它将错误信息水平居中显示。首先在 `Shared` 文件夹中添加一个名为 `ErrorLayout` 的新 Razor 组件，其标记如清单 9-4 所示。

```razor
@inherits LayoutComponentBase

@Body
```

**清单 9-4. ErrorLayout 组件**

现在将清单 9-5 中的 CSS 文件 `ErrorLayout.razor.css` 添加到 `Shared` 文件夹。这指示错误布局将主体内容居中放置在浏览器窗口中。

```css
.error {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

**清单 9-5. ErrorLayout 样式**

现在将 `App.razor` 中 `LayoutView` 组件的 `Layout` 属性替换为清单 9-6 的内容。

```razor
<NotFound>
  <p>Sorry, there's nothing at this address.</p>
</NotFound>
```

**清单 9-6. 更新后的 App.razor 文件**

运行 Blazor 应用程序，并手动在浏览器 URL 后附加 `/x` 来更改地址。由于此 URL 没有关联任何内容，错误布局将被用来显示错误，如图 9-2 所示。

![../images/469993_3_En_9_Chapter/469993_3_En_9_Fig2_HTML.jpg](img/469993_3_En_9_Fig2_HTML.jpg)

**图 9-2. 运行中的 ErrorLayout**

## 选择布局组件

每个组件都可以通过 `@layout` Razor 指令声明要使用的布局名称。例如，首先将 `MainLayout.razor` 文件复制到 `MainLayoutRight.razor`（这也会同时复制 CSS 文件）。这将生成一个名为 `MainLayoutRight` 的新布局组件（从文件名推断得出，你可能需要重新生成项目才能生效）。在此组件的 CSS 文件中，将两个 `flex-direction` 属性改为反向值，如清单 9-7 所示。

```css
.page {
  position: relative;
  display: flex;
  flex-direction: column-reverse;
}
...
@media (min-width: 641px) {
  .page {
    flex-direction: row-reverse;
  }
  ...
}
```

**清单 9-7. 第二个布局组件**

现在打开 `Counter` 组件，并添加一个 `@layout` Razor 指令，如清单 9-8 所示。

```razor
@page "/counter"
@layout MainLayoutRight

<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
  private int currentCount = 0;

  private void IncrementCount()
  {
    currentCount++;
  }
}
```

**清单 9-8. 使用 `@layout` 选择不同的布局**

运行应用程序，在主页和 Counter 页面之间切换，观察布局的变化。

> **注意**  
> 如果你的组件完全用代码构建，也可以使用 `LayoutAttribute`。

大多数组件会使用相同的布局。不必在每个页面都复制相同的 `@layout` Razor 指令，你也可以在组件所在的文件夹中添加一个 `_Imports.razor` 文件。打开 `SPA.Client` 项目中的 `Pages` 文件夹，添加一个新的 `_Imports.razor` 文件，将其内容替换为清单 9-9。

```razor
@layout MainLayoutRight
```

**清单 9-9. `_Imports.razor`**

此文件夹（或子文件夹）中未显式声明 `@layout` 组件的任何组件都将使用 `MainLayoutRight` 布局组件。

## 嵌套布局

布局组件也可以嵌套。你可以将 `MainLayout` 定义为包含所有组件之间共享的 UI，然后定义一个嵌套布局供这些组件的子集使用。例如，在 `Shared` 文件夹中添加一个名为 `NestedLayout.razor` 的新 Razor 视图，并将其内容替换为清单 9-10。

```razor
@inherits LayoutComponentBase
@layout MainLayout

@Body
```

**清单 9-10. 一个简单的嵌套布局**

要构建嵌套布局，你需要从 `LayoutComponentBase` 继承（`@inherit`），并将其 `@layout` 设置为另一个布局，例如 `MainLayout`。我们的嵌套布局使用了一个 `paper` 类，因此在组件旁边添加一个 `NestedLayout.razor.css` 文件，并加入清单 9-11 的内容。

```css
.paper {
  background-image: url("images/paper.jpg");
  padding: 1em;
}
```

**清单 9-11. NestedLayout 组件的样式**

该样式使用了 `images` 文件夹中的 `paper.jpg` 背景图片。

现在，在 `Pages` 文件夹内的 `_Imports.razor` 文件中添加一个布局指令，如清单 9-12 所示。

```razor
@layout NestedLayout
```

**清单 9-12. 嵌套布局**

运行应用程序；现在，嵌套布局内部的 `Index` 组件位于主布局内部，如图 9-3 所示。

![../images/469993_3_En_9_Chapter/469993_3_En_9_Fig3_HTML.jpg](img/469993_3_En_9_Fig3_HTML.jpg)

**图 9-3. 使用嵌套布局的 Index 组件**

## Blazor 路由

单页应用程序使用路由来选择哪个组件将被填充到布局组件的 `Body` 属性中。路由是将浏览器的 URI 与一组“路由模板”进行匹配的过程，用于选择要在屏幕上显示的组件。这就是 Blazor SPA 中每个组件都使用 `@page` 指令来定义路由模板，从而告诉路由器选择哪个组件的原因。

### 安装路由器

当你从头创建 Blazor 解决方案时，路由器已经安装好了，但让我们看看它是如何完成的。打开 `App.razor`。这个 `App` 组件只有一个子组件，即 `Router` 组件，如清单 9-13 所示。

```razor
<Router AppAssembly="@typeof(App).Assembly">
  <Found Context="routeData">
    <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
    <FocusOnNavigate RouteData="@routeData" Selector="h1" />
  </Found>
  <NotFound>
    <PageTitle>Not found</PageTitle>
    <LayoutView Layout="@typeof(MainLayout)">
      <p role="alert">Sorry, there's nothing at this address.</p>
    </LayoutView>
  </NotFound>
</Router>
```

**清单 9-13. 包含路由器的 App 组件**

`Router` 组件是一个“模板化组件”，包含两个模板。`Found` 模板用于已知的路由，而 `NotFound` 模板在 URI 不匹配任何已知路由时显示。你可以替换后者的内容，向用户显示一个漂亮的错误页面。`Found` 模板使用一个 `RouteView` 组件，该组件会使用其布局（或默认布局）来渲染选中的组件。当 `Router` 组件实例化时，它会在其 `AppAssembly` 属性中搜索所有带有 `RouteAttribute` 的组件（`@page` Razor 指令会被编译成 `RouteAttribute`），并挑选出与当前浏览器 URI 匹配的组件。例如，`Counter` 组件具有 `@page "/counter"` Razor 指令，当浏览器中的 URL 匹配 `/counter` 时，它会在 `MainLayout` 组件中显示 `Counter` 组件。

### NavMenu 组件

回顾清单 9-2 中的 `MainLayout` 组件。在第四行，你会看到 `NavMenu` 组件。该组件包含用于在组件之间导航的链接。这个组件随模板提供，你可以自由使用其他组件进行导航。这里我们将使用此组件来探讨一些概念。打开 `SPA.Client` 项目，在 `Shared` 文件夹中找到 `NavMenu` 组件，该组件在清单 9-14 中重现。

```razor
<div class="top-row ps-3 navbar navbar-dark">
  <div class="container-fluid">
    <a class="navbar-brand" href="">SPA</a>
    <button title="Navigation menu" class="navbar-toggler" @onclick="ToggleNavMenu">
      <span class="navbar-toggler-icon"></span>
    </button>
  </div>
</div>

<div class="@NavMenuCssClass nav-scrollable" @onclick="ToggleNavMenu">
  <nav class="flex-column">
    <div class="nav-item px-3">
      <NavLink class="nav-link" href="" Match="NavLinkMatch.All">
        <span class="oi oi-home" aria-hidden="true"></span> Home
      </NavLink>
    </div>
    <div class="nav-item px-3">
      <NavLink class="nav-link" href="counter">
        <span class="oi oi-plus" aria-hidden="true"></span> Counter
      </NavLink>
    </div>
    <div class="nav-item px-3">
      <NavLink class="nav-link" href="fetchdata">
        <span class="oi oi-list-rich" aria-hidden="true"></span> Fetch data
      </NavLink>
    </div>
  </nav>
</div>

@code {
  private bool collapseNavMenu = true;

  private string NavMenuCssClass => collapseNavMenu ? "collapse" : null;

  private void ToggleNavMenu()
  {
    collapseNavMenu = !collapseNavMenu;
  }
}
```

**清单 9-14. NavMenu 组件**


