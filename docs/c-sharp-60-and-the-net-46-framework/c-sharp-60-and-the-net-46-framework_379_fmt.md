# StreamWriter 与 StreamReader

要查看`StreamWriter`类型的实际应用，创建一个名为`StreamWriterReaderApp`的新控制台应用程序项目，并导入`System.IO`。下面的`Main()`方法使用`File.CreateText()`方法在当前执行文件夹中创建一个名为`reminders.txt`的新文件。使用获取的`StreamWriter`对象，可以向新文件添加一些文本数据。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");

    // Get a StreamWriter and write string data.
    using(StreamWriter writer = File.CreateText("reminders.txt"))
    {
        writer.WriteLine("Don’t forget Mother’s Day this year...");
        writer.WriteLine("Don’t forget Father’s Day this year...");
        writer.WriteLine("Don’t forget these numbers:");
        for(int i = 0; i < 10; i++)
            writer.Write(i + " ");

        // Insert a new line.
        writer.Write(writer.NewLine);
    }

    Console.WriteLine("Created file and wrote some thoughts...");
    Console.ReadLine();
}
```

运行此程序后，可以检查这个新文件的内容（参见图 20-3）。你会在当前应用程序的`bin\Debug`文件夹下找到此文件，因为在调用`CreateText()`时没有指定绝对路径。

![9781484213339_Fig20-03.jpg](img/image01787.jpeg)

图 20-3. `*.txt`文件的内容

## 从文本文件读取

接下来，你将学习如何使用相应的`StreamReader`类型以编程方式从文件读取数据。回顾一下，该类派生自抽象类`TextReader`，它提供了表 20-9 中描述的功能。

表 20-9. `TextReader`核心成员

| 成员 | 含义 |
| --- | --- |
| `Peek()` | 返回下一个可用字符（表示为整数），而不实际更改读取器的位置。值`-1`表示已到达流的末尾。 |
| `Read()` `ReadAsync()` | 从输入流读取数据。 |
| `ReadBlock()` `ReadBlockAsync()` | 从当前流读取指定最大数量的字符，并将数据写入缓冲区，从指定索引开始。 |
| `ReadLine()` `ReadLineAsync()` | 从当前流读取一行字符，并将数据作为字符串返回（`null`字符串表示 EOF）。 |
| `ReadToEnd()` `ReadToEndAsync()` | 从当前位置读取所有字符直到流的末尾，并将它们作为单个字符串返回。 |

如果现在扩展现有示例应用程序以使用`StreamReader`，则可以读取`reminders.txt`文件中的文本数据，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");
    ...
    // Now read data from file.
    Console.WriteLine("Here are your thoughts:\n");
    using(StreamReader sr = File.OpenText("reminders.txt"))
    {
        string input = null;
        while ((input = sr.ReadLine()) != null)
        {
            Console.WriteLine (input);
        }
    }
    Console.ReadLine();
}
```

运行程序后，你将看到`reminders.txt`中的字符数据显示在控制台上。

## 直接创建 StreamWriter/StreamReader 类型

使用`System.IO`中的类型时，令人困惑的一个方面是，通常可以使用不同的方法实现相同的结果。例如，你已经看到可以使用`CreateText()`方法通过`File`或`FileInfo`类型获取`StreamWriter`。碰巧，你还可以通过另一种方式使用`StreamWriter`和`StreamReader`：直接创建它们。例如，你可以按如下方式改造当前应用程序：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");

    // Get a StreamWriter and write string data.
    using(StreamWriter writer = new StreamWriter("reminders.txt"))
    {
        ...
    }

    // Now read data from file.
    using(StreamReader sr = new StreamReader("reminders.txt"))
    {
        ...
    }
}
```

虽然看到这么多看似相同的文件 I/O 方法可能会让人有点困惑，但请记住，最终结果是更大的灵活性。无论如何，既然你已经了解了如何使用`StreamWriter`和`StreamReader`类型在给定文件之间移动字符数据，那么现在可以准备检查`StringWriter`和`StringReader`类的作用了。

![Image](img/image01664.jpeg) **源代码** 你可以在`Chapter 20`子目录中找到`StreamWriterReaderApp`项目。

## 使用 StringWriter 和 StringReader

你可以使用`StringWriter`和`StringReader`类型将文本信息视为内存中的字符流。当你想要将基于字符的信息追加到底层缓冲区时，这可能会很有帮助。以下控制台应用程序项目（名为`StringReaderWriterApp`）通过将一块字符串数据写入`StringWriter`对象（而不是本地硬盘上的文件）来说明这一点（不要忘记导入`System.IO`）：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StringWriter / StringReader *****\n");

    // Create a StringWriter and emit character data to memory.
    using(StringWriter strWriter = new StringWriter())
    {
        strWriter.WriteLine("Don’t forget Mother’s Day this year...");
        // Get a copy of the contents (stored in a string) and dump
        // to console.
        Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);
    }
    Console.ReadLine();
}
```

`StringWriter`和`StreamWriter`都派生自同一个基类（`TextWriter`），因此写入逻辑或多或少是相同的。但是，鉴于`StringWriter`的性质，你还应该知道此类允许你使用以下`GetStringBuilder()`方法来提取`System.Text.StringBuilder`对象：

## 使用`BinaryWriter`和`BinaryReader`

```csharp
using (StringWriter strWriter = new StringWriter())
{
  strWriter.WriteLine("Don’t forget Mother’s Day this year...");
  Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);

  // Get the internal StringBuilder.
  StringBuilder sb = strWriter.GetStringBuilder();
  sb.Insert(0, "Hey!! ");
  Console.WriteLine("-> {0}", sb.ToString());
  sb.Remove(0, "Hey!! ".Length);
  Console.WriteLine("-> {0}", sb.ToString());
}
```

当你想从字符数据流中读取时，可以使用相应的`StringReader`类型，该类型（正如你所期望的）功能与相关的`StreamReader`类相同。实际上，`StringReader`类所做的只是重写继承的成员以从字符数据块中读取，而不是从文件中读取，如下所示：

```csharp
using (StringWriter strWriter = new StringWriter())
{
  strWriter.WriteLine("Don’t forget Mother’s Day this year...");
  Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);

  // Read data from the StringWriter.
  using (StringReader strReader = new StringReader(strWriter.ToString()))
  {
    string input = null;
    while ((input = strReader.ReadLine()) != null)
    {
      Console.WriteLine(input);
    }
  }
}
```

![Image](img/image01664.jpeg) **源代码** 你可以在`Chapter 20`子目录中找到`StringReaderWriterApp`项目。

本节中你将检查的最后一组写入器/读取器是`BinaryReader`和`BinaryWriter`。两者都直接派生自`System.Object`。这些类型允许你以紧凑的二进制格式将离散数据类型读写到底层流。`BinaryWriter`类定义了一个高度重载的`Write()`方法，用于将数据类型放入底层流。除了`Write()`成员之外，`BinaryWriter`还提供了其他成员，允许你获取或设置`Stream`派生类型；它还支持对数据的随机访问（参见表 20-10）。

表 20-10. `BinaryWriter` 核心成员

| 成员 | 含义 |
| --- | --- |
| `BaseStream` | 此只读属性提供对 `BinaryWriter` 对象所用基础流的访问。 |
| `Close()` | 此方法关闭二进制流。 |
| `Flush()` | 此方法刷新二进制流。 |
| `Seek()` | 此方法设置当前流中的位置。 |
| `Write()` | 此方法将一个值写入当前流。 |

`BinaryReader` 类通过表 20-11 中描述的成员补充了 `BinaryWriter` 所提供的功能。

表 20-11. `BinaryReader` 核心成员

| 成员 | 含义 |
| --- | --- |
| `BaseStream` | 此只读属性提供对 `BinaryReader` 对象所用基础流的访问。 |
| `Close()` | 此方法关闭二进制读取器。 |
| `PeekChar()` | 此方法返回下一个可用字符，但不推进流中的位置。 |
| `Read()` | 此方法读取一组给定的字节或字符，并将其存储到传入的数组中。 |
| `ReadXXXX()` | `BinaryReader` 类定义了多种读取方法，用于从流中获取下一个类型（例如 `ReadBoolean()`、`ReadByte()` 和 `ReadInt32()`）。 |

以下示例（一个名为 `BinaryWriterReader` 的控制台应用程序项目）将多种数据类型写入一个新的 `*.dat` 文件：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 使用 Binary 写入器/读取器的乐趣 *****\n");

  // 为文件打开一个二进制写入器。
  FileInfo f = new FileInfo("BinFile.dat");
  using(BinaryWriter bw = new BinaryWriter(f.OpenWrite()))
  {
    // 打印 BaseStream 的类型。
    // （本例中为 System.IO.FileStream）。
    Console.WriteLine("基础流是: {0}", bw.BaseStream);

    // 创建一些要保存到文件中的数据。
    double aDouble = 1234.67;
    int anInt = 34567;
    string aString = "A, B, C";

    // 写入数据。
    bw.Write(aDouble);
    bw.Write(anInt);
    bw.Write(aString);
  }
  Console.WriteLine("完成！");
  Console.ReadLine();
}
```

请注意，`FileInfo.OpenWrite()` 返回的 `FileStream` 对象是如何传递给 `BinaryWriter` 类型的构造函数的。使用这种技术可以轻松地在写入数据之前分层添加一个流。注意，`BinaryWriter` 的构造函数接受任何派生自 `Stream` 的类型（例如 `FileStream`、`MemoryStream` 或 `BufferedStream`）。因此，只需提供一个有效的 `MemoryStream` 对象，即可轻松地将二进制数据写入内存。

要从 `BinFile.dat` 文件中读取数据，`BinaryReader` 类型提供了多种选项。在这里，你调用各种以读取为中心的成员来从文件流中提取每一块数据：

```csharp
static void Main(string[] args)
{
...
  FileInfo f = new FileInfo("BinFile.dat");
...
  // 从流中读取二进制数据。
  using(BinaryReader br = new BinaryReader(f.OpenRead()))
  {
    Console.WriteLine(br.ReadDouble());
    Console.WriteLine(br.ReadInt32());
    Console.WriteLine(br.ReadString());
  }
  Console.ReadLine();
}
```

![Image](img/image01664.jpeg) **源代码** 你可以在第 20 章子目录中找到 `BinaryWriterReader` 应用程序。

## 以编程方式监视文件

现在你已经对各种读取器和写入器的使用有了更好的理解，接下来将介绍 `FileSystemWatcher` 类的作用。当你希望以编程方式监视（或“观察”）系统上的文件时，此类型非常有用。具体来说，你可以指示 `FileSystemWatcher` 类型监视文件，以发现 `System.IO.NotifyFilters` 枚举指定的任何操作（这些成员大多不言自明，但你仍应查阅 .NET Framework 4.6 SDK 文档以获取更多详细信息）。

```csharp
public enum NotifyFilters
{
  Attributes, CreationTime,
  DirectoryName, FileName,
  LastAccess, LastWrite,
  Security, Size
}
```

要开始使用 `FileSystemWatcher` 类型，你需要设置 `Path` 属性来指定包含要监视文件的目录名称（和位置），以及设置 `Filter` 属性来定义要监视文件的文件扩展名。

此时，你可以选择处理 `Changed`、`Created` 和 `Deleted` 事件，这些事件都与 `FileSystemEventHandler` 委托协同工作。此委托可以调用任何符合以下模式的方法：

## 使用FileSystemWatcher监视文件

```
// FileSystemEventHandler 委托必须指向
// 符合以下签名的方法。
void MyNotificationHandler(object source, FileSystemEventArgs e)
```

你还可以使用 `RenamedEventHandler` 委托类型处理 `Renamed` 事件，该委托可以调用符合以下签名的方法：

```
// RenamedEventHandler 委托必须指向
// 符合以下签名的方法。
void MyRenamedHandler(object source, RenamedEventArgs e)
```

虽然你可以使用传统的委托/事件语法来处理每个事件，但你当然也可以使用 lambda 表达式语法（如果你感兴趣，此项目的可下载代码使用了 lambda 语法）。

接下来，让我们看一下监视文件的过程。假设你已在 `C:` 驱动器上创建了一个名为 `MyFolder` 的新目录，其中包含各种 `*.txt` 文件（名称随意）。以下控制台应用程序项目（名为 `MyDirectoryWatcher`）监视 `MyFolder` 目录中的 `*.txt` 文件，并在文件被创建、删除、修改或重命名时打印消息：

```
static void Main(string[] args)
{
  Console.WriteLine("***** 神奇的文件监视器应用 *****\n");
  // 设置要监视的目录路径。
  FileSystemWatcher watcher = new FileSystemWatcher();
  try
  {
    watcher.Path = @"C:\MyFolder";
  }
  catch(ArgumentException ex)
  {
    Console.WriteLine(ex.Message);
    return;
  }
  // 设置要监视的内容。
  watcher.NotifyFilter = NotifyFilters.LastAccess
    | NotifyFilters.LastWrite
    | NotifyFilters.FileName
    | NotifyFilters.DirectoryName;

  // 仅监视文本文件。
  watcher.Filter = "*.txt";

  // 添加事件处理程序。
  watcher.Changed += new FileSystemEventHandler(OnChanged);
  watcher.Created += new FileSystemEventHandler(OnChanged);
  watcher.Deleted += new FileSystemEventHandler(OnChanged);
  watcher.Renamed += new RenamedEventHandler(OnRenamed);

  // 开始监视目录。
  watcher.EnableRaisingEvents = true;

  // 等待用户退出程序。
  Console.WriteLine(@"按 'q' 键退出应用。");
  while(Console.Read()!='q')
  ;
}
```

以下两个事件处理程序只是打印当前的文件修改信息：

```
static void OnChanged(object source, FileSystemEventArgs e)
{
  // 指定文件被更改、创建或删除时要执行的操作。
  Console.WriteLine("文件: {0} {1}!", e.FullPath, e.ChangeType);
}

static void OnRenamed(object source, RenamedEventArgs e)
{
  // 指定文件被重命名时要执行的操作。
  Console.WriteLine("文件: {0} 重命名为 {1}", e.OldFullPath, e.FullPath);
}
```

要测试此程序，请运行应用程序并打开 Windows 资源管理器。尝试重命名你的文件、创建一个 `*.txt` 文件、删除一个 `*.txt` 文件等。你将看到关于 `MyFolder` 中文本文件状态的各种信息生成，如下例所示：

```
***** 神奇的文件监视器应用 *****

按 'q' 键退出应用。
文件: C:\MyFolder\新建文本文档.txt 已创建！
文件: C:\MyFolder\新建文本文档.txt 重命名为 C:\MyFolder\Hello.txt
文件: C:\MyFolder\Hello.txt 已更改！
文件: C:\MyFolder\Hello.txt 已更改！
文件: C:\MyFolder\Hello.txt 已删除！
```

![Image](img/image01664.jpeg) **源代码** 你可以在第 20 章子目录中找到 `MyDirectoryWatcher` 应用程序。

本章介绍了 .NET 平台中的基本 I/O 操作。虽然你肯定会在许多应用程序中使用这些技术，但你可能还会发现*对象序列化*服务可以极大地简化持久化大量数据的方式。

## 理解对象序列化

术语*序列化*描述了将对象的状态持久化（并可能传输）到流（例如，文件流和内存流）中的过程。持久化的数据序列包含重建（或*反序列化*）对象状态以供以后使用所需的所有必要信息。使用此技术可以轻松地以各种格式保存大量数据。在许多情况下，使用序列化服务保存应用程序数据比使用`System.IO`命名空间中的读取器/写入器所需的代码更少。

例如，假设你想创建一个基于 GUI 的桌面应用程序，该应用程序提供一种让最终用户保存其偏好设置（例如，窗口颜色和字体大小）的方法。为此，你可以定义一个名为`UserPrefs`的类，该类封装了大约 20 个字段数据。现在，如果你使用`System.IO.BinaryWriter`类型，则需要*手动*保存`UserPrefs`对象的每个字段。同样，如果你要将数据从文件加载回内存，则需要使用`System.IO.BinaryReader`并（再次）*手动*读取每个值以重新配置一个新的`UserPrefs`对象。

这些都是可行的，但你可以通过使用`[Serializable]`属性标记`UserPrefs`类来节省大量时间，如下所示：

```
[Serializable]
public class UserPrefs
{
  public string WindowColor;
  public int FontSize;
}
```

这样做意味着你只需几行代码即可持久化对象的整个状态。暂时不要纠结于细节，请考虑以下`Main()`方法：

```
static void Main(string[] args)
{
  UserPrefs userData= new UserPrefs();
  userData.WindowColor = "Yellow";
  userData.FontSize = 50;

  // BinaryFormatter 以二进制格式持久化状态数据。
  // 你需要导入 System.Runtime.Serialization.Formatters.Binary
  // 才能访问 BinaryFormatter。
  BinaryFormatter binFormat = new BinaryFormatter();

  // 将对象存储到本地文件中。
  using(Stream fStream = new FileStream("user.dat",
    FileMode.Create, FileAccess.Write, FileShare.None))
  {
    binFormat.Serialize(fStream, userData);
  }
  Console.ReadLine();
}
```

.NET 对象序列化使得持久化对象变得容易；然而，幕后使用的过程相当复杂。例如，当对象被持久化到流时，所有关联的数据（例如，基类数据和包含的对象）也会自动序列化。因此，如果你尝试持久化一个派生类，继承链上的所有数据都会随之而来。正如你将看到的，你使用对象图来表示一组相互关联的对象。

.NET 序列化服务还允许你以多种格式持久化对象图。前面的代码示例使用了`BinaryFormatter`类型；因此，`UserPrefs`对象的状态被持久化为紧凑的二进制格式。你还可以使用其他类型将对象图持久化为 SOAP 或 XML 格式。当你需要确保持久化的对象能够跨操作系统、语言和架构良好地传输时，这些格式会非常有用。

![Image](img/image01664.jpeg) **注意** WCF 更喜欢使用略有不同的机制来序列化/反序列化进出 WCF 服务操作的对象；它使用`[DataContract]`和`[DataMember]`属性。你将在第 25 章中了解更多相关信息。

最后，要理解你可以将对象图持久化到`任何`派生自`System.IO.Stream`的类型中。在前面的示例中，你使用了`FileStream`类型将`UserPrefs`对象持久化到本地文件中。但是，如果你更愿意将对象存储到内存的特定区域，则可以改用`MemoryStream`类型。重要的是数据序列能够正确表示图中对象的状态。

# 对象图的作用

如前所述，当对象被序列化时，CLR 会考虑所有相关对象，以确保数据被正确持久化。这组相关对象被称为`对象图`。对象图提供了一种简单的方法来记录一组项目如何相互引用。请注意，对象图`并不`表示 OOP 的 is-a 或 has-a 关系。相反，你可以将对象图中的箭头解读为“需要”或“依赖于”。

对象图中的每个对象都被分配了一个唯一的数值。请记住，分配给对象图中成员的数值是任意的，对外部世界没有实际意义。

一旦你为所有对象分配了数值，对象图就可以记录每个对象的依赖关系集。

例如，假设你创建了一组类来模拟一些汽车（当然）。你有一个名为`Car`的基类，它有一个`Radio`。另一个名为`JamesBondCar`的类扩展了`Car`基类型。图 20-4 显示了一个可能的对象图，它模拟了这些关系。

![9781484213339_Fig20-04.jpg](img/image01788.jpeg)

图 20-4. 一个简单的对象图

在读取对象图时，你可以在连接箭头时使用短语`依赖于`或`引用`。因此，在图 20-4 中，你可以看到`Car`引用了`Radio`类（鉴于 has-a 关系）。`JamesBondCar`引用了`Car`（鉴于 is-a 关系），也引用了`Radio`（它继承了此受保护的成员变量）。

当然，CLR 不会在内存中绘制图片来表示相关对象的图。相反，图 20-4 中记录的关系由一个数学公式表示，看起来像这样：

```
[Car 3, ref 2], [Radio 2], [JamesBondCar 1, ref 3, ref 2]
```

如果你解析这个公式，你可以看到对象 3（`Car`）依赖于对象 2（`Radio`）。对象 2，即`Radio`，是一个独行侠，不需要任何人。最后，对象 1（`JamesBondCar`）依赖于对象 3 以及对象 2。无论如何，当你序列化或反序列化`JamesBondCar`的实例时，对象图确保`Radio`和`Car`类型也参与该过程。

序列化过程的美妙之处在于，表示对象之间关系的图会在幕后自动建立。然而，正如你将在本章后面看到的，你可以通过使用属性和接口自定义序列化过程，从而更深入地参与给定对象图的构建。

> ![Image](img/image01664.jpeg) **注意** 严格来说，`XmlSerializer`类型（本章后面会介绍）不使用对象图来持久化状态；但是，该类型仍然以可预测的方式序列化和反序列化相关对象。

## 配置对象以进行序列化