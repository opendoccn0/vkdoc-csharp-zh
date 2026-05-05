# 排版后的内容

在图 10-8 中，你会看到一堆无意义的字符，其中散布着一些文本。二进制文件与文本文件的不同之处在于，二进制文件的格式由读写二进制数据的程序自行决定。使用二进制文件的优点在于可以创建复杂的结构。缺点则是只有读写程序的开发者才知道文件包含什么内容。

二进制文件并不总是更小，但它们的效率更高，因为我们无需解析和处理数据。例如，在基于文本的彩票数据流读取器中，我们需要解析每一行，然后将该行文本拆分为各个字段，再将这些字段解析为整数并赋值给变量。而使用二进制文件，你只需创建一个二进制类型，然后读取或写入该类型即可。

在本节中，我们将继续以彩票预测应用程序为例。但这一次，我们将使用一个控制台来创建应用程序，该控制台将文本数据流转换为二进制数据流，然后再转换回文本流。你将看到如何通过将数据从一个应用程序发送到另一个应用程序，从而在流之间进行管道传输。当我们完成此应用程序的构建后，以下命令行将生效：`type lotto.txt | TextProcessor.exe | Text2Binary.exe | Binary2Text.exe`。通过 `type` 命令，命令行首先生成一个文本数据流。`TextProcessor.exe` 命令生成一个干净的数据流，然后通过管道传输到 `Text2Binary.exe`，后者生成一个二进制数据流。最后，二进制数据流通过 `Binary2Text.exe` 转换回文本流，并在控制台上显示数据。

`TextProcessor` 的架构是可行的——它实现了 `IProcessor` 接口，并采用了一种通用的架构来获取文件或控制台输入/输出流。然而，`IProcessor` 不适用于二进制流，因此我们需要实现一个新的接口和架构。

> **注意** 接下来的示例说明了一种常见情况：某个架构行之有效，且其设计理念可以应用于新的场景。令人惊讶的是，行不通的恰恰是原始架构的具体实现。你可能会想修改这个行之有效的架构，使其能适应新的场景。尽管你可能很想这么做，但请不要。通常，你创建的抽象会使架构变得复杂，并导致生成的代码更加复杂。你的挑战在于，要知道何时应该泛化一个架构，何时应该保留架构的设计理念但创建新的实现。

## 定义接口并实现外壳

在 .NET 中，数据流分为两种类型：二进制流和文本流。`TextWriter` 和 `TextReader` 类型用于读取基于文本的数据流。正如 `StringReader` 类型所演示的那样，在处理基于文本的流时，可以做出某些假设，例如能够在流中找到换行符。而对于二进制数据流，则无法做出此类假设。

二进制流有其自己的格式，只有执行读取或写入操作的程序才知道这种格式。

基于二进制流的类型可用于处理文本数据流，但这样做需要了解数据流的细节。请记住，.NET 为你提供了一个文本处理系统，该系统理解不同的 Unicode 代码页，这些代码页是特定的字符转换映射表。如果我们决定使用二进制流类型来操作文本流，就等于告诉 .NET 我们将自行管理 Unicode 代码页的细节。当然，我们并不想这样做。因此，我们绝不应该混合使用数据流。所以，对于我们的示例应用程序，我们需要设计两个不同的接口：一个用于从文本流到二进制流的转换，另一个用于从二进制流到文本流的转换。

> **注意** 有关 Unicode 和其他文本相关问题的更多信息，请参阅 MSDN 国际文本显示部分 (http://msdn2.microsoft.com/en-us/library/ms776131.aspx)。

以下是二进制到文本数据流的接口 `IBinary2TextProcessor`：

```csharp
using System.IO;

namespace Binary2Text
{
    public interface IBinary2TextProcessor {
        void Process(Stream input, TextWriter output);
    }
}
```

`IBinary2TextProcessor` 接口只有一个方法 `Process()`，它有两个参数：二进制流和文本流。`IBinary2TextProcessor` 的实现负责从二进制流读取数据并将数据保存到文本流。

文本到二进制的接口 `IText2BinaryProcessor` 遵循类似的接口设计，只是输入和输出流类型互换了。

```csharp
using System.IO;

namespace Text2Binary
{
    public interface IText2BinaryProcessor {
        void Process(TextReader input, Stream output);
    }
}
```

这两个接口声明都专注于将数据从一个流传输到另一个流。

二进制流接口的外壳与文本处理流的外壳类似，只是同时涉及了二进制流和文本流。`TextProcessor` 外壳负责确定数据流是来自控制台还是来自文件。当我们创建和操作二进制流时，我们仍然需要确定数据源。如果你理解使用文本流的机制，那么你很可能也会理解使用二进制流的机制。

以下是文本到二进制引导类的完整实现（我们需要在 `ReaderWriter` 项目中添加对 `Text2Binary` 项目的引用）：

```csharp
using System.IO;
using Text2Binary;

namespace ReaderWriter {
    public static class Text2BinaryBootstrap {
        public static void DisplayHelp() {
            Console.WriteLine("你需要帮助？现在？");
        }

        public static void Process(string[] args,
            IText2BinaryProcessor processor) {
            TextReader reader = null;
            Stream writer = null;

            if (args.Length == 0) {
                reader = Console.In;
                writer = Console.OpenStandardOutput();
            }
            else if (args.Length == 1) {
                if (args[0] == "-help") {
                    DisplayHelp();
                    return;
                }
                else {
                    reader = File.OpenText(args[0]);
                    writer = Console.OpenStandardOutput();
                }
            }
            else if (args.Length == 2) {
                if (args[0] == "-out") {
                    reader = Console.In;
                    writer = File.Open(args[1], FileMode.Create);
                }
                else {
                    DisplayHelp();
                    return;
                }
            }
            else if (args.Length == 3) {
                if (args[0] == "-out") {
                    reader = File.OpenText(args[2]);
                    writer = File.Open(args[1], FileMode.Create);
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

            processor.Process(reader, writer);
            writer.Close();

#if DEBUG_OUTPUT
            Console.WriteLine("参数个数(" + args.Length + ")");
            foreach( string argument in args) {
                Console.WriteLine("参数 (" + argument + ")");
            }
#endif
        }
    }
}
```

此实现与 `Bootstrap` 类几乎相同；差异部分已用粗体标出。请注意，我们没有使用预定义的 `Console.Out` 数据成员，而是调用了 `OpenStandardOutput()` 方法；并且没有使用 `File.CreateText()`，而是调用了 `File.Open()` 方法。

二进制到文本流外壳的实现与这个文本到二进制流外壳的实现几乎相同。你可以在本书的可下载源代码中找到它。

## 定义类型

将文本流转换为二进制流（或二进制流转换为文本流）的核心在于类型的定义。该类型可以是一个类或结构体，并且被标识为可读写的类型。标识一个可读写的类型是必要的，这样当 .NET 读取或写入该类型时，底层基础架构就知道该做什么。请记住，二进制数据流是一种只有处理程序才能理解的数据流。



.NET 在读写这些类型时，你需要添加标识符来告诉 .NET 该做什么。幸运的是，你不需要了解二进制序列化的内部细节，只需向 .NET 指明如何管理它即可。

以彩票预测示例为例，我们将定义一个表示彩票的类型。彩票将包含开奖日期、号码以及一个特别号码。以下是完整的声明：

```
namespace LottoLibrary {

[Serializable]

public class Ticket {

int[] _numbers;

int _bonus;

DateTime _drawDate;

public Ticket() { }

public Ticket(DateTime drawDate, int[] numbers, int bonus) {

_drawDate = drawDate;

_numbers = numbers;

_bonus = bonus;

}

public DateTime DrawDate {

get {

return _drawDate;

}

set {

_drawDate = value;

}

}

public int[] Numbers {

get {

return _numbers;

}

set {

_numbers = value;

}

}

public int Bonus {

get {

return _bonus;

}

set {

_bonus = value;

}

}

}

}
```

`Ticket` 是一个普通的数据类。不过，加粗的部分需要解释一下。第一个加粗部分是一对方括号，里面是标识符 `Serializable`，它代表一个 .NET *特性*。在 .NET 中，你可以描述类型、方法等。

特性是在特定上下文中使用的描述。与 `public` 和 `abstract` 这些从根本上描述类型行为方式的标识符不同，`Serializable` 特性仅在对象需要从内存转换为数据流或反向转换时，才描述类型的行为。根本性的描述对 .NET 运行时很重要，而 .NET 特性通常对运行时并不重要，但对运行时将要执行的库来说却很重要。

`Serializable` 特性描述了在声明类型时对其进行序列化的能力。当 `Ticket` 被转换为二进制流时，程序员除了将实例传递给数据流之外，无需做任何其他事情。数据流库会处理所有其他细节。

在 `Ticket` 的声明中，我们加粗了无参构造函数，以强调这种构造函数在将数据流转换为对象实例时是必需的。当二进制流恢复类型时，它们会实例化一个空对象，然后赋值数据成员。因此，在创建对象时，需要一个无参构造函数。

## 将文本流转换为二进制流

将流从文本转换为二进制涉及分解（解析）文本流、实例化 `Ticket` 实例、赋值数据成员，以及将实例保存到二进制流。所有这些步骤都在以下源代码中执行（我们需要在 `Text2Binary` 中引用 `LottoLibrary`）：

```
...
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;

namespace Text2Binary {

class LottoTicketProcessor : IText2BinaryProcessor {

public void Process(TextReader reader, Stream writer) {

StringBuilder retval = new StringBuilder();

while (reader.Peek() != -1) {

string lineOfText = reader.ReadLine();

string[] splitUpText = lineOfText.Split(new char[] { ' ' }); string[] dateSplit = splitUpText[0].Split('.');

LottoLibrary.Ticket ticket =

new LottoLibrary.Ticket(

new DateTime(

int.Parse(dateSplit[0]),

int.Parse(dateSplit[1]),

int.Parse(dateSplit[2])),

new int[] {

int.Parse(splitUpText[1]),

int.Parse(splitUpText[2]),

int.Parse(splitUpText[3]),

int.Parse(splitUpText[4]),

int.Parse(splitUpText[5]),

int.Parse(splitUpText[6]) },

int.Parse(splitUpText[7]));

BinaryFormatter formatter = new BinaryFormatter();

formatter.Serialize(writer, ticket);

}

}

}

}
```

代码通过读取一行文本然后分割字段来拆分文本流，这些字段随后使用 `int.Parse()` 方法转换为数字。这种拆分和转换的过程称为*数据封送*。*封送*是一个技术术语，用于描述将类型从一种介质转换为另一种介质。我们管理文本封送，而 .NET 管理二进制封送，并且仍在幕后工作。

`System.Runtime.Serialization.Formatters.Binary.BinaryFormatter` 类型管理将 `Ticket` 实例封送到二进制流的过程。`BinaryFormatter` 使用 `Serializable` 特性作为指示器，指明要将哪些内容封送到二进制流。本质上，从文本流转换为二进制流意味着将文本定义的彩票封送为 .NET 定义的彩票，然后再封送为二进制定义的彩票。因此，彩票的表示形式针对这三种介质分别进行管理。

## 将二进制流转换为文本流

将二进制流转换为文本流涉及使用 .NET 提供的格式化器创建一个 `Ticket` 实例，然后将其转换为文本。以下是完整的源代码（我们需要在 `Binary2Text` 中引用 `LottoLibrary`）：

```
...
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;

namespace Binary2Text {

class LottoTicketProcessor : IBinary2TextProcessor {

public void Process(Stream input, TextWriter output) {

StringBuilder builder = new StringBuilder();

try {

while (true) {

BinaryFormatter formatter = new BinaryFormatter();

LottoLibrary.Ticket ticket =

(LottoLibrary.Ticket)formatter.Deserialize(input);

builder.AppendFormat(

"{0}.{1}.{2} {3} {4} {5} {6} {7} {8} {9}\n",

ticket.DrawDate.Year,

ticket.DrawDate.Month,

ticket.DrawDate.Day,

ticket.Numbers[0],

ticket.Numbers[1],

ticket.Numbers[2],

ticket.Numbers[3],

ticket.Numbers[4],

ticket.Numbers[5],

ticket.Bonus);

}

}

catch (Exception e) {

}

output.Write(builder.ToString());

}

}

}
```

在代码中，`BinaryFormatter` 类从数据流中读取二进制流和一个类型。注意 `Deserialize()` 方法并没有询问要读取哪个类型。这样做没有必要，因为所有类型信息都保存在流中。`Deserialize()` 会读取一个对象，将对象与类型关联，实例化它，并填充数据成员。

在上面的代码清单中，加粗的代码（围绕何时读取何种类型）指出了反序列化变得棘手的地方。当 `BinaryFormatter` 处理二进制流时，它会读写对象。`BinaryFormatter` 会实例化它遇到的任何内容，并假定 `BinaryFormatter` 的调用者知道正在操作哪个类型。如果调用者不知道，则类型转换为特定类型将会失败，并抛出异常。

异常块是必需的，因为你不知道保存了多少个 `Ticket` 对象。（计数并未保存到流中。）.NET 提供了 `Position` 和 `Length` 属性来帮助确定是否还有实例需要读取，但这些属性仅适用于文件。如果正在读取的二进制流是控制台数据流，则没有长度或位置。唯一真正的解决方案是持续读取直到无法继续，然后假定处理完成。

## 意图与实现



