# 第 4 章 ■ 托管扩展性框架与动态语言运行时

```csharp
public void ExecutePlugin()
{
    try
    {
        var catalog = new AggregateCatalog();
        catalog.Catalogs.Add(new DirectoryCatalog(@"C:\MEFTestLibraries"));
        catalog.Catalogs.Add(new AssemblyCatalog(Assembly.GetExecutingAssembly()));
        var container = new CompositionContainer(catalog);
        container.ComposeParts(this);
        Console.WriteLine(TestPlugin.MessageProperty);
        Console.WriteLine(TestPlugin.DiagnosticMessage());
        // 请原谅这里的“魔法数字”……
        Console.WriteLine(TestPlugin.DiagnosticParameters(1, 2));
        foreach (var plugin in TestPlugin)
        {
            Console.WriteLine(plugin.MessageProperty);
            Console.WriteLine(plugin.DiagnosticMessage());
            Console.WriteLine(plugin.DiagnosticParameters(1, 2));
            Console.WriteLine();
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
        Console.WriteLine(ex.InnerException);
    }
    Console.ReadLine();
}
```

## 动态语言运行时

在 .NET 4 中提供扩展性的另一种方法是通过动态语言运行时。`DLR` 直接位于现有公共语言运行时之上，旨在为习惯于动态语言（如 `Ruby` 或 `Python`）的开发人员提供更顺手的特性和功能。它还旨在促进静态 .NET 语言（如 `C#`）和动态 .NET 语言（如 `IronPython`）之间更轻松的交互。值得花点时间探讨一下什么是动态语言，什么不是，以及它与所谓的静态语言相比有何不同。

> **注意** 我们将在本书后面讨论语言互操作性；目前，我们将把讨论范围限定在 `C#` 以及其中特定语言增强功能的使用上，这些增强功能改变了 `C#` 开发人员处理代码的方式。

在最基本的层面上，动态语言是一种在运行时而非编译时进行类型检查的语言。例如，在 `C#` 中，清单 4–17 中的语句是无效的，并且在错误解决之前会阻止代码编译。

**清单 4–17.** 类型在编译时已知并产生错误

```csharp
int myNumber = "Foobar!";
```

在 `Python`（或其 .NET 实现 `IronPython`）这样的语言中，类型系统是动态的，这意味着类型在运行时解析；清单 4–18 是有效的，因为类型是从赋值运算符右侧的值推断出来的。

**清单 4–18.** 这是一个有效的 `Python` 语句；`myNumber` 根据右侧赋值被假定为字符串

```python
myNumber = "Foobar!"
```

> **注意** 认为动态语言缺乏类型系统是一个常见的误解。

### `dynamic` 关键字

`C#` 4 中新增的 `dynamic` 关键字是开发人员武器库中的另一个工具，并且需要谨慎使用。在探索我们可以用它完成哪些有趣的事情之前，让我们先看看 `dynamic` 关键字背后的一些考量。

`dynamic` 关键字支持 `C#` 中赋值的运行时评估。它在功能和目的上与 `var` 关键字截然不同，`var` 是一种隐式声明；`var` 只是一种简写形式，类型信息在编译时仍然是已知的。例如，清单 4–19 中的语法在 `C#` 中是无效的，会阻止代码编译和执行；如果没有 `FooBar()` 方法，`var` 关键字就无法正确解析，并会产生编译时错误。

**清单 4–19.** `Foo` 类缺少 `FooBar()` 方法，会产生编译时错误

```csharp
public static class Foo
{
    static int Bar()
    {
        return 42;
    }
}

public void Test()
{
    var myNumber = Foo.FooBar(); // 产生错误
}
```

将此与清单 4–20 中所示的 `dynamic` 关键字进行比较，后者具有完全不同的效果。

**清单 4–20.** `dynamic` 关键字将在运行时解析

```csharp
public static class Foo
{
    static int Bar()
    {
        return 42;
    }
}

public void Test()
{
    dynamic myNumber = Foo.FooBar(); // 仅在运行时产生错误
}
```

这就是让 `C#` 开发人员夜不能寐的原因。完全有可能使用 `dynamic` 关键字对可能存在也可能不存在的方法、属性等进行操作。你不会收到任何编译时错误，也不会有红色的 `IntelliSense` 下划线来指示 `FooBar()` 方法不是 `Foo` 类的成员；你什么也收不到，因为 `C#` 甚至还没有检查 `Foo` 类来知道该方法不存在。如果你运行该应用程序，当执行 `Test()` 时会收到一个异常。

## `dynamic` 关键字的好处

`dynamic` 关键字*是*一种静态类型；它的独特之处在于，类型检查行为不会在此特定类型上发生，从而有效地使其成为动态的并在运行时解析。使用 `dynamic` 类型声明的对象实际上是静态类型的对象，只是在运行时之前被忽略；从某种意义上说，这是对 .NET 类型系统的一种巧妙破解。

让我们看看 `dynamic` 关键字的一个假设性用法。在本章前面，我们讨论了一个名为 `IUser` 的接口的可能性，该接口将支持系统中的用户实例化，而无需耦合到特定类型；`IUser` 接口为我们提供了一个契约，更具体的类型可以实现该契约，并且我们可以以相同的方式对这些类型进行操作，因为它们都包含相同的方法和属性（或者至少是相同的基本集合）。

`dynamic` 关键字通过建立一种模式匹配环境，减少了我们需要创建和维护的代码量；请考虑清单 4–21 中的代码。

**清单 4–21.** `dynamic` 关键字的一个理论用法

```csharp
public void ProcessUser(dynamic user)
{
    // 我们总是想问候用户
    DisplayMessage("欢迎, " + user.username);

    if (user is BasicUser)
    {
        // 不做任何事，基础用户
    }

    if (user is Manager)
    {
        // 为特定经理显示关键绩效指标仪表板
        DisplayKPIDashboard(user.userID);
    }

    if (user is Admin)
    {
        // 显示用于调整站点范围设置的管理控制台
        DisplayAdminPanel(user.userID);
    }
}
```

如果使用得当，`dynamic` 关键字在消除可能被视为样板代码方面开辟了广阔的空间。`dynamic` 关键字不是让每种特定类型的用户都实现 `IUser` 接口，而是允许我们简单地传入任何自然实现了这些字段的对象。效果大致相同，但涉及的代码更少。

`dynamic` 关键字不是接口的替代品，而是解决特定系统挑战的另一种选择。

> **注意** 这种类型的对象交互和操作被亲切地称为鸭子类型。如果它看起来像鸭子，叫起来像鸭子，那它一定是鸭子。用动态编程的术语来说，如果两个对象具有相同的属性和方法，那么我们可以像操作相同类型的对象一样操作它们（即使它们不是）。清单 4–21 中的代码演示了这一点：`BasicUser`、`Manager` 和 `Admin` 都是不同的类型，但我们可以对它们进行相同的操作，因为它们公开了相同的属性和方法。每种类型都“看起来像”其他类型，因此我们可以互换地使用它们。

## CMS 插件

内容管理系统的各个领域非常自然地适合基于插件的架构。根据我的经验，不要对这种方法过度使用很重要；我在许多情况下看到，最终结果是一个过于关注抽象性而变得笨拙和脆弱的系统（而这正是插件设计旨在避免的确切情况）。对于 `CMS` 而言，尽管 `MEF` 对其运行至关重要，但实现更像是一种温和的调味；它应该增强最终结果，而不是压倒它。

■ **注意** 本章剩余部分将重点介绍基于 MEF 的插件；关于利用 IronPython 实现额外插件行为的用法，将在第 7 章结合基本语言语法进行更详细的讨论。

## 第 4 章 ■ 托管扩展性框架与动态语言运行时

### `IEmbeddable`

如果说有一段代码堪称 CMS 系统的关键所在，那便是 `IEmbeddable` 接口。我们在第 2 章中曾简要讨论过它，但此处将在清单 4–22 中再次进行审视。

**清单 4–22.** 可嵌入对象所依赖的 `IEmbeddable` 接口

```csharp
using System;
using CommonLibrary.Permissions;

namespace CommonLibrary.Interfaces
{
    /// <summary>
    /// 可嵌入对象需实现的接口。
    /// </summary>
    public interface IEmbeddable
    {
        Guid ContentID { get; set; }
        string EmbeddableName { get; }
        int EmbeddableID { get; }
        EmbeddablePermissions Permissions { get; }
    }
}
```

在整个 CMS 系统中，系统依赖此接口与构成面向公众内容页面的可嵌入对象进行通信。清单 4–23 中的代码取自 CMS 的业务库，负责检索通过 MEF 公开并实现了 `IEmbeddable` 的程序集目录。这些程序集由 MEF 自动添加到一个名为 `_embeddables` 的泛型列表中，该方法会返回此列表，以便系统其他部分使用。

**清单 4–23.** 通过 `IEmbeddable` 加载 MEF 公开的程序集

```csharp
[ImportMany(typeof(IEmbeddable))]
private List<IEmbeddable> _embeddables;

/// <summary>
/// 从预定义位置检索可用的插件。
/// </summary>
/// <returns>IEmbeddable 对象的泛型列表。</returns>
public List<IEmbeddable> GetEmbeddablePlugins()
{
    var catalog = new AggregateCatalog();
    try
    {
        catalog.Catalogs.Add(new DirectoryCatalog(ConfigurationManager.AppSettings["EmbeddablePluginFolder"]));
    }
    catch
    {
        // 日志记录已省略
    }

    _container = new CompositionContainer(catalog);

    // 获取此容器的所有可用导入
    try
    {
        _container.ComposeParts(this);
    }
    catch
    {
        // 日志记录已省略
    }

    return _embeddables;
}
```

■ **提示** 如果你期望拥有多个插件（正如 CMS 中的情况），请务必确保使用 `ImportMany` 特性而非 `Import`；若尝试以这种方式使用 `Import` 加载多个程序集，将会抛出异常。

### 将服务器控件作为可嵌入对象

CMS 使用 .NET 服务器控件向用户展示面向公众的内容；如前所述，这些控件实现了 `IEmbeddable` 并通过 MEF 公开。请查看清单 4–24，它展示了一个完整的 CMS 可嵌入服务器控件。

**清单 4–24.** 一个实现 `IEmbeddable` 的服务器控件

```csharp
using System.ComponentModel;
using System.ComponentModel.Composition;
using System.ComponentModel.Composition.Hosting;
using CommonLibrary.Interfaces;
using CommonLibrary.Permissions;

namespace Content
{
    [Export(typeof(IEmbeddable))]
    [ToolboxData("<{0}:Content runat=server></{0}:Content>")]
    public class Content : WebControl, IEmbeddable
    {
        public Guid ContentID { get; set; }

        public EmbeddablePermissions Permissions
        {
            get
            {
                return (EmbeddablePermissions.AllowedInContent |
                        EmbeddablePermissions.AllowedInFooter |
                        EmbeddablePermissions.AllowedInHeader |
                        EmbeddablePermissions.AllowedInPrimaryNav |
                        EmbeddablePermissions.AllowedInSubNav);
            }
        }

        public string EmbeddableName
        {
            get { return "Content"; }
        }

        public int EmbeddableID
        {
            get { return 1; }
        }

        protected override void Render(HtmlTextWriter writer)
        {
            StringBuilder sb = new StringBuilder();
            sb.AppendLine("<div id=\"content\">");
            sb.AppendLine("[页面内容在此]");
            sb.AppendLine("</div>");
            writer.Write(sb.ToString());
        }
    }
}
```