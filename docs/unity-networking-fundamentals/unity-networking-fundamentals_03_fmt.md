# 2. 序列化

序列化是将内存中的数据重新格式化以进行存储、通过网络发送或在内存中构造对象的过程。网络通信中消息的发送和接收过程很大一部分都使用对象序列化。本章涵盖本书中使用的两种序列化格式：JSON 和二进制。

## 序列化基础

在其基本形式中，序列化获取类或结构体实例的公共属性或字段，并将其名称和值写入磁盘或通过网络发送。属性名称和值的集合称为对象在特定时刻的*状态*。正是这种状态，你需要捕获以进行存储或通过网络传输。

序列化是对类或结构体实例当前状态的快照。当对象被创建时，它自动拥有操作其数据所需的方法。状态是玩家在游戏交互过程中直接或间接赋予对象的值。

序列化的用途包括：

- *玩家数据*。当玩家返回游戏时，其保存状态被恢复，他们可以从上次离开的地方继续游戏。

- *遥测*。使用数据可以发送到分析服务，以确定有多少人完成了特定关卡，或有多少人在游戏中购买了特定服装物品。

- *网络通信*。将数据从一台机器发送到另一台机器，以更新玩家位置或发送聊天消息。

## JSON

JavaScript 对象表示法（JSON），顾名思义，源于 JavaScript 且与语言无关。许多语言都已采用它来序列化数据。JSON 已成为网络首选的数据格式，如今无处不在。它是一种人类可读的键值对集合。`key` 是字段或属性的名称，`value` 是实例被序列化时该字段或属性包含的数据。

例如，在清单 2-1 中，JSON 对象描述了一个包含角色数据的玩家对象。

```
{
"name": "El Player",
"lives": 3,
"completed_levels": [1, 2, 3, 4],
"last_pos": {
"x": 10,
"y": 15
}
}
清单 2-1
包含角色信息的 JSON 数据
```

JSON 文件格式有以下要求：

- 属性名称必须用双引号括起来。

- JSON 对象以花括号（`{` 和 `}`）开头和结尾。

- 字符串必须用双引号括起来。

- 数字（整数和小数）和布尔值按原样输入，不带引号。

- 数组以方括号（`[` 和 `]`）开头和结尾。

- 元素之间用逗号（`,`）分隔。

Unity 有一个名为 `JsonUtility` 的内置实用工具类，它使得创建 JSON 格式字符串以及从这些字符串重建对象变得非常容易。`JsonUtility` 中有两个主要的静态方法：

- `ToJson()` 接收一个对象并创建 JSON 格式的字符串。

- `FromJson<T>()` 接收 JSON 格式的字符串并将其转换为类型为 `T` 的对象。

让我们通过创建一个 Unity 项目来实际看看这个过程。

### 简单的 JSON 序列化/反序列化

按照以下说明设置项目。

1. 在 Unity 中创建一个名为 `json-serialization-example` 的新 2D 项目。

2. 在 `Assets` 文件夹中创建一个名为 `Scripts` 的文件夹。

3. 在 `Scripts` 文件夹中，创建两个 C# 脚本：`JsonSerializationExample` 和 `BasicObject`。

4. 将 `JsonSerializationExample` 脚本拖放到场景中的主摄像机对象上。

项目设置完成后，双击 `BasicObject` 脚本文件，在 Visual Studio（或你选择的代码编辑器）中打开该 C# 文件。当代码编辑器打开时，将 `BasicObject.cs` 文件修改为如清单 2-2 所示。

```
using System;
using UnityEngine;
[Serializable]
public class BasicObject
{
public Vector3 position;
public string name;
public int health;
public int shield;
}
清单 2-2
将被序列化和反序列化为 JSON 的 BasicObject
```

该类没有构造函数。当尝试反序列化对象时，拥有构造函数会导致问题。反序列化器会尝试创建该对象的实例，但无法找到无参构造函数。你可以通过创建两个构造函数来解决这个问题——一个带参数用于设置初始状态，另一个无参构造函数用于序列化。由于它是一个简单的数据对象，我选择完全省略构造函数。

任何用于序列化数据的类都应应用 `Serializable` 属性（位于 `System` 命名空间中）。

> **注意**：在 C# 中，属性类用于在运行时提供关于其所应用的类、类成员或参数的附加信息。

该类还包含 Unity 的 `Vector3` 类。JSON 序列化器序列化此字段不会有问题，因为它是 Unity 引擎的一部分。不过，一般来说，你想要序列化的类实例应继承自 `MonoBehaviour` 或 `ScriptableObject`，或者是带有 `[Serializable]` 属性的普通类或结构体。

保存文件并打开 `JsonSerializationExample` 脚本文件。将 `JsonSerializationExample.cs` 文件修改为与清单 2-3 一致。

```
using UnityEngine;
public class JsonSerializationExample : MonoBehaviour
{
void Start()
{
var basicObject = new BasicObject
{
shield = 100,
health = 50,
name = "Sven The Explorer",
position = new Vector3(1, 2, 3)
};
string json = JsonUtility.ToJson(basicObject);
Debug.Log(json);
BasicObject copy = JsonUtility.FromJson(json);
Vector3 pos = copy.position;
Debug.Log($"{copy.name} at {pos.x}, {pos.y}, {pos.z}");
}
}
清单 2-3
JsonSerializationExample 脚本，用于将对象序列化和反序列化为 JSON
```

当游戏运行时，你应该会在控制台中看到以下输出。

```
{"position":{"x":1.0,"y":2.0,"z":3.0},"name":"Sven The Explorer","health":50,"shield":100}
UnityEngine.Debug:Log (object)
JsonSerializationExample:Start () (at Assets/Scripts/JsonSerializationExample.cs:17)
Sven The Explorer at 1, 2, 3
UnityEngine.Debug:Log (object)
JsonSerializationExample:Start () (at Assets/Scripts/JsonSerializationExample.cs:21)
```

在清单 2-3 中，构造了一个 `BasicObject` 实例。由于我选择不创建构造函数，你可以看到这里的初始化格式与 JSON 类似，包含键值对。顺序完全无关紧要。该实例被传递给 `UnityEngine` 命名空间中 `JsonUtility` 的 `ToJson()` 静态方法，并返回一个字符串。这是该对象的 JSON 字符串格式版本。JSON 字符串被打印到控制台窗口。输出如图 2-1 所示。

然后，JSON 字符串被传递给 `JsonUtility` 的静态方法 `FromJson<T>()`，并创建一个新的 `BasicObject` 实例，其中应用了原始对象的值。为了适应行宽，我将副本的 position 字段赋值给了一个名为 `pos` 的临时变量。这样可以使本书中的代码保持在一行内。你也可以轻松地在显示新创建对象值的插值字符串中使用 `copy.position.x` 等。

如你所见，JSON 格式对人类非常友好，因为它非常易于阅读。你可以立即看到属性和字段的值——对象的状态，并且文件的结构化方式使你能够看到对象的层次结构。

![../images/504537_1_En_2_Chapter/504537_1_En_2_Fig1_HTML.jpg](img/504537_1_En_2_Fig1_HTML.jpg)

**图 2-1** – `JsonSerializationExample` 脚本中两个 `Debug.Log()` 函数的输出

当使用 `UnityWebRequest` 对象在远程 Web 服务器之间来回传输数据时，你将使用 JSON 字符串作为媒介。但是，为了使用套接字通过网络传输这些数据，你需要执行一个额外的步骤。你需要将字符串转换为字节序列，因为字节（以 0 和 1 的形式）是使用套接字进行数据传输的方式。

尽管 JSON 是存储对象当前状态的良好方式，但它不能用于通过网络传输。所有用于通过网络发送和接收数据的方法都使用字节流。在代码中，这意味着你需要将要传输的数据转换为字节数组。同样，在通信的接收端，检索到的字节必须被转换回来。

> **注意**：JSON 是你存储对象状态快照的方式；字节是你通过网络传输该状态的方式。

### 字符串的二进制表示

我们将使用 ASCII（美国信息交换标准码）文本格式来发送和接收数据。ASCII 是一个查找表，其中每个整数代表屏幕上显示的一个形状。例如，字母 A 的 ASCII 值为 65，而字母 Z 的 ASCII 值为 90。.NET 框架提供了简便的方法来以这种格式编码和解码消息，并提供了将字符串与字节数组相互转换的方法。

我们将使用 `GetBytes()` 方法将字符串转换为一系列字节，并使用 `GetString()` 方法将字节转换回字符串。`GetBytes()` 用于序列化，`GetString()` 用于反序列化。这两个方法都位于 `Encoding.ASCII` 类中。脚本的更改部分在清单 2-4 中以粗体显示。

```csharp
using System.Text;
using UnityEngine;
public class JsonSerializationExample : MonoBehaviour
{
void Start()
{
var basicObject = new BasicObject
{
shield = 100,
health = 50,
name = "Sven The Explorer",
position = new Vector3 { x = 1, y = 2, z = 3 }
};
string json = JsonUtility.ToJson(basicObject);
Debug.log(json);
byte[] bytes = Encoding.ASCII.GetBytes(json);
Debug.Log($"{bytes[0]:x} {bytes[1]:x} {bytes[2]:x} {bytes[3]:x}");
string jsonFromBytes = Encoding.ASCII.GetString(bytes);
BasicObject copy = JsonUtility.FromJson(jsonFromBytes);
Vector3 pos = copy.position;
Debug.Log($"{copy.name} at {pos.x}, {pos.y}, {pos.z}");
}
}
```

清单 2-4
JSON 序列化器的二进制版本。新增行以粗体显示

控制台窗口的输出应类似于以下内容：

```
{"position":{"x":1.0,"y":2.0,"z":3.0},"name":"Sven The Explorer","health":50,"shield":100}
UnityEngine.Debug:Log (object)
JsonSerializationExample:Start () (at Assets/Scripts/JsonSerializationExample.cs:17)
7b 22 70 6f
UnityEngine.Debug:Log (object)
JsonSerializationExample:Start () (at Assets/Scripts/JsonSerializationExample.cs:20)
Sven The Explorer at 1, 2, 3
UnityEngine.Debug:Log (object)
JsonSerializationExample:Start () (at Assets/Scripts/JsonSerializationExample.cs:25)
```

JSON 字符串被转换为一个字节数组。这个字节数组就是你通过网络发送的内容。不过，在这个例子中，额外的 `print` 语句显示了数组的前四个字节，以便你查看其内容。我使用了 `:x` 选项将数字格式化为十六进制。

如果你将这些数字转换为 ASCII 值，如表 2-1 所示，你会发现它们代表字符 `{"po`，这正是 JSON 字符串的前四个字符。

**表 2-1**

消息的前四个字节及其对应的十六进制和十进制 ASCII 值

| 十六进制 | 十进制 | ASCII 字符 |
| --- | --- | --- |
| 7b | 123 | { |
| 22 | 34 | “ |
| 70 | 112 | P |
| 6f | 111 | O |

## 二进制

JSON 格式较为冗长。它包含的数据信息可能并非你希望或需要传输的内容。另一种选择是为数据创建二进制表示形式。这可以通过使用*结构体*来保存数据，并通过数据封送处理将结构体转换为字节数组来实现。

*封送处理*是指将结构体等对象转换为适合存储或传输的格式的过程。这听起来很像序列化！实际上，封送处理是序列化的一种形式。封送处理保持了数据的形状，以便在解封时能够重新构建对象。在 .NET 中，封送处理用于在 .NET 的托管内存与程序拥有的非托管内存之间共享数据。

托管内存允许在 C# 程序内轻松进行垃圾回收。非托管内存则可以被 .NET 环境之外的 Windows 系统访问，例如，当你需要进行底层系统调用时。两者之间的主要区别在于内存的释放方式。使用非托管内存时，由程序员负责释放内存；而托管内存在程序终止时自动释放。

封送处理提供了一种将对象转换为字节数组的简便方法。

### 简单的二进制序列化/反序列化

请按照以下说明设置项目。

1.  在 Unity 中创建一个名为 `binary-serialization-example` 的新 2D 项目。

2.  在 `Assets` 文件夹中创建一个名为 `Scripts` 的文件夹。

3.  在 `Scripts` 文件夹中，创建两个 C# 脚本：`BinarySerializationExample` 和 `MyData`。

4.  将 `BinarySerializationExample` 拖放到场景中的主摄像机对象上。

项目设置完成后，双击 `MyData` 脚本文件，在 Visual Studio（或你选择的代码编辑器）中打开该 C# 文件。当代码编辑器打开后，将 `MyData.cs` 文件修改为清单 2-5 所示的内容。

```csharp
using System;
using System.Runtime.InteropServices;
using UnityEngine;
[Serializable]
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct MyData
{
public Vector3 position;
[MarshalAs(UnmanagedType.ByValTStr, SizeConst = 128)]
public string name;
public int health;
public int shield;
public override string ToString()
{
return $"{name}, health: {health}, shield: {shield} @ {position}";
}
}
```

清单 2-5
`MyData` 结构体

该结构体的内容与 JSON 示例中的数据几乎相同。不过，这里多了几个额外的特性：`StructLayout` 和 `MarshalAs`。这些是 .NET 与 Windows 使用的 COM（通用对象模型）之间的互操作服务的一部分。要使用这些服务，你必须包含 `System.Runtime.InteropServices` 命名空间。

`StructLayout` 特性是必需的，因为 .NET 会自行决定最高效的数据打包方式。你可能会认为数据会按照代码中编写的顺序存储，但实际情况可能并非如此。为了强制 .NET 保持你使用的顺序，你必须使用 `LayoutKind.Sequential` 选项应用 `StructLayout` 特性。`Pack` 参数指定了填充值。将其设置为 `1`，可以确保结构体不会被填充，并占用指定的字节数，例如，一个整数占用四个字节。

`MarshalAs` 特性用于字符串字段 *name*，因为封送处理器需要知道字符串的大小。请始终为此指定最小的存储空间。如果可能将名称压缩到更小的尺寸，请尽量这样做，以最小化结构体的整体大小。

保存此文件。

清单 2-6 显示了 `.cs` 文件的内容。打开此文件并将其内容修改为以下内容。

```csharp
using System.Runtime.InteropServices;
using UnityEngine;
public class BinarySerializationExample : MonoBehaviour
{
    void Start()
    {
        var data = new MyData
        {
            shield = 100,
            health = 50,
            name = "Sven The Destroyer",
            position = new Vector3(1, 2, 3)
        };
        Debug.Log($"原始数据: {data}");
        byte[] bytes = ToBytes(data);
        MyData copy = ToObject(bytes);
        Debug.Log($"副本: {copy}");
    }
    /// <summary>
    /// 将字节数组反序列化，并返回一个包含序列化数据的
    /// 对象类型 T 的实例。
    /// </summary>
    /// <typeparam name="T">要创建的类或结构体类型</typeparam>
    /// <param name="data">包含序列化数据的字节数组</param>
    /// <returns>对象类型 T 的一个实例</returns>
    private T ToObject(byte[] data)
    {
        // 创建一个内存区域来存储字节数组，
        // 然后将其复制到内存中
        var size = Marshal.SizeOf(typeof(T));
        var ptr = Marshal.AllocHGlobal(size);
        Marshal.Copy(data, 0, ptr, size);
        // 使用 PtrToStructure 方法，将字节复制到
        // Message 结构体中
        var copyData = (T)Marshal.PtrToStructure(ptr, typeof(T));
        Marshal.FreeHGlobal(ptr);
        return copyData;
    }
    /// <summary>
    /// 将对象序列化为字节数组。
    /// </summary>
    /// <param name="data">要序列化的对象</param>
    /// <returns>序列化后的对象，以字节数组形式返回</returns>
    private byte[] ToBytes(object data)
    {
        // 在内存中创建一个指针，并分配结构体所需的大小
        var size = Marshal.SizeOf(data);
        byte[] buf = new byte[size];
        var ptr = Marshal.AllocHGlobal(size);
        // 将结构体复制到新创建的内存空间，
        // 然后将其复制到字节缓冲区
        Marshal.StructureToPtr(data, ptr, true);
        Marshal.Copy(ptr, buf, 0, size);
        // 始终记得释放指针！
        Marshal.FreeHGlobal(ptr);
        return buf;
    }
}
```

**清单 2-6** `BinarySerializationExample` 类

`Start()` 方法创建了一个 `MyData` 结构体的实例，并用数据填充它。然后创建该数据结构的一个副本。当游戏运行时，原始实例和副本的内容会打印到控制台，如图 2-2 所示。

![../images/504537_1_En_2_Chapter/504537_1_En_2_Fig2_HTML.jpg](img/504537_1_En_2_Fig2_HTML.jpg)

**图 2-2** 二进制序列化示例的输出

本例中两个关键的方法是 `ToBytes()` 和 `ToObject()`。

### 从结构体创建字节数组

从结构体创建字节数组涉及将结构体复制到非托管内存，然后将该非托管内存的内容复制回托管内存（即数组）中。

为了分配正确大小的内存，需要知道对象的大小。在本例中，即 `MyData` 结构体的大小。结构体的大小由其每个元素的大小决定。在本例中：

*   一个 `Vector3` = 4 个浮点值 = 4 * 4 字节 = 16

*   两个整数 = 2 * 4 字节 = 8

*   一个字符串 = 128

该结构体的总大小为 152 字节。要从结构体创建字节数组，请按照 `ToBytes()` 方法中的以下步骤操作：

1.  创建一个字节缓冲区（数组）来存放生成的字节。

2.  从进程的非托管内存中分配一块内存，用于存放结构体数据。

3.  使用 `StructureToPtr()` 方法将结构体复制到非托管内存。

4.  将存储在非托管内存中的数据复制到字节数组。

5.  释放非托管内存。

### 从字节数组重新创建对象

一旦将对象放入字节数组，下一步自然就是在另一端创建该对象的副本。可以预见，这与将对象放入字节数组所需的方法相反。

要从字节数组重新创建结构体，请按照 `ToObject()` 方法中的以下步骤操作：

1.  分配足够的非托管内存来存放结构体。

2.  将字节数组复制到非托管内存中。

3.  使用 `PtrToStructure()` 方法从非托管内存中提取结构体。

4.  释放非托管内存。

> **注意**
>
> 程序退出时，.NET 不会释放非托管内存！为避免内存泄漏，请始终释放非托管内存！

## 网络库 NetLib

为了简化操作并避免重复编写大量代码，我建议你创建一个网络库，用于存储将在本书中逐步构建的辅助函数和类。

我将首先创建用于结构体封送/解封送，以及 JSON 与字节数组之间相互转换的扩展方法。

请使用与二进制序列化示例相同的项目。你可以随时为 `NetLib` 创建一个 Unity 包，或者稍后直接将文件夹复制到新项目中。

要创建 `NetLib` 文件夹，请按照以下步骤操作：

1.  在 `Scripts` 文件夹中，创建一个名为 `NetLib` 的新文件夹。

2.  在 `Scripts` 文件夹中，创建一个名为 `BinarySerializationWithNetLib` 的新 C# 脚本文件。

3.  打开 `NetLib` 文件夹。

4.  在 `NetLib` 文件夹内创建两个新的 C# 脚本文件：`JsonExtensions` 和 `StructExtensions`。

5.  保存当前场景。

6.  创建一个名为 `NetLibExample` 的新场景。

7.  将 `BinarySerializationWithNetLib` 脚本拖拽到摄像机上。

现在，你应该拥有如图 2-3 所示的文件夹结构。

![../images/504537_1_En_2_Chapter/504537_1_En_2_Fig3_HTML.jpg](img/504537_1_En_2_Fig3_HTML.jpg)

图 2-3：包含新类且位于正确文件夹中的二进制项目文件夹结构

完成所有这些步骤后，双击 `JsonExtensions` 文件将其打开，并将其内容替换为清单 2-7 中所示的内容。

```csharp
using System.Text;
using UnityEngine;
public static class JsonExtensions
{
    public static byte[] ToJsonBinary<T>(this T data) where T: new()
    {
        string json = JsonUtility.ToJson(data);
        return Encoding.ASCII.GetBytes(json);
    }
    public static T FromJsonBinary<T>(this byte[] data) where T: new()
    {
        string json = Encoding.ASCII.GetString(data);
        return JsonUtility.FromJson<T>(json);
    }
}
```

**清单 2-7** `JsonExtensions` 类

这些静态方法使用了与 `JsonSerializationExample` 脚本类似的代码。`ToJsonBinary()` 是一个对象扩展方法，用于帮助将对象序列化为包含 JSON 数据的字节数组。`FromJsonBinary()` 是一个字节数组扩展方法，用于将内容转换为对象实例。保存该文件。

打开 `StructExtensions` 脚本文件，并将其内容替换为清单 2-8 中的代码。这些方法与二进制序列化示例中使用的方法相同，只是名称略有改动。

```
using System.Runtime.InteropServices;
public static class StructExtensions
{
    public static T ToStruct(this byte[] data) where T: struct
    {
        var size = Marshal.SizeOf(typeof(T));
        var ptr = Marshal.AllocHGlobal(size);
        Marshal.Copy(data, 0, ptr, size);
        var copyData = (T)Marshal.PtrToStructure(ptr, typeof(T));
        Marshal.FreeHGlobal(ptr);
        return copyData;
    }
    public static byte[] ToArray (this object data)
    {
        var size = Marshal.SizeOf(data);
        byte[] buf = new byte[size];
        var ptr = Marshal.AllocHGlobal(size);
        Marshal.StructureToPtr(data, ptr, true);
        Marshal.Copy(ptr, buf, 0, size);
        Marshal.FreeHGlobal(ptr);
        return buf;
    }
}
```

清单 2-8：`StructExtensions` 类

保存该文件。

将这些类整合在一起的是 `BinarySerializationWithNetLib` 类。打开此文件，并将其内容替换为清单 2-9 中的代码。

```
using UnityEngine;
public class BinarySerializationWithNetLib : MonoBehaviour
{
    void Start()
    {
    }
}
```

清单 2-9：基本的 `BinarySerializationWithNetLib` 类

以下每个清单将依次添加到 `Start()` 方法中。清单 2-10 创建了 `MyData` 类的实例，并为该实例分配了一些值。一条 `debug` 语句将内容输出到控制台。

```
MyData data = new MyData
{
    shield = 100,
    health = 50,
    name = "Sven The Destroyer",
    position = new Vector3(1, 2, 3)
};
Debug.Log($"Original: {data }");
```

清单 2-10：创建 `MyData` 实例

由于你使用了扩展方法，代码看起来更加简洁，并且无需在每个需要它的类中放置额外的函数。虽然也可以使用静态辅助方法，但扩展方法更简洁，因为它们附加在对象上。这种优雅性在清单 2-11 中得以体现，该清单展示了如何使用 `ToArray()` 扩展方法将结构体封送到字节数组中，以及如何使用 `ToStruct()` 扩展方法重新创建结构体。为了演示其有效性，一条 `debug` 打印语句输出了副本的内容。

```
byte[] bytes = data.ToArray();
MyData copy = bytes.ToStruct();
Debug.Log($"Copy: {copy}");
```

清单 2-11：执行二进制序列化/反序列化

最后但同样重要的是，清单 2-12 使用扩展方法 `ToJsonBinary()` 和 `FromJsonBinary()` 将对象序列化为二进制 JSON 格式，以及从该格式反序列化。一条 `debug` 打印语句显示了副本的内容。

```
byte[] jsonBytes = data.ToJsonBinary();
MyData jsonCopy = jsonBytes.FromJsonBinary();
Debug.Log($"Json Copy: {jsonCopy}");
```

清单 2-12：使用扩展方法进行 JSON 序列化/反序列化

保存该文件。运行时，程序将产生如图 2-4 所示的输出。

![../images/504537_1_En_2_Chapter/504537_1_En_2_Fig4_HTML.jpg](img/504537_1_En_2_Fig4_HTML.jpg)

图 2-4：显示原始数据、二进制副本和 JSON 副本的输出

`BinarySerializationWithNetLib` 类的完整清单如清单 2-13 所示。

```
using UnityEngine;
public class BinarySerializationWithNetLib : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        // Create an instance of the data to be serialized/deserialized
        var data = new MyData
        {
            shield = 100,
            health = 50,
            name = "Sven The Destroyer",
            position = new Vector3(1, 2, 3)
        };
        Debug.Log($"Original: {data}");
        // Make a copy of the data
        byte[] bytes = data.ToArray();
        MyData copy = bytes.ToStruct();
        Debug.Log($"Copy: {copy}");
        // And now some JSON
        // Make a copy of the data and serialize it to JSON and
        // back again
        byte[] jsonBytes = data.ToJsonBinary();
        MyData jsonCopy = jsonBytes.FromJsonBinary();
        Debug.Log($"Json Copy: {jsonCopy}");
    }
}
```

清单 2-13：完整的 `BinarySerializationWithNetLib` 类

## 总结

序列化是指获取内存中的对象，并将其各个字段的内容（也称为*对象状态*）存储到磁盘或通过网络进行传输的过程。本书使用了两种序列化类型——JSON 和二进制。虽然 JSON 是一种基于字符串的格式，但你需要将该字符串转换为字节数组才能通过网络传输。JSON 用于存储对象状态的快照；字节则用于通过网络传输该状态。

二进制序列化仅涉及使用结构体。这些结构体从托管内存封送到非托管内存，形成字节序列。这些字节序列被读回非托管内存。.NET 运行时会在游戏终止时清理游戏使用的托管内存。但是，它不会清理程序使用的非托管内存。程序员有责任释放程序消耗的非托管内存。在此操作过程中在非托管空间中分配的内存必须被释放，以防止内存泄漏。

下一章将提供一个使用远程天气服务进行序列化/反序列化的示例。将使用 URL 查询数据，返回的消息将是一个 JSON 字符串。