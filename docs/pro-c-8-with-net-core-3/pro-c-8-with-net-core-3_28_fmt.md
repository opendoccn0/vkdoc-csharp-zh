# 20. 文件 I/O 与对象序列化

在创建桌面应用程序时，能够在用户会话之间保存信息是司空见惯的需求。本章将从 .NET Core 框架的角度探讨一系列与 I/O 相关的主题。首先要做的是探索 `System.IO` 命名空间中定义的核心类型，并学习如何以编程方式修改机器的目录和文件结构。接下来的任务是探索从基于字符、基于二进制、基于字符串和基于内存的数据存储中进行读取和写入的各种方法。

在学习了如何使用核心 I/O 类型操作文件和目录之后，你将研究相关的`对象序列化`主题。你可以使用对象序列化将对象的状态持久化到（或从）任何派生自 `System.IO.Stream` 的类型中检索出来。

注意：为了确保你能运行本章中的每个示例，请以管理员权限启动 Visual Studio（只需右键单击 Visual Studio 图标并选择“以管理员身份运行”）。如果不这样做，在访问计算机文件系统时可能会遇到运行时安全异常。

## 探索 `System.IO` 命名空间

在 .NET Core 框架中，`System.IO` 命名空间是基类库中专用于基于文件（和基于内存）的输入输出（I/O）服务的区域。与任何命名空间一样，`System.IO` 定义了一组类、接口、枚举、结构和委托，其中大部分可以在 `mscorlib.dll` 中找到。除了 `mscorlib.dll` 中包含的类型之外，`System.dll` 程序集还定义了 `System.IO` 命名空间的附加成员。

`System.IO` 命名空间中的许多类型都专注于对物理目录和文件的编程式操作。此外，还有一些类型提供了对字符串缓冲区以及原始内存位置进行数据读写支持。表 20-1 概述了核心（非抽象）类，提供了 `System.IO` 功能路线图。

表 20-1. `System.IO` 命名空间的关键成员

| 非抽象 I/O 类类型 | 含义 |
| --- | --- |
| `BinaryReader` `BinaryWriter` | 这些类允许你将原始数据类型（整数、布尔值、字符串等）作为二进制值进行存储和检索。 |
| `BufferedStream` | 此类为字节流提供临时存储，你可以稍后将字节流提交到存储。 |
| `Directory` `DirectoryInfo` | 使用这些类来操作机器的目录结构。`Directory` 类型通过`静态成员`公开功能，而 `DirectoryInfo` 类型则通过有效的`对象引用`公开类似功能。 |
| `DriveInfo` | 此类提供有关给定机器使用的驱动器的详细信息。 |
| `File` `FileInfo` | 使用这些类来操作机器的文件集。`File` 类型通过`静态成员`公开功能，而 `FileInfo` 类型则通过有效的`对象引用`公开类似功能。 |
| `FileStream` | 此类提供对文件的随机访问（例如，定位功能），数据以字节流形式表示。 |
| `FileSystemWatcher` | 此类允许你监视指定目录中外部文件的修改。 |
| `MemoryStream` | 此类提供对存储在内存中（而非物理文件中）的流式数据的随机访问。 |
| `Path` | 此类以平台无关的方式对包含文件或目录路径信息的 `System.String` 类型执行操作。 |
| `StreamWriter` `StreamReader` | 使用这些类将文本信息存储到（或从）文件中检索出来。这些类型不支持随机文件访问。 |
| `StringWriter` `StringReader` | 与 `StreamReader`/`StreamWriter` 类类似，这些类也处理文本信息。但是，底层存储是字符串缓冲区，而不是物理文件。 |

除了这些具体的类类型之外，`System.IO` 还定义了许多枚举，以及一组抽象类（例如 `Stream`、`TextReader` 和 `TextWriter`），这些抽象类为所有子类定义了一个共享的多态接口。本章将介绍其中的许多类型。

## Directory(Info) 与 File(Info) 类型

`System.IO` 提供了四个类，用于操作单个文件以及与机器的目录结构进行交互。前两个类型 `Directory` 和 `File` 通过各种静态成员公开创建、删除、复制和移动操作。密切相关的 `FileInfo` 和 `DirectoryInfo` 类型则通过实例级方法公开类似的功能（因此，必须使用 `new` 关键字来分配它们）。`Directory` 和 `File` 类直接扩展自 `System.Object`，而 `DirectoryInfo` 和 `FileInfo` 则派生自抽象类型 `FileSystemInfo`。

`FileInfo` 和 `DirectoryInfo` 通常是获取文件或目录完整详细信息（例如，创建时间或读/写能力）的更好选择，因为它们的成员倾向于返回强类型对象。相比之下，`Directory` 和 `File` 类的成员倾向于返回简单的字符串值，而不是强类型对象。然而，这只是一个指导原则；在许多情况下，你可以使用 `File`/`FileInfo` 或 `Directory`/`DirectoryInfo` 完成相同的工作。

### 抽象基类 FileSystemInfo

`DirectoryInfo` 和 `FileInfo` 类型从抽象基类 `FileSystemInfo` 继承了许多行为。大多数情况下，你使用 `FileSystemInfo` 类的成员来发现给定文件或目录的常规特征（例如创建时间、各种属性等）。表 20-2 列出了一些核心属性。

表 20-2. `FileSystemInfo` 属性

| 属性 | 含义 |
| --- | --- |
| `Attributes` | 获取或设置与当前文件关联的属性，这些属性由 `FileAttributes` 枚举表示（例如，文件或目录是只读、加密、隐藏还是压缩？） |
| `CreationTime` | 获取或设置当前文件或目录的创建时间 |
| `Exists` | 确定给定的文件或目录是否存在 |
| `Extension` | 检索文件的扩展名 |
| `FullName` | 获取目录或文件的完整路径 |
| `LastAccessTime` | 获取或设置当前文件或目录的最后访问时间 |
| `LastWriteTime` | 获取或设置当前文件或目录的最后写入时间 |
| `Name` | 获取当前文件或目录的名称 |

`FileSystemInfo` 还定义了 `Delete()` 方法。派生类型实现此方法以从硬盘驱动器删除给定的文件或目录。此外，你可以在获取属性信息之前调用 `Refresh()`，以确保当前文件（或目录）的统计信息不是过时的。

### 使用 DirectoryInfo 类型

你将研究的第一个可创建的 I/O 相关类型是 `DirectoryInfo` 类。此类包含一组用于创建、移动、删除和枚举目录及子目录的成员。除了其基类（`FileSystemInfo`）提供的功能外，`DirectoryInfo` 还提供了表 20-3 中详述的关键成员。

表 20-3. `DirectoryInfo` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Create()` `CreateSubdirectory()` | 在给定路径名时创建一个目录（或一组子目录） |
| `Delete()` | 删除一个目录及其所有内容 |
| `GetDirectories()` | 返回一个 `DirectoryInfo` 对象数组，表示当前目录中的所有子目录 |
| `GetFiles()` | 检索一个 `FileInfo` 对象数组，表示给定目录中的一组文件 |
| `MoveTo()` | 将目录及其内容移动到新路径 |
| `Parent` | 检索此目录的父目录 |
| `Root` | 获取路径的根部分 |

你通过将特定的目录路径作为构造函数参数来开始使用 `DirectoryInfo` 类型。如果你想访问当前工作目录（正在执行的应用程序的目录），请使用点 (`.`) 表示法。以下是一些示例：

```csharp
// 绑定到当前工作目录。
DirectoryInfo dir1 = new DirectoryInfo(".");
// 绑定到 C:\Windows，
// 使用逐字字符串。
DirectoryInfo dir2 = new DirectoryInfo(@"C:\Windows");
```

在第二个示例中，你假设传递给构造函数的路径 (`C:\Windows`) 已存在于物理机器上。但是，如果你尝试与不存在的目录交互，则会抛出 `System.IO.DirectoryNotFoundException`。因此，如果你指定了一个尚未创建的目录，则需要先调用 `Create()` 方法，然后再继续，如下所示：

```csharp
// 绑定到一个不存在的目录，然后创建它。
DirectoryInfo dir3 = new DirectoryInfo(@"C:\MyCode\Testing");
dir3.Create();
```

前面示例中使用的路径语法是 Windows 中心的。如果你正在为不同平台开发 .NET Core 应用程序，则应使用 `Path.VolumeSeparatorChar` 和 `Path.DirectorySeparatorChar` 构造，它们将根据平台生成相应的字符。将前面的代码更新为以下内容：

```
DirectoryInfo dir3 = new DirectoryInfo(
$@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}MyCode{Path.DirectorySeparatorChar}Testing");
```

创建 `DirectoryInfo` 对象后，你可以使用从 `FileSystemInfo` 继承的任何属性来调查底层目录内容。为了实际演示这一点，创建一个名为 `DirectoryApp` 的新控制台应用程序项目，并更新你的 C# 文件以导入 `System` 和 `System.IO`。使用以下新的静态方法更新你的 `Program` 类，该方法创建一个映射到 `C:\Windows` 的新 `DirectoryInfo` 对象（如果需要，请调整你的路径），并显示一些有趣的统计信息：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 Directory(Info) 的乐趣 *****\n");
        ShowWindowsDirectoryInfo();
        Console.ReadLine();
    }
    static void ShowWindowsDirectoryInfo()
    {
        // 转储目录信息。如果你不在 Windows 上，请插入另一个目录
        DirectoryInfo dir = new DirectoryInfo($@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Windows");
        Console.WriteLine("***** 目录信息 *****");
        Console.WriteLine("完整名称: {0}", dir.FullName);
        Console.WriteLine("名称: {0}", dir.Name);
        Console.WriteLine("父目录: {0}", dir.Parent);
        Console.WriteLine("创建时间: {0}", dir.CreationTime);
        Console.WriteLine("属性: {0}", dir.Attributes);
        Console.WriteLine("根目录: {0}", dir.Root);
        Console.WriteLine("**************************\n");
    }
}
```

虽然你的输出可能不同，但你应该会看到类似于以下内容：

```
***** 使用 Directory(Info) 的乐趣 *****
***** 目录信息 *****
完整名称: C:\Windows
名称: Windows
父目录:
创建时间: 3/19/2019 00:37:22
属性: Directory
根目录: C:\
**************************
```

### 使用 `DirectoryInfo` 类型枚举文件

除了获取现有目录的基本信息外，你还可以扩展当前示例，使用 `DirectoryInfo` 类型的某些方法。首先，你可以利用 `GetFiles()` 方法获取位于 `C:\Windows\Web\Wallpaper` 目录中所有 `*.jpg` 文件的信息。

**注意**

如果你不在 Windows 机器上，请修改此代码以读取你机器上某个目录中的文件。记得使用 `Path.VolumeSeparatorChar` 和 `Path.DirectorySeparatorChar` 值，以使你的代码具有跨平台兼容性。

`GetFiles()` 方法返回一个 `FileInfo` 对象数组，每个对象都公开了特定文件的详细信息（你将在本章后面了解 `FileInfo` 类型的全部细节）。假设你有以下 `Program` 类的静态方法，并从 `Main()` 中调用它：

```
static void DisplayImageFiles()
{
    DirectoryInfo dir = new DirectoryInfo(@"C:\Windows\Web\Wallpaper");
    // 获取所有扩展名为 *.jpg 的文件。
    FileInfo[] imageFiles = dir.GetFiles("*.jpg", SearchOption.AllDirectories);
    // 找到了多少个？
    Console.WriteLine("找到 {0} 个 *.jpg 文件\n", imageFiles.Length);
    // 现在打印每个文件的信息。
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

请注意，在调用 `GetFiles()` 时指定了一个搜索选项；这样做是为了在根目录的所有子目录中进行查找。运行应用程序后，你将看到所有匹配搜索模式的文件列表。

### 使用 `DirectoryInfo` 类型创建子目录

你可以使用 `DirectoryInfo.CreateSubdirectory()` 方法以编程方式扩展目录结构。此方法可以在单次函数调用中创建单个子目录，以及多个嵌套的子目录。以下方法演示了如何操作，它使用一些自定义子目录扩展了应用程序执行目录（用 `"."` 表示）的目录结构：

```
static void ModifyAppDirectory()
{
    DirectoryInfo dir = new DirectoryInfo(".");
    // 在应用程序目录下创建 \MyFolder。
    dir.CreateSubdirectory("MyFolder");
    // 在应用程序目录下创建 \MyFolder2\Data。
    dir.CreateSubdirectory($@"MyFolder2{Path.DirectorySeparatorChar}Data");
}
```

你不需要捕获 `CreateSubdirectory()` 方法的返回值，但应该知道，成功执行后会返回一个代表新创建项的 `DirectoryInfo` 对象。考虑对上述方法进行如下更新：

```
static void ModifyAppDirectory()
{
    DirectoryInfo dir = new DirectoryInfo(".");
    // 在初始目录下创建 \MyFolder。
    dir.CreateSubdirectory("MyFolder");
    // 捕获返回的 DirectoryInfo 对象。
    DirectoryInfo myDataFolder = dir.CreateSubdirectory($@"MyFolder2{Path.DirectorySeparatorChar}Data");
    // 打印路径到 ..\MyFolder2\Data。
    Console.WriteLine("新文件夹是: {0}", myDataFolder);
}
```

如果你在 `Main()` 中调用此方法，并使用 Windows 资源管理器检查你的 Windows 目录，你将看到新的子目录已存在并被记录。

## 使用 `Directory` 类型

你已经看到了 `DirectoryInfo` 类型的实际应用；现在准备学习 `Directory` 类型。在很大程度上，`Directory` 的静态成员模仿了 `DirectoryInfo` 定义的实例级成员所提供的功能。但请记住，`Directory` 的成员通常返回字符串数据，而不是强类型的 `FileInfo`/`DirectoryInfo` 对象。

现在让我们看看 `Directory` 类型的一些功能。这个最后的辅助函数显示映射到当前计算机的所有驱动器的名称（使用 `Directory.GetLogicalDrives()` 方法），并使用静态的 `Directory.Delete()` 方法删除之前创建的 `\MyFolder` 和 `\MyFolder2\Data` 子目录。

```csharp
static void FunWithDirectoryType()
{
    // 列出当前计算机上的所有驱动器。
    string[] drives = Directory.GetLogicalDrives();
    Console.WriteLine("以下是你的驱动器:");
    foreach (string s in drives)
    {
        Console.WriteLine("--> {0} ", s);
    }
    // 删除已创建的内容。
    Console.WriteLine("按回车键删除目录");
    Console.ReadLine();
    try
    {
        Directory.Delete("MyFolder");
        // 第二个参数指定是否要销毁任何子目录。
        Directory.Delete("MyFolder2", true);
    }
    catch (IOException e)
    {
        Console.WriteLine(e.Message);
    }
}
```

### 使用 `DriveInfo` 类类型

`System.IO` 命名空间提供了一个名为 `DriveInfo` 的类。与 `Directory.GetLogicalDrives()` 类似，静态的 `DriveInfo.GetDrives()` 方法允许你发现机器驱动器的名称。然而，与 `Directory.GetLogicalDrives()` 不同的是，`DriveInfo` 提供了许多其他详细信息（例如，驱动器类型、可用空间和卷标）。考虑以下定义在名为 `DriveInfoApp` 的新控制台应用程序项目中的 `Program` 类（不要忘记导入 `System.IO`）：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 DriveInfo 的乐趣 *****\n");
        // 获取所有驱动器的信息。
        DriveInfo[] myDrives = DriveInfo.GetDrives();
        // 现在打印驱动器统计信息。
        foreach (DriveInfo d in myDrives)
        {
            Console.WriteLine("名称: {0}", d.Name);
            Console.WriteLine("类型: {0}", d.DriveType);
            // 检查驱动器是否已挂载。
            if (d.IsReady)
            {
                Console.WriteLine("可用空间: {0}", d.TotalFreeSpace);
                Console.WriteLine("格式: {0}", d.DriveFormat);
                Console.WriteLine("标签: {0}", d.VolumeLabel);
            }
            Console.WriteLine();
        }
        Console.ReadLine();
    }
}
```

以下是可能的输出：

```
***** 使用 DriveInfo 的乐趣 *****
名称: C:\
类型: Fixed
可用空间: 284131119104
格式: NTFS
标签: OS
名称: M:\
类型: Network
可用空间: 4711871942656
格式: NTFS
标签: DigitalMedia
```

至此，你已经研究了 `Directory`、`DirectoryInfo` 和 `DriveInfo` 类的一些核心行为。接下来，你将学习如何创建、打开、关闭和删除填充给定目录的文件。

### 使用 `FileInfo` 类

如之前的 `DirectoryApp` 示例所示，`FileInfo` 类允许你获取硬盘上现有文件的详细信息（例如，创建时间、大小和文件属性），并有助于创建、复制、移动和销毁文件。除了继承自 `FileSystemInfo` 的功能集之外，你还可以找到一些 `FileInfo` 类独有的核心成员，这些成员在表 20-4 中进行了描述。

**表 20-4.** `FileInfo` 核心成员

| 成员 | 含义 |
| --- | --- |
| `AppendText()` | 创建一个 `StreamWriter` 对象（稍后描述），用于将文本追加到文件 |
| `CopyTo()` | 将现有文件复制到新文件 |
| `Create()` | 创建一个新文件并返回一个 `FileStream` 对象（稍后描述），用于与新创建的文件进行交互 |
| `CreateText()` | 创建一个 `StreamWriter` 对象，用于写入新的文本文件 |
| `Delete()` | 删除 `FileInfo` 实例所绑定的文件 |
| `Directory` | 获取父目录的实例 |
| `DirectoryName` | 获取父目录的完整路径 |
| `Length` | 获取当前文件的大小 |
| `MoveTo()` | 将指定文件移动到新位置，并提供指定新文件名的选项 |
| `Name` | 获取文件的名称 |
| `Open()` | 以各种读/写和共享权限打开文件 |
| `OpenRead()` | 创建一个只读的 `FileStream` 对象 |
| `OpenText()` | 创建一个 `StreamReader` 对象（稍后描述），用于从现有文本文件中读取 |
| `OpenWrite()` | 创建一个只写的 `FileStream` 对象 |

请注意，`FileInfo` 类的大多数方法都会返回一个特定的、以 I/O 为中心的对象（例如，`FileStream` 和 `StreamWriter`），这些对象允许你开始以各种格式向关联文件写入数据或从中读取数据。稍后你将了解这些类型；但是，在查看工作示例之前，你会发现先研究使用 `FileInfo` 类类型获取文件句柄的各种方法会很有帮助。

#### `FileInfo.Create()` 方法

创建文件句柄的一种方法是使用 `FileInfo.Create()` 方法，如下所示：

```csharp
static void Main(string[] args)
{
    var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
    // 在 C 盘上创建一个新文件。
    FileInfo f = new FileInfo(fileName);
    FileStream fs = f.Create();
    // 使用 FileStream 对象...
    // 关闭文件流。
    fs.Close();
}
```

> **注意：** 这些示例需要以管理员身份运行 Visual Studio（或 Visual Studio Code）。

请注意，`FileInfo.Create()` 方法返回一个 `FileStream` 对象，该对象公开了对底层文件的同步和异步写入/读取操作（稍后将详细介绍）。请注意，`FileInfo.Create()` 返回的 `FileStream` 对象授予所有用户完全的读/写访问权限。

另外请注意，在使用完当前的 `FileStream` 对象后，必须确保关闭句柄以释放底层非托管流资源。鉴于 `FileStream` 实现了 `IDisposable`，你可以使用 C# 的 `using` 作用域让编译器生成清理逻辑（详见第 8 章），如下所示：

```markdown
## `FileInfo.Open()` 方法

你可以使用 `FileInfo.Open()` 方法打开现有文件，也可以创建新文件，其精度远高于 `FileInfo.Create()`。这是因为 `Open()` 通常需要多个参数来精确限定如何迭代你想要操作的文件。一旦 `Open()` 调用完成，你将返回一个 `FileStream` 对象。请考虑以下逻辑：

```csharp
static void Main(string[] args)
{
    var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
    ...
    // 通过 FileInfo.Open() 创建一个新文件。
    FileInfo f2 = new FileInfo(fileName);
    using(FileStream fs2 = f2.Open(FileMode.OpenOrCreate,
        FileAccess.ReadWrite, FileShare.None))
    {
        // 使用 FileStream 对象...
    }
    f2.Delete();
}
```

这个重载的 `Open()` 方法版本需要三个参数。`Open()` 方法的第一个参数指定了 I/O 请求的一般类型（例如，创建新文件、打开现有文件、追加到文件），你可以使用 `FileMode` 枚举来指定（详见 表 20-5），如下所示：

**表 20-5.** `FileMode` 枚举的成员

| 成员 | 含义 |
| --- | --- |
| `CreateNew` | 通知操作系统创建一个新文件。如果文件已存在，则抛出 `IOException`。 |
| `Create` | 通知操作系统创建一个新文件。如果文件已存在，则会被覆盖。 |
| `Open` | 打开一个现有文件。如果文件不存在，则抛出 `FileNotFoundException`。 |
| `OpenOrCreate` | 如果文件存在则打开；否则，创建一个新文件。 |
| `Truncate` | 打开一个现有文件并将文件大小截断为 0 字节。 |
| `Append` | 打开一个文件，移动到文件末尾，并开始写入操作（此标志只能与只写流一起使用）。如果文件不存在，则创建一个新文件。 |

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

`Open()` 方法的第二个参数是 `FileAccess` 枚举的一个值，用于确定底层流的读/写行为，如下所示：

```csharp
public enum FileAccess
{
    Read,
    Write,
    ReadWrite
}
```

最后，`Open()` 方法的第三个参数 `FileShare` 指定了如何在其他文件处理程序之间共享文件。以下是核心名称：

```csharp
public enum FileShare
{
    None,
    Read,
    Write,
    ReadWrite,
    Delete,
    Inheritable
}
```

## `FileInfo.OpenRead()` 和 `FileInfo.OpenWrite()` 方法

`FileInfo.Open()` 方法允许你以灵活的方式获取文件句柄，但 `FileInfo` 类也提供了名为 `OpenRead()` 和 `OpenWrite()` 的成员。正如你所想，这些方法返回一个配置好的只读或只写 `FileStream` 对象，无需提供各种枚举值。与 `FileInfo.Create()` 和 `FileInfo.Open()` 一样，`OpenRead()` 和 `OpenWrite()` 返回一个 `FileStream` 对象。

请注意，`OpenRead()` 方法要求文件已存在。以下代码创建文件，然后关闭 `FileStream`，以便 `OpenRead` 方法可以使用它：

```csharp
f3.Create().Close();
```

以下是完整的示例：

```csharp
static void Main(string[] args)
{
    var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
    ...
    // 获取具有只读权限的 FileStream 对象。
    FileInfo f3 = new FileInfo(fileName);
    //使用 OpenRead 之前文件必须存在
    f3.Create().Close();
    using(FileStream readOnlyStream = f3.OpenRead())
    {
        // 使用 FileStream 对象...
    }
    f3.Delete();

    // 现在获取具有只写权限的 FileStream 对象。
    FileInfo f4 = new FileInfo(fileName);
    using(FileStream writeOnlyStream = f4.OpenWrite())
    {
        // 使用 FileStream 对象...
    }
    f4.Delete();
}
```

### `FileInfo.OpenText()` 方法

`FileInfo` 类型中另一个与打开相关的成员是 `OpenText()`。与 `Create()`、`Open()`、`OpenRead()` 或 `OpenWrite()` 不同，`OpenText()` 方法返回的是 `StreamReader` 类型的实例，而不是 `FileStream` 类型。假设你在 `C:` 驱动器上有一个名为 `boot.ini` 的文件，以下代码片段可以让你访问其内容：

```csharp
static void Main(string[] args)
{
    var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
    ...
    // 获取一个 StreamReader 对象。
    // 如果不是在 Windows 机器上，请相应更改文件名
    FileInfo f5 = new FileInfo(fileName);
    // 使用 OpenRead 之前文件必须存在
    f5.Create().Close();
    using(StreamReader sreader = f5.OpenText())
    {
        // 使用 StreamReader 对象...
    }
    f5.Delete();
}
```

稍后你将看到，`StreamReader` 类型提供了一种从底层文件读取字符数据的方法。

### `FileInfo.CreateText()` 和 `FileInfo.AppendText()` 方法

目前感兴趣的另外两个 `FileInfo` 方法是 `CreateText()` 和 `AppendText()`。两者都返回一个 `StreamWriter` 对象，如下所示：

```csharp
static void Main(string[] args)
{
    var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
    ...
    // 为文件 I/O 定义 using 作用域
    FileInfo f = new FileInfo(fileName);
    using (FileStream fs = f.Create())
    {
        // 使用 FileStream 对象...
    }
    f.Delete();
}
```

> **注意：** 本章中的几乎所有示例都包含 `using` 语句。我本可以使用新的 `using` 声明语法，但在本次重写中选择不使用，以使示例专注于我们正在研究的 `System.IO` 组件。
```

```
static void Main(string[] args)
{
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
...
FileInfo f6 = new FileInfo(fileName);
using(StreamWriter swriter = f6.CreateText())
{
// 使用 StreamWriter 对象...
}
f6.Delete();
FileInfo f7 = new FileInfo(fileName);
using(StreamWriter swriterAppend = f7.AppendText())
{
// 使用 StreamWriter 对象...
}
f7.Delete();
}
```

你可能已经猜到，`StreamWriter` 类型提供了一种向底层文件写入字符数据的方法。

### 使用 `File` 类型

`File` 类型使用多个静态成员提供与 `FileInfo` 类型几乎相同的功能。与 `FileInfo` 一样，`File` 提供了 `AppendText()`、`Create()`、`CreateText()`、`Open()`、`OpenRead()`、`OpenWrite()` 和 `OpenText()` 方法。在许多情况下，你可以互换使用 `File` 和 `FileInfo` 类型。请注意，`OpenText()` 和 `OpenRead()` 要求文件已经存在。为了演示这一点，你可以通过使用 `File` 类型来简化之前的每个 `FileStream` 示例，如下所示：

```
static void Main(string[] args)
{
var fileName = $@"C{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}Test.dat";
...
// 使用 File 而不是 FileInfo
using (FileStream fs8 = File.Create(fileName))
{
// 使用 FileStream 对象...
}
File.Delete(fileName);
// 通过 FileInfo.Open() 创建一个新文件。
using(FileStream fs9 =  File.Open(fileName,
FileMode.OpenOrCreate, FileAccess.ReadWrite,
FileShare.None))
{
// 使用 FileStream 对象...
}
// 获取一个具有只读权限的 FileStream 对象。
using(FileStream readOnlyStream = File.OpenRead(fileName))
{}
File.Delete(fileName);
// 获取一个具有只写权限的 FileStream 对象。
using(FileStream writeOnlyStream = File.OpenWrite(fileName))
{}
// 获取一个 StreamReader 对象。
using(StreamReader sreader = File.OpenText(fileName))
{}
File.Delete(fileName);
// 获取一些 StreamWriter 对象。
using(StreamWriter swriter = File.CreateText(fileName))
{}
File.Delete(fileName);
using(StreamWriter swriterAppend =
File.AppendText(fileName))
{}
File.Delete(fileName);
}
```

#### 其他与文件相关的成员

`File` 类型还支持一些成员，如表 20-6 所示，这些成员可以大大简化文本数据的读写过程。

**表 20-6.** `File` 类型的方法

| 方法 | 含义 |
| --- | --- |
| `ReadAllBytes()` | 打开指定文件，将二进制数据作为字节数组返回，然后关闭文件 |
| `ReadAllLines()` | 打开指定文件，将字符数据作为字符串数组返回，然后关闭文件 |
| `ReadAllText()` | 打开指定文件，将字符数据作为 `System.String` 返回，然后关闭文件 |
| `WriteAllBytes()` | 打开指定文件，写入字节数组，然后关闭文件 |
| `WriteAllLines()` | 打开指定文件，写入字符串数组，然后关闭文件 |
| `WriteAllText()` | 打开指定文件，从指定字符串写入字符数据，然后关闭文件 |

你可以使用 `File` 类型的这些方法，仅用几行代码就能读写批量数据。更棒的是，这些成员中的每一个都会自动关闭底层文件句柄。例如，以下控制台程序（名为 `SimpleFileIO`）以最少的麻烦将字符串数据持久化到 `C:` 驱动器上的一个新文件中（并将其读入内存）（此示例假设你已经导入了 `System.IO`）：

```
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** Simple I/O with the File Type *****\n");
string[] myTasks = {
"Fix bathroom sink", "Call Dave",
"Call Mom and Dad", "Play Xbox One"};
// 将所有数据写入 C 盘的文件中。
File.WriteAllLines(@"tasks.txt", myTasks);
// 读回所有数据并打印出来。
foreach (string task in File.ReadAllLines(@"tasks.txt"))
{
Console.WriteLine("TODO: {0}", task);
}
Console.ReadLine();
File.Delete("tasks.txt");
}
}
```

这里的经验是，当你想要快速获取文件句柄时，`File` 类型可以为你节省一些按键操作。然而，先创建一个 `FileInfo` 对象的一个好处是，你可以使用抽象基类 `FileSystemInfo` 的成员来调查该文件。

## 抽象流类

至此，你已经看到了多种获取 `FileStream`、`StreamReader` 和 `StreamWriter` 对象的方法，但尚未使用这些类型从文件读取数据或向文件写入数据。要理解如何操作，你需要熟悉*流*的概念。在 I/O 操作领域，*流*代表在源和目标之间流动的数据块。流提供了一种与*字节序列*交互的通用方式，无论存储或显示这些字节的设备（例如文件、网络连接或打印机）是什么类型。

抽象类 `System.IO.Stream` 定义了多个成员，这些成员支持与存储介质（例如底层文件或内存位置）进行同步和异步交互。

**注意**

流的概念并不仅限于文件 I/O。事实上，.NET Core 库提供了对网络、内存位置以及其他以流为中心的抽象概念的流式访问。

再次强调，`Stream` 的后代将数据表示为原始的字节流；因此，直接处理原始流可能相当晦涩。某些 `Stream` 派生类型支持*查找*，这指的是获取和调整流中当前位置的过程。表 20-7 通过描述 `Stream` 类的核心成员，帮助你理解其提供的功能。

**表 20-7. 抽象 `Stream` 成员**

| 成员 | 含义 |
| --- | --- |
| `CanRead` `CanWrite` `CanSeek` | 确定当前流是否支持读取、查找和/或写入。 |
| `Close()` | 关闭当前流并释放与当前流关联的所有资源（例如套接字和文件句柄）。在内部，此方法是 `Dispose()` 方法的别名；因此，*关闭流*在功能上等同于*释放流*。 |
| `Flush()` | 使用缓冲区的当前状态更新底层数据源或存储库，然后清除缓冲区。如果流未实现缓冲区，则此方法不执行任何操作。 |
| `Length` | 返回流的长度（以字节为单位）。 |
| `Position` | 确定当前流中的位置。 |
| `Read()` `ReadByte()` `ReadAsync()` | 从当前流中读取一个字节序列（或单个字节），并将流中的当前位置向前移动读取的字节数。 |
| `Seek()` | 设置当前流中的位置。 |
| `SetLength()` | 设置当前流的长度。 |
| `Write()` `WriteByte()` `WriteAsync()` | 向当前流写入一个字节序列（或单个字节），并将此流中的当前位置向前移动写入的字节数。 |

### 使用 FileStream
```

`FileStream` 类以适合基于文件的流的方式，为抽象 `Stream` 成员提供了实现。它是一个相当原始的流；只能读取或写入单个字节或字节数组。但是，你通常不需要直接与 `FileStream` 类型的成员交互。相反，你可能会使用各种`流包装器`，它们使得处理文本数据或 .NET Core 类型更加容易。尽管如此，尝试 `FileStream` 类型的同步读/写功能对你来说会很有帮助。

假设你有一个名为 `FileStreamApp` 的新控制台应用程序项目（并确保在你的初始 C# 代码文件中导入了 `System.IO` 和 `System.Text`）。你的目标是将一条简单的文本消息写入一个名为 `myMessage.dat` 的新文件。但是，鉴于 `FileStream` 只能操作原始字节，你需要将 `System.String` 类型编码为相应的字节数组。幸运的是，`System.Text` 命名空间定义了一个名为 `Encoding` 的类型，它提供了将字符串编码（或解码）为字节数组的成员。

编码后，使用 `FileStream.Write()` 方法将字节数组持久化到文件中。要将字节读回内存，你必须重置流的内部位置（使用 `Position` 属性）并调用 `ReadByte()` 方法。最后，你将原始字节数组和解码后的字符串显示到控制台。以下是完整的 `Main()` 方法：

```
// 不要忘记导入 System.Text 和 System.IO 命名空间。
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 FileStream 的乐趣 *****\n");
    // 获取一个 FileStream 对象。
    using(FileStream fStream = File.Open("myMessage.dat",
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
        Console.Write("你的消息作为字节数组: ");
        byte[] bytesFromFile = new byte[msgAsByteArray.Length];
        for (int i = 0; i < msgAsByteArray.Length; i++)
        {
            bytesFromFile[i] = (byte)fStream.ReadByte();
            Console.Write(bytesFromFile[i]);
        }
        // 显示解码后的消息。
        Console.Write("\n 解码后的消息: ");
        Console.WriteLine(Encoding.Default.GetString(bytesFromFile));
    }
    Console.ReadLine();
    File.Delete("myMessage.dat");
}
```

这个示例向文件中填充了数据，但也凸显了直接使用 `FileStream` 类型的主要缺点：它要求操作原始字节。其他 `Stream` 派生类型也以类似方式操作。例如，如果你想向内存区域写入一个字节序列，可以分配一个 `MemoryStream`。

如前所述，`System.IO` 命名空间提供了多个`读取器`和`写入器`类型，它们封装了使用 `Stream` 派生类型的细节。

## 使用 StreamWriter 和 StreamReader

当你需要读取或写入基于字符的数据（例如字符串）时，`StreamWriter` 和 `StreamReader` 类非常有用。这两种类型默认都使用 Unicode 字符；不过，你可以通过提供一个正确配置的 `System.Text.Encoding` 对象引用来更改这一点。为简单起见，我们假设默认的 Unicode 编码就足够了。

`StreamReader` 派生自一个名为 `TextReader` 的抽象类型，相关的 `StringReader` 类型也是如此（本章稍后讨论）。`TextReader` 基类为这些派生类提供了一组有限的功能；具体来说，它提供了读取和预览字符流的能力。

`StreamWriter` 类型（以及你将在本章稍后研究的 `StringWriter`）派生自一个名为 `TextWriter` 的抽象基类。该类定义了允许派生类型将文本数据写入给定字符流的成员。

为了帮助你理解 `StreamWriter` 和 `StringWriter` 类的核心写入功能，表 20-8 描述了抽象 `TextWriter` 基类的核心成员。

**表 20-8.** `TextWriter` 的核心成员

| 成员 | 含义 |
| --- | --- |
| `Close()` | 此方法关闭写入器并释放所有关联资源。在此过程中，缓冲区会被自动刷新（同样，此成员在功能上等同于调用 `Dispose()` 方法）。 |
| `Flush()` | 此方法清除当前写入器的所有缓冲区，并导致所有缓冲数据被写入底层设备；但是，它不会关闭写入器。 |
| `NewLine` | 此属性指示派生写入器类的换行常量。Windows 操作系统的默认行终止符是回车符，后跟换行符（`\r\n`）。 |
| `Write()` `WriteAsync()` | 这个重载方法将数据写入文本流，不带换行常量。 |
| `WriteLine()` `WriteLineAsync()` | 这个重载方法将数据写入文本流，并带有一个换行常量。 |

**注意**

`TextWriter` 类的最后两个成员可能看起来很熟悉。如果你还记得，`System.Console` 类型具有 `Write()` 和 `WriteLine()` 成员，用于将文本数据推送到标准输出设备。实际上，`Console.In` 属性包装了一个 `TextReader`，而 `Console.Out` 属性包装了一个 `TextWriter`。

派生的 `StreamWriter` 类为 `Write()`、`Close()` 和 `Flush()` 方法提供了适当的实现，并定义了额外的 `AutoFlush` 属性。当设置为 `true` 时，此属性强制 `StreamWriter` 在每次执行写入操作时刷新所有数据。请注意，如果将 `AutoFlush` 设置为 `false`，并且在使用 `StreamWriter` 完成写入时始终调用 `Close()`，则可以获得更好的性能。

### 写入文本文件

要查看 `StreamWriter` 类型的实际应用，请创建一个名为 `StreamWriterReaderApp` 的新控制台应用程序项目，并导入 `System.IO` 和 `System.Text`。下面的 `Main()` 方法使用 `File.CreateText()` 方法在当前执行文件夹中创建一个名为 `reminders.txt` 的新文件。使用获取的 `StreamWriter` 对象，你可以向新文件添加一些文本数据。

# C# 文件操作：StreamWriter 和 StreamReader

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 StreamWriter / StreamReader 的乐趣 *****\n");

    // 获取一个 StreamWriter 并写入字符串数据。
    using(StreamWriter writer = File.CreateText("reminders.txt"))
    {
        writer.WriteLine("别忘了今年的母亲节...");
        writer.WriteLine("别忘了今年的父亲节...");
        writer.WriteLine("别忘了这些数字：");
        for(int i = 0; i < 10; i++)
        {
            writer.Write(i + " ");
        }

        // 插入一个新行。
        writer.Write(writer.NewLine);
    }

    Console.WriteLine("已创建文件并写入了一些想法...");
    Console.ReadLine();

    //File.Delete("reminders.txt");
}
```

运行此程序后，你可以检查这个新文件的内容。你会在当前应用程序的 `bin\Debug\netcoreapp3.1` 文件夹下找到此文件，因为你在调用 `CreateText()` 时没有指定绝对路径。

## 从文本文件读取

接下来，你将学习如何使用相应的 `StreamReader` 类型以编程方式从文件读取数据。回想一下，该类派生自抽象类 `TextReader`，它提供了表 20-9 中描述的功能。

**表 20-9.** `TextReader` 核心成员

| 成员 | 含义 |
| --- | --- |
| `Peek()` | 返回下一个可用字符（表示为整数），而不实际更改读取器的位置。值为 `-1` 表示你已到达流的末尾。 |
| `Read()` `ReadAsync()` | 从输入流读取数据。 |
| `ReadBlock()` `ReadBlockAsync()` | 从当前流中读取指定的最大字符数，并将数据写入缓冲区，从指定的索引开始。 |
| `ReadLine()` `ReadLineAsync()` | 从当前流中读取一行字符，并将数据作为字符串返回（`null` 字符串表示文件结束符）。 |
| `ReadToEnd()` `ReadToEndAsync()` | 从当前位置读取到流末尾的所有字符，并将它们作为单个字符串返回。 |

如果你现在扩展当前示例应用程序以使用 `StreamReader`，你可以从 `reminders.txt` 文件中读取文本数据，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 StreamWriter / StreamReader 的乐趣 *****\n");
    ...

    // 现在从文件读取数据。
    Console.WriteLine("以下是你的想法：\n");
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

运行程序后，你将看到 `reminders.txt` 中的字符数据显示在控制台上。

## 直接创建 `StreamWriter`/`StreamReader` 类型

使用 `System.IO` 中的类型时，一个令人困惑的方面是，你通常可以使用不同的方法获得相同的结果。例如，你已经看到可以使用 `File` 或 `FileInfo` 类型的 `CreateText()` 方法来获取 `StreamWriter`。碰巧，你还可以通过另一种方式使用 `StreamWriter` 和 `StreamReader`：直接创建它们。例如，你可以按如下方式改造当前应用程序：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 StreamWriter / StreamReader 的乐趣 *****\n");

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

尽管看到这么多看似相同的文件 I/O 方法可能会有点令人困惑，但请记住，最终结果是更大的灵活性。无论如何，既然你已经了解了如何使用 `StreamWriter` 和 `StreamReader` 类型在给定文件中移动字符数据，那么你现在可以准备研究 `StringWriter` 和 `StringReader` 类的作用了。

## 使用 StringWriter 和 StringReader

你可以使用 `StringWriter` 和 `StringReader` 类型将文本信息视为内存中的字符流。当你希望将基于字符的信息追加到底层缓冲区时，这会非常有用。以下控制台应用程序项目（名为 `StringReaderWriterApp`）通过将一段字符串数据写入 `StringWriter` 对象（而非本地硬盘上的文件）来演示这一点（别忘了导入 `System.IO` 和 `System.Text`）：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 玩转 StringWriter / StringReader *****\n");
    // 创建一个 StringWriter 并将字符数据发送到内存中。
    using(StringWriter strWriter = new StringWriter())
    {
        strWriter.WriteLine("别忘了今年的母亲节...");
        // 获取内容副本（以字符串形式存储）并输出到控制台。
        Console.WriteLine("StringWriter 的内容：\n{0}", strWriter);
    }
    Console.ReadLine();
}
```

`StringWriter` 和 `StreamWriter` 都派生自同一个基类（`TextWriter`），因此写入逻辑或多或少是相同的。然而，鉴于 `StringWriter` 的特性，你还应该知道该类允许你使用以下 `GetStringBuilder()` 方法来提取一个 `System.Text.StringBuilder` 对象：

```csharp
using (StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("别忘了今年的母亲节...");
    Console.WriteLine("StringWriter 的内容：\n{0}", strWriter);
    // 获取内部的 StringBuilder。
    StringBuilder sb = strWriter.GetStringBuilder();
    sb.Insert(0, "嘿！！ ");
    Console.WriteLine("-> {0}", sb.ToString());
    sb.Remove(0, "嘿！！ ".Length);
    Console.WriteLine("-> {0}", sb.ToString());
}
```

当你想要从字符数据流中读取数据时，可以使用相应的 `StringReader` 类型，该类型（正如你所料）与相关的 `StreamReader` 类功能相同。实际上，`StringReader` 类所做的仅仅是重写继承的成员，以便从字符数据块（而非文件）中读取数据，如下所示：

```
using (StringWriter strWriter = new StringWriter())
{
    strWriter.WriteLine("别忘了今年的母亲节...");
    Console.WriteLine("StringWriter 的内容：\n{0}", strWriter);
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

## 使用 BinaryWriter 和 BinaryReader

本节中你将学习的最后一组写入器/读取器是 `BinaryReader` 和 `BinaryWriter`。两者都直接派生自 `System.Object`。这些类型允许你以紧凑的二进制格式将离散的数据类型读写到底层流中。`BinaryWriter` 类定义了一个高度重载的 `Write()` 方法，用于将数据类型放入底层流中。除了 `Write()` 成员之外，`BinaryWriter` 还提供了其他成员，允许你获取或设置 `Stream` 派生类型；它还支持对数据的随机访问（见表 20-10）。

`表 20-10.` `BinaryWriter` 核心成员

| 成员 | 含义 |
| --- | --- |
| `BaseStream` | 此只读属性提供对与 `BinaryWriter` 对象一起使用的底层流的访问。 |
| `Close()` | 此方法关闭二进制流。 |
| `Flush()` | 此方法刷新二进制流。 |
| `Seek()` | 此方法设置当前流中的位置。 |
| `Write()` | 此方法将值写入当前流。 |

`BinaryReader` 类通过表 20-11 中描述的成员补充了 `BinaryWriter` 提供的功能。

`表 20-11.` `BinaryReader` 核心成员

| 成员 | 含义 |
| --- | --- |
| `BaseStream` | 此只读属性提供对与 `BinaryReader` 对象一起使用的底层流的访问。 |
| `Close()` | 此方法关闭二进制读取器。 |
| `PeekChar()` | 此方法返回下一个可用字符，但不推进流中的位置。 |
| `Read()` | 此方法读取一组给定的字节或字符，并将它们存储到传入的数组中。 |
| `ReadXXXX()` | `BinaryReader` 类定义了多种读取方法，用于从流中获取下一个类型（例如 `ReadBoolean()`、`ReadByte()` 和 `ReadInt32()`）。 |

以下示例（一个名为 `BinaryWriterReader` 的控制台应用程序项目，包含 `using System.IO`）将多种数据类型写入一个新的 `*.dat` 文件：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 玩转 Binary Writer / Reader *****\n");
    // 为文件打开一个二进制写入器。
    FileInfo f = new FileInfo("BinFile.dat");
    using(BinaryWriter bw = new BinaryWriter(f.OpenWrite()))
    {
        // 打印出 BaseStream 的类型。
        // （本例中为 System.IO.FileStream）。
        Console.WriteLine("基础流是：{0}", bw.BaseStream);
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

请注意，从 `FileInfo.OpenWrite()` 返回的 `FileStream` 对象是如何传递给 `BinaryWriter` 类型的构造函数的。使用这种技术可以轻松地在写入数据之前*分层*添加一个流。请注意，`BinaryWriter` 的构造函数接受任何 `Stream` 派生类型（例如 `FileStream`、`MemoryStream` 或 `BufferedStream`）。因此，只需提供一个有效的 `MemoryStream` 对象，就可以轻松地将二进制数据写入内存。

为了从 `BinFile.dat` 文件中读取数据，`BinaryReader` 类型提供了多种选项。在这里，你调用各种以读取为中心的成员来从文件流中提取每个数据块：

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

## 以编程方式监视文件

现在你已经对各种读取器和写入器的使用有了更好的掌握，接下来将了解 `FileSystemWatcher` 类的作用。当你希望以编程方式监视（或“监控”）系统上的文件时，这种类型会非常有用。具体来说，你可以指示 `FileSystemWatcher` 类型监视文件，以检测 `System.IO.NotifyFilters` 枚举所指定的任何操作。

```csharp
public enum NotifyFilters
{
    Attributes, CreationTime,
    DirectoryName, FileName,
    LastAccess, LastWrite,
    Security, Size
}
```

要开始使用 `FileSystemWatcher` 类型，你需要设置 `Path` 属性来指定包含要监视文件的目录名称（和位置），以及设置 `Filter` 属性来定义要监视文件的扩展名。

此时，你可以选择处理 `Changed`、`Created` 和 `Deleted` 事件，这些事件都与 `FileSystemEventHandler` 委托协同工作。该委托可以调用任何符合以下模式的方法：

```csharp
// FileSystemEventHandler 委托必须指向
// 符合以下签名的方法。
void MyNotificationHandler(object source, FileSystemEventArgs e)
```

你还可以使用 `RenamedEventHandler` 委托类型来处理 `Renamed` 事件，该委托可以调用符合以下签名的方法：

```csharp
// RenamedEventHandler 委托必须指向
// 符合以下签名的方法。
void MyRenamedHandler(object source, RenamedEventArgs e)
```

虽然你可以使用传统的委托/事件语法来处理每个事件，但我们将使用新的 lambda 表达式语法。

接下来，让我们看看监视文件的过程。以下控制台应用程序项目（名为 `MyDirectoryWatcher`，并包含 `System.IO` 的 `using` 指令）监视 `bin\debug\netcoreapp3.1` 目录中的 `*.txt` 文件，并在文件被创建、删除、修改或重命名时打印消息：
```

```
static void Main(string[] args)
{
    Console.WriteLine("***** The Amazing File Watcher App *****\n");
    // 设置要监视的目录路径。
    FileSystemWatcher watcher = new FileSystemWatcher();
    try
    {
        watcher.Path = @".";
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
    // 指定文件被更改、创建或删除时的操作。
    watcher.Changed += (s, e) =>
        Console.WriteLine($"文件: {e.FullPath} {e.ChangeType}!");
    watcher.Created += (s, e) =>
        Console.WriteLine($"文件: {e.FullPath} {e.ChangeType}!");
    watcher.Deleted += (s, e) =>
        Console.WriteLine($"文件: {e.FullPath} {e.ChangeType}!");
    // 指定文件被重命名时的操作。
    watcher.Renamed += (s, e) =>
        Console.WriteLine($"文件: {e.OldFullPath} 重命名为 {e.FullPath}");
    // 开始监视目录。
    watcher.EnableRaisingEvents = true;
    // 等待用户退出程序。
    Console.WriteLine(@"按 'q' 键退出应用程序。");
    // 触发一些事件。
    using (var sw = File.CreateText("Test.txt"))
    {
        sw.Write("This is some text");
    }
    File.Move("Test.txt","Test2.txt");
    File.Delete("Test2.txt");
    while(Console.Read()!='q');
}
```

运行此程序时，最后几行将创建、更改、重命名然后删除一个文本文件，并在此过程中触发事件。你也可以导航到 `bin\debug\netcoreapp3.1` 目录，操作文件（扩展名为 `*.txt`）来触发更多事件。

```
***** The Amazing File Watcher App *****
按 'q' 键退出应用程序。
文件: .\Test.txt Created!
文件: .\Test.txt Changed!
文件: .\Test.txt 重命名为 .\Test2.txt
文件: .\Test2.txt Deleted!
```

至此，本章对 .NET Core 平台中基本 I/O 操作的介绍就结束了。虽然你肯定会在许多应用程序中使用这些技术，但你可能还会发现，*对象序列化*服务可以极大地简化持久化大量数据的方式。

## 理解对象序列化

术语*序列化*描述的是将对象的状态持久化（并可能传输）到流（例如文件流和内存流）中的过程。持久化的数据序列包含了重建（或*反序列化*）对象状态以供后续使用所需的所有必要信息。使用这项技术可以轻松地以多种格式保存大量数据。在许多情况下，使用序列化服务保存应用程序数据比使用 `System.IO` 命名空间中的读取器/写入器所需的代码更少。

例如，假设你想创建一个基于 GUI 的桌面应用程序，让最终用户能够保存他们的偏好设置（例如窗口颜色和字体大小）。为此，你可以定义一个名为 `UserPrefs` 的类，它封装了大约 20 个字段数据。现在，如果你使用 `System.IO.BinaryWriter` 类型，就需要*手动*保存 `UserPrefs` 对象的每个字段。同样，如果你要将数据从文件加载回内存，则需要使用 `System.IO.BinaryReader`，并（再次）*手动*读取每个值来重新配置一个新的 `UserPrefs` 对象。

这些都可以实现，但你可以通过用 `[Serializable]` 特性标记 `UserPrefs` 类来节省大量时间，如下所示：

```
[Serializable]
public class UserPrefs
{
    public string WindowColor;
    public int FontSize;
}
```

这样做意味着你只需几行代码就能持久化对象的整个状态。暂时不深入细节，请看下面的 `Main()` 方法：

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

.NET Core 对象序列化使得持久化对象变得容易；然而，其背后使用的过程相当复杂。例如，当对象被持久化到流中时，所有关联的数据（例如基类数据和包含的对象）也会自动被序列化。因此，如果你尝试持久化一个派生类，继承链上的所有数据都会随之而来。正如你将看到的，你使用对象图来表示一组相互关联的对象。

.NET Core 序列化服务还允许你以多种格式持久化对象图。前面的代码示例使用了 `BinaryFormatter` 类型；因此，`UserPrefs` 对象的状态被持久化为紧凑的二进制格式。你也可以使用另一种格式化程序将对象图持久化为 XML 格式。当你需要确保持久化的对象能够跨操作系统、语言和架构良好传输时，这些格式会非常有用。

最后，需要理解的是，你可以将对象图持久化到*任何*派生自 `System.IO.Stream` 的类型中。在前面的示例中，你使用了 `FileStream` 类型将 `UserPrefs` 对象持久化到本地文件中。然而，如果你更愿意将对象存储到内存的特定区域，你可以改用 `MemoryStream` 类型。重要的是数据序列能够正确表示图中对象的状态。

### 对象图的作用

如前所述，CoreCLR 会核算所有相关对象，以确保在序列化对象时数据能被正确持久化。这组相关对象被称为*对象图*。对象图提供了一种简单的方式来记录一组项目如何相互引用。请注意，对象图*并非*表示 OOP 中的*is-a*（是一种）或*has-a*（有一个）关系。相反，你可以将对象图中的箭头解读为“需要”或“依赖于”。

对象图中的每个对象都被分配了一个唯一的数值。请记住，对象图中成员被分配的数值是任意的，对外部世界没有实际意义。

一旦你为所有对象分配了数值，对象图就可以记录每个对象的依赖关系集。

例如，假设你创建了一组模拟某些汽车（当然）的类。你有一个名为 `Car` 的基类，它*有一个* `Radio`。另一个名为 `JamesBondCar` 的类继承了 `Car` 基类型。图 20-1 展示了一个可能的对象图，用于建模这些关系。

![../images/340876_9_En_20_Chapter/340876_9_En_20_Fig1_HTML.jpg](img/340876_9_En_20_Fig1_HTML.jpg)

**图 20-1.** 一个简单的对象图

在阅读对象图时，你可以在连接箭头时使用短语*依赖于*或*引用*。因此，在图 20-1 中，你可以看到 `Car` 引用了 `Radio` 类（基于 *has-a* 关系）。`JamesBondCar` 引用了 `Car`（基于 *is-a* 关系），同时也引用了 `Radio`（它继承了这个受保护的成员变量）。

当然，CLR 并不会在内存中绘制图片来表示相关对象的图。相反，图 20-1 中记录的关系是由一个看起来像这样的数学公式表示的：

```
[Car 3, ref 2], [Radio 2], [JamesBondCar 1, ref 3, ref 2]
```

如果你解析这个公式，可以看到对象 3（`Car`）依赖于对象 2（`Radio`）。对象 2（`Radio`）是一个独行侠，不依赖任何人。最后，对象 1（`JamesBondCar`）依赖于对象 3 和对象 2。无论如何，当你序列化或反序列化 `JamesBondCar` 的实例时，对象图确保 `Radio` 和 `Car` 类型也参与这个过程。

序列化过程的美妙之处在于，表示对象之间关系的图是在幕后自动建立的。然而，正如你将在本章后面看到的，你可以通过使用属性和接口自定义序列化过程，从而更深入地参与特定对象图的构建。

> **注意**
>
> 严格来说，`XmlSerializer` 类型（本章后面会介绍）并不使用对象图来持久化状态；然而，该类型仍然以可预测的方式序列化和反序列化相关对象。

## 配置对象以进行序列化

要使对象可用于 .NET Core 序列化服务，你只需用 `[Serializable]` 属性装饰每个相关的类（或结构）。如果你确定某个类型有一些成员数据不应该（或可能不能）参与序列化方案，你可以用 `[NonSerialized]` 属性标记这些字段。如果你想减少持久化数据的大小，并且可序列化类中有不需要记住的成员变量（例如，固定值、随机值和临时数据），这会很有帮助。

### 定义可序列化类型

为了开始，创建一个名为 `SimpleSerialize` 的新控制台应用程序项目。将命名空间更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;
using System.Xml.Serialization;
```

插入一个名为 `Radio` 的新类，该类已标记为 `[Serializable]`，并排除一个已标记为 `[NonSerialized]` 的单个成员变量（`radioID`），因此该变量不会被持久化到指定的数据流中。

```
[Serializable]
public class Radio
{
    public bool HasTweeters;
    public bool HasSubWoofers;
    public double[] StationPresets;
    [NonSerialized]
    public string RadioID = "XF-552RR6";
}
```

接下来，插入另外两个类类型来表示 `JamesBondCar` 和 `Car` 类，这两个类也都标记为 `[Serializable]`，并定义了以下字段数据：

```
[Serializable]
public class Car
{
    public Radio TheRadio = new Radio();
    public bool IsHatchBack;
}

[Serializable]
public class JamesBondCar : Car
{
    public bool CanFly;
    public bool CanSubmerge;
}
```

请注意，你不能从父类继承 `[Serializable]` 属性。因此，如果你从一个标记为 `[Serializable]` 的类型派生一个类，子类也必须标记为 `[Serializable]`，否则它无法被持久化。事实上，对象图中的所有对象都必须用 `[Serializable]` 属性标记。如果你尝试使用 `BinaryFormatter` 序列化一个不可序列化的对象，你将在运行时收到一个 `SerializationException`。

### 公共字段、私有字段和公共属性

请注意，在每个类中，你将字段数据定义为公共的；这有助于保持示例简单。当然，从面向对象的角度来看，使用公共属性暴露私有数据会更可取。此外，为了简单起见，此示例没有在这些类型上定义任何自定义构造函数；因此，所有未赋值的字段数据将获得预期的默认值。

抛开面向对象的设计原则不谈，你可能想知道各种格式化程序期望如何定义类型的字段数据，以便将其序列化到流中。答案是：视情况而定。如果你使用 `BinaryFormatter` 持久化对象的状态，那么这完全没有区别。该类型被编程为序列化一个类型的*所有*可序列化字段，无论它们是公共字段、私有字段，还是通过公共属性暴露的私有字段。然而，回想一下，如果你有不想被持久化到对象图中的数据点，你可以有选择地将公共或私有字段标记为 `[NonSerialized]`，就像你对 `Radio` 类型的字符串字段所做的那样。

然而，如果你使用 `XmlSerializer` 类型，情况就大不相同了。该类型*只*会序列化公共数据字段或通过公共属性暴露的私有数据。未通过属性暴露的私有数据将被忽略。例如，考虑以下可序列化的 `Person` 类型：

```
[Serializable]
public class Person
{
    // 一个公共字段。
    public bool IsAlive = true;
    // 一个私有字段。
    private int PersonAge = 21;
    // 公共属性/私有数据。
    private string _fName = string.Empty;
    public string FirstName
    {
        get { return _fName; }
        set { _fName = value; }
    }
}
```

如果你用 `BinaryFormatter` 处理上述代码，你会发现 `IsAlive`、`PersonAge` 和 `_fName` 字段被保存到选定的流中。然而，`XmlSerializer` *不会*保存 `PersonAge` 的值，因为这段私有数据没有被公共类型属性封装。如果你想用 `XmlSerializer` 持久化人的年龄，你需要将字段定义为公共的，或者使用公共属性封装私有成员。

## 选择序列化格式化程序

在通过应用必要的属性将类型配置为参与 .NET Core 序列化方案后，下一步是选择在持久化对象状态时应使用的格式（二进制或 XML）。每种可能性由以下类表示：

*   `BinaryFormatter`

*   `XmlSerializer`

**注意** 您可能想知道为什么 JavaScript 对象表示法 (JSON) 不在此列表中。序列化为 JSON 和从 JSON 反序列化的过程差异较大，将在第 30 章中介绍。

`BinaryFormatter` 类型使用紧凑的二进制格式将对象的状态序列化到流中。此类型定义在 `System.Runtime.Serialization.Formatters.Binary` 命名空间中。如果要访问此类型，可以指定以下 C# `using` 指令：

```
// 获取对 mscorlib.dll 中 BinaryFormatter 的访问权限。
using System.Runtime.Serialization.Formatters.Binary;
```

如果要将对象树持久化为 XML 文档，可以使用 `XmlSerializer` 类型。要使用此类型，需要指定正在使用 `System.Xml.Serialization` 命名空间：

```
// 定义在 System.Xml.dll 中。
using System.Xml.Serialization;
```

### IFormatter 和 IRemotingFormatter 接口

无论选择使用哪种格式化程序，请注意它们都直接派生自 `System.Object`，因此它们*不*共享来自以序列化为中心的基类的公共成员集。`BinaryFormatter` 实现了 `IFormatter` 接口，尽管看起来可能很奇怪，但 `XmlSerializer` 却没有。

`System.Runtime.Serialization.IFormatter` 定义了核心的 `Serialize()` 和 `Deserialize()` 方法，这些方法负责将对象图移入和移出特定流。除了这些成员之外，`IFormatter` 还定义了以下几个属性，实现类型在后台使用这些属性：

```
public interface IFormatter
{
    SerializationBinder Binder { get; set; }
    StreamingContext Context { get; set; }
    ISurrogateSelector SurrogateSelector { get; set; }
    object Deserialize(Stream serializationStream);
    void Serialize(Stream serializationStream, object graph);
}
```

# 基于接口的多态性

尽管在大多数序列化工作中可能不需要直接与此接口交互，但请记住，基于接口的多态性允许您使用 `IFormatter` 引用来持有 `BinaryFormatter` 的实例。因此，如果要构建一个可以使用 `IFormatter` 的其他实现来序列化对象图的方法，可以编写以下代码：

```csharp
static void SerializeObjectGraph(IFormatter itfFormat, Stream destStream, object graph)
{
    itfFormat.Serialize(destStream, graph);
}
```

## 格式化程序之间的类型保真度

格式化程序之间最明显的区别在于对象图如何持久化到流中（二进制或 XML）。您还应该注意一些更细微的区别点，特别是格式化程序如何处理*类型保真度*。当使用 `BinaryFormatter` 类型时，它不仅会持久化对象图中对象的字段数据，还会持久化每个类型的完全限定名称以及定义程序集的完整名称（名称、版本、公钥令牌和区域性）。这些额外的数据点使得 `BinaryFormatter` 成为在面向 .NET Core 的应用程序中跨机器边界按值传输对象（例如，作为完整副本）的理想选择。

然而，`XmlSerializer` 并*不*试图保留完整的类型保真度；因此，它不会记录类型的完全限定名称或源程序集。乍一看，这似乎是一个限制，但经典的 .NET Web 服务使用 XML 序列化（也可用于 ASP.NET Core 服务，尽管 JSON 更为常见），这些服务可以被任何平台（不仅仅是 .NET/.NET Core）上的客户端调用。这意味着序列化完整的 .NET/.NET Core 类型元数据是没有意义的。以下是 `Person` 类型可能的 XML 表示形式（请记住，`XmlSerializer` 不会公开私有数据，只会公开可公开访问的数据）：

```xml
<Person>
    <IsAlive>true</IsAlive>
    <FirstName>James</FirstName>
</Person>
```

如果您希望以任何操作系统（例如 Windows、macOS 和各种 Linux 发行版）、应用程序框架（例如 .NET、Java Enterprise Edition 和 COM）或编程语言都可以使用的方式持久化对象的状态，则不需要维护完整的类型保真度，因为您不能假设所有可能的接收者都能理解 .NET 特定的数据类型。鉴于此，当您需要确保持久化的对象树具有尽可能广泛的覆盖范围时，`XmlSerializer`（或使用 JSON 序列化程序，本书稍后将在 ASP.NET Core 中介绍）是理想的选择。

# 探索 BinaryFormatter

您可以使用 `BinaryFormatter` 类型来演示将 `JamesBondCar` 的实例持久化到物理文件是多么容易。同样，需要注意的 `BinaryFormatter` 类型的两个关键方法是 `Serialize()` 和 `Deserialize()`：

*   `Serialize()`：将对象图作为字节序列持久化到指定的流中
*   `Deserialize()`：将持久化的字节序列转换为对象图

## 序列化对象

假设您已经创建了一个 `JamesBondCar` 实例和一个 `Person` 实例，并希望将您的间谍车和间谍分别持久化到各自的 `*.dat` 文件中。您可以通过创建 `System.IO.FileStream` 类型的实例来创建文件，然后创建 `BinaryFormatter` 的实例，并将 `FileStream` 和要持久化的对象图传递给它来实现这一点。请考虑以下 `Main()` 方法：

```csharp
// 确保导入 System.Runtime.Serialization.Formatters.Binary
// 和 System.IO 命名空间。
static void Main(string[] args)
{
    Console.WriteLine("***** 对象序列化乐趣无穷 *****\n");

    // 创建一个 JamesBondCar 并设置状态。
    JamesBondCar jbc = new JamesBondCar
    {
        CanFly = true,
        CanSubmerge = false,
        TheRadio =
        {
            StationPresets = new double[] {89.3, 105.1, 97.1},
            HasTweeters = true
        }
    };

    Person p = new Person
    {
        FirstName = "James",
        IsAlive = true
    };

    // 现在将汽车以二进制格式保存到特定文件。
    SaveAsBinaryFormat(jbc, "CarData.dat");
    Console.WriteLine("=> 汽车已以二进制格式保存！");
    Console.ReadLine();

    // 现在将间谍以二进制格式保存到特定文件。
    SaveAsBinaryFormat(p, "PersonData.dat");
    Console.WriteLine("=> 人员已以二进制格式保存！");
    Console.ReadLine();
}
```

您可以像这样实现 `SaveAsBinaryFormat()` 方法（使用泛型来允许传入 `Person` 和 `Car`）：

```csharp
static void SaveAsBinaryFormat<T>(T objGraph, string fileName)
{
    // 将对象以二进制格式保存到文件。
    BinaryFormatter binFormat = new BinaryFormatter();
    using(Stream fStream = new FileStream(fileName,
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        binFormat.Serialize(fStream, objGraph);
    }
}
```

`BinaryFormatter.Serialize()` 方法是负责组合对象图并将字节序列移动到某个 `Stream` 派生类型中的成员。在这种情况下，流恰好是一个物理文件。您也可以将对象类型序列化到任何 `Stream` 派生类型，例如内存位置或网络流。

运行程序后，您可以通过导航到当前项目的 `\bin\Debug\netcoreapp3.1` 文件夹来查看表示这些实例的 `CarData.dat` 和 `PersonData.dat` 文件的内容。请注意，根据您选择的编辑器，该文件可能不太可读。

## 反序列化对象

现在，假设你想将持久化的 `JamesBondCar` 从二进制文件读回对象变量。在以编程方式（使用 `File.OpenRead()` 方法）打开 `CarData.dat` 后，你可以调用 `BinaryFormatter` 的 `Deserialize()` 方法。请注意，`Deserialize()` 返回的是通用的 `System.Object` 类型，因此你需要进行显式强制转换，如下所示：

```csharp
static T LoadFromBinaryFile<T>(string fileName)
{
    BinaryFormatter binFormat = new BinaryFormatter();
    T dataFromDisk = default;
    // 从二进制文件中读取 JamesBondCar。
    using (Stream fStream = File.OpenRead(fileName))
    {
        dataFromDisk = (T)binFormat.Deserialize(fStream);
    }
    return dataFromDisk;
}
```

**注意：** 泛型已在第 10 章中深入介绍。

请注意，当你调用 `Deserialize()` 时，需要传入代表持久化对象图位置的 `Stream` 派生类型。一旦将对象强制转换回正确的类型，你会发现状态数据已从保存对象时保留下来。

# 使用 XmlSerializer 序列化对象

`System.Xml.dll` 提供了另一种格式化程序：`System.Xml.Serialization.XmlSerializer`。你可以使用此格式化程序将给定对象的*公共*状态持久化为纯 XML。使用此类型与使用 `BinaryFormatter` 类型略有不同。考虑以下代码，该代码假设你已经导入了 `System.Xml.Serialization` 命名空间：

# XML序列化详解

```csharp
static void SaveAsXmlFormat<T>(T objGraph, string fileName)
{
    // 将对象保存为 XML 格式的文件。
    XmlSerializer xmlFormat = new XmlSerializer(typeof(T));
    using (Stream fStream = new FileStream(fileName,
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        xmlFormat.Serialize(fStream, objGraph);
    }
}
```

将以下方法添加到你的 `Main` 方法中：

```csharp
SaveAsXmlFormat(jbc, "CarData.xml");
Console.WriteLine("=> 已将汽车保存为 XML 格式！");
SaveAsXmlFormat(p, "PersonData.xml");
Console.WriteLine("=> 已将人员保存为 XML 格式！");
```

关键区别在于，`XmlSerializer` 类型要求你指定代表要序列化的类的类型信息。如果你查看新生成的 `CarData.xml` 文件，会发现如下所示的 XML 数据：

```xml
<?xml version="1.0"?>
<JamesBondCar xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <canFly>true</canFly>
  <canSubmerge>false</canSubmerge>
  <Radio>
    <hasTweeters>true</hasTweeters>
    <hasSubwoofers>false</hasSubwoofers>
    <stationPresets>
      <double>89.3</double>
      <double>105.1</double>
      <double>97.1</double>
    </stationPresets>
  </Radio>
  <Car>
    <petName>XF-552RR6</petName>
    <currentSpeed>55</currentSpeed>
    <isTotalled>false</isTotalled>
    <isInTheShop>true</isInTheShop>
    <isInTheShop>false</isInTheShop>
  </Car>
</JamesBondCar>
```

**注意：** `XmlSerializer` 要求对象图中所有序列化的类型都支持默认构造函数（因此，如果你定义了自定义构造函数，请务必将其添加回来）。如果不满足此条件，你将在运行时收到 `InvalidOperationException`。

### 控制生成的 XML 数据

如果你有 XML 技术背景，就会知道确保 XML 文档中的数据符合一组建立数据*有效性*的规则通常至关重要。需要理解的是，*有效的* XML 文档与 XML 元素的语法正确性无关（例如，所有开始元素都必须有结束元素）。相反，有效文档符合约定的格式化规则（例如，字段 `X` 必须表示为属性而不是子元素），这些规则通常由 XML 模式或文档类型定义（DTD）文件定义。

默认情况下，`XmlSerializer` 将所有公共字段/属性序列化为 XML 元素，而不是 XML 属性。如果你想控制 `XmlSerializer` 如何生成最终的 XML 文档，可以使用 `System.Xml.Serialization` 命名空间中的任意数量的附加 .NET 属性来修饰类型。表 20-12 记录了一些（但不是全部）影响 XML 数据如何编码到流的 .NET Core 属性。

**表 20-12.** `System.Xml.Serialization` 命名空间的部分属性

| .NET 属性 | 含义 |
| --- | --- |
| `[XmlAttribute]` | 你可以对类中的公共字段或属性使用此 .NET 属性，以告知 `XmlSerializer` 将数据序列化为 XML 属性（而不是子元素）。 |
| `[XmlElement]` | 该字段或属性将被序列化为你指定的名称的 XML 元素。 |
| `[XmlEnum]` | 此属性提供枚举成员的元素名称。 |
| `[XmlRoot]` | 此属性控制根元素的构建方式（命名空间和元素名称）。 |
| `[XmlText]` | 该属性或字段将被序列化为 XML 文本（即根元素的开始标签和结束标签之间的内容）。 |
| `[XmlType]` | 此属性提供 XML 类型的名称和命名空间。 |

这个简单的示例说明了 `JamesBondCar` 的字段数据当前是如何持久化为 XML 的：

```xml
<JamesBondCar>
  ...
  <canFly>true</canFly>
  <canSubmerge>false</canSubmerge>
</JamesBondCar>
```

如果你想指定一个限定 `JamesBondCar` 的自定义 XML 命名空间，并将 `canFly` 和 `canSubmerge` 值编码为 XML 属性，可以通过修改 `JamesBondCar` 的 C# 定义来实现，如下所示：

```csharp
[Serializable, XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
    [XmlAttribute]
    public bool CanFly;
    [XmlAttribute]
    public bool CanSubmerge;
}
```

这将生成以下 XML 文档（注意开头的 `<JamesBondCar>` 元素）：

```xml
<JamesBondCar xmlns="http://www.MyCompany.com">
  ...
  <CanFly>true</CanFly>
  <CanSubmerge>false</CanSubmerge>
</JamesBondCar>
```

当然，你可以使用许多其他 .NET Core 属性来控制 `XmlSerializer` 如何生成最终的 XML 文档。有关完整详细信息，请查阅 .NET Core SDK 文档中的 `System.Xml.Serialization` 命名空间。

## 序列化对象集合

现在你已经了解了如何将单个对象持久化到流中，接下来可以学习如何保存一组对象。你可能已经注意到，`IFormatter` 接口的 `Serialize()` 方法并未提供指定任意数量对象作为输入的方式（仅接受单个 `System.Object`）。与此相关的是，`Deserialize()` 的返回值同样是一个单一的 `System.Object`（`XmlSerializer` 也存在相同的基本限制）。

```csharp
public interface IFormatter
{
...
object Deserialize(Stream serializationStream);
void Serialize(Stream serializationStream, object graph);
}
```

回顾一下，`System.Object` 代表一个完整的对象树。鉴于此，如果你传入一个标记为 `[Serializable]` 且包含其他 `[Serializable]` 对象的对象，整个对象集将在一次方法调用中被持久化。幸运的是，你在 `System.Collections` 和 `System.Collections.Generic` 命名空间中找到的大多数类型都已标记为 `[Serializable]`。因此，如果你想持久化一组对象，只需将所需集合添加到容器中（例如普通数组、`ArrayList` 或 `List<T>`），然后将该对象序列化到你选择的流中。

现在，假设你想更新 `JamesBondCar` 类，为其添加一个双参数构造函数，以便设置一些状态数据（注意，根据 `XmlSerializer` 的要求，你添加回了默认构造函数）。

```csharp
[Serializable,
XmlRoot(Namespace = "http://www.MyCompany.com")]
public class JamesBondCar : Car
{
public JamesBondCar(bool skyWorthy, bool seaWorthy)
{
CanFly = skyWorthy;
CanSubmerge = seaWorthy;
}
// XmlSerializer 要求存在默认构造函数！
public JamesBondCar(){}
...
}
```

有了这个，你现在可以持久化任意数量的 `JamesBondCar` 对象。

```
static void SaveListOfCarsAsXml()
{
    // 现在持久化一个 JamesBondCar 的 List。
    List myCars = new List
    {
        new JamesBondCar(true, true),
        new JamesBondCar(true, false),
        new JamesBondCar(false, true),
        new JamesBondCar(false, false)
    };
    using(Stream fStream = new FileStream("CarCollection.xml",
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        XmlSerializer xmlFormat = new XmlSerializer(typeof(List));
        xmlFormat.Serialize(fStream, myCars);
    }
    Console.WriteLine("=> 已保存汽车列表！");
}
```

这里你使用了 `XmlSerializer`，因此需要为根对象（本例中为 `List<JamesBondCar>`）中的每个子对象指定类型信息。如果改用 `BinaryFormatter` 类型，逻辑会更直接，如下所示：

```
static void SaveListOfCarsAsBinary()
{
    // 将 ArrayList 对象 (myCars) 保存为二进制格式。
    List myCars = new List
    {
        new JamesBondCar(true, true),
        new JamesBondCar(true, false),
        new JamesBondCar(false, true),
        new JamesBondCar(false, false)
    };
    BinaryFormatter binFormat = new BinaryFormatter();
    using(Stream fStream = new FileStream("AllMyCars.dat",
        FileMode.Create, FileAccess.Write, FileShare.None))
    {
        binFormat.Serialize(fStream, myCars);
    }
    Console.WriteLine("=> 已以二进制格式保存汽车列表！");
}
```

最后，将以下行添加到 `Main` 方法中以调用这些新函数：

```
SaveListOfCarsAsXml();
SaveListOfCarsAsBinary();
```

## 自定义二进制序列化过程

在大多数情况下，.NET Core 平台提供的默认序列化方案就能完全满足你的需求。只需将 `[Serializable]` 特性应用于相关类型，并将对象树传递给你选择的格式化程序进行处理即可。然而，在某些情况下，你可能希望更深入地参与序列化过程中对象树的构建和处理方式。例如，你可能有一条业务规则，要求所有字段数据必须使用特定格式持久化，或者你可能需要向流中添加一些不直接映射到被持久化对象字段的额外数据位（例如时间戳和唯一标识符）。

当你希望更深入地参与对象序列化过程时，`System.Runtime.Serialization` 命名空间提供了几种允许你实现此目的的类型。表 20-13 描述了一些你应该了解的核心类型。

`表 20-13.` `System.Runtime.Serialization` 命名空间核心类型

| 类型 | 含义 |
| --- | --- |
| `ISerializable` | 你可以在 `[Serializable]` 类型上实现此接口，以控制其序列化和反序列化。 |
| `ObjectIDGenerator` | 此类型为对象图中的成员生成 ID。 |
| `[OnDeserialized]` | 此特性允许你指定一个在对象反序列化后立即调用的方法。 |
| `[OnDeserializing]` | 此特性允许你指定一个在反序列化过程开始前调用的方法。 |
| `[OnSerialized]` | 此特性允许你指定一个在对象序列化后立即调用的方法。 |
| `[OnSerializing]` | 此特性允许你指定一个在序列化过程开始前调用的方法。 |
| `[OptionalField]` | 此特性允许你在类型上定义一个字段，该字段在指定流中可以缺失。 |
| `[SerializationInfo]` | 本质上，这个类是一个*属性包*，它维护了表示序列化过程中对象状态的名称-值对。 |

### 深入探讨对象序列化

在探讨自定义序列化过程的各种方法之前，深入了解幕后发生的事情会很有帮助。当 `BinaryFormatter` 序列化一个对象图时，它负责将以下信息传输到指定的流中：

- 对象图中对象的完全限定名称（例如 `MyApp.JamesBondCar`）
- 定义对象图的程序集名称（例如 `MyApp.exe`）
- 一个 `SerializationInfo` 类的实例，其中包含对象图中成员维护的所有有状态数据

在反序列化过程中，`BinaryFormatter` 使用相同的信息，利用从底层流中提取的数据来构建对象的相同副本。

**注意**

回顾一下，`XmlSerializer` 不会持久化类型的完全限定名称或定义程序集的名称；这种行为有助于尽可能保持对象状态的移动性。此类型只关心持久化公开的公共数据。

除了将所需数据移入和移出流之外，格式化程序还会分析对象图中的成员，以查找以下基础设施：

- 检查对象是否标记了 `[Serializable]` 特性。如果对象没有标记，则会抛出 `SerializationException`。
- 如果对象标记了 `[Serializable]`，则会检查该对象是否实现了 `ISerializable` 接口。如果是，则会在该对象上调用 `GetObjectData()`。
- 如果对象未实现 `ISerializable`，则使用默认的序列化过程，序列化所有未标记为 `[NonSerialized]` 的字段。

除了确定类型是否支持 `ISerializable` 之外，格式化程序还负责发现相关类型是否包含带有 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]` 特性的成员。你稍后将研究这些特性的作用，但首先需要了解 `ISerializable` 的作用。

### 使用 `ISerializable` 自定义序列化

标记为 `[Serializable]` 的对象可以选择实现 `ISerializable` 接口。这样做可以让你“参与”序列化过程，并执行任何数据格式化前后的操作。

`ISerializable` 接口非常简单，因为它只定义了一个方法 `GetObjectData()`。

```
// 当你希望调整序列化过程时，
// 实现 ISerializable 接口。
public interface ISerializable
{
    void GetObjectData(SerializationInfo info,
        StreamingContext context);
}
```

在序列化过程中，给定的格式化程序会自动调用 `GetObjectData()` 方法。该方法的实现会用一系列名称-值对填充传入的 `SerializationInfo` 参数，这些名称-值对（通常）映射到被持久化对象的字段数据。`SerializationInfo` 定义了重载的 `AddValue()` 方法的多种变体，以及一小部分属性，允许类型获取和设置类型名称、定义程序集和成员数量。以下是部分快照：

```
public sealed class SerializationInfo
{
    public SerializationInfo(Type type, IFormatterConverter converter);
    public string AssemblyName { get; set; }
    public string FullTypeName { get; set; }
    public int MemberCount { get; }
    public void AddValue(string name, short value);
    public void AddValue(string name, ushort value);
    public void AddValue(string name, int value);
    ...
}
```

实现 `ISerializable` 接口的类型还必须定义一个具有以下签名的特殊构造函数：

# 自定义序列化

```
// 你必须提供一个具有此签名的自定义构造函数，
// 以允许运行时引擎设置对象的状态。
[Serializable]
class SomeClass : ISerializable
{
protected SomeClass (SerializationInfo si, StreamingContext ctx) {...}
...
}
```

请注意，此构造函数的可见性设置为 `protected`。这是允许的，因为格式化程序无论其可见性如何，都可以访问此成员。这些特殊构造函数往往被标记为 `protected`（或 `private`），以确保普通对象用户永远无法以这种方式创建对象。此构造函数的第一个参数是 `SerializationInfo` 类型的一个实例（你之前已经见过）。

这个特殊构造函数的第二个参数是 `StreamingContext` 类型，它包含有关位来源的信息。`StreamingContext` 中信息量最大的成员是 `State` 属性，它表示来自 `StreamingContextStates` 枚举的一个值。该枚举的值表示当前流的基本组成。你很少需要直接处理此枚举。尽管如此，以下是 `StreamingContextStates` 枚举的可能名称（并非所有名称都受 .NET Core 支持）：

```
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

现在让我们看看如何使用 `ISerializable` 自定义序列化过程。假设你有一个新的控制台应用程序项目（名为 `CustomSerialization`），其中定义了一个包含两个 `string` 数据点的类类型。还假设你必须确保 `string` 对象以大写形式序列化到流中，并以小写形式从流中反序列化。为了满足此类规则，你可以像这样实现 `ISerializable`（确保导入 `System.Runtime.Serialization` 命名空间）：

```
[Serializable]
class StringData : ISerializable
{
private string _dataItemOne = "First data block";
private string _dataItemTwo= "More data";
public StringData(){}
protected StringData(SerializationInfo si, StreamingContext ctx)
{
// 从流中重新填充成员变量。
_dataItemOne = si?.GetString("First_Item")?.ToLower();
_dataItemTwo = si?.GetString("dataItemTwo")?.ToLower();
}
void ISerializable.GetObjectData(SerializationInfo info, StreamingContext ctx)
{
// 用格式化后的数据填充 SerializationInfo 对象。
info.AddValue("First_Item", _dataItemOne.ToUpper());
info.AddValue("dataItemTwo", _dataItemTwo.ToUpper());
}
}
```

请注意，当你使用 `GetObjectData()` 方法填充 `SerializationInfo` 类型时，你*不*需要将数据点的命名与类型的内部成员变量完全相同。如果你需要进一步将类型的数据与持久化格式解耦，这显然会很有帮助。但请注意，你需要使用与 `GetObjectData()` 中分配的相同名称，从特殊的受保护构造函数中获取值。

为了测试你的自定义，假设你想使用 `BinaryFormatter` 持久化一个 `MyStringData` 实例（添加 `System.Runtime.Serialization.Formatters.Binary` 和 `System.IO` using 语句），如下所示：

```
static void Main(string[] args)
{
Console.WriteLine("***** 自定义序列化乐趣多 *****");
// 回想一下，此类型实现了 ISerializable。
StringData myData = new StringData();
// 以二进制格式保存到本地文件。
BinaryFormatter binFormat = new BinaryFormatter();
using(Stream fStream = new FileStream("MyData.dat",
FileMode.Create, FileAccess.Write, FileShare.None))
{
binFormat.Serialize(fStream, myData);
}
Console.ReadLine();
}
```

当你查看生成的 `*.dat` 文件时，你会看到字符串字段已以大写形式持久化。

### 使用特性自定义序列化

虽然实现 `ISerializable` 接口是自定义序列化过程的一种方式，但自定义序列化过程的首选方式是定义使用任何新的序列化中心特性进行修饰的方法：`[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]`。使用这些特性比实现 `ISerializable` 更简单，因为你不需要手动与传入的 `SerializationInfo` 参数交互。相反，你可以直接修改状态数据，而格式化程序则在类型上操作。

### 注意

你可以在 `System.Runtime.Serialization` 命名空间中找到这些序列化特性。

当你定义用这些特性修饰的方法时，你必须定义这些方法，使它们接收一个 `StreamingContext` 参数并且不返回任何内容（否则，你将收到运行时异常）。请注意，你不需要处理每个序列化中心特性，你可以只处理你想要拦截的序列化阶段。以下代码片段说明了这一点。这里，一个新的 `[Serializable]` 类型具有与 `StringData` 相同的要求，但这次你使用 `[OnSerializing]` 和 `[OnDeserialized]` 特性来处理：

```
[Serializable]
class MoreData
{
private string _dataItemOne = "First data block";
private string _dataItemTwo= "More data";
[OnSerializing]
private void OnSerializing(StreamingContext context)
{
// 在序列化过程中调用。
_dataItemOne = _dataItemOne.ToUpper();
_dataItemTwo = _dataItemTwo.ToUpper();
}
[OnDeserialized]
private void OnDeserialized(StreamingContext context)
{
// 在反序列化过程完成时调用。
_dataItemOne = _dataItemOne.ToLower();
_dataItemTwo = _dataItemTwo.ToLower();
}
}
```

如果你序列化这个新类型，你会再次发现数据已以大写形式持久化，并以小写形式反序列化。

有了这个例子，你对对象序列化服务核心细节（包括自定义该过程的各种方式）的探索就完成了。正如你所看到的，序列化和反序列化过程使得持久化大量数据变得容易，并且与使用 `System.IO` 命名空间中的各种读取器/写入器类相比，工作量更少。

## 总结

本章首先探讨了 `Directory(Info)` 和 `File(Info)` 类型的使用。如你所见，这些类允许你操作硬盘上的物理文件或目录。接着，你学习了从抽象 `Stream` 类派生出的多个类。鉴于 `Stream` 派生类型操作的是原始字节流，`System.IO` 命名空间提供了许多读写器类型（例如 `StreamWriter`、`StringWriter` 和 `BinaryWriter`）来简化这一过程。在此过程中，你还了解了 `DriveType` 提供的功能，学习了如何使用 `FileSystemWatcher` 类型监视文件，并看到了如何以异步方式与流进行交互。

本章还向你介绍了对象序列化服务的主题。如你所见，.NET Core 平台使用对象图来记录你想要持久化到流中的全部相关对象。只要对象图中的每个成员都标记了 `[Serializable]` 特性，数据就会使用所选格式（二进制或 XML）进行持久化。

你还了解到，可以通过两种可能的方法来自定义默认的序列化过程。首先，你学习了如何实现 `ISerializable` 接口（并支持一个特殊的私有构造函数），这使你能够更深入地参与格式化程序持久化所提供数据的过程。其次，你学习了一组 `.NET Core` 特性，它们简化了自定义序列化的过程。你只需在带有 `StreamingContext` 参数的成员上应用 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 或 `[OnDeserialized]` 特性，`格式化程序`就会相应地调用它们。