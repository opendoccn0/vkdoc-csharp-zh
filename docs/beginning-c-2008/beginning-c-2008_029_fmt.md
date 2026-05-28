# 让控制台应用程序说“你好”

要让控制台应用程序执行操作，需要在 `Main()` 方法中添加一些源代码，如下所示：

```csharp
namespace Example2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("hello, world");
        }
    }
}
```

上述代码中的加粗行将文本“hello, world”写入控制台。

如果你尝试按 `Ctrl+F5` 运行控制台应用程序，实际上会运行 Windows 应用程序 `Example1`。接下来我们修改这一设置。

## 设置启动项目

要执行控制台应用程序，需要将该控制台应用程序设置为`启动项目`。你是否注意到解决方案资源管理器中 `Example1` 项目以粗体显示？这意味着 `Example1` 是启动项目。每当你运行或调试应用程序时，启动项目会被执行或调试。

要将启动项目切换为 `Example2`，请右键单击 `Example2` 项目，然后选择`设为启动项目`。此时 `Example2` 将变为粗体，表示它是 `ThreeExamples` 解决方案的启动项目。

## 运行控制台项目

将 `Example2` 设置为启动项目后，现在可以按 `Ctrl+F5` 运行控制台应用程序。输出如下：

```
hello, world
Press any key to continue
```

执行控制台应用程序不会像 Windows 应用程序那样生成窗口。相反，会启动一个命令提示符，并将 `Example2` 作为要执行的应用程序。

执行该应用程序会生成文本“hello, world”。你还可以看到，按任意键即可关闭命令提示符窗口。Visual C# Express 自动生成了显示此输出并执行此操作的代码。

总的来说，控制台应用程序功能有限，但它是运行特定任务的简便方法。

现在，让我们继续下一个示例。

## 创建类库

第三个示例不是一个 .NET 应用程序，而是一个可共享的功能模块——通常称为`类库`。Windows 应用程序和控制台应用程序是你可以从命令提示符或 Windows 资源管理器执行的程序。类库不能被用户直接执行，但需要由 Windows 应用程序或控制台应用程序访问。它是放置可被多个应用程序使用的代码的便捷位置。

### 向解决方案添加类库项目

我们现在将创建一个 Windows 应用程序和控制台应用程序都可以共享的类库。请按照以下步骤将新项目添加到 `ThreeExamples` 解决方案中：

1. 在解决方案资源管理器中，右键单击解决方案名称 `ThreeExamples`。
2. 选择**添加 ➤ 新建项目**。
3. 选择**类库**，并将名称更改为 `Example3`。

生成的解决方案项目应如图 1-10 所示。

添加的 `Example3` 项目包含一个名为 `Class1.cs` 的文件，这是一个普通的源代码文件。

![图 18](img/index-34_1.png)

**图 1-10.** *包含三个项目的更新后解决方案结构*

### 移动功能

现在我们将用于输出“hello, world”的代码从 `Example2` 移动到 `Example3`。将以下代码（加粗部分）添加到 `Class1.cs` 中：

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace Example3
{
    public class Class1
    {
        public static void HelloWorld()
        {
            Console.WriteLine("hello, world");
        }
    }
}
```

修改后的代码包含一个名为 `HelloWorld()` 的方法。调用此方法时，会输出文本“hello, world”。正如本章前面所述，方法是一组执行任务的指令。方法将在第 2 章中详细讨论。

为了让不同的应用程序能够实际共享类库中的代码，必须让各个项目知晓彼此的存在。

### 定义引用

要使一个项目知晓另一个项目中的定义，需要定义一个`引用`。引用的概念是表明一个项目了解另一段功能。

> **注意：** 一个项目只了解被声明为公共的功能。公共功能，或者 C# 程序员所说的*公共作用域*，是指使用 `public` 关键字声明类型。你将在本书中学习公共作用域及其他作用域。

为了使 `Example2` 知晓 `Class1` 中的功能，需要设置一个物理引用，具体步骤如下：

1. 单击并展开 `Example2` 下的 **References** 节点。注意已有三个引用。当你在 `Class1.cs` 中输入 `Console.WriteLine()` 时，你正在使用 `System` 引用中的功能。
2. 右键单击 **References**，然后选择 **Add Reference**。
3. 单击 **Projects** 选项卡。
4. 选择 `Example3`，然后单击 **OK**。`Example3` 将被添加到 `Example2` 的引用中。

一旦分配了引用，`Example2` 就可以调用 `Example3` 中的功能。

> **注意：** 在 `Class1.cs` 中，前三行以关键字 `using` 开头。关键字 `using` 告诉 Visual C# Express 你想要使用 `using` 关键字后引用的功能。这是一种快捷方式，我们在此示例中特意没有使用，以便让你看到使用引用的另一种方式。

### 调用类库功能

现在我们需要修改 `Example2`，使其调用 `Example3` 中的函数。让我们按如下方式修改 `Example2` 中的 `Program.cs` 文件：

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace Example2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("hello, world");
            Example3.Class1.HelloWorld();
        }
    }
}
```

按 `Ctrl+F5` 运行 `Example2`。应该会出现一个命令提示符窗口，并生成两次“hello, world”文本。第一个“hello, world”由代码 `Console.WriteLine()` 生成。

调用函数 `Example3.Class1.HelloWorld()` 生成第二个“hello, world”。

### 使用引用简写

`Example3.Class1.HelloWorld()` 是使用引用的完整写法。如果我们对 `Console.WriteLine()` 调用使用完整写法，我们会写成 `System.Console.WriteLine()`，因为 `Console.WriteLine()` 方法是在 `System` 引用中定义的。然而，我们使用了 `using System` 这一行，因此不需要这样做。

要对 `Example3` 调用使用简写，我们需要在 `Example2` 的 `Program.cs` 开头添加一个新的 `using` 行，并更改对 `Class1` 的 `HelloWorld()` 方法的调用：

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using Example3;

namespace Example2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("hello, world");
            Class1.HelloWorld();
        }
    }
}
```

但这种简写方式有一个缺点。如果我们有许多引用，每个引用都包含一个名为 `Class1` 的类，该怎么办？在这种情况下，如果没有完整写法的帮助，Visual C# Express 将不知道使用哪个 `Class1`。

诚然，你不太可能将多个类命名为 `Class1`，但即使是合理的名称也可能在引用集合中重复。而且，如果你使用别人的代码作为引用，名称重复的可能性会更高。

## 使用变量和常量

C# 程序的核心概念之一是变量的使用。将变量视为一块内存，你可以在其中存储数据以供以后使用。这使你能够非常轻松地在程序中传递数据。