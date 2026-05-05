# 测试驱动开发与自顶向下架构

测试驱动开发在很大程度上是一种自底向上的方法。你先开发核心功能模块，对其进行测试，然后编写使用该测试模块的代码。但有时你需要以自顶向下的方式进行开发。当我试图确定整体架构时，通常会采用自顶向下的方式开发代码。自顶向下开发的问题在于，我们还没有底层的代码。换句话说，我们正在编写没有实际工作代码的代码。为了让代码*确实*具有意义，我们开发了一个回显（echo），它解决了工作代码的问题，并让你能够专注于将各个部分组合在一起。一旦各部分能够正常工作（相应地，回显也成功了），你就可以开始填充具体的实现。有些开发者将回显称为*模拟*实现。

接下来，我们将通过自顶向下的方式组装各个部分来开发一个示例应用程序，重点在于实现一个简单的回显。然后，当整体流程完成时，各个部分也将被完整实现。图 10-2 展示了彩票预测程序的完整架构，包括 `TextProcessor` 控制台应用程序的管道。

**图 10-2.** *使用通用程序集实现的读写器应用程序架构*

## 读写流

为了开发彩票预测应用程序，我们将使用一段引导代码来初始化读写库，然后由该库调用具体的实现。*引导代码*实际上并不执行任何处理；它只负责设置并启动另一段将执行处理的源代码。

这与我们在第 8 章示例（控制建筑物照明的应用程序）中建立的架构相同。在那个例子中，控制器是一个通用的软件模块，它调用接口，但不知道具体的实现。当时的重点是开发房间的实现，而照明控制器则被留作一个模糊的待办任务。在这里，我们将完整地创建一个可工作的应用程序，包括控制器和实现。请注意，本章不会花太多篇幅介绍测试例程——既是为了简洁，也因为本章末尾的练习之一要求你提出一个测试计划。

我们希望能够处理以下命令行：`type lotto.txt | TextProcessor.exe`

如果 `TextProcessor.exe` 没有从管道读取数据，控制台级别将抛出一个异常，指示管道数据未被读取。

> **注意** 为了使应用程序正常工作，`lotto.txt` 和 `TextProcessor.exe` 文件必须位于同一文件夹中。默认情况下，`TextProcessor.exe` 位于 `[Visual Studio 项目]\bin\debug` 文件夹中。你可以将 `TextProcessor.exe` 复制到包含 `lotto.txt` 文件的文件夹中，反之亦然，或者甚至可以将它们都复制到另一个文件夹中。

在 `TextProcessor` 的架构中，引导代码位于 `ReaderWriter` 程序集中。

`TextProcessor` 控制台应用程序必须调用引导代码，并实例化一个实现了 `IProcessor` 接口的本地类型。`TextProcessor` 的 `Main()` 方法实现如下（这是通过“引用”➤“添加引用”➤“项目”➤“ReaderWriter”添加对 `ReaderWriter` 项目引用的最佳时机）：

```csharp
using ReaderWriter;

namespace TextProcessor {

public static class Program {

static void Main(string[] args) {

Bootstrap.Process(args, new LottoTicketProcessor());

}

}

}
```

`TextProcessor.Main()` 将所有给定的参数（包含在 `args` 数组中）传递给实际的处理例程（`Bootstrap.Process()`）。`LottoTicketProcessor` 类实现了 `IProcessor` 接口，并将临时用于回显数据。`IProcessor` 接口定义如下：

```csharp
namespace ReaderWriter {

public interface IProcessor {

string Process(string input);

}

}
```

`IProcessor` 接口有一个单一方法 `Process()`，它接受一个待处理的字符串。返回值是处理后的字符串。

`LottoTicketProcessor` 的实现如下所示：

```csharp
using ReaderWriter;

namespace TextProcessor {

// TODO: 完成类的实现

class LottoTicketProcessor : IProcessor {

public string Process(string input) {

return input;

}

}

}
```

`Process()` 方法的实现接受 `input` 参数并将其作为结果返回。没有进行任何处理——仅仅是数据的重定向。

对于 `Bootstrap.Process()` 方法，我们本可以定义一个 `EchoProcessor` 类，然后传递该类。但请记住，目前我们只是在尝试组装各个部分，而 `EchoProcessor` 并不是我们将来会实际使用的类。真正的类是 `LottoTicketProcessor`，只是暂时它会充当回显的角色。

现在让我们看看 `ReaderWriter` 程序集的实现。在第一阶段，读写器也将保持最小化，这样我们就能看到所有部分就位并正常工作。

第一阶段将假设数据从控制台接收，并发送到控制台。以下是 `Bootstrap` 的实现：

```csharp
using System.IO;

namespace ReaderWriter {

public static class Bootstrap {

public static void Process(string[] args, IProcessor processor) {

TextReader reader = Console.In;

TextWriter writer = Console.Out;

writer.Write(processor.Process(reader.ReadToEnd()));

}

}

}
```

该实现执行两个主要步骤：分配流和操作流。在计算世界中，流是非常棒的东西，因为它们是一个通用概念，就像字符串缓冲区一样。流可以是文本文件、控制台输入，甚至是网络连接。流可以是基于文本的或二进制的——带有或不带格式化协议。因此，在处理流时，你不是专门与控制台或文件打交道，而是与像 `System.IO.TextReader` 和 `System.IO.TextWriter` 这样的接口打交道。

分配控制台流涉及将数据成员 `In` 和 `Out` 分别赋值给 `TextReader` 和 `TextWriter`。调用 `processor.Process()` 方法的代码将一个流发送给处理器，并等待作为另一个流发送的响应。

知道 `TextReader` 和 `TextWriter` 是通用接口，或者从技术上讲是抽象基类，我们可能会倾向于以这种方式重新设计 `IProcessor` 接口：

```csharp
namespace ReaderWriter {

public interface IProcessor {

void Process(TextReader input, TextWriter output);

}

}
```

这种 `IProcessor` 的声明并没有错，但我不会倾向于使用它，因为它依赖于 `TextReader` 和 `TextWriter` 接口。在我们的示例中，这是可以接受的，并且我们可能会发现它对我们的应用程序来说已经足够好了。但我喜欢保持通用性，然后在必要时再具体化。在本章后面，当我们处理二进制数据流时，我们需要具体化，并且将使用类似于刚才展示的接口声明。

> **注意** 根据经验法则，编写具体代码总是更容易，因为你可以轻松访问所需的方法和属性。从设计的角度来看，保持通用性更难。保持通用性的优点是代码更灵活，可以在多种上下文中使用。然而，你不应该将其作为一条硬性规定，要求所有代码都是通用的。经验法则是尽量通过使用接口来保持通用性，并由实现来定义具体细节。



