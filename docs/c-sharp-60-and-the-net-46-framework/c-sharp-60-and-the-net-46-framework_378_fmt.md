# 第 20 章

![image](img/image01666.jpeg)

## 文件 I/O 与对象序列化

当你创建桌面应用程序时，在用户会话之间保存信息的能力是很常见的。本章将从 .NET Framework 的角度探讨许多与 I/O 相关的主题。首要任务是探索 `System.IO` 命名空间中定义的核心类型，并学习如何以编程方式修改机器的目录和文件结构。下一个任务是探索从基于字符、基于二进制、基于字符串和基于内存的数据存储中读取和写入的各种方法。

在你学习了如何使用核心 I/O 类型操作文件和目录之后，你将研究相关主题：`对象序列化`。你可以使用对象序列化将对象的状态持久化到（或从）任何 `System.IO.Stream` 派生类型中检索。当你想要使用各种远程处理技术（例如 Windows Communication Foundation）将对象复制到远程机器时，序列化对象的能力至关重要。然而，序列化本身也非常有用，并且很可能在你的许多 .NET 应用程序（无论是否分布式）中发挥作用。

![Image](img/image01664.jpeg) **注意** 为确保你能运行本章中的每个示例，请以管理员权限启动 Visual Studio（只需右键单击 VS 图标并选择“以管理员身份运行”）。如果不这样做，在访问计算机文件系统时可能会遇到运行时安全异常。

## 探索 System.IO 命名空间

在 .NET 框架中，`System.IO` 命名空间是基类库中专用于基于文件（和基于内存）的输入输出（I/O）服务的区域。与任何命名空间一样，`System.IO` 定义了一组类、接口、枚举、结构和委托，其中大部分可以在 `mscorlib.dll` 中找到。除了 `mscorlib.dll` 中包含的类型外，`System.dll` 程序集还定义了 `System.IO` 命名空间的附加成员。请注意，所有 Visual Studio 项目都会自动设置对这两个程序集的引用。

`System.IO` 命名空间中的许多类型专注于对物理目录和文件的编程操作。然而，其他类型还提供了对字符串缓冲区以及原始内存位置进行数据读写支持。表 20-1 概述了核心（非抽象）类，为 `System.IO` 的功能提供了路线图。

表 20-1. System.IO 命名空间的关键成员

| 非抽象 I/O 类类型 | 含义 |
| --- | --- |
| `BinaryReader` `BinaryWriter` | 这些类允许你将原始数据类型（整数、布尔值、字符串等）作为二进制值进行存储和检索。 |
| `BufferedStream` | 此类为字节流提供临时存储，你可以稍后将其提交到存储。 |
| `Directory` `DirectoryInfo` | 使用这些类来操作机器的目录结构。`Directory` 类型通过`静态成员`公开功能，而 `DirectoryInfo` 类型则通过有效的`对象引用`公开类似功能。 |
| `DriveInfo` | 此类提供有关给定机器使用的驱动器的详细信息。 |
| `File` `FileInfo` | 使用这些类来操作机器的文件集。`File` 类型通过`静态成员`公开功能，而 `FileInfo` 类型则通过有效的`对象引用`公开类似功能。 |
| `FileStream` | 此类提供对以字节流形式表示的数据的随机文件访问（例如，定位功能）。 |
| `FileSystemWatcher` | 此类允许你监视指定目录中外部文件的修改。 |
| `MemoryStream` | 此类提供对存储在内存中（而非物理文件中）的流式数据的随机访问。 |
| `Path` | 此类以平台无关的方式对包含文件或目录路径信息的 `System.String` 类型执行操作。 |
| `StreamWriter` `StreamReader` | 使用这些类将文本信息存储到文件（或从文件检索）。这些类型不支持随机文件访问。 |
| `StringWriter` `StringReader` | 与 `StreamReader`/`StreamWriter` 类类似，这些类也处理文本信息。但是，底层存储是字符串缓冲区，而不是物理文件。 |

除了这些具体的类类型之外，`System.IO` 还定义了许多枚举以及一组抽象类（例如 `Stream`、`TextReader` 和 `TextWriter`），这些抽象类为所有后代定义了一个共享的多态接口。你将在本章中了解其中许多类型。

## Directory(Info) 和 File(Info) 类型

`System.IO` 提供了四个类，允许你操作单个文件以及与机器的目录结构进行交互。前两种类型 `Directory` 和 `File` 使用各种静态成员公开创建、删除、复制和移动操作。密切相关的 `FileInfo` 和 `DirectoryInfo` 类型将类似的功能公开为实例级方法（因此，你必须使用 `new` 关键字分配它们）。在图 20-1 中，`Directory` 和 `File` 类直接扩展了 `System.Object`，而 `DirectoryInfo` 和 `FileInfo` 则派生自抽象类型 `FileSystemInfo`。

![9781484213339_Fig20-01.jpg](img/image01785.jpeg)

图 20-1. 以 `File` 和 `Directory` 为中心的类型

`FileInfo` 和 `DirectoryInfo` 通常是获取文件或目录完整详细信息（例如，创建时间或读/写能力）的更好选择，因为它们的成员倾向于返回强类型对象。相比之下，`Directory` 和 `File` 类成员倾向于返回简单的字符串值，而不是强类型对象。然而，这只是一个指导原则；在许多情况下，你可以使用 `File`/`FileInfo` 或 `Directory`/`DirectoryInfo` 完成相同的工作。

### 抽象基类 FileSystemInfo

`DirectoryInfo` 和 `FileInfo` 类型从抽象基类 `FileSystemInfo` 继承了许多行为。在大多数情况下，你使用 `FileSystemInfo` 类的成员来发现给定文件或目录的一般特征（例如创建时间、各种属性等）。表 20-2 列出了一些核心属性。

表 20-2. FileSystemInfo 属性

| 属性 | 含义 |
| --- | --- |
| `Attributes` | 获取或设置与当前文件关联的属性，这些属性由 `FileAttributes` 枚举表示（例如，文件或目录是只读、加密、隐藏还是压缩？）。 |
| `CreationTime` | 获取或设置当前文件或目录的创建时间。 |
| `Exists` | 确定给定的文件或目录是否存在。 |
| `Extension` | 检索文件的扩展名。 |
| `FullName` | 获取目录或文件的完整路径。 |
| `LastAccessTime` | 获取或设置上次访问当前文件或目录的时间。 |
| `LastWriteTime` | 获取或设置上次写入当前文件或目录的时间。 |
| `Name` | 获取当前文件或目录的名称。 |

`FileSystemInfo` 还定义了 `Delete()` 方法。派生类型实现此方法以从硬盘驱动器删除给定的文件或目录。此外，你可以在获取属性信息之前调用 `Refresh()`，以确保有关当前文件（或目录）的统计信息不是过时的。

### 使用 DirectoryInfo 类型

你将研究的第一个可创建的 I/O 中心类型是 `DirectoryInfo` 类。此类包含一组用于创建、移动、删除和枚举目录及子目录的成员。除了其基类（`FileSystemInfo`）提供的功能外，`DirectoryInfo` 还提供了表 20-3 中详述的关键成员。

表 20-3. DirectoryInfo 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Create()` `CreateSubdirectory()` | 在给定路径名时创建一个目录（或一组子目录） |
| `Delete()` | 删除一个目录及其所有内容 |
| `GetDirectories()` | 返回一个 `DirectoryInfo` 对象数组，这些对象表示当前目录中的所有子目录 |
| `GetFiles()` | 检索一个 `FileInfo` 对象数组，这些对象表示给定目录中的一组文件 |
| `MoveTo()` | 将目录及其内容移动到新路径 |
| `Parent` | 检索此目录的父目录 |
| `Root` | 获取路径的根部分 |

您开始使用`DirectoryInfo`类型时，通过将特定目录路径作为构造函数参数来指定。如果要获取当前工作目录（执行应用程序的目录）的访问权限，请使用点（`.`）表示法。以下是一些示例：

# DirectoryInfo 类使用指南

## 基本用法与初始化

```csharp
// Bind to the current working directory.
DirectoryInfo dir1 = new DirectoryInfo(".");
// Bind to C:\Windows,
// using a verbatim string.
DirectoryInfo dir2 = new DirectoryInfo(@"C:\Windows");
```

在第二个示例中，您假设传递给构造函数的路径（`C:\Windows`）已存在于物理机器上。但是，如果您尝试与不存在的目录交互，则会抛出`System.IO.DirectoryNotFoundException`。因此，如果您指定了一个尚未创建的目录，则需要先调用`Create()`方法，如下所示：

```csharp
// Bind to a nonexistent directory, then create it.
DirectoryInfo dir3 = new DirectoryInfo(@"C:\MyCode\Testing");
dir3.Create();
```

创建`DirectoryInfo`对象后，您可以使用从`FileSystemInfo`继承的任何属性来调查底层目录内容。要查看实际效果，请创建一个名为`DirectoryApp`的新控制台应用程序项目，并更新您的 C#文件以导入`System.IO`。使用以下新的静态方法更新您的`Program`类，该方法创建一个映射到`C:\Windows`的新`DirectoryInfo`对象（如果需要，请调整路径），并显示一些有趣的统计信息：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with Directory(Info) *****\n");
    ShowWindowsDirectoryInfo();
    Console.ReadLine();
  }

static void ShowWindowsDirectoryInfo()
  {
    // Dump directory information.
    DirectoryInfo dir = new DirectoryInfo(@"C:\Windows");
    Console.WriteLine("***** Directory Info *****");
    Console.WriteLine("FullName: {0}", dir.FullName);
    Console.WriteLine("Name: {0}", dir.Name);
    Console.WriteLine("Parent: {0}", dir.Parent);
    Console.WriteLine("Creation: {0}", dir.CreationTime);
    Console.WriteLine("Attributes: {0}", dir.Attributes);
    Console.WriteLine("Root: {0}", dir.Root);
    Console.WriteLine("**************************\n");
  }
}
```

虽然您的输出可能不同，但您应该看到类似于以下内容：

```
***** Fun with Directory(Info) *****

***** Directory Info *****
FullName: C:\Windows
Name: Windows
Parent:
Creation: 10/10/2015 10:22:32 PM
Attributes: Directory
Root: C:\
**************************
```

## 使用 `DirectoryInfo` 类型枚举文件

除了获取现有目录的基本详细信息外，您还可以扩展当前示例以使用`DirectoryInfo`类型的某些方法。首先，您可以使用`GetFiles()`方法获取位于`C:\Windows\Web\Wallpaper`目录中的所有`*.jpg`文件的信息。

![Image](img/image01664.jpeg) **注意** 如果您的机器没有`C:\Windows\Web\Wallpaper`目录，请修改此代码以读取您机器上某个目录中的文件（例如，从`C:\Windows`目录读取所有`*.bmp`文件）。

`GetFiles()`方法返回一个`FileInfo`对象数组，每个对象都公开特定文件的详细信息（您将在本章后面了解`FileInfo`类型的全部细节）。假设您有以下`Program`类的静态方法，并从`Main()`中调用它：

```csharp
static void DisplayImageFiles()
{
  DirectoryInfo dir = new DirectoryInfo(@"C:\Windows\Web\Wallpaper");
  // Get all files with a *.jpg extension.
  FileInfo[] imageFiles = dir.GetFiles("*.jpg", SearchOption.AllDirectories);

// How many were found?
  Console.WriteLine("Found {0} *.jpg files\n", imageFiles.Length);

// Now print out info for each file.
  foreach (FileInfo f in imageFiles)
  {
    Console.WriteLine("***************************");
    Console.WriteLine("File name: {0}", f.Name);
    Console.WriteLine("File size: {0}", f.Length);
    Console.WriteLine("Creation: {0}", f.CreationTime);
    Console.WriteLine("Attributes: {0}", f.Attributes);
    Console.WriteLine("***************************\n");
  }
}
```

请注意，在调用`GetFiles()`时指定了搜索选项；这样做是为了查找根目录的所有子目录。运行应用程序后，您将看到所有匹配搜索模式的文件列表。

## 使用 `DirectoryInfo` 类型创建子目录

您可以使用`DirectoryInfo.CreateSubdirectory()`方法以编程方式扩展目录结构。此方法可以在单个函数调用中创建单个子目录以及多个嵌套子目录。此方法演示了如何执行此操作，通过一些自定义子目录扩展`C:`驱动器的目录结构：

```csharp
static void ModifyAppDirectory()
{
  DirectoryInfo dir = new DirectoryInfo(@"C:\");

// Create \MyFolder off application directory.
  dir.CreateSubdirectory("MyFolder");

// Create \MyFolder2\Data off application directory.
  dir.CreateSubdirectory(@"MyFolder2\Data");
}
```

您不需要捕获`CreateSubdirectory()`方法的返回值，但您应该知道，成功执行后会返回一个表示新创建项的`DirectoryInfo`对象。考虑对先前方法的以下更新。请注意`DirectoryInfo`构造函数中的点表示法，它使您可以访问应用程序的安装点。

```csharp
static void ModifyAppDirectory()
{
  DirectoryInfo dir = new DirectoryInfo(".");

// Create \MyFolder off initial directory.
  dir.CreateSubdirectory("MyFolder");

// Capture returned DirectoryInfo object.
  DirectoryInfo myDataFolder = dir.CreateSubdirectory(@"MyFolder2\Data");

// Prints path to ..\MyFolder2\Data.
  Console.WriteLine("New Folder is: {0}", myDataFolder);
}
```

如果您从`Main()`内部调用此方法，并使用 Windows 资源管理器检查您的 Windows 目录，您将看到新的子目录已存在（参见图 20-2）。

![9781484213339_Fig20-02.jpg](img/image01786.jpeg)

图 20-2. 创建子目录

## 使用`Directory`类型

您已经了解了`DirectoryInfo`类型的使用；现在您准备了解`Directory`类型。在大多数情况下，`Directory`的静态成员模仿了`DirectoryInfo`定义的实例级成员提供的功能。但请记住，`Directory`的成员通常返回字符串数据，而不是强类型的`FileInfo`/`DirectoryInfo`对象。

现在让我们看看`Directory`类型的一些功能；这个最终的辅助函数显示当前计算机映射的所有驱动器的名称（使用`Directory.GetLogicalDrives()`方法），并使用静态的`Directory.Delete()`方法删除先前创建的`\MyFolder`和`\MyFolder2\Data`子目录。

```csharp
static void FunWithDirectoryType()
{
  // List all drives on current computer.
  string[] drives = Directory.GetLogicalDrives();
  Console.WriteLine("Here are your drives:");
  foreach (string s in drives)
    Console.WriteLine("--> {0} ", s);

// Delete what was created.
  Console.WriteLine("Press Enter to delete directories");
  Console.ReadLine();
  try
  {
    Directory.Delete(@"C:\MyFolder");

// The second parameter specifies whether you
    // wish to destroy any subdirectories.
    Directory.Delete(@"C:\MyFolder2", true);
  }
  catch (IOException e)
  {
    Console.WriteLine(e.Message);
  }
}
```

![Image](img/image01664.jpeg) **源代码** 您可以在`Chapter 20`子目录中找到`DirectoryApp`项目。

## 使用`DriveInfo`类类型

`System.IO`命名空间提供了一个名为`DriveInfo`的类。与`Directory.GetLogicalDrives()`类似，静态方法`DriveInfo.GetDrives()`允许你发现机器上驱动器的名称。然而，与`Directory.GetLogicalDrives()`不同的是，`DriveInfo`提供了许多其他详细信息（例如，驱动器类型、可用空间和卷标）。考虑以下定义在一个名为`DriveInfoApp`的新控制台应用程序项目中的`Program`类（不要忘记导入`System.IO`）：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with DriveInfo *****\n");

// Get info regarding all drives.
    DriveInfo[] myDrives = DriveInfo.GetDrives();
    // Now print drive stats.
    foreach(DriveInfo d in myDrives)
    {
      Console.WriteLine("Name: {0}", d.Name);
      Console.WriteLine("Type: {0}", d.DriveType);

// Check to see whether the drive is mounted.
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

至此，你已经研究了`Directory`、`DirectoryInfo`和`DriveInfo`类的一些核心行为。接下来，你将学习如何创建、打开、关闭和销毁填充给定目录的文件。

![Image](img/image01664.jpeg) **源代码** 你可以在第`20`章子目录中找到`DriveInfoApp`项目。

## 使用`FileInfo`类

如之前的`DirectoryApp`示例所示，`FileInfo`类允许你获取有关硬盘上现有文件的详细信息（例如，创建时间、大小和文件属性），并帮助创建、复制、移动和销毁文件。除了从`FileSystemInfo`继承的功能集之外，你还可以找到一些`FileInfo`类独有的核心成员，这些成员在表`20-4`中进行了描述。

表`20-4`. `FileInfo`核心成员

| 成员 | 含义 |
| --- | --- |
| `AppendText()` | 创建一个`StreamWriter`对象（稍后描述），用于将文本追加到文件 |
| `CopyTo()` | 将现有文件复制到新文件 |
| `Create()` | 创建一个新文件并返回一个`FileStream`对象（稍后描述）以与新创建的文件交互 |
| `CreateText()` | 创建一个`StreamWriter`对象，用于写入新的文本文件 |
| `Delete()` | 删除`FileInfo`实例所绑定的文件 |
| `Directory` | 获取父目录的实例 |
| `DirectoryName` | 获取父目录的完整路径 |
| `Length` | 获取当前文件的大小 |
| `MoveTo()` | 将指定文件移动到新位置，并提供指定新文件名的选项 |
| `Name` | 获取文件的名称 |
| `Open()` | 以各种读/写和共享权限打开文件 |
| `OpenRead()` | 创建一个只读的`FileStream`对象 |
| `OpenText()` | 创建一个`StreamReader`对象（稍后描述），用于从现有文本文件读取 |
| `OpenWrite()` | 创建一个只写的`FileStream`对象 |

请注意，`FileInfo`类的大多数方法都会返回一个特定的 I/O 中心对象（例如，`FileStream`和`StreamWriter`），这些对象允许你开始以各种格式向关联文件写入数据或从中读取数据。稍后你将查看这些类型；但是，在看到一个工作示例之前，你会发现使用`FileInfo`类类型检查获取文件句柄的各种方法会很有帮助。

### `FileInfo.Create()`方法

创建文件句柄的一种方法是使用`FileInfo.Create()`方法，如下所示：

```csharp
static void Main(string[] args)
{
  // Make a new file on the C drive.
  FileInfo f = new FileInfo(@"C:\Test.dat");
  FileStream fs = f.Create();

// Use the FileStream object...

// Close down file stream.
  fs.Close();
}
```

请注意，`FileInfo.Create()`方法返回一个`FileStream`对象，该对象公开了对底层文件的同步和异步写入/读取操作（稍后将详细介绍）。请注意，`FileInfo.Create()`返回的`FileStream`对象授予所有用户完全的读/写访问权限。

还要注意，在使用完当前的`FileStream`对象后，必须确保关闭句柄以释放底层非托管流资源。鉴于`FileStream`实现了`IDisposable`，你可以使用 C#的`using`作用域让编译器生成清理逻辑（有关详细信息，请参见第`8`章），如下所示：

## `FileInfo.Create()`方法

```csharp
static void Main(string[] args)
{
  // Defining a using scope for file I/O
  // types is ideal.
  FileInfo f = new FileInfo(@"C:\Test.dat");
  using (FileStream fs = f.Create())
  {
    // Use the FileStream object...
  }
}
```

### `FileInfo.Open()`方法

你可以使用`FileInfo.Open()`方法打开现有文件，也可以创建新文件，其精度远高于`FileInfo.Create()`。这是因为`Open()`通常需要多个参数来精确限定如何迭代要操作的文件。一旦`Open()`调用完成，你将返回一个`FileStream`对象。考虑以下逻辑：

```csharp
static void Main(string[] args)
{
  // Make a new file via FileInfo.Open().
  FileInfo f2 = new FileInfo(@"C:\Test2.dat");
  using(FileStream fs2 = f2.Open(FileMode.OpenOrCreate,
    FileAccess.ReadWrite, FileShare.None))
  {
    // Use the FileStream object...
  }
}
```

这个重载的`Open()`方法版本需要三个参数。`Open()`方法的第一个参数指定 I/O 请求的一般风格（例如，创建新文件、打开现有文件、追加到文件），你可以使用`FileMode`枚举（有关详细信息，请参见表 20-5）来指定，如下所示：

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

表 20-5. `FileMode`枚举的成员

| 成员 | 含义 |
| --- | --- |
| `CreateNew` | 通知操作系统创建一个新文件。如果文件已存在，则抛出`IOException`。 |
| `Create` | 通知操作系统创建一个新文件。如果文件已存在，它将被覆盖。 |
| `Open` | 打开一个现有文件。如果文件不存在，则抛出`FileNotFoundException`。 |
| `OpenOrCreate` | 如果文件存在则打开；否则，创建一个新文件。 |
| `Truncate` | 打开一个现有文件并将文件大小截断为 0 字节。 |
| `Append` | 打开一个文件，移动到文件末尾，并开始写入操作（你只能将此标志用于只写流）。如果文件不存在，则创建一个新文件。 |

`Open()`方法的第二个参数是`FileAccess`枚举的一个值，用于确定底层流的读/写行为，如下所示：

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

### `FileInfo.OpenRead()`和`FileInfo.OpenWrite()`方法

`FileInfo.Open()`方法允许你以灵活的方式获取文件句柄，但`FileInfo`类也提供了名为`OpenRead()`和`OpenWrite()`的成员。如你所想，这些方法返回一个配置好的只读或只写`FileStream`对象，无需提供各种枚举值。与`FileInfo.Create()`和`FileInfo.Open()`类似，`OpenRead()`和`OpenWrite()`返回一个`FileStream`对象（注意，以下代码假设你的`C:`驱动器上有名为`Test3.dat`和`Test4.dat`的文件）：

```csharp
static void Main(string[] args)
{
  // 获取一个具有只读权限的 FileStream 对象。
  FileInfo f3 = new FileInfo(@"C:\Test3.dat");
  using(FileStream readOnlyStream = f3.OpenRead())
  {
    // 使用 FileStream 对象...
  }

  // 现在获取一个具有只写权限的 FileStream 对象。
  FileInfo f4 = new FileInfo(@"C:\Test4.dat");
  using(FileStream writeOnlyStream = f4.OpenWrite())
  {
    // 使用 FileStream 对象...
  }
}
```

## `FileInfo.OpenText()`方法

`FileInfo`类型的另一个以打开为中心的成员是`OpenText()`。与`Create()`、`Open()`、`OpenRead()`或`OpenWrite()`不同，`OpenText()`方法返回的是`StreamReader`类型的实例，而不是`FileStream`类型。假设你的`C:`驱动器上有一个名为`boot.ini`的文件，以下代码片段让你能够访问其内容：

```csharp
static void Main(string[] args)
{
  // 获取一个 StreamReader 对象。
  FileInfo f5 = new FileInfo(@"C:\boot.ini");
  using(StreamReader sreader = f5.OpenText())
  {
    // 使用 StreamReader 对象...
  }
}
```

稍后你将看到，`StreamReader`类型提供了一种从底层文件读取字符数据的方法。

## `FileInfo.CreateText()`和`FileInfo.AppendText()`方法

目前感兴趣的另外两个`FileInfo`方法是`CreateText()`和`AppendText()`。两者都返回一个`StreamWriter`对象，如下所示：

```csharp
static void Main(string[] args)
{
  FileInfo f6 = new FileInfo(@"C:\Test6.txt");
  using(StreamWriter swriter = f6.CreateText())
  {
    // 使用 StreamWriter 对象...
  }

  FileInfo f7 = new FileInfo(@"C:\FinalTest.txt");
  using(StreamWriter swriterAppend = f7.AppendText())
  {
    // 使用 StreamWriter 对象...
  }
}
```

正如你可能猜到的，`StreamWriter`类型提供了一种向底层文件写入字符数据的方法。

## 使用`File`类型

`File`类型使用几个静态成员提供与`FileInfo`类型几乎相同的功能。与`FileInfo`一样，`File`提供了`AppendText()`、`Create()`、`CreateText()`、`Open()`、`OpenRead()`、`OpenWrite()`和`OpenText()`方法。在许多情况下，你可以互换使用`File`和`FileInfo`类型。为了实际演示这一点，你可以通过改用`File`类型来简化之前的每个`FileStream`示例，如下所示：

## 其他以文件为中心的成员

`File`类型还支持一些成员，如表 20-6 所示，这些成员可以极大地简化文本数据的读写过程。

**表 20-6. `File`类型的方法**

| 方法 | 含义 |
| --- | --- |
| `ReadAllBytes()` | 打开指定文件，将二进制数据作为字节数组返回，然后关闭文件 |
| `ReadAllLines()` | 打开指定文件，将字符数据作为字符串数组返回，然后关闭文件 |
| `ReadAllText()` | 打开指定文件，将字符数据作为`System.String`返回，然后关闭文件 |
| `WriteAllBytes()` | 打开指定文件，写入字节数组，然后关闭文件 |
| `WriteAllLines()` | 打开指定文件，写入字符串数组，然后关闭文件 |
| `WriteAllText()` | 打开指定文件，从指定字符串写入字符数据，然后关闭文件 |

你可以使用`File`类型的这些方法，仅用几行代码就能读取和写入批量数据。更棒的是，这些成员中的每一个都会自动关闭底层文件句柄。例如，以下控制台程序（名为`SimpleFileIO`）以最少的麻烦将字符串数据持久化到`C:`驱动器上的一个新文件中（并将其读入内存）（此示例假设你已导入`System.IO`）：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 使用 File 类型进行简单 I/O *****\n");
    string[] myTasks = {
      "修理浴室水槽", "给 Dave 打电话",
      "给爸妈打电话", "玩 Xbox One"};

    // 将所有数据写入 C 盘上的文件。
    File.WriteAllLines(@"C:\tasks.txt", myTasks);

    // 全部读回并打印出来。
    foreach (string task in File.ReadAllLines(@"C:\tasks.txt"))
    {
      Console.WriteLine("待办事项: {0}", task);
    }
    Console.ReadLine();
  }
}
```

这里的经验是，当你想要快速获取文件句柄时，`File`类型可以为你节省一些按键操作。然而，首先创建一个`FileInfo`对象的一个好处是，你可以使用抽象`FileSystemInfo`基类的成员来调查该文件。

![Image](img/image01664.jpeg) **源代码** 你可以在第 20 章子目录中找到`SimpleFileIO`项目。

## 抽象流类

至此，你已经看到了许多获取`FileStream`、`StreamReader`和`StreamWriter`对象的方法，但尚未使用这些类型从文件读取数据或向文件写入数据。要理解如何做到这一点，你需要熟悉*流*的概念。在 I/O 操作的世界中，*流*表示在源和目标之间流动的数据块。流提供了一种与*字节序列*交互的通用方式，无论存储或显示这些字节的设备（例如，文件、网络连接或打印机）是什么类型。

抽象`System.IO.Stream`类定义了多个成员，这些成员提供对存储介质（例如，底层文件或内存位置）的同步和异步交互的支持。

![Image](img/image01664.jpeg) **注意** 流的概念并不仅限于文件 I/O。可以肯定的是，.NET 库提供了对网络、内存位置和其他以流为中心的抽象概念的流访问。

再次强调，`Stream`的后代将数据表示为原始的字节流；因此，直接处理原始流可能相当晦涩。一些`Stream`派生类型支持*查找*，这指的是获取和调整流中当前位置的过程。表 20-7 通过描述`Stream`类的核心成员，帮助你理解其提供的功能。

**表 20-7. 抽象`Stream`成员**

| 成员 | 含义 |
| --- | --- |
| `CanRead` `CanWrite` `CanSeek` | 确定当前流是否支持读取、查找和/或写入。 |
| `Close()` | 关闭当前流并释放与之关联的所有资源（如套接字和文件句柄）。在内部，此方法是 `Dispose()` 方法的别名；因此，关闭流在功能上等同于释放流。 |
| `Flush()` | 使用缓冲区的当前状态更新底层数据源或存储库，然后清除缓冲区。如果流未实现缓冲区，则此方法不执行任何操作。 |
| `Length` | 返回流的长度（以字节为单位）。 |
| `Position` | 确定当前流中的位置。 |
| `Read()` `ReadByte()` `ReadAsync()` | 从当前流中读取一个字节序列（或单个字节），并将流中的当前位置向前移动读取的字节数。 |
| `Seek()` | 设置当前流中的位置。 |
| `SetLength()` | 设置当前流的长度。 |
| `Write()` `WriteByte()` `WriteAsync()` | 向当前流中写入一个字节序列（或单个字节），并将此流中的当前位置向前移动写入的字节数。 |

## 使用 FileStreams

`FileStream`类以适合基于文件的流的方式，为抽象的`Stream`成员提供了实现。它是一个相当原始的流；只能读取或写入单个字节或字节数组。但是，您通常不需要直接与`FileStream`类型的成员交互。相反，您可能会使用各种流包装器，这些包装器使得处理文本数据或 .NET 类型更加容易。尽管如此，亲自尝试`FileStream`类型的同步读/写功能对您会很有帮助。

假设您有一个名为`FileStreamApp`的新控制台应用程序项目（并确保`System.IO`和`System.Text`已导入到您的初始 C# 代码文件中）。您的目标是将一条简单的文本消息写入一个名为`myMessage.dat`的新文件。但是，鉴于`FileStream`只能操作原始字节，您需要将`System.String`类型编码为相应的字节数组。幸运的是，`System.Text`命名空间定义了一个名为`Encoding`的类型，它提供了将字符串编码为字节数组（或从字节数组解码）的成员（有关`Encoding`类型的更多详细信息，请查看 .NET Framework SDK 文档）。

编码后，使用`FileStream.Write()`方法将字节数组持久化到文件中。要将字节读回内存，您必须重置流的内部位置（使用`Position`属性）并调用`ReadByte()`方法。最后，将原始字节数组和解码后的字符串显示到控制台。以下是完整的`Main()`方法：

```csharp
static void Main(string[] args)
{
  // 通过 File.Create() 获取 FileStream 对象。
  using(FileStream fs = File.Create(@"C:\Test.dat"))
  {}

  // 通过 File.Open() 获取 FileStream 对象。
  using(FileStream fs2 = File.Open(@"C:\Test2.dat",
    FileMode.OpenOrCreate,
    FileAccess.ReadWrite, FileShare.None))
  {}

  // 获取一个具有只读权限的 FileStream 对象。
  using(FileStream readOnlyStream = File.OpenRead(@"Test3.dat"))
  {}

  // 获取一个具有只写权限的 FileStream 对象。
  using(FileStream writeOnlyStream = File.OpenWrite(@"Test4.dat"))
  {}

  // 获取一个 StreamReader 对象。
  using(StreamReader sreader = File.OpenText(@"C:\boot.ini"))
  {}

  // 获取一些 StreamWriter 对象。
  using(StreamWriter swriter = File.CreateText(@"C:\Test6.txt"))
  {}

  using(StreamWriter swriterAppend = File.AppendText(@"C:\FinalTest.txt"))
  {}
}
```

# 使用 StreamWriters 和 StreamReaders

```csharp
// 不要忘记导入 System.Text 和 System.IO 命名空间。
static void Main(string[] args)
{
  Console.WriteLine("***** 使用 FileStreams 的乐趣 *****\n");

  // 获取一个 FileStream 对象。
  using(FileStream fStream = File.Open(@"C:\myMessage.dat",
    FileMode.Create))
  {
    // 将字符串编码为字节数组。
    string msg = "Hello!";
    byte[] msgAsByteArray = Encoding.Default.GetBytes(msg);

    // 将 byte[] 写入文件。
    fStream.Write(msgAsByteArray, 0, msgAsByteArray.Length);

    // 重置流的内部位置。
    fStream.Position = 0;

    // 从文件中读取类型并显示到控制台。
    Console.Write("您的消息作为字节数组: ");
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
}
```

此示例将数据填充到文件中，但也凸显了直接使用 `FileStream` 类型的主要缺点：它要求操作原始字节。其他派生自 `Stream` 的类型也以类似方式工作。例如，如果您想将一系列字节写入内存区域，可以分配一个 `MemoryStream`。同样，如果您想通过网络连接推送字节数组，可以使用 `NetworkStream` 类（位于 `System.Net.Sockets` 命名空间中）。

如前所述，`System.IO` 命名空间提供了几个读取器和写入器类型，它们封装了使用派生自 `Stream` 的类型的细节。

![Image](img/image01664.jpeg) **源代码** 您可以在 `第 20 章` 子目录中找到 `FileStreamApp` 项目。

每当您需要读取或写入基于字符的数据（例如字符串）时，`StreamWriter` 和 `StreamReader` 类就非常有用。这两种类型默认使用 Unicode 字符；但是，您可以通过提供正确配置的 `System.Text.Encoding` 对象引用来更改此设置。为简单起见，假设默认的 Unicode 编码满足要求。

`StreamReader` 派生自一个名为 `TextReader` 的抽象类型，相关的 `StringReader` 类型也是如此（本章稍后讨论）。`TextReader` 基类为其每个派生类提供了一组有限的功能；具体来说，它提供了读取和查看字符流的能力。

`StreamWriter` 类型（以及您将在本章后面学习的 `StringWriter`）派生自一个名为 `TextWriter` 的抽象基类。该类定义了允许派生类型将文本数据写入给定字符流的成员。

为了帮助您理解 `StreamWriter` 和 `StringWriter` 类的核心写入功能，表 20-8 描述了抽象 `TextWriter` 基类的核心成员。

表 20-8. `TextWriter` 的核心成员

| 成员 | 含义 |
| --- | --- |
| `Close()` | 此方法关闭写入器并释放所有关联资源。在此过程中，缓冲区会自动刷新（同样，此成员在功能上等同于调用 `Dispose()` 方法）。 |
| `Flush()` | 此方法清除当前写入器的所有缓冲区，并将所有缓冲数据写入底层设备；但是，它不会关闭写入器。 |
| `NewLine` | 此属性指示派生写入器类的换行常量。Windows 操作系统的默认行终止符是回车符，后跟换行符（`\r\n`）。 |
| `Write()` `WriteAsync()` | 此重载方法将数据写入文本流，不带换行常量。 |
| `WriteLine()` `WriteLineAsync()` | 此重载方法将数据写入文本流，并带换行常量。 |

![Image](img/image01664.jpeg) **注意** `TextWriter` 类的最后两个成员可能看起来很熟悉。如果您还记得，`System.Console` 类型具有 `Write()` 和 `WriteLine()` 成员，它们将文本数据推送到标准输出设备。实际上，`Console.In` 属性包装了一个 `TextReader`，而 `Console.Out` 属性包装了一个 `TextWriter`。

派生的 `StreamWriter` 类为 `Write()`、`Close()` 和 `Flush()` 方法提供了适当的实现，并定义了额外的 `AutoFlush` 属性。当设置为 `true` 时，此属性会强制 `StreamWriter` 在每次执行写入操作时刷新所有数据。请注意，如果您在完成使用 `StreamWriter` 写入时始终调用 `Close()`，则将 `AutoFlush` 设置为 `false` 可以获得更好的性能。

## 写入文本文件