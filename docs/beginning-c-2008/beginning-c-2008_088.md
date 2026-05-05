# 实现所有模块后

实现所有模块后，我们可以编译源代码并运行命令来读取管道数据。唯一缺少的是包含数据的 `lotto.txt` 文件。作为示例，我们将创建一个名为 `lotto.txt` 的文件，并按以下方式添加文本，其中每行代表彩票开奖日期，然后是六个彩票号码，最后是特别号码（你也可以使用本书可下载代码中附带的 `lotto.txt` 文件）：

```
1970.01.10 7 8 12 17 32 40 24
1970.01.17 7 12 22 24 29 40 36
1970.01.24 16 22 25 27 30 35 24
1970.01.31 3 11 21 22 24 39 8
1970.02.07 2 5 11 16 18 38 37
```

现在，我们可以运行管道命令。

```
type lotto.txt | TextProcessor.exe
```

你应该能看到 `lotto.txt` 的内容。如果得到这样的结果，说明你成功完成了一次完整流程，并创建了所有拼图模块。

## 记住实现所有模块

有些读者可能会认为在 `LottoTicketProcessor` 中实现回显功能是错误的做法，因为团队成员之间可能存在沟通不畅，导致代码出现错误。此外，你可能会遗漏某些代码的实现，从而在原本不应有错误的地方引入缺陷。尽管存在这些风险，但这种方法具有重要的优势，并且有办法降低风险。

C# 开发者面临的挑战之一是需要同时掌握 .NET API 和 C# 语言。我们不会直接讨论 API，因为在你读完所有关于 .NET API 的内容之前，你可能已经老得不行了。

因此，尽管 .NET API 非常庞大，但你并不需要一直使用所有 API。你需要了解的是 API 的通用类别。API 的哪一部分用于读写流？哪一部分用于创建 GUI 元素？这意味着你永远不会成为所有 API 部分的专家，尽管你可能会成为一名精通 C# 的程序员并理解通用概念。

当我非常熟悉某个领域时，我会采用自下而上的方法进行开发。这种方法之所以有效，是因为我知道哪个接口和实现需要与哪个其他接口和实现进行通信。

当我不完全了解某个领域时，我会采用自上而下的方法进行开发。使用自上而下的方法，我可以以简化的方式弄清楚各个模块是什么。我创建回显程序，从而在不陷入 API 细节的情况下完成一次完整的流程。

想象一群人正在组装一个烧烤架。他们可能会查看说明书，但也可能会看着零件，尝试在脑海中将各个部件拼凑起来。他们甚至可能先组装几个零件，以了解每个零件的作用以及整个烧烤架应该是什么样子。当他们对这个原型感到有信心时，他们就会开始制作真正的成品，希望它看起来像一个烧烤架。

当你使用这种方法时，你实际上是在构建一个*模型*、*概念验证*或*原型*。

两到三名团队成员可能会协助开发这个原型，但你的代码需要被声明为原型，这一点极其重要。

Visual C# Express 和 Visual Studio 产品可以帮助你创建原型，因为这两个产品都允许你嵌入任务标记。让我们回到展示 `LottoTicketProcessor` 的源代码示例，并查看这条注释：

![图片 44](img/index-272_1.png)

```
// TODO: 完成类的实现
```

请注意，`TODO` 全部是大写字母。这条注释很特殊。它代表一个*任务*，并由 Visual C# Express 在任务列表窗口中跟踪。要在任务列表窗口中打开注释，请选择“视图”➤“任务列表”，然后从窗口顶部的下拉列表中选择“注释”。

任务注释和任务列表允许开发团队在整个代码库中添加标记，指示哪些已完成、哪些未完成。这样，你就不会忘记执行某些任务。

另外两个有用的内置注释标识符是 `HACK`，用于标识某些不正确但经过 hack 后能正常运行的代码，以及 `UNDONE`。如果你使用的是非 Express 版本的 Visual Studio，则可以定义自己的注释标识符。有关更多信息，请参阅 MSDN 文章“Visual Studio 如何：创建自定义注释标记”（http://msdn2.microsoft.com/en-US/library/ekwz6akh(VS.80).aspx）。

## 实现流读取和写入

为了完成流读取和写入，我们需要查看可能给出的参数，然后实现处理这些参数的代码。以下是完整的源代码：

```csharp
#define DEBUG_OUTPUT

using System;
using System.Text;
using System.IO;

namespace ReaderWriter {
    public static class Bootstrap {
        public static void DisplayHelp() {
            Console.WriteLine("你需要帮助？现在？");
        }

        public static void Process(string[] args, IProcessor processor) {
            TextReader reader = null;
            TextWriter writer = null;

            if (args.Length == 0) {
                reader = Console.In;
                writer = Console.Out;
            }
            else if (args.Length == 1) {
                if(args[0] == "-help") {
                    DisplayHelp();
                    return;
                }
                else {
                    reader = File.OpenText(args[0]);
                    writer = Console.Out;
                }
            }
            else if (args.Length == 2) {
                if (args[0] == "-out") {
                    reader = Console.In;
                    writer = File.CreateText(args[1]);
                }
                else {
                    DisplayHelp();
                    return;
                }
            }
            else if (args.Length == 3) {
                if (args[0] == "-out") {
                    reader = File.OpenText(args[2]);
                    writer = File.CreateText(args[1]);
                }
                else {
                    DisplayHelp();
                    return;
                }
            }
            else {
                DisplayHelp();
                return;
            }

            writer.Write(processor.Process(reader.ReadToEnd()));

#if DEBUG_OUTPUT
            Console.WriteLine("参数个数(" + args.Length + ")");
            foreach(string argument in args) {
                Console.WriteLine("参数 (" + argument + ")");
            }
#endif
        }
    }
}
```

在代码中，第一个 `if` 块之前，我们将变量 `reader` 和 `writer` 赋值为 `null`，表明确实存在读取器和写入器。然而，我们不知道它们将引用流还是文件。然后，`if` 块遍历命令行参数的不同组合和变体（见表 10-1）。

该代码遵循真值表方法。也就是说，代码查看一组条件，然后根据这些条件执行操作。例如，一个状态可以定义为：如果 `A = X`，且 `B != Y`，则执行 `C`。为了处理命令行参数，我们定义了所有可能的状态，以及所有可能的结果操作。要更好地理解这种方法，请参阅“使用真值表”边栏。

> **注意** 通过按顺序遍历命令行参数的每一种变体，我确保对每种情况都进行了测试。当你运行各种测试并根据测试结果执行操作时，你需要做到明确且冗余，因为这样代码更容易理解。程序员常常会走捷径，试图对真值表进行优化，从而遗漏某个特定的测试。结果可能导致一个极难追踪的错误。

第一个 `if` 块测试参数个数是否为零。第二个 `if` 测试是否只有一个参数，依此类推。让我们看看第一个测试。

```csharp
if (args.Length == 0) {
    reader = Console.In;
    writer = Console.Out;
}
```

这里，彩票号码数据流的源和目标分别是控制台输入流和输出流。代码对 `reader` 和 `writer` 变量进行了赋值。

如果命令行没有参数，或者某个命令行参数测试已通过，则会调用 `IProcessor` 的实现。

```csharp
writer.Write(processor.Process(reader.ReadToEnd()));
```

代码直接执行 `writer.Write()`、`processor.Process()` 和 `reader.ReadToEnd()`。这里没有验证 `writer`、`processor` 或 `reader` 是否指向实际的对象实例。



