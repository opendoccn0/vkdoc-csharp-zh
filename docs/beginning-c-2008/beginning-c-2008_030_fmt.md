# 变量与 .NET Framework 工作原理

## 变量的作用域

在我们的 `Example3` 项目中，如果能在方法开头定义要显示的消息，会让事情变得更简单。这样，如果我们决定更改消息，就能更容易地找到它。目前的情况是，如果在 `Console.WriteLine()` 调用之前添加更多代码，就需要滚动文本才能找到要更改的消息。变量非常适合这种情况，因为我们可以定义一些数据（要打印的消息），然后在程序后面使用它。

```csharp
namespace Example3
{
    public class Class1
    {
        public static void HelloWorld()
        {
            // The message to display, held in a variable
            string message = "hello, world";
            Console.WriteLine(message);
        }
    }
}
```

这里，我们定义了一个名为 `message` 的变量，类型为 `string`（`string` 是一段文本）。之后，当我们想将 `message` 变量的内容放入代码中时，可以引用它。在示例中，我们将它的内容放入 `Console.WriteLine()` 调用中，其工作方式与之前相同。不过这次，我们在一个单独的语句中设置了要显示的消息。

这对我们来说非常有用，但变量的作用远不止于此。它们具有所谓的**作用域**。`message` 变量具有方法级作用域，这意味着它仅在其定义的方法中可用。考虑以下代码：

```csharp
public static void HelloWorld()
{
    // The message to display
    string message = "hello, world";
    Console.WriteLine(message);
}

public static void DisplayMessageText()
{
    Console.WriteLine("The message text is: ");
    Console.WriteLine(message);
}
```

`DisplayMessageText()` 方法打印两行文本，告诉我们消息文本应该是什么。然而，这段代码无法编译，因为编译器知道变量 `message` 由于其方法级作用域，对 `DisplayMessageText()` 方法不可用。

要解决这个问题，我们需要通过将 `message` 移动到类定义的开头，赋予它类级作用域（因为它被标记为 `static` 的方法使用，所以它也必须为 `static`）：

```csharp
public class Class1
{
    // The message to display
    static string message = "hello, world";

    public static void HelloWorld()
    {
        Console.WriteLine(message);
    }

    public static void DisplayMessageText()
    {
        Console.WriteLine("The message text is: ");
        Console.WriteLine(message);
    }
}
```

现在，变量 `message` 被 `Class1` 的所有方法共享。在本书中，你将学到更多关于方法级和类级作用域，以及 `public` 和 `static` 关键字的知识。

在类的方法之间共享变量可能很有用，但有时这样做并不明智。这是因为方法在执行任务时可能会改变变量，从而在后续产生不可预测的结果。我们可以通过使用**常量**而不是变量来锁定值。`const` 关键字表示常量：

```csharp
// The message to display
const string MESSAGE = "hello, world";

public static void HelloWorld()
{
    Console.WriteLine(MESSAGE);
}

public static void DisplayMessageText()
{
    Console.WriteLine("The message text is: ");
    Console.WriteLine(MESSAGE);
}
```

常量名称应始终全部大写（大写字母）。常量的内容在任何时候都不能更改。例如，以下代码将无法编译：

```csharp
// The message to display
const string MESSAGE = "hello, world";

public static void HelloWorld()
{
    MESSAGE = "goodbye, world";
    Console.WriteLine(MESSAGE);
}
```

## 理解 .NET Framework 的工作原理

现在你已经完成了本章的示例，让我们来谈谈你的 C# 代码在 Visual C# Express 中是如何实际转化为可以在 Windows 等操作系统上运行的程序。

当你编写 C# 源代码时，你是在创建程序要遵循的指令。这些指令使用 C# 编程语言定义，这对你很有用，但对计算机没有用。计算机不理解文本片段；它理解的是 0 和 1。为了将指令输入计算机，开发人员创建了一种更高级的指令机制，将你的指令转换为计算机能理解的内容。

你可能已经知道，这种转换工具就是编译器。

与 C++ 和 C 等传统编程语言相比，.NET 的不同之处在于，编译器会生成一种基于二进制的中间语言，称为通用中间语言（CIL）。然后，.NET Framework 将 CIL 转换为计算机处理器所需的二进制指令。

你可能会认为将源代码转换为中间语言效率低下，但实际上，这确实是一种好方法。让我们用一个类比来说明。德国牧羊犬通常学得很快，不需要重复很多次。而另一方面，斗牛獒需要相当多的耐心，因为它们往往很固执。现在想象一下，你是一名训练师，你创建了专门针对斗牛獒的指令。如果同样的指令用在德国牧羊犬身上，你会让德国牧羊犬感到无聊，并且可能无法教会它你想让它学的东西。

问题在于这些指令是专门为某一只狗定制的。如果你想同时训练两只狗，你需要两套指令。为了解决这个问题，指令应该是通用的，并附带解释说明，比如“如果狗很固执，就重复”。

将其转换为计算机术语，这两套指令是针对两种不同的处理器或特定场景下使用的处理器。例如，有服务器计算机和客户端计算机。每种类型的计算机都有不同的需求。服务器计算机需要尽可能快地处理数据，而客户端计算机需要尽可能快地在屏幕上显示数据。每种场景都有对应的编译器，但让开发人员使用不同的编译器或设置创建多个分发版本是低效的。解决方案是创建一套通用的指令，但附带相关的解释说明。然后，.NET Framework 使用这些解释说明来应用指令。

![Image 19](img/index-40_1.png)

.NET Framework 编译成指令（CIL），然后使用 .NET Framework 中嵌入的说明将其转换为特定于处理器的指令。.NET 架构如图 1-11 所示。

**图 1-11.** *.NET 架构*

在图 1-11 中，Visual C# Express 负责将 C# 源代码转换为 CIL 包。转换后的 CIL 包是一个二进制文件，执行时需要公共语言运行时（CLR）。如果你的计算机上没有安装 CLR，你就无法运行 CIL 包。当你安装 Visual C# Express 时，你已经在后台将 CLR 作为一个单独的包安装了。Visual C# Express 是一个允许你为 CLR 进行开发的应用程序，当然它也允许你使用 CLR。

CLR 能够将 CIL 包中的指令转换为操作系统和处理器能理解的内容。如果你查看 .NET 兼容语言（如 Visual Basic、C# 或 Eiffel.NET）的语法，你会发现它们并不相似。然而，CLR 可以处理由其中任何一种语言生成的 CIL 包，因为无论编程语言是什么，.NET 编译器都会生成一套 CLR 通用的指令。