# 20. 文件 I/O 与对象序列化

在创建桌面应用程序时，在用户会话之间保存信息的能力是司空见惯的。本章将从 .NET 框架的角度探讨许多与 I/O 相关的主题。首要任务是探索 `System.IO` 命名空间中定义的核心类型，并学习如何以编程方式修改机器的目录和文件结构。接下来的任务是探索从基于字符、基于二进制、基于字符串和基于内存的数据存储中进行读取和写入的各种方法。

在学习了如何使用核心 I/O 类型操作文件和目录之后，你将研究对象序列化的相关主题。你可以使用对象序列化将对象的状态持久化到（或从）任何 `System.IO.Stream` 派生类型中检索。当你希望使用各种远程处理技术（如 Windows Communication Foundation）将对象复制到远程计算机时，序列化对象的能力至关重要。然而，序列化本身也非常有用，并且很可能在你众多的 .NET 应用程序（无论是否分布式）中发挥作用。

> **注意**
> 为确保你能运行本章中的每个示例，请以管理员权限启动 Visual Studio（只需右键单击 Visual Studio 图标并选择**以管理员身份运行**）。如果不这样做，在访问计算机文件系统时可能会遇到运行时安全异常。

## 探索 `System.IO` 命名空间

在 .NET 框架中，`System.IO` 命名空间是基类库中专用于基于文件（和基于内存）的输入输出（I/O）服务的区域。与任何命名空间一样，`System.IO` 定义了一组类、接口、枚举、结构和委托，其中大部分可以在 `mscorlib.dll` 中找到。除了 `mscorlib.dll` 中包含的类型外，`System.dll` 程序集还定义了 `System.IO` 命名空间的附加成员。请注意，所有 Visual Studio 项目都会自动引用这两个程序集。

`System.IO` 命名空间中的许多类型专注于对物理目录和文件的编程操作。然而，其他类型则提供对字符串缓冲区以及原始内存位置进行数据读写支持。表 20-1 概述了核心（非抽象）类，提供了 `System.IO` 中功能的路线图。

### 表 20-1. `System.IO` 命名空间的关键成员

| 非抽象 I/O 类类型 | 含义 |
| --- | --- |
| `BinaryReader` / `BinaryWriter` | 这些类允许你将原始数据类型（整数、布尔值、字符串等）作为二进制值进行存储和检索。 |
| `BufferedStream` | 此类为字节流提供临时存储，你可以稍后将其提交到存储。 |
| `Directory` / `DirectoryInfo` | 你使用这些类来操作机器的目录结构。`Directory` 类型通过静态成员公开功能，而 `DirectoryInfo` 类型则通过有效的对象引用公开类似功能。 |
| `DriveInfo` | 此类提供有关给定机器使用的驱动器的详细信息。 |
| `File` / `FileInfo` | 你使用这些类来操作机器的文件集。`File` 类型通过静态成员公开功能，而 `FileInfo` 类型则通过有效的对象引用公开类似功能。 |
| `FileStream` | 此类提供对以字节流表示的数据的随机文件访问（例如，定位功能）。 |
| `FileSystemWatcher` | 此类允许你监视指定目录中外部文件的修改。 |
| `MemoryStream` | 此类提供对存储在内存中（而非物理文件中）的流式数据的随机访问。 |
| `Path` | 此类以平台无关的方式对包含文件或目录路径信息的 `System.String` 类型执行操作。 |
| `StreamWriter` / `StreamReader` | 使用这些类可以将文本信息存储到文件中（或从文件中检索）。这些类型不支持随机文件访问。 |
| `StringWriter` / `StringReader` | 与 `StreamReader`/`StreamWriter` 类类似，这些类也处理文本信息。不过，其底层存储是字符串缓冲区，而非物理文件。 |

除了这些具体的类类型之外，`System.IO` 还定义了许多枚举以及一组抽象类（例如 `Stream`、`TextReader` 和 `TextWriter`），这些抽象类为所有子类定义了一个共享的多态接口。本章将介绍其中的许多类型。

## `Directory(Info)` 和 `File(Info)` 类型

`System.IO` 提供了四个类，允许你操作单个文件，以及与机器的目录结构进行交互。前两种类型 `Directory` 和 `File` 通过各种静态成员公开创建、删除、复制和移动操作。密切相关的 `FileInfo` 和 `DirectoryInfo` 类型则通过实例级方法公开类似的功能（因此，必须使用 `new` 关键字来分配它们）。在图 20-1 中，`Directory` 和 `File` 类直接扩展了 `System.Object`，而 `DirectoryInfo` 和 `FileInfo` 则派生自抽象的 `FileSystemInfo` 类型。

![A340876_8_En_20_Fig1_HTML.jpg](img/A340876_8_En_20_Fig1_HTML.jpg)

图 20-1. 以文件和目录为中心的类型

`FileInfo` 和 `DirectoryInfo` 通常是获取文件或目录完整详细信息（例如，创建时间或读/写能力）的更好选择，因为它们的成员倾向于返回强类型对象。相比之下，`Directory` 和 `File` 类的成员倾向于返回简单的字符串值，而不是强类型对象。然而，这只是一个指导原则；在许多情况下，使用 `File`/`FileInfo` 或 `Directory`/`DirectoryInfo` 可以完成相同的工作。

## 抽象的 `FileSystemInfo` 基类

`DirectoryInfo` 和 `FileInfo` 类型从抽象的 `FileSystemInfo` 基类继承了许多行为。在大多数情况下，你可以使用 `FileSystemInfo` 类的成员来发现给定文件或目录的一般特征（例如创建时间、各种属性等）。表 20-2 列出了一些核心的感兴趣属性。

### 表 20-2. `FileSystemInfo` 属性

| 属性 | 含义 |
| --- | --- |
| `Attributes` | 获取或设置与当前文件关联的属性，这些属性由 `FileAttributes` 枚举表示（例如，文件或目录是只读、加密、隐藏还是压缩？） |
| `CreationTime` | 获取或设置当前文件或目录的创建时间 |
| `Exists` | 确定给定的文件或目录是否存在 |
| `Extension` | 检索文件的扩展名 |
| `FullName` | 获取目录或文件的完整路径 |
| `LastAccessTime` | 获取或设置上次访问当前文件或目录的时间 |
| `LastWriteTime` | 获取或设置上次写入当前文件或目录的时间 |
| `Name` | 获取当前文件或目录的名称 |

`FileSystemInfo` 还定义了 `Delete()` 方法。派生类型实现此方法以从硬盘驱动器删除给定的文件或目录。此外，在获取属性信息之前，可以调用 `Refresh()` 以确保有关当前文件（或目录）的统计信息不是过时的。

## 使用 `DirectoryInfo` 类型

你将研究的第一个可创建的 I/O 中心类型是 `DirectoryInfo` 类。此类包含一组用于创建、移动、删除和枚举目录及子目录的成员。除了其基类（`FileSystemInfo`）提供的功能外，`DirectoryInfo` 还提供了表 20-3 中详述的关键成员。

### 表 20-3. `DirectoryInfo` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Create()` | 根据给定的路径名称创建目录（或一组子目录） |
| `CreateSubdirectory()` | 根据给定的路径名称创建目录（或一组子目录） |
| `Delete()` | 删除目录及其所有内容 |
| `GetDirectories()` | 返回一个 `DirectoryInfo` 对象数组，表示当前目录中的所有子目录 |
| `GetFiles()` | 检索一个 `FileInfo` 对象数组，表示给定目录中的一组文件 |
| `MoveTo()` | 将目录及其内容移动到新路径 |
| `Parent` | 检索此目录的父目录 |
| `Root` | 获取路径的根部分 |

使用 `DirectoryInfo` 类型时，首先需要将特定的目录路径作为构造函数参数传入。如果你想获取当前工作目录（即正在执行的应用程序所在的目录），可以使用点号（`.`）表示法。以下是一些示例：

### 使用 `DirectoryInfo` 类型枚举文件

除了获取现有目录的基本详细信息外，你还可以扩展当前示例，使用 `DirectoryInfo` 类型的一些方法。首先，你可以利用 `GetFiles()` 方法来获取位于 `C:\Windows\Web\Wallpaper` 目录中的所有 `*.jpg` 文件的信息。

**注意：** 如果你的机器上没有 `C:\Windows\Web\Wallpaper` 目录，请修改此代码以读取你机器上某个目录中的文件（例如，从 `C:\Windows` 目录中读取所有 `*.bmp` 文件）。

`GetFiles()` 方法返回一个 `FileInfo` 对象数组，每个对象都公开了特定文件的详细信息（你将在本章后面了解 `FileInfo` 类型的全部细节）。假设你已经在 `Program` 类中编写了以下静态方法，并从 `Main()` 中调用它：

```csharp
static void DisplayImageFiles()
{
    DirectoryInfo dir = new DirectoryInfo(@"C:\Windows\Web\Wallpaper");
    // 获取所有扩展名为 *.jpg 的文件。
    FileInfo[] imageFiles = dir.GetFiles("*.jpg", SearchOption.AllDirectories);
    // 找到了多少个文件？
    Console.WriteLine("找到 {0} 个 *.jpg 文件\n", imageFiles.Length);
    // 现在输出每个文件的信息。
    foreach (FileInfo f in imageFiles)
    {
        Console.WriteLine("***************************");
        Console.WriteLine("文件名: {0}", f.Name);
        Console.WriteLine("文件大小: {0}", f.Length);
        Console.WriteLine("创建时间: {0}", f.CreationTime);
        Console.WriteLine("属性: {0}", f.Attributes);
        Console.WriteLine("***************************\n");
    }
}
```

请注意，在调用 `GetFiles()` 时指定了搜索选项；这样做是为了查找根目录下的所有子目录。运行应用程序后，你将看到所有匹配搜索模式的文件列表。

### 使用 `DirectoryInfo` 类型创建子目录

你可以使用 `DirectoryInfo.CreateSubdirectory()` 方法以编程方式扩展目录结构。该方法可以在一次函数调用中创建单个子目录，也可以创建多个嵌套子目录。以下方法演示了如何操作，通过一些自定义子目录扩展 `C:` 盘的目录结构：

```csharp
static void ModifyAppDirectory()
{
    DirectoryInfo dir = new DirectoryInfo(@"C:\");
    // 在应用程序目录下创建 \MyFolder。
    dir.CreateSubdirectory("MyFolder");
    // 在应用程序目录下创建 \MyFolder2\Data。
    dir.CreateSubdirectory(@"MyFolder2\Data");
}
```

你不需要捕获 `CreateSubdirectory()` 方法的返回值，但应该知道，成功执行后会返回一个表示新创建项的 `DirectoryInfo` 对象。考虑对上一个方法进行如下更新。注意 `DirectoryInfo` 构造函数中的点号表示法，它让你能够访问应用程序的安装点。

```csharp
static void ModifyAppDirectory()
{
    DirectoryInfo dir = new DirectoryInfo(".");
    // 在初始目录下创建 \MyFolder。
    dir.CreateSubdirectory("MyFolder");
    // 捕获返回的 DirectoryInfo 对象。
    DirectoryInfo myDataFolder = dir.CreateSubdirectory(@"MyFolder2\Data");
    // 输出路径到 ..\MyFolder2\Data。
    Console.WriteLine("新文件夹位于: {0}", myDataFolder);
}
```

如果你在 `Main()` 中调用此方法，并使用 Windows 资源管理器检查你的 Windows 目录，你将看到新的子目录已存在且可用。

### 使用 `Directory` 类型

你已经见识了 `DirectoryInfo` 类型的实际应用；现在可以学习 `Directory` 类型了。在大多数情况下，`Directory` 的静态成员模仿了 `DirectoryInfo` 定义的实例级成员所提供的功能。但请记住，`Directory` 的成员通常返回字符串数据，而不是强类型的 `FileInfo`/`DirectoryInfo` 对象。

现在让我们看看 `Directory` 类型的一些功能；这个最后的辅助函数会显示映射到当前计算机的所有驱动器的名称（使用 `Directory.GetLogicalDrives()` 方法），并使用静态的 `Directory.Delete()` 方法删除之前创建的 `\MyFolder` 和 `\MyFolder2\Data` 子目录。

```csharp
static void FunWithDirectoryType()
{
    // 列出当前计算机上的所有驱动器。
    string[] drives = Directory.GetLogicalDrives();
    Console.WriteLine("以下是你的驱动器:");
    foreach (string s in drives)
        Console.WriteLine("--> {0} ", s);
    // 删除已创建的内容。
    Console.WriteLine("按 Enter 键删除目录");
    Console.ReadLine();
    try
    {
        Directory.Delete(@"C:\MyFolder");
        // 第二个参数指定是否要销毁任何子目录。
        Directory.Delete(@"C:\MyFolder2", true);
    }
    catch (IOException e)
    {
        Console.WriteLine(e.Message);
    }
}
```

## 源代码

你可以在第 20 章子目录中找到 `DirectoryApp` 项目。

### 使用 `DriveInfo` 类类型

`System.IO` 命名空间提供了一个名为 `DriveInfo` 的类。与 `Directory.GetLogicalDrives()` 类似，静态方法 `DriveInfo.GetDrives()` 允许你发现机器上驱动器的名称。然而，与 `Directory.GetLogicalDrives()` 不同的是，`DriveInfo` 提供了许多其他详细信息（例如，驱动器类型、可用空间和卷标）。请考虑以下定义在名为 `DriveInfoApp` 的新控制台应用程序项目中的 `Program` 类（不要忘记导入 `System.IO`）：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with DriveInfo *****\n");
        // 获取所有驱动器的信息。
        DriveInfo[] myDrives = DriveInfo.GetDrives();
        // 现在打印驱动器统计信息。
        foreach(DriveInfo d in myDrives)
        {
            Console.WriteLine("Name: {0}", d.Name);
            Console.WriteLine("Type: {0}", d.DriveType);
            // 检查驱动器是否已挂载。
            if(d.IsReady)
            {
                Console.WriteLine("Free space: {0}", d.TotalFreeSpace);
                Console.WriteLine("Format: {0}", d.DriveFormat);
                Console.WriteLine("Label: {0}", d.VolumeLabel);
            }
            Console.WriteLine();
        }
        Console.ReadLine();
    }
}
```

以下是可能的输出：

```
***** Fun with DriveInfo *****
Name: C:\
Type: Fixed
Free space: 791699763200
Format: NTFS
Label: Windows10_OS
Name: D:\
Type: Fixed
Free space: 23804067840
Format: NTFS
Label: LENOVO
Press any key to continue . . .
```

至此，你已经研究了 `Directory`、`DirectoryInfo` 和 `DriveInfo` 类的一些核心行为。接下来，你将学习如何创建、打开、关闭和销毁填充给定目录的文件。

## 源代码

你可以在 `Chapter` `20` 子目录中找到 `DriveInfoApp` 项目。

### 使用 `FileInfo` 类

如之前的 `DirectoryApp` 示例所示，`FileInfo` 类允许你获取硬盘上现有文件的详细信息（例如，创建时间、大小和文件属性），并有助于创建、复制、移动和销毁文件。除了从 `FileSystemInfo` 继承的功能集之外，你还可以找到一些 `FileInfo` 类独有的核心成员，如表 20-4 所述。

**表 20-4.** `FileInfo` 核心成员

| 成员 | 含义 |
| --- | --- |
| `AppendText()` | 创建一个 `StreamWriter` 对象（稍后描述），用于将文本追加到文件 |
| `CopyTo()` | 将现有文件复制到新文件 |
| `Create()` | 创建一个新文件并返回一个 `FileStream` 对象（稍后描述），用于与新创建的文件交互 |
| `CreateText()` | 创建一个写入新文本文件的 `StreamWriter` 对象 |
| `Delete()` | 删除 `FileInfo` 实例所绑定的文件 |
| `Directory` | 获取父目录的实例 |
| `DirectoryName` | 获取父目录的完整路径 |
| `Length` | 获取当前文件的大小 |
| `MoveTo()` | 将指定文件移动到新位置，并提供指定新文件名的选项 |
| `Name` | 获取文件的名称 |
| `Open()` | 以各种读/写和共享权限打开文件 |
| `OpenRead()` | 创建一个只读的 `FileStream` 对象 |
| `OpenText()` | 创建一个 `StreamReader` 对象（稍后描述），用于从现有文本文件读取 |
| `OpenWrite()` | 创建一个只写的 `FileStream` 对象 |

请注意，`FileInfo` 类的大多数方法都会返回一个特定的 I/O 中心对象（例如，`FileStream` 和 `StreamWriter`），允许你开始以各种格式向关联文件写入数据或从中读取数据。稍后你将了解这些类型；但是，在查看工作示例之前，先了解使用 `FileInfo` 类类型获取文件句柄的各种方法会很有帮助。

#### `FileInfo.Create()` 方法

创建文件句柄的一种方法是使用 `FileInfo.Create()` 方法，如下所示：

```csharp
static void Main(string[] args)
{
    // 在 C 盘上创建一个新文件。
    FileInfo f = new FileInfo(@"C:\Test.dat");
    FileStream fs = f.Create();
    // 使用 FileStream 对象...
    // 关闭文件流。
    fs.Close();
}
```

请注意，`FileInfo.Create()` 方法返回一个 `FileStream` 对象，该对象公开了对底层文件的同步和异步写入/读取操作（稍后详细介绍）。请注意，`FileInfo.Create()` 返回的 `FileStream` 对象授予所有用户完全的读/写访问权限。

另外请注意，在使用完当前的 `FileStream` 对象后，必须确保关闭句柄以释放底层的非托管流资源。鉴于 `FileStream` 实现了 `IDisposable`，你可以使用 C# `using` 作用域让编译器生成清理逻辑（详见第 8 章），如下所示：

```csharp
static void Main(string[] args)
{
    // 为文件 I/O 类型定义 using 作用域是理想的做法。
    FileInfo f = new FileInfo(@"C:\Test.dat");
    using (FileStream fs = f.Create())
    {
        // 使用 FileStream 对象...
    }
}
```

#### `FileInfo.Open()` 方法

你可以使用 `FileInfo.Open()` 方法打开现有文件，也可以创建新文件，其精度远高于 `FileInfo.Create()`。这是因为 `Open()` 通常需要多个参数来精确限定如何迭代你想要操作的文件。一旦 `Open()` 调用完成，你将返回一个 `FileStream` 对象。请考虑以下逻辑：

```
static void Main(string[] args)
{
    // 通过 FileInfo.Open() 创建一个新文件。
    FileInfo f2 = new FileInfo(@"C:\Test2.dat");
    using(FileStream fs2 = f2.Open(FileMode.OpenOrCreate,
        FileAccess.ReadWrite, FileShare.None))
    {
        // 使用 FileStream 对象...
    }
}
```

这个重载的`Open()`方法版本需要三个参数。`Open()`方法的第一个参数指定 I/O 请求的一般类型（例如，创建新文件、打开现有文件、追加到文件），你可以使用`FileMode`枚举（详见表 20-5）来指定，如下所示：

**表 20-5.** `FileMode`枚举的成员

| 成员 | 含义 |
| --- | --- |
| `CreateNew` | 通知操作系统创建一个新文件。如果文件已存在，则抛出`IOException`。 |
| `Create` | 通知操作系统创建一个新文件。如果文件已存在，则会被覆盖。 |
| `Open` | 打开一个现有文件。如果文件不存在，则抛出`FileNotFoundException`。 |
| `OpenOrCreate` | 如果文件存在则打开；否则，创建一个新文件。 |
| `Truncate` | 打开一个现有文件并将文件大小截断为 0 字节。 |
| `Append` | 打开一个文件，移动到文件末尾，并开始写入操作（只能将此标志用于只写流）。如果文件不存在，则创建一个新文件。 |

```csharp
public enum FileMode
{
    CreateNew,
    Create,
    Open,
    OpenOrCreate,
    Truncate,
    Append
}
```

你使用`Open()`方法的第二个参数，即`FileAccess`枚举的一个值，来确定底层流的读/写行为，如下所示：

```csharp
public enum FileAccess
{
    Read,
    Write,
    ReadWrite
}
```

最后，`Open()`方法的第三个参数`FileShare`指定如何在其他文件处理程序之间共享文件。以下是核心名称：

```csharp
public enum FileShare
{
    Delete,
    Inheritable,
    None,
    Read,
    ReadWrite,
    Write
}
```

### `FileInfo.OpenRead()` 和 `FileInfo.OpenWrite()` 方法

`FileInfo.Open()`方法允许您以灵活的方式获取文件句柄，但`FileInfo`类也提供了名为`OpenRead()`和`OpenWrite()`的成员。正如您所料，这些方法返回一个正确配置的只读或只写`FileStream`对象，无需提供各种枚举值。与`FileInfo.Create()`和`FileInfo.Open()`类似，`OpenRead()`和`OpenWrite()`返回一个`FileStream`对象（请注意，以下代码假设您的`C:`驱动器上有名为`Test3.dat`和`Test4.dat`的文件）：

```csharp
static void Main(string[] args)
{
    // Get a FileStream object with read-only permissions.
    FileInfo f3 = new FileInfo(@"C:\Test3.dat");
    using(FileStream readOnlyStream = f3.OpenRead())
    {
        // Use the FileStream object...
    }
    // Now get a FileStream object with write-only permissions.
    FileInfo f4 = new FileInfo(@"C:\Test4.dat");
    using(FileStream writeOnlyStream = f4.OpenWrite())
    {
        // Use the FileStream object...
    }
}
```

### `FileInfo.OpenText()`方法

`FileInfo`类型的另一个以打开为中心的成员是`OpenText()`。与`Create()`、`Open()`、`OpenRead()`或`OpenWrite()`不同，`OpenText()`方法返回一个`StreamReader`类型的实例，而不是`FileStream`类型。假设您的`C:`驱动器上有一个名为`boot.ini`的文件，以下代码片段让您能够访问其内容：

```csharp
static void Main(string[] args)
{
    // Get a StreamReader object.
    FileInfo f5 = new FileInfo(@"C:\boot.ini");
    using(StreamReader sreader = f5.OpenText())
    {
        // Use the StreamReader object...
    }
}
```

正如您稍后将看到的，`StreamReader`类型提供了一种从底层文件读取字符数据的方法。

### `FileInfo.CreateText()`和`FileInfo.AppendText()`方法

此时最后两个值得关注的`FileInfo`方法是`CreateText()`和`AppendText()`。两者都返回一个`StreamWriter`对象，如下所示：

```csharp
static void Main(string[] args)
{
    FileInfo f6 = new FileInfo(@"C:\Test6.txt");
    using(StreamWriter swriter = f6.CreateText())
    {
        // Use the StreamWriter object...
    }
    FileInfo f7 = new FileInfo(@"C:\FinalTest.txt");
    using(StreamWriter swriterAppend = f7.AppendText())
    {
        // Use the StreamWriter object...
    }
}
```

正如您可能猜到的，`StreamWriter`类型提供了一种向底层文件写入字符数据的方法。

### 使用`File`类型

`File`类型使用几个静态成员提供与`FileInfo`类型几乎相同的功能。与`FileInfo`一样，`File`提供了`AppendText()`、`Create()`、`CreateText()`、`Open()`、`OpenRead()`、`OpenWrite()`和`OpenText()`方法。在许多情况下，您可以互换使用`File`和`FileInfo`类型。要查看实际效果，您可以通过使用`File`类型来简化之前的每个`FileStream`示例，如下所示：

```csharp
static void Main(string[] args)
{
    // Obtain FileStream object via File.Create().
    using(FileStream fs = File.Create(@"C:\Test.dat"))
    {}
    // Obtain FileStream object via File.Open().
    using(FileStream fs2 = File.Open(@"C:\Test2.dat",
        FileMode.OpenOrCreate,
        FileAccess.ReadWrite, FileShare.None))
    {}
    // Get a FileStream object with read-only permissions.
    using(FileStream readOnlyStream = File.OpenRead(@"Test3.dat"))
    {}
    // Get a FileStream object with write-only permissions.
    using(FileStream writeOnlyStream = File.OpenWrite(@"Test4.dat"))
    {}
    // Get a StreamReader object.
    using(StreamReader sreader = File.OpenText(@"C:\boot.ini"))
    {}
    // Get some StreamWriters.
    using(StreamWriter swriter = File.CreateText(@"C:\Test6.txt"))
    {}
    using(StreamWriter swriterAppend = File.AppendText(@"C:\FinalTest.txt"))
    {}
}
```

### 其他以文件为中心的成员

`File`类型还支持一些成员，如表 20-6 所示，这些成员可以极大地简化读取和写入文本数据的过程。

**表 20-6. `File`类型的方法**

# File 类的静态方法

| 方法 | 含义 |
| --- | --- |
| `ReadAllBytes()` | 打开指定文件，将二进制数据作为字节数组返回，然后关闭文件 |
| `ReadAllLines()` | 打开指定文件，将字符数据作为字符串数组返回，然后关闭文件 |
| `ReadAllText()` | 打开指定文件，将字符数据作为`System.String`返回，然后关闭文件 |
| `WriteAllBytes()` | 打开指定文件，写出字节数组，然后关闭文件 |
| `WriteAllLines()` | 打开指定文件，写出一个字符串数组，然后关闭文件 |
| `WriteAllText()` | 打开指定文件，从指定字符串写入字符数据，然后关闭文件 |

您可以使用`File`类型的这些方法仅用几行代码来读取和写入批量数据。更好的是，这些成员中的每一个都会自动关闭底层文件句柄。例如，以下控制台程序（名为`SimpleFileIO`）以最少的麻烦将字符串数据持久化到`C:`驱动器上的一个新文件中（并将其读入内存）（此示例假设您已导入`System.IO`）：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Simple I/O with the File Type *****\n");
        string[] myTasks = {
            "Fix bathroom sink", "Call Dave",
            "Call Mom and Dad", "Play Xbox One"};
        // Write out all data to file on C drive.
        File.WriteAllLines(@"tasks.txt", myTasks);
        // Read it all back and print out.
        foreach (string task in File.ReadAllLines(@"tasks.txt"))
        {
            Console.WriteLine("TODO: {0}", task);
        }
        Console.ReadLine();
    }
}
```

这里的要点是，当您想要快速获取文件句柄时，`File`类型将为您节省一些按键操作。但是，首先创建一个`FileInfo`对象的一个好处是，您可以使用抽象`FileSystemInfo`基类的成员来调查该文件。

## 源代码

您可以在第 20 章的子目录中找到`SimpleFileIO`项目。

## 抽象流类

到目前为止，您已经看到了许多获取`FileStream`、`StreamReader`和`StreamWriter`对象的方法，但您尚未使用这些类型从文件读取数据或向文件写入数据。要理解如何做到这一点，您需要熟悉流的概念。在 I/O 操作领域，流表示在源和目标之间流动的数据块。流提供了一种与字节序列交互的通用方式，无论存储或显示这些字节的设备（例如，文件、网络连接或打印机）是什么类型。

抽象`System.IO.Stream`类定义了多个成员，这些成员提供对存储介质（例如，底层文件或内存位置）的同步和异步交互的支持。

> **注意**：流的概念不仅限于文件 I/O。可以肯定的是，.NET 库为网络、内存位置和其他以流为中心的抽象提供了流访问。

同样，`Stream`的后代将数据表示为原始字节流；因此，直接使用原始流可能相当晦涩。一些`Stream`派生类型支持查找，这指的是获取和调整流中当前位置的过程。表 20-7 通过描述其核心成员帮助您理解`Stream`类提供的功能。

### 表 20-7. 抽象`Stream`成员

| 成员 | 含义 |
| --- | --- |
| `CanRead`、`CanWrite`、`CanSeek` | 确定当前流是否支持读取、查找和/或写入。 |
| `Close()` | 关闭当前流并释放与当前流关联的所有资源（如套接字和文件句柄）。在内部，此方法别名为`Dispose()`方法；因此，关闭流在功能上等同于释放流。 |
| `Flush()` | 更新底层数据源或存储库，使其与缓冲区的当前状态保持一致，然后清空缓冲区。如果某个流未实现缓冲区，此方法不执行任何操作。 |
| `Length` | 返回流的长度（以字节为单位）。 |
| `Position` | 确定当前流中的位置。 |
| `Read()`、`ReadByte()`、`ReadAsync()` | 从当前流中读取一个字节序列（或单个字节），并将流中的当前位置向前移动读取的字节数。 |
| `Seek()` | 设置当前流中的位置。 |
| `SetLength()` | 设置当前流的长度。 |
| `Write()`、`WriteByte()`、`WriteAsync()` | 向当前流中写入一个字节序列（或单个字节），并将此流中的当前位置向前移动写入的字节数。 |

## 使用 `FileStream`

`FileStream` 类以适合基于文件的流式处理的方式，为抽象的 `Stream` 成员提供了实现。它是一个相当原始的流；只能读取或写入单个字节或字节数组。然而，您通常不需要直接与 `FileStream` 类型的成员交互。相反，您可能会使用各种流包装器，这些包装器使得处理文本数据或 .NET 类型更加容易。尽管如此，尝试 `FileStream` 类型的同步读写功能对您会有所帮助。

假设您有一个名为 `FileStreamApp` 的新控制台应用程序项目（并确保 `System.IO` 和 `System.Text` 已导入到您的初始 C# 代码文件中）。您的目标是将一条简单的文本消息写入一个名为 `myMessage.dat` 的新文件。但是，鉴于 `FileStream` 只能操作原始字节，您需要将 `System.String` 类型编码为相应的字节数组。幸运的是，`System.Text` 命名空间定义了一个名为 `Encoding` 的类型，它提供了将字符串编码为字节数组（或从字节数组解码）的成员（有关 `Encoding` 类型的更多详细信息，请查看 .NET Framework SDK 文档）。

编码后，字节数组通过 `FileStream.Write()` 方法持久化到文件中。要将字节读回内存，您必须重置流的内部位置（使用 `Position` 属性）并调用 `ReadByte()` 方法。最后，将原始字节数组和解码后的字符串显示到控制台。以下是完整的 `Main()` 方法：

```csharp
// 不要忘记导入 System.Text 和 System.IO 命名空间。
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with FileStreams *****\n");
    // 获取一个 FileStream 对象。
    using(FileStream fStream = File.Open(@"myMessage.dat",
        FileMode.Create))
    {
        // 将字符串编码为字节数组。
        string msg = "Hello!";
        byte[] msgAsByteArray = Encoding.Default.GetBytes(msg);
        // 将 byte[] 写入文件。
        fStream.Write(msgAsByteArray, 0, msgAsByteArray.Length);
        // 重置流的内部位置。
        fStream.Position = 0;
        // 从文件读取类型并显示到控制台。
        Console.Write("Your message as an array of bytes: ");
        byte[] bytesFromFile = new byte[msgAsByteArray.Length];
        for (int i = 0; i < msgAsByteArray.Length; i++)
        {
            bytesFromFile[i] = (byte)fStream.ReadByte();
            Console.Write(bytesFromFile[i]);
        }
        // 显示解码后的消息。
        Console.Write("\nDecoded Message: ");
        Console.WriteLine(Encoding.Default.GetString(bytesFromFile));
    }
    Console.ReadLine();
}
```

此示例将数据填充到文件中，但也凸显了直接使用 `FileStream` 类型的主要缺点：它要求操作原始字节。其他派生自 `Stream` 的类型也以类似方式工作。例如，如果您想将字节序列写入内存区域，可以分配一个 `MemoryStream`。同样，如果您想通过网络连接推送字节数组，可以使用 `NetworkStream` 类（位于 `System.Net.Sockets` 命名空间中）。

如前所述，`System.IO` 命名空间提供了几个读取器和写入器类型，它们封装了处理派生自 `Stream` 的类型的细节。

#### 源代码

您可以在第 20 章的 `Chapter` 子目录中找到 `FileStreamApp` 项目。

### 使用 `StreamWriter` 和 `StreamReader`

每当您需要读取或写入基于字符的数据（例如字符串）时，`StreamWriter` 和 `StreamReader` 类就非常有用。这两种类型默认使用 Unicode 字符；但是，您可以通过提供一个正确配置的 `System.Text.Encoding` 对象引用来更改此设置。为简单起见，假设默认的 Unicode 编码满足要求。

`StreamReader` 派生自一个名为 `TextReader` 的抽象类型，相关的 `StringReader` 类型也是如此（本章稍后讨论）。`TextReader` 基类为其每个派生类提供了一组有限的功能；具体来说，它提供了读取和窥视字符流的能力。

`StreamWriter` 类型（以及您将在本章稍后学习的 `StringWriter`）派生自一个名为 `TextWriter` 的抽象基类。该类定义了允许派生类型将文本数据写入给定字符流的成员。

为了帮助您理解 `StreamWriter` 和 `StringWriter` 类的核心写入能力，表 20-8 描述了抽象 `TextWriter` 基类的核心成员。

**表 20-8. `TextWriter` 的核心成员**

| 成员 | 含义 |
| --- | --- |
| `Close()` | 此方法关闭写入器并释放所有关联的资源。在此过程中，缓冲区会自动刷新（同样，此成员在功能上等同于调用 `Dispose()` 方法）。 |
| `Flush()` | 此方法清除当前写入器的所有缓冲区，并导致任何缓冲数据被写入底层设备；但是，它不会关闭写入器。 |
| `NewLine` | 此属性指示派生写入器类的换行常量。Windows 操作系统的默认行终止符是回车符后跟换行符（`\r\n`）。 |
| `Write()`<br>`WriteAsync()` | 此重载方法将数据写入文本流，不带换行常量。 |
| `WriteLine()`<br>`WriteLineAsync()` | 此重载方法将数据写入文本流，并带换行常量。 |

> **注意**
> `TextWriter` 类的最后两个成员可能看起来很熟悉。如果您还记得，`System.Console` 类型具有 `Write()` 和 `WriteLine()` 成员，用于将文本数据推送到标准输出设备。实际上，`Console.In` 属性包装了一个 `TextReader`，而 `Console.Out` 属性包装了一个 `TextWriter`。

派生的 `StreamWriter` 类为 `Write()`、`Close()` 和 `Flush()` 方法提供了适当的实现，并定义了额外的 `AutoFlush` 属性。当设置为 `true` 时，此属性会强制 `StreamWriter` 在每次执行写入操作时刷新所有数据。请注意，如果您始终在完成使用 `StreamWriter` 写入后调用 `Close()`，则将 `AutoFlush` 设置为 `false` 可以获得更好的性能。

#### 写入文本文件

要查看 `StreamWriter` 类型的实际应用，请创建一个名为 `StreamWriterReaderApp` 的新控制台应用程序项目，并导入 `System.IO`。以下 `Main()` 方法使用 `File.CreateText()` 方法在当前执行文件夹中创建一个名为 `reminders.txt` 的新文件。使用获取的 `StreamWriter` 对象，您可以向新文件添加一些文本数据。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");
    // 获取一个 StreamWriter 并写入字符串数据。
    using(StreamWriter writer = File.CreateText("reminders.txt"))
    {
        writer.WriteLine("Don't forget Mother's Day this year...");
        writer.WriteLine("Don't forget Father's Day this year...");
        writer.WriteLine("Don't forget these numbers:");
        for(int i = 0; i < 10; i++)
            writer.Write(i + " ");
        // 插入一个新行。
        writer.Write(writer.NewLine);
    }
    Console.WriteLine("Created file and wrote some thoughts...");
    Console.ReadLine();
}
```

运行此程序后，你可以检查这个新文件的内容（见图 20-2）。你会在当前应用程序的 `bin\Debug` 文件夹下找到该文件，因为在调用 `CreateText()` 时没有指定绝对路径。

![A340876_8_En_20_Fig2_HTML.jpg](img/A340876_8_En_20_Fig2_HTML.jpg)

图 20-2. 你的 *.txt 文件的内容

### 从文本文件读取

接下来，你将学习如何使用相应的 `StreamReader` 类型以编程方式从文件读取数据。回顾一下，该类派生自抽象类 `TextReader`，后者提供了表 20-9 中描述的功能。

表 20-9. `TextReader` 核心成员

| 成员 | 含义 |
| --- | --- |
| `Peek()` | 返回下一个可用字符（以整数形式表示），而不实际改变读取器的位置。值为 `-1` 表示已到达流的末尾。 |
| `Read()` / `ReadAsync()` | 从输入流中读取数据。 |
| `ReadBlock()` / `ReadBlockAsync()` | 从当前流中读取指定最大数量的字符，并从指定索引开始将数据写入缓冲区。 |
| `ReadLine()` / `ReadLineAsync()` | 从当前流中读取一行字符，并将数据作为字符串返回（`null` 字符串表示文件结束）。 |
| `ReadToEnd()` / `ReadToEndAsync()` | 从当前位置读取到流末尾的所有字符，并将它们作为单个字符串返回。 |

如果现在扩展当前示例应用程序以使用 `StreamReader`，你可以从 `reminders.txt` 文件中读取文本数据，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");
    ...
    // 现在从文件读取数据。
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

运行程序后，你将看到 `reminders.txt` 中的字符数据显示在控制台中。

### 直接创建 `StreamWriter`/`StreamReader` 类型

使用 `System.IO` 中的类型时，一个令人困惑的方面是，你通常可以使用不同的方法获得相同的结果。例如，你已经看到可以使用 `CreateText()` 方法通过 `File` 或 `FileInfo` 类型获取 `StreamWriter`。碰巧，你还可以通过另一种方式使用 `StreamWriter` 和 `StreamReader`：直接创建它们。例如，你可以按如下方式改造当前应用程序：

```markdown
# 文件 I/O 操作

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StreamWriter / StreamReader *****\n");
    // 获取一个 StreamWriter 并写入字符串数据。
    using(StreamWriter writer = new StreamWriter("reminders.txt"))
    {
        ...
    }
    // 现在从文件读取数据。
    using(StreamReader sr = new StreamReader("reminders.txt"))
    {
        ...
    }
}
```

虽然看到这么多看似相同的文件 I/O 方法可能会让人有点困惑，但请记住，最终结果是更大的灵活性。无论如何，既然你已经了解了如何使用 `StreamWriter` 和 `StreamReader` 类型在给定文件中移动字符数据，那么现在可以准备研究 `StringWriter` 和 `StringReader` 类的作用了。

## 源代码

你可以在第 `20` 章的子目录中找到 `StreamWriterReaderApp` 项目。

### 使用 StringWriter 和 StringReader

你可以使用 `StringWriter` 和 `StringReader` 类型将文本信息视为内存中的字符流。当你想要将基于字符的信息追加到底层缓冲区时，这可能会很有用。以下控制台应用程序项目（名为 `StringReaderWriterApp`）通过将一块字符串数据写入 `StringWriter` 对象（而不是本地硬盘上的文件）来说明这一点（不要忘记导入 `System.IO`）：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with StringWriter / StringReader *****\n");
    // 创建一个 StringWriter 并将字符数据发送到内存。
    using(StringWriter strWriter = new StringWriter())
    {
        strWriter.WriteLine("Don't forget Mother's Day this year...");
        // 获取内容的副本（存储在字符串中）并转储到控制台。
        Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);
    }
    Console.ReadLine();
}
```

`StringWriter` 和 `StreamWriter` 都派生自同一个基类（`TextWriter`），因此写入逻辑或多或少是相同的。但是，鉴于 `StringWriter` 的性质，你还应该知道该类允许你使用以下 `GetStringBuilder()` 方法来提取 `System.Text.StringBuilder` 对象：

```csharp
using (StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("Don't forget Mother's Day this year...");
    Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);
    // 获取内部的 StringBuilder。
    StringBuilder sb = strWriter.GetStringBuilder();
    sb.Insert(0, "Hey!! ");
    Console.WriteLine("-> {0}", sb.ToString());
    sb.Remove(0, "Hey!! ".Length);
    Console.WriteLine("-> {0}", sb.ToString());
}
```

当你想从字符数据流中读取时，可以使用相应的 `StringReader` 类型，该类型（正如你所料）的功能与相关的 `StreamReader` 类相同。实际上，`StringReader` 类所做的只是重写继承的成员，以便从字符数据块中读取，而不是从文件中读取，如下所示：

```csharp
using (StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("Don't forget Mother's Day this year...");
    Console.WriteLine("Contents of StringWriter:\n{0}", strWriter);
    // 从 StringWriter 读取数据。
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

## 源代码

你可以在第 `20` 章的子目录中找到 `StringReaderWriterApp`。

### 使用 BinaryWriter 和 BinaryReader

本节中你将学习的最后一组写入器/读取器是 `BinaryReader` 和 `BinaryWriter`。两者都直接派生自 `System.Object`。这些类型允许你以紧凑的二进制格式将离散数据类型读写到底层流中。`BinaryWriter` 类定义了一个高度重载的 `Write()` 方法，用于将数据类型放入底层流中。除了 `Write()` 成员之外，`BinaryWriter` 还提供了其他成员，允许你获取或设置 `Stream` 派生类型；它还支持对数据的随机访问（见表 20-10）。

表 20-10. `BinaryWriter` 核心成员

| 成员 | 含义 |
| --- | --- |
| `BaseStream` | 此只读属性提供对与 `BinaryWriter` 对象一起使用的底层流的访问。 |
| `Close()` | 此方法关闭二进制流。 |
| `Flush()` | 此方法刷新二进制流。 |
| `Seek()` | 此方法设置当前流中的位置。 |
| `Write()` | 此方法将一个值写入当前流。 |

`BinaryReader` 类通过表 20-11 中描述的成员补充了 `BinaryWriter` 提供的功能。

表 20-11. `BinaryReader` 核心成员

| 成员 | 含义 |
| --- | --- |
| `BaseStream` | 此只读属性提供对 `BinaryReader` 对象所使用的底层流的访问。 |
| `Close()` | 此方法关闭二进制读取器。 |
| `PeekChar()` | 此方法返回下一个可用字符，但不推进流中的位置。 |
| `Read()` | 此方法读取一组给定的字节或字符，并将它们存储到传入的数组中。 |
| `ReadXXXX()` | `BinaryReader` 类定义了多种读取方法，用于从流中获取下一个类型（例如 `ReadBoolean()`、`ReadByte()` 和 `ReadInt32()`）。 |

以下示例（一个名为 `BinaryWriterReader` 的控制台应用程序项目）将多种数据类型写入一个新的 `*.dat` 文件：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Binary Writers / Readers *****\n");
    // Open a binary writer for a file.
    FileInfo f = new FileInfo("BinFile.dat");
    using(BinaryWriter bw = new BinaryWriter(f.OpenWrite()))
    {
        // Print out the type of BaseStream.
        // (System.IO.FileStream in this case).
        Console.WriteLine("Base stream is: {0}", bw.BaseStream);
        // Create some data to save in the file.
        double aDouble = 1234.67;
        int anInt = 34567;
        string aString = "A, B, C";
        // Write the data.
        bw.Write(aDouble);
        bw.Write(anInt);
        bw.Write(aString);
    }
    Console.WriteLine("Done!");
    Console.ReadLine();
}
```

请注意，`FileInfo.OpenWrite()`返回的`FileStream`对象是如何传递给`BinaryWriter`类型的构造函数的。使用这种技术可以轻松地在写入数据之前分层处理流。注意，`BinaryWriter`的构造函数接受任何`Stream`派生类型（例如`FileStream`、`MemoryStream`或`BufferedStream`）。因此，将二进制数据写入内存只需提供一个有效的`MemoryStream`对象即可。

要从`BinFile.dat`文件中读取数据，`BinaryReader`类型提供了多种选项。在这里，您调用各种读取相关的成员来从文件流中提取每个数据块：

```csharp
static void Main(string[] args)
{
...
FileInfo f = new FileInfo("BinFile.dat");
...
// Read the binary data from the stream.
using(BinaryReader br = new BinaryReader(f.OpenRead()))
{
Console.WriteLine(br.ReadDouble());
Console.WriteLine(br.ReadInt32());
Console.WriteLine(br.ReadString());
}
Console.ReadLine();
}
```

**源代码**

您可以在第 20 章的子目录中找到`BinaryWriterReader`应用程序。

## 以编程方式监视文件

现在您对各种读取器和写入器的使用有了更好的理解，接下来将介绍`FileSystemWatcher`类的作用。当您想要以编程方式监视（或“观察”）系统上的文件时，这个类型非常有用。具体来说，您可以指示`FileSystemWatcher`类型监视文件，以检测`System.IO.NotifyFilters`枚举指定的任何操作（其中许多成员不言自明，但您仍应查阅.NET Framework 4.7 SDK 文档以获取更多详细信息）。

```csharp
public enum NotifyFilters
{
Attributes, CreationTime,
DirectoryName, FileName,
LastAccess, LastWrite,
Security, Size
}
```

要开始使用`FileSystemWatcher`类型，您需要设置`Path`属性来指定包含要监视文件的目录名称（和位置），以及设置`Filter`属性来定义要监视的文件的扩展名。

此时，您可以选择处理`Changed`、`Created`和`Deleted`事件，这些事件都与`FileSystemEventHandler`委托协同工作。此委托可以调用任何符合以下模式的方法：

```csharp
// The FileSystemEventHandler delegate must point
// to methods matching the following signature.
void MyNotificationHandler(object source, FileSystemEventArgs e)
```

您还可以使用`RenamedEventHandler`委托类型处理`Renamed`事件，该委托可以调用符合以下签名的方法：

```csharp
// The RenamedEventHandler delegate must point
// to methods matching the following signature.
void MyRenamedHandler(object source, RenamedEventArgs e)
```

虽然您可以使用传统的委托/事件语法来处理每个事件，但您当然也可以使用 Lambda 表达式语法（如果您感兴趣，此项目的可下载代码使用了 Lambda 语法）。

接下来，让我们看一下监视文件的过程。假设您在`C:`驱动器上创建了一个名为`MyFolder`的新目录，其中包含各种`*.txt`文件（名称随意）。以下控制台应用程序项目（名为`MyDirectoryWatcher`）监视`MyFolder`目录中的`*.txt`文件，并在文件被创建、删除、修改或重命名时打印消息：

```csharp
static void Main(string[] args)
{
Console.WriteLine("***** The Amazing File Watcher App *****\n");
// Establish the path to the directory to watch.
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
// Set up the things to be on the lookout for.
watcher.NotifyFilter = NotifyFilters.LastAccess
| NotifyFilters.LastWrite
| NotifyFilters.FileName
| NotifyFilters.DirectoryName;
// Only watch text files.
watcher.Filter = "*.txt";
// Add event handlers.
watcher.Changed += new FileSystemEventHandler(OnChanged);
watcher.Created += new FileSystemEventHandler(OnChanged);
watcher.Deleted += new FileSystemEventHandler(OnChanged);
watcher.Renamed += new RenamedEventHandler(OnRenamed);
// Begin watching the directory.
watcher.EnableRaisingEvents = true;
// Wait for the user to quit the program.
Console.WriteLine(@"Press 'q' to quit app.");
while(Console.Read()!='q')
;
}
```

以下两个事件处理程序简单地打印当前文件的修改信息：

```csharp
static void OnChanged(object source, FileSystemEventArgs e)
{
// Specify what is done when a file is changed, created, or deleted.
Console.WriteLine("File: {0} {1}!", e.FullPath, e.ChangeType);
}
static void OnRenamed(object source, RenamedEventArgs e)
{
// Specify what is done when a file is renamed.
Console.WriteLine("File: {0} renamed to {1}", e.OldFullPath, e.FullPath);
}
```

要测试此程序，请运行应用程序并打开 Windows 资源管理器。尝试重命名您的文件、创建一个`*.txt`文件、删除一个`*.txt`文件等。您将看到关于`MyFolder`中文本文件状态的各种信息生成，如下例所示：

```
***** The Amazing File Watcher App *****
Press 'q' to quit app.
File: C:\MyFolder\New Text Document.txt Created!
File: C:\MyFolder\New Text Document.txt renamed to C:\MyFolder\Hello.txt
File: C:\MyFolder\Hello.txt Changed!
File: C:\MyFolder\Hello.txt Changed!
File: C:\MyFolder\Hello.txt Deleted!
```

**源代码**

您可以在第 20 章的子目录中找到`MyDirectoryWatcher`应用程序。

至此，本章对.NET 平台中基本 I/O 操作的介绍就结束了。虽然您肯定会在许多应用程序中使用这些技术，但您也可能会发现对象序列化服务可以极大地简化持久化大量数据的方式。

### 理解对象序列化

术语“序列化”描述了将对象的状态持久化（并可能传输）到流（例如文件流和内存流）中的过程。持久化的数据序列包含重建（或反序列化）对象状态以供后续使用所需的所有必要信息。使用此技术可以轻松保存大量数据（以各种格式）。在许多情况下，使用序列化服务保存应用程序数据比使用`System.IO`命名空间中的读取器/写入器所需的代码更少。

例如，假设您想创建一个基于 GUI 的桌面应用程序，该应用程序允许最终用户保存其偏好设置（例如窗口颜色和字体大小）。为此，您可以定义一个名为`UserPrefs`的类，该类封装了大约 20 个字段数据。现在，如果您使用`System.IO.BinaryWriter`类型，则需要手动保存`UserPrefs`对象的每个字段。同样，如果将数据从文件加载回内存，则需要使用`System.IO.BinaryReader`并（再次）手动读取每个值以重新配置一个新的`UserPrefs`对象。

这些操作都是可行的，但您可以通过使用`[Serializable]`属性标记`UserPrefs`类来节省大量时间，如下所示：

```csharp
[Serializable]
public class UserPrefs
{
    public string WindowColor;
    public int FontSize;
}
```

这样做意味着您只需几行代码即可持久化对象的整个状态。暂时不深入细节，请考虑以下`Main()`方法：

```csharp
static void Main(string[] args)
{
    UserPrefs userData= new UserPrefs();
    userData.WindowColor = "Yellow";
    userData.FontSize = 50;
    // The BinaryFormatter persists state data in a binary format.
    // You would need to import System.Runtime.Serialization.Formatters.Binary
    // to gain access to BinaryFormatter.
    BinaryFormatter binFormat = new BinaryFormatter();
    // Store object in a local file.
    using(Stream fStream = new FileStream("user.dat",
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        binFormat.Serialize(fStream, userData);
    }
    Console.ReadLine();
}
```

.NET 对象序列化使得持久化对象变得容易；然而，其背后的过程相当复杂。例如，当一个对象被持久化到流中时，所有关联数据（例如基类数据和包含的对象）也会自动序列化。因此，如果您尝试持久化一个派生类，继承链上的所有数据都会随之而来。正如您将看到的，您可以使用对象图来表示一组相互关联的对象。

.NET 序列化服务还允许您以多种格式持久化对象图。前面的代码示例使用了`BinaryFormatter`类型；因此，`UserPrefs`对象的状态被持久化为紧凑的二进制格式。您也可以使用其他类型将对象图持久化为 SOAP 或 XML 格式。当您需要确保持久化的对象能够跨操作系统、语言和架构良好传输时，这些格式会非常有用。

> **注意**
> WCF 对于序列化对象进出 WCF 服务操作使用了一种略有不同的机制；它使用`[DataContract]`和`[DataMember]`属性。您将在第 23 章中了解更多信息。

最后，请理解您可以将对象图持久化到任何`System.IO.Stream`派生类型中。在前面的示例中，您使用了`FileStream`类型将`UserPrefs`对象持久化到本地文件中。但是，如果您更愿意将对象存储到内存的特定区域，则可以改用`MemoryStream`类型。重要的是数据序列能够正确表示图中对象的状态。

### 对象图的作用

如前所述，当对象被序列化时，CLR 会考虑所有相关对象，以确保数据被正确持久化。这组相关对象被称为对象图。对象图提供了一种简单的方式来记录一组项目如何相互引用。请注意，对象图并不表示 OOP 的 is-a 或 has-a 关系。相反，您可以将对象图中的箭头理解为“需要”或“依赖于”。

对象图中的每个对象都被分配了一个唯一的数值。请记住，分配给对象图中成员的数值是任意的，对外部世界没有实际意义。一旦您为所有对象分配了数值，对象图就可以记录每个对象的依赖关系集。

例如，假设您创建了一组模拟某些汽车（当然）的类。您有一个名为`Car`的基类，它有一个`Radio`。另一个名为`JamesBondCar`的类扩展了`Car`基类型。图 20-3 显示了一个可能模拟这些关系的对象图。

![A340876_8_En_20_Fig3_HTML.jpg](img/A340876_8_En_20_Fig3_HTML.jpg)

**图 20-3.** 一个简单的对象图

在阅读对象图时，您可以在连接箭头时使用短语“依赖于”或“引用”。因此，在图 20-3 中，您可以看到`Car`引用了`Radio`类（由于 has-a 关系）。`JamesBondCar`引用了`Car`（由于 is-a 关系），也引用了`Radio`（它继承了此受保护的成员变量）。

当然，CLR 并不会在内存中绘制图片来表示相关对象的图。相反，图 20-4 中记录的关系由一个数学公式表示，看起来像这样：

```
[Car 3, ref 2], [Radio 2], [JamesBondCar 1, ref 3, ref 2]
```

如果您解析这个公式，您可以看到对象 3（`Car`）依赖于对象 2（`Radio`）。对象 2（`Radio`）是独立的，不依赖于任何对象。最后，对象 1（`JamesBondCar`）依赖于对象 3 以及对象 2。无论如何，当您序列化或反序列化`JamesBondCar`的实例时，对象图确保`Radio`和`Car`类型也参与该过程。

序列化过程的美妙之处在于，表示对象之间关系的图会在后台自动建立。然而，正如您将在本章后面看到的，您可以通过使用属性和接口自定义序列化过程，从而更深入地参与特定对象图的构建。

> **注意**
> 严格来说，`XmlSerializer`类型（本章后面会介绍）不使用对象图来持久化状态；但是，该类型仍然以可预测的方式序列化和反序列化相关对象。

### 配置对象以进行序列化

要使对象可用于 .NET 序列化服务，您需要做的就是使用`[Serializable]`属性装饰每个相关的类（或结构）。如果您确定某个类型有一些不应（或可能不能）参与序列化方案的成员数据，您可以使用`[NonSerialized]`属性标记这些字段。如果您想减小持久化数据的大小，并且可序列化类中有不需要记住的成员变量（例如固定值、随机值和临时数据），这会很有帮助。

#### 定义可序列化类型

首先，创建一个名为`SimpleSerialize`的新控制台应用程序项目。插入一个名为`Radio`的新类，该类已标记为`[Serializable]`，并排除一个已标记为`[NonSerialized]`的单个成员变量（`radioID`），因此该变量不会被持久化到指定的数据流中。

```csharp
[Serializable]
public class Radio
{
    public bool hasTweeters;
    public bool hasSubWoofers;
    public double[] stationPresets;
    [NonSerialized]
    public string radioID = "XF-552RR6";
}
```

接下来，插入另外两个类类型来表示 `JamesBondCar` 和 `Car` 类，这两个类同样被标记为 `[Serializable]`，并定义了以下字段数据：

```csharp
[Serializable]
public class Car
{
    public Radio theRadio = new Radio();
    public bool isHatchBack;
}

[Serializable]
public class JamesBondCar : Car
{
    public bool canFly;
    public bool canSubmerge;
}
```

请注意，`[Serializable]` 特性无法从父类继承。因此，如果你从一个标记为 `[Serializable]` 的类型派生一个类，子类也必须标记为 `[Serializable]`，否则无法被持久化。实际上，对象图中的所有对象都必须标记 `[Serializable]` 特性。如果你尝试使用 `BinaryFormatter` 或 `SoapFormatter` 序列化一个不可序列化的对象，运行时将抛出 `SerializationException`。

#### 公共字段、私有字段与公共属性

请注意，在上述每个类中，我们都将字段数据定义为公共的；这有助于保持示例的简洁性。当然，从面向对象的角度来看，通过公共属性暴露私有数据是更可取的做法。此外，为简单起见，本示例未在这些类型上定义任何自定义构造函数；因此，所有未赋值的字段数据都将获得预期的默认值。

抛开面向对象的设计原则不谈，你可能会好奇：为了让各种格式化程序能够将类型字段数据序列化到流中，这些字段数据应如何定义？答案是：视情况而定。如果你使用 `BinaryFormatter` 或 `SoapFormatter` 持久化对象状态，那么字段的可见性完全无关紧要。这两种类型被设计为序列化一个类型的所有可序列化字段，无论它们是公共字段、私有字段，还是通过公共属性暴露的私有字段。但请记住，如果你有不想被持久化到对象图中的数据点，你可以有选择地将公共或私有字段标记为 `[NonSerialized]`，就像我们对 `Radio` 类型的字符串字段所做的那样。

然而，如果你使用 `XmlSerializer` 类型，情况则大不相同。该类型只会序列化公共数据字段或通过公共属性暴露的私有数据。未通过属性暴露的私有数据将被忽略。例如，考虑以下可序列化的 `Person` 类型：

```csharp
[Serializable]
public class Person
{
    // 一个公共字段。
    public bool isAlive = true;
    // 一个私有字段。
    private int personAge = 21;
    // 公共属性/私有数据。
    private string fName = string.Empty;
    public string FirstName
    {
        get { return fName; }
        set { fName = value; }
    }
}
```

如果你使用 `BinaryFormatter` 或 `SoapFormatter` 处理上述代码，你会发现 `isAlive`、`personAge` 和 `fName` 字段都会被保存到选定的流中。然而，`XmlSerializer` 不会保存 `personAge` 的值，因为这段私有数据没有被公共类型属性封装。如果你想使用 `XmlSerializer` 持久化人的年龄，你需要将该字段定义为公共的，或者通过公共属性封装该私有成员。

## 选择序列化格式化程序

在通过应用必要的特性将类型配置为参与 .NET 序列化方案后，下一步是选择在持久化对象状态时应使用的格式（二进制、SOAP 或 XML）。每种可能性由以下类表示：

- `BinaryFormatter`
- `SoapFormatter`
- `XmlSerializer`

> **注意**
> 你可能会疑惑为什么 JSON 不在这个列表中。JSON 将在第 27 章中介绍。

`BinaryFormatter` 类型使用紧凑的二进制格式将对象状态序列化到流中。该类型定义在 `mscorlib.dll` 的 `System.Runtime.Serialization.Formatters.Binary` 命名空间中。如果你想访问此类型，可以指定以下 C# `using` 指令：

```csharp
// 获取对 mscorlib.dll 中 BinaryFormatter 的访问权限。
using System.Runtime.Serialization.Formatters.Binary;
```

`SoapFormatter` 类型将对象状态持久化为 SOAP 消息（用于与基于 SOAP 的 Web 服务传递消息的标准 XML 格式）。该类型定义在 `System.Runtime.Serialization.Formatters.Soap` 命名空间中，该命名空间位于一个单独的程序集中。因此，要将对象图格式化为 SOAP 消息，你必须首先使用 Visual Studio 的“添加引用”对话框设置对 `System.Runtime.Serialization.Formatters.Soap.dll` 的引用，然后指定以下 C# `using` 指令：

```csharp
// 必须引用 System.Runtime.Serialization.Formatters.Soap.dll。
using System.Runtime.Serialization.Formatters.Soap;
```

最后，如果你想将对象树持久化为 XML 文档，可以使用 `XmlSerializer` 类型。要使用此类型，你需要指定使用 `System.Xml.Serialization` 命名空间，并设置对程序集 `System.Xml.dll` 的引用。幸运的是，所有 Visual Studio 项目模板都会自动引用 `System.Xml.dll`；因此，你只需使用以下命名空间即可：

```csharp
// 定义在 System.Xml.dll 中。
using System.Xml.Serialization;
```

### IFormatter 和 IRemotingFormatter 接口

无论你选择使用哪种格式化程序，请注意它们都直接派生自 `System.Object`，因此它们没有共享一个来自序列化中心基类的公共成员集。然而，`BinaryFormatter` 和 `SoapFormatter` 类型确实通过实现 `IFormatter` 和 `IRemotingFormatter` 接口来支持公共成员（奇怪的是，`XmlSerializer` 两者都没有实现）。

`System.Runtime.Serialization.IFormatter` 定义了核心的 `Serialize()` 和 `Deserialize()` 方法，这些方法负责将对象图移入和移出特定流的具体工作。除了这些成员之外，`IFormatter` 还定义了以下几个属性，实现类型会在后台使用它们：

```csharp
public interface IFormatter
{
    SerializationBinder Binder { get; set; }
    StreamingContext Context { get; set; }
    ISurrogateSelector SurrogateSelector { get; set; }
    object Deserialize(Stream serializationStream);
    void Serialize(Stream serializationStream, object graph);
}
```

`System.Runtime.Remoting.Messaging.IRemotingFormatter` 接口（由 .NET 远程处理层内部使用）以更适合分布式持久化的方式重载了 `Serialize()` 和 `Deserialize()` 成员。请注意，`IRemotingFormatter` 派生自更通用的 `IFormatter` 接口。

```csharp
public interface IRemotingFormatter : IFormatter
{
    object Deserialize(Stream serializationStream, HeaderHandler handler);
    void Serialize(Stream serializationStream, object graph, Header[] headers);
}
```

尽管在大多数序列化工作中你可能不需要直接与这些接口交互，但请记住，基于接口的多态性允许你使用 `IFormatter` 引用来持有 `BinaryFormatter` 或 `SoapFormatter` 的实例。因此，如果你想构建一个能够使用其中任何一个类来序列化对象图的方法，你可以编写如下代码：

```csharp
static void SerializeObjectGraph(IFormatter itfFormat, Stream destStream, object graph)
{
    itfFormat.Serialize(destStream, graph);
}
```

### 各格式化程序之间的类型保真度

这三种格式化器最明显的区别在于对象图持久化到流（二进制、SOAP 或 XML）的方式。你还需要注意一些更细微的区别，特别是格式化器如何处理类型保真度。当你使用 `BinaryFormatter` 类型时，它不仅会持久化对象图中各对象的字段数据，还会持久化每个类型的完全限定名称以及定义程序集的完整名称（名称、版本、公钥令牌和区域性）。这些额外的数据点使得 `BinaryFormatter` 成为在 .NET 中心化应用中跨机器边界按值传输对象（例如，作为完整副本）的理想选择。

`SoapFormatter` 通过使用 XML 命名空间来持久化源程序集的痕迹。例如，回想一下本章前面的 `Person` 类型。如果将此类型持久化为 SOAP 消息，你会发现 `Person` 的起始元素由生成的 `xmlns` 限定。请考虑以下部分定义，特别注意 `a1` XML 命名空间：

```
true

Mel
```

然而，`XmlSerializer` 并不试图保留完整的类型保真度；因此，它不会记录类型的完全限定名称或源程序集。乍一看这似乎是一个限制，但经典 .NET Web 服务（可以被任何平台上的客户端调用，而不仅仅是 .NET）使用的是 XML 序列化。这意味着序列化完整的 .NET 类型元数据是没有意义的。以下是 `Person` 类型的一种可能的 XML 表示形式：

```
true

Frank
```

如果你希望以任何操作系统（例如 Windows、macOS 和各种 Linux 发行版）、应用程序框架（例如 .NET、Java Enterprise Edition 和 COM）或编程语言都能使用的方式持久化对象状态，那么你就不想维护完整的类型保真度，因为你不能假设所有可能的接收者都能理解 .NET 特定的数据类型。鉴于此，当你需要确保持久化的对象树具有尽可能广泛的覆盖范围时，`SoapFormatter` 和 `XmlSerializer` 是理想的选择。

### 使用 BinaryFormatter 序列化对象

你可以使用 `BinaryFormatter` 类型来演示将 `JamesBondCar` 的实例持久化到物理文件是多么容易。同样，需要了解的 `BinaryFormatter` 类型的两个关键方法是 `Serialize()` 和 `Deserialize()`。

*   `Serialize()`：将对象图作为字节序列持久化到指定的流中。
*   `Deserialize()`：将持久化的字节序列转换回对象图。

假设你已经创建了一个 `JamesBondCar` 实例，修改了一些状态数据，并希望将你的间谍车持久化到一个 `*.dat` 文件中。首先创建 `*.dat` 文件本身。你可以通过创建 `System.IO.FileStream` 类型的实例来实现。此时，你可以创建一个 `BinaryFormatter` 实例，并将 `FileStream` 和要持久化的对象图传递给它。请考虑以下 `Main()` 方法：

```csharp
// 确保导入 System.Runtime.Serialization.Formatters.Binary

// 和 System.IO 命名空间。

static void Main(string[] args)

{

Console.WriteLine("***** 对象序列化乐趣多 *****\n");

// 创建一个 JamesBondCar 并设置状态。

JamesBondCar jbc = new JamesBondCar();

jbc.canFly = true;

jbc.canSubmerge = false;

jbc.theRadio.stationPresets = new double[]{89.3, 105.1, 97.1};

jbc.theRadio.hasTweeters = true;

// 现在以二进制格式将汽车保存到特定文件。

SaveAsBinaryFormat(jbc, "CarData.dat");

Console.ReadLine();

}
```

你可以像这样实现 `SaveAsBinaryFormat()` 方法：

```csharp
static void SaveAsBinaryFormat(object objGraph, string fileName)

{

// 以二进制格式将对象保存到名为 CarData.dat 的文件中。

BinaryFormatter binFormat = new BinaryFormatter();

using(Stream fStream = new FileStream(fileName,

FileMode.Create, FileAccess.Write, FileShare.None))

{

binFormat.Serialize(fStream, objGraph);

}

Console.WriteLine("=> 汽车已以二进制格式保存！");

}
```

`BinaryFormatter.Serialize()` 方法负责构建对象图并将字节序列移动到某个 `Stream` 派生类型。在本例中，该流恰好是一个物理文件。你也可以将对象类型序列化到任何 `Stream` 派生类型，例如内存位置或网络流。

运行程序后，你可以通过导航到当前项目的 `\bin\Debug` 文件夹来查看代表此 `JamesBondCar` 实例的 `CarData.dat` 文件的内容。图 20-4 显示了在 Visual Studio 中打开的这个文件。

![A340876_8_En_20_Fig4_HTML.jpg](img/A340876_8_En_20_Fig4_HTML.jpg)

图 20-4. 使用 `BinaryFormatter` 序列化的 `JamesBondCar`

### 使用 BinaryFormatter 反序列化对象

现在假设你想将持久化的 `JamesBondCar` 从二进制文件读回到一个对象变量中。在以编程方式打开 `CarData.dat`（使用 `File.OpenRead()` 方法）后，你可以调用 `BinaryFormatter` 的 `Deserialize()` 方法。请注意，`Deserialize()` 返回一个通用的 `System.Object` 类型，因此你需要进行显式强制转换，如下所示：

```csharp
static void LoadFromBinaryFile(string fileName)

{

BinaryFormatter binFormat = new BinaryFormatter();

// 从二进制文件中读取 JamesBondCar。

using(Stream fStream = File.OpenRead(fileName))

{

JamesBondCar carFromDisk =

(JamesBondCar)binFormat.Deserialize(fStream);

Console.WriteLine("这辆车能飞吗？: {0}", carFromDisk.canFly);

}

}
```

请注意，当你调用 `Deserialize()` 时，需要传递代表持久化对象图位置的 `Stream` 派生类型。一旦你将对象强制转换回正确的类型，你会发现状态数据已从保存对象时保留下来。

### 使用 SoapFormatter 序列化对象

你的下一个格式化器选择是 `SoapFormatter` 类型，它可以将数据序列化为一个合适的 SOAP 信封。简而言之，简单对象访问协议（SOAP）定义了一个标准过程，通过该过程你可以以平台和操作系统无关的方式调用方法。

假设你已经添加了对 `System.Runtime.Serialization.Formatters.Soap.dll` 程序集的引用（并导入了 `System.Runtime.Serialization.Formatters.Soap` 命名空间），你可以通过简单地将每个出现的 `BinaryFormatter` 替换为 `SoapFormatter` 来将 `JamesBondCar` 持久化为 SOAP 消息并检索它。请考虑 `Program` 类的以下新方法，该方法将对象以 SOAP 格式序列化到本地文件：

```csharp
// 确保导入 System.Runtime.Serialization.Formatters.Soap

// 并引用 System.Runtime.Serialization.Formatters.Soap.dll。

static void SaveAsSoapFormat (object objGraph, string fileName)

{

// 以 SOAP 格式将对象保存到名为 CarData.soap 的文件中。

SoapFormatter soapFormat = new SoapFormatter();

using(Stream fStream = new FileStream(fileName,

FileMode.Create, FileAccess.Write, FileShare.None))

{
```

### SoapFormatter 序列化

```csharp
soapFormat.Serialize(fStream, objGraph);
}
Console.WriteLine("=> 汽车已以 SOAP 格式保存！");
}
```

和之前一样，你使用 `Serialize()` 和 `Deserialize()` 将对象图移入和移出流。如果你从 `Main()` 调用此方法并运行应用程序，你可以打开生成的 `*.soap` 文件。在这里，你可以找到标记当前 `JamesBondCar` 状态值的 XML 元素，以及通过使用 `#ref` 标记表示的图中对象之间的关系（见图 20-5）。

![A340876_8_En_20_Fig5_HTML.jpg](img/A340876_8_En_20_Fig5_HTML.jpg)

图 20-5. 使用 SoapFormatter 序列化的 JamesBondCar

### 使用 XmlSerializer 序列化对象

除了 SOAP 和二进制格式化程序之外，`System.Xml.dll` 程序集还提供了第三种格式化程序：`System.Xml.Serialization.XmlSerializer`。你可以使用此格式化程序将给定对象的公共状态持久化为纯 XML，而不是包装在 SOAP 消息中的 XML 数据。使用此类型与使用 `SoapFormatter` 或 `BinaryFormatter` 类型略有不同。考虑以下代码，该代码假设你已导入 `System.Xml.Serialization` 命名空间：

```csharp
static void SaveAsXmlFormat(object objGraph, string fileName)
{
    // 将对象以 XML 格式保存到名为 CarData.xml 的文件中。
    XmlSerializer xmlFormat = new XmlSerializer(typeof(JamesBondCar));
    using(Stream fStream = new FileStream(fileName,
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        xmlFormat.Serialize(fStream, objGraph);
    }
    Console.WriteLine("=> 已将汽车以 XML 格式保存！");
}
```

关键区别在于 `XmlSerializer` 类型要求你指定要序列化的类的类型信息。如果你查看新生成的 XML 文件（假设你在 `Main()` 中调用了这个新方法），你将看到如下所示的 XML 数据：

```xml
<JamesBondCar>
    <canFly>true</canFly>
    <canSubmerge>false</canSubmerge>
    <radio>
        <stationPresets>
            <double>89.3</double>
            <double>105.1</double>
            <double>97.1</double>
        </stationPresets>
        <radioID>XF-552RR6</radioID>
        <on>false</on>
    </radio>
    <isHatchBack>true</isHatchBack>
    <isHatchBack>false</isHatchBack>
</JamesBondCar>
```

**注意**

`XmlSerializer` 要求对象图中所有被序列化的类型都支持默认构造函数（因此，如果你定义了自定义构造函数，请务必将其添加回来）。如果不满足此条件，你将在运行时收到 `InvalidOperationException`。

#### 控制生成的 XML 数据

如果你有 XML 技术背景，你就会知道确保 XML 文档中的数据符合一组用于确立数据有效性的规则通常至关重要。需要理解的是，有效的 XML 文档与 XML 元素的语法正确性无关（例如，所有开始元素都必须有结束元素）。相反，有效的文档符合约定的格式规则（例如，字段 `X` 必须表示为属性而不是子元素），这些规则通常由 XML 模式或文档类型定义（DTD）文件定义。

默认情况下，`XmlSerializer` 将所有公共字段/属性序列化为 XML 元素，而不是 XML 属性。如果你想控制 `XmlSerializer` 如何生成最终的 XML 文档，你可以使用 `System.Xml.Serialization` 命名空间中的任意数量的附加 .NET 属性来修饰类型。表 20-12 记录了一些（但不是全部）影响 XML 数据如何编码到流的 .NET 属性。

**表 20-12.** `System.Xml.Serialization` 命名空间的部分属性

| .NET 属性 | 含义 |
|---|---|
| `[XmlAttribute]` | 你可以在类的公共字段或属性上使用此 .NET 属性，以告知 `XmlSerializer` 将数据序列化为 XML 属性（而不是子元素）。 |
| `[XmlElement]` | 该字段或属性将被序列化为你指定的名称的 XML 元素。 |
| `[XmlEnum]` | 此属性提供枚举成员的元素名称。 |
| `[XmlRoot]` | 此属性控制根元素的构建方式（命名空间和元素名称）。 |
| `[XmlText]` | 该属性或字段将被序列化为 XML 文本（即根元素的开始标签和结束标签之间的内容）。 |
| `[XmlType]` | 此属性提供 XML 类型的名称和命名空间。 |

这个简单的示例说明了 `JamesBondCar` 的字段数据当前是如何持久化为 XML 的：

```xml
<JamesBondCar>
    <canFly>true</canFly>
    <canSubmerge>false</canSubmerge>
</JamesBondCar>
```

如果你想指定一个自定义的 XML 命名空间来限定 `JamesBondCar`，并将 `canFly` 和 `canSubmerge` 值编码为 XML 属性，你可以通过修改 `JamesBondCar` 的 C# 定义来实现，如下所示：

```csharp
[Serializable, XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
    [XmlAttribute]
    public bool canFly;
    [XmlAttribute]
    public bool canSubmerge;
}
```

这将生成以下 XML 文档（注意开头的 `<JamesBondCar>` 元素）：

```xml
<JamesBondCar xmlns="http://www.MyCompany.com">
    <canFly>true</canFly>
    <canSubmerge>false</canSubmerge>
</JamesBondCar>
```

当然，你可以使用许多其他 .NET 属性来控制 `XmlSerializer` 如何生成最终的 XML 文档。有关完整详细信息，请查阅 .NET Framework 4.7 SDK 文档中的 `System.Xml.Serialization` 命名空间。

### 序列化对象集合

现在你已经了解了如何将单个对象持久化到流中，接下来可以研究如何保存一组对象。你可能已经注意到，`IFormatter` 接口的 `Serialize()` 方法不提供指定任意数量对象作为输入的方法（仅接受单个 `System.Object`）。与此相关的是，`Deserialize()` 的返回值同样是一个单一的 `System.Object`（`XmlSerializer` 也存在相同的基本限制）。

```csharp
public interface IFormatter
{
    ...
    object Deserialize(Stream serializationStream);
    void Serialize(Stream serializationStream, object graph);
}
```

回想一下，`System.Object` 代表一个完整的对象树。鉴于此，如果你传入一个已标记为 `[Serializable]` 且包含其他 `[Serializable]` 对象的对象，则整个对象集将在一次方法调用中被持久化。幸运的是，你在 `System.Collections` 和 `System.Collections.Generic` 命名空间中找到的大多数类型都已标记为 `[Serializable]`。因此，如果你想持久化一组对象，只需将所需集合添加到容器（例如普通数组、`ArrayList` 或 `List<T>`）中，然后将该对象序列化到你选择的流中。

现在假设你想更新 `JamesBondCar` 类，为其添加一个双参数构造函数，以便可以设置一些状态数据（请注意，你按照 `XmlSerializer` 的要求添加回了默认构造函数）。

```csharp
[Serializable,
XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
    public JamesBondCar(bool skyWorthy, bool seaWorthy)
    {
        canFly = skyWorthy;
        canSubmerge = seaWorthy;
    }

    // XmlSerializer 要求有默认构造函数！
    public JamesBondCar(){}
    ...
}
```

有了这个，你现在可以持久化任意数量的 `JamesBondCar` 对象。

```csharp
static void SaveListOfCars()
{
    // 现在持久化一个 JamesBondCar 的 List。
    List<JamesBondCar> myCars = new List<JamesBondCar>();
    myCars.Add(new JamesBondCar(true, true));
    myCars.Add(new JamesBondCar(true, false));
    myCars.Add(new JamesBondCar(false, true));
    myCars.Add(new JamesBondCar(false, false));

    using(Stream fStream = new FileStream("CarCollection.xml",
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        XmlSerializer xmlFormat = new XmlSerializer(typeof(List<JamesBondCar>));
        xmlFormat.Serialize(fStream, myCars);
    }
    Console.WriteLine("=> 已保存汽车列表！");
}
```

这里你使用了 `XmlSerializer`，因此需要为根对象（本例中为 `List<JamesBondCar>`）中的每个子对象指定类型信息。但是，如果你改用 `BinaryFormatter` 或 `SoapFormatter` 类型，逻辑会更加直接，如下所示：

```csharp
static void SaveListOfCarsAsBinary()
{
    // 将 ArrayList 对象 (myCars) 保存为二进制格式。
    List<JamesBondCar> myCars = new List<JamesBondCar>();
    BinaryFormatter binFormat = new BinaryFormatter();
    using(Stream fStream = new FileStream("AllMyCars.dat",
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        binFormat.Serialize(fStream, myCars);
    }
    Console.WriteLine("=> 已将汽车列表以二进制格式保存！");
}
```

`源代码`

你可以在 `Chapter 20` 子目录中找到 `SimpleSerialize` 应用程序。

### 自定义 SOAP/二进制序列化过程

在大多数情况下，.NET 平台提供的默认序列化方案正是你所需要的。只需将 `[Serializable]` 特性应用于相关类型，并将对象树传递给所选的格式化器进行处理即可。然而，在某些情况下，你可能希望更深入地参与序列化过程中对象树的构建和处理方式。例如，你可能有一条业务规则，要求所有字段数据必须使用特定格式进行持久化，或者你需要向流中添加无法直接映射到被持久化对象字段的额外数据位（例如时间戳和唯一标识符）。

当你希望更深入地参与对象序列化过程时，`System.Runtime.Serialization` 命名空间提供了多种类型来实现这一点。表 20-13 描述了一些你应该了解的核心类型。

**表 20-13. `System.Runtime.Serialization` 命名空间核心类型**

| 类型 | 含义 |
| :--- | :--- |
| `ISerializable` | 你可以在一个 `[Serializable]` 类型上实现此接口，以控制其序列化和反序列化。 |
| `ObjectIDGenerator` | 此类型为对象图中的成员生成 ID。 |
| `[OnDeserialized]` | 此特性允许你指定一个在对象反序列化后立即调用的方法。 |
| `[OnDeserializing]` | 此特性允许你指定一个在反序列化过程之前调用的方法。 |
| `[OnSerialized]` | 此特性允许你指定一个在对象序列化后立即调用的方法。 |
| `[OnSerializing]` | 此特性允许你指定一个在序列化过程之前调用的方法。 |
| `[OptionalField]` | 此特性允许你在一个类型上定义一个字段，该字段可以从指定的流中缺失。 |
| `[SerializationInfo]` | 本质上，这个类是一个属性包，它维护了表示序列化过程中对象状态的名称-值对。 |

#### 深入探讨对象序列化

在检查自定义序列化过程的各种方法之前，深入了解幕后发生的事情会很有帮助。当 `BinaryFormatter` 序列化一个对象图时，它负责将以下信息传输到指定的流中：

*   对象图中对象的完全限定名称（例如，`MyApp.JamesBondCar`）
*   定义对象图的程序集名称（例如，`MyApp.exe`）
*   一个 `SerializationInfo` 类的实例，其中包含对象图中成员维护的所有有状态数据

在反序列化过程中，`BinaryFormatter` 使用相同的信息，利用从底层流中提取的信息来构建对象的相同副本。`SoapFormatter` 使用非常相似的过程。

> **注意**
>
> 回想一下，`XmlSerializer` 不会持久化类型的完全限定名称或定义程序集的名称；这种行为有助于尽可能保持对象状态的可移植性。此类型只关心持久化公开的公共数据。

除了将所需数据移入和移出流之外，格式化器还会分析对象图中的成员，以查找以下基础设施：

*   检查对象是否标记了 `[Serializable]` 特性。如果对象没有标记，则会抛出 `SerializationException`。
*   如果对象标记了 `[Serializable]`，则会检查该对象是否实现了 `ISerializable` 接口。如果是，则调用该对象的 `GetObjectData()` 方法。
*   如果对象没有实现 `ISerializable`，则使用默认序列化过程，序列化所有未标记为 `[NonSerialized]` 的字段。

除了确定类型是否支持 `ISerializable` 之外，格式化器还负责发现相关类型是否包含带有 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]` 特性的成员。稍后你将检查这些特性的作用，但首先需要了解 `ISerializable` 的作用。

#### 使用 ISerializable 自定义序列化

标记为 `[Serializable]` 的对象可以选择实现 `ISerializable` 接口。这样做可以让你“参与”序列化过程，并执行任何预处理或后处理数据格式化。

`ISerializable` 接口非常简单，因为它只定义了一个方法 `GetObjectData()`。

```csharp
// 当你希望调整序列化过程时，实现 ISerializable。
public interface ISerializable
{
```

# 自定义序列化

`GetObjectData()`方法在序列化过程中由给定的格式化器自动调用。此方法的实现会用一系列名称-值对填充传入的`SerializationInfo`参数，这些名称-值对（通常）映射到被持久化对象的字段数据。`SerializationInfo`定义了`AddValue()`方法的多种重载，以及一组允许类型获取和设置类型名称、定义程序集和成员计数的属性。以下是部分快照：

```csharp
public sealed class SerializationInfo
{
    public SerializationInfo(Type type, IFormatterConverter converter);
    public string AssemblyName { get; set; }
    public string FullTypeName { get; set; }
    public int MemberCount { get; }
    public void AddValue(string name, short value);
    public void AddValue(string name, ushort value);
    public void AddValue(string name, int value);
    // ...
}
```

实现`ISerializable`接口的类型还必须定义一个具有以下签名的特殊构造函数：

```csharp
// 你必须提供一个具有此签名的自定义构造函数，
// 以允许运行时引擎设置你的对象的状态。
[Serializable]
class SomeClass : ISerializable
{
    protected SomeClass (SerializationInfo si, StreamingContext ctx) { /* ... */ }
    // ...
}
```

请注意，此构造函数的可见性设置为`protected`。这是允许的，因为格式化器无论其可见性如何，都可以访问此成员。这些特殊的构造函数通常被标记为`protected`（甚至`private`），以确保普通对象用户永远无法以这种方式创建对象。此构造函数的第一个参数是`SerializationInfo`类型的实例（你之前已经见过）。

这个特殊构造函数的第二个参数是`StreamingContext`类型，它包含有关位来源的信息。`StreamingContext`中最具信息量的成员是`State`属性，它代表`StreamingContextStates`枚举中的一个值。此枚举的值表示当前流的基本组成。

除非你打算实现一些低级的自定义远程处理服务，否则很少需要直接处理此枚举。尽管如此，以下是`StreamingContextStates`枚举的可能名称（有关完整详细信息，请查阅 .NET Framework 4.7 SDK 文档）：

```csharp
public enum StreamingContextStates
{
    CrossProcess,
    CrossMachine,
    File,
    Persistence,
    Remoting,
    Other,
    Clone,
    CrossAppDomain,
    All
}
```

现在让我们看看如何使用 `ISerializable` 自定义序列化过程。假设你有一个新的控制台应用程序项目（名为 `CustomSerialization`），其中定义了一个包含两个 `string` 类型数据点的类。同时假设你必须确保这些 `string` 对象在序列化到流时全部大写，而从流反序列化时全部小写。为了满足这些规则，你可以像这样实现 `ISerializable`（请确保导入 `System.Runtime.Serialization` 命名空间）：

```csharp
[Serializable]
class StringData : ISerializable
{
    private string dataItemOne = "First data block";
    private string dataItemTwo= "More data";

    public StringData(){}

    protected StringData(SerializationInfo si, StreamingContext ctx)
    {
        // 从流中重新填充成员变量。
        dataItemOne = si.GetString("First_Item").ToLower();
        dataItemTwo = si.GetString("dataItemTwo").ToLower();
    }

    void ISerializable.GetObjectData(SerializationInfo info, StreamingContext ctx)
    {
        // 用格式化后的数据填充 SerializationInfo 对象。
        info.AddValue("First_Item", dataItemOne.ToUpper());
        info.AddValue("dataItemTwo", dataItemTwo.ToUpper());
    }
}
```

请注意，当你使用 `GetObjectData()` 方法填充 `SerializationInfo` 类型时，并不要求数据点的名称与类型的内部成员变量名称相同。如果你需要进一步将类型的数据与持久化格式解耦，这显然会很有帮助。但请注意，你需要使用 `GetObjectData()` 中分配的相同名称，从特殊的受保护构造函数中获取这些值。

为了测试你的自定义实现，假设你想使用 `SoapFormatter` 持久化一个 `MyStringData` 实例（因此请相应地更新程序集引用和导入），如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 自定义序列化乐趣多 *****");
    // 请记住，此类型实现了 ISerializable。
    StringData myData = new StringData();
    // 以 SOAP 格式保存到本地文件。
    SoapFormatter soapFormat = new SoapFormatter();
    using(Stream fStream = new FileStream("MyData.soap",
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        soapFormat.Serialize(fStream, myData);
    }
    Console.ReadLine();
}
```

当你查看生成的 `*.soap` 文件时，你会看到字符串字段已全部大写持久化，如下所示：

```
FIRST DATA BLOCK
MORE DATA
```

### 使用特性自定义序列化

虽然实现 `ISerializable` 接口是自定义序列化过程的一种方式，但更推荐的方式是定义带有序列化相关新特性（`[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]`）的方法。使用这些特性比实现 `ISerializable` 更简洁，因为你无需手动与传入的 `SerializationInfo` 参数交互。相反，你可以直接修改状态数据，而格式化程序则对类型进行操作。

**注意**

你可以在 `System.Runtime.Serialization` 命名空间中找到这些序列化特性。

当你定义带有这些特性的方法时，必须确保这些方法接收一个 `StreamingContext` 参数并且不返回任何值（否则会引发运行时异常）。请注意，你不需要处理所有序列化相关的特性，只需处理你想要拦截的序列化阶段即可。以下代码片段说明了这一点。这里，一个新的 `[Serializable]` 类型具有与 `StringData` 相同的要求，但这次使用了 `[OnSerializing]` 和 `[OnDeserialized]` 特性：

```csharp
[Serializable]
class MoreData
{
    private string dataItemOne = "First data block";
    private string dataItemTwo= "More data";

    [OnSerializing]
    private void OnSerializing(StreamingContext context)
    {
        // 在序列化过程中调用。
    }
}
```

```
dataItemOne = dataItemOne.ToUpper();
dataItemTwo = dataItemTwo.ToUpper();
}

[OnDeserialized]
private void OnDeserialized(StreamingContext context)
{
    // 在反序列化过程完成时调用。
    dataItemOne = dataItemOne.ToLower();
    dataItemTwo = dataItemTwo.ToLower();
}
}
```

如果你序列化这个新类型，你会再次发现数据以大写形式持久化，并以小写形式反序列化。

**源代码**

你可以在第 `20` 章的子目录中找到 `CustomSerialization` 项目。

通过这个示例，你对对象序列化服务核心细节（包括自定义该过程的各种方式）的探索就完成了。正如你所见，序列化和反序列化过程使得持久化大量数据变得容易，并且比使用 `System.IO` 命名空间中的各种读取器/写入器类更省力。

### 总结

本章首先探讨了 `Directory(Info)` 和 `File(Info)` 类型的使用。正如你所了解的，这些类允许你操作硬盘上的物理文件或目录。接着，你研究了许多派生自抽象 `Stream` 类的类。由于 `Stream` 派生类型操作的是原始字节流，`System.IO` 命名空间提供了许多读取器/写入器类型（例如 `StreamWriter`、`StringWriter` 和 `BinaryWriter`）来简化这一过程。在此过程中，你还了解了 `DriveType` 提供的功能，学习了如何使用 `FileSystemWatcher` 类型监视文件，以及如何以异步方式与流进行交互。

本章还向你介绍了对象序列化服务的主题。正如你所见，.NET 平台使用对象图来管理你想要持久化到流中的完整相关对象集。只要对象图中的每个成员都标记了 `[Serializable]` 特性，数据就会使用你选择的格式（二进制或 SOAP）进行持久化。

你还了解到，可以使用两种可能的方法来自定义默认的序列化过程。首先，你学习了如何实现 `ISerializable` 接口（并支持一个特殊的私有构造函数），这使你能够更深入地参与格式化程序如何持久化提供的数据。其次，你学习了一组 .NET 特性，它们简化了自定义序列化的过程。你只需在带有 `StreamingContext` 参数的成员上应用 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]` 特性，格式化程序就会相应地调用它们。

# 21. 使用 ADO.NET 进行数据访问

.NET 平台定义了许多允许你与关系数据库系统交互的命名空间。统称这些命名空间为 ADO.NET。在本章中，你将了解 ADO.NET 的整体作用以及核心类型和命名空间，然后继续探讨 ADO.NET 数据提供程序的主题。.NET 平台支持众多数据提供程序（既有 .NET Framework 自带的，也有来自第三方的），每个提供程序都针对与特定数据库管理系统（例如 Microsoft SQL Server、Oracle 和 MySQL）通信进行了优化。

在了解了各种数据提供程序提供的通用功能之后，你将研究数据提供程序工厂模式。正如你将看到的，通过使用 `System.Data.Common` 命名空间中的类型（以及相关的 `App.config` 文件），你可以构建一个单一的代码库，该代码库能够动态选择和切换底层数据提供程序，而无需重新编译或重新部署应用程序的代码库。

接下来，你将学习如何直接使用 SQL Server 数据库提供程序，创建和打开连接以检索数据，然后继续学习插入、更新和删除数据，接着探讨数据库事务这一主题。最后，你将使用 ADO.NET 执行 SQL Server 的批量复制功能，将记录列表加载到数据库中。

> **注意**
> 本章重点介绍原始的 ADO.NET。第 22 章涵盖了实体框架（EF），这是微软的对象关系映射（ORM）框架。像实体框架这样的 ORM 使得创建数据访问代码变得更加简单（且快速）。但它们仍然在底层依赖 ADO.NET 进行数据访问。在排查数据访问问题时，深入理解 ADO.NET 的工作原理至关重要，尤其是当问题是由框架生成而非你手写的代码引起时。此外，你还会遇到 EF 无法解决的场景（例如执行 SQL 批量复制），届时你需要了解 ADO.NET 来解决这些问题。

### ADO.NET 的高级定义

如果你有微软之前基于 COM 的数据访问模型（Active Data Objects [ADO]）的背景，并且刚刚开始使用 .NET 平台，你需要明白 ADO.NET 与 ADO 除了字母 A、D、O 之外，几乎没有关系。虽然这两个系统之间确实存在一些关联（例如，它们都有连接对象和命令对象的概念），但一些熟悉的 ADO 类型（例如 `Recordset`）已不复存在。此外，你会发现许多新的 ADO.NET 类型在经典 ADO 中没有直接对应的类型（例如数据适配器）。

> **注意**
> 本书的先前版本包含一章关于 ADO.NET 数据集、数据表及其相关技术的内容。该章节仍作为附录 A 提供。

从编程角度来看，ADO.NET 的主体由一个名为 `System.Data.dll` 的核心程序集表示。在这个二进制文件中，你可以找到大量的命名空间（见图 21-1），其中许多代表了特定 ADO.NET 数据提供程序的类型（稍后定义）。

![A340876_8_En_21_Fig1_HTML.jpg](img/A340876_8_En_21_Fig1_HTML.jpg)

**图 21-1.** `System.Data.dll` 是核心的 ADO.NET 程序集

事实证明，大多数 Visual Studio 项目模板会自动引用这个关键的数据访问程序集。你还应该理解，除了 `System.Data.dll` 之外，还有其他以 ADO.NET 为中心的程序集，你可能需要在当前项目中通过“添加引用”对话框手动引用它们。

### ADO.NET 的三种面貌

你可以通过三种概念上独特的方式来使用 ADO.NET 库：连接模式、断开模式，或通过 ORM（如实体框架）。当你使用连接层（本章的主题）时，你的代码库会显式地连接到底层数据存储并断开连接。当你以这种方式使用 ADO.NET 时，你通常会使用连接对象、命令对象和数据读取器对象与数据存储进行交互。

断开模式（在附录 A 中介绍）允许你操作一组 `DataTable` 对象（包含在 `DataSet` 中），这些对象充当外部数据的客户端副本。当调用者接收到 `DataSet` 后，它可以遍历和操作其中的内容。如果调用者想要将更改提交回数据存储，则使用数据适配器（结合一组 SQL 语句）来更新数据源。

第三种方法（在第 22 章中介绍）是使用对象关系映射器，例如 NHibernate 或实体框架。对象关系映射器使用 C# 对象以应用程序为中心的方式表示数据，并将大部分数据访问代码从开发人员那里抽象出来。EF 还允许你使用强类型的 LINQ 查询与关系数据库进行交互，这些查询会动态生成特定于数据库的查询。

### 理解 ADO.NET 数据提供程序

ADO.NET 并没有提供一组与多个数据库管理系统（DBMS）通信的单一对象集。相反，ADO.NET 支持多个数据提供程序，每个提供程序都针对与特定 DBMS 交互进行了优化。这种方法的第一好处是，你可以针对特定数据提供程序进行编程，以访问特定 DBMS 的任何独特功能。第二个好处是，特定的数据提供程序可以直接连接到目标 DBMS 的底层引擎，而无需在层之间设置中间映射层。

简而言之，数据提供程序是在给定命名空间中定义的一组类型，它们知道如何与特定类型的数据源进行通信。无论你使用哪个数据提供程序，每个提供程序都定义了一组提供核心功能的类类型。表 21-1 记录了一些核心的通用类型、它们的基类（全部定义在 `System.Data.Common` 命名空间中）以及它们实现的关键接口（每个都定义在 `System.Data` 命名空间中）。

**表 21-1.** ADO.NET 数据提供程序的核心对象

| 对象类型 | 基类 | 相关接口 | 含义 |
| :--- | :--- | :--- | :--- |
| `Connection` | `DbConnection` | `IDbConnection` | 提供连接和断开数据存储的能力。连接对象还提供对相关事务对象的访问。 |
| `Command` | `DbCommand` | `IDbCommand` | 表示 SQL 查询或存储过程。命令对象还提供对提供程序的数据读取器对象的访问。 |
| `DataReader` | `DbDataReader` | `IDataReader`, `IDataRecord` | 使用服务器端游标提供只进、只读的数据访问。 |
| `DataAdapter` | `DbDataAdapter` | `IDataAdapter`, `IDbDataAdapter` | 在调用者和数据存储之间传输 `DataSet`。数据适配器包含一个连接和一组四个内部命令对象，用于从数据存储中选择、插入、更新和删除信息。 |
| `Parameter` | `DbParameter` | `IDataParameter`, `IDbDataParameter` | 表示参数化查询中的命名参数。 |
| `Transaction` | `DbTransaction` | `IDbTransaction` | 封装数据库事务。 |

尽管这些核心类的具体名称在不同数据提供程序之间会有所不同（例如 `SqlConnection` 与 `OdbcConnection`），但每个类都派生自相同的基类（对于连接对象来说是 `DbConnection`），并实现相同的接口（例如 `IDbConnection`）。鉴于此，你可以正确地假设，一旦你学会了如何使用一个数据提供程序，其他提供程序的使用就会变得非常直接。

> **注意**
> 当你在 ADO.NET 中引用连接对象时，你实际上是在引用一个特定的 `DbConnection` 派生类型；并没有一个字面名称为 `Connection` 的类。命令对象、数据适配器对象等也是如此。按照命名约定，特定数据提供程序中的对象会以相关 DBMS 的名称作为前缀（例如 `SqlConnection`、`SqlCommand` 和 `SqlDataReader`）。

图 21-2 展示了 ADO.NET 数据提供程序的整体架构。请注意，该图说明了客户端程序集可以是任何类型的 .NET 应用程序：控制台程序、Windows Forms 应用程序、WPF 应用程序、ASP.NET 网页、WCF 服务、Web API 服务、.NET 代码库等等。

![A340876_8_En_21_Fig2_HTML.jpg](img/A340876_8_En_21_Fig2_HTML.jpg)

**图 21-2.** ADO.NET 数据提供程序提供对给定 DBMS 的访问

除了图 21-2 中所示的对象之外，数据提供程序还会为你提供其他类型；然而，这些核心对象定义了所有数据提供程序的通用基线。

### 微软提供的 ADO.NET 数据提供程序

微软的 .NET 发行版附带了众多数据提供程序，包括用于 SQL Server 和 OLE DB/ODBC 风格连接的提供程序。表 21-2 记录了每个 Microsoft ADO.NET 数据提供程序的命名空间和包含程序集。

**表 21-2.** Microsoft ADO.NET 数据提供程序

| 数据提供程序 | 命名空间 | 程序集 |
| --- | --- | --- |
| OLE DB | `System.Data.OleDb` | `System.Data.dll` |
| Microsoft SQL Server LocalDb | `System.Data.SqlClient` | `System.Data.dll` |
| ODBC | `System.Data.Odbc` | `System.Data.dll` |

**注意**

如果需要连接到 Oracle 数据库，则需要使用 Oracle 提供的 Oracle Developer Tools for Visual Studio。如果打开服务器资源管理器并选择新建连接，然后选择 Oracle 数据库，Visual Studio 将提供一个可下载这些工具的链接。这些工具的当前位置是 [`www.oracle.com/technetwork/topics/dotnet/whatsnew/vs2012welcome-1835382.html`](http://www.oracle.com/technetwork/topics/dotnet/whatsnew/vs2012welcome-1835382.html)。

没有直接映射到 Jet 引擎（由 Microsoft Access 使用）的特定数据提供程序。如果要与 Access 数据文件交互，则需要使用 OLE DB 或 ODBC 数据提供程序。

OLE DB 数据提供程序由 `System.Data.OleDb` 命名空间中定义的类型组成，允许您访问支持基于经典 COM 的 OLE DB 协议的任何数据存储中的数据。只需调整连接字符串的 `Provider` 部分，即可使用此提供程序与任何符合 OLE DB 的数据库进行通信。

然而，OLE DB 提供程序在后台与各种 COM 对象交互，这可能会影响应用程序的性能。总的来说，OLE DB 数据提供程序仅在您与未定义特定 .NET 数据提供程序的 DBMS 交互时才有用。但是，鉴于如今任何名副其实的 DBMS 都应该提供自定义的 ADO.NET 数据提供程序供下载，您应该将 `System.Data.OleDb` 视为一个在 .NET 4.7 世界中几乎已无用的旧版命名空间。（随着 .NET 2.0 引入的数据提供程序工厂模型的出现，情况更是如此，您稍后将了解到这一点）。

**注意**

有一种情况必须使用 `System.Data.OleDb` 的类型：当您需要与 Microsoft SQL Server 6.5 或更早版本通信时。`System.Data.SqlClient` 命名空间只能与 Microsoft SQL Server 7.0 或更高版本通信。

Microsoft SQL Server 数据提供程序提供对 Microsoft SQL Server 数据存储的直接访问——并且仅限 SQL Server 数据存储（7.0 及更高版本）。`System.Data.SqlClient` 命名空间包含 SQL Server 提供程序使用的类型，并提供与 OLE DB 提供程序相同的基本功能。关键区别在于 SQL Server 提供程序绕过了 OLE DB 层，从而带来了许多性能优势。Microsoft SQL Server 数据提供程序还允许您访问此特定 DBMS 的独特功能。

剩下的 Microsoft 提供的提供程序（`System.Data.Odbc`）提供对 ODBC 连接的访问。`System.Data.Odbc` 命名空间中定义的 ODBC 类型通常仅在您需要与没有自定义 .NET 数据提供程序的给定 DBMS 通信时才有用。这是因为 ODBC 是一种广泛使用的模型，可提供对许多数据存储的访问。

### 获取第三方 ADO.NET 数据提供程序

除了 Microsoft 提供的数据提供程序（以及 Oracle 的自定义 .NET 库）之外，还有许多针对各种开源和商业数据库的第三方数据提供程序。虽然您很可能直接从数据库供应商处获得 ADO.NET 数据提供程序，但您应该了解以下网站：

[`https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview`](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview)

该网站是记录每个已知 ADO.NET 数据提供程序并提供更多信息和下载链接的众多网站之一。在这里，您将找到众多 ADO.NET 提供程序，包括 SQLite、IBM DB2、MySQL、Postgres、Sybase 等。

鉴于 ADO.NET 数据提供程序数量众多，本书中的示例将使用 Microsoft SQL Server 数据提供程序（`System.Data.SqlClient.dll`）。回想一下，此提供程序允许您与 Microsoft SQL Server 7.0 及更高版本（包括 SQL Server Express 和 LocalDb）通信。如果您打算使用 ADO.NET 与另一个 DBMS 交互，一旦您理解了后续页面中介绍的内容，应该可以毫无问题地做到这一点。

### 其他 ADO.NET 命名空间

除了定义特定数据提供程序类型的 .NET 命名空间之外，.NET 基类库还提供了许多其他以 ADO.NET 为中心的命名空间，您可以在表 21-3 中看到其中一些。

**表 21-3.** 精选的其他以 ADO.NET 为中心的命名空间

| 命名空间 | 用途 |
| --- | --- |
| `Microsoft.SqlServer.Server` | 此命名空间提供促进 CLR 与 SQL Server 2005 及更高版本集成服务的类型。 |
| `System.Data` | 此命名空间定义所有数据提供程序使用的核心 ADO.NET 类型，包括通用接口和代表断开连接层的众多类型（例如 `DataSet` 和 `DataTable`）。 |
| `System.Data.Common` | 此命名空间包含所有 ADO.NET 数据提供程序共享的类型，包括通用抽象基类。 |
| `System.Data.Sql` | 此命名空间包含允许您发现当前本地网络上安装的 Microsoft SQL Server 实例的类型。 |
| `System.Data.SqlTypes` | 此命名空间包含 Microsoft SQL Server 使用的原生数据类型。您始终可以使用相应的 CLR 数据类型，但 `SqlTypes` 命名空间中的类型已针对 SQL Server 进行了优化（例如，如果您的 SQL Server 数据库包含一个整数值，您可以使用 `int` 或 `SqlTypes.SqlInt32` 来表示它）。 |

请注意，本章不会检查每个 ADO.NET 命名空间中的每个类型（该任务本身就需要一本大部头的书）；但是，理解 `System.Data` 命名空间中的类型非常重要。

### System.Data 命名空间的类型

在所有 ADO.NET 命名空间中，`System.Data` 是最低公共分母。在数据访问应用程序中不指定此命名空间，就无法构建 ADO.NET 应用程序。此命名空间包含所有 ADO.NET 数据提供程序共享的类型，无论底层数据存储是什么。除了许多以数据库为中心的异常（例如 `NoNullAllowedException`、`RowNotInTableException` 和 `MissingPrimaryKeyException`）之外，`System.Data` 还包含代表各种数据库原语（例如表、行、列和约束）的类型，以及由数据提供程序对象实现的通用接口。表 21-4 列出了一些您应该了解的核心类型。

**表 21-4.** `System.Data` 命名空间的核心成员

| 类型 | 用途 |
| --- | --- |
| `Constraint` | 表示给定 `DataColumn` 对象的约束 |
| `DataColumn` | 表示 `DataTable` 对象中的单个列 |
| `DataRelation` | 表示两个 `DataTable` 对象之间的父子关系 |
| `DataRow` | 表示 `DataTable` 对象中的单个行 |
| `DataSet` | 表示由任意数量的相关 `DataTable` 对象组成的内存中数据缓存 |
| `DataTable` | 表示内存中数据的表格块 |
| `DataTableReader` | 允许你将 `DataTable` 视为一个消防水带游标（仅向前、只读数据访问） |
| `DataView` | 表示 `DataTable` 的自定义视图，用于排序、筛选、搜索、编辑和导航 |
| `IDataAdapter` | 定义数据适配器对象的核心行为 |
| `IDataParameter` | 定义参数对象的核心行为 |
| `IDataReader` | 定义数据读取器对象的核心行为 |
| `IDbCommand` | 定义命令对象的核心行为 |
| `IDbDataAdapter` | 扩展 `IDataAdapter` 以提供数据适配器对象的额外功能 |
| `IDbTransaction` | 定义事务对象的核心行为 |

你的下一个任务是从高层次审视 `System.Data` 的核心接口；这可以帮助你理解任何数据提供程序提供的通用功能。在本章中，你还会学习到具体细节；不过，目前最好专注于每个接口类型的整体行为。

### `IDbConnection` 接口的作用

`IDbConnection` 类型由数据提供程序的连接对象实现。该接口定义了一组成员，用于配置与特定数据存储的连接。它还允许你获取数据提供程序的事务对象。以下是 `IDbConnection` 的正式定义：

```

## IDbConnection 接口

```csharp
public interface IDbConnection : IDisposable
{
    string ConnectionString { get; set; }
    int ConnectionTimeout { get; }
    string Database { get; }
    ConnectionState State { get; }
    IDbTransaction BeginTransaction();
    IDbTransaction BeginTransaction(IsolationLevel il);
    void ChangeDatabase(string databaseName);
    void Close();
    IDbCommand CreateCommand();
    void Open();
}
```

> **注意**：与.NET 基类库中的许多其他类型一样，`Close()` 方法在功能上等同于直接调用 `Dispose()` 方法，或在 C# 中通过作用域间接调用（参见第 13 章）。

### IDbTransaction 接口的作用

`IDbConnection` 定义的重载 `BeginTransaction()` 方法提供了对提供程序事务对象的访问。你可以使用 `IDbTransaction` 定义的成员以编程方式与事务会话和底层数据存储进行交互。

```csharp
public interface IDbTransaction : IDisposable
{
    IDbConnection Connection { get; }
    IsolationLevel IsolationLevel { get; }
    void Commit();
    void Rollback();
}
```

### IDbCommand 接口的作用

接下来是 `IDbCommand` 接口，它将由数据提供程序的命令对象实现。与其他数据访问对象模型一样，命令对象允许对 SQL 语句、存储过程和参数化查询进行编程操作。命令对象还通过重载的 `ExecuteReader()` 方法提供对数据提供程序的数据读取器类型的访问。

```csharp
public interface IDbCommand : IDisposable
{
    IDbConnection Connection { get; set; }
    IDbTransaction Transaction { get; set; }
    string CommandText { get; set; }
    int CommandTimeout { get; set; }
    CommandType CommandType { get; set; }
    IDataParameterCollection Parameters { get; }
    UpdateRowSource UpdatedRowSource { get; set; }
    void Prepare();
    void Cancel();
    IDbDataParameter CreateParameter();
    int ExecuteNonQuery();
    IDataReader ExecuteReader();
    IDataReader ExecuteReader(CommandBehavior behavior);
    object ExecuteScalar();
}
```

### IDbDataParameter 和 IDataParameter 接口的作用

注意，`IDbCommand` 的 `Parameters` 属性返回一个强类型集合，该集合实现了 `IDataParameterCollection`。此接口提供对一组符合 `IDbDataParameter` 的类类型（例如，参数对象）的访问。

```csharp
public interface IDbDataParameter : IDataParameter
{
    byte Precision { get; set; }
    byte Scale { get; set; }
    int Size { get; set; }
}
```

`IDbDataParameter` 扩展了 `IDataParameter` 接口以获得以下额外行为：

```csharp
public interface IDataParameter
{
    DbType DbType { get; set; }
    ParameterDirection Direction { get; set; }
    bool IsNullable { get; }
    string ParameterName { get; set; }
    string SourceColumn { get; set; }
    DataRowVersion SourceVersion { get; set; }
    object Value { get; set; }
}
```

正如你将看到的，`IDbDataParameter` 和 `IDataParameter` 接口的功能允许你通过特定的 ADO.NET 参数对象（而不是硬编码的字符串字面量）来表示 SQL 命令（包括存储过程）中的参数。

### IDbDataAdapter 和 IDataAdapter 接口的作用

你使用数据适配器将 `DataSet` 推入和拉出给定的数据存储。`IDbDataAdapter` 接口定义了以下一组属性，你可以使用它们来维护相关的选择、插入、更新和删除操作的 SQL 语句：

```csharp
public interface IDbDataAdapter : IDataAdapter
{
    IDbCommand SelectCommand { get; set; }
    IDbCommand InsertCommand { get; set; }
    IDbCommand UpdateCommand { get; set; }
    IDbCommand DeleteCommand { get; set; }
}
```

除了这四个属性之外，ADO.NET 数据适配器还继承了基接口 `IDataAdapter` 中定义的行为。该接口定义了数据适配器类型的关键功能：使用 `Fill()` 和 `Update()` 方法在调用者和底层数据存储之间传输 `DataSet` 的能力。`IDataAdapter` 接口还允许你使用 `TableMappings` 属性将数据库列名映射到更用户友好的显示名称。

```csharp
public interface IDataAdapter
{
    MissingMappingAction MissingMappingAction { get; set; }
    MissingSchemaAction MissingSchemaAction { get; set; }
    ITableMappingCollection TableMappings { get; }
    DataTable[] FillSchema(DataSet dataSet, SchemaType schemaType);
    int Fill(DataSet dataSet);
    IDataParameter[] GetFillParameters();
    int Update(DataSet dataSet);
}
```

### IDataReader 和 IDataRecord 接口的作用

下一个需要了解的关键接口是 `IDataReader`，它表示给定数据读取器对象支持的通用行为。当你从 ADO.NET 数据提供程序获取一个符合 `IDataReader` 的类型时，你可以以仅向前、只读的方式遍历结果集。

```csharp
public interface IDataReader : IDisposable, IDataRecord
{
    int Depth { get; }
    bool IsClosed { get; }
    int RecordsAffected { get; }
    void Close();
    DataTable GetSchemaTable();
    bool NextResult();
    bool Read();
}
```

最后，`IDataReader` 扩展了 `IDataRecord`，后者定义了许多成员，允许你从流中提取强类型值，而不是强制转换从数据读取器的重载索引器方法中检索到的通用 `System.Object`。以下是 `IDataRecord` 接口的定义：

```csharp
public interface IDataRecord
{
    int FieldCount { get; }
    object this[int i] { get; }
    object this[string name] { get; }
    string GetName(int i);
    string GetDataTypeName(int i);
    Type GetFieldType(int i);
    object GetValue(int i);
    int GetValues(object[] values);
    int GetOrdinal(string name);
    bool GetBoolean(int i);
}
```

byte `GetByte(int i)`;

long `GetBytes(int i, long fieldOffset, byte[] buffer, int bufferoffset, int length)`;

char `GetChar(int i)`;

long `GetChars(int i, long fieldoffset, char[] buffer, int bufferoffset, int length)`;

Guid `GetGuid(int i)`;

short `GetInt16(int i)`;

int `GetInt32(int i)`;

long `GetInt64(int i)`;

float `GetFloat(int i)`;

double `GetDouble(int i)`;

string `GetString(int i)`;

Decimal `GetDecimal(i)`;

DateTime `GetDateTime(int i)`;

IDataReader `GetData(int i)`;

bool `IsDBNull(int i)`;

}

> **注意**：你可以使用`IDataReader.IsDBNull()`方法以编程方式发现指定字段是否设置为`null`，然后再从数据读取器获取值（以避免触发运行时异常）。还要记得，C#支持可为空的数据类型（参见第 4 章），这对于与数据库表中可能为`null`的数据列进行交互非常理想。

## 使用接口抽象化数据提供程序

至此，你应该对所有 .NET 数据提供程序中的通用功能有了更清晰的认识。回想一下，尽管不同数据提供程序中实现类型的具体名称可能不同，但你可以用类似的方式对这些类型进行编程——这正是基于接口的多态性的美妙之处。例如，如果你定义一个接受 `IDbConnection` 参数的方法，就可以传入任何 ADO.NET 连接对象，如下所示：

```csharp
public static void OpenConnection(IDbConnection cn)
{
    // 为调用者打开传入的连接。
    connection.Open();
}
```

**注意**

接口并非严格必需；你也可以使用抽象基类（例如 `DbConnection`）作为参数或返回值来实现相同级别的抽象。

成员返回值也是如此。例如，考虑以下简单的 C# 控制台应用程序（名为 `MyConnectionFactory`），它允许你根据自定义枚举的值获取特定的连接对象。出于诊断目的，你只需使用反射服务打印底层连接对象，然后输入以下代码：

```csharp
using System;
using static System.Console;
// 需要这些来获取通用接口的定义，
// 以及用于测试的各种连接对象。
using System.Data;
using System.Data.SqlClient;
using System.Data.Odbc;
using System.Data.OleDb;

namespace MyConnectionFactory
{
    // 可能的提供程序列表。
    enum DataProvider
    { SqlServer, OleDb, Odbc, None }

    class Program
    {
        static void Main(string[] args)
        {
            WriteLine("**** 非常简单的连接工厂 *****\n");
            // 获取一个特定的连接。
            IDbConnection myConnection = GetConnection(DataProvider.SqlServer);
            WriteLine($"你的连接是 {myConnection.GetType().Name}");
            // 打开、使用并关闭连接...
            ReadLine();
        }

        // 此方法根据 DataProvider 枚举的值返回特定的连接对象。
        static IDbConnection GetConnection(DataProvider dataProvider)
        {
            IDbConnection connection = null;
            switch (dataProvider)
            {
                case DataProvider.SqlServer:
                    connection = new SqlConnection();
                    break;
                case DataProvider.OleDb:
                    connection = new OleDbConnection();
                    break;
                case DataProvider.Odbc:
                    connection = new OdbcConnection();
                    break;
            }
            return connection;
        }
    }
}
```

**注意**

Visual Studio 2015 引入了 `use static`。通过将 `using static System.Console;` 添加到其他 `using` 语句中，你可以直接编写 `WriteLine("some text")` 而不是 `Console.WriteLine("some text")`。对于本章及后续章节中的所有控制台项目，我将通过在文件顶部添加 `using static System.Console;` 来使用更简短的版本。

使用 `System.Data` 的通用接口（或者，就此而言，`System.Data.Common` 的抽象基类）的好处在于，你更有可能构建一个能够随时间演进的灵活代码库。例如，今天你可能正在构建一个针对 Microsoft SQL Server 的应用程序；然而，你的公司几个月后可能会切换到不同的数据库。如果你构建的解决方案硬编码了 `System.Data.SqlClient` 中特定于 Microsoft SQL Server 的类型，那么当后端数据库管理系统发生变化时，你显然需要编辑、重新编译并重新部署程序集。

## 使用应用程序配置文件提高灵活性

为了提高 ADO.NET 应用程序的灵活性，你可以合并一个客户端 `*.config` 文件，该文件在 `<appSettings>` 元素中使用自定义键值对。回顾第 14 章，你可以通过使用 `System.Configuration` 命名空间中的类型，以编程方式获取存储在 `*.config` 文件中的自定义数据。例如，假设你在配置文件中指定了一个数据提供程序值，如下例所示：

有了这个，你可以更新 `Main()` 以编程方式获取底层数据提供程序。这样做本质上构建了一个连接对象工厂，允许你更改提供程序，而无需重新编译代码库（你只需更改 `*.config` 文件）。以下是 `Main()` 的相关更新：

```csharp
static void Main(string[] args)
{
    WriteLine("**** 非常简单的连接工厂 *****\n");
    // 读取提供程序键。
    string dataProviderString = ConfigurationManager.AppSettings["provider"];
    // 将字符串转换为枚举。
    DataProvider dataProvider = DataProvider.None;
    if (Enum.IsDefined(typeof (DataProvider), dataProviderString))
    {
        dataProvider = (DataProvider) Enum.Parse(typeof (DataProvider), dataProviderString);
    }
    else
    {
        WriteLine("抱歉，没有此提供程序！");
        ReadLine();
        return;
    }
    // 获取一个特定的连接。
    IDbConnection myConnection = GetConnection(dataProvider);
    WriteLine($"你的连接是 {myConnection?.GetType().Name ?? "无法识别的类型"}");
    // 打开、使用并关闭连接...
    ReadLine();
}
```

# 创建 AutoLot 数据库

**注意**

要使用 `ConfigurationManager` 类型，请确保添加对 `System.Configuration.dll` 程序集的引用，并导入 `System.Configuration` 命名空间。

至此，你已经编写了一些 ADO.NET 代码，这些代码允许你动态指定底层连接。然而，一个明显的问题是，这种抽象仅在 `MyConnectionFactory.exe` 应用程序内部使用。如果你将此示例重构到 .NET 代码库（例如 `MyConnectionFactory.dll`）中，你将能够构建任意数量的客户端，这些客户端可以使用抽象层获取各种连接对象。

然而，获取连接对象只是使用 ADO.NET 的一个方面。要构建一个有价值的数据提供程序工厂库，你还需要考虑命令对象、数据读取器、事务对象以及其他以数据为中心的类型。构建这样一个代码库不一定困难，但需要大量的代码和时间。

自 .NET 2.0 发布以来，微软的友好人士已经将此功能直接构建到 .NET 基类库中。稍后你将研究这个正式的 API；但是，首先你需要创建一个自定义数据库，以便在本章（以及后续许多章节）中使用。

**源代码**

你可以在 `Chapter 21` 子目录中找到 `MyConnectionFactory` 项目。

在阅读本章的过程中，你将针对一个名为 `AutoLot` 的简单 SQL Server 测试数据库执行查询。为了与本书贯穿始终的汽车主题保持一致，该数据库将包含三个相互关联的表（`Inventory`、`Orders` 和 `Customers`），其中包含代表一家虚构汽车销售公司订单信息的各种数据。

**注意**

本书的先前版本使用 Visual Studio 来设计和创建表、存储过程以及进行其他数据库交互。虽然这仍然可行，但使用免费的 SQL Server Management Studio (SSMS) 效率更高，因此从本版开始将使用 SSMS 而不是 Visual Studio。

## 安装 SQL Server 2016 和 SQL Server Management Studio

本书假设你已安装 Microsoft SQL Server 2016（任何版本）。一个名为 `(localdb)\mssqllocaldb` 的特殊实例随 Visual Studio 2017 一起安装，并将在本书中使用。如果你有其他版本（例如 Express），你也可以在本书中使用该实例；你只需要相应地更改连接屏幕即可。我还建议你下载并安装 SQL Server Management Studio (SSMS) 17（或更高版本），可以从以下地址下载：

[`docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms`](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)

### Microsoft SQL Server Express 2016

Microsoft SQL Server Express 2016 可免费用于跟随本书学习，如果您想下载一份副本，可从此处获取：

[`https://www.microsoft.com/en-us/sql-server/sql-server-editions-express`](https://www.microsoft.com/en-us/sql-server/sql-server-editions-express)

### SQL 备份

您可以在可下载代码的 `Chapter 21` 文件夹中找到 SQL Server 备份文件（`autolot.bak`）。

## 创建 Inventory 表

要开始构建测试数据库，请启动 SQL Server Management Studio。系统将提示您输入服务器名称。输入 `(localdb)\msslqlocaldb`（或您的连接字符串），然后点击“连接”，如图 21-3 所示。

![A340876_8_En_21_Fig3_HTML.jpg](img/A340876_8_En_21_Fig3_HTML.jpg)

*图 21-3. 使用 SQL Server Management Studio 2017 连接到 SQL Server*

SSMS 打开后，右键单击对象资源管理器中的“数据库”节点，然后从上下文菜单中选择“新建数据库”。在出现的对话框中，输入 `AutoLot` 作为数据库名称，其他所有设置保留默认值，如图 21-4 所示。点击“确定”创建数据库。

![A340876_8_En_21_Fig4_HTML.jpg](img/A340876_8_En_21_Fig4_HTML.jpg)

*图 21-4. 创建新的 SQL Server Express 实例*

此时，`AutoLot` 数据库中没有任何数据库对象（例如表、存储过程等）。要插入新数据库表，请展开“数据库”节点，然后展开 `AutoLot` 节点。右键单击“表”节点，然后选择“表”（见图 21-5）。

![A340876_8_En_21_Fig5_HTML.jpg](img/A340876_8_En_21_Fig5_HTML.jpg)

*图 21-5. 添加 Inventory 表*

使用表编辑器添加四个列（`CarId`、`Make`、`Color` 和 `PetName`）。将 `CarId` 设置为 `int` 类型，其他属性设置为 `nvarchar(50)` 类型。确保 `CarId` 列已设置为主键（通过右键单击 `CarId` 行并选择“设置主键”），并设置为标识规范（在“属性”选项卡中，通过在“属性”窗口的“标识列”字段中使用 `CarId` 进行更改）。将表名称更新为 `Inventory`。另外，请注意除 `CarId` 之外的所有列都可以分配空值。最后一步，单击“保存”图标将表保存到数据库。图 21-6 显示了最终的表格设置。

![A340876_8_En_21_Fig6_HTML.jpg](img/A340876_8_En_21_Fig6_HTML.jpg)

*图 21-6. 设计 Inventory 表*

## 向 Inventory 表添加测试记录

要向第一个表添加记录，请展开“表”节点，右键单击 `Inventory` 表，然后选择“编辑前 200 行”。如果看不到 `Inventory` 表，请在对象资源管理器中单击“刷新”。输入您选择的几辆新车（为了更有趣，请确保包含一些颜色和制造商相同的汽车）。请记住，`CarId` 字段是一个标识列，因此数据库会为您创建一个唯一值。图 21-7 显示了一个可能的库存记录列表。

![A340876_8_En_21_Fig7_HTML.jpg](img/A340876_8_En_21_Fig7_HTML.jpg)

*图 21-7. 填充 Inventory 表*

## 编写 `GetPetName()` 存储过程

在本章后面，您将学习如何使用 ADO.NET 调用存储过程。您可能已经知道，存储过程是存储在数据库内执行某些操作的代码例程。与 C# 方法一样，存储过程可以返回数据，也可以仅对数据进行操作而不返回任何内容。您将添加一个存储过程，该过程将根据提供的 `CarId` 值返回汽车的昵称。为此，请展开 `AutoLot` 数据库中的“可编程性”节点，右键单击“存储过程”节点，然后选择“存储过程”。清除加载的模板，然后输入以下内容：

```sql
CREATE PROCEDURE GetPetName
@carID int,
@petName char(10) output
AS
SELECT @petName = PetName from Inventory where CarId = @carID
```

> **注意：** 存储过程不必像此处所示使用输出参数返回数据；然而，这样做为本章后面介绍的内容奠定了基础。

单击“执行”（或按 F5）以创建存储过程。

## 创建 Customers 和 Orders 表

`AutoLot` 数据库还需要两个表：`Customers` 和 `Orders`。`Customers` 表（顾名思义）将包含客户列表，并由三个列表示：`CustId`（主键）、`FirstName` 和 `LastName`。您可以按照创建 `Inventory` 表时使用的相同步骤创建 `Customers` 表，也可以使用 T-SQL（SQL Server 的“编程”语言）创建该表。为此，请单击“新建查询”按钮创建一个新查询。确保数据库设置为 `AutoLot`，如图 21-8 所示。

![A340876_8_En_21_Fig8_HTML.jpg](img/A340876_8_En_21_Fig8_HTML.jpg)

*图 21-8. 创建新的查询窗口以创建 Customers 表*

输入以下文本并单击“执行”以创建表：

```sql
CREATE TABLE [dbo].[Customers]
(
```

# 创建表与关系

```sql
CREATE TABLE [dbo].[Customers]
(
    [CustID] INT IDENTITY(1, 1) NOT NULL,
    [FirstName] NVARCHAR(50) NULL,
    [LastName] NVARCHAR(50) NULL,
    PRIMARY KEY CLUSTERED ([CustID] ASC)
);
```

创建表后，添加一些客户记录（见图 21-9）。

![A340876_8_En_21_Fig9_HTML.jpg](img/A340876_8_En_21_Fig9_HTML.jpg)

*图 21-9. 填充 `Customers` 表*

您将使用最后一个表 `Orders` 来表示给定客户购买的汽车。创建一个新查询，输入以下代码，然后单击“执行”：

```sql
CREATE TABLE [dbo].[Orders]
(
    [OrderId] INT NOT NULL PRIMARY KEY IDENTITY,
    [CustId] INT NOT NULL,
    [CarId] INT NOT NULL
);
```

现在向 `Orders` 表添加数据。您尚未创建任何表关系，因此必须手动确保输入每个表中存在的值。为每个 `CustId` 值选择一个唯一的 `CarId`（有关基于前面显示的示例数据的条目，请参见图 21-10）。

![A340876_8_En_21_Fig10_HTML.jpg](img/A340876_8_En_21_Fig10_HTML.jpg)

*图 21-10. 填充 `Orders` 表*

例如，本文中使用的条目表明 Dave Brenner（`CustId = 1`）对黑色宝马（`CarId = 5`）感兴趣，而 Pat Walton（`CustId = 4`）则看中了粉色宝马（`CarId = 7`）。

#### 创建表关系

创建表关系最简单的方法是创建数据库关系图。双击“数据库关系图”节点；系统将提示您添加所需的支持对象，如图 21-11 所示。

![A340876_8_En_21_Fig11_HTML.jpg](img/A340876_8_En_21_Fig11_HTML.jpg)

*图 21-11. 为数据库关系图添加支持对象*

右键单击“数据库关系图”节点，然后选择“新建数据库关系图”。在“添加表”对话框中，选择所有表，然后单击“添加”，如图 21-12 所示。

![A340876_8_En_21_Fig12_HTML.jpg](img/A340876_8_En_21_Fig12_HTML.jpg)

*图 21-12. 将表添加到数据库关系图*

要创建外键，请单击 `Inventory` 表中的 `CarId` 列，并将其拖到 `Orders` 表。执行此操作时，SSMS 将匹配两个表中的 `CarId` 列，并显示一个对话框以确认选择，如图 21-13 所示。单击“确定”接受默认选择。

![A340876_8_En_21_Fig13_HTML.jpg](img/A340876_8_En_21_Fig13_HTML.jpg)

*图 21-13. 匹配相关表中的字段*

在下一个屏幕上，单击“确定”完成该过程。

接下来，将 `CustId` 从 `Customers` 表拖到 `Orders` 表的 `CustId` 上。确保字段匹配（`Customers` 表的 `CustId` 和 `Orders` 表的 `CustId`）。在下一个屏幕上，展开“INSERT AND UPDATE Specification”节点，并将“Delete Rule”和“Update Rule”设置为“Cascade”，如图 21-14 所示。

![A340876_8_En_21_Fig14_HTML.jpg](img/A340876_8_En_21_Fig14_HTML.jpg)

`图 21-14.` 将删除和更新规则设置为级联

点击“Save”按钮，并为关系图选择一个名称（例如 `AutoLotDiagram`）。

至此，`AutoLot` 数据库就完成了！当然，这与现实世界中的企业级数据库相去甚远，但它足以满足本章的需求。现在你有了一个可供测试的数据库，可以深入了解 ADO.NET 数据提供程序工厂模型的细节了。

### ADO.NET 数据提供程序工厂模型

.NET 数据提供程序工厂模式允许你使用通用数据访问类型构建单一代码库。此外，通过使用应用程序配置文件（以及 `<connectionStrings>` 子元素），你可以声明式地获取提供程序和连接字符串，而无需重新编译或重新部署使用 ADO.NET API 的程序集。

要理解数据提供程序工厂的实现，请回顾表 21-1，数据提供程序中的类都派生自在 `System.Data.Common` 命名空间中定义的相同基类。

*   `DbCommand`：所有命令类的抽象基类
*   `DbConnection`：所有连接类的抽象基类
*   `DbDataAdapter`：所有数据适配器类的抽象基类
*   `DbDataReader`：所有数据读取器类的抽象基类
*   `DbParameter`：所有参数类的抽象基类
*   `DbTransaction`：所有事务类的抽象基类

每个 Microsoft 提供的数据提供程序都包含一个派生自 `System.Data.Common.DbProviderFactory` 的类类型。这个基类定义了多个用于检索特定于提供程序的数据对象的方法。以下是 `DbProviderFactory` 的成员：

```csharp
public abstract class DbProviderFactory
{
    public virtual bool CanCreateDataSourceEnumerator { get; };
    public virtual DbCommand CreateCommand();
    public virtual DbCommandBuilder CreateCommandBuilder();
    public virtual DbConnection CreateConnection();
    public virtual DbConnectionStringBuilder CreateConnectionStringBuilder();
    public virtual DbDataAdapter CreateDataAdapter();
    public virtual DbParameter CreateParameter();
    public virtual CodeAccessPermission CreatePermission(PermissionState state);
    public virtual DbDataSourceEnumerator CreateDataSourceEnumerator();
}
```

要获取数据提供程序的 `DbProviderFactory` 派生类型，`System.Data.Common` 命名空间提供了一个名为 `DbProviderFactories`（注意此类型名称中的复数形式）的类类型。你可以使用静态方法 `GetFactory()` 来获取指定数据提供程序的特定 `DbProviderFactory` 对象；通过指定一个表示包含提供程序功能的.NET 命名空间的字符串名称来实现，如下所示：

```csharp
static void Main(string[] args)
{
    // Get the factory for the SQL data provider.
    DbProviderFactory sqlFactory =
        DbProviderFactories.GetFactory("System.Data.SqlClient");
    ...
}
```

当然，与其使用硬编码的字符串字面量来获取工厂，不如从客户端的`*.config`文件中读取此信息（类似于之前的`MyConnectionFactory`示例）。稍后你将学习如何做到这一点；目前，一旦你为数据提供程序获取了工厂，就可以获取相关的特定于提供程序的数据对象（例如，连接、命令和数据读取器）。

> **注意**
> 实际上，你可以将传递给`DbProviderFactories.GetFactory()`的参数视为数据提供程序的.NET 命名空间名称。实际上，`machine.config`值使用此字符串值从全局程序集缓存中动态加载正确的库。

## 完整的数据提供程序工厂示例

作为一个完整示例，你可以创建一个新的 C#控制台应用程序项目（命名为`DataProviderFactory`），该项目打印`AutoLot`数据库的汽车库存。对于这个初始示例，你将数据访问逻辑直接硬编码在`DataProviderFactory.exe`程序集中（以保持简单）。随着本章（以及下一章关于 Entity Framework 的内容）的深入，你将看到更好的实现方法。

首先，添加对`System.Configuration.dll`程序集的引用，并导入`System.Configuration`命名空间。接下来，更新`App.config`文件，使其包含带有以下元素的`<appSettings>`元素（确保将连接字符串更改为你的特定安装配置）：

现在你有了一个正确的`*.config`文件，可以使用`ConfigurationManager.AppSettings`索引器读取`provider`和`connectionString`值。`provider`值将被传递给`DbProviderFactories.GetFactory()`方法，以获取特定于数据提供程序的工厂类型。你将使用`connectionString`值来设置`DbConnection`派生类型的`ConnectionString`属性。

假设你已经导入了`System.Data`、`System.Data.Common`和`static System.Console`命名空间，你可以像这样更新你的`Main()`方法：

```
static void Main(string[] args)
{
    WriteLine("***** Fun with Data Provider Factories *****\n");

    // Get Connection string/provider from *.config.
    string dataProvider =
        ConfigurationManager.AppSettings["provider"];
    string connectionString =
        ConfigurationManager.AppSettings["connectionString"];

    // Get the factory provider.
    DbProviderFactory factory = DbProviderFactories.GetFactory(dataProvider);

    // Now get the connection object.
    using (DbConnection connection = factory.CreateConnection())
    {
        if (connection == null)
        {
            ShowError("Connection");
            return;
        }

        WriteLine($"Your connection object is a: {connection.GetType().Name}");
        connection.ConnectionString = connectionString;
        connection.Open();

        // Make command object.
        DbCommand command = factory.CreateCommand();
        if (command == null)
        {
            ShowError("Command");
            return;
        }

        WriteLine($"Your command object is a: {command.GetType().Name}");
        command.Connection = connection;
        command.CommandText = "Select * From Inventory";

        // Print out data with data reader.
        using (DbDataReader dataReader = command.ExecuteReader())
        {
            WriteLine($"Your data reader object is a: {dataReader.GetType().Name}");
            WriteLine("\n***** Current Inventory *****");
            while (dataReader.Read())
                WriteLine($"-> Car #{dataReader["CarId"]} is a {dataReader["Make"]}.");
        }
    }
    ReadLine();
}

private static void ShowError(string objectName)
{
    WriteLine($"There was an issue creating the {objectName}");
    ReadLine();
}
```

请注意，出于诊断目的，你使用了反射服务来打印底层连接、命令和数据读取器的名称。如果你运行此应用程序，你将在控制台中看到`AutoLot`数据库的`Inventory`表中的当前数据：

```
***** Fun with Data Provider Factories *****

Your connection object is a: SqlConnection
Your command object is a: SqlCommand
Your data reader object is a: SqlDataReader

***** Current Inventory *****
-> Car #1 is a VW.
-> Car #2 is a Ford.
-> Car #3 is a Saab.
-> Car #4 is a Yugo.
-> Car #5 is a BMW.
-> Car #6 is a BMW.
-> Car #7 is a BMW.
```

现在，将`*.config`文件更改为指定`System.Data.OleDb`作为数据提供程序，将连接字符串更新为包含`Provider=SQLNCLI11`，并将`Integrated Security`的值从`true`更改为`SSPI`，如下所示：

这样做表明后台使用了 `System.Data.OleDb` 类型，并会输出以下内容：

```
***** Fun with Data Provider Factories *****

Your connection object is a: OleDbConnection
Your command object is a: OleDbCommand
Your data reader object is a: OleDbDataReader

***** Current Inventory *****
-> Car #1 is a VW.
-> Car #2 is a Ford.
-> Car #3 is a Saab.
-> Car #4 is a Yugo.
-> Car #5 is a BMW.
-> Car #6 is a BMW.
-> Car #7 is a BMW.
```

当然，根据你对 ADO.NET 的了解，你可能对连接、命令和数据读取器对象的具体作用还不太确定。暂时不必纠结于细节（毕竟本章还有不少篇幅！）。目前，你只需要知道，可以使用 ADO.NET 数据提供程序工厂模型来构建一个单一的代码库，从而以声明方式使用各种数据提供程序。

## 数据提供程序工厂模型的一个潜在缺点

尽管这是一个强大的模型，但你必须确保代码库仅通过抽象基类的成员使用所有提供程序共有的类型和方法。因此，在编写代码库时，你只能使用 `DbConnection`、`DbCommand` 以及 `System.Data.Common` 命名空间中其他类型所公开的成员。

鉴于此，你可能会发现这种通用方法会阻止你直接访问特定数据库管理系统（DBMS）的一些高级功能。如果你必须能够调用底层提供程序的特定成员（例如 `SqlConnection`），可以通过显式强制转换来实现，如下例所示：

```
using (DbConnection connection = factory.CreateConnection())
{
    if (connection == null)
    {
        ShowError("Connection");
        return;
    }
```

# 数据提供程序工厂模型与连接层

然而，这样做会使你的代码库变得难以维护（且灵活性降低），因为你必须添加许多运行时检查。尽管如此，如果你需要以尽可能灵活的方式构建数据访问库，数据提供程序工厂模型提供了一个很好的机制。

## `<connectionStrings>` 元素

目前，你的连接字符串数据位于 `*.config` 文件的 `<appSettings>` 元素中。应用程序配置文件可以定义一个名为 `<connectionStrings>` 的元素。在此元素内，你可以定义任意数量的名称-值对，并通过 `ConfigurationManager.ConnectionStrings` 索引器以编程方式将其读入内存。这种方法（与使用 `<appSettings>` 元素和 `ConfigurationManager.AppSettings` 索引器相比）的一个优点是，你可以以一致的方式为单个应用程序定义多个连接字符串。

要查看实际效果，请按如下方式更新当前的 `App.config` 文件（请注意，每个连接字符串使用 `name` 和 `connectionString` 属性进行记录，而不是 `<appSettings>` 中的 `key` 和 `value` 属性）：

现在，你可以按如下方式更新 `Main()` 方法：

```csharp
static void Main(string[] args)
{
    WriteLine("***** Fun with Data Provider Factories *****\n");

    string dataProvider =
        ConfigurationManager.AppSettings["provider"];
    string connectionString =
        ConfigurationManager.ConnectionStrings["AutoLotSqlProvider"].ConnectionString;
    ...
}
```

至此，你已拥有一个应用程序，它可以使用中立的代码库显示 `AutoLot` 数据库中 `Inventory` 表的结果。将提供程序名称和连接字符串卸载到外部的 `*.config` 文件中，意味着数据提供程序工厂模型可以在后台动态加载正确的提供程序。完成第一个示例后，你现在可以深入了解使用 ADO.NET 的细节。本章（以及本书）的其余部分将专门关注 `System.Data.SqlClient` 命名空间，这是合理的，因为后端数据库是 SQL Server。

## 源代码

你可以在 `Chapter 21` 子目录中找到 `DataProviderFactory` 项目。

## 理解 ADO.NET 的连接层

回顾一下，ADO.NET 的连接层允许你使用数据提供程序的连接、命令和数据读取器对象与数据库进行交互。你在之前的 `DataProviderFactory` 应用程序中已经使用过这些对象，现在你将再次经历这个过程，这次使用一个扩展的示例。当你想要连接到数据库并使用数据读取器对象读取记录时，需要执行以下步骤：

1.  分配、配置并打开你的连接对象。
2.  分配并配置一个命令对象，将连接对象作为构造函数参数或通过 `Connection` 属性指定。
3.  在配置好的命令类上调用 `ExecuteReader()`。
4.  使用数据读取器的 `Read()` 方法处理每条记录。

首先，创建一个名为 `AutoLotDataReader` 的新控制台应用程序项目，并导入 `System.Data` 和 `System.Data.SqlClient` 命名空间。以下是 `Main()` 中的完整代码（随后进行分析）：

```csharp
class Program
{
    static void Main(string[] args)
    {
        WriteLine("***** Fun with Data Readers *****\n");

        // Create and open a connection.
        using (SqlConnection connection = new SqlConnection())
        {
            connection.ConnectionString =
                @"Data Source=(localdb)\mssqllocaldb;Integrated Security=true;Initial Catalog=AutoLot";
            connection.Open();

            // Create a SQL command object.
            string sql = "Select * From Inventory";
            SqlCommand myCommand = new SqlCommand(sql, connection);

            // Obtain a data reader a la ExecuteReader().
            using (SqlDataReader myDataReader = myCommand.ExecuteReader())
            {
                // Loop over the results.
                while (myDataReader.Read())
                {
                    WriteLine($"-> Make: {myDataReader["Make"]}, PetName: {myDataReader["PetName"]}, Color: {myDataReader["Color"]}.");
                }
            }
        }
        ReadLine();
    }
}
```

## 使用连接对象

使用数据提供程序的第一步是使用连接对象（它派生自 `DbConnection`）与数据源建立会话。.NET 连接对象带有一个格式化的连接字符串；该字符串包含多个由分号分隔的名称-值对。你使用这些信息来标识要连接的机器名称、所需的安全设置、该机器上的数据库名称以及其他数据提供程序特定的信息。

从之前的代码可以推断出，`Initial Catalog` 名称指的是你想要建立会话的数据库。`Data Source` 名称标识了维护该数据库的机器名称。我使用的是 `(localdb)\mssqllocaldb`，它指的是随 Visual Studio 2017 安装的 SQL Server Express 版本。如果你使用的是不同的实例，可以将该属性定义为 `machinename\instance`。例如，`MYSERVER\SQLSERVER2016` 表示 `MYSERVER` 是服务器名称，`SQLSERVER2016` 是实例名称。如果该机器是开发本地机器，你可以使用句点（`.`）或令牌（`(local)`）作为服务器名称。如果 SQL Server 实例是默认实例，则省略实例名称。例如，如果你在本地计算机上设置为默认实例的 Microsoft SQL Server 安装上创建了 `AutoLot`，则应使用 `Data Source=(local)`。

除此之外，你可以提供任意数量的表示安全凭据的令牌。将 `Integrated Security` 设置为 `true`，这将使用当前 Windows 帐户凭据进行用户身份验证。

> **注意**
> 请查阅 .NET Framework 4.7 SDK 文档中数据提供程序连接对象的 `ConnectionString` 属性，以了解针对特定 DBMS 的每个名称-值对的更多信息。

建立连接字符串后，你可以调用 `Open()` 来建立与 DBMS 的连接。除了 `ConnectionString`、`Open()` 和 `Close()` 成员之外，连接对象还提供了许多成员，让你可以配置有关连接的其他设置，例如超时设置和事务信息。表 21-5 列出了 `DbConnection` 基类的一些（但不是全部）成员。

**表 21-5. `DbConnection` 类型的成员**

| 成员 | 含义 |
| --- | --- |
| `BeginTransaction()` | 使用此方法开始一个数据库事务。 |
| `ChangeDatabase()` | 使用此方法更改打开的连接上的数据库。 |
| `ConnectionTimeout` | 此只读属性返回在终止并生成错误之前等待建立连接的时间量（默认值为 15 秒）。如果要更改默认值，请在连接字符串中指定 `Connect Timeout` 段（例如，`Connect Timeout=30`）。 |
| `Database` | 此只读属性获取连接对象维护的数据库名称。 |
| `DataSource` | 此只读属性获取连接对象维护的数据库位置。 |
| `GetSchema()` | 此方法返回一个包含数据源架构信息的 `DataTable` 对象。 |
| `State` | 此只读属性获取连接的当前状态，该状态由 `ConnectionState` 枚举表示。 |

`DbConnection` 类型的属性通常是只读的，并且仅在你想在运行时获取连接的特征时才有用。当你需要覆盖默认设置时，必须修改连接字符串本身。例如，以下连接字符串将 `connection timeout` 设置从 15 秒更改为 30 秒：

```csharp
static void Main(string[] args)
{
    WriteLine("***** Fun with Data Readers *****\n");
    using(SqlConnection connection = new SqlConnection())
    {
        connection.ConnectionString =
            @"Data Source=(localdb)\mssqllocaldb;" +
            "Integrated Security=SSPI;Initial Catalog=AutoLot;Connect Timeout=30";
        connection.Open();
        // New helper function (see below).
        ShowConnectionStatus(connection);
        ...
    }
}
```

在前面的代码中，你将连接对象作为参数传递给 `Program` 类中一个名为 `ShowConnectionStatus()` 的新静态辅助方法，其实现如下：

```csharp
static void ShowConnectionStatus(SqlConnection connection)
{
    // Show various stats about current connection object.
    WriteLine("***** Info about your connection *****");
    WriteLine($"Database location: {connection.DataSource}");
    WriteLine($"Database name: {connection.Database}");
    WriteLine($"Timeout: {connection.ConnectionTimeout}");
    WriteLine($"Connection state: {connection.State}\n");
}
```

虽然这些属性大多不言自明，但 `State` 属性值得特别一提。你可以为此属性分配 `ConnectionState` 枚举中的任何值，如下所示：

```csharp
public enum ConnectionState
{
    Broken,
    Closed,
    Connecting,
    Executing,
    Fetching,
    Open
}
```

然而，唯一有效的 `ConnectionState` 值是 `ConnectionState.Open`、`ConnectionState.Connecting` 和 `ConnectionState.Closed`（此枚举的其余成员保留供将来使用）。此外，即使连接状态当前为 `ConnectionState.Closed`，关闭连接也始终是安全的。

### 使用 ConnectionStringBuilder 对象

以编程方式处理连接字符串可能很繁琐，因为它们通常表示为字符串字面量，难以维护且极易出错。Microsoft 提供的 ADO.NET 数据提供程序支持连接字符串生成器对象，它允许你使用强类型属性建立名称-值对。请考虑对当前 `Main()` 方法进行以下更新：

```csharp
static void Main(string[] args)
{
    WriteLine("***** Fun with Data Readers *****\n");
    // Create a connection string via the builder object.
    var cnStringBuilder = new SqlConnectionStringBuilder
    {
        InitialCatalog = "AutoLot",
        DataSource = @"(localdb)\mssqllocaldb",
        ConnectTimeout = 30,
        IntegratedSecurity = true
    };
    using(SqlConnection connection = new SqlConnection())
    {
        connection.ConnectionString = cnStringBuilder.ConnectionString;
        connection.Open();
        ShowConnectionStatus(connection);
        ...
    }
    ReadLine();
}
```

在此迭代中，你创建了一个 `SqlConnectionStringBuilder` 实例，相应地设置属性，并使用 `ConnectionString` 属性获取内部字符串。另请注意，你使用了该类型的默认构造函数。如果你愿意，也可以通过传入现有连接字符串作为起点来创建数据提供程序的连接字符串生成器对象的实例（当你从 `App.config` 文件动态读取这些值时，这会很有帮助）。一旦你用初始字符串数据填充了该对象，就可以使用相关属性更改特定的名称-值对，如下例所示：

```csharp
static void Main(string[] args)
{
    WriteLine("***** Fun with Data Readers *****\n");
    // Assume you really obtained the connectionString value from a *.config file.
    string connectionString = @"Data Source=(localdb)\mssqllocaldb;" +
        "Integrated Security=true;Initial Catalog=AutoLot";
```

# ADO.NET 数据访问

### 使用连接对象

```csharp
SqlConnectionStringBuilder cnStringBuilder =
    new SqlConnectionStringBuilder(connectionString);

// Change timeout value.
cnStringBuilder.ConnectTimeout = 5;
```

### 使用 Command 对象

既然你已经更好地理解了连接对象的作用，下一步就是了解如何向相关数据库提交 SQL 查询。`SqlCommand`类型（派生自`DbCommand`）是 SQL 查询、表名或存储过程的面向对象表示。你可以使用`CommandType`属性指定命令的类型，该属性可以取`CommandType`枚举中的任何值，如下所示：

```csharp
public enum CommandType
{
    StoredProcedure,
    TableDirect,
    Text // Default value.
}
```

创建命令对象时，你可以将 SQL 查询作为构造函数参数建立，或直接使用`CommandText`属性建立。此外，创建命令对象时，你需要指定要使用的连接。同样，你可以将其作为构造函数参数或通过使用`Connection`属性来完成。请考虑以下代码片段：

```csharp
// 通过构造函数参数创建命令对象。
string sql = "Select * From Inventory";
SqlCommand myCommand = new SqlCommand(sql, connection);

// 通过属性创建另一个命令对象。
SqlCommand testCommand = new SqlCommand();
testCommand.Connection = connection;
testCommand.CommandText = sql;
```

请注意，此时你实际上并未将 SQL 查询提交到 `AutoLot` 数据库，而是为将来使用准备好了命令对象的状态。表 21-6 重点介绍了 `DbCommand` 类型的一些其他成员。

**表 21-6.** `DbCommand` 类型的成员

| 成员 | 含义 |
| --- | --- |
| `CommandTimeout` | 获取或设置在终止执行尝试并生成错误之前等待命令执行的时间。默认值为 30 秒。 |
| `Connection` | 获取或设置此 `DbCommand` 实例所使用的 `DbConnection`。 |
| `Parameters` | 获取用于参数化查询的 `DbParameter` 对象集合。 |
| `Cancel()` | 取消命令的执行。 |
| `ExecuteReader()` | 执行 SQL 查询并返回数据提供程序的 `DbDataReader` 对象，该对象提供对查询结果的只进、只读访问。 |
| `ExecuteNonQuery()` | 执行 SQL 非查询（例如，插入、更新、删除或创建表）。 |
| `ExecuteScalar()` | `ExecuteReader()` 方法的轻量级版本，专为单例查询（例如，获取记录计数）而设计。 |
| `Prepare()` | 在数据源上创建命令的预编译（或已编译）版本。你可能知道，预编译查询执行速度稍快，并且在需要多次执行同一查询（通常每次使用不同参数）时非常有用。 |

### 使用数据读取器

建立活动连接和 SQL 命令后，下一步是将查询提交到数据源。你可能猜到了，有多种方法可以做到这一点。`DbDataReader` 类型（实现了 `IDataReader`）是从数据存储中获取信息的最简单、最快的方法。回想一下，数据读取器表示一次返回一条记录的只进、只读数据流。因此，数据读取器仅在向底层数据存储提交 SQL 选择语句时有用。

当你需要快速迭代大量数据，并且不需要维护内存中的表示时，数据读取器非常有用。例如，如果你从一个表中请求 20,000 条记录以存储到文本文件中，那么将这些信息保存在 `DataSet` 中会相当消耗内存（因为 `DataSet` 会同时将整个查询结果保存在内存中）。

更好的方法是创建一个数据读取器，让它尽可能快地遍历每条记录。但请注意，数据读取器对象（与你稍后将研究的数据适配器对象不同）会保持与数据源的打开连接，直到你显式关闭该连接。

你可以通过调用 `ExecuteReader()` 从命令对象获取数据读取器对象。数据读取器表示它从数据库读取的当前记录。数据读取器有一个索引器方法（例如，C# 中的 `[]` 语法），允许你访问当前记录中的列。你可以按名称或从零开始的整数来访问该列。

以下数据读取器的用法利用了 `Read()` 方法来确定何时到达记录的末尾（使用 `false` 返回值）。对于从数据库读取的每条传入记录，你使用类型索引器打印出每辆汽车的制造商、昵称和颜色。另请注意，在处理完记录后立即调用 `Close()`，这会释放连接对象。

```csharp
static void Main(string[] args)
{
    ...
    // 通过 ExecuteReader() 获取数据读取器。
    using(SqlDataReader myDataReader = myCommand.ExecuteReader())
    {
        // 循环遍历结果。
        while (myDataReader.Read())
        {
            WriteLine($"-> Make: { myDataReader["Make"]}, PetName: { myDataReader["PetName"]}, Color: { myDataReader["Color"]}.");
        }
    }
    ReadLine();
}
```

在前面的代码片段中，你重载了数据读取器对象的索引器，使其接受 `string`（表示列名）或 `int`（表示列的序号位置）。因此，你可以通过以下更新来清理当前的读取器逻辑（并避免硬编码的字符串名称）（注意使用了 `FieldCount` 属性）：

```csharp
while (myDataReader.Read())
{
    WriteLine("***** Record *****");
    for (int i = 0; i < myDataReader.FieldCount; i++)
    {
        WriteLine($"{myDataReader.GetName(i)} = { myDataReader.GetValue(i)} ");
    }
    WriteLine();
}
```

如果你此时编译并运行项目，应该会看到 `AutoLot` 数据库中 `Inventory` 表的所有汽车列表。以下输出显示了我自己版本的 `AutoLot` 中的前几条记录：

```
***** Fun with Data Readers *****
***** Info about your connection *****
Database location: (localdb)\mssqllocaldb
Database name: AutoLot
Timeout: 30
Connection state: Open
***** Record *****
CarId = 1
Make = VW
Color = Black
PetName = Zippy
***** Record *****
CarId = 2
Make = Ford
Color = Rust
PetName = Rusty
```

### 使用数据读取器获取多个结果集

数据读取器对象可以使用单个命令对象获取多个结果集。例如，如果你想获取 `Inventory` 表中的所有行以及 `Customers` 表中的所有行，可以使用分号分隔符指定两个 SQL `Select` 语句，如下所示：

```csharp
string sql = "Select * From Inventory;Select * from Customers";
```

获取数据读取器后，你可以使用 `NextResult()` 方法遍历每个结果集。请注意，你总是会自动返回第一个结果集。因此，如果你想读取每个表的行，可以构建以下迭代结构：

```csharp
do
{
    while (myDataReader.Read())
    {
        WriteLine("***** Record *****");
        for (int i = 0; i < myDataReader.FieldCount; i++)
        {
            WriteLine($"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)}");
        }
        WriteLine();
    }
} while (myDataReader.NextResult());
```

至此，你应该更加了解数据读取器对象所提供的功能。始终记住，数据读取器只能处理 SQL `Select` 语句；你不能使用它们通过 `Insert`、`Update` 或 `Delete` 请求来修改现有的数据库表。修改现有数据库需要对命令对象进行进一步研究。

**源代码**

你可以在第 `21` 章的子目录中找到 `AutoLotDataReader` 项目。

## 使用创建、更新和删除查询

`ExecuteReader()` 方法提取一个数据读取器对象，该对象允许你使用只进、只读的信息流检查 SQL `Select` 语句的结果。但是，当你想提交导致修改给定表（或任何其他非查询 SQL 语句，例如创建表或授予权限）的 SQL 语句时，你需要调用命令对象的 `ExecuteNonQuery()` 方法。此单一方法根据命令文本的格式执行插入、更新和删除操作。

**注意**

从技术上讲，非查询是指不返回结果集的 SQL 语句。因此，`Select` 语句是查询，而 `Insert`、`Update` 和 `Delete` 语句则不是。鉴于此，`ExecuteNonQuery()` 返回一个表示受影响行数的 `int`，而不是一组新的记录。

### 数据库交互与 CRUD 操作

本章到目前为止的所有数据库交互示例都只涉及打开连接并检索数据。这只是使用数据库的一部分；一个数据访问框架如果不完全支持创建、读取、更新和删除（CRUD）功能，就不会有多大用处。接下来，你将学习如何使用 `ExecuteNonQuery()` 调用来实现这些功能。

首先，创建一个名为 `AutoLotDAL`（AutoLot Data Access Layer 的缩写）的新 C# 类库项目，并删除默认的类文件。使用“项目 ➤ 新建文件夹”菜单选项添加一个新文件夹（确保在解决方案资源管理器中选中了该项目），并将此文件夹命名为 `DataOperations`。在这个新文件夹中，添加一个名为 `InventoryDAL.cs` 的新类，并将该类改为 `public`。这个类将定义各种成员，用于与 `AutoLot` 数据库的 `Inventory` 表进行交互。最后，导入以下 .NET 命名空间：

```csharp
// 你将使用 SQL Server 提供程序；
// 不过，为了更大的灵活性，
// 也可以使用 ADO.NET 工厂模式。
using System.Data;
using System.Data.SqlClient;
```

> **注意**
> 你可能还记得第 13 章中提到，当对象使用管理原始资源的类型（例如数据库连接）时，最好实现 `IDisposable` 并编写适当的终结器。在生产环境中，像 `InventoryDAL` 这样的类也会这样做；但在这里你不会这样做，以便专注于 ADO.NET 的细节。

#### 添加构造函数

创建一个接受字符串参数（`connectionString`）的构造函数，并将该值赋给一个类级别的变量。接下来，创建一个默认构造函数，将默认连接字符串传递给另一个构造函数。这使得调用代码可以在必要时从默认值更改连接字符串。相关代码如下：

```csharp
private readonly string _connectionString;

public InventoryDAL() : this(@"Data Source = (localdb)\mssqllocaldb;Integrated Security=true;Initial Catalog=AutoLot")
{
}

public InventoryDAL(string connectionString)
    => _connectionString = connectionString;
```

#### 打开和关闭连接

接下来，添加一个类级别的变量来保存数据访问代码将使用的连接。同时，添加两个方法，一个用于打开连接（`OpenConnection()`），另一个用于关闭连接（`CloseConnection()`）。在 `CloseConnection()` 方法中，检查连接的状态，如果它没有关闭，则调用连接的 `Close()` 方法。代码清单如下：

```csharp
private SqlConnection _sqlConnection = null;

private void OpenConnection()
{
    _sqlConnection = new SqlConnection { ConnectionString = _connectionString };
    _sqlConnection.Open();
}

private void CloseConnection()
{
    if (_sqlConnection?.State != ConnectionState.Closed)
    {
        _sqlConnection?.Close();
    }
}
```

为简洁起见，`InventoryDAL` 类中的大多数方法不会测试可能的异常，也不会抛出自定义异常来报告执行过程中的各种问题（例如，格式错误的连接字符串）。如果你要构建一个工业级的数据访问库，你绝对应该使用结构化异常处理技术（如第 7 章所述）来处理任何运行时异常。

#### 创建 Car 模型

现代数据访问库使用类（通常称为模型）来表示和传输数据库中的数据。你将在下一章中看到，这个概念是像 Entity Framework 这样的 ORM 的基础，但现在，你只需创建一个模型来表示 `Inventory` 表中的一行。向你的项目添加一个名为 `Models` 的新文件夹，并添加一个新的 `public` 类，命名为 `Car`。将代码更新为以下内容：

```csharp
public class Car
{
    public int CarId { get; set; }
    public string Color { get; set; }
    public string Make { get; set; }
    public string PetName { get; set; }
}
```

#### 添加选择方法

首先，结合你已经了解的 `Command` 对象、`DataReader` 和泛型集合，从 `Inventory` 表中获取所有记录。正如你在本章前面看到的，数据提供者的数据读取器对象允许使用 `Read()` 方法通过只读、只进、服务器端游标选择记录。`DataReader` 上的 `CommandBehavior` 属性设置为在读取器关闭时自动关闭连接。`GetAllInventory()` 方法返回一个 `List<Car>` 来表示 `Inventory` 表中的所有数据：

```csharp
using AutoLotDAL.Models;

public List<Car> GetAllInventory()
{
    OpenConnection();
    // 这将保存记录。
    List<Car> inventory = new List<Car>();
    // 准备命令对象。
    string sql = "Select * From Inventory";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        SqlDataReader dataReader = command.ExecuteReader(CommandBehavior.CloseConnection);
        while (dataReader.Read())
        {
            inventory.Add(new Car
            {
                CarId = (int)dataReader["CarId"],
                Color = (string)dataReader["Color"],
                Make = (string)dataReader["Make"],
                PetName = (string)dataReader["PetName"]
            });
        }
        dataReader.Close();
    }
    return inventory;
}
```

下一个选择方法根据 `CarId` 获取单个汽车：

```csharp
public Car GetCar(int id)
{
    OpenConnection();
    Car car = null;
    string sql = $"Select * From Inventory where CarId = {id}";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        SqlDataReader dataReader = command.ExecuteReader(CommandBehavior.CloseConnection);
        while (dataReader.Read())
        {
            car = new Car
            {
                CarId = (int)dataReader["CarId"],
```

```markdown
## 插入新车

向`Inventory`表中插入新记录就像格式化 SQL `Insert`语句（基于用户输入）、打开连接、使用命令对象调用`ExecuteNonQuery()`以及关闭连接一样简单。你可以通过向`InventoryDAL`类型添加一个名为`InsertAuto()`的公共方法来查看其实际效果，该方法接受四个参数，这些参数映射到`Inventory`表的四列（`CarId`、`Color`、`Make`和`PetName`）。你使用这些参数来格式化一个字符串类型以插入新记录。最后，使用你的`SqlConnection`对象来执行 SQL 语句。

```csharp
public void InsertAuto(string color, string make, string petName)
{
    OpenConnection();
    // 格式化并执行 SQL 语句。
    string sql = $"Insert Into Inventory (Make, Color, PetName) Values ('{make}', '{color}', '{petName}')";
    // 使用我们的连接执行。
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

前面的方法接受三个字符串值，只要调用代码按正确顺序传递字符串，它就能正常工作。一个更好的方法是使用`Car`模型来创建一个强类型方法，确保所有属性都按正确顺序传递到方法中。

## 创建强类型 InsertCar() 方法

向你的`InventoryDAL`类添加另一个`InsertAuto()`方法，该方法接受一个`Car`模型作为参数。同时，在类的顶部添加一个`using AutoLotDAL.Models`，如下所示：

```csharp
public void InsertAuto(Car car)
{
    OpenConnection();
    // 格式化并执行 SQL 语句。
    string sql = "Insert Into Inventory (Make, Color, PetName) Values " +
                 $"('{car.Make}', '{car.Color}', '{car.PetName}')";
    // 使用我们的连接执行。
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

### 为关系数据库记录定义类

为关系数据库中的记录定义类，是构建数据访问库的常见方式，也是实体框架的核心，你将在下一章中看到这一点。

> **注意**：从安全角度来看，使用字符串拼接构建 SQL 语句可能存在风险（想想：SQL 注入攻击）。构建命令文本的首选方式是使用参数化查询，你将在本章后面学习到这一点。

## 添加删除逻辑

删除现有记录与插入新记录一样简单。与创建 `InsertAuto()` 代码时不同，这次你将学习一个重要的 `try`/`catch` 作用域，它用于处理尝试删除 `Customers` 表中某个个人当前已订购的汽车的可能性。外键的默认 `INSERT` 和 `UPDATE` 选项会阻止删除链接表中的相关记录。当发生这种情况时，会抛出 `SqlException`。一个真实的程序会智能地处理该错误；然而，在此示例中，你只是抛出一个新的异常。将以下方法添加到 `InventoryDAL` 类类型中：

```csharp
public void DeleteCar(int id)
{
    OpenConnection();
    // 获取要删除的汽车的 ID，然后执行删除操作。
    string sql = $"Delete from Inventory where CarId = '{id}'";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        try
        {
            command.CommandType = CommandType.Text;
            command.ExecuteNonQuery();
        }
        catch (SqlException ex)
        {
            Exception error = new Exception("抱歉！该汽车已被订购！", ex);
            throw error;
        }
    }
    CloseConnection();
}
```

## 添加更新逻辑

当涉及到更新 `Inventory` 表中现有记录的操作时，你首先要决定的是允许调用者更改什么，无论是汽车的颜色、昵称、品牌，还是以上所有内容。让调用者拥有完全灵活性的一种方法是定义一个接受 `string` 类型来表示任何 SQL 语句的方法，但这充其量是有风险的。

理想情况下，你希望有一组方法允许调用者以多种方式更新记录。然而，对于这个简单的数据访问库，你将定义一个单一方法，允许调用者更新给定汽车的昵称，如下所示：

```csharp
public void UpdateCarPetName(int id, string newPetName)
{
    OpenConnection();
    // 获取要修改昵称的汽车的 ID。
    string sql = $"Update Inventory Set PetName = '{newPetName}' Where CarId = '{id}'";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

### 使用参数化命令对象

目前，`InventoryDAL` 类型的插入、更新和删除逻辑对每个 SQL 查询都使用硬编码的字符串字面量。使用参数化查询时，SQL 参数是对象，而不是简单的文本块。以更面向对象的方式处理 SQL 查询有助于减少拼写错误（得益于强类型属性）；此外，参数化查询通常比字面 SQL 字符串执行得更快，因为它们只被解析一次（而不是每次将 SQL 字符串分配给 `CommandText` 属性时都解析）。参数化查询还有助于防范 SQL 注入攻击（一个众所周知的数据访问安全问题）。

为了支持参数化查询，ADO.NET 命令对象维护了一个单独参数对象的集合。默认情况下，此集合为空，但你可以插入任意数量的参数对象，这些对象映射到 SQL 查询中的占位符参数。当你想要将 SQL 查询中的参数与命令对象参数集合中的成员关联时，可以在 SQL 文本参数前加上 `@` 符号（至少在使用 Microsoft SQL Server 时是这样；并非所有 DBMS 都支持此表示法）。

#### 使用 `DbParameter` 类型指定参数

在构建参数化查询之前，你需要熟悉 `DbParameter` 类型（它是提供程序特定参数对象的基类）。此类维护了许多属性，允许你配置参数的名称、大小和数据类型，以及其他特征，包括参数的方向。表 21-7 描述了 `DbParameter` 类型的一些关键属性。

**表 21-7. `DbParameter` 类型的关键成员**

| 属性 | 含义 |
|----------|----------------|
| `DbType` | 获取或设置参数的本机数据类型，表示为 CLR 数据类型 |
| `Direction` | 获取或设置参数是仅输入、仅输出、双向还是返回值参数 |
| `IsNullable` | 获取或设置参数是否接受 null 值 |
| `ParameterName` | 获取或设置 `DbParameter` 的名称 |
| `Size` | 获取或设置数据的最大参数大小（以字节为单位）；这仅对文本数据有用 |
| `Value` | 获取或设置参数的值 |

现在，让我们通过重新编写以下版本的 `InsertAuto()` 方法来了解如何填充命令对象的 `DbParameter` 兼容对象集合，以利用参数对象（你可以对剩余的方法执行类似的重新编写；但是，对于此示例来说，这不是必需的）：

```csharp
public void InsertAuto(Car car)
{
    OpenConnection();
    // 注意 SQL 查询中的“占位符”。
    string sql = "Insert Into Inventory" +
                 "(Make, Color, PetName) Values" +
                 "(@Make, @Color, @PetName)";
    // 此命令将具有内部参数。
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        // 填充参数集合。
        SqlParameter parameter = new SqlParameter
        {
            ParameterName = "@Make",
            Value = car.Make,
            SqlDbType = SqlDbType.Char,
            Size = 10
        };
        command.Parameters.Add(parameter);
        parameter = new SqlParameter
        {
            ParameterName = "@Color",
            Value = car.Color,
            SqlDbType = SqlDbType.Char,
            Size = 10
        };
        command.Parameters.Add(parameter);
        parameter = new SqlParameter
        {
            ParameterName = "@PetName",
            Value = car.PetName,
            SqlDbType = SqlDbType.Char,
            Size = 10
        };
        command.Parameters.Add(parameter);
        command.ExecuteNonQuery();
        CloseConnection();
    }
}
```

再次注意，你的 SQL 查询由四个嵌入的占位符符号组成，每个符号都以 `@` 标记为前缀。你可以使用 `SqlParameter` 类型，通过 `ParameterName` 属性以强类型方式映射每个占位符，并指定各种详细信息（例如，其值、数据类型和大小）。在每个参数对象被填充后，通过调用 `Add()` 将其添加到命令对象的集合中。

> **注意**：此示例使用各种属性来建立参数对象。但请注意，参数对象支持许多重载的构造函数，允许你设置各种属性的值（这将产生更紧凑的代码库）。

虽然构建参数化查询通常需要更多代码，但最终结果是一种更方便地以编程方式调整 SQL 语句的方法，以及实现更好的整体性能。当你想要触发存储过程时，它们也非常有用。

### 执行存储过程

回想一下，存储过程是存储在数据库中的命名 SQL 代码块。你可以构建存储过程，使其返回一组行或标量数据类型，或执行任何其他有意义的操作（例如，插入、更新或删除记录）；你还可以让它们接受任意数量的可选参数。最终结果是一个工作单元，其行为类似于典型的方法，只是它位于数据存储上，而不是二进制业务对象上。目前，你的 `AutoLot` 数据库定义了一个名为 `GetPetName` 的存储过程。

现在考虑 `InventoryDAL` 类型的以下最终方法，它调用了你的存储过程。

```csharp
public string LookUpPetName(int carId)
{
    OpenConnection();
    string carPetName;
    // 建立存储过程名称。
    using (SqlCommand command = new SqlCommand("GetPetName", _sqlConnection))
    {
        command.CommandType = CommandType.StoredProcedure;
        // 输入参数。
        SqlParameter param = new SqlParameter
        {
            ParameterName = "@carId",
            SqlDbType = SqlDbType.Int,
            Value = carId,
            Direction = ParameterDirection.Input
        };
        command.Parameters.Add(param);
        // 输出参数。
        param = new SqlParameter
        {
            ParameterName = "@petName",
            SqlDbType = SqlDbType.Char,
            Size = 10,
            Direction = ParameterDirection.Output
        };
        command.Parameters.Add(param);
        // 执行存储过程。
        command.ExecuteNonQuery();
        // 返回输出参数。
        carPetName = (string)command.Parameters["@petName"].Value;
        CloseConnection();
    }
    return carPetName;
}
```

调用存储过程时，一个重要的方面是要记住：命令对象既可以表示一条 SQL 语句（默认情况），也可以表示一个存储过程的名称。当你希望通知命令对象它将调用一个存储过程时，你需要传入该过程的名称（作为构造函数参数或通过 `CommandText` 属性），并且必须将 `CommandType` 属性设置为 `CommandType.StoredProcedure`。（如果未能执行此操作，你将收到运行时异常，因为命令对象默认期望的是 SQL 语句。）

```csharp
SqlCommand command = new SqlCommand("GetPetName", _sqlConnection);
command.CommandType = CommandType.StoredProcedure;
```

接下来，请注意参数对象的 `Direction` 属性允许你指定传递给存储过程的每个参数的传递方向（例如，输入参数、输出参数、输入/输出参数或返回值）。与之前一样，你将每个参数对象添加到命令对象的参数集合中。

```csharp
// 输入参数。
SqlParameter param = new SqlParameter
{
    ParameterName = "@carID",
    SqlDbType = SqlDbType.Int,
    Value = car.CarID,
    Direction = ParameterDirection.Input
};
command.Parameters.Add(param);
```

在通过调用 `ExecuteNonQuery()` 完成存储过程后，你可以通过检查命令对象的参数集合并进行相应的类型转换来获取输出参数的值。

```csharp
// 返回输出参数。
carPetName = (string)command.Parameters["@petName"].Value;
```

至此，你已经拥有一个极其简单的数据访问库，可以用来构建客户端以显示和编辑数据（例如，基于控制台、桌面 GUI 或基于 HTML 的 Web 应用程序）。你尚未学习如何构建图形用户界面，因此接下来你将在一个新的控制台应用程序中测试你的数据库。

### 创建基于控制台的客户端应用程序

向 `AutoLotDAL` 解决方案中添加一个新的控制台应用程序（命名为 `AutoLotClient`）。将新项目设置为启动项目（在解决方案资源管理器中右键单击该项目，然后选择“设为启动项目”），并添加对 `AutoLotDAL` 项目的引用。在 `Program.cs` 文件的顶部添加以下 `using` 语句：

```csharp
using AutoLotDAL.DataOperations;
using AutoLotDAL.Models;
```

将 `Main()` 方法替换为以下代码，以测试 `AutoLotDAL`：

```csharp
class Program
{
    static void Main(string[] args)
    {
        InventoryDAL dal = new InventoryDAL();
        var list = dal.GetAllInventory();
        Console.WriteLine(" ************** 所有汽车 ************** ");
        Console.WriteLine("CarId\tMake\tColor\tPet Name");
        foreach (var itm in list)
        {
            Console.WriteLine($"{itm.CarId}\t{itm.Make}\t{itm.Color}\t{itm.PetName}");
        }
        Console.WriteLine();
        var car = dal.GetCar(list.OrderBy(x=>x.Color).Select(x => x.CarId).First());
        Console.WriteLine(" ************** 按颜色排序的第一辆车 ************** ");
        Console.WriteLine("CarId\tMake\tColor\tPet Name");
        Console.WriteLine($"{car.CarId}\t{car.Make}\t{car.Color}\t{car.PetName}");
        try
        {
            dal.DeleteCar(5);
            Console.WriteLine("汽车已删除。");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"发生异常：{ex.Message}");
        }
        dal.InsertAuto(new Car {Color="Blue",Make="Pilot",PetName = "TowMonster"});
        list = dal.GetAllInventory();
        var newCar = list.First(x => x.PetName == "TowMonster");
        Console.WriteLine(" ************** 新车 ************** ");
        Console.WriteLine("CarId\tMake\tColor\tPet Name");
        Console.WriteLine($"{newCar.CarId}\t{newCar.Make}\t{newCar.Color}\t{newCar.PetName}");
        dal.DeleteCar(newCar.CarId);
        var petName = dal.LookUpPetName(car.CarId);
        Console.WriteLine(" ************** 新车 ************** ");
        Console.WriteLine($"汽车昵称：{petName}");
        Console.Write("按回车键继续...");
        Console.ReadLine();
    }
}
```

### 理解数据库事务

让我们通过探讨数据库事务的概念来结束对 ADO.NET 的研究。简单来说，事务是一组数据库操作，它们必须作为一个整体要么全部成功，要么全部失败。正如你所想象的，事务对于确保表数据的安全、有效和一致至关重要。

当数据库操作涉及与多个表或多个存储过程（或数据库原子的组合）交互时，事务非常重要。经典的事务示例涉及在两个银行账户之间转移资金的过程。例如，如果你要将 500 美元从储蓄账户转入支票账户，以下步骤应以事务方式执行：

1. 银行应从你的储蓄账户中扣除 500 美元。
2. 银行应将 500 美元存入你的支票账户。

如果资金从储蓄账户中扣除但未转入支票账户（由于银行方面的某些错误），那将是非常糟糕的事情，因为这样你就会损失 500 美元！然而，如果这些步骤被封装在一个数据库事务中，数据库管理系统（DBMS）会确保所有相关步骤作为一个整体执行。如果事务的任何部分失败，整个操作将回滚到原始状态。另一方面，如果所有步骤都成功，则提交事务。

> **注意**：你可能在事务相关文献中熟悉了 ACID 这个缩写。它代表了严谨事务的四个关键属性：原子性（全有或全无）、一致性（数据在整个事务过程中保持稳定）、隔离性（事务之间互不干扰）和持久性（事务被保存并记录日志）。

事实证明，.NET 平台以多种方式支持事务。本章将介绍 ADO.NET 数据提供程序的事务对象（对于 `System.Data.SqlClient` 而言是 `SqlTransaction`）。.NET 基类库还在众多 API 中提供了事务支持，包括以下内容：

- `System.EnterpriseServices`：此命名空间（位于 `System.EnterpriseServices.dll` 程序集中）提供的类型允许你与 COM+ 运行时层集成，包括其对分布式事务的支持。
- `System.Transactions`：此命名空间（位于 `System.Transactions.dll` 程序集中）包含的类允许您为各种服务（例如 MSMQ、ADO.NET 和 COM+）编写自己的事务应用程序和资源管理器。
- Windows Communication Foundation：WCF API 提供了服务，以通过各种分布式绑定类来促进事务。

除了 .NET 基类库中内置的事务支持外，还可以使用数据库管理系统中的 SQL 语言。例如，您可以编写一个使用 `BEGIN TRANSACTION`、`ROLLBACK` 和 `COMMIT` 语句的存储过程。

#### ADO.NET 事务对象的关键成员

虽然整个基类库中都存在支持事务的类型，但您将重点关注 ADO.NET 数据提供程序中的事务对象，所有这些对象都派生自 `DBTransaction` 并实现 `IDbTransaction` 接口。回顾本章开头，`IDbTransaction` 定义了以下几个成员：

```csharp
public interface IDbTransaction : IDisposable
{
    IDbConnection Connection { get; }
    IsolationLevel IsolationLevel { get; }
    void Commit();
    void Rollback();
}
```

请注意 `Connection` 属性，它返回一个对发起当前事务的连接对象的引用（正如您将看到的，您从给定的连接对象获取一个事务对象）。当每个数据库操作都成功时，您调用 `Commit()` 方法。这样做会导致每个待处理的更改都持久化到数据存储中。相反，在发生运行时异常时，您可以调用 `Rollback()` 方法，该方法会通知 DBMS 忽略任何待处理的更改，从而保留原始数据。

> **注意**
>
> 事务对象的 `IsolationLevel` 属性允许您指定事务应如何积极地防范其他并行事务的活动。默认情况下，事务在提交之前是完全隔离的。有关 `IsolationLevel` 枚举值的详细信息，请查阅 .NET Framework 4.7 SDK 文档。

除了 `IDbTransaction` 接口定义的成员之外，`SqlTransaction` 类型还定义了一个名为 `Save()` 的额外成员，它允许您定义保存点。此概念允许您将失败的事务回滚到指定的命名点，而不是回滚整个事务。本质上，当您使用 `SqlTransaction` 对象调用 `Save()` 时，您可以指定一个友好的字符串名称。当您调用 `Rollback()` 时，您可以将此相同的名称作为参数指定，以执行有效的部分回滚。不带参数调用 `Rollback()` 会导致所有待处理的更改被回滚。

#### 向 AutoLot 数据库添加 CreditRisks 表

现在让我们看看如何使用 ADO.NET 事务。首先，使用 SQL Server Management Studio 向 `AutoLot` 数据库添加一个名为 `CreditRisks` 的新表，该表具有与您在本章前面创建的 `Customers` 表相同的列：`CustId`（主键）、`FirstName` 和 `LastName`。顾名思义，`CreditRisks` 是您用来存放未通过信用检查的不良客户的地方。创建该表的 SQL 如下所示：

```sql
CREATE TABLE [dbo].[CreditRisks] (
    [CustID] INT NOT NULL,
    [FirstName] NVARCHAR(50) NULL,
    [LastName] NVARCHAR(50) NULL,
    PRIMARY KEY CLUSTERED ( [CustID] ASC )
)
```

与之前将资金从储蓄账户转移到支票账户的示例类似，此示例（将风险客户从 `Customers` 表移动到 `CreditRisks` 表）应在事务范围的监控下进行（毕竟，您需要记住那些信用不佳者的名字）。具体来说，您需要确保要么成功地从 `Customers` 表中删除当前的信用风险客户并将其添加到 `CreditRisks` 表中，要么这两个数据库操作都不发生。

> **注意**
>
> 从数据库设计的角度来看，您不需要构建一个全新的数据库表来捕获高风险客户；相反，您可以在现有的 `Customers` 表中添加一个名为 `IsCreditRisk` 的布尔列。但是，这个新表让您可以处理一个简单的事务。

#### 向 InventoryDAL 添加事务方法

现在让我们看看如何以编程方式处理 ADO.NET 事务。首先，打开您之前创建的 `AutoLotDAL` 代码库项目，并向 `InventoryDAL` 类添加一个名为 `ProcessCreditRisk()` 的新公共方法，以处理感知到的信用风险。（请注意，此示例避免使用参数化查询以保持实现简单；但是，对于生产级别的方法，您应该使用此类查询）。

```csharp
public void ProcessCreditRisk(bool throwEx, int custId)
{
    OpenConnection();
    // First, look up current name based on customer ID.
    string fName;
    string lName;
    var cmdSelect = new SqlCommand($"Select * from Customers where CustId = {custId}",
        _sqlConnection);
    using (var dataReader = cmdSelect.ExecuteReader())
    {
        if (dataReader.HasRows)
        {
            dataReader.Read();
            fName = (string)dataReader["FirstName"];
            lName = (string)dataReader["LastName"];
        }
        else
        {
            CloseConnection();
            return;
        }
    }
    // Create command objects that represent each step of the operation.
    var cmdRemove =
        new SqlCommand($"Delete from Customers where CustId = {custId}",
            _sqlConnection);
    var cmdInsert =
        new SqlCommand("Insert Into CreditRisks" +
            $"(FirstName, LastName) Values('{fName}', '{lName}')",
            _sqlConnection);
    // We will get this from the connection object.
    SqlTransaction tx = null;
    try
    {
        tx = _sqlConnection.BeginTransaction();
        // Enlist the commands into this transaction.
        cmdInsert.Transaction = tx;
        cmdRemove.Transaction = tx;
        // Execute the commands.
        cmdInsert.ExecuteNonQuery();
```

cmdRemove.ExecuteNonQuery();

// Simulate error.

if (throwEx)

{

throw new Exception("Sorry!  Database error! Tx failed...");

}

// Commit it!

tx.Commit();

}

catch (Exception ex)

{

Console.WriteLine(ex.Message);

// Any error will roll back transaction.  Using the new conditional access operator to check for null.

tx?.Rollback();

}

finally

{

CloseConnection();

}

}

```

在这里，您使用一个传入的`bool`参数来表示当您尝试处理有问题的客户时是否会抛出一个任意异常。这允许您模拟一个会导致数据库事务失败的不可预见情况。显然，您在这里这样做仅出于说明目的；一个真正的数据库事务方法不会允许调用者随意强制逻辑失败！

请注意，您使用了两个`SqlCommand`对象来表示您将要启动的事务中的每一步。在您根据传入的`custID`参数获取客户的姓名之后，您可以使用`BeginTransaction()`从连接对象获取一个有效的`SqlTransaction`对象。接下来，也是最重要的，您必须通过将每个命令对象的`Transaction`属性分配给您刚刚获取的事务对象来将其登记到该事务中。如果您不这样做，`Insert`/`Delete`逻辑将不会处于事务上下文中。

在每个命令上调用`ExecuteNonQuery()`后，当且仅当`bool`参数值为`true`时，你会抛出一个异常。在这种情况下，所有待处理的数据库操作都将回滚。如果你不抛出异常，一旦调用`Commit()`，两个步骤都将提交到数据库表中。现在编译你修改后的`AutoLotDAL`项目，以确保没有任何拼写错误。

### 测试你的数据库事务

在 SSMS 中，选择一个客户，并记下`CustId`。在我的数据副本中，我将使用 Dave Benner，其`CustID`为 1。接下来，在`AutoLotClient`项目的`Program.cs`中添加一个名为`MoveCustomer()`的新方法。

```csharp
public static void MoveCustomer()
{
    Console.WriteLine("***** 简单事务示例 *****\n");
    // 一种允许事务成功或失败的简单方法。
    bool throwEx = true;
    Console.Write("是否要抛出异常 (Y 或 N): ");
    var userAnswer = Console.ReadLine();
    if (userAnswer?.ToLower() == "n")
    {
        throwEx = false;
    }
    var dal = new InventoryDAL();
    // 处理客户 1 – 输入要移动的客户 ID。
    dal.ProcessCreditRisk(throwEx, 1);
    Console.WriteLine("检查 CreditRisk 表以查看结果");
    Console.ReadLine();
}
```

如果你运行程序并选择抛出异常，你会发现该客户并未从`Customers`表中删除，因为整个事务已被回滚。然而，如果你没有抛出异常，你会发现该客户不再存在于`Customers`表中，而是被移到了`CreditRisks`表中。

### 使用 ADO.NET 执行批量复制

在需要向数据库加载大量记录的情况下，目前展示的方法效率较低。SQL Server 有一个专门为此场景设计的特性，称为批量复制，它在 ADO.NET 中通过`SqlBulkCopy`类实现。本章的这一部分将展示如何使用 ADO.NET 实现此功能。

#### 探索 `SqlBulkCopy` 类

`SqlBulkCopy`类有一个方法`WriteToServer()`（以及异步版本`WriteToServerAsync()`），它处理记录列表并将数据写入数据库，效率比编写一系列`insert`语句并使用`Command`对象执行它们更高。`WriteToServer`的重载接受`DataTable`、`DataReader`或`DataRow`数组，如图 21-15 所示。

![A340876_8_En_21_Fig15_HTML.jpg](img/A340876_8_En_21_Fig15_HTML.jpg)

图 21-15. 探索`SqlBulkCopy`类

为了与本章的主题保持一致，你将使用`DataReader`版本。为此，你需要创建一个自定义数据读取器。

#### 创建自定义数据读取器

你希望自定义数据读取器是通用的，并持有一个要导入的模型列表。首先在`AutoLotDAL`项目中创建一个名为`BulkImport`的新文件夹，然后在该文件夹中创建一个实现`IDataReader`的新泛型接口`IMyDataReader`，如下所示：

```csharp
public interface IMyDataReader : IDataReader
{
    List Records { get; set; }
}
```

接下来是实现自定义数据读取器的任务。正如你已经看到的，数据读取器有很多活动部件。对你来说，好消息是，对于`SqlBulkCopy`，你只需要实现其中的一小部分。创建一个名为`MyDataReader`的新泛型类，并让它实现`IMyDataReader`。同时，将`using`语句更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Reflection;
```

让 Visual Studio 为你实现所有方法，这将是你自定义数据读取器的起点。此场景下需要实现的方法详见表 21-8。

表 21-8. `IDataReader`中用于`SqlBulkCopy`的关键方法

| 方法 | 含义 |
| --- | --- |
| `Read` | 获取下一条记录；如果还有下一条记录则返回`true`，如果到达列表末尾则返回`false` |
| `FieldCount` | 获取数据源中的字段总数 |
| `GetName` | 根据序号位置获取字段名称 |
| `GetOrdinal` | 根据字段名称获取序号位置 |
| `GetValue` | 根据序号位置获取字段的值 |

从`Read()`方法开始，如果读取器位于列表末尾则返回`false`，如果不在列表末尾则返回`true`（并递增一个类级别的计数器）。添加一个类级别变量来保存`List<T>`的当前索引，并像这样更新`Read()`方法：

```csharp
public class MyDataReader : IMyDataReader
{
    private int _currentIndex = -1;
    public bool Read()
    {
        if ((_currentIndex + 1) >= Records.Count) return false;
        _currentIndex++;
        return true;
    }
}
```

每个`get`方法和`FieldCount`方法都需要对要加载的特定模型有深入的了解。你当然可以为每种类型硬编码细节，但这会带来大量工作。`GetName()`方法的一个示例（使用`Car`模型）如下：

```csharp
public object GetValue(int i)
{
    Car currentRecord = Records[_currentIndex] as Car;
    switch (i)
    {
        case 0: return currentRecord.CarId;
        case 1: return currentRecord.Color;
        case 2: return currentRecord.Make;
        case 3: return currentRecord.PetName;
        default: return string.Empty;
    }
}
```

数据库只有四个表，但这意味着你仍然需要四种数据读取器的变体。想象一下，如果你有一个包含更多表的真实生产数据库！你可以使用反射（在第 15 章中介绍）和 LINQ to Objects（在第 12 章中介绍）做得更好。创建一个默认构造函数，它将获取泛型类型的所有属性，并从反射的属性中创建一个`Dictionary`，将每个属性的名称与其索引关联起来。同时添加两个类级别变量来保存构造函数中收集的值。添加的代码如下：

```csharp
private readonly PropertyInfo[] _propertyInfos;
```

### 执行批量复制

在 `BulkImport` 文件夹中添加一个名为 `ProcessBulkImport.cs` 的新公共静态类。添加处理打开和关闭连接的代码（类似于 `InventoryDAL` 类中的代码），如下所示：

```csharp
private static SqlConnection _sqlConnection = null;
private static readonly string _connectionString =
    @"Data Source = (localdb)\mssqllocaldb;Integrated Security=true;Initial Catalog=AutoLot";

private static void OpenConnection()
{
    _sqlConnection = new SqlConnection {ConnectionString = _connectionString};
    _sqlConnection.Open();
}

private static void CloseConnection()
{
    if (_sqlConnection?.State != ConnectionState.Closed)
    {
        _sqlConnection?.Close();
    }
}
```

`SqlBulkCopy` 类需要名称（以及架构，如果不同于 `dbo`）来处理记录。在创建新的 `SqlBulkCopy` 实例（传入连接对象）后，设置 `DestinationTableName` 属性。然后，创建一个新的自定义数据读取器实例，其中包含要批量复制的列表，并调用 `WriteToServer`。`ExecuteBulkImport` 方法如下所示：

```csharp
public static void ExecuteBulkImport(IEnumerable records, string tableName)
{
    OpenConnection();
    using (SqlConnection conn = _sqlConnection)
    {
        SqlBulkCopy bc = new SqlBulkCopy(conn)
        {
            DestinationTableName = tableName
        };
        var dataReader = new MyDataReader(records.ToList());
        try
        {
            bc.WriteToServer(dataReader);
        }
        catch (Exception ex)
        {
            //此处应进行相应处理
        }
        finally
        {
            CloseConnection();
        }
    }
}
```

### 测试批量复制

在 `Program.cs` 中添加一个名为 `DoBulkCopy.cs` 的新方法。创建一个 `Car` 对象列表，并将其（以及表名）传递给 `ExecuteBulkImport` 方法。其余代码用于显示批量复制的结果：

```csharp
public static void DoBulkCopy()
{
    Console.WriteLine(" ************** 执行批量复制 ************** ");
    var cars = new List
    {
        new Car() {Color = "蓝色", Make = "本田", PetName = "我的车 1"},
        new Car() {Color = "红色", Make = "沃尔沃", PetName = "我的车 2"},
        new Car() {Color = "白色", Make = "大众", PetName = "我的车 3"},
        new Car() {Color = "黄色", Make = "丰田", PetName = "我的车 4"}
    };
    ProcessBulkImport.ExecuteBulkImport(cars, "Inventory");
    InventoryDAL dal = new InventoryDAL();
    var list = dal.GetAllInventory();
    Console.WriteLine(" ************** 所有汽车 ************** ");
    Console.WriteLine("CarId\t 品牌\t 颜色\t 昵称");
    foreach (var itm in list)
    {
        Console.WriteLine($"{itm.CarId}\t{itm.Make}\t{itm.Color}\t{itm.PetName}");
    }
    Console.WriteLine();
}
```

现在，可以使用反射信息以通用方式实现以下方法。更新后的方法如下所示：

```csharp
private readonly Dictionary _nameDictionary;

public MyDataReader()
{
    _propertyInfos = typeof(T).GetProperties();
    _nameDictionary = _propertyInfos
        .Select((x, index) => new { x.Name, index })
        .ToDictionary(pair => pair.Name, pair => pair.index);
}

public int FieldCount => _propertyInfos.Length;

public string GetName(int i)
    => i >= 0 && i < _propertyInfos.Length ? _propertyInfos[i].Name : string.Empty;

public int GetOrdinal(string name)
    => _nameDictionary.ContainsKey(name) ? _nameDictionary[name] : -1;

public object GetValue(int i)
    => _propertyInfos[i].GetValue(Records[_currentIndex]);
```

虽然仅添加四辆新车并不能体现使用`SqlBulkCopy`类的工作优势，但可以想象一下尝试加载数千条记录的场景。我曾为客户执行过此类操作，加载时间仅需几秒钟，而逐条循环处理每条记录则需要数小时！与.NET中的一切一样，这只是工具箱中的又一件工具，可在最合适的场景下使用。

#### 源代码

你可以在第`21`章的子目录中找到`AutoLotDAL`解决方案。

### 本章小结

ADO.NET是.NET平台的原生数据访问技术，你可以通过三种不同的方式使用它：连接模式、断开模式，或通过ORM（如Entity Framework）。在本章中，你首先学习了数据提供程序的作用，它们本质上是多个抽象基类（位于`System.Data.Common`命名空间）和接口类型（位于`System.Data`命名空间）的具体实现。你还了解到，可以使用ADO.NET数据提供程序工厂模型构建与提供程序无关的代码库。

你还学习了如何使用连接层中的连接对象、事务对象、命令对象和数据读取器对象来执行选择、更新、插入和删除记录的操作。此外，请记住，命令对象支持内部参数集合，你可以使用它为SQL查询增加一定的类型安全性；在触发存储过程时，这些参数也相当有用。

接下来，你学习了如何使用事务保护数据操作代码，并在本章末尾介绍了如何使用`SqlBulkCopy`类通过.NET将大量数据加载到SQL Server中。

# 22. 初识 Entity Framework

上一章探讨了ADO.NET的基础知识。自.NET平台首次发布以来，ADO.NET就使.NET程序员能够（以相对直接的方式）处理关系数据。然而，微软在.NET 3.5 Service Pack 1中引入了ADO.NET API的一个新组件，称为Entity Framework（或简称为EF）。

> **注意**
> 尽管EF的第一个版本受到了广泛批评，但微软的EF团队一直在努力发布新版本。目前（在撰写本文时），完整.NET Framework的EF当前版本为`6.1.3`，与早期版本相比，它包含了丰富的功能和性能改进。Entity Framework Core（以前称为EF 7）也已可用，并将在第IX部分与.NET Core一起介绍。

EF的总体目标是允许你使用直接映射到应用程序中业务对象（或领域对象）的对象模型，与关系数据库中的数据进行交互。例如，你不再需要将一批数据视为行和列的集合，而是可以对一组强类型对象（称为实体）进行操作。这些实体本身也原生支持LINQ，你可以使用在第12章中学到的相同LINQ语法对它们进行查询。EF运行时引擎会代表你将LINQ查询转换为适当的SQL查询。

本章将向你介绍如何使用Entity Framework进行数据访问。你将学习如何创建领域模型、将模型类映射到数据库，以及`DbContext`类的作用。你还将了解导航属性、事务和并发检查。

完成本章后，你将拥有`AutoLotDAL.dll`的最终版本。你将在本书的其余部分使用此版本的`AutoLotDAL.dll`（直到本书后面使用EF .NET Core重新构建它）。

> **注意**
> Entity Framework的所有版本（包括EF 6.x及更早版本）都支持使用实体设计器创建实体数据模型XML (EDMX)文件。从版本4.1开始，EF增加了对普通旧式CLR对象 (POCO)的支持，使用一种称为Code First的技术。EF Core将仅支持Code First范式，放弃所有EDMX支持。出于这个原因（以及EDMX范式的许多其他问题），本章仅使用Code First范式。实际上，Code First这个名称很糟糕，因为它给人的印象是你不能将其用于现有数据库。我更喜欢Code Centric这个术语，但微软没有征求我的意见！

### 理解 Entity Framework 的作用

ADO.NET为你提供了一种框架，让你可以通过连接、命令和数据读取器来选择、插入、更新和删除数据。虽然这很好，但ADO.NET的这些方面迫使你以与物理数据库模式紧密耦合的方式处理获取的数据。例如，回想一下，当你使用连接层时，你通常通过向数据读取器指定列名来遍历每条记录。

当你使用ADO.NET时，必须始终注意后端数据库的物理结构。你必须了解每个数据表的模式，编写可能很复杂的SQL查询来与这些数据表进行交互，等等。这可能会迫使你编写相当冗长的C#代码，因为C#本身并不直接使用数据库模式的语言。

更糟糕的是，物理数据库通常的构建方式完全侧重于数据库结构，例如外键、视图、存储过程和数据规范化，而不是面向对象编程。

Entity Framework缩小了数据库的目标和优化与面向对象编程的目标和优化之间的差距。使用EF，你可以与关系数据库进行交互，而无需看到一行SQL代码（如果你愿意的话）。相反，当你对强类型类应用LINQ查询时，EF运行时会代表你生成适当的SQL语句。

> **注意**
> LINQ to Entities是描述将LINQ查询应用于ADO.NET EF实体对象的术语。

EF只是数据访问API的另一种方法，并不一定旨在完全取代直接从C#代码使用ADO.NET。然而，一旦你花一些时间使用EF，你会很快发现自己更喜欢这种丰富的对象模型，而不是从头开始创建所有数据访问代码。EF是你工具箱中的另一件工具，只有你自己才能决定哪种方法最适合你的项目。

您可能还记得.NET 3.5中引入的一个名为`LINQ to SQL`的数据库编程API。该API在概念上（以及在编程结构上）与EF非常接近。`LINQ to SQL`目前处于维护模式，这意味着它只会接收关键的错误修复。如果您有使用`LINQ to SQL`的应用程序，请注意微软的官方政策是支持所有软件在其“生命周期结束”后至少十年。因此，虽然它不会被软件守护者从您的机器上移除，但雷德蒙德那些友善人士的官方说法是，您应该将精力投入到EF上，而不是`LINQ to SQL`。他们当然专注于EF。

#### 实体的作用

前面提到的强类型类（并在上一章中用`Car`类演示过）在官方上被称为实体。实体是物理数据库的概念模型，它映射到您的业务领域。正式地说，这个模型被称为实体数据模型（EDM）。EDM是一组客户端类，通过实体框架的约定和配置映射到物理数据库。您应该理解，实体不必直接映射到数据库架构，通常它们也不会。您可以自由地构建实体类以满足应用程序的需求，然后将您独特的实体映射到数据库架构。

> **注意**
> 在Code First世界中，大多数人将POCO类称为模型，并将这些类的集合称为对象图。当模型类使用来自数据存储的数据实例化时，它们被称为实体。实际上，这些术语几乎可以互换使用，并且在本章中都会用到。

例如，以`AutoLot`数据库中的简单`Inventory`表和上一章中的`Car`模型类为例。通过模型配置，您告知EF`Car`模型代表`Inventory`表。这种松散耦合意味着您可以塑造实体，使其紧密地模拟您的业务领域。

> **注意**
> 在许多情况下，模型类将与相关的数据库表同名。但是，请记住，您始终可以重新塑造模型以匹配您的业务情况。

稍后您将使用EF构建一个完整的示例。不过，现在请考虑以下`Program`类，它使用`Car`模型类和一个名为`AutoLotEntities`的相关上下文类（稍后介绍）向`AutoLot`的`Inventory`表添加新行。

```csharp
class Program
{
    static void Main(string[] args)
    {
        // Connection string automatically read from config file.
        using (AutoLotEntities context = new AutoLotEntities())
        {
            // Add a new record to Inventory table, using our model.
            context.Cars.Add(new Car() { Color = "Black",
                                         Make = "Pinto",
                                         PetName = "Pete" });
            context.SaveChanges();
        }
    }
}
```

EF 检查您的模型和上下文类的配置，以获取 `Inventory` 表的客户端表示形式（此处是一个名为 `Car` 的类），并将其映射回 `Inventory` 表的正确列。请注意，您看不到任何 SQL `INSERT` 语句的踪迹。您只需向由上下文对象的 `Cars` 属性维护的集合中添加一个新的 `Car` 对象，然后保存更改。

前面的示例中没有任何魔法。在底层，会建立并打开一个数据库连接，生成并执行正确的 SQL 语句，然后释放并关闭连接。这些细节由框架为您处理。现在，让我们看看使这成为可能的 EF 核心服务。

## 实体框架的构建块

EF（其核心）使用了您在上一章中已经研究过的 ADO.NET 基础架构。与任何 ADO.NET 交互一样，EF 使用 ADO.NET 数据提供程序与数据存储进行通信。但是，数据提供程序必须更新以支持一组新的服务，然后才能与 EF API 交互。正如您所料，Microsoft SQL Server 数据提供程序已更新了必要的基础架构，这在您使用 `System.Data.Entity.dll` 程序集时会考虑到。

> **注意**
>
> 许多第三方数据库（例如 Oracle 和 MySQL）提供支持 EF 的数据提供程序。如果您不使用 SQL Server，请咨询您的数据库供应商以获取详细信息，或导航至 [`https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview`](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview) 获取已知 ADO.NET 数据提供程序的列表。

除了向 Microsoft SQL Server 数据提供程序添加必要的位之外，`System.Data.Entity.dll` 程序集还包含负责 EF 服务本身的各种命名空间。要关注的 EF API 的第一个关键部分是 `DbContext` 类。当您为数据访问库使用 EF 时，您将创建一个派生的、特定于模型的上下文。

## DbContext 类的作用

`DbContext` 类代表了工作单元和存储库模式的组合，可用于查询数据库并将更改分组在一起，作为一个工作单元写回。`DbContext` 为子类提供了许多核心服务，包括保存所有更改（这会导致数据库更新）、调整连接字符串、删除对象、调用存储过程以及处理其他基本细节。表 22-1 显示了 `DbContext` 的一些常用成员。

**表 22-1. `DbContext` 的常用成员**

| `DbContext` 的成员 | 生命周期中的含义 |
| :--- | :--- |
| `DbContext` | 派生上下文类默认使用的构造函数。字符串参数是数据库名称或存储在 `*.config` 文件中的连接字符串。 |
| `Entry`<br>`Entry<TEntity>` | 检索 `System.Data.Entity.Infrastructure.DbEntityEntry` 对象，该对象提供对信息的访问以及执行实体操作的能力。 |
| `GetValidationErrors` | 验证跟踪的条目并返回 `System.Data.Entity.Validation.DbEntityValidationResults` 的集合。 |
| `SaveChanges`<br>`SaveChangesAsync` | 保存此上下文中所做的所有更改到数据库。返回受影响实体的数量。 |
| `Configuration` | 提供对上下文配置属性的访问。 |
| `Database` | 提供对底层数据库进行创建/删除/存在性检查的机制，对底层数据存储执行存储过程和原始 SQL 语句，并公开事务功能。 |

`DbContext` 也实现了 `IObjectContextAdapter`，因此 `ObjectContext` 类中可用的任何功能也都是可用的。虽然 `DbContext` 可以满足您的大部分需求，但有两个事件可能非常有用，您将在本章后面看到。表 22-2 列出了这些事件。

**表 22-2. `DbContext` 中的事件**

| `DbContext` 的事件 | 生命周期中的含义 |
| :--- | :--- |
| `ObjectMaterialized` | 当作为查询或加载操作的一部分从数据存储创建新的实体对象时触发 |
| `SavingChanges` | 当更改正在保存到数据存储但数据尚未持久化时发生 |

## 派生上下文类的作用

### Entity Framework Code First

如前所述，`DbContext` 类在使用 EF Code First 时提供了核心功能。在你的项目中，你将创建一个派生自 `DbContext` 的类，用于你的特定领域。在构造函数中，你需要将连接字符串的名称传递给基类，如下所示：

```csharp
public class AutoLotEntities : DbContext
{
    public AutoLotEntities() : base("name=AutoLotConnection")
    {
    }

    protected override void Dispose(bool disposing)
    {
    }
}
```

### `DbSet<T>` 的作用

要向上下文中添加表，你需要为对象模型中的每个表添加一个 `DbSet<T>`。为了启用延迟加载，上下文中的属性需要是虚拟的，如下所示：

```csharp
public virtual DbSet<CreditRisks> CreditRisks { get; set; }
public virtual DbSet<Customers> Customers { get; set; }
public virtual DbSet<Inventory> Inventory { get; set; }
public virtual DbSet<Orders> Orders { get; set; }
```

每个 `DbSet<T>` 都为每个集合提供了一系列核心服务，例如在表示的表中创建、删除和查找记录。表 22-3 描述了 `DbSet<T>` 类的一些核心成员。

**表 22-3. `DbSet<T>` 的常见成员**

| `DbSet<T>` 的成员 | 含义 |
| --- | --- |
| `Add` / `AddRange` | 允许你向集合中插入一个新对象（或一组对象）。它们将被标记为 `Added` 状态，并在对 `DbContext` 调用 `SaveChanges`（或 `SaveChangesAsync`）时插入到数据库中。 |
| `Attach` | 将一个对象与 `DbContext` 关联。这通常用于像 ASP.NET/MVC 这样的断开连接应用程序中。 |
| `Create` / `Create<T>` | 创建指定实体类型的新实例。 |
| `Find` / `FindAsync` | 通过主键查找数据行，并返回表示该行的对象。 |
| `Remove` / `RemoveRange` | 标记一个对象（或一组对象）以进行删除。 |
| `SqlQuery` | 创建一个原始 SQL 查询，该查询将返回此集合中的实体。 |

一旦你深入到对象上下文的正确属性，就可以调用 `DbSet<T>` 的任何成员。再次考虑本章开头几页中显示的示例代码：

```csharp
using (AutoLotEntities context = new AutoLotEntities())
{
    // 使用我们的实体向 Inventory 表添加一条新记录。
    context.Cars.Add(new Car() { ColorOfCar = "Black",
        MakeOfCar = "Pinto",
        NicknameOfCar = "Pete" });
    context.SaveChanges();
}
```

这里，`AutoLotEntities` 是一个派生的 `DbContext`。`Cars` 属性使你可以访问 `DbSet<Car>` 变量。你使用此引用来插入一个新的 `Car` 实体对象，并告诉 `DbContext` 将所有更改保存到数据库。

`DbSet<T>` 通常是 LINQ to Entity 查询的目标；因此，`DbSet<T>` 支持你在第 12 章中学到的相同扩展方法，例如 `ForEach()`、`Select()` 和 `All()`。此外，`DbSet<T>` 从其直接父类 `DbQuery<T>` 获得了大量功能，该类表示一个强类型 LINQ（或 Entity SQL）查询。

#### Code First 详解

如前所述，Code First 并不意味着你不能将 EF 与现有数据库一起使用。它实际上只是意味着没有 EDMX 模型。我更喜欢术语 **Code Centric**，因为这才是它的真正含义。你可以从现有数据库使用 Code First，或者使用 EF 迁移从实体创建新数据库。

#### 事务支持

所有版本的 EF 都将每次对 `SaveChanges`/`SaveChangesAsync` 的调用包装在一个事务中。这些自动事务的隔离级别与数据库的默认隔离级别相同（对于 SQL Server 是 `READ COMMITTED`）。如果需要，你可以在 EF 的事务支持中添加更多控制。有关更多信息，请参阅 [`msdn.microsoft.com/en-us/data/dn456843.aspx?f=255&MSPPError=-2147217396`](https://msdn.microsoft.com/en-us/data/dn456843.aspx%3Ff=255%26MSPPError=-2147217396)。

> **注意：** 虽然本书未涉及，但使用 `DbContext` 数据库对象的 `ExecuteSqlCommand()` 执行 SQL 语句现在被包装在一个隐式事务中。这是 EF 版本 6 中的新功能。

#### 实体状态和更改跟踪

`DbChangeTracker` 会自动跟踪加载到 `DbContext` 中 `DbSet<T>` 内的任何对象的状态。在前面的示例中，在 `using` 语句内部，对数据的任何更改都将被跟踪，并在对 `AutoLotEntities` 类调用 `SaveChanges` 时保存。表 22-4 列出了对象状态的可能值。

**表 22-4.** 实体状态枚举值

| 值 | 含义 |
| --- | --- |
| `Detached` | 对象存在但未被跟踪。实体在创建后、添加到对象上下文之前立即处于此状态。 |
| `Unchanged` | 自对象附加到上下文或上次调用 `SaveChanges()` 方法以来，对象未被修改。 |
| `Added` | 对象是新的，已添加到对象上下文，但尚未调用 `SaveChanges()` 方法。 |
| `Deleted` | 对象已从对象上下文中删除，但尚未从数据存储中移除。 |
| `Modified` | 对象的某个标量属性已被修改，但尚未调用 `SaveChanges()` 方法。 |

如果你需要检查对象的状态，请使用以下代码：

```
EntityState state = context.Entry(entity).State;
```

你通常不需要担心对象的状态。但是，在删除对象的情况下，你可以将对象的状态设置为 `EntityState.Deleted`，从而节省一次数据库往返。你将在本章后面执行此操作。

#### Entity Framework 数据注解

数据注解是用于塑造实体的 C# 属性。表 22-5 列出了一些最常用的数据注解，用于定义实体类和属性如何映射到数据库表和字段。你还可以使用更多注解来优化模型并添加验证，正如你将在本章和本书的其余部分中看到的那样。

**表 22-5.** Entity Framework 支持的数据注解

| 数据注解 | 含义 |
| --- | --- |
| `Key` | 定义模型的主键。如果键属性名为 `Id` 或将类名与 `Id` 组合（例如 `OrderId`），则不需要此注解。如果键是复合键，则必须添加带有 `Order` 的 `Column` 属性，例如 `Column[Order=1]` 和 `Column[Order=2]`。键字段隐式也是 `[Required]`。 |
| `Required` | 将属性声明为不可为 null。 |
| `ForeignKey` | 声明用作导航属性外键的属性。 |
| `StringLength` | 指定字符串属性的最小和最大长度。 |
| `NotMapped` | 声明一个未映射到数据库字段的属性。 |
| `ConcurrencyCheck` | 标记一个字段，用于在数据库服务器执行更新、插入或删除操作时进行并发检查。 |
| `TimeStamp` | 将类型声明为行版本或时间戳（取决于数据库提供程序）。 |
| `Table` / `Column` | 允许你以与数据库中声明不同的方式命名模型类和字段。`Table` 属性还允许指定架构（只要数据存储支持架构）。 |
| `DatabaseGenerated` | 指定字段是否由数据库生成。它接受 `Computed`、`Identity` 或 `None` 之一。 |
| `NotMapped` | 指定 EF 需要忽略此属性与数据库字段的关系。 |
| `Index` | 指定应为列创建索引。你可以指定聚集、唯一、名称和顺序。 |

#### 从现有数据库使用 Code First

现在你已经从宏观层面更好地理解了什么是 ADO.NET Entity Framework 及其工作原理，是时候来看你的第一个完整示例了。你将构建一个简单的控制台应用程序，该程序使用 Code First 从现有数据库创建模型类，以表示你在第 21 章中构建的现有 `AutoLot` 数据库。

### 生成模型

首先，创建一个名为 `AutoLotConsoleApp` 的新控制台应用程序项目。通过“项目” ➤ “新建文件夹”菜单选项向项目添加一个文件夹，并将其命名为 `EF`。选择新的 `EF` 文件夹，然后选择“项目” ➤ “添加新项”（确保选中“数据”节点）以插入一个名为 `AutoLotEntities` 的新 ADO.NET 实体数据模型项（如图 22-1 所示）。

![A340876_8_En_22_Fig1_HTML.jpg](img/A340876_8_En_22_Fig1_HTML.jpg)

图 22-1. 插入新的 ADO.NET EDM 项目项

单击“添加”按钮将启动实体模型数据向导。向导的第一步允许你选择使用 Entity Framework 设计器（从现有数据库或创建空设计器）或使用 Code First（从现有数据库或创建空 `DbContext`）生成 EDM 的选项。选择“来自数据库的 Code First”选项，然后单击“下一步”按钮（见图 22-2）。

![A340876_8_En_22_Fig2_HTML.jpg](img/A340876_8_En_22_Fig2_HTML.jpg)

图 22-2. 从现有数据库生成 EDM

“选择数据库连接”屏幕会自动填充存储在 Visual Studio 中的任何连接字符串。如果你在 Visual Studio 服务器资源管理器中已有到数据库的连接，你将看到它列在下拉组合框中（如图 22-5 所示）。如果不是这种情况，请单击“新建连接”按钮。

这将加载“选择数据源”屏幕。选择 Microsoft SQL Server，然后单击“继续”，如图 22-3 所示。

![A340876_8_En_22_Fig3_HTML.jpg](img/A340876_8_En_22_Fig3_HTML.jpg)

图 22-3. 为新连接字符串选择 SQL Server

在下一个屏幕上，为服务器选择 `(localdb)\mssqllocaldb`，然后为数据库选择 `AutoLot`，如图 22-4 所示。

![A340876_8_En_22_Fig4_HTML.jpg](img/A340876_8_En_22_Fig4_HTML.jpg)

图 22-4. 创建到 AutoLot 的连接字符串

单击“确定”后，将创建新的连接字符串，并在“选择数据连接”屏幕上选中它。确保选中保存连接字符串的复选框，并将 `App.config` 设置设置为 `AutoLotConnection`，如图 22-5 所示。

![A340876_8_En_22_Fig5_HTML.jpg](img/A340876_8_En_22_Fig5_HTML.jpg)

图 22-5. 选择用于生成模型的数据库

在单击“下一步”按钮之前，花点时间检查一下连接字符串的格式。

```
<connectionStrings>
    <add name="AutoLotConnection"
         connectionString="data source=(localdb)\mssqllocaldb;initial catalog=AutoLot;integrated security=True;
         MultipleActiveResultSets=True;App=EntityFramework"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

Data source= (localdb)\mssqllocaldb;Initial Catalog=AutoLot;Integrated Security=True;MultipleActiveResultSets=true;App=EntityFramework

```
Data source= (localdb)\mssqllocaldb;Initial Catalog=AutoLot;Integrated Security=True;MultipleActiveResultSets=true;App=EntityFramework
```

这与你第 21 章中使用的类似，只是增加了 `App=EntityFramework` 名称-值对。`App` 是应用程序名称的缩写，可在排查 SQL Server 问题时使用。

在向导的最后一步，你从数据库中选择要生成到 EDM 中的项。选择所有应用程序表，确保不要选择 `sysdiagrams`（如果它存在于你的数据库中），如图 22-6 所示。单击“完成”按钮以生成你的模型和派生的 `DbContext`。

![A340876_8_En_22_Fig6_HTML.jpg](img/A340876_8_En_22_Fig6_HTML.jpg)

图 22-6. 选择数据库项

### 这做了什么？

完成向导后，你将在项目中看到几个新类：一个对应你在向导中选择的每个表，另一个名为 `AutoLotEntities`（与你向导第一步中输入的名称相同）。默认情况下，实体类和属性的名称将与原始数据库对象名称匹配。使用表 `21-5` 中列出的数据注释，你可以根据需要（或想要）将实体名称以及属性名称更改为其他名称。在本章后面，你将使用数据注释对实体类进行一些修改。

**注意：** Fluent API 是另一种配置模型类和属性以将其映射到数据库的方法。你可以使用数据注释完成的所有操作，也可以通过 Fluent API 使用代码完成。由于篇幅和时间限制，本章重点介绍数据注释，仅简要提及 Fluent API。

打开 `Inventory` 类并检查类及其属性上的特性。在类级别，`Table` 特性指定该类映射到的数据库表。在属性级别，使用了两个特性。你看到的第一个是 `Key` 特性，它指定表的主键。另一个特性是 `StringLength`，它指定数据库字段的字符串长度。

**注意：** 还有两个 `SuppressMessage` 特性。这会指示静态分析器（如 FXCop 和新的 Roslyn 代码分析器）关闭构造函数中列出的特定规则。本章不涉及这些内容，为清晰起见，我已将它们从示例代码中删除。

```csharp
[Table("Inventory")]

public partial class Inventory

{

    public Inventory()

    {

        Orders = new HashSet<Order>();

    }

    [Key]

    public int CarId { get; set; }

    [StringLength(50)]

    public string Make { get; set; }

    [StringLength(50)]

    public string Color { get; set; }

    [StringLength(50)]

    public string PetName { get; set; }

    public virtual ICollection<Order> Orders { get; set; }

}
```

你还可以看到 `Inventory` 类具有一个 `Order` 对象的集合，并且 `Order` 类包含一个 `Car` 属性。这些是导航属性，稍后将介绍。

```csharp
public partial class Order

{

    public int OrderId { get; set; }

    public int CustId { get; set; }

    public int CarId { get; set; }

    public virtual Customer Customer { get; set; }

    public virtual Inventory Inventory { get; set; }

}
```

接下来，打开 `AutoLotEntities` 类。此类派生自 `DbContext` 类，并为你在向导中指定的每个表包含一个 `DbSet<TEntity>` 属性。它还重写 `OnModelCreating()` 以使用 `FluentAPI` 定义 `Orders` 和 `Inventory` 表之间的关系。

```csharp
public partial class AutoLotEntities : DbContext

{

    public AutoLotEntities()

        : base("name=AutoLotConnection")

    {

    }

    public virtual DbSet<CreditRisk> CreditRisks { get; set; }

    public virtual DbSet<Customer> Customers { get; set; }

    public virtual DbSet<Inventory> Inventories { get; set; }

    public virtual DbSet<Order> Orders { get; set; }

    protected override void OnModelCreating(DbModelBuilder modelBuilder)

    {

        modelBuilder.Entity<Inventory>()

            .HasMany(e => e.Orders)

            .WithRequired(e => e.Inventory)

            .WillCascadeOnDelete(false);

    }

}
```

最后，打开 `App.config` 文件。你将看到一个新的 `configSection`（名为 `entityFramework`），以及由向导生成的连接字符串。大部分内容你可以忽略，但如果更改了数据库位置，则需要将连接字符串修改为新数据库。

### 更改默认映射

`[Table("Inventory")]` 类级数据注解将类映射到数据库中的 `Inventory` 表，无论类的实际名称是什么。将文件名、类名（以及构造函数）更改为 `Car`。`[Column("PetName")]` 属性将修饰的 C# 属性映射到表中的 `PetName` 字段，允许你将 C# 属性名称更改为任何你想要的名称，例如 `CarNickName`。更新后的类如下所示：

```csharp
[Table("Inventory")]

public partial class Car

{

public Car()

{

Orders = new HashSet();

}

[StringLength(50), Column("PetName")]

public string CarNickName { get; set; }

// 为简洁起见，省略了类的其余部分

}
```

请注意，你还需要将 `Order` 类中的 `Inventory` 属性类型更改为 `Car`。你也可以更改属性名称，如下所示：

```csharp
public partial class Order

{

public virtual Car Car { get; set; }

// 为简洁起见，省略了类的其余部分

}
```

最后需要修改的是 `AutoLotEntities` 类。打开文件，将两处 `Inventory` 更改为 `Car`，并将 `DbSet<Car>` 更改为 `Cars`。更新后的代码如下所示：

```csharp
public partial class AutoLotEntities : DbContext

{

public AutoLotEntities()

: base("name=AutoLotConnection")

{

}

// 为简洁起见，省略了附加代码

public virtual DbSet Cars { get; set; }

protected override void OnModelCreating(DbModelBuilder modelBuilder)

{

modelBuilder.Entity()

.HasMany(e => e.Orders)

.WithRequired(e => e.Car

.WillCascadeOnDelete(false);

// 为简洁起见，省略了附加代码

}

}
```

### 为生成的模型类添加功能

所有设计器生成的类都已使用 `partial` 关键字声明。这在处理 EF 编程模型时特别有用，因为你可以向实体类添加额外的方法，从而更好地建模业务领域。

例如，你可以重写 `Car` 实体类的 `ToString()` 方法，以格式良好的 `string` 返回实体的状态。如果将此方法添加到生成的类中，每次重新生成模型类时，你都有丢失该自定义代码的风险。相反，在一个名为 `CarPartial.cs` 的新文件中定义以下分部类声明。新类如下所示：

```csharp
public partial class Car
{
    public override string ToString()
    {
        // 由于 PetName 列可能为空，提供默认名称 `No Name`。
        return $"{this.CarNickName ?? "No Name"} is a {this.Color} {this.Make} with ID {this.CarId}.";
    }
}
```

### 在代码中使用模型类

现在你已经有了模型类，可以编写一些与它们交互的代码，从而与数据库交互。首先，将以下 `using` 语句添加到你的 `Program` 类中：

```csharp
using AutoLotConsoleApp.EF;
using AutoLotConsoleApp.Models;
using static System.Console;
```

### 插入数据

一旦实体类和属性映射到数据库表和字段，当需要持久化 `DbSet<T>` 集合中的数据更改时，EF 将生成 SQL 来执行这些更改。添加新记录就像向 `DbSet<T>` 添加记录并调用 `SaveChanges()` 一样简单。你可以一次添加一条记录，也可以添加一系列记录。

#### 插入单条记录

要添加新记录，请创建模型类的新实例，将其添加到 `AutoLotEntities` 上下文类中相应的 `DbSet<T>` 属性，然后调用 `SaveChanges()`。向 `Program.cs` 类中添加一个名为 `AddNewRecord()` 的辅助方法，代码如下：

```csharp
private static int AddNewRecord()
{
    // 向 AutoLot 数据库的 Inventory 表添加记录。
    using (var context = new AutoLotEntities())
    {
        try
        {
            // 为测试硬编码新记录的数据。
            var car = new Car() { Make = "Yugo", Color = "Brown", CarNickName="Brownie"};
            context.Cars.Add(car);
            context.SaveChanges();
            // 成功保存后，EF 会填充数据库生成的标识字段。
            return car.CarId;
        }
        catch(Exception ex)
        {
            WriteLine(ex.InnerException?.Message);
            return 0;
        }
    }
}
```

此代码使用了 `DbSet<Car>` 类上的 `Add()` 方法。`Add()` 方法接受一个 `Car` 类型的对象，并将其添加到 `AutoLotEntities` 上下文类的 `Cars` 集合中。当一个对象被添加到 `DbSet<T>` 时，`DbChangeTracker` 会将新对象的状态标记为 `EntityState.Added`。当在 `DbContext` 上调用 `SaveChanges` 时，会为 `DbChangeTracker` 中跟踪的所有待处理更改生成 SQL 语句（本例中为 `insert` 语句）并针对数据库执行。如果有多个更改，它们将在事务中执行。如果没有发生错误，则更改将持久化到数据库，并且任何数据库生成的属性（本例中为 `CarId` 属性）都会使用数据库中的值进行更新。

要查看实际效果，请像这样更新 `Main()` 方法：

```csharp
static void Main(string[] args)
{
    WriteLine("***** Fun with ADO.NET EF *****\n");
    int carId = AddNewRecord();
    WriteLine(carId);
    ReadLine();
}
```

控制台的输出确实是新记录的 `CarId`。当添加新记录（或更新现有记录）时，EF 会代表你为数据库计算列的值执行 `SELECT` 语句，以获取该值并填充实体的属性。

#### 插入多条记录

除了每次添加一条记录外，你还可以使用 `AddRange()` 方法在一次调用中添加多条记录。此方法接受一个 `IEnumerable<T>`，并将列表中的所有项添加到 `DbSet<T>` 中。

```csharp
private static void AddNewRecords(IEnumerable<Car> carsToAdd)
{
    using (var context = new AutoLotEntities())
    {
        context.Cars.AddRange(carsToAdd);
        context.SaveChanges();
    }
}
```

即使所有记录现在都在 `DbSet<T>` 中，就像添加一条记录一样，在调用 `SaveChanges()` 之前，数据库不会发生任何更改。将 `AddRange()` 视为一种便捷方法。你可以遍历集合，为集合中的每个项调用 `Add()`，然后调用 `SaveChanges()`，这与调用 `AddRange()` 然后调用 `SaveChanges()` 的结果相同。

### 选择记录

使用 EF 从数据库中获取记录有几种方法。从数据库获取数据的最简单方法是遍历 `DbSet<Car>`。这相当于执行以下 SQL 命令：

```sql
Select * from Inventory
```

要查看实际效果，请添加一个名为 `PrintAllInventory()` 的新方法，并循环遍历 `DbContext` 的 `Cars` 属性，打印每辆车（使用重写的 `ToString()` 方法），如下所示：

```csharp
private static void PrintAllInventory()
{
    // 从 AutoLot 的 Inventory 表中选择所有项，
    // 并使用 Car 实体类的自定义 ToString() 打印数据。
    using (var context = new AutoLotEntities())
    {
        foreach (Car c in context.Cars)
        {
            WriteLine(c);
        }
    }
}
```

在幕后，EF 从数据库中检索所有 `Inventory` 记录，并使用 `DataReader` 为从数据库返回的每一行创建一个新的 `Car` 类实例。

### 使用来自 `DbSet<T>` 的 SQL 进行查询

你也可以使用内联 SQL 或存储过程从数据库中检索实体。需要注意的是，查询字段必须与正在填充的类的属性匹配。要测试这一点，请将 `PrintInventory()` 方法更新为以下内容：

```csharp
private static void PrintAllInventory()
{
    using (var context = new AutoLotEntities())
    {
        foreach (Car c in context.Cars.SqlQuery("Select CarId,Make,Color,PetName as CarNickName from Inventory where Make=@p0", "BMW"))
        {
            WriteLine(c);
        }
    }
}
```

好消息是，当在 `DbSet<T>` 上调用此方法时，它会用已跟踪的实体填充列表，这意味着任何更改或删除操作都会在调用 `SaveChanges` 时传播到数据库。坏消息是（正如你从 SQL 文本中看到的），`SqlQuery` 无法理解你之前所做的映射更改。你不仅必须使用数据库表和字段名称，而且任何字段名称的更改（例如对 `PetName` 的更改）都必须通过别名将数据库字段名称映射到模型属性名称。

### 使用 `DbContext.Database` 中的 SQL 进行查询

`DbContext` 的 `Database` 属性也有一个 `SqlQuery` 方法，可用于填充 `DbSet<T>` 实体以及不属于模型的对象（例如视图模型）。假设你有另一个类（名为 `ShortCar`），其定义如下：

```csharp
public class ShortCar
{
    public int CarId { get; set; }
    public string Make { get; set; }
    public override string ToString() => $"{this.Make} with ID {this.CarId}.";
}
```

# 使用 Entity Framework 进行数据访问

你可以使用以下代码创建并填充 `ShortCar` 对象的列表：

```csharp
foreach (ShortCar c in context.Database.SqlQuery(typeof(ShortCar),"Select CarId,Make from Inventory"))
{
    WriteLine(c);
}
```

重要的是要理解，当在 `Database` 对象上调用 `SqlQuery` 时，返回的类永远不会被跟踪，即使这些对象在你的上下文中被定义为 `DbSet<T>`。

## 使用 LINQ 进行查询

当你引入 LINQ 查询时，EF 会变得更加强大。考虑对 `PrintInventory()` 方法进行如下更新，该方法使用 LINQ 从数据库中获取记录：

```csharp
private static void PrintAllInventory()
{
    foreach (Car c in context.Cars.Where(c => c.Make == "BMW"))
    {
        WriteLine(c);
    }
}
```

LINQ 语句会被转换为类似于以下的 SQL 查询：

```sql
Select * from Inventory where Make = 'BMW';
```

鉴于你已经在第 13 章中学习了许多 LINQ 表达式，这里再举几个例子就足够了。

```csharp
private static void FunWithLinqQueries()
{
    using (var context = new AutoLotEntities())
    {
        // 获取新数据的投影。
        var colorsMakes = from item in context.Cars select new { item.Color, item.Make };
        foreach (var item in colorsMakes)
        {
            WriteLine(item);
        }
        // 仅获取 Color == "Black" 的项目
        var blackCars = from item in context.Cars where item.Color == "Black" select item;
        foreach (var item in blackCars)
        {
            WriteLine(item);
        }
    }
}
```

## 使用 `Find()` 进行搜索

`Find()` 是一个特殊的 LINQ 方法，它首先在 `DbChangeTracker` 中查找所请求的实体，如果找到，则将该实例返回给调用方法。如果未找到，EF 会执行数据库调用来创建所请求的实例。

`Find()` 仅按主键（简单或复合）进行搜索，因此在使用时必须牢记这一点。`Find()` 的一个实际示例如下：

```csharp
WriteLine(context.Cars.Find(5));
```

## EF 查询执行的时机

前面的每个方法都从数据库返回数据。理解查询何时执行非常重要。EF 的优点之一是，选择查询只有在遍历结果集合时才会执行。当对查询调用 `ToList()` 或 `ToArray()` 时，查询也会执行。这允许链式调用和构建查询，并精确控制首次数据库调用的时机。然而，使用延迟加载时，你将失去对导航属性查询时机的控制，这些属性在初始调用时并未加载。

以下面的 `FunWithLinqQueries()` 方法更新版本为例。前两行正在设置查询。直到使用 `foreach` 遍历集合时，才会进行数据库调用。

```csharp
private static void ChainingLinqQueries()
{
    using (var context = new AutoLotEntities())
    {
        // 未执行
        DbSet allData = context.Cars;
        // 未执行
        var colorsMakes = from item in allData select new { item.Color, item.Make };
        // 现在执行了
        foreach (var item in colorsMakes)
        {
            WriteLine(item);
        }
    }
}
```

## 导航属性的作用

顾名思义，导航属性允许你在其他实体中查找相关数据，而无需编写复杂的 JOIN 查询。在 SQL Server 中，导航属性由外键关系表示。为了在 EF 中处理这些外键关系，模型中的每个类都包含连接各个类的虚拟属性。例如，在 `Inventory.cs` 类中，`Orders` 属性被定义为 `virtual ICollection<Order>`。

```csharp
public virtual ICollection Orders { get; set; }
```

这告诉 EF，每个 `Inventory` 数据库记录（在示例中重命名为 `Car` 类）可以有零个或多个 `Order` 记录。

在等式的另一边，`Order` 模型与 `Inventory`（`Car`）记录具有一对一的关系。`Order` 模型通过另一个类型为 `Inventory` 的 `virtual` 属性导航回 `Inventory` 模型。

```csharp
public virtual Car Car { get; set; }
```

在 SQL Server 中，外键是连接表的属性。在此示例中，`Orders` 表有一个名为 `CarId` 的外键。在 `Orders` 模型中，这由以下属性表示：

```csharp
public int CarId { get; set; }
```

> **注意**：如果 `CarId` 外键是可空的 `int`，那么它将具有零对一的关系。

按照约定，如果 EF 找到一个名为 `<Class>Id` 的属性，那么它将被用作类型为 `<Class>` 的导航属性的外键。与类名和属性名的其他命名一样，这可以更改。例如，如果你想将属性命名为 `Foo`，你可以将类更新为：

```csharp
public partial class Order
{
    [Column("CarId")]
    public int Foo { get; set; }
    [ForeignKey(nameof(Foo))]
    // 为简洁起见，省略了类的其余部分
}
```

## 延迟加载、即时加载和显式加载

将数据从数据库加载到实体类可以通过三种不同的方式实现：延迟加载、即时加载和显式加载。延迟加载和即时加载基于上下文的设置，而第三种方式（显式加载）由开发人员控制。

### 延迟加载

延迟加载意味着 EF 加载所请求的直接对象，但会用代理替换任何导航属性。`virtual` 修饰符允许对导航属性进行代理赋值。如果在代码中请求了导航属性上的任何属性，EF 会创建一个新的数据库调用，执行它，并填充对象的详细信息。例如，如果你有以下代码，EF 将调用一个查询来获取所有 `Car`，然后为每个 `Car` 执行另一个查询来获取该车的所有 `Order`：

```csharp
using (var context = new AutoLotEntities())
{
    foreach (Car c in context.Cars)
    {
        foreach (Order o in c.Orders)
        {
            WriteLine(o.OrderId);
        }
    }
}
```

虽然只加载所需数据是一个优点，但从前面的示例可以看出，如果你不注意如何使用延迟加载，它可能会成为性能噩梦。你可以通过设置 `DbContext` 配置上的 `LazyLoadingEnabled` 属性来关闭延迟加载，如下所示：

```csharp
context.Configuration.LazyLoadingEnabled = false;
```

如果你知道需要每辆车的订单，那么你应该考虑使用即时加载，接下来将介绍。

### 即时加载

当你确定需要为一个对象加载相关记录时，针对关系型数据库编写多个查询是低效的。精明的数据库开发者会编写一个利用 SQL 连接（`JOIN`）来获取相关数据的查询。对于使用 EF 的 C# 开发者来说，**预先加载**（Eager Loading）正是实现了这一点。例如，如果你知道需要所有 `Cars` 及其相关的 `Orders`，你可以将之前的代码修改为：

```csharp
using (var context = new AutoLotEntities())
{
    foreach (Car c in context.Cars.Include(c=>c.Orders))
    {
        foreach (Order o in c.Orders)
        {
            WriteLine(o.OrderId);
        }
    }
}
```

`Include()` LINQ 方法会通知 EF 创建一个连接表的 SQL 语句，就像你自己编写 SQL 一样。针对数据库执行的最终查询现在类似于：

```
SELECT
[Project1].[CarId] AS [CarId],
[Project1].[Make] AS [Make],
[Project1].[Color] AS [Color],
[Project1].[PetName] AS [PetName],
[Project1].[C1] AS [C1],
[Project1].[OrderId] AS [OrderId],
[Project1].[CustId] AS [CustId],
[Project1].[CarId1] AS [CarId1]
FROM ( SELECT
[Extent1].[CarId] AS [CarId],
[Extent1].[Make] AS [Make],
[Extent1].[Color] AS [Color],
[Extent1].[PetName] AS [PetName],
[Extent2].[OrderId] AS [OrderId],
[Extent2].[CustId] AS [CustId],
[Extent2].[CarId] AS [CarId1],
CASE WHEN ([Extent2].[OrderId] IS NULL) THEN CAST(NULL AS int) ELSE 1 END AS [C1]
FROM  [dbo].[Inventory] AS [Extent1]
LEFT OUTER JOIN [dbo].[Orders] AS [Extent2] ON [Extent1].[CarId] = [Extent2].[CarId]
)  AS [Project1]
ORDER BY [Project1].[CarId] ASC, [Project1].[C1] ASC
```

查询的确切语法并不重要；我展示它是为了演示所有`Car`及其相关的`Order`都在一次数据库调用中被检索出来。

## 显式加载

加载记录的最终方式是通过**显式加载**。显式加载允许你在导航属性的末尾显式加载一个集合或类。要获取相关对象，你可以使用`context`的`Collection()`（用于集合）或`Reference()`（用于单个对象）方法来选择要加载的内容，然后调用`Load()`。以下代码展示了这两种方法：

```
context.Configuration.LazyLoadingEnabled = false;
foreach (Car c in context.Cars)
{
    context.Entry(c).Collection(x => x.Orders).Load();
    foreach (Order o in c.Orders)
    {
        WriteLine(o.OrderId);
    }
}
foreach (Order o in context.Orders)
{
    context.Entry(o).Reference(x => x.Car).Load();
}
```

使用哪种数据访问模型取决于你项目的需求。如果你保持**延迟加载**（Lazy Loading）启用（默认设置），那么你必须小心，避免应用程序变得过于“健谈”。如果你禁用它，则需要确保在尝试使用相关数据之前已将其加载。

## 删除数据

从数据库中删除记录可以使用`DbSet<T>`（概念上与添加记录相同），但也可以使用`EntityState`。在接下来的章节中，你将看到这两种方法的具体应用。

### 删除单条记录

删除单条记录的一种方法是定位`DbSet<T>`中的正确项，然后调用`DbSet<T>.Remove()`，并将该实例传入。调用`Remove`方法会将该条目从集合中移除，并将`EntityState`设置为`EntityState.Deleted`。即使它已从`DbSet<T>`中移除，在调用`SaveChanges()`之前，它也不会从上下文（或数据库）中移除。

此过程中的一个注意事项是，要移除的实例必须已经被跟踪（换句话说，已加载到`DbSet<T>`中）。在 MVC（本书后面会介绍）中常用的一种模式是，将要删除项的主键传递给 Delete 操作。然后使用`Find()`检索该项，使用`Remove()`从`DbSet<T>`中移除，最后使用`SaveChanges()`持久化到数据库，如下例所示：

```
private static void RemoveRecord(int carId)
{
    // Find a car to delete by primary key.
    using (var context = new AutoLotEntities())
    {
        // See if we have it.
        Car carToDelete = context.Cars.Find(carId);
        if (carToDelete != null)
        {
            context.Cars.Remove(carToDelete);
            //This code is purely demonstrative to show the entity state changed to Deleted
            if (context.Entry(carToDelete).State != EntityState.Deleted)
            {
                throw new Exception("Unable to delete the record");
            }
            context.SaveChanges();
        }
    }
}
```

> **注意**：在删除记录之前调用`Find()`需要额外一次数据库往返。首先你拉回记录，然后删除它。删除数据也可以通过更改`EntityState`来实现，这将在后面介绍。

### 删除多条记录

你也可以通过在`DbSet<T>`上使用`RemoveRange()`来一次删除多条记录。就像`Remove()`方法一样，要移除的项必须被跟踪。

`RemoveRange()`方法接受一个`IEnumerable<T>`作为参数，如下例所示：

```
private static void RemoveMultipleRecords(IEnumerable carsToRemove)
{
    using (var context = new AutoLotEntities())
    {
        //Each record must be loaded in the DbChangeTracker
        context.Cars.RemoveRange(carsToRemove);
        context.SaveChanges();
    }
}
```

但请记住，在调用`SaveChanges()`之前，数据库不会发生任何变化。

### 使用 EntityState 删除记录

删除记录的最终方式是使用`EntityState`。首先，创建一个要删除项的新实例，将主键分配给新实例，并将`EntityState`设置为`EntityState.Deleted`。这会为你将该条目添加到`DbChangeTracker`中，因此当调用`SaveChanges()`时，该记录会被删除。请注意，记录不必先从数据库中查询。以下代码演示了这一点：

```
private static void RemoveRecordUsingEntityState(int carId)
{
    using (var context = new AutoLotEntities())
    {
        Car carToDelete = new Car() { CarId = carId };
        context.Entry(carToDelete).State = EntityState.Deleted;
        try
        {
            context.SaveChanges();
        }
        catch (DbUpdateConcurrencyException ex)
        {
            WriteLine(ex);
        }
    }
}
```

你获得了性能提升（因为你没有额外调用数据库），但失去了对象在数据库中存在的验证（如果这对你的场景很重要的话）。如果`CarId`在数据库中不存在，EF 会抛出`System.Data.Entity.Infrastructure`命名空间中的`DbUpdateConcurrencyException`。`DbUpdateConcurrencyException`将在本章后面详细讨论。

> **注意**：如果具有相同主键的实例已被跟踪，此方法将失败，因为`DbChangeTracker`不能跟踪两个具有相同主键的相同实体。

## 更新记录

更新记录的模式与删除记录基本相同。定位要更改的对象，在返回的实体上设置新的属性值，然后保存更改，如下所示：
```

```
private static void UpdateRecord(int carId)
{
// Find a car to delete by primary key.
using (var context = new AutoLotEntities())
{
// Grab the car, change it, save!
Car carToUpdate = context.Cars.Find(carId);
if (carToUpdate != null)
{
WriteLine(context.Entry(carToUpdate).State);
carToUpdate.Color = "Blue";
WriteLine(context.Entry(carToUpdate).State);
context.SaveChanges();
}
}
}
```

## 处理数据库更改

在本节中，你创建了一个从现有数据库开始的 EF 解决方案。例如，当你的组织有专门的 DBA，并且你获得了一个无法控制的数据库时，这种方法非常有效。随着数据库随时间变化，你只需再次运行向导并重新创建你的`AutoLotEntities`类；模型类也会为你重建。请确保对模型类的任何添加都使用`分部类（partial classes）`完成；否则，当你重新运行向导时，你的工作将会丢失。