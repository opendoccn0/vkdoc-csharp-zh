# 10. 文件 I/O 操作

在开发应用程序时，与文件交互是一项常见任务。有时你需要将某些信息存储到文件中，并以不同的格式（例如二进制或文本）存储这些信息，或者你需要通过网络发送或访问某些数据。在这些场景中，.NET 框架提供了相应的类来处理它们。

本章将介绍用于与文件系统交互的主要概念，并帮助你理解以下内容的工作原理：

1. 驱动器和目录
2. 文件和流
3. 与远程文件的交互
4. 异步文件 I/O

.NET 框架提供了用于与文件 I/O 交互的类，这些类可以在 `System.IO` 命名空间中找到。该命名空间是专用于基于文件和基于内存的输入输出服务的基础类的集合。

## 使用驱动器

在处理文件系统时，了解驱动器或存储设备非常重要。.NET 框架提供了一个类（`DriveInfo`）来与存储介质（可能是硬盘驱动器或任何其他存储设备，例如可移动磁盘）进行交互。该类提供有关驱动器的信息，例如驱动器的名称、大小和可用空间。你还可以了解哪些驱动器可用以及它们的类型。

清单 10-1 展示了如何与驱动器交互并获取相关信息。

**代码片段**

```
//获取驱动器
DriveInfo info = new DriveInfo(@"C:\");
Console.WriteLine("名称是："+info.Name);
Console.WriteLine("驱动器类型是："+info.DriveType);
清单 10-1.
单个驱动器信息
```

**解释**

`DriveInfo` 是 .NET 在 `System.IO` 中提供的一个类，用于与驱动器交互。在 `DriveInfo` 的构造函数中，传入驱动器名称，然后就可以访问其信息，如清单 10-1 所示。

你还可以使用 `GetDrives()` 方法（`DriveInfo` 类的静态方法）获取所有驱动器并获取它们的详细信息。清单 10-2 展示了 `GetDrives()` 方法的使用。

**代码片段**

```
//获取所有驱动器
DriveInfo[] driveInfo = DriveInfo.GetDrives();
foreach (var info in driveInfo)
{
Console.WriteLine("名称是：" + info.Name);
Console.WriteLine("驱动器类型是：" + info.DriveType);
Console.WriteLine("********************");
}
清单 10-2.
所有驱动器信息
```

## 使用目录

驱动器包含目录和文件。为了处理它们，可以使用 `DirectoryInfo` 或 `Directory`（静态类）。这两个类都可以用来访问目录结构。你可以使用这些类访问所有文件夹的文件（或子文件夹），以及文件夹或子文件夹中的特定文件。你还可以使用这些类创建新文件夹或目录，并执行其他与文件夹相关的操作。

### Directory 和 DirectoryInfo

`Directory` 类是一个执行单个操作的静态类。它通常用于执行单一任务，例如仅创建一个文件夹。在这种情况下，推荐使用它。

`DirectoryInfo` 是一个执行多个操作的非静态类。它通常用于执行多个操作/任务，例如创建文件夹，然后创建子文件夹，或移动它们，或从该文件夹获取文件。在这种情况下，推荐使用它。

清单 10-3 展示了如何使用这两个类创建一个新文件夹。

**代码片段**

```
//使用 Directory 类创建新目录/文件夹
DirectoryInfo directory = Directory.CreateDirectory("Directory 文件夹");
//使用 DirectoryInfo 类创建新目录/文件夹
DirectoryInfo directoryInfo = new DirectoryInfo("DirectoryInfo 文件夹");
directoryInfo.Create();
清单 10-3.
创建目录
```

**解释**

如代码所示，你只需在 `Directory` 类的 `CreateDirectory()` 方法中，将包含文件夹名称的完整路径作为参数传入。一个名为“Directory 文件夹”的新目录或文件夹将被创建。（如你所见，这里只提供了文件夹名称，即当未提供路径时，默认情况下该文件夹将在你当前工作目录中创建）。新创建的目录会返回一个 `DirectoryInfo` 对象，你可以使用 `DirectoryInfo` 类提供的方法对该新创建的文件夹执行进一步操作，例如 `Exist()` 方法（检查文件夹是否存在）、`Delete()` 方法（删除文件夹）或 `CreateSubdirectory()` 方法（创建子目录）。

代码还展示了通过 `DirectoryInfo` 类创建文件夹的方法。在 `DirectoryInfo` 的构造函数中提供文件夹名称或包含文件夹名称的路径，它将捕获要创建文件夹的路径，然后调用其对象的方法：执行 `Create()`，一个名为“DirectoryInfo 文件夹”的新文件夹将被创建。创建后，你可以对新创建的文件夹执行操作。

清单 10-4 展示了如何检查已创建文件夹是否存在。

**代码片段**

```
//使用 Directory 类检查已创建的目录/文件夹是否存在
if(Directory.Exists("Directory 文件夹"))
{
Console.WriteLine("Directory 文件夹存在");
}
//使用 DirectoryInfo 类检查已创建的目录/文件夹是否存在
if (directoryInfo.Exists)
{
Console.WriteLine("DirectoryInfo 文件夹存在");
}
清单 10-4.
检查特定目录是否存在
```

**解释**

如代码所示，如果使用 `Directory` 类，你必须显式提供文件夹的路径来执行任何操作；但当使用 `DirectoryInfo` 类时，你只需调用其属性或函数，因为 `DirectoryInfo` 的对象已经知道文件夹的位置或名称。

你也可以使用 `Delete()` 方法删除文件夹，但如果找不到该目录，你将遇到以下异常：`DirectoryNotFoundException`。

将目录从一个位置移动到另一个位置也是一项常见任务。清单 10-5 展示了如何使用 `Directory` 和 `DirectoryInfo` 类移动文件夹。

**代码片段**

```
//使用 Directory 类
Directory.Move("Directory 文件夹", "../Moved Directory 文件夹");
//使用 DirectoryInfo 类
directoryInfo.MoveTo("../Moved DirectoryInfo 文件夹");
清单 10-5.
将目录从一个位置移动到另一个位置
```

**解释**

`Move()` 方法与 `Directory` 类（静态类）一起使用，而 `MoveTo()` 方法与 `DirectoryInfo` 类一起使用。`Move()` 方法要求你知道源目录路径和目标目录路径，而 `MoveTo()` 方法仅需要目标目录路径，因为 `DirectoryInfo` 对象已经包含了源目录路径的引用。

**注意**

## 处理目录与文件

在处理庞大的目录结构时，应使用 `EnumerateDirectories()` 方法而非 `GetDirectories()` 方法来获取目录，因为 `EnumerateDirectories()` 在目录完全检索完毕之前就会开始枚举（即**延迟加载**或**延迟执行**）；而在 `GetDirectories()` 的情况下，代码必须等到所有目录列表检索完成后才能继续执行（即**即时执行**）。

## 处理文件

正如 `Directory` 和 `DirectoryInfo` 类允许你与文件夹结构交互一样，`File` 和 `FileInfo` 类允许你与文件交互，例如创建文件、删除文件、检查文件是否存在，或使用 `File` 或 `FileInfo` 类提供的操作或属性。

`Directory` 或 `DirectoryInfo` 类也用于获取特定文件夹或其子文件夹中的所有文件，或获取特定类型（如图片）的文件；而 `File` 或 `FileInfo` 类则用于访问这些文件的信息或对其执行操作。

清单 10-6 展示了如何使用这些类从文件夹/目录中获取所有文件：

**代码片段**

```
//使用 Directory 类从特定目录获取文件
string[] fileNames= Directory.GetFiles("Directory Folder");
foreach (var name in fileNames)
{
Console.WriteLine("Name is:{0}",name);
}
//使用 DirectoryInfo 类从特定目录获取文件
DirectoryInfo directoryInfo = new DirectoryInfo("DirectoryInfo Folder");
FileInfo[] files= directoryInfo.GetFiles();
foreach (var file in files)
{
Console.WriteLine("Name is:{0}",file.Name);
Console.WriteLine("Directory Name:{1}",file.DirectoryName);
}
清单 10-6.
从特定文件夹获取所有文件
```

`GetFiles()` 方法是一个重载方法，你可以根据需要使用它。

注意

`Directory` 类只会返回指定目录中的文件名，而 `DirectoryInfo` 则会返回一个 `FileInfo`（类）对象，你可以对该对象执行与文件相关的操作。

### File 和 FileInfo

与 `Directory` 和 `DirectoryInfo` 类类似，.NET 也提供了 `File` 和 `FileInfo` 类，它们具有相同的工作上下文，但用于与文件交互。

清单 10-7 展示了在特定文件上执行的一些操作。

代码片段

```
//使用 File（静态类）在当前位置创建一个名为 "File" 的文件
File.Create("File.txt").Close();
//向名为 "File" 的文件写入内容
File.WriteAllText("File.txt", "This is file created by File Class");
//读取名为 "File" 的文件
string fileContent= File.ReadAllText("File.txt");
Console.WriteLine(fileContent);
//将 "File" 从当前位置复制到新位置（上一级文件夹）
File.Copy("File.txt", "../Copied File.txt");
//使用 FileInfo 类在当前位置创建一个名为 "FileInfo" 的文件
FileInfo info = new FileInfo("FileInfo.txt");
info.Create();
//将 "FileInfo" 从当前位置移动到新位置（上一级文件夹）
info.MoveTo("../Moved FileInfo.txt");
清单 10-7.
在特定文件上执行的一些任务
```

正如你在第一行代码中注意到的，`Create()` 方法前面调用了 `Close()` 方法。这是因为 `File`（静态类）执行的是单一操作，在本例中是创建文件，并且在创建文件后，你必须先关闭文件才能对其执行其他操作。这就是为什么在创建后调用 `Close()`：以便后续可以写入文件。

这些对文件执行的操作与对目录执行的操作非常相似。当你希望在一个位置保留一份副本，并在新位置保留另一份或多份副本时，应使用 `Copy`/`CopyTo`（`File`/`FileInfo` 的方法）；而当你不想在原始位置保留副本，只想将其复制到新位置时，则应使用 `Move`/`MoveTo`（`File`/`FileInfo` 的方法）。这类似于剪切和粘贴的行为。

当你需要更新文件的内容或更改已创建文件的内容时，可以使用 `File` 和 `FileInfo` 类提供的 `AppendText()` 方法。

基本上，有两种不同的创建文件的方法。详细说明如下：

1.  `Create()`：创建或覆盖参数中指定路径的文件，并返回 `FileStream` 对象。  

2.  `CreateText()`：创建或打开一个文件用于写入，并返回 `StreamWriter` 对象。

## 处理流

`Stream` 是一个用于写入和读取字节的抽象类，用于文件 I/O 操作。在处理文件时，了解 `Stream` 非常重要，因为文件是以字节序列的形式存储在计算机硬盘或 DVD 上的。通过网络通信时，文件也是以字节序列的形式传输的。此外，它也是以字节序列的形式存储在内存中的。

`Stream` 有三个主要任务：

1.  写入：写入是指将对象或数据转换为字节，然后将其存储在内存或文件中，或者通过网络发送。  

2.  读取：读取是指读取字节并将其转换为有意义的内容，例如文本，或将其反序列化为对象。  

3.  定位：定位是指查询光标的当前位置并移动它。并非所有流都支持定位，例如，你无法在通过网络发送的字节流中向前或向后移动。  

`Stream` 有以下类型：

1.  `FileStream`  

2.  `MemoryStream`  

3.  `BufferedStream`  

4.  `NetworkStream`  

5.  `CryptoStream`  

`Stream` 为你提供了不同类型的操作，例如创建、读取和定位等。

### FileStream

`FileStream` 派生自抽象类 `Stream`，主要用于在文件中写入和读取字节。

#### 将 FileStream 与 File/FileInfo 类一起使用

清单 10-8 展示了当你与 `File` 类交互时，如何使用 `FileStream` 向文件写入内容。

代码片段

```
FileStream fileStream = File.Create("File.txt");
string content = "This is file content";
byte[] contentInBytes = Encoding.UTF8.GetBytes(content);
fileStream.Write(contentInBytes,0,contentInBytes.Length);
fileStream.Close();
清单 10-8.
将 FileStream 与 File 结合使用向文件写入内容
```

说明

基本上，当你使用 `File` 或 `FileInfo` 类创建文件时，它会返回一个 `FileStream` 或 `StreamWriter` 或其他 `Stream`（字节序列）类型的对象，因为文件是以字节形式存储或传输的。获取文件的流之后，你可以根据 `Stream` 的类型对文件执行相应的操作。如本例所示，`File.Create()` 返回一个 `FileStream` 对象，因此你可以进一步对创建的文件执行 `FileStream` 的操作。

如前所述，`Stream` 基于字节工作；因此，要向文件写入内容，你需要将内容转换为字节形式，然后使用 `FileStream` 的 `Write()` 方法写入文件。

`Write()` 方法接受三个参数：要写入的内容的字节数组、写入的起始位置和结束位置。

在处理文件时，释放资源非常重要，如文件代码所示；必须调用 `Close()` 方法来释放文件资源，以便后续可以对文件执行其他操作。如果不释放资源，你将收到类似“文件正在被另一个进程打开/使用”的异常。你也可以使用 `using` 块来释放资源。

注意

将字符转换为字节以及将字节转换回字符的过程称为编码和解码。

### 使用 FileStream 类

`FileStream` 类用于在文件中创建和写入内容。

#### 语法

```
FileStream = new FileStream(,,,)
```

#### 说明

`FileStream` 有一些需要解释的参数。以下细节说明了 `FileStream` 接受的参数：

**表 10-1. FileStream 参数**

| 参数 | 描述 |

| --- | --- |

| `File_Name` | `File_Name` 是要执行操作的文件名称。 |

| `FileMode` | `FileMode` 是一个枚举，提供了打开文件的不同方法： <br> 1. `Append`：如果文件不存在则创建文件；如果文件存在，则将光标置于文件末尾。 <br> 2. `Create`：创建一个新文件，如果文件已存在，则会覆盖它。 <br> 3. `CreateNew`：创建一个新文件，如果文件已存在，则会抛出异常。 <br> 4. `Open`：打开文件。 <br> 5. `OpenOrCreate`：打开现有文件；如果未找到，则创建一个新文件。 <br> 6. `Truncate`：打开现有文件并将其大小截断为零字节。 |

| `FileAccess` | `FileAccess` 是一个枚举，提供了访问文件的不同方法： <br> 1. `Read`：表示文件仅有读取权限。 <br> 2. `ReadWrite`：表示文件具有读写权限。 <br> 3. `Write`：表示文件仅有写入权限。 |

| `FileShare` | `FileShare` 是一个枚举，提供了不同的方法： <br> 1. `Delete`：允许后续删除文件。 <br> 2. `Inheritable`：允许文件处理子进程继承。 <br> 3. `None`：禁止共享文件。文件在被另一个进程访问前必须关闭。 <br> 4. `Read`：允许读取文件。 <br> 5. `ReadWrite`：允许读写文件。 <br> 6. `Write`：允许写入文件。 |

清单 10-9 展示了如何使用 `FileStream` 类将数据写入文件。

##### 代码片段

```
FileStream fileStream = new FileStream("File.txt", FileMode.Create, FileAccess.Write, FileShare.Write);
string content = "This is file content";
byte[] contentInBytes = Encoding.UTF8.GetBytes(content);
fileStream.Write(contentInBytes, 0, contentInBytes.Length);
fileStream.Close();
清单 10-9.
使用 FileStream 写入文件
```

### MemoryStream

`MemoryStream` 派生自抽象类 `Stream`；它主要用于从内存中写入和读取字节。清单 10-10 展示了如何从 `MemoryStream` 进行写入和读取。

##### 代码片段

```
MemoryStream memoryStream = new MemoryStream();
string content = "This is file content";
byte[] contentInBytes = Encoding.UTF8.GetBytes(content);
//写入文件
memoryStream.Write(contentInBytes, 0, contentInBytes.Length);
//将位置设置到流的开头
memoryStream.Seek(0, SeekOrigin.Begin);
//从文件读取
byte[] readContent = new byte[memoryStream.Length];
int count = memoryStream.Read(readContent, 0, readContent.Length);
for (int i = count; i < memoryStream.Length; i++)
{
    readContent[i] = Convert.ToByte(memoryStream.ReadByte());
}
string result = Encoding.UTF8.GetString(readContent);
Console.WriteLine(result);
清单 10-10.
使用 MemoryStream
```

### BufferedStream

缓冲区是内存中用于缓存数据的一块字节区域。`BufferedStream` 需要一个流来进行缓冲。清单 10-11 展示了如何使用 `BufferedStream` 从缓冲区进行写入和读取。

##### 代码片段

```
FileStream fileStream = File.Create("Sample.txt");
BufferedStream memoryStream = new BufferedStream(fileStream);
string content = "This is file content";
byte[] contentInBytes = Encoding.UTF8.GetBytes(content);
//写入文件
memoryStream.Write(contentInBytes, 0, contentInBytes.Length);
//将位置设置到流的开头
memoryStream.Seek(0, SeekOrigin.Begin);
//从文件读取
byte[] readContent = new byte[memoryStream.Length];
int count = memoryStream.Read(readContent, 0, readContent.Length);
for (int i = count; i < memoryStream.Length; i++)
{
    readContent[i] = Convert.ToByte(memoryStream.ReadByte());
}
string result = Encoding.UTF8.GetString(readContent);
Console.WriteLine(result);
清单 10-11.
使用缓冲流
```

**注意：** `NetworkStream` 和 `CryptoStream` 也很常见。建议也探索它们，但这些不在考试 70-483 范围内。

## 使用文件读取器和写入器

为了将字节转换为可读形式，或者以字节或字符串形式写入或读取值，.NET 在这种情况下提供了以下类。为此，我们有：

1. `StringReader` 和 `StringWriter`

2. `BinaryReader` 和 `BinaryWriter`

3. `StreamReader` 和 `StreamWriter`

### StringReader 和 StringWriter

这些类用于从字符串中读取字符以及向字符串中写入字符。清单 10-12 展示了 `StringReader` 和 `StringWriter` 的用法。

##### 代码片段

```
//写入字符串或字符
StringWriter stringWriter = new StringWriter();
stringWriter.Write("String Writer example");
stringWriter.Write(" Append Text");
Console.WriteLine(stringWriter.ToString());
//读取字符串
StringReader stringReader = new StringReader("String Reader Example");
Console.WriteLine(stringReader.ReadLine());
清单 10-12.
StringReader 和 StringWriter
```

### BinaryReader 和 BinaryWriter

这些类用于以二进制值的形式读取和写入值。清单 10-13 展示了 `BinaryReader` 和 `BinaryWriter` 的示例。

##### 代码片段

```
//将数据类型值作为二进制值写入 Sample.dat 文件
FileStream file = File.Create("Sample.dat");
BinaryWriter binaryWriter = new BinaryWriter(file);
binaryWriter.Write("String Value");
binaryWriter.Write('A');
binaryWriter.Write(true);
binaryWriter.Close();
//从 Sample.dat 读取二进制值作为相应数据类型的值
FileStream fileToOpen = File.Open("Sample.dat", FileMode.Open);
BinaryReader binaryReader = new BinaryReader(fileToOpen);
Console.WriteLine(binaryReader.ReadString());
Console.WriteLine(binaryReader.ReadChar());
Console.WriteLine(binaryReader.ReadBoolean());
清单 10-13.
BinaryReader 和 BinaryWriter
```

#### 说明

`BinaryReader` 具有读取特定数据类型值的方法。例如，如果存在二进制形式的字符串值，则使用 `ReadString()` 方法，依此类推；但如果不存在以二进制形式写入的值而您想要读取它，则会抛出异常。此外，按照写入值的顺序进行读取也很重要。

### StreamReader 和 StreamWriter

`StreamWriter` 派生自 `TextWriter` 类；它用于将字符写入流。`StreamReader` 派生自 `TextReader` 类；它用于读取字节或字符串。清单 10-14 展示了 `StreamReader` 和 `StreamWriter` 的示例。

##### 代码片段

```
StreamWriter streamWriter = new StreamWriter("Sample.txt");
streamWriter.Write('A');
StreamReader streamReader = new StreamReader("Sample.txt");
Console.WriteLine(streamReader.ReadLine());
清单 10-14.
StreamReader 和 StreamWriter
```

## 网络通信

`System.Net` 命名空间为应用程序通过网络进行通信提供了支持。通常，你会使用该命名空间中的 `WebRequest` 和 `WebResponse` 类。这两个类都是抽象类，用于通过网络进行通信。`System.Net` 命名空间还提供了特定的实现类，这些类取决于通信所使用的协议。例如，当你使用 HTTP 协议时，会用到 `HttpWebRequest` 类和 `HttpWebResponse` 类。

通常，我们使用 `WebRequest` 类发送信息请求，使用 `WebResponse` 类接收所请求信息的响应。

清单 10-15 展示了如何在网络通信中使用这些类。

代码片段

```
WebRequest request = WebRequest.Create("http://www.apress.com");
WebResponse response = request.GetResponse();
StreamReader reader = new StreamReader(response.GetResponseStream());
string result = reader.ReadToEnd();
Console.WriteLine(result);
response.Close();
清单 10-15.
WebRequest 和 WebResponse
```

解释

`WebRequest` 通过 `Create()` 方法（`WebRequest` 类的静态方法）创建，该方法接受字符串或 `Uri` 格式的请求地址。`WebResponse` 与 `WebRequest` 相关联，因此它通过 `GetResponse()` 方法获取所请求信息或数据的响应。

`WebRequest` 的 `Create()` 方法会检查地址并选择正确的协议实现。在代码中，我们传递了 `http://www.apress.com`，因此它会选择 HTTP 协议并返回 `HttpWebRequest`。你还可以使用 `WebRequest` 的方法或属性对其执行进一步操作。

获取响应后，使用 `StreamReader` 以流的形式获取响应，以便进行读取。

## 使用异步文件 I/O

文件的读取和写入可能是一项耗时的任务，你需要等待很长时间才能完成操作。本章中的代码称为同步代码。代码逐行执行，并且通常会等待任务结束。这种等待可能会长到让用户感到厌烦，并对用户体验产生严重影响。

例如，在桌面应用程序中，有一个主线程负责所有任务，即更新 UI 和处理其他任务。如果你有一个需要长时间处理的任务（例如，等待网络流响应或从互联网读取文件），那么主线程将忙于处理该任务，同时应用程序的 UI 将卡住且无响应，这会给用户带来糟糕的体验。在这种情况下，此类长时间运行的任务应在另一个线程中处理，这样主线程就不会繁忙，应用程序也能保持响应。这样，你的代码将以异步方式执行。

注意

同步和异步代码的详细信息将在第 8 章中讨论。

### 文件 I/O 中的 Async 和 Await

`Async` (`async`) 和 `Await` (`await`) 是 .NET Framework 在 C# 5.0 中提供的关键字。它们告诉编译器以异步方式执行代码。

根据 MSDN 的说法：

*   一个 `Async` 方法在其名称中包含 `async`，例如 `ReadAsync`、`WriteAsync`、`ReadLineAsync` 和 `ReadToEndAsync` 等。这些异步方法在流类（如 `Stream`、`FileStream`、`MemoryStream`）以及用于从流中读取或向流中写入的类（如 `TextReader` 和 `TextWriter`）上实现。

清单 10-16 展示了如何异步写入和读取文件。

代码片段

```
//写入文件
FileStream file = File.Create("Sample.txt");
StreamWriter writer = new StreamWriter(file);
await writer.WriteAsync("异步写入的数据");
writer.Close();
//从文件读取
FileStream readFile = File.Open("Sample.txt", FileMode.Open);
StreamReader reader = new StreamReader(readFile);
string result = await reader.ReadToEndAsync();
Console.WriteLine(result);
清单 10-16.
异步文件 I/O
```

注意

你可以通过以下链接找到更多关于“使用异步文件 I/O”的信息：[`https://msdn.microsoft.com/en-us/library/kztecsys(v=vs.110).aspx`](https://msdn.microsoft.com/en-us/library/kztecsys(v=vs.110).aspx)

## 总结

1.  `DriveInfo` 类支持你与驱动器进行交互。

2.  C# 提供了 `Directory` 和 `DirectoryInfo` 类来与目录进行交互。`Directory` 类是静态的，适用于单个操作，而 `DirectoryInfo` 适用于多个操作。

3.  `File` 和 `FileInfo`：这两个类都用于与文件进行交互。`File` 类是静态的，适用于对文件执行单个操作，而 `FileInfo` 适用于多个操作。

4.  `Stream` 是一个抽象类，用于写入和读取字节。它有三个主要任务：读取、写入和查找。

5.  `FileStream` 派生自抽象类 `Stream`；它主要用于在文件中写入和读取字节。

6.  `MemoryStream` 派生自抽象类 `Stream`；它主要用于在内存中写入和读取字节。

7.  `Buffer` 是内存中用于缓存数据的一个字节块。`BufferedStream` 需要流被缓冲，即内存中用于缓存数据的一个字节流。

8.  `StringReader` 和 `StringWriter` 类用于从字符串中读取字符和向字符串中写入字符。

9.  `BinaryReader` 和 `BinaryWriter` 类用于以二进制值的形式读取和写入值。

10.  `StreamWriter` 派生自 `TextWriter`；它用于向流中写入字符。`StreamReader` 派生自 `TextReader`；它用于读取字节或字符串。

11.  对于网络通信，我们使用 `WebRequest` 类发送信息请求，使用 `WebResponse` 类接收所请求信息的响应。

## 代码挑战

### 挑战 1：下载并保存图像

下载任意一张图像，将其转换为字节，并将这些字节保存到本地空间名为 `ImageData` 的文件中。从 `ImageData` 文件中读取这些字节，将其转换为图像形式，并将得到的图像也保存到本地驱动器中。

## 实践考试题

### 问题 1

你需要为一家组织开发一个应用程序，该程序读取文件并显示文件内容。

哪个代码片段能正确满足你的需求？：

```
A) string fileContent = "";
StreamReader reader = new StreamReader("data.txt");
fileContent = reader.ReadToEnd();
reader.Close();
B) string fileContent = "";
StreamReader reader = null;
using (reader = new StreamReader("data.txt"))
{
fileContent = reader.ReadToEnd();
}
C)  string fileContent = "";
try
{
StreamReader reader = new StreamReader("data.txt");
fileContent = reader.ReadToEnd();
}
catch
{
}
D)  string fileContent = "";
StreamReader reader = new StreamReader("data.txt");
fileContent = reader.ReadToEnd();
```

### 问题 2

你需要从 Web 服务器读取一个文件，并将文件内容保存到本地。

以下哪段代码更可取？：

```
A) `WebRequest request = WebRequest.Create(remoteFileUri);`
`WebResponse response = request.GetResponse();`
`StreamReader reader = new StreamReader(response.GetResponseStream());`
`StreamWriter writer = new StreamWriter("localFile.txt");`
`writer.Write(reader.ReadToEnd());`

B) `WebRequest request = WebRequest.Create(remoteFileUri);`
`WebResponse response = request.GetResponse();`
`StreamReader reader = new StreamReader(response.GetResponseStream());`
`StreamWriter writer = new StreamWriter("localFile.txt");`
`writer.Write(reader.ReadToEnd());`
`writer.Close();`
`reader.Close();`
`response.Close();`

C) `WebResponse response = null;`
`WebRequest request = WebRequest.Create("");`
`using (response = request.GetResponse())`
{
`StreamReader reader = new StreamReader(response.GetResponseStream());`
`StreamWriter writer = new StreamWriter("localFile.txt");`
`writer.Write(reader.ReadToEnd());`
}

D) `WebResponse response = null;`
`StreamReader reader = null;`
`WebRequest request = WebRequest.Create("");`
`using (response = request.GetResponse())`
`reader = new StreamReader(response.GetResponseStream());`
`StreamWriter writer = new StreamWriter("localFile.txt");`
`writer.Write(reader.ReadToEnd());`
```

### 问题 3

你正在开发一个读取名为 `sample.txt` 的文件的应用程序。你的应用程序在读取 `sample.txt` 文件时需满足以下几点：

- 它不会对 `sample` 文件进行更改。

- 它必须允许其他进程访问 `sample` 文件。

- 如果 `sample` 文件不存在，它不得抛出异常。

你应该选择哪段代码来满足关于 `sample.txt` 的上述要求？：

```
A) var read = File.Open("sample.txt", FileMode.Open, FileAccess.Read,     FileShare.Read);
B) var read = File.Open("sample.txt", FileMode.OpenOrCreate, FileAccess.Read, FileShare.ReadWrite);
C) var read = File.Open("sample.txt", FileMode.Open, FileAccess.ReadWrite, FileShare.Read);
D) var read = File.Open("sample.txt", FileMode.Open, FileAccess.Read, FileShare.ReadWrite);
```

### 答案

1.  A & B  

2.  B  

3.  B