# Implementations1 项目

`Implementations1` 项目如图 12-3 所示。该项目包含文件 `Implementation.cs`，该文件属于 `Implementation` 类型，并实现了接口 `IDefinition`。以下是 `Implementation` 的实现代码：

```csharp
namespace Implementations1 {
    class Implementation : IDefinition {
        public string TranslateWord(string word) { return ""; }
    }
}
```

`Implementation` 类持有对 `IDefinition` 的硬引用。因此，在项目的 `References` 节点下，存在对 `Definitions` 程序集的引用。由于存在对 `IDefinition` 的硬引用，接口 `IDefinition` 被声明为 `public`，但 `Implementation` 并非如此。

![图 53](img/index-340_1.png)

![图 54](img/index-340_2.png)

**图 12-3.** `Implementations1` 项目

`Implementations1` 和 `Implementations2` 项目具有相同的实现和对 `Definitions` 的引用。`Implementations2` 的特殊之处在于它使用了强名称。

到目前为止，我们所有的程序集都不是唯一的。为了使它们唯一，我们需要启用签名。

我们还必须在 `Definitions` 程序集中启用签名。下一节将介绍如何启用签名。

`CallRuntimeImplementation` 项目是用户应用程序，如图 12-4 所示。

用户应用程序负责调用 `Implementations1` 和 `Implementations2` 项目中的功能。

**图 12-4.** `CallRuntimeImplementation` 项目

在 `CallRuntimeImplementation` 项目结构中，我们需要仔细考虑：在 `References` 节点下，仅存在 `Definitions` 程序集。不存在对 `Implementations1` 或 `Implementations2` 的引用。

重要的是要认识到，即使一个项目缺少对另一个项目的引用，该程序集的功能仍然可以使用。要使用未被引用的程序集的功能，我们需要编写代码来动态加载该程序集。通过动态加载的程序集，我们可以执行任何通过硬链接引用所能做到的事情。

## 对程序集进行签名

对程序集进行签名涉及为程序集提供一个强（唯一）名称。可以这样理解：我的名字是 Christian Gross，在这个我们称之为地球的星球上，可能有几十个同名的人。我们的政府通过护照来区分与我同名的不同个体。护照是一个唯一标识符，它将我的普通名称转换为强名称。这正是我们对程序集使用强名称时所发生的事情。当我们想要将程序集添加到全局程序集缓存（GAC）时，需要强名称。你将在本章后面的“加载强命名程序集”一节中了解更多关于 GAC 的信息。

![图 55](img/index-341_1.png)

默认情况下，签名是禁用的。要启用签名，我们需要修改项目的属性。

按照以下步骤为 `Implementations1` 项目和 `Definitions` 项目启用签名：

1.  在解决方案资源管理器中右键单击项目，然后选择“属性”。
2.  单击“签名”选项卡。
3.  选中“为程序集签名”复选框，如图 12-5 所示。
4.  从组合框中选择 `<新建...>`，这将弹出一个对话框，允许你指定文件名。
5.  输入名称和密码，然后单击“确定”。
6.  保存你的项目。

**图 12-5.** 启用签名

## 设置输出路径

请记住，本章的目标是演示两个概念：配置文件的使用和 .NET 的动态能力。解释、调试和运行配置源代码很简单，因为 Visual C# Express IDE 中已经为你安排好了一切。运行配置代码不会遇到任何问题。然而，对于动态加载，确实会出现一个复杂情况。

正如你在图 12-4 中所见，`CallRuntimeImplementation` 项目没有对 `Implementations1` 和 `Implementations2` 的显式引用。因此，如果使用动态技术从 `CallRuntimeImplementation` 引用 `Implementations1` 或 `Implementations2` 的代码，Visual C# Express 将完全不知道我们在做什么。你可能会争辩说，有一个 Visual C# Express 解决方案，并且 `Implementations1` 和 `Implementations2` 是整个项目的一部分，但除非进行了显式引用，否则 Visual C# Express 并不知道这一点。

![图 56](img/index-342_1.png)

然而，我们可以通过更改项目放置其编译输出的位置来相当容易地克服这个问题。作为一种习惯，我经常让所有项目都构建到一个中央文件夹。你可以在项目“属性”窗口的“生成”选项卡中设置输出文件夹，如图 12-6 所示。

**图 12-6.** 将输出路径设置为公共路径 (`..\bin\`)

你需要将所有项目的“输出路径”字段设置为一个公共位置。完成此操作后，构建将产生如图 12-7（下一节）所示的文件夹结构。

将所有文件放在一个公共文件夹中后，运行动态加载例程就变得简单了。

## 定义和处理配置文件

配置文件包含有关程序应如何行为的信息。配置文件本身并不控制程序的行为方式。要使配置文件影响程序的行为，程序需要读取并响应配置文件中的信息。

使用配置文件并不总是一件简单的事情。是的，定义配置文件和读取配置文件很容易。困难的是如何定义配置文件的位置。

假设你有一个安装在硬盘上的应用程序，并且该应用程序必须对配置文件的存储位置做出假设。一种假设可能是 C: 驱动器的根文件夹。然而，这可能是错误的，因为有些计算机没有将 C: 作为根驱动器。

![图 57](img/index-343_1.png)

.NET 以一种有趣的方式解决了这个问题：无论正在执行的应用程序叫什么名字，配置文件都具有相同的名称，但扩展名为 `.config`。图 12-7 显示了一个示例，其中控制台应用程序是 `CallRuntimeImplementation.exe`。配置文件是 `CallRuntimeImplementation.exe.config`。配置文件和可执行文件位于同一文件夹中。

**图 12-7.** 控制台应用程序及其关联的配置文件

> **注意：** 使用可执行应用程序名称与 `.config` 扩展名组合来命名配置文件是约定架构的一个示例。

在本节中，你将看到如何编写配置文件，然后在应用程序中引用它。此设置将在请求特定功能时使用配置文件，并提供程序集的确切位置。

### 创建基于 XML 的配置文件

配置文件包含可扩展标记语言（XML）。XML 提供了一种向文本文件添加结构的方法。

考虑以下使用空格的结构化文本：

```
First Element
    Second Element
        Third Element
```

`First Element` 是父元素，`Second Element` 和 `Third Element` 是父元素的子元素。至少可以说，父元素和子元素的结构化是脆弱的。我们需要一种更健壮的方式来结构化数据，这就是 XML 的用武之地。可以将 XML 视为能够定义文件夹以及文件夹中的文件夹。