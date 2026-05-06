# 探索类型元数据

在构建使用自定义 .NET 库的应用程序之前，如果你在 `ildasm.exe` 中按下 `Ctrl+M` 组合键，你可以看到 `CarLibrary.dll` 程序集中每个类型的元数据（参见图 14-7）。
```


![9781484213339_Fig14-07.jpg](img/image01741.jpeg)

图 14-7. `CarLibrary.dll` 中类型的类型元数据

正如下一章所述，程序集的元数据是 .NET 平台的重要组成部分，也是众多技术（对象序列化、后期绑定、可扩展应用程序等）的支柱。无论如何，既然你已经了解了 `CarLibrary.dll` 程序集的内部结构，就可以构建一些使用这些类型的客户端应用程序了。

![Image](img/image01664.jpeg) **源代码** `CarLibrary` 项目位于 `第 14 章` 子目录中。

# 构建 C# 客户端应用程序

由于 `CarLibrary` 中的每个类型都使用 `public` 关键字声明，因此其他 .NET 应用程序也可以使用它们。回想一下，你也可以使用 C# 的 `internal` 关键字来定义类型（实际上，这是 C# 的默认访问模式）。内部类型只能由定义它们的程序集使用。外部客户端既不能看到也不能创建标记有 `internal` 关键字的类型。

要使用库的功能，请创建一个名为 `CSharpCarClient` 的新 C# 控制台应用程序项目。完成后，使用“添加引用”对话框的“浏览”节点设置对 `CarLibrary.dll` 的引用（如果你使用 Visual Studio 编译了 `CarLibrary.dll`，则你的程序集位于 `CarLibrary` 项目文件夹的 `\bin\Debug` 子目录中）。此时，你可以构建客户端应用程序来使用外部类型。按如下方式更新你的初始 C# 文件：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

// 不要忘记导入 CarLibrary 命名空间！
using CarLibrary;

namespace CSharpCarClient
{
  public class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** C# CarLibrary 客户端应用程序 *****");
      // 制造一辆跑车。
      SportsCar viper = new SportsCar("Viper", 240, 40);
      viper.TurboBoost();

      // 制造一辆小型货车。
      MiniVan mv = new MiniVan();
      mv.TurboBoost();

      Console.WriteLine("完成。按任意键终止");
      Console.ReadLine();
    }
  }
}
```

这段代码看起来与本书迄今为止开发的其他应用程序的代码一样。唯一值得注意的是，C# 客户端应用程序现在正在使用在单独的自定义库中定义的类型。继续运行你的程序，并验证你是否看到了各种消息框的显示。

你可能想知道使用“添加引用”对话框引用 `CarLibrary.dll` 时到底发生了什么。如果你单击解决方案资源管理器的“显示所有文件”按钮，你会注意到 Visual Studio 将原始 `CarLibrary.dll` 的副本添加到了 `CSharpCarClient` 项目文件夹的 `\bin\Debug` 文件夹中（参见图 14-8）。

![9781484213339_Fig14-08.jpg](img/image01742.jpeg)

图 14-8. Visual Studio 将私有程序集复制到客户端的目录

稍后将解释，`CarLibrary.dll` 已被配置为“私有”程序集（这是所有 Visual Studio 类库项目的自动行为）。当你在新应用程序（例如 `CSharpCarClient.exe`）中引用私有程序集时，IDE 会将库的副本放置在客户端应用程序的输出目录中。

![Image](img/image01664.jpeg) **源代码** `CSharpCarClient` 项目位于 `第 14 章` 子目录中。

# 构建 Visual Basic 客户端应用程序

回想一下，.NET 平台允许开发人员跨编程语言共享编译后的代码。为了说明 .NET 平台的语言无关特性，让我们创建另一个控制台应用程序（`VisualBasicCarClient`），这次使用 Visual Basic（参见图 14-9）。创建项目后，使用“添加引用”对话框设置对 `CarLibrary.dll` 的引用，该对话框可以通过“项目”![image](img/image01665.jpeg)“添加引用”菜单选项激活。

![9781484213339_Fig14-09.jpg](img/image01743.jpeg)

图 14-9. 创建一个 Visual Basic 控制台应用程序项目

与 C# 一样，Visual Basic 允许你列出当前文件中使用的每个命名空间。但是，Visual Basic 提供的是 `Imports` 关键字，而不是 C# 的 `using` 关键字，因此请在 `Module1.vb` 代码文件中添加以下 `Imports` 语句：

```
Imports CarLibrary

Module Module1
  Sub Main()
  End Sub
End Module
```

请注意，`Main()` 方法是在 Visual Basic 模块类型中定义的。简而言之，模块是 Visual Basic 用于定义只能包含静态方法的类的一种表示法（很像 C# 的静态类）。无论如何，要使用 Visual Basic 语法来使用 `MiniVan` 和 `SportsCar` 类型，请按如下方式更新你的 `Main()` 方法：

```
Sub Main()
  Console.WriteLine("***** VB CarLibrary 客户端应用程序 *****")
  ’ 使用 Dim 关键字声明局部变量。
  Dim myMiniVan As New MiniVan()
  myMiniVan.TurboBoost()

  Dim mySportsCar As New SportsCar()
  mySportsCar.TurboBoost()
  Console.ReadLine()
End Sub
```

当你编译并运行应用程序时，你将再次看到一系列消息框显示。此外，这个新的客户端应用程序在 `bin\Debug` 文件夹下拥有自己的 `CarLibrary.dll` 本地副本。

## 跨语言继承的实际应用

.NET 开发的一个诱人方面是*跨语言继承*的概念。为了说明这一点，让我们创建一个从 `SportsCar`（使用 C# 编写）派生的新 Visual Basic 类。首先，向当前的 Visual Basic 应用程序添加一个新的类文件（通过选择“项目”![image](img/image01665.jpeg)“添加类”菜单选项），并将其命名为 `PerformanceCar.vb`。通过使用 `Inherits` 关键字从 `SportsCar` 类型派生来更新初始类定义。然后，使用 `Overrides` 关键字重写抽象的 `TurboBoost()` 方法，如下所示：

```
Imports CarLibrary

’ 这个 VB 类派生自 C# 的 SportsCar。
Public Class PerformanceCar
  Inherits SportsCar

  Public Overrides Sub TurboBoost()
    Console.WriteLine("零到百公里加速仅需酷炫的 4.8 秒...")
  End Sub
End Class
```

要测试这个新的类类型，请按如下方式更新模块的 `Main()` 方法：

```
Sub Main()
...
  Dim dreamCar As New PerformanceCar()

  ’ 使用继承的属性。
  dreamCar.PetName = "Hank"
  dreamCar.TurboBoost()
  Console.ReadLine()
End Sub
```

请注意，`dreamCar` 对象能够调用继承链上的任何公共成员（例如 `PetName` 属性），尽管基类是在完全不同的语言和完全不同的程序集中定义的！以语言无关的方式跨程序集边界扩展类的能力是 .NET 开发周期的一个自然方面。这使得使用那些宁愿不用 C# 构建其共享代码的个人所编写的编译代码变得容易。

![Image](img/image01664.jpeg) **源代码** `VisualBasicCarClient` 项目位于 `第 14 章` 子目录中。

# 理解私有程序集



从技术角度来说，本章中你创建的类库都是以*私有程序集*的形式部署的。私有程序集必须位于使用它们的客户端应用程序所在的同一目录（即*应用程序目录*）或其子目录中。回想一下，在构建 `CSharpCarClient.exe` 和 `VisualBasicCarClient.exe` 应用程序时添加对 `CarLibrary.dll` 的引用，Visual Studio 会将 `CarLibrary.dll` 的副本放置在客户端的应用程序目录中（至少在首次编译后如此）。

当客户端程序使用这个外部程序集中定义的类型时，CLR 会直接加载 `CarLibrary.dll` 的本地副本。由于 .NET 运行时在搜索引用的程序集时不会查询系统注册表，因此你可以将 `CSharpCarClient.exe`（或 `VisualBasicCarClient.exe`）和 `CarLibrary.dll` 程序集重新定位到机器上的新位置并运行该应用程序（这通常被称为 *Xcopy 部署*）。

卸载（或复制）一个完全使用私有程序集的应用程序非常简单：只需删除（或复制）应用程序文件夹即可。更重要的是，你无需担心删除私有程序集会破坏机器上的任何其他应用程序。

# 私有程序集的标识

私有程序集的完整标识由友好名称和数字版本组成，这两者都记录在程序集清单中。*友好名称*就是包含程序集清单的模块的名称，不包括文件扩展名。例如，如果你检查 `CarLibrary.dll` 程序集的清单，会发现以下内容：

```
.assembly CarLibrary
{
...
  .ver 1:0:0:0
}
```

鉴于私有程序集的隔离特性，CLR 在解析其位置时不会费心使用版本号，这是合乎逻辑的。其假设是私有程序集不需要任何复杂的版本检查，因为客户端应用程序是唯一“知道”其存在的实体。因此，同一台机器上可以在不同的应用程序目录中存在同一私有程序集的多个副本。

# 理解探测过程

.NET 运行时使用一种称为*探测*的技术来解析私有程序集的位置，这听起来比实际要复杂得多。探测是将外部程序集请求映射到所请求二进制文件位置的过程。严格来说，加载程序集的请求可以是*隐式*的，也可以是*显式*的。当 CLR 查阅清单以解析使用 `.assembly extern` 标记定义的程序集位置时，就会发生隐式加载请求。示例如下：

```
// 一个隐式加载请求。
.assembly extern CarLibrary
{ ... }
```

显式加载请求是通过编程方式使用 `System.Reflection.Assembly` 类类型的 `Load()` 或 `LoadFrom()` 方法发生的，通常用于后期绑定和类型成员的动态调用。你将在第 15 章中进一步探讨这些主题，但现在你可以通过以下代码看到一个显式加载请求的示例：

```
// 基于友好名称的显式加载请求。
Assembly asm = Assembly.Load("CarLibrary");
```

无论哪种情况，CLR 都会提取程序集的友好名称，并开始在客户端的应用程序目录中探测名为 `CarLibrary.dll` 的文件。如果找不到该文件，则会尝试基于相同的友好名称查找可执行程序集（例如 `CarLibrary.exe`）。如果在应用程序目录中找不到这两个文件，运行时就会放弃，并在运行时抛出 `FileNotFoundException` 异常。

![图片](img/image01664.jpeg) **注意** 严格来说，如果在客户端的应用程序目录中找不到所请求程序集的副本，CLR 还会尝试查找与程序集友好名称同名的客户端子目录（例如 `C:\MyClient\CarLibrary`）。如果所请求的程序集位于此子目录中，CLR 会将其加载到内存中。

# 配置私有程序集

虽然可以通过简单地将所有必需的程序集复制到用户硬盘上的单个文件夹来部署 .NET 应用程序，但你很可能希望定义多个子目录来对相关内容进行分组。例如，假设你有一个名为 `C:\MyApp` 的应用程序目录，其中包含 `CSharpCarClient.exe`。此文件夹下可能有一个名为 `MyLibraries` 的子文件夹，其中包含 `CarLibrary.dll`。

无论这两个目录之间预期的关系如何，除非你提供配置文件，否则 CLR *不会*探测 `MyLibraries` 子目录。配置文件包含各种 XML 元素，允许你影响探测过程。配置文件必须与启动应用程序同名，并带有 `*.config` 文件扩展名，并且必须部署在客户端的应用程序目录中。因此，如果你想为 `CSharpCarClient.exe` 创建配置文件，它必须命名为 `CSharpCarClient.exe.config`，并且（在此示例中）位于 `C:\MyApp` 目录中。

为了说明这个过程，请使用 Windows 资源管理器在 `C:` 驱动器上创建一个名为 `MyApp` 的新目录。接下来，将 `CSharpCarClient.exe` 和 `CarLibrary.dll` 复制到这个新文件夹，并通过双击可执行文件来运行程序。此时程序应该能成功运行。

现在，在 `C:\MyApp` 中创建一个名为 `MyLibraries` 的新子目录（参见图 14-10），并将 `CarLibrary.dll` 移动到该位置。

![9781484213339_Fig14-10.jpg](img/image01744.jpeg)

图 14-10. CarLibrary.dll 现在位于 MyLibraries 子目录下

再次尝试通过双击可执行文件来运行客户端程序。由于 CLR 无法在应用程序目录中直接找到名为 `CarLibrary` 的程序集，你会看到一个相当棘手的未处理 `FileNotFoundException` 异常。

为了指示 CLR 在 `MyLibraries` 子目录下进行探测，请使用任何文本编辑器创建一个名为 `CSharpCarClient.exe.config` 的新配置文件，并将其保存在包含 `CSharpCarClient.exe` 应用程序的文件夹中，在此示例中为 `C:\MyApp`。打开此文件并输入以下内容（请注意，XML 是区分大小写的！）：

```
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <probing privatePath="MyLibraries"/>
    </assemblyBinding>
  </runtime>
</configuration>
```

.NET `*.config` 文件始终以名为 `<configuration>` 的根元素开头。嵌套的 `<runtime>` 元素可以指定一个 `<assemblyBinding>` 元素，该元素内嵌一个名为 `<probing>` 的元素。在此示例中，`privatePath` 属性是关键点，它用于指定相对于应用程序目录的子目录，CLR 应在这些子目录中进行探测。

创建完 `CSharpCarClient.exe.config` 后，通过在 Windows 资源管理器中双击可执行文件来运行客户端。你应该会发现 `CSharpCarClient.exe` 顺利执行（如果没有，请仔细检查你的 `*.config` 文件中是否有拼写错误）。

请注意，`<probing>` 元素并不指定*哪个*程序集位于给定的子目录下。换句话说，你不能说“CarLibrary 位于 MyLibraries 子目录下，但 MathLibrary 位于 OtherStuff 子目录下”。`<probing>` 元素只是指示 CLR 检查所有指定的子目录以查找所请求的程序集，直到找到第一个匹配项为止。



![Image](img/image01664.jpeg) **注意** 请务必注意，`privatePath` 属性不能用于指定绝对路径（如 `C:\SomeFolder\SomeSubFolder`）或相对路径（如 `..\SomeFolder\AnotherFolder`）！如果你需要指定客户端应用程序目录之外的目录，则必须使用一个完全不同的 XML 元素，名为 `<codeBase>`（本章稍后会详细介绍此元素）。

可以使用分号分隔的列表将多个子目录分配给 `privatePath` 属性。目前你无需这样做，但以下是一个示例，它告知 CLR 去查找 `MyLibraries` 和 `MyLibraries\Tests` 客户端子目录：

```
<probing privatePath="MyLibraries;MyLibraries\Tests"/>
```

接下来，出于测试目的，请以某种方式更改配置文件的名称，然后再次尝试运行程序。此时客户端应用程序应该会运行失败。请记住，`*.config` 文件必须以相关客户端应用程序的名称作为前缀。作为最终测试，请打开你的配置文件进行编辑，并将任意 XML 元素的首字母大写。保存文件后，你的客户端应该会再次运行失败（因为 XML 是区分大小写的）。

![Image](img/image01664.jpeg) **注意** 请理解，CLR 在探测过程中会加载它找到的第一个程序集。例如，如果 `C:\MyApp` 文件夹中确实包含一份 `CarLibrary.dll` 的副本，那么它将被加载到内存中，而 `MyLibraries` 中的副本则会被有效忽略。

# App.Config 文件的作用

虽然你始终可以使用自己选择的文本编辑器手动创建 XML 配置文件，但 Visual Studio 允许你在开发客户端程序期间创建配置文件。默认情况下，一个新的 Visual Studio 项目会包含一个可供编辑的配置文件。如果你需要手动添加一个，可以通过“项目”![image](img/image01665.jpeg)“添加新项”菜单选项来操作。请注意，在图 14-11 中，你已将这个文件的名称保留为建议的 `App.config`。

![9781484213339_Fig14-11.jpg](img/image01745.jpeg)

图 14-11. 插入一个新的 XML 配置文件

如果你打开此文件查看，会看到一组最简指令，你可以在此基础上添加其他元素。

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
  </startup>
</configuration>
```

现在，有个很酷的地方。每次编译项目时，Visual Studio 都会自动将 `App.config` 中的数据复制到 `\bin\Debug` 目录下的一个新文件中，并使用正确的命名约定（例如 `CSharpCarClient.exe.config`）。但是，仅当你的配置文件确实命名为 `App.config` 时，才会发生此行为；请参见图 14-12。

![9781484213339_Fig14-12.jpg](img/image01746.jpeg)

图 14-12. `App.config` 的内容将被复制到输出目录中一个正确命名的 `*.config` 文件中

使用这种方法，你只需维护 `App.config`，Visual Studio 就会确保你的应用程序目录包含最新、最完善的配置数据（即使你碰巧重命名了项目）。

# 理解共享程序集

现在你已经了解了如何部署和配置私有程序集，接下来可以开始研究*共享程序集*的作用。与私有程序集类似，共享程序集是旨在供多个项目重用的类型集合。共享程序集与私有程序集最明显的区别在于，同一台机器上的多个应用程序可以使用共享程序集的单个副本。

考虑一下，本书中创建的所有需要访问 `mscorlib.dll` 的应用程序。如果你查看这些客户端中每一个的应用程序目录，你*不会*找到这个 .NET 程序集的私有副本。原因是 `mscorlib.dll` 已被部署为共享程序集。显然，如果你需要创建一个机器范围内的类库，这就是应该采用的方式。

![Image](img/image01664.jpeg) **注意** 决定一个代码库应该作为私有库还是共享库来部署，是另一个需要处理的设计问题，这将基于许多项目特定的细节。作为经验法则，当你构建需要被多种应用程序广泛使用的库时，共享程序集会非常有用，因为它们可以轻松更新到新版本（你将会看到）。

# 全局程序集缓存

如前一段所述，共享程序集不会部署在使用它的应用程序所在的同一目录中。相反，共享程序集会安装到 GAC 中。然而，GAC 的确切位置将取决于你在目标计算机上安装的 .NET 平台版本。

未安装 .NET 4.0 或更高版本的机器会发现 GAC 位于 Windows 目录下名为 Assembly 的子目录中（例如 `C:\Windows\assembly`）。如今，你可以将其视为“历史 GAC”，因为它只能包含在 1.0、2.0、3.0 或 3.5 版本上编译的 .NET 库。请参见图 14-13。

![9781484213339_Fig14-13.jpg](img/image01747.jpeg)

图 14-13. “历史”全局程序集缓存

![Image](img/image01664.jpeg) **注意** 你不能将可执行程序集（`*.exe`）安装到 GAC 中。只有扩展名为 `*.dll` 的程序集才能作为共享程序集部署。

随着 .NET 4.0 的发布，微软决定将 .NET 4.0 及更高版本的库隔离到一个单独的位置，具体是 `C:\Windows\Microsoft.NET\assembly\GAC_MSIL`（图 14-14）。

![9781484213339_Fig14-14.jpg](img/image01748.jpeg)

图 14-14. .NET 4.0 及更高版本的全局程序集缓存

在这个新文件夹下，你会找到一组子目录，每个子目录的名称与特定代码库的友好名称相同（例如 `\System.Windows.Forms`、`\System.Core` 等）。在给定的友好名称文件夹下，你还会找到另一个子目录，它始终采用以下命名约定：

```
v4.0_major.minor.build.revision_publicKeyTokenValue
```

“v4.0”前缀表示该库是在 .NET 4.0 或更高版本下编译的。该前缀后面跟着一个下划线，然后是所讨论库的版本（例如 `1.0.0.0`）。在两个下划线之后，你会看到另一个数字，称为*公钥令牌值*。正如你将在下一节中看到的，公钥值是程序集“强名称”的一部分。最后，在此文件夹下，你会找到所讨论的 `*.dll` 的副本。

在本书中，我假设你使用 .NET 4.6 构建应用程序；因此，如果你将库安装到 GAC，它将被安装在 `C:\Windows\Microsoft.NET\assembly\GAC_MSIL` 下。但是，请注意，如果你将类库项目配置为使用 3.5 或更早版本编译，你会发现共享库安装在 `C:\Windows\assembly` 下。

# 理解强名称

在将程序集部署到 GAC 之前，你必须为其分配一个*强名称*，它用于唯一标识给定 .NET 二进制文件的发布者。请理解，“发布者”可以是单个程序员（比如你自己）、某个公司内的一个部门，或者整个公司本身。



在某些方面，强名称是现代.NET 中相当于 COM 全局唯一标识符（GUID）识别方案的机制。如果你有 COM 背景，你可能还记得 `AppID` 是标识特定 COM 应用程序的 GUID。与 COM GUID 值（仅仅是 128 位数字）不同，强名称（部分地）基于两个加密相关的密钥（*公钥*和*私钥*），它们比简单的 GUID 更独特且更能抵抗篡改。

正式来说，强名称由一组相关数据组成，其中大部分数据使用以下程序集级别的属性指定：

- 程序集的友好名称（即程序集名称减去文件扩展名）
- 程序集的版本号（使用`[AssemblyVersion]`属性分配）
- 公钥值（使用`[AssemblyKeyFile]`属性分配）
- 用于本地化目的的可选区域性标识值（使用`[AssemblyCulture]`属性分配）
- 一个嵌入的*数字签名*，使用程序集内容的哈希值和私钥值创建

要为程序集提供强名称，第一步是使用 .NET Framework 的`sn.exe`实用工具生成公钥/私钥数据（稍后你将执行此操作）。`sn.exe`实用工具生成一个文件（通常以`*.snk` [强名称密钥] 文件扩展名结尾），该文件包含两个不同但数学上相关的密钥（公钥和私钥）的数据。一旦 C# 编译器知道你的`*.snk`文件的位置，它将在编译时使用`.publickey`令牌将完整的公钥值记录在程序集清单中。

C# 编译器还会根据整个程序集的内容（CIL 代码、元数据等）生成一个哈希码。正如你在第 6 章中回忆的那样，*哈希码*是一个对于固定输入在统计上唯一的数值。因此，如果你修改了 .NET 程序集的任何方面（即使是字符串字面量中的一个字符），编译器都会产生一个不同的哈希码。此哈希码与`*.snk`文件中的私钥数据结合，生成一个嵌入在程序集 CLR 头数据中的数字签名。图 14-15 说明了强命名程序集的过程。

![9781484213339_Fig14-15.jpg](img/image01749.jpeg)

图 14-15. 在编译时，会生成一个数字签名并嵌入到程序集中，该签名部分基于公钥和私钥数据

请理解，实际的`private key`数据不会出现在清单中的任何位置，它仅用于（与生成的哈希码一起）对程序集的内容进行数字签名。再次强调，使用公钥/私钥数据的全部目的是确保在 .NET 世界中，没有两个公司、部门或个人具有相同的身份。无论如何，一旦分配强名称的过程完成，该程序集就可以安装到全局程序集缓存（GAC）中。

![Image](img/image01664.jpeg) **注意** 强名称还提供了一定程度的保护，防止潜在的恶意篡改程序集的内容。鉴于此，为每个程序集（包括`*.exe`程序集）提供强名称被认为是 .NET 的最佳实践，无论它是否部署到 GAC。

# 在命令行生成强名称

让我们逐步完成为本章前面创建的`CarLibrary`程序集分配强名称的过程。如今，你很可能使用 Visual Studio 生成所需的`*.snk`文件。然而，在过去（大约 2003 年），为程序集进行强签名的唯一选择是在命令行中完成。让我们看看如何做到这一点。

首要任务是使用`sn.exe`实用工具生成所需的密钥数据。尽管此工具有许多命令行选项，但目前你只需要关注`-k`标志，它指示工具生成一个包含公钥/私钥信息的新文件。

在你的 C 盘上创建一个名为`MyTestKeyPair`的新文件夹，并使用开发人员命令提示符切换到该目录。接下来，发出以下命令以生成一个名为`MyTestKeyPair.snk`的文件：

```
sn –k MyTestKeyPair.snk
```

现在你已经有了密钥数据，你需要告诉 C# 编译器`MyTestKeyPair.snk`的确切位置。回想一下本章前面内容，当你使用 Visual Studio 创建任何新的 C# 项目工作区时，其中一个初始项目文件（位于解决方案资源管理器的 Properties 节点下）名为`AssemblyInfo.cs`。此文件包含许多描述程序集本身的属性。可以将`[AssemblyKeyFile]`程序集级别属性添加到你的`AssemblyInfo.cs`文件中，以告知编译器有效`*.snk`文件的位置。只需将路径指定为字符串参数即可。示例如下：

```
[assembly: AssemblyKeyFile(@"C:\MyTestKeyPair\MyTestKeyPair.snk")]
```

![Image](img/image01664.jpeg) **注意** 当你手动指定`[AssemblyKeyFile]`属性时，Visual Studio 会生成一个警告，提示你使用`csc.exe`的`/keyfile`选项或通过 Visual Studio 属性窗口建立密钥文件。稍后你将使用 IDE 执行此操作（因此可以忽略生成的警告）。

由于共享程序集的版本是强名称的一个方面，因此为`CarLibrary.dll`选择版本号是一个必要的细节。在`AssemblyInfo.cs`文件中，你会发现另一个名为`[AssemblyVersion]`的属性。最初，该值设置为`1.0.0.0`。

```
[assembly: AssemblyVersion("1.0.0.0")]
```

.NET 版本号由四个部分组成（<*主版本*>.<*次版本*>.<*生成号*>.<*修订号*>）。虽然指定版本号完全由你决定，但你可以指示 Visual Studio 使用通配符令牌（而不是特定的生成号和修订号值）在每次编译时自动递增生成号和修订号。在此示例中你无需这样做；不过，请考虑以下内容：

```
// 格式：<主版本号>.<次版本号>.<生成号>.<修订号>
// 版本号每个部分的有效值介于 0 和 65535 之间。
[assembly: AssemblyVersion("1.0.*")]
```

此时，C# 编译器拥有了生成强名称数据所需的所有信息（因为你没有通过`[AssemblyCulture]`属性指定唯一的区域性值，所以你“继承”了当前计算机的区域性，在我的情况下是美国英语）。

编译你的`CarLibrary`代码库，使用`ildasm.exe`打开你的程序集，并检查清单。你现在会看到一个新的`.publickey`标签用于记录完整的公钥信息，而`.ver`令牌记录了通过`[AssemblyVersion]`属性指定的版本（参见图 14-16）。

![9781484213339_Fig14-16.jpg](img/image01750.jpeg)

图 14-16. 强命名的程序集在清单中记录公钥

太好了！此时，你可以将共享的`CarLibrary.dll`程序集部署到 GAC。但是，请记住，如今的 .NET 开发人员可以使用 Visual Studio 通过友好的用户界面（而不是晦涩的`sn.exe`命令行工具）来创建强命名的程序集。在了解如何操作之前，请确保从你的`AssemblyInfo.cs`文件中删除（或注释掉）以下代码行（假设你在本文的这一部分手动添加了此行）：

```
// [assembly: AssemblyKeyFile(@"C:\MyTestKeyPair\MyTestKeyPair.snk")]
```

# 使用 Visual Studio 生成强名称



Visual Studio 允许你通过项目的“属性”页面指定现有 `*.snk` 文件的位置，也可以生成新的 `*.snk` 文件。要为 `CarLibrary` 项目创建新的 `*.snk` 文件，首先双击解决方案资源管理器中的“属性”图标，然后选择“签名”选项卡。接着，选中“为程序集签名”复选框，并从下拉列表中选择 `<新建...>` 选项（参见图 14-17）。

![9781484213339_Fig14-17.jpg](img/image01751.jpeg)

图 14-17. 使用 Visual Studio 创建新的 `*.snk` 文件

完成此操作后，系统会要求你为新的 `*.snk` 文件提供一个名称（例如 `myKeyPair.snk`），并且你可以选择为文件设置密码保护（本示例中不需要）；参见图 14-18。

![9781484213339_Fig14-18.jpg](img/image01752.jpeg)

图 14-18. 使用 Visual Studio 命名新的 `*.snk` 文件

此时，你将在解决方案资源管理器中看到你的 `*.snk` 文件（图 14-19）。每次生成应用程序时，这些数据都将用于为程序集分配正确的强名称。

![9781484213339_Fig14-19.jpg](img/image01753.jpeg)

图 14-19. Visual Studio 现在将在每次编译时使用强名称对程序集进行签名

![Image](img/image01664.jpeg) **注意** 回想一下，属性编辑器的“应用程序”选项卡提供了一个名为“程序集信息”的按钮。单击该按钮会显示一个对话框，允许你设置许多程序集级别的属性，包括版本号、版权信息等。

## 将具有强名称的程序集安装到 GAC 中

最后一步是将（现已具有强名称的）`CarLibrary.dll` 安装到 GAC 中。虽然在生产环境中将程序集部署到 GAC 的首选方法是创建安装包（使用诸如 InstallShield 之类的商业安装程序），但 .NET Framework SDK 附带了一个名为 `gacutil.exe` 的命令行工具，该工具对于快速测试非常有用。

![Image](img/image01664.jpeg) **注意** 你必须拥有管理员权限才能与计算机上的 GAC 进行交互。请务必以管理员身份运行命令窗口。

表 14-1 记录了 `gacutil.exe` 的一些相关选项（运行程序时指定 `/?` 标志可查看每个选项）。

表 14-1. `gacutil.exe` 的各种选项

| 选项 | 含义 |
| --- | --- |
| `-i` | 将具有强名称的程序集安装到 GAC 中 |
| `-u` | 从 GAC 中卸载程序集 |
| `-l` | 显示 GAC 中的程序集（或特定程序集） |

要使用 `gacutil.exe` 安装具有强名称的程序集，首先打开命令提示符，然后切换到包含 `CarLibrary.dll` 的目录。示例如下（你的路径可能不同）：

```
cd C:\MyCode\CarLibrary\bin\Debug
```

接下来，使用 `-i` 命令安装库，如下所示：

```
gacutil /i CarLibrary.dll
```

完成此操作后，你可以通过指定 `-l` 命令来验证库是否已部署，如下所示（请注意，使用 `-l` 命令时省略文件扩展名）：

```
gacutil /l CarLibrary
```

如果一切正常，你应该会在控制台窗口中看到以下输出（你会看到一个唯一的 `PublicKeyToken` 值，这是预期的）：

```
The Global Assembly Cache contains the following assemblies:

CarLibrary, Version=1.0.0.0, Culture=neutral, PublicKeyToken=33a2bc294331e8b9, processorArchitecture=MSIL

Number of items = 1
```

此外，如果你导航到 `C:\Windows\Microsoft.NET\assembly\GAC_MSIL`，你会发现一个带有正确子目录结构的新 `CarLibrary` 文件夹（参见图 14-20）。

![9781484213339_Fig14-20.jpg](img/image01754.jpeg)

图 14-20. GAC 中共享的 `CarLibrary` 程序集

# 使用共享程序集

在构建使用共享程序集的应用程序时，与使用私有程序集的唯一区别在于你如何使用 Visual Studio 引用该库。实际上，就工具而言，没有任何区别——你仍然使用“添加引用”对话框。

当你需要引用私有程序集时，可以使用“浏览”按钮导航到 GAC 的正确子目录。但是，你也可以直接导航到具有强名称的程序集的位置（例如类库项目的 `/bin/debug` 文件夹）并引用该副本。当 Visual Studio 找到具有强名称的库时，它不会将该库复制到客户端应用程序的输出文件夹中。无论如何，图 14-21 显示了被引用的库。

![9781484213339_Fig14-21.jpg](img/image01755.jpeg)

图 14-21. 使用 Visual Studio 引用具有强名称的共享 `CarLibrary`（版本 1.0.0.0）

为了说明这一点，创建一个名为 `SharedCarLibClient` 的新 C# 控制台应用程序项目，并按照上述方法引用你的 `CarLibrary.dll` 程序集。如你所愿，你现在可以在解决方案资源管理器的“引用”文件夹中看到一个图标。如果你选择此图标，然后查看“属性”窗口（可从 Visual Studio 的“视图”菜单访问），你会注意到所选 `CarLibrary` 的“复制本地”属性现在设置为 False。无论如何，在你的新客户端应用程序中编写以下测试代码：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

using CarLibrary;

namespace SharedCarLibClient
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** Shared Assembly Client *****");
      SportsCar c = new SportsCar();
      c.TurboBoost();
      Console.ReadLine();
    }
  }
}
```

编译客户端应用程序后，使用 Windows 资源管理器导航到包含 `SharedCarLibClient.exe` 的目录，并注意 Visual Studio *没有*将 `CarLibrary.dll` 复制到客户端的应用程序目录。当你引用其清单包含 `.publickey` 值的程序集时，Visual Studio 会假定具有强名称的程序集将部署到 GAC，因此不会费心复制该二进制文件。

# 探索 SharedCarLibClient 的清单

回想一下，当你为程序集生成强名称时，整个公钥都会记录在程序集清单中。与此相关，当客户端引用具有强名称的程序集时，其清单会记录完整公钥的压缩哈希值，由 `.publickeytoken` 标签表示。如果你使用 `ildasm.exe` 打开 `SharedCarLibClient.exe` 的清单，你会发现以下内容（你的公钥令牌值当然会不同，因为它是根据公钥值计算得出的）：

```
.assembly extern CarLibrary
{
  .publickeytoken = (33 A2 BC 29 43 31 E8 B9 )
  .ver 1:0:0:0
}
```

如果你将客户端清单中记录的公钥令牌值与 GAC 中显示的公钥令牌值进行比较，你会发现它们完全匹配。回想一下，公钥代表了具有强名称的程序集标识的一个方面。鉴于此，CLR 只会加载名为 `CarLibrary`、版本为 `1.0.0.0` 且其公钥可以哈希为值 `33A2BC294331E8B9` 的程序集。如果 CLR 在 GAC 中找不到符合此描述的程序集（并且在客户端目录中找不到名为 `CarLibrary` 的私有程序集），则会抛出 `FileNotFoundException` 异常。

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 14 章` 子目录中找到 `SharedCarLibClient` 应用程序。

# 配置共享程序集



与私有程序集类似，共享程序集也可以使用客户端`*.config`文件进行配置。当然，由于共享程序集部署在已知位置（GAC），因此不需要像私有程序集那样使用`<privatePath>`元素（尽管如果客户端同时使用共享和私有程序集，`<privatePath>`元素可能仍会存在于`*.config`文件中）。

每当需要指示 CLR 绑定到特定程序集的*不同*版本，从而有效绕过客户端清单中记录的值时，都可以将应用程序配置文件与共享程序集结合使用。这出于多种原因可能非常有用。例如，假设您已发布程序集的 1.0.0.0 版本，后来发现了一个重大错误。一种纠正措施是重建客户端应用程序，使其引用无错误程序集的正确版本（例如 1.1.0.0），并将更新后的客户端和新库重新分发给每台目标计算机。

另一种选择是发布新的代码库和一个`*.config`文件，该文件自动指示运行时绑定到新的（无错误）版本。只要新版本已安装到 GAC 中，原始客户端就可以在不重新编译、重新分发或担心需要更新简历的情况下运行。

再举一个例子：您已经发布了无错误程序集的第一个版本（1.0.0.0），一两个月后，您向程序集添加了新功能，生成了 2.0.0.0 版本。显然，针对 1.0.0.0 版本编译的现有客户端应用程序对这些新类型一无所知，因为它们的代码库没有引用它们。

然而，新的客户端应用程序希望引用 2.0.0.0 版本中的新功能。在.NET 下，您可以自由地将 2.0.0.0 版本分发到目标计算机，并让 2.0.0.0 版本与旧版 1.0.0.0 版本并行运行。如有必要，可以使用应用程序配置文件将现有客户端动态重定向到加载 2.0.0.0 版本（以获取实现改进），而无需重新编译和重新部署客户端应用程序。

# 冻结当前共享程序集

为了说明如何动态绑定到共享程序集的特定版本，请打开 Windows 资源管理器，将已编译的`CarLibrary.dll`程序集（1.0.0.0）的当前版本复制到一个单独的子目录中（我将其命名为`CarLibrary Version 1.0.0.0`），以表示冻结此版本（参见图 14-22）。

![9781484213339_Fig14-22.jpg](img/image01756.jpeg)

图 14-22. 冻结`CarLibrary.dll`的当前版本

# 构建共享程序集版本 2.0.0.0

现在，打开现有的`CarLibrary`项目，并使用一个名为`MusicMedia`的新`enum`类型更新代码库，该类型定义了以下四种可能的音乐设备。

```
// Which type of music player does this car have?
public enum MusicMedia
{
  musicCd,
  musicTape,
  musicRadio,
  musicMp3
}
```

此外，向`Car`类型添加一个新的公共方法，允许调用者打开其中一个给定的媒体播放器（如有必要，请确保导入`System.Windows.Forms`命名空间），如下所示：

```
public abstract class Car
{
...
  public void TurnOnRadio(bool musicOn, MusicMedia mm)
  {
    if(musicOn)
      MessageBox.Show(string.Format("Jamming {0}", mm));
    else
      MessageBox.Show("Quiet time...");
  }
}
```

如下所示，更新`Car`类的构造函数以显示一个`MessageBox`，确认您确实在使用`CarLibrary` 2.0.0.0：

```
public abstract class Car
{
...
  public Car()
  {
    MessageBox.Show("CarLibrary Version 2.0!");
  }
  public Car(string name, int maxSp, int currSp)
  {
    MessageBox.Show("CarLibrary Version 2.0!");
    PetName = name; MaxSpeed = maxSp; CurrentSpeed = currSp;
  }
...
}
```

最后但同样重要的是，在重新编译新库之前，将版本更新为 2.0.0.0。回想一下，您可以通过双击解决方案资源管理器中的“属性”图标，然后单击“应用程序”选项卡上的“程序集信息”按钮，以可视方式执行此操作。完成后，只需更新程序集版本号（参见图 14-23）。

![9781484213339_Fig14-23.jpg](img/image01757.jpeg)

图 14-23. 将`CarLibrary.dll`的版本号设置为 2.0.0.0

如果您查看项目的`\bin\Debug`文件夹，您会看到该程序集的新版本（2.0.0.0），而 1.0.0.0 版本安全地存储在`CarLibrary Version 1.0.0.0`目录中。使用`gacutil.exe`将此新程序集安装到 4.0 GAC 中，如本章前面所述。请注意，您现在拥有同一程序集的两个版本（参见图 14-24）。

![9781484213339_Fig14-24.jpg](img/image01758.jpeg)

图 14-24. 共享程序集的并行执行

如果通过双击 Windows 资源管理器中的图标来运行当前的`SharedCarLibClient.exe`程序，您应该*不会*看到“CarLibrary Version 2.0!”消息框出现，因为清单明确请求的是 1.0.0.0 版本。那么，如何指示 CLR 绑定到 2.0.0.0 版本呢？问得好！

![Image](img/image01664.jpeg) **注意** Visual Studio 在编译应用程序时会自动重置引用！因此，如果在 Visual Studio 中运行`SharedCarLibClient.exe`应用程序，它将获取`CarLibrary.dll`版本 2.0.0.0！如果您不小心以这种方式运行了应用程序，只需删除当前的`CarLibrary.dll`引用，然后选择版本 1.0.0.0（我建议您将其放在名为`CarLibrary Version 1.0.0.0`的文件夹中）。

# 动态重定向到共享程序集的特定版本

当您想要告诉 CLR 加载清单中列出的版本以外的共享程序集版本时，可以构建一个包含`<dependentAssembly>`元素的`*.config`文件。这样做时，您需要创建一个`<assemblyIdentity>`子元素，该子元素指定客户端清单中列出的程序集的友好名称（在此示例中为`CarLibrary`）以及一个可选的`culture`属性（如果您想使用计算机的默认区域性，则可以将其分配为空字符串或完全省略）。此外，`<dependentAssembly>`元素将定义一个`<bindingRedirect>`子元素，以定义清单中*当前*的版本（通过`oldVersion`属性）以及要加载的 GAC 中的版本（通过`newVersion`属性）。

更新`SharedCarLibClient`应用程序目录中名为`SharedCarLibClient.exe.config`的当前配置文件，使其包含以下 XML 数据。

![Image](img/image01664.jpeg) **注意** 您的公钥令牌值将与您在以下标记中看到的不同。要查找您的公钥令牌值，请回想一下，您可以将客户端打开到`ildasm.exe`中，双击 MANIFEST 图标，然后将值复制到剪贴板（请务必删除空格！）。

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <!--Runtime binding info -->
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="CarLibrary"
                          publicKeyToken="64ee9364749d8328"
                          culture="neutral"/>
        <bindingRedirect oldVersion= "1.0.0.0"
                         newVersion= "2.0.0.0"/>
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>
```

现在，通过从 Windows 资源管理器中双击可执行文件来运行`SharedCarLibClient.exe`程序。您应该会看到版本 2.0.0.0 已加载的消息。



多个`<dependentAssembly>`元素可以出现在客户端的配置文件中。尽管本示例不需要，但假设`SharedCarLibClient.exe`的清单也引用了名为`MathLibrary`的程序集的 2.5.0.0 版本。如果你希望将`MathLibrary`重定向到 3.0.0.0 版本（除了将`CarLibrary`重定向到 2.0.0.0 版本之外），`SharedCarLibClient.exe.config`文件将如下所示：

```
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <!-- Controls Binding to CarLibrary -->
      <dependentAssembly>
        <assemblyIdentity name="CarLibrary"
                          publicKeyToken="64ee9364749d8328"
                          culture=""/>
        <bindingRedirect oldVersion= "1.0.0.0" newVersion= "2.0.0.0"/>
      </dependentAssembly>

<!-- Controls Binding to MathLibrary -->
      <dependentAssembly>
        <assemblyIdentity name="MathLibrary"
                          publicKeyToken="64ee9364749d8328"
                          culture=""/>
        <bindingRedirect oldVersion= "2.5.0.0" newVersion= "3.0.0.0"/>
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>
```

**注意**：可以通过`oldVersion`属性指定旧版本号的范围；例如，`<bindingRedirect oldVersion="1.0.0.0-1.2.0.0" newVersion="2.0.0.0"/>`告知 CLR 对于 1.0.0.0 到 1.2.0.0 范围内的任何旧版本，都使用 2.0.0.0 版本。

# 理解发布者策略程序集

接下来要探讨的配置问题是*发布者策略程序集*的作用。正如你刚才所见，可以构建`*.config`文件来绑定到共享程序集的特定版本，从而绕过客户端清单中记录的版本。这固然很好，但想象一下，你是一名管理员，现在需要重新配置某台机器上的*所有*客户端应用程序，使其重新绑定到`CarLibrary.dll`程序集的 2.0.0.0 版本。鉴于配置文件的严格命名约定，你需要在众多位置重复相同的 XML 内容（假设你确实知道使用`CarLibrary`的可执行文件的位置）。显然，这将是一场维护噩梦。

发布者策略允许给定程序集的发布者（你、你的部门、你的公司或其他实体）随关联程序集的最新版本一起，将一个`*.config`文件的二进制版本部署到 GAC 中。这种方法的好处是，客户端应用程序目录*无需*包含特定的`*.config`文件。相反，CLR 会读取当前清单并尝试在 GAC 中找到请求的版本。但是，如果 CLR 找到了发布者策略程序集，它将读取嵌入的 XML 数据，并*在 GAC 级别*执行请求的重定向。

发布者策略程序集是在命令行中使用名为`al.exe`的.NET 实用工具创建的。尽管该工具提供了许多选项，但构建发布者策略程序集只需传入以下输入参数：

*   包含重定向指令的`*.config`或`*.xml`文件的位置
*   生成的发布者策略程序集的名称
*   用于签名发布者策略程序集的`*.snk`文件的位置
*   分配给正在构建的发布者策略程序集的版本号

如果你想要构建一个控制`CarLibrary.dll`的发布者策略程序集，命令集如下（必须在命令窗口的单行内输入）：

```
al /link:CarLibraryPolicy.xml /out:policy.1.0.CarLibrary.dll
/keyf:C:\MyKey\myKey.snk /v:1.0.0.0
```

这里，XML 内容包含在一个名为`CarLibraryPolicy.xml`的文件中。输出文件的名称（必须采用`policy.<major>.<minor>.assemblyToConfigure`格式）通过明显的`/out`标志指定。此外，请注意，包含公钥/私钥对的文件名也需要通过`/keyf`选项提供。记住，发布者策略文件是共享的，因此必须具有强名称！

一旦`al.exe`工具执行完毕，结果将是一个新的程序集，可以将其放入 GAC，从而强制所有客户端绑定到`CarLibrary.dll`的 2.0.0.0 版本，而无需使用特定的客户端应用程序配置文件。使用这种技术，你可以为所有使用现有程序集特定版本（或版本范围）的应用程序设计一个机器范围的重定向。

# 禁用发布者策略

现在，假设你（作为系统管理员）已将发布者策略程序集（以及相关程序集的最新版本）部署到客户端机器的 GAC 中。幸运的是，十个受影响的应用程序中有九个成功重新绑定到了 2.0.0.0 版本。然而，剩下的那个客户端应用程序（无论出于何种原因）在访问`CarLibrary.dll` 2.0.0.0 时崩溃了。（众所周知，构建 100%向后兼容的软件几乎是不可能的。）

在这种情况下，可以为特定的问题客户端构建一个配置文件，指示 CLR*忽略*GAC 中安装的任何发布者策略文件。其他乐于使用最新.NET 程序集的客户端应用程序将简单地通过已安装的发布者策略程序集进行重定向。要逐个客户端地禁用发布者策略，请创建一个（正确命名的）`*.config`文件，使用`<publisherPolicy>`元素并将`apply`属性设置为`no`。这样做之后，CLR 将加载客户端清单中最初列出的程序集版本。

```
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <publisherPolicy apply="no" />
    </assemblyBinding>
  </runtime>
</configuration>
```

## 理解`<codeBase>`元素

应用程序配置文件还可以指定*代码库*。`<codeBase>`元素可用于指示 CLR 探测位于任意位置（例如网络端点或客户端应用程序目录之外的任意机器路径）的依赖程序集。

如果分配给`<codeBase>`元素的值位于远程机器上，则该程序集将按需下载到 GAC 中一个称为*下载缓存*的特定目录。根据你学到的关于将程序集部署到 GAC 的知识，可以理解从`<codeBase>`元素加载的程序集需要被分配一个强名称（毕竟，CLR 还能如何将远程程序集安装到 GAC 呢？）。如果你感兴趣，可以通过向`gacutil.exe`提供`/ldl`选项来查看机器下载缓存的内容，如下所示：

```
gacutil /ldl
```

**注意**：从技术上讲，`<codeBase>`元素可用于探测没有强名称的程序集。但是，程序集的位置必须相对于客户端的应用程序目录（因此，它只是`<privatePath>`元素的一种替代方案）。

要查看`<codeBase>`元素的实际应用，请创建一个名为`CodeBaseClient`的控制台应用程序项目，设置对`CarLibrary.dll`版本 2.0.0.0 的引用，并按如下方式更新初始文件：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

using CarLibrary;
```


```csharp
namespace CodeBaseClient
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** 玩转 CodeBases *****");
            SportsCar c = new SportsCar();
            Console.WriteLine("已分配跑车。");
            Console.ReadLine();
        }
    }
}
```

假设 `CarLibrary.dll` 已部署到全局程序集缓存（GAC）中，你可以直接运行该程序。然而，为了演示 `<codeBase>` 元素的用法，请在 `C:` 驱动器下创建一个新文件夹（例如 `C:\MyAsms`），并将 `CarLibrary.dll` 版本 2.0.0.0 的副本放入此目录。

现在，向 `CodeBaseClient` 项目添加一个 `App.config` 文件（或编辑现有的 `App.config`），并编写以下 XML 内容（请注意，你的 `.publickeytoken` 值会有所不同；请根据需要查阅 GAC）：

```xml
<configuration>
...
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="CarLibrary" publicKeyToken="33A2BC294331E8B9"
                          culture="neutral"/>
        <codeBase version="2.0.0.0" href="file:///C:/MyAsms/CarLibrary.dll" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>
```

如你所见，`<codeBase>` 元素嵌套在 `<assemblyIdentity>` 元素内，后者使用 `name` 和 `publicKeyToken` 属性来指定友好名称和关联的 `publicKeyToken` 值。`<codeBase>` 元素本身指定了要加载的程序集的版本和位置（通过 `href` 属性）。如果你从 GAC 中删除 `CarLibrary.dll` 的 2.0.0.0 版本，该客户端仍能成功运行，因为 CLR 能够定位到 `C:\MyAsms` 下的外部程序集。

![Image](img/image01664.jpeg) **注意** 如果你将程序集随意放置在开发机器的任意位置，实际上是在重新创建系统注册表（以及相关的 DLL 地狱），因为如果你移动或重命名包含二进制文件的文件夹，当前的绑定将会失败。因此，请谨慎使用 `<codeBase>`。

`<codeBase>` 元素在引用位于远程网络机器上的程序集时也很有用。假设你有权限访问位于 `http://www.MySite.com` 的文件夹。要将远程的 `*.dll` 下载到本地机器的 GAC 下载缓存中，你可以按如下方式更新 `<codeBase>` 元素：

```xml
<codeBase version="2.0.0.0"
  href="http://www.MySite.com/Assemblies/CarLibrary.dll" />
```

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 14 章` 子目录中找到 `CodeBaseClient` 应用程序。

# System.Configuration 命名空间

目前，本章中展示的所有 `*.config` 文件都使用了由 CLR 读取的知名 XML 元素，以解析外部程序集的位置。除了这些已识别的元素之外，客户端配置文件完全可以包含与绑定策略无关的应用程序特定数据。因此，.NET Framework 提供了一个命名空间，允许你以编程方式读取客户端配置文件中的数据，这并不令人意外。

`System.Configuration` 命名空间提供了一小组类型，你可以使用它们从客户端的 `*.config` 文件中读取自定义数据。这些自定义设置必须包含在 `<appSettings>` 元素的作用域内。`<appSettings>` 元素包含任意数量的 `<add>` 元素，这些元素定义了可通过编程方式获取的键值对。

例如，假设你有一个名为 `AppConfigReaderApp` 的控制台应用程序项目的 `App.config` 文件，该文件定义了两个应用程序特定的值，如下所示：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
  </startup>

<!-- 自定义应用设置 -->
  <appSettings>
    <add key="TextColor" value="Green" />
    <add key="RepeatCount" value="8" />
  </appSettings>
</configuration>
```

读取这些值以供客户端应用程序使用，只需调用 `System.Configuration.AppSettingsReader` 类型的实例方法 `GetValue()` 即可。如下代码所示，`GetValue()` 的第一个参数是 `*.config` 文件中键的名称，而第二个参数是该键的底层类型（通过 C# 的 `typeof` 运算符获取）：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

using System.Configuration;

namespace AppConfigReaderApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** 读取 <appSettings> 数据 *****\n");

            // 从 *.config 文件中获取自定义数据。
            AppSettingsReader ar = new AppSettingsReader();
            int numbOfTimes = (int)ar.GetValue("RepeatCount", typeof(int));
            string textColor = (string)ar.GetValue("TextColor", typeof(string));

            Console.ForegroundColor =
                (ConsoleColor)Enum.Parse(typeof(ConsoleColor), textColor);

            // 现在正确打印消息。
            for (int i = 0; i < numbOfTimes; i++)
                Console.WriteLine("你好！");
            Console.ReadLine();
        }
    }
}
```

![Image](img/image01664.jpeg) **源代码** 你可以在 `第 14 章` 子目录中找到 `AppConfigReaderApp` 应用程序。

# 配置文件架构文档

在本章中，你了解了 XML 配置文件的作用。这里，你重点学习了可以添加到 `<runtime>` 元素中的一些设置，这些设置控制 CLR 如何尝试定位外部所需的库。随着你继续学习本书的后续章节（并在本书之外开始构建更大规模的软件），你会很快注意到 XML 配置文件的使用非常普遍。

可以肯定的是，.NET 平台在许多 API 中都使用了 `*.config` 文件。例如，在第 25 章中，你将看到 Windows Communication Foundation (WCF) 使用配置文件来建立复杂的网络设置。在本书后面通过 ASP.NET 研究 Web 开发时，你会很快注意到 `web.config` 文件包含与桌面 `App.config` 文件相同类型的指令。

由于一个给定的 .NET 配置文件可能包含大量指令，你应该知道这个 XML 文件的完整架构在 .NET 帮助系统中已有文档记录。具体来说，如果你在帮助系统中搜索主题 *Configuration File Schema for the .NET Framework*，你将获得每个元素的详细解释（参见图 14-25）。

![9781484213339_Fig14-25.jpg](img/image01759.jpeg)

图 14-25. XML 配置文件在 .NET 帮助系统中有完整的文档

## 总结

本章探讨了 .NET 类库（即 .NET `*.dll`）的作用。如你所见，类库是包含旨在跨多个项目重用的逻辑的 .NET 二进制文件。回顾一下，库可以通过两种主要方式部署，即私有方式和共享方式。私有程序集部署到客户端文件夹或其子目录中，前提是你有正确的 XML 配置文件。共享程序集是机器上任何应用程序都可以使用的库，并且也会受到客户端配置文件中设置的影响。

你学习了共享程序集如何带有“强名称”，这本质上为 CLR 眼中的库建立了唯一标识。此外，你还了解了在共享库的开发和部署过程中使用的各种命令行工具（`sn.exe` 和 `gacutil.exe`）。


# 类型反射、后期绑定与基于特性的编程

如第 14 章所示，程序集是.NET 宇宙中的基本部署单元。借助 Visual Studio（以及众多其他 IDE）内置的对象浏览器，你可以检查项目引用的程序集集合中的类型。此外，诸如`ildasm.exe`之类的外部工具允许你窥探给定.NET 二进制文件底层的 CIL 代码、类型元数据和程序集清单。除了这种设计时对.NET 程序集的检查之外，你还可以使用`System.Reflection`命名空间以*编程方式*获取相同的信息。为此，本章的首要任务是定义反射的作用以及.NET 元数据的必要性。

本章的其余部分将探讨一系列紧密相关的主题，所有这些主题都依赖于反射服务。例如，你将了解.NET 客户端如何利用动态加载和后期绑定来激活其在编译时未知的类型。你还将学习如何通过使用系统提供的和自定义的特性，将自定义元数据插入到.NET 程序集中。为了将这些（看似深奥的）主题具体化，本章最后将演示如何构建几个“可插入对象”，你可以将它们插入到一个可扩展的桌面 GUI 应用程序中。

# 类型元数据的必要性

使用元数据完整描述类型（类、接口、结构、枚举和委托）的能力是.NET 平台的一个关键要素。众多.NET 技术，例如 Windows Communication Foundation (WCF) 和对象序列化，都需要能够在运行时发现类型的格式。此外，跨语言互操作性、众多编译器服务以及 IDE 的 IntelliSense 功能都依赖于对*类型*的具体描述。

回想一下，`ildasm.exe`实用程序允许你使用`Ctrl+M`键盘选项查看程序集的类型元数据（参见第 1 章）。因此，如果你使用`ildasm.exe`打开本书中创建的任何`*.dll`或`*.exe`程序集（例如第 14 章中创建的`CarLibrary.dll`），然后按`Ctrl+M`，你将找到相关的类型元数据（参见图 15-1）。

![9781484213339_Fig15-01.jpg](img/image01760.jpeg)

图 15-1. 使用`ildasm.exe`查看程序集元数据

如你所见，`ildasm.exe`显示的.NET 类型元数据非常详细（实际的二进制格式要紧凑得多）。事实上，如果我要列出代表`CarLibrary.dll`程序集的完整元数据描述，它将跨越好几页。鉴于这样做会浪费大量纸张，我们只窥探一下`CarLibrary.dll`程序集的一些关键元数据描述。

**注意** 在接下来的几节中，不必过于关注每一条.NET 元数据的确切语法。需要理解的重点是，.NET 元数据描述性非常强，它列出了给定代码库中内部定义的（以及外部引用的）每个类型。

### 查看`EngineState`枚举的（部分）元数据

当前程序集中定义的每个类型都使用`TypeDef #n`标记进行记录（其中`TypeDef`是*类型定义*的缩写）。如果所描述的类型使用了在另一个独立的.NET 程序集中定义的类型，则引用的类型使用`TypeRef #n`标记进行记录（其中`TypeRef`是*类型引用*的缩写）。`TypeRef`标记是一个指向外部程序集中被引用类型完整元数据定义的指针（可以这样理解）。简而言之，.NET 元数据是一组表，清晰地标记了所有类型定义（`TypeDef`s）和引用的类型（`TypeRef`s），所有这些都可以使用`ildasm.exe`的元数据窗口查看。

就`CarLibrary.dll`而言，一个`TypeDef`是`CarLibrary.EngineState`枚举的元数据描述（你的编号可能不同；`TypeDef`编号基于 C#编译器处理文件的顺序）。

```
TypeDef #2 (02000003)

TypDefName: CarLibrary.EngineState (02000003)
  Flags     : [Public] [AutoLayout] [Class] [Sealed] [AnsiClass] (00000101)
  Extends   : 01000001 [TypeRef] System.Enum
  Field #1 (04000006)

Field Name: value__ (04000006)
    Flags     : [Public] [SpecialName] [RTSpecialName] (00000606)
    CallCnvntn: [FIELD]
    Field type: I4

Field #2 (04000007)

Field Name: engineAlive (04000007)
  Flags     : [Public] [Static] [Literal] [HasDefault] (00008056)
  DefltValue: (I4) 0
  CallCnvntn: [FIELD]
  Field type: ValueClass CarLibrary.EngineState
...
```

这里，`TypDefName`标记用于建立给定类型的名称，在本例中是自定义的`CarLibrary.EngineState`枚举。`Extends`元数据标记用于记录给定.NET 类型的基类型（在本例中，是引用的类型`System.Enum`）。枚举的每个字段都使用`Field #n`标记进行标记。为简洁起见，我只列出了`CarLibrary.EngineState.engineAlive`的元数据。

### 查看`Car`类型的（部分）元数据

以下是`Car`类的部分转储，说明了以下几点：

* 字段如何根据.NET 元数据定义
* 方法如何通过.NET 元数据记录
* 自动属性如何在.NET 元数据中表示

```
TypeDef #3 (02000004)

TypDefName: CarLibrary.Car (02000004)
  Flags : [Public] [AutoLayout] [Class] [Abstract]
          [AnsiClass] [BeforeFieldInit] (00100081)
  Extends : 01000002 [TypeRef] System.Object
...

Field #2 (0400000a)

Field Name: <PetName>k__BackingField (0400000A)
  Flags     : [Private] (00000001)
  CallCnvntn: [FIELD]
  Field type: String

...

Method #1 (06000001)

MethodName: get_PetName (06000001)
    Flags      : [Public] [HideBySig] [ReuseSlot] [SpecialName] (00000886)
    RVA        : 0x000020d0
    ImplFlags  : [IL] [Managed] (00000000)
    CallCnvntn: [DEFAULT]
    hasThis
    ReturnType: String
    No arguments.

...

Method #2 (06000002)

MethodName: set_PetName (06000002)
  Flags     : [Public] [HideBySig] [ReuseSlot] [SpecialName] (00000886)
  RVA       : 0x000020e7
  ImplFlags : [IL] [Managed] (00000000)
  CallCnvntn: [DEFAULT]
  hasThis
  ReturnType: Void
  1 Arguments
    Argument #1: String
  1 Parameters
    (1) ParamToken : (08000001) Name : value flags: [none] (00000000)
...

Property #1 (17000001)

Prop.Name : PetName (17000001)
    Flags     : [none] (00000000)
    CallCnvntn: [PROPERTY]
    hasThis
    ReturnType: String
    No arguments.
    DefltValue:
    Setter : (06000002) set_PetName
    Getter : (06000001) get_PetName
    0 Others
...
```

首先，请注意`Car`类元数据标记了该类型的基类（`System.Object`），并包含了描述该类型如何构造的各种标志（例如，`[Public]`、`[Abstract]`等）。方法（例如`Car`的构造函数）则根据其参数、返回值和名称进行描述。



注意自动属性如何导致编译器生成一个私有的后备字段（名为`<PetName>k__BackingField`）和两个编译器生成的方法（对于读写属性），在此示例中，这两个方法名为`get_PetName()`和`set_PetName()`。最后，实际属性使用.NET 元数据`Getter`/`Setter`标记映射到内部的`get`/`set`方法。

### 检查`TypeRef`

回想一下，程序集的元数据不仅会描述内部类型集（`Car`、`EngineState`等），还会描述内部类型引用的任何外部类型。例如，鉴于`CarLibrary.dll`定义了两个枚举，你会发现一个`System.Enum`类型的`TypeRef`块，如下所示：

```
TypeRef #1 (01000001)

Token:              0x01000001
ResolutionScope:    0x23000001
TypeRefName:        System.Enum
```

# 记录定义程序集

`ildasm.exe`元数据窗口还允许你使用`Assembly`标记查看描述程序集本身的.NET 元数据。从以下（部分）列表中可以看出，`Assembly`表中记录的信息（惊喜吧！）与通过`MANIFEST`图标查看的信息相同。以下是`CarLibrary.dll`（版本 2.0.0.0）清单的部分转储：

```
Assembly

Token: 0x20000001
  Name : CarLibrary
  Public Key    : 00 24 00 00 04 80 00 00 // 等等...

Hash Algorithm : 0x00008004
  Major Version: 0x00000002
  Minor Version: 0x00000000
  Build Number: 0x00000000
  Revision Number: 0x00000000
  Locale: <null>
  Flags : [PublicKey] ...
```

# 记录引用的程序集

除了`Assembly`标记以及`TypeDef`和`TypeRef`块集合之外，.NET 元数据还使用`AssemblyRef #n`标记来记录每个外部程序集。鉴于`CarLibrary.dll`使用了`System.Windows.Forms.MessageBox`类，你会发现`System.Windows.Forms`程序集的一个`AssemblyRef`，如下所示：

```
AssemblyRef #2 (23000002)

Token: 0x23000002
  Public Key or Token: b7 7a 5c 56 19 34 e0 89
  Name: System.Windows.Forms
  Version: 4.0.0.0
  Major Version: 0x00000004
  Minor Version: 0x00000000
  Build Number: 0x00000000
  Revision Number: 0x00000000
  Locale: <null>
  HashValue Blob:
  Flags: [none] (00000000)
```

# 记录字符串字面量

关于.NET 元数据的最后一点是，代码库中的每个字符串字面量都记录在`User Strings`标记下。

```
User Strings

70000001 : (11) L"Jamming {0}"
70000019 : (13) L"Quiet time..."
70000035 : (23) L"CarLibrary Version 2.0!"
70000065 : (14) L"Ramming speed!"
70000083 : (19) L"Faster is better..."
700000ab : ( 4) L"Eek!"
700000cd : (27) L"Your engine block exploded!"
```

![Image](img/image01664.jpeg) **注意** 如上一个元数据列表所示，始终要注意所有字符串都清晰地记录在程序集元数据中。如果你使用字符串字面量来捕获密码、信用卡号或其他敏感信息，这可能会带来巨大的安全后果。

你脑海中可能出现的下一个问题是（在最好的情况下）“我如何在应用程序中利用这些信息？”或者（在最坏的情况下）“我为什么要关心元数据？”为了兼顾这两种观点，请允许我介绍.NET 反射服务。请注意，在阅读本章结尾之前，接下来几页中介绍的主题的实用性可能有点令人费解。所以请坚持住。

![Image](img/image01664.jpeg) **注意** 你还会在`MetaInfo`窗口中看到许多`CustomAttribute`标记，这些标记记录了代码库中应用的属性。你将在本章后面了解.NET 属性的作用。

# 理解反射

在.NET 世界中，*反射*是运行时类型发现的过程。通过反射服务，你可以使用友好的对象模型以编程方式获取与`ildasm.exe`显示的相同的元数据信息。例如，通过反射，你可以获取给定`*.dll`或`*.exe`程序集中包含的所有类型的列表，包括给定类型定义的方法、字段、属性和事件。你还可以动态发现给定类型支持的接口集、方法的参数以及其他相关细节（基类、命名空间信息、清单数据等）。

与任何命名空间一样，`System.Reflection`（定义在`mscorlib.dll`中）包含许多相关类型。表 15-1 列出了一些你应该熟悉的核心项。

**表 15-1.** `System.Reflection`命名空间的成员示例

| 类型 | 含义 |
| --- | --- |
| `Assembly` | 这个抽象类包含许多成员，允许你加载、调查和操作程序集。 |
| `AssemblyName` | 这个类允许你发现程序集标识背后的许多细节（版本信息、区域性信息等）。 |
| `EventInfo` | 这个抽象类保存给定事件的信息。 |
| `FieldInfo` | 这个抽象类保存给定字段的信息。 |
| `MemberInfo` | 这是抽象基类，为`EventInfo`、`FieldInfo`、`MethodInfo`和`PropertyInfo`类型定义通用行为。 |
| `MethodInfo` | 这个抽象类包含给定方法的信息。 |
| `Module` | 这个抽象类允许你访问多文件程序集中的给定模块。 |
| `ParameterInfo` | 这个类保存给定参数的信息。 |
| `PropertyInfo` | 这个抽象类保存给定属性的信息。 |

要理解如何利用`System.Reflection`命名空间以编程方式读取.NET 元数据，你首先需要理解`System.Type`类。

### `System.Type`类

`System.Type`类定义了许多可用于检查类型元数据的成员，其中许多成员返回`System.Reflection`命名空间中的类型。例如，`Type.GetMethods()`返回一个`MethodInfo`对象数组，`Type.GetFields()`返回一个`FieldInfo`对象数组，等等。`System.Type`公开的完整成员集非常庞大；然而，表 15-2 提供了`System.Type`支持的成员的部分快照（有关完整详细信息，请参阅.NET Framework 4.6 SDK 文档）。

**表 15-2.** `System.Type`的选定成员



| 成员 | 含义 |
| --- | --- |
| `IsAbstract` `IsArray` `IsClass` `IsCOMObject` `IsEnum` `IsGenericTypeDefinition` `IsGenericParameter` `IsInterface` `IsPrimitive` `IsNestedPrivate` `IsNestedPublic` `IsSealed` `IsValueType` | 这些属性（以及其他属性）允许你发现所引用的 `Type` 的许多基本特征（例如，它是否为抽象实体、数组、嵌套类等）。 |
| `GetConstructors()` `GetEvents()` `GetFields()` `GetInterfaces()` `GetMembers()` `GetMethods()` `GetNestedTypes()` `GetProperties()` | 这些方法（以及其他方法）允许你获取一个数组，该数组表示你感兴趣的项（接口、方法、属性等）。每个方法返回一个相关的数组（例如，`GetFields()` 返回一个 `FieldInfo` 数组，`GetMethods()` 返回一个 `MethodInfo` 数组等）。请注意，这些方法中的每一个都有单数形式（例如，`GetMethod()`、`GetProperty()` 等），允许你按名称检索特定项，而不是检索所有相关项的数组。 |
| `FindMembers()` | 此方法根据搜索条件返回一个 `MemberInfo` 数组。 |
| `GetType()` | 此静态方法根据给定的字符串名称返回一个 `Type` 实例。 |
| `InvokeMember()` | 此方法允许对给定项进行“后期绑定”。你将在本章后面了解后期绑定。 |

## 使用 `System.Object.GetType()` 获取类型引用

你可以通过多种方式获取 `Type` 类的实例。但是，有一件事你不能做，那就是使用 `new` 关键字直接创建 `Type` 对象，因为 `Type` 是一个抽象类。关于第一种选择，回想一下，`System.Object` 定义了一个名为 `GetType()` 的方法，该方法返回一个 `Type` 类的实例，该实例表示当前对象的元数据。

```
// 使用 SportsCar 实例获取类型信息。
SportsCar sc = new SportsCar();
Type t = sc.GetType();
```

显然，这种方法只有在你在编译时知道要反射的类型的名称（本例中为 `SportsCar`）并且当前在内存中有该类型的实例时才有效。鉴于这个限制，可以理解像 `ildasm.exe` 这样的工具不会通过直接为每个类型调用 `System.Object.GetType()` 来获取类型信息，因为 `ildasm.exe` 并不是针对你的自定义程序集编译的。

## 使用 `typeof()` 获取类型引用

获取类型信息的另一种方法是使用 C# 的 `typeof` 运算符，如下所示：

```
// 使用 typeof 获取类型。
Type t = typeof(SportsCar);
```

与 `System.Object.GetType()` 不同，`typeof` 运算符的用处在于你无需先创建对象实例即可提取类型信息。但是，你的代码库仍然必须在编译时知道你要检查的类型的名称，因为 `typeof` 期望的是该类型的强类型名称。

## 使用 `System.Type.GetType()` 获取类型引用

要以更灵活的方式获取类型信息，你可以调用 `System.Type` 类的静态 `GetType()` 成员，并指定你要检查的类型的完全限定字符串名称。使用这种方法，你*不*需要在编译时知道你要从中提取元数据的类型，因为 `Type.GetType()` 接受一个无处不在的 `System.String` 实例。

![Image](img/image01664.jpeg) **注意** 当我说在调用 `Type.GetType()` 时不需要编译时知识时，我指的是这个方法可以接受任何字符串值（而不是强类型变量）。当然，你仍然需要以“字符串化”的格式知道类型的名称！

`Type.GetType()` 方法已被重载，允许你指定两个布尔参数，其中一个控制如果找不到类型是否应抛出异常，另一个确定字符串是否区分大小写。为了说明，请思考以下内容：

```
// 使用静态 Type.GetType() 方法获取类型信息
//（如果找不到 SportsCar 则不抛出异常，并忽略大小写）。
Type t = Type.GetType("CarLibrary.SportsCar", false, true);
```

在前面的示例中，请注意你传递给 `GetType()` 的字符串没有提及包含该类型的程序集。在这种情况下，假设该类型是在当前执行的程序集中定义的。但是，当你想要获取外部私有程序集中某个类型的元数据时，字符串参数的格式是使用该类型的完全限定名称，后跟逗号，再跟包含该类型的程序集的友好名称，如下所示：

```
// 获取外部程序集中某个类型的类型信息。
Type t = Type.GetType("CarLibrary.SportsCar, CarLibrary");
```

另外，请注意传递给 `Type.GetType()` 的字符串可以指定一个加号标记（`+`）来表示一个*嵌套类型*。假设你想获取一个名为 `JamesBondCar` 的类中嵌套的枚举（`SpyOptions`）的类型信息。为此，你可以编写以下代码：

```
// 获取当前程序集中嵌套枚举的类型信息。
Type t = Type.GetType("CarLibrary.JamesBondCar+SpyOptions");
```

# 构建自定义元数据查看器

为了说明反射的基本过程（以及 `System.Type` 的用处），让我们创建一个名为 `MyTypeViewer` 的控制台应用程序项目。该程序将显示 `mscorlib.dll`（回想一下，所有 .NET 应用程序都可以自动访问这个核心框架类库）或 `MyTypeViewer` 自身中任何类型的方法、属性、字段和支持的接口（以及其他一些关注点）的详细信息。创建应用程序后，请确保导入 `System.Reflection` 命名空间。

```
// 需要导入此命名空间才能进行任何反射操作！
using System.Reflection;
```

# 反射方法

`Program` 类将被更新以定义多个静态方法，每个方法都接受一个 `System.Type` 参数并返回 `void`。首先是 `ListMethods()`，它（正如你可能猜到的）打印传入类型定义的每个方法的名称。请注意 `Type.GetMethods()` 如何返回一个 `System.Reflection.MethodInfo` 对象数组，可以使用标准的 `foreach` 循环对其进行枚举，如下所示：

```
// 显示类型的方法名称。
static void ListMethods(Type t)
{
  Console.WriteLine("***** 方法 *****");
  MethodInfo[] mi = t.GetMethods();
  foreach(MethodInfo m in mi)
    Console.WriteLine("->{0}", m.Name);
  Console.WriteLine();
}
```

在这里，我们只是使用 `MethodInfo.Name` 属性打印方法的名称。正如你可能猜到的，`MethodInfo` 有许多其他成员，允许你确定方法是静态的、虚拟的、泛型的还是抽象的。此外，`MethodInfo` 类型允许你获取方法的返回值和参数集。稍后我们将改进 `ListMethods()` 的实现。

如果你愿意，你也可以构建一个合适的 LINQ 查询来枚举每个方法的名称。回想一下第 12 章，LINQ to Objects 允许你构建可以应用于内存中对象集合的强类型查询。一个好的经验法则是，每当你发现循环或决策编程逻辑块时，都可以使用相关的 LINQ 查询。例如，你可以将前面的方法重写如下：

```
static void ListMethods(Type t)
{
  Console.WriteLine("***** 方法 *****");
  var methodNames = from n in t.GetMethods() select n.Name;
  foreach (var name in methodNames)
    Console.WriteLine("->{0}", name);
  Console.WriteLine();
}
```

# 反射字段和属性



`ListFields()`的实现类似。唯一显著的区别在于调用了`Type.GetFields()`以及由此产生的`FieldInfo`数组。同样，为了保持简单，我们使用 LINQ 查询仅打印出每个字段的名称。

```csharp
// Display field names of type.
static void ListFields(Type t)
{
  Console.WriteLine("***** Fields *****");
  var fieldNames = from f in t.GetFields() select f.Name;
  foreach (var name in fieldNames)
    Console.WriteLine("->{0}", name);
  Console.WriteLine();
}
```

显示类型属性的逻辑类似。

```csharp
// Display property names of type.
static void ListProps(Type t)
{
  Console.WriteLine("***** Properties *****");
  var propNames = from p in t.GetProperties() select p.Name;
  foreach (var name in propNames)
    Console.WriteLine("->{0}", name);
  Console.WriteLine();
}
```

# 反射已实现的接口

接下来，你将编写一个名为`ListInterfaces()`的方法，该方法将打印传入类型所支持的任何接口的名称。这里唯一值得注意的点是，对`GetInterfaces()`的调用返回了一个`System.Type`数组！考虑到接口本身就是类型，这应该不难理解。

```csharp
// Display implemented interfaces.
static void ListInterfaces(Type t)
{
  Console.WriteLine("***** Interfaces *****");
  var ifaces = from i in t.GetInterfaces() select i;
  foreach(Type i in ifaces)
    Console.WriteLine("->{0}", i.Name);
}
```

![Image](img/image01664.jpeg) **注意** 请注意，`System.Type`的大多数“获取”方法（如`GetMethods()`、`GetInterfaces()`等）都已重载，允许你指定`BindingFlags`枚举中的值。这提供了更精确的控制，以确定具体要搜索的内容（例如，仅静态成员、仅公共成员、包含私有成员等）。详情请参阅.NET Framework 4.6 SDK 文档。

## 显示各种杂项信息

最后但同样重要的是，你还有一个辅助方法，它将简单地显示关于传入类型的各种统计信息（例如，指示类型是否为泛型、基类是什么、类型是否为密封的等）。

```csharp
// Just for good measure.
static void ListVariousStats(Type t)
{
  Console.WriteLine("***** Various Statistics *****");
  Console.WriteLine("Base class is: {0}", t.BaseType);
  Console.WriteLine("Is type abstract? {0}", t.IsAbstract);
  Console.WriteLine("Is type sealed? {0}", t.IsSealed);
  Console.WriteLine("Is type generic? {0}", t.IsGenericTypeDefinition);
  Console.WriteLine("Is type a class type? {0}", t.IsClass);
  Console.WriteLine();
}
```

## 实现`Main()`

`Program`类的`Main()`方法会提示用户输入一个类型的完全限定名称。一旦获取到这个字符串数据，就将其传递给`Type.GetType()`方法，并将提取出的`System.Type`传递给每个辅助方法。此过程会重复进行，直到用户输入`Q`来终止应用程序。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Welcome to MyTypeViewer *****");
  string typeName = "";

do
  {
    Console.WriteLine("\nEnter a type name to evaluate");
    Console.Write("or enter Q to quit: ");

// Get name of type.
    typeName = Console.ReadLine();

// Does user want to quit?
    if (typeName.ToUpper() == "Q")
    {
      break;
    }

// Try to display type.
    try
    {
      Type t = Type.GetType(typeName);
      Console.WriteLine("");
      ListVariousStats(t);
      ListFields(t);
      ListProps(t);
      ListMethods(t);
      ListInterfaces(t);
    }
    catch
    {
      Console.WriteLine("Sorry, can’t find type");
    }
  } while (true);
}
```

至此，`MyTypeViewer.exe`已准备好进行测试。例如，运行你的应用程序并输入以下完全限定名称（请注意，你调用`Type.GetType()`的方式要求使用区分大小写的字符串名称）：

*   `System.Int32`
*   `System.Collections.ArrayList`
*   `System.Threading.Thread`
*   `System.Void`
*   `System.IO.BinaryWriter`
*   `System.Math`
*   `System.Console`
*   `MyTypeViewer.Program`

例如，以下是当指定`System.Math`时的一些部分输出：

```
***** Welcome to MyTypeViewer *****

Enter a type name to evaluate
or enter Q to quit: System.Math

***** Various Statistics *****
Base class is: System.Object
Is type abstract? True
Is type sealed? True
Is type generic? False
Is type a class type? True

***** Fields *****
->PI
->E

***** Properties *****

***** Methods *****
->Acos
->Asin
->Atan
->Atan2
->Ceiling
->Ceiling
->Cos
...
```

# 反射泛型类型

当你调用`Type.GetType()`来获取泛型类型的元数据描述时，必须使用一种特殊的语法，该语法涉及一个“反引号”字符（`` ` ``），后跟一个表示该类型所支持类型参数数量的数值。例如，如果你想打印出`System.Collections.Generic.List<T>`的元数据描述，你需要将以下字符串传入你的应用程序：

```
System.Collections.Generic.List`1
```

这里，你使用了数值`1`，因为`List<T>`只有一个类型参数。但是，如果你想反射`Dictionary<TKey, TValue>`，则需要提供数值`2`，如下所示：

```
System.Collections.Generic.Dictionary`2
```

# 反射方法参数和返回值

到目前为止，一切顺利！让我们对当前应用程序做一个小的增强。具体来说，你将更新`ListMethods()`辅助函数，使其不仅列出给定方法的名称，还列出返回类型和传入参数类型。`MethodInfo`类型为此提供了`ReturnType`属性和`GetParameters()`方法。在以下修改后的代码中，请注意，你使用一个嵌套的`foreach`循环（未使用 LINQ）构建了一个包含每个参数类型和名称的字符串：

```csharp
static void ListMethods(Type t)
{
  Console.WriteLine("***** Methods *****");
  MethodInfo[] mi = t.GetMethods();
  foreach (MethodInfo m in mi)
  {
    // Get return type.
    string retVal = m.ReturnType.FullName;
    string paramInfo = "( ";
    // Get params.
    foreach (ParameterInfo pi in m.GetParameters())
    {
      paramInfo += string.Format("{0} {1} ", pi.ParameterType, pi.Name);
    }
    paramInfo += " )";

// Now display the basic method sig.
    Console.WriteLine("->{0} {1} {2}", retVal, m.Name, paramInfo);
  }
  Console.WriteLine();
}
```

如果你现在运行这个更新后的应用程序，你会发现给定类型的方法信息更加详细了。如果你将老朋友`System.Object`作为输入提供给程序，将显示以下方法：

```
***** Methods *****
->System.String ToString ( )
->System.Boolean Equals ( System.Object obj )
->System.Boolean Equals ( System.Object objA System.Object objB )
->System.Boolean ReferenceEquals ( System.Object objA System.Object objB )
->System.Int32 GetHashCode ( )
->System.Type GetType ( )
```

`ListMethods()`的当前实现很有帮助，因为你可以直接使用`System.Reflection`对象模型来研究每个参数和方法的返回类型。作为一个极端的捷径，请注意，所有`XXXInfo`类型（`MethodInfo`、`PropertyInfo`、`EventInfo`等）都重写了`ToString()`以显示所请求项的签名。因此，你也可以像下面这样实现`ListMethods()`（再次使用 LINQ，这里你直接选择所有`MethodInfo`对象，而不仅仅是`Name`值）：

```csharp
static void ListMethods(Type t)
{
  Console.WriteLine("***** Methods *****");
  var methodNames = from n in t.GetMethods() select n;
  foreach (var name in methodNames)
    Console.WriteLine("->{0}", name);
  Console.WriteLine();
}
```




挺有意思的吧？显然，`System.Reflection` 命名空间和 `System.Type` 类允许你反射类型中许多 `MyTypeViewer` 当前未显示的其他方面。如你所愿，你可以获取类型的事件、获取给定成员的泛型参数列表，并收集数十种其他细节。

尽管如此，此时你已经创建了一个（功能尚可的）对象浏览器。当然，主要的限制是你无法反射当前程序集（`MyTypeViewer`）或始终可访问的 `mscorlib.dll` 之外的内容。这就引出了一个问题：“我如何构建能够加载（并反射）编译时未引用的程序集的应用程序？” 很高兴你问到了。

![图片](img/image01664.jpeg) **源代码** 你可以在 `第 15 章` 子目录中找到 `MyTypeViewer` 项目。

# 动态加载程序集

在第 14 章中，你学习了 CLR 在探测外部引用的程序集时如何查阅程序集清单。然而，很多时候你需要以编程方式动态加载程序集，即使清单中没有该程序集的记录。正式来说，按需加载外部程序集的行为称为*动态加载*。

`System.Reflection` 定义了一个名为 `Assembly` 的类。使用这个类，你可以动态加载程序集，并发现程序集本身的属性。通过 `Assembly` 类型，你可以动态加载私有或共享程序集，以及加载位于任意位置的程序集。本质上，`Assembly` 类提供了方法（特别是 `Load()` 和 `LoadFrom()`），允许你以编程方式提供与客户端 `*.config` 文件中相同类型的信息。

为了演示动态加载，创建一个名为 `ExternalAssemblyReflector` 的新控制台应用程序项目。你的任务是构建一个 `Main()` 方法，提示输入要动态加载的程序集的友好名称。你将把 `Assembly` 引用传递给一个名为 `DisplayTypes()` 的辅助方法，该方法将简单地打印其中包含的每个类、接口、结构、枚举和委托的名称。代码非常简单。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using System.Reflection;
using System.IO; // 用于 FileNotFoundException 定义。

namespace ExternalAssemblyReflector
{
  class Program
  {
    static void DisplayTypesInAsm(Assembly asm)
    {
      Console.WriteLine("\n***** 程序集中的类型 *****");
      Console.WriteLine("->{0}", asm.FullName);
      Type[] types = asm.GetTypes();
      foreach (Type t in types)
        Console.WriteLine("类型: {0}", t);
      Console.WriteLine("");
    }

    static void Main(string[] args)
    {
      Console.WriteLine("***** 外部程序集查看器 *****");

      string asmName = "";
      Assembly asm = null;

      do
      {
        Console.WriteLine("\n 输入要评估的程序集");
        Console.Write("或输入 Q 退出: ");

        // 获取程序集名称。
        asmName = Console.ReadLine();

        // 用户想退出吗？
        if (asmName.ToUpper() == "Q")
        {
          break;
        }

        // 尝试加载程序集。
        try
        {
          asm = Assembly.Load(asmName);
          DisplayTypesInAsm(asm);
        }
        catch
        {
          Console.WriteLine("抱歉，找不到程序集。");
        }
      } while (true);
    }
  }
}
```

请注意，静态方法 `Assembly.Load()` 仅传递了你想要加载到内存中的程序集的友好名称。因此，如果你想反射 `CarLibrary.dll`，你需要将 `CarLibrary.dll` 二进制文件复制到 `ExternalAssemblyReflector` 应用程序的 `\bin\Debug` 目录下才能运行此程序。完成后，你将看到类似于以下的输出：

```
***** 外部程序集查看器 *****

输入要评估的程序集
或输入 Q 退出: CarLibrary

***** 程序集中的类型 *****
->CarLibrary, Version=2.0.0.0, Culture=neutral, PublicKeyToken=33a2bc294331e8b9
类型: CarLibrary.MusicMedia
类型: CarLibrary.EngineState
类型: CarLibrary.Car
类型: CarLibrary.SportsCar
类型: CarLibrary.MiniVan
```

如果你想让 `ExternalAssemblyReflector` 更灵活，你可以更新代码，使用 `Assembly.LoadFrom()` 而不是 `Assembly.Load()` 来加载外部程序集，如下所示：

```
try
{
  asm = Assembly.LoadFrom(asmName);
  DisplayTypesInAsm(asm);
}
```

通过这样做，你可以输入要查看的程序集的绝对路径（例如，`C:\MyApp\MyAsm.dll`）。本质上，`Assembly.LoadFrom()` 允许你以编程方式提供 `<codeBase>` 值。经过此调整，你现在可以向控制台应用程序项目传入完整路径。因此，如果 `CarLibrary.dll` 位于 `C:\MyCode` 下，你可以输入以下内容：

```
***** 外部程序集查看器 *****

输入要评估的程序集
或输入 Q 退出: C:\MyCode\CarLibrary.dll

***** 程序集中的类型 *****
->CarLibrary, Version=2.0.0.0, Culture=neutral, PublicKeyToken=33a2bc294331e8b9
类型: CarLibrary.EngineState
类型: CarLibrary.Car
类型: CarLibrary.SportsCar
类型: CarLibrary.MiniVan
```

![图片](img/image01664.jpeg) **源代码** `ExternalAssemblyReflector` 项目位于 `第 15 章` 子目录中。

# 反射共享程序集

`Assembly.Load()` 方法已被多次重载。其中一个变体允许你指定区域性值（用于本地化程序集），以及版本号和公钥令牌值（用于共享程序集）。统称而言，标识程序集的一组项目称为*显示名称*。显示名称的格式是一个逗号分隔的名称-值对字符串，以程序集的友好名称开头，后跟可选的限定符（可以按任意顺序出现）。以下是需要遵循的模板（可选项目显示在括号中）：

```
名称 (,Version = 主版本.次版本.生成号.修订号) (,Culture = 区域性令牌)
(,PublicKeyToken= 公钥令牌)
```

在构造显示名称时，约定 `PublicKeyToken=null` 表示需要绑定和匹配非强名称程序集。此外，`Culture=""` 表示匹配目标机器的默认区域性，例如：

```
// 使用默认区域性加载 CarLibrary 的版本 1.0.0.0。
Assembly a =
  Assembly.Load(@"CarLibrary, Version=1.0.0.0, PublicKeyToken=null, Culture=""");
```

还要注意，`System.Reflection` 命名空间提供了 `AssemblyName` 类型，它允许你在一个方便的对象变量中表示前面的字符串信息。通常，此类与 `System.Version` 一起使用，后者是程序集版本号的面向对象包装器。一旦你建立了显示名称，就可以将其传递给重载的 `Assembly.Load()` 方法，如下所示：

```
// 使用 AssemblyName 定义显示名称。
AssemblyName asmName;
asmName = new AssemblyName();
asmName.Name = "CarLibrary";
Version v = new Version("1.0.0.0");
asmName.Version = v;
Assembly a = Assembly.Load(asmName);
```

要从 GAC 加载共享程序集，`Assembly.Load()` 参数必须指定一个 `PublicKeyToken` 值。例如，假设你有一个名为 `SharedAsmReflector` 的新控制台应用程序项目，并且想要加载 .NET 基类库提供的 `System.Windows.Forms.dll` 程序集的版本 4.0.0.0。鉴于该程序集中的类型数量相当大，以下应用程序仅使用一个简单的 LINQ 查询打印公共枚举的名称：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using System.Reflection;
using System.IO;
```


```csharp
namespace SharedAsmReflector
{
    public class SharedAsmReflector
    {
        private static void DisplayInfo(Assembly a)
        {
            Console.WriteLine("***** 程序集信息 *****");
            Console.WriteLine("是否从 GAC 加载？{0}", a.GlobalAssemblyCache);
            Console.WriteLine("程序集名称：{0}", a.GetName().Name);
            Console.WriteLine("程序集版本：{0}", a.GetName().Version);
            Console.WriteLine("程序集区域：{0}",
                a.GetName().CultureInfo.DisplayName);
            Console.WriteLine("\n 以下是公共枚举：");

            // 使用 LINQ 查询查找公共枚举。
            Type[] types = a.GetTypes();
            var publicEnums = from pe in types where pe.IsEnum &&
                              pe.IsPublic select pe;

            foreach (var pe in publicEnums)
            {
                Console.WriteLine(pe);
            }
        }

        static void Main(string[] args)
        {
            Console.WriteLine("***** 共享程序集反射器应用 *****\n");

            // 从 GAC 加载 System.Windows.Forms.dll。
            string displayName = null;
            displayName = "System.Windows.Forms," +
                "Version=4.0.0.0," +
                "PublicKeyToken=b77a5c561934e089," +
                @"Culture=""";
            Assembly asm = Assembly.Load(displayName);
            DisplayInfo(asm);
            Console.WriteLine("完成！");
            Console.ReadLine();
        }
    }
}
```

![Image](img/image01664.jpeg) **源代码** `SharedAsmReflector` 项目位于 `第 15 章` 子目录中。

至此，你应该已经了解如何使用 `System.Reflection` 命名空间中的一些核心成员在运行时发现元数据。当然，我意识到尽管这很“酷”，但在实际工作中你可能并不需要频繁地构建自定义对象浏览器。不过请记住，反射服务是许多常见编程活动（包括后期绑定）的基础。

# 理解后期绑定

简单来说，*后期绑定*是一种技术，它允许你在运行时创建给定类型的实例并调用其成员，而无需在编译时硬编码其存在信息。当你在构建一个对外部程序集中的类型进行后期绑定的应用程序时，无需设置对该程序集的引用；因此，调用方的清单中不会直接列出该程序集。

乍一看，后期绑定的价值并不明显。确实，如果你可以“早期绑定”到一个对象（例如，添加程序集引用并使用 C# 的 `new` 关键字分配类型），你应该优先选择这样做。原因之一是早期绑定允许你在编译时（而非运行时）确定错误。尽管如此，后期绑定在你可能构建的任何可扩展应用程序中都扮演着关键角色。在本章末尾的“构建可扩展应用程序”一节中，你将有机会构建这样一个“可扩展”程序。在此之前，让我们先研究一下 `Activator` 类的作用。

# System.Activator 类

`System.Activator` 类（定义在 `mscorlib.dll` 中）是 .NET 后期绑定过程的关键。对于当前示例，我们只关注 `Activator.CreateInstance()` 方法，它用于以后期绑定的方式创建类型的实例。该方法已被多次重载，以提供极大的灵活性。`CreateInstance()` 成员最简单的变体接受一个有效的 `Type` 对象，该对象描述了你想要在内存中动态分配的实体。

创建一个名为 `LateBindingApp` 的新控制台应用程序项目，并通过 C# 的 `using` 关键字导入 `System.IO` 和 `System.Reflection` 命名空间。现在，按如下方式更新 `Program` 类：

```
// 此程序将加载一个外部库，
// 并使用后期绑定创建一个对象。
public class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 后期绑定乐趣多 *****");
        // 尝试加载 CarLibrary 的本地副本。
        Assembly a = null;
        try
        {
            a = Assembly.Load("CarLibrary");
        }
        catch(FileNotFoundException ex)
        {
            Console.WriteLine(ex.Message);
            return;
        }
        if(a != null)
            CreateUsingLateBinding(a);

        Console.ReadLine();
    }

    static void CreateUsingLateBinding(Assembly asm)
    {
        try
        {
            // 获取 Minivan 类型的元数据。
            Type miniVan = asm.GetType("CarLibrary.MiniVan");

            // 动态创建 Minivan 实例。
            object obj = Activator.CreateInstance(miniVan);
            Console.WriteLine("使用后期绑定创建了一个 {0}！", obj);
        }
        catch(Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

现在，在运行此应用程序之前，你需要使用 Windows 资源管理器手动将 `CarLibrary.dll` 的副本放置到新应用程序的 `bin\Debug` 文件夹中。原因是你调用了 `Assembly.Load()`，因此 CLR 只会在客户端文件夹中进行探测（如果你愿意，也可以使用 `Assembly.LoadFrom()` 输入程序集的路径，但没必要这样做）。

![Image](img/image01664.jpeg) **注意** 对于此示例，不要使用 Visual Studio 添加对 `CarLibrary.dll` 的引用！那样会将此库记录到客户端的清单中。后期绑定的全部意义在于，你试图创建一个在编译时未知的对象。

请注意，`Activator.CreateInstance()` 方法返回的是 `System.Object`，而不是强类型的 `MiniVan`。因此，如果你对 `obj` 变量应用点运算符，将无法看到 `MiniVan` 类的任何成员。乍一看，你可能会认为可以通过显式强制转换来解决这个问题，如下所示：

```
// 强制转换以访问 MiniVan 的成员？
// 不行！编译器错误！
object obj = (MiniVan)Activator.CreateInstance(minivan);
```

然而，由于你的程序没有添加对 `CarLibrary.dll` 的引用，你不能使用 C# 的 `using` 关键字导入 `CarLibrary` 命名空间，因此在强制转换操作中你无法使用 `MiniVan`！请记住，后期绑定的全部意义在于创建那些在编译时未知的对象的实例。鉴于此，你如何调用存储在 `System.Object` 引用中的 `MiniVan` 对象的底层方法呢？答案当然是使用反射。

# 调用无参数方法

假设你想调用 `MiniVan` 的 `TurboBoost()` 方法。回想一下，此方法会将引擎状态设置为“熄火”并显示一个信息消息框。第一步是使用 `Type.GetMethod()` 获取 `TurboBoost()` 方法的 `MethodInfo` 对象。然后，从得到的 `MethodInfo` 中，你可以使用 `Invoke()` 调用 `MiniVan.TurboBoost`。`MethodInfo.Invoke()` 要求你传入所有要提供给 `MethodInfo` 所表示方法的参数。这些参数由一个 `System.Object` 类型的数组表示（因为给定方法的参数可以是任意数量的各种实体）。

由于 `TurboBoost()` 不需要任何参数，你可以直接传递 `null`（意思是“此方法没有参数”）。按如下方式更新你的 `CreateUsingLateBinding()` 方法：

```
static void CreateUsingLateBinding(Assembly asm)
{
    try
    {
        // 获取 Minivan 类型的元数据。
        Type miniVan = asm.GetType("CarLibrary.MiniVan");

        // 动态创建 Minivan。
        object obj = Activator.CreateInstance(miniVan);
        Console.WriteLine("使用后期绑定创建了一个 {0}！", obj);
        // 获取 TurboBoost 的信息。
        MethodInfo mi = miniVan.GetMethod("TurboBoost");
```


// 调用方法（`null` 表示无参数）。
`mi.Invoke(obj, null);`
`}`
`catch(Exception ex)`
`{`
`Console.WriteLine(ex.Message);`
`}`
`}`

此时，一旦调用 `TurboBoost()` 方法，你将看到如图 15-2 所示的消息框。

![9781484213339_Fig15-02.jpg](img/image01761.jpeg)

图 15-2 后期绑定方法调用

# 调用带参数的方法

当你想使用后期绑定来调用需要参数的方法时，应将参数打包成一个松散类型的 `object` 数组。回想一下，`CarLibrary.dll` 的 2.0.0.0 版本在 `Car` 类中定义了以下方法：

```
public void TurnOnRadio(bool musicOn, MusicMedia mm)
{
  if (musicOn)
    MessageBox.Show(string.Format("正在播放 {0}", mm));
  else
    MessageBox.Show("安静时间...");
}
```

此方法接受两个参数：一个布尔值，表示汽车音响系统是否应开启；一个枚举，表示音乐播放器的类型。回想一下，这个枚举的结构如下：

```
public enum MusicMedia
{
  musicCd, // 0
  musicTape, // 1
  musicRadio, // 2
  musicMp3 // 3
}
```

以下是 `Program` 类的一个新方法，它调用了 `TurnOnRadio()`。请注意，你正在使用 `MusicMedia` 枚举的底层数值来指定“收音机”媒体播放器。

```
static void InvokeMethodWithArgsUsingLateBinding(Assembly asm)
{
  try
  {
    // 首先，获取跑车的元数据描述。
    Type sport = asm.GetType("CarLibrary.SportsCar");

    // 然后，创建跑车实例。
    object obj = Activator.CreateInstance(sport);
    // 带参数调用 TurnOnRadio()。
    MethodInfo mi = sport.GetMethod("TurnOnRadio");
    mi.Invoke(obj, new object[] { true, 2 });
  }
  catch (Exception ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

理想情况下，此时你已经能够理解反射、动态加载和后期绑定之间的关系。可以肯定的是，反射 API 提供了许多超出此处所涵盖范围的功能，但如果你有兴趣，应该能够深入研究更多细节。

再次强调，你可能仍然想知道在你的应用程序中究竟*何时*应该使用这些技术。本章的结论应该能阐明这个问题；然而，接下来要探讨的主题是 .NET 属性的作用。

![Image](img/image01664.jpeg) **源代码** `LateBindingApp` 项目位于第 15 章子目录中。

# 理解 .NET 属性的作用

如本章开头所述，.NET 编译器的一个作用是为所有定义和引用的类型生成元数据描述。除了任何程序集中包含的标准元数据之外，.NET 平台还提供了一种方法，允许程序员使用*属性*将额外的元数据嵌入到程序集中。简而言之，属性不过是可应用于给定类型（类、接口、结构等）、成员（属性、方法等）、程序集或模块的代码注解。

.NET 属性是扩展抽象 `System.Attribute` 基类的类类型。当你探索 .NET 命名空间时，会发现许多可在应用程序中使用的预定义属性。此外，你可以通过创建从 `Attribute` 派生的新类型来自由构建自定义属性，以进一步限定类型的行为。

.NET 基类库在各种命名空间中提供了许多属性。表 15-3 给出了部分——但*绝对*不是全部——预定义属性的概览。

表 15-3 预定义属性小样本

| 属性 | 含义 |
| --- | --- |
| `[CLSCompliant]` | 强制被注解项符合公共语言规范（CLS）的规则。回想一下，符合 CLS 的类型保证可以在所有 .NET 编程语言中无缝使用。 |
| `[DllImport]` | 允许 .NET 代码调用任何非托管的基于 C 或 C++ 的代码库，包括底层操作系统的 API。请注意，`[DllImport]` 不用于与基于 COM 的软件通信。 |
| `[Obsolete]` | 标记已弃用的类型或成员。如果其他程序员尝试使用此类项，他们将收到描述其错误的编译器警告。 |
| `[Serializable]` | 将类或结构标记为“可序列化”，意味着它能够将其当前状态持久化到流中。 |
| `[NonSerialized]` | 指定类或结构中的给定字段在序列化过程中不应被持久化。 |
| `[ServiceContract]` | 将方法标记为由 WCF 服务实现的协定。 |

请理解，当你在代码中应用属性时，嵌入的元数据基本上是无用的，除非另一段软件显式地反射这些信息。如果不是这种情况，嵌入在程序集中的元数据片段将被忽略，并且完全无害。

# 属性消费者

如你所料，.NET 4.6 Framework SDK 附带了大量确实在查找各种属性的实用工具。C# 编译器（`csc.exe`）本身已被预先编程，可在编译周期中发现各种属性的存在。例如，如果 C# 编译器遇到 `[CLSCompliant]` 属性，它将自动检查被注解项，以确保其仅公开符合 CLS 的构造。再举一个例子，如果 C# 编译器发现一个带有 `[Obsolete]` 属性的项，它将在 Visual Studio 错误列表窗口中显示编译器警告。

除了开发工具之外，.NET 基类库中的许多方法也被预先编程以反射特定属性。例如，如果你想将对象的状态持久化到文件，你只需用 `[Serializable]` 属性注解你的类或结构。如果 `BinaryFormatter` 类的 `Serialize()` 方法遇到此属性，该对象将自动以紧凑的二进制格式持久化到文件。

最后，你可以自由构建应用程序，这些应用程序被编程为反射你自己的自定义属性，以及 .NET 基类库中的任何属性。通过这样做，你基本上可以创建一组被特定程序集理解的“关键字”。

# 在 C# 中应用属性

为了说明在 C# 中应用属性的过程，创建一个名为 `ApplyingAttributes` 的新控制台应用程序项目。假设你想构建一个名为 `Motorcycle` 的类，该类可以以二进制格式持久化。为此，只需将 `[Serializable]` 属性应用于类定义。如果你有一个不应被持久化的字段，可以应用 `[NonSerialized]` 属性。

```
// 此类可以保存到磁盘。
[Serializable]
public class Motorcycle
{
  // 但是，此字段不会被持久化。
  [NonSerialized]
  float weightOfCurrentPassengers;
  // 这些字段仍然是可序列化的。
  bool hasRadioSystem;
  bool hasHeadSet;
  bool hasSissyBar;
}
```

![Image](img/image01664.jpeg) **注意** 一个属性应用于“紧邻的下一个”项。例如，`Motorcycle` 类中唯一不可序列化的字段是 `weightOfCurrentPassengers`。其余字段是可序列化的，因为整个类已被 `[Serializable]` 注解。

此时，不必担心对象序列化的实际过程（第 20 章将详细讨论）。只需注意，当你想应用一个属性时，属性的名称被夹在方括号之间。



一旦该类被编译，你可以使用`ildasm.exe`查看额外的元数据。请注意，这些属性是使用`serializable`标记（参见`Motorcycle`类内部红色三角形）和`notserialized`标记（位于`weightOfCurrentPassengers`字段上；参见图 15-3）记录的。

![9781484213339_Fig15-03.jpg](img/image01762.jpeg)

图 15-3. `ildasm.exe`中显示的属性

正如你可能猜到的，单个项可以用多个属性进行标注。假设你有一个旧的 C#类类型（`HorseAndBuggy`），它被标记为可序列化，但当前开发中已认为其过时。与其从代码库中删除该类定义（并冒着破坏现有软件的风险），你可以使用`[Obsolete]`属性标记该类。要将多个属性应用于单个项，只需使用逗号分隔的列表，如下所示：

```
[Serializable, Obsolete("Use another vehicle!")]
public class HorseAndBuggy
{
  // ...
}
```

作为替代方案，你也可以通过堆叠每个属性来将多个属性应用于单个项（最终结果相同）：

```
[Serializable]
[Obsolete("Use another vehicle!")]
public class HorseAndBuggy
{
  // ...
}
```

# C# 属性简写表示法

如果你查阅过.NET Framework 4.6 SDK 文档，你可能已经注意到`[Obsolete]`属性的实际类名是`ObsoleteAttribute`，而不是`Obsolete`。按照命名约定，所有.NET 属性（包括你可能自己创建的自定义属性）都以`Attribute`标记作为后缀。然而，为了简化属性的应用过程，C#语言不要求你键入`Attribute`后缀。鉴于此，`HorseAndBuggy`类型的以下迭代与之前的版本相同（只是多敲了几个键）：

```
[SerializableAttribute]
[ObsoleteAttribute("Use another vehicle!")]
public class HorseAndBuggy
{
  // ...
}
```

请注意，这是 C#提供的一种便利。并非所有支持.NET 的语言都支持这种简写属性语法。

# 为属性指定构造函数参数

请注意，`[Obsolete]`属性能够接受看似构造函数参数的内容。如果你通过右键单击代码编辑器中的该项并选择“转到定义”菜单选项来查看`[Obsolete]`属性的正式定义，你会发现该类确实提供了一个接受`System.String`的构造函数。

```
public sealed class ObsoleteAttribute : Attribute
{
  public ObsoleteAttribute(string message, bool error);
  public ObsoleteAttribute(string message);
  public ObsoleteAttribute();
  public bool IsError { get; }
  public string Message { get; }
}
```

需要理解的是，当你向属性提供构造函数参数时，该属性*不会*被分配到内存中，直到这些参数被另一个类型或外部工具反射。在属性级别定义的字符串数据只是作为元数据片段存储在程序集中。

# Obsolete 属性实战

现在`HorseAndBuggy`已被标记为过时，如果你要分配此类型的一个实例：

```
static void Main(string[] args)
{
  HorseAndBuggy mule = new HorseAndBuggy();
}
```

你会发现提供的字符串数据会被提取并显示在 Visual Studio 的“错误列表”窗口中，以及当你将鼠标悬停在该过时类型上时，也会显示在有问题的代码行上（参见图 15-4）。

![9781484213339_Fig15-04.jpg](img/image01763.jpeg)

图 15-4. 属性实战

在这种情况下，反射`[Obsolete]`属性的“其他软件”是 C#编译器。理想情况下，此时你应该理解关于.NET 属性的以下关键点：

*   属性是派生自`System.Attribute`的类。
*   属性会产生嵌入的元数据。
*   属性基本上是无用的，直到另一个代理反射它们。
*   在 C#中使用方括号应用属性。

接下来，让我们探讨如何构建你自己的自定义属性以及一段用于反射嵌入元数据的自定义软件。

![Image](img/image01664.jpeg) **源代码**  `ApplyingAttributes`项目位于`Chapter 15`子目录中。

# 构建自定义属性

构建自定义属性的第一步是创建一个派生自`System.Attribute`的新类。为了与本书中使用的汽车主题保持一致，假设你创建了一个名为`AttributedCarLibrary`的新 C#类库项目。该程序集将定义一些车辆，每辆车都使用一个名为`VehicleDescriptionAttribute`的自定义属性来描述，如下所示：

```
// 一个自定义属性。
public sealed class VehicleDescriptionAttribute : System.Attribute
{
  public string Description { get; set; }

  public VehicleDescriptionAttribute(string vehicalDescription)
  {
    Description = vehicalDescription;
  }
  public VehicleDescriptionAttribute(){ }
}
```

如你所见，`VehicleDescriptionAttribute`使用自动属性（`Description`）维护一段字符串数据。除了该类派生自`System.Attribute`之外，该类定义没有任何独特之处。

![Image](img/image01664.jpeg) **注意**  出于安全原因，将所有自定义属性设计为密封的被认为是.NET 最佳实践。事实上，Visual Studio 提供了一个名为`Attribute`的代码片段，它会将一个派生自`System.Attribute`的新类转储到你的代码窗口中。有关使用代码片段的完整说明，请参见第 2 章；但请记住，你可以通过键入其名称并按两次 Tab 键来展开任何代码片段。

# 应用自定义属性

鉴于`VehicleDescriptionAttribute`派生自`System.Attribute`，你现在可以按需注释你的车辆。为了测试目的，将以下类定义添加到你的新类库中：

```
// 使用“命名属性”分配描述。
[Serializable]
[VehicleDescription(Description = "My rocking Harley")]
public class Motorcycle
{
}

[Serializable]
[Obsolete ("Use another vehicle!")]
[VehicleDescription("The old gray mare, she ain’t what she used to be...")]
public class HorseAndBuggy
{
}

[VehicleDescription("A very long, slow, but feature-rich auto")]
public class Winnebago
{
}
```

# 命名属性语法

请注意，`Motorcycle`的描述是使用一种称为*命名属性*的新属性相关语法分配的。在第一个`[VehicleDescription]`属性的构造函数中，你通过使用`Description`属性设置了底层字符串数据。如果该属性被外部代理反射，该值会被送入`Description`属性（仅当属性提供可写的.NET 属性时，命名属性语法才合法）。

相比之下，`HorseAndBuggy`和`Winnebago`类型没有使用命名属性语法，而是通过自定义构造函数直接传递字符串数据。无论如何，一旦你编译了`AttributedCarLibrary`程序集，就可以使用`ildasm.exe`查看你类型的注入元数据描述。例如，图 15-5 显示了`Winnebago`类的嵌入描述，具体是`ildasm.exe`中`beforefieldinit`项内的数据。

![9781484213339_Fig15-05.jpg](img/image01764.jpeg)

图 15-5. 嵌入的车辆描述数据

## 限制属性使用范围

默认情况下，自定义属性可以应用于代码的几乎任何方面（方法、类、属性等）。因此，如果这样做有意义，你可以使用`VehicleDescription`来限定方法、属性或字段（以及其他内容）。


```csharp
[VehicleDescription("一辆非常长、速度慢但功能丰富的汽车")]
public class Winnebago
{
  [VehicleDescription("我的摇滚 CD 播放器")]
  public void PlayMusic(bool On)
  {
    ...
  }
}
```

在某些情况下，这正是你所需的行为。然而，在其他时候，你可能希望构建一个只能应用于特定代码元素的自定义特性。如果要限制自定义特性的作用范围，就需要在自定义特性的定义上应用 `[AttributeUsage]` 特性。`[AttributeUsage]` 特性允许你通过 `OR` 运算提供 `AttributeTargets` 枚举中的任意值组合，如下所示：

```csharp
// 该枚举定义了特性的可能目标。
public enum AttributeTargets
{
  All, Assembly, Class, Constructor,
  Delegate, Enum, Event, Field, GenericParameter,
  Interface, Method, Module, Parameter,
  Property, ReturnValue, Struct
}
```

此外，`[AttributeUsage]` 还允许你通过可选的命名属性 `AllowMultiple` 来指定该特性是否可以多次应用于同一项（默认值为 `false`）。同时，`[AttributeUsage]` 还允许你通过命名属性 `Inherited` 来设定该特性是否应由派生类继承（默认值为 `true`）。

为了规定 `[VehicleDescription]` 特性只能应用于类或结构一次，你可以按如下方式更新 `VehicleDescriptionAttribute` 的定义：

```csharp
// 这次，我们使用 AttributeUsage 特性
// 来注解我们的自定义特性。
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct,
                Inherited = false)]
public sealed class VehicleDescriptionAttribute : System.Attribute
{
...
}
```

这样一来，如果开发者试图将 `[VehicleDescription]` 特性应用于类或结构之外的任何内容，就会收到编译时错误。

## 程序集级特性

还可以使用 `[assembly:]` 标记将特性应用于给定程序集中的所有类型。例如，假设你想确保程序集中定义的所有公共类型的每个公共成员都符合 CLS 规范。

![图片](img/image01664.jpeg) **注意** 第 1 章 提到了符合 CLS 规范的程序集的作用。回顾一下，符合 CLS 规范的程序集可以被所有 .NET 编程语言直接使用。如果你创建了公共类型的公共成员，而这些成员暴露了不符合 CLS 规范的编程结构（例如无符号数据或指针参数），其他 .NET 语言可能无法使用你的功能。因此，如果你正在构建需要被多种 .NET 语言使用的 C# 代码库，检查 CLS 合规性是必须的。

为此，只需在任何 C# 源代码文件的顶部添加以下程序集级特性。请注意，所有程序集级或模块级特性都必须列在任何命名空间作用域之外！如果你要向项目中添加程序集级或模块级特性，建议遵循以下文件布局：

```csharp
// 首先列出 "using" 语句。
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

// 现在列出任何程序集级或模块级特性。
// 强制此程序集中的所有公共类型符合 CLS 规范。
[assembly: CLSCompliant(true)]

// 现在，是你的命名空间和类型。
namespace AttributedCarLibrary
{
  // 类型...
}
```

如果你现在添加了一段不符合 CLS 规范的代码（例如暴露了无符号数据点）：

```csharp
// ulong 类型与 CLS 不兼容。
public class Winnebago
{
  public ulong notCompliant;
}
```

你会收到编译器警告。

## Visual Studio 的 AssemblyInfo.cs 文件

默认情况下，Visual Studio 项目会收到一个名为 `AssemblyInfo.cs` 的文件，可以通过展开解决方案资源管理器中的 Properties 图标来查看（参见 图 15-6）。

![9781484213339_Fig15-06.jpg](img/image01765.jpeg)

图 15-6. AssemblyInfo.cs 文件

该文件是放置要应用于程序集级别的特性的便捷位置。你可能还记得 第 14 章 在检查 .NET 程序集时提到，清单包含程序集级别的元数据，其中大部分来自 表 15-4 中所示的程序集级特性。

表 15-4. 选定的程序集级特性

| 特性 | 含义 |
| --- | --- |
| `[AssemblyCompany]` | 包含基本的公司信息 |
| `[AssemblyCopyright]` | 包含产品或程序集的任何版权信息 |
| `[AssemblyCulture]` | 提供程序集支持的区域性或语言信息 |
| `[AssemblyDescription]` | 包含构成程序集的产品或模块的友好描述 |
| `[AssemblyKeyFile]` | 指定包含用于对程序集进行签名的密钥对的文件名（即建立强名称） |
| `[AssemblyProduct]` | 提供产品信息 |
| `[AssemblyTrademark]` | 提供商标信息 |
| `[AssemblyVersion]` | 指定程序集的版本信息，格式为 `<主版本.次版本.生成号.修订号>` |

![图片](img/image01664.jpeg) **源代码** AttributedCarLibrary 项目包含在 `第 15 章` 子目录中。

## 使用早期绑定反射特性

请记住，除非有其他软件对其值进行反射，否则特性是毫无用处的。一旦发现某个给定的特性，该软件就可以采取任何必要的行动。现在，像任何应用程序一样，这个“其他软件”可以使用早期绑定或晚期绑定来发现自定义特性的存在。如果你想使用早期绑定，就需要客户端应用程序在编译时拥有该特性的定义（在本例中为 `VehicleDescriptionAttribute`）。鉴于 `AttributedCarLibrary` 程序集已将此自定义特性定义为公共类，早期绑定是最佳选择。

为了演示反射自定义特性的过程，创建一个名为 `VehicleDescriptionAttributeReader` 的新 C# 控制台应用程序项目。接下来，添加对 `AttributedCarLibrary` 程序集的引用。最后，用以下代码更新你的初始 `*.cs` 文件：

```csharp
// 使用早期绑定反射特性。
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using AttributedCarLibrary;

namespace VehicleDescriptionAttributeReader
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** VehicleDescriptionAttribute 的值 *****\n");
      ReflectOnAttributesUsingEarlyBinding();
      Console.ReadLine();
    }

    private static void ReflectOnAttributesUsingEarlyBinding()
    {
      // 获取表示 Winnebago 的 Type。
      Type t = typeof(Winnebago);

      // 获取 Winnebago 上的所有特性。
      object[] customAtts = t.GetCustomAttributes(false);

      // 打印描述。
      foreach (VehicleDescriptionAttribute v in customAtts)
        Console.WriteLine("-> {0}\n", v.Description);
    }
  }
}
```

`Type.GetCustomAttributes()` 方法返回一个对象数组，该数组表示应用于由 `Type` 表示的成员的所有特性（布尔参数控制搜索是否应沿继承链向上扩展）。一旦获得特性列表，就遍历每个 `VehicleDescriptionAttribute` 类，并打印通过 `Description` 属性获得的值。

![图片](img/image01664.jpeg) **源代码** VehicleDescriptionAttributeReader 项目包含在 `第 15 章` 子目录中。

## 使用晚期绑定反射特性


之前的示例使用了早期绑定来打印`Winnebago`类型的车辆描述数据。之所以能够这样做，是因为`VehicleDescriptionAttribute`类类型在`AttributedCarLibrary`程序集中被定义为公共成员。也可以利用动态加载和晚期绑定来反射属性。

创建一个名为`VehicleDescriptionAttributeReaderLateBinding`的新项目，并将`AttributedCarLibrary.dll`复制到项目的`\bin\Debug`目录。现在，按如下方式更新`Program`类：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using System.Reflection;

namespace VehicleDescriptionAttributeReaderLateBinding
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** Value of VehicleDescriptionAttribute *****\n");
      ReflectAttributesUsingLateBinding();
      Console.ReadLine();
    }

private static void ReflectAttributesUsingLateBinding()
    {
      try
      {
        // 加载 AttributedCarLibrary 的本地副本。
        Assembly asm = Assembly.Load("AttributedCarLibrary");

// 获取 VehicleDescriptionAttribute 的类型信息。
        Type vehicleDesc =
          asm.GetType("AttributedCarLibrary.VehicleDescriptionAttribute");

// 获取 Description 属性的类型信息。
        PropertyInfo propDesc = vehicleDesc.GetProperty("Description");

// 获取程序集中的所有类型。
        Type[] types = asm.GetTypes();

// 遍历每个类型并获取所有 VehicleDescriptionAttributes。
        foreach (Type t in types)
        {
          object[] objs = t.GetCustomAttributes(vehicleDesc, false);

// 遍历每个 VehicleDescriptionAttribute 并使用晚期绑定打印描述。
          foreach (object o in objs)
          {
            Console.WriteLine("-> {0}: {1}\n",
            t.Name, propDesc.GetValue(o, null));
          }
        }
      }
      catch (Exception ex)
      {
        Console.WriteLine(ex.Message);
      }
    }
  }
}
```

如果你能跟上本章的示例，这段代码应该（或多或少）是不言自明的。唯一值得注意的地方是使用了`PropertyInfo.GetValue()`方法，该方法用于触发属性的访问器。以下是当前示例的输出：

```
***** Value of VehicleDescriptionAttribute *****

-> Motorcycle: My rocking Harley

-> HorseAndBuggy: The old gray mare, she ain’t what she used to be...

-> Winnebago: A very long, slow, but feature-rich auto
```

![Image](img/image01664.jpeg) **源代码**  `VehicleDescriptionAttributeReaderLateBinding`项目包含在`Chapter 15`子目录中。

## 将反射、晚期绑定和自定义属性置于实际视角

尽管你已经看到了许多这些技术实际应用的示例，但你可能仍然想知道在程序中何时使用反射、动态加载、晚期绑定和自定义属性。可以肯定的是，这些主题看起来可能有点偏向编程的学术层面（这可能是好事也可能是坏事，取决于你的观点）。为了将这些主题映射到现实世界的情况，你需要一个可靠的示例。假设你正在一个编程团队中，该团队正在构建一个具有以下要求的应用程序：

*   该产品必须能够通过使用额外的第三方工具进行扩展。

*可扩展*到底是什么意思？好吧，考虑一下 Visual Studio IDE。在开发此应用程序时，代码库中插入了各种“钩子”，以允许其他软件供应商将自定义模块“卡入”（或插入）到 IDE 中。显然，Visual Studio 开发团队无法设置对其尚未开发的外部 .NET 程序集的引用（因此没有早期绑定），那么应用程序究竟如何提供所需的钩子呢？以下是解决此问题的一种可能方法：

1.  首先，一个可扩展的应用程序必须提供某种输入机制，以允许用户指定要插入的模块（例如对话框或命令行标志）。这需要*动态加载*。
2.  其次，一个可扩展的应用程序必须能够确定模块是否支持正确的功能（例如一组必需的接口）以插入到环境中。这需要*反射*。
3.  最后，一个可扩展的应用程序必须获取对所需基础设施（例如一组接口类型）的引用，并调用成员以触发底层功能。这可能需要*晚期绑定*。

简而言之，如果可扩展应用程序已预先编程以查询特定接口，它就能在运行时确定该类型是否可以被激活。一旦通过了此验证测试，所讨论的类型可能支持其他接口，这些接口为其功能提供了多态结构。这正是 Visual Studio 团队采用的方法，并且，无论你在想什么，这都一点也不难！

## 构建一个可扩展的应用程序

在接下来的部分中，我将带你完成一个完整的示例，该示例演示了构建一个可扩展的 Windows Forms 应用程序的过程，该应用程序可以通过外部程序集的功能进行增强。如果你没有使用 Windows Forms API 构建 GUI 的经验，你可能想加载提供的解决方案代码并跟着做。

![Image](img/image01664.jpeg) **注意** Windows Forms 是 .NET 平台的初始桌面 API。然而，自 .NET 3.0 发布以来，Windows Presentation Foundation (WPF) API 已成为一个通常更受青睐的 GUI 框架。尽管如此，我将在本文中使用 Windows Forms 作为许多客户端 GUI 示例，因为相关代码比相应的 WPF 代码更直观一些。

如果你不熟悉构建 Windows Forms 应用程序的过程，请随意打开提供的示例代码并跟着做。作为路线图，可扩展应用程序包含以下程序集：

*   `CommonSnappableTypes.dll`：此程序集包含每个插件对象将使用的类型定义，并将由 Windows Forms 应用程序直接引用。
*   `CSharpSnapIn.dll`：一个用 C# 编写的插件，它利用了`CommonSnappableTypes.dll`中的类型。
*   `VbSnapIn.dll`：一个用 Visual Basic 编写的插件，它利用了`CommonSnappableTypes.dll`中的类型。
*   `MyExtendableApp.exe`：此 Windows Forms 应用程序将是可执行应用程序，可以通过每个插件的功能进行扩展。

再次强调，此应用程序将使用动态加载、反射和晚期绑定来动态获取它事先不知道的程序集的功能。

# 构建 CommonSnappableTypes.dll

首要任务是创建一个程序集，其中包含给定插件必须利用的类型，以便插入到可扩展的 Windows Forms 应用程序中。`CommonSnappableTypes`类库项目定义了两个类型：

```
namespace CommonSnappableTypes
{
  public interface IAppFunctionality
  {
    void DoIt();
  }
  [AttributeUsage(AttributeTargets.Class)]
  public sealed class CompanyInfoAttribute : System.Attribute
  {
    public string CompanyName { get; set; }
    public string CompanyUrl { get; set; }
  }
}
```

`IAppFunctionality`接口为所有可由可扩展 Windows Forms 应用程序使用的插件提供了一个多态接口。鉴于这个示例纯粹是说明性的，你提供了一个名为`DoIt()`的单一方法。一个更真实的接口（或一组接口）可能允许对象生成脚本代码、将图像渲染到应用程序的工具箱上，或集成到宿主应用程序的主菜单中。



`CompanyInfoAttribute`类型是一个自定义特性，可应用于任何希望被快照到容器中的类类型。从该类的定义可以看出，`[CompanyInfo]`允许快照开发者提供关于组件来源的一些基本信息。

## 构建 C#快照

接下来，你需要创建一个实现`IAppFunctionality`接口的类型。再次强调，为了聚焦于可扩展应用程序的整体设计，这里使用一个简单的类型。假设一个名为`CSharpSnapIn`的新 C#类库项目定义了一个名为`CSharpModule`的类类型。鉴于此类必须使用`CommonSnappableTypes`中定义的类型，请确保添加对`CommonSnappableTypes`程序集（以及用于显示消息的`System.Windows.Forms.dll`）的引用。代码如下：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using CommonSnappableTypes;
using System.Windows.Forms;

namespace CSharpSnapIn
{
  [CompanyInfo(CompanyName = "FooBar",
    CompanyUrl = "www.FooBar.com")]
  public class CSharpModule : IAppFunctionality
  {
    void IAppFunctionality.DoIt()
    {
      MessageBox.Show("You have just used the C# snap-in!");
    }
  }
}
```

请注意，在支持`IAppFunctionality`接口时，我选择使用显式接口实现（参见第 9 章）。这不是必须的；但这样做的目的是，系统中唯一需要直接与此接口类型交互的部分是宿主 Windows 应用程序。通过显式实现此接口，`DoIt()`方法不会直接从`CSharpModule`类型中暴露出来。

## 构建 Visual Basic 快照

现在，为了模拟一个偏好 Visual Basic 而非 C#的第三方供应商的角色，创建一个新的 Visual Basic 类库（`VbSnapIn`），该库引用与之前`CSharpSnapIn`项目相同的外部程序集。

![Image](img/image01664.jpeg) **注意** 默认情况下，Visual Basic 项目不会在解决方案资源管理器中显示“引用”文件夹。要在 VB 项目中添加引用，请使用“项目”![image](img/image01665.jpeg)“添加引用”菜单选项。

代码（同样）故意保持简单。

```
Imports System.Windows.Forms
Imports CommonSnappableTypes

<CompanyInfo(CompanyName:="Chucky’s Software", CompanyUrl:="www.ChuckySoft.com")>
Public Class VbSnapIn
  Implements IAppFunctionality

Public Sub DoIt() Implements CommonSnappableTypes.IAppFunctionality.DoIt
    MessageBox.Show("You have just used the VB snap in!")
  End Sub
End Class
```

请注意，在 Visual Basic 语法中应用特性需要使用尖括号（`< >`）而不是方括号（`[ ]`）。另外，`Implements`关键字用于在给定的类或结构上实现接口类型。

## 构建可扩展的 Windows Forms 应用程序

最后一步是创建一个新的 C# Windows Forms 应用程序（`MyExtendableApp`），允许用户使用标准的 Windows“打开”对话框选择一个快照。如果你之前没有创建过 Windows Forms 应用程序，你可能只想打开本书源代码中附带的完整代码示例。但是，如果你确实想自己构建 GUI，请从 Visual Studio 的“新建项目”对话框中选择“Windows Forms 应用程序”项目来开始本章的最后一个项目（参见图 15-7）。

![Image](img/image01664.jpeg) **注意** 附录 A 提供了 Windows Forms API 的概述。

![9781484213339_Fig15-07.jpg](img/image01766.jpeg)

图 15-7. 使用 Visual Studio 创建新的 Windows Forms 项目

现在，添加对`CommonSnappableTypes.dll`程序集的引用，但*不要*添加对`CSharpSnapIn.dll`或`VbSnapIn.dll`代码库的引用。同时，将`System.Reflection`和`CommonSnappableTypes`命名空间导入到窗体的主代码文件中（你可以通过右键单击窗体设计器并选择“查看代码”来打开该文件）。请记住，此应用程序的整个目标是使用后期绑定和反射来确定第三方供应商创建的独立二进制文件的“可快照性”。

再次强调，我此时不会详细讨论 Windows Forms 开发的所有细节。然而，GUI 由一个放置在窗体设计器上的`MenuStrip`组件组成；该组件定义了一个名为“File”的顶级菜单项，它提供了一个名为“Snap In Module”的子菜单。此外，主窗口将包含一个`ListBox`类型（我将其重命名为`lstLoadedSnapIns`），用于显示用户加载的每个快照的名称。图 15-8 显示了最终的 GUI。

![9781484213339_Fig15-08.jpg](img/image01767.jpeg)

图 15-8. `MyExtendableApp`的 GUI

处理“File”->“Snap In Module”菜单项`Click`事件的代码（只需在设计时编辑器中双击该菜单项即可创建）会显示一个“文件打开”对话框，并提取所选文件的路径。假设用户没有选择`CommonSnappableTypes.dll`程序集（因为这只是基础设施），则将该路径发送到一个名为`LoadExternalModule()`的辅助函数中进行处理（接下来实现）。如果该方法无法找到实现`IAppFunctionality`的类，则返回`false`。

```
private void snapInModuleToolStripMenuItem_Click(object sender,
  EventArgs e)
{
  // Allow user to select an assembly to load.
  OpenFileDialog dlg = new OpenFileDialog();
  if (dlg.ShowDialog() == DialogResult.OK)
  {
    if(dlg.FileName.Contains("CommonSnappableTypes"))
      MessageBox.Show("CommonSnappableTypes has no snap-ins!");
    else if(!LoadExternalModule(dlg.FileName))
      MessageBox.Show("Nothing implements IAppFunctionality!");
  }
}
```

`LoadExternalModule()`方法执行以下任务：

*   将选定的程序集动态加载到内存中
*   确定程序集是否包含任何实现`IAppFunctionality`的类型
*   使用后期绑定创建类型

如果找到实现`IAppFunctionality`的类型，则调用`DoIt()`方法，并将该类型的完全限定名添加到`ListBox`中（请注意，`foreach`循环将遍历程序集中的所有类型，以考虑单个程序集包含多个快照的可能性）。

```
private bool LoadExternalModule(string path)
{
  bool foundSnapIn = false;
  Assembly theSnapInAsm = null;
  try
  {
    // Dynamically load the selected assembly.
    theSnapInAsm = Assembly.LoadFrom(path);
  }
  catch(Exception ex)
  {
    MessageBox.Show(ex.Message);
    return foundSnapIn;
  }
  // Get all IAppFunctionality-compatible classes in assembly.
  var theClassTypes = from t in theSnapInAsm.GetTypes()
                      where t.IsClass &&
                      (t.GetInterface("IAppFunctionality") != null)
                      select t;
  // Now, create the object and call DoIt() method.
  foreach (Type t in theClassTypes)
  {
    foundSnapIn = true;
    // Use late binding to create the type.
    IAppFunctionality itfApp =
      (IAppFunctionality)theSnapInAsm.CreateInstance(t.FullName, true);
    itfApp.DoIt();
    lstLoadedSnapIns.Items.Add(t.FullName);
  }
  return foundSnapIn;
}
```



此时，您可以运行应用程序。当您选择`CSharpSnapIn.dll`或`VbSnapIn.dll`程序集时，应看到正确的消息显示。最后一项任务是显示由`[CompanyInfo]`特性提供的元数据。为此，请在退出`foreach`作用域之前更新`LoadExternalModule()`，以调用一个名为`DisplayCompanyData()`的新辅助函数。请注意，此方法接受一个`System.Type`参数。

```csharp
private bool LoadExternalModule(string path)
{
...
  foreach (Type t in theClassTypes)
  {
...
    // Show company info.
    DisplayCompanyData(t);
  }
  return foundSnapIn;
}
```

使用传入的类型，直接反射`[CompanyInfo]`特性，如下所示：

```csharp
private void DisplayCompanyData(Type t)
{
  // Get [CompanyInfo] data.
  var compInfo = from ci in t.GetCustomAttributes(false) where
                 (ci.GetType() == typeof(CompanyInfoAttribute))
                 select ci;
  // Show data.
  foreach (CompanyInfoAttribute c in compInfo)
  {
    MessageBox.Show(c.CompanyUrl,
      string.Format("More info about {0} can be found at", c.CompanyName));
  }
}
```

图 15-9 展示了一次可能的运行结果。

![9781484213339_Fig15-09.jpg](img/image01768.jpeg)

图 15-9. 接入外部程序集

太棒了！示例应用程序到此结束。我希望您能认识到，本章介绍的主题在实际应用中非常有用，并且不仅限于工具构建者。

![Image](img/image01664.jpeg) **源代码**  `第 15 章` 子目录中的 `ExtendableApp` 文件夹包含了 `CommonSnappableTypes`、`CSharpSnapIn`、`VbSnapIn` 和 `MyExtendableApp` 项目。

## 总结

反射是健壮的面向对象环境中的一个有趣方面。在 .NET 世界中，反射服务的关键在于 `System.Type` 类和 `System.Reflection` 命名空间。如您所见，反射是在运行时将类型置于“放大镜”下，以理解给定项的“谁、什么、哪里、何时、为什么以及如何”的过程。

后期绑定是在没有事先了解成员具体名称的情况下，创建类型实例并调用其成员的过程。后期绑定通常是*动态加载*的直接结果，动态加载允许您以编程方式将 .NET 程序集加载到内存中。正如本章的可扩展应用程序示例所示，这是工具构建者和工具使用者都使用的强大技术。

本章还探讨了基于特性的编程的角色。当您用特性修饰类型时，结果是增强了底层程序集元数据。

# 第 16 章

![image](img/image01666.jpeg)

## 动态类型与动态语言运行时

.NET 4.0 为 C# 语言引入了一个新关键字，即 `dynamic`。此关键字允许您将类似脚本的行为融入到强类型、类型安全、分号和花括号的世界中。使用这种松散类型，您可以极大地简化一些复杂的编码任务，并获得与多种 .NET 动态语言（如 IronRuby 或 IronPython）互操作的能力。

在本章中，您将了解 C# `dynamic` 关键字，并理解如何使用动态语言运行时（DLR）将松散类型的调用映射到正确的内存对象。在理解了 DLR 提供的服务之后，您将看到使用动态类型来简化执行后期绑定方法调用（通过反射服务）以及与遗留 COM 库轻松通信的示例。

![Image](img/image01664.jpeg) **注意**  不要将 C# `dynamic` 关键字与*动态程序集*的概念混淆（参见第 18 章）。虽然您可以在构建动态程序集时使用 `dynamic` 关键字，但这两个概念最终是独立的。

# C# dynamic 关键字的作用



在第 3 章中，你学习了`var`关键字，它允许你以这样一种方式定义局部变量：底层数据类型在编译时根据初始赋值确定（回想一下，这被称为*隐式类型*）。一旦完成了初始赋值，你就拥有了一个强类型变量，任何尝试分配不兼容值的操作都将导致编译器错误。

要开始研究 C#的`dynamic`关键字，请创建一个名为`DynamicKeyword`的新控制台应用程序项目。现在，在你的`Program`类中编写以下方法，并验证如果取消注释，最后的代码语句确实会触发编译时错误：

```
static void ImplicitlyTypedVariable()
{
  // a 是 List<int> 类型。
  var a = new List<int>();
  a.Add(90);
  // 这会导致编译时错误！
  // a = "Hello";
}
```

仅仅为了使用隐式类型而使用它，被一些人认为是不好的风格（如果你知道你需要一个`List<int>`，就直接声明一个`List<int>`）。然而，正如你在第 12 章中所看到的，隐式类型在 LINQ 中很有用，因为许多 LINQ 查询返回匿名类的枚举（通过投影），你无法直接在 C#代码中声明这些类。但即使在这种情况下，隐式类型的变量实际上仍然是强类型的。

与此相关的是，正如你在第 6 章中所学到的，`System.Object`是.NET Framework 中最顶层的父类，可以表示任何东西。同样，如果你声明一个`object`类型的变量，你拥有一个强类型的数据；然而，它在内存中指向的内容可以根据你对引用的赋值而不同。要访问对象引用在内存中指向的成员，你需要执行显式转换。

假设你有一个名为`Person`的简单类，它定义了两个自动属性（`FirstName`和`LastName`），都封装了一个`string`。现在，观察以下代码：

```
static void UseObjectVarible()
{
  // 假设我们有一个名为 Person 的类。
  object o = new Person() { FirstName = "Mike", LastName = "Larson" };

  // 必须将 object 转换为 Person 才能访问
  // Person 的属性。
  Console.WriteLine("Person’s first name is {0}", ((Person)o).FirstName);
}
```

自.NET 4.0 发布以来，C#语言引入了一个名为`dynamic`的关键字。从高层次来看，你可以将`dynamic`关键字视为`System.Object`的一种特殊形式，因为任何值都可以分配给动态数据类型。乍一看，这可能会显得非常令人困惑，因为你现在似乎有三种方式来定义其底层类型未在代码库中直接指示的数据。例如，这个方法：

```
static void PrintThreeStrings()
{
  var s1 = "Greetings";
  object s2 = "From";
  dynamic s3 = "Minneapolis";

  Console.WriteLine("s1 is of type: {0}", s1.GetType());
  Console.WriteLine("s2 is of type: {0}", s2.GetType());
  Console.WriteLine("s3 is of type: {0}", s3.GetType());
}
```

如果从`Main()`中调用，将打印出以下内容：

```
s1 is of type: System.String
s2 is of type: System.String
s3 is of type: System.String
```

使动态变量与隐式声明或通过`System.Object`引用声明的变量有很大（很大）不同的是，它*不是强类型*的。换句话说，动态数据不是*静态类型*的。就 C#编译器而言，使用`dynamic`关键字声明的数据点可以分配任何初始值，并且在其生命周期内可以重新分配任何新的（可能不相关的）值。考虑以下方法及其输出结果：

```
static void ChangeDynamicDataType()
{
  // 声明一个名为 "t" 的单个动态数据点。
  dynamic t = "Hello!";
  Console.WriteLine("t is of type: {0}", t.GetType());

  t = false;
  Console.WriteLine("t is of type: {0}", t.GetType());

  t = new List<int>();
  Console.WriteLine("t is of type: {0}", t.GetType());
}
```



```text
`t` 的类型为：`System.String`
`t` 的类型为：`System.Boolean`
`t` 的类型为：`System.Collections.Generic.List`1[System.Int32]`
```

在目前的研究阶段，请注意，如果将 `t` 变量声明为 `System.Object` 类型，上述代码的编译和执行结果将完全相同。不过，你很快就会看到，`dynamic` 关键字提供了许多额外的功能。

# 调用动态声明数据的成员

鉴于动态变量可以随时采用任何类型的身份（就像 `System.Object` 类型的变量一样），你接下来可能会想到的问题是如何调用动态变量的成员（属性、方法、索引器、事件注册等）。从语法上讲，这看起来也没什么不同。只需对动态数据变量应用点运算符，指定一个公共成员，并提供任何参数（如果需要）即可。

然而（这是一个非常重要的“然而”），你指定的成员的有效性不会被编译器检查！请记住，与定义为 `System.Object` 的变量不同，动态数据不是静态类型的。直到运行时，你才会知道所调用的动态数据是否支持指定的成员，是否传入了正确的参数，成员名称是否拼写正确，等等。因此，尽管看起来很奇怪，但以下方法可以完美编译：

```
static void InvokeMembersOnDynamicData()
{
  dynamic textData1 = "Hello";
  Console.WriteLine(textData1.ToUpper());

// 你可能会期望这里出现编译器错误！
  // 但它们编译得很好。
  Console.WriteLine(textData1.toupper());
  Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
}
```

请注意，对 `WriteLine()` 的第二次调用尝试在动态数据点上调用名为 `toupper()` 的方法（注意大小写错误——应该是 `ToUpper()`）。如你所见，`textData1` 是 `string` 类型，因此，你知道它没有这个全小写的方法名。此外，`string` 当然也没有一个名为 `Foo()` 的方法，该方法接受 `int`、`string` 和 `DataTime` 对象！

尽管如此，C# 编译器还是满意的。但是，如果你从 `Main()` 内部调用此方法，你将得到类似于以下输出的运行时错误：

```
Unhandled Exception: Microsoft.CSharp.RuntimeBinder.RuntimeBinderException:
’string’ does not contain a definition for ’toupper’
```

调用动态数据成员和强类型数据成员之间的另一个明显区别是，当你对动态数据应用点运算符时，你将*不会*看到预期的 Visual Studio IntelliSense。IDE 将允许你输入你能想到的任何成员名称。

动态数据无法使用 IntelliSense 是合情合理的。但是，请记住，这意味着你在此类数据点上键入 C# 代码时需要格外小心。任何拼写错误或成员大小写不正确都会引发运行时错误，具体来说是 `RuntimeBinderException` 类的一个实例。

# Microsoft.CSharp.dll 程序集的作用

当你创建一个新的 Visual Studio C# 项目时，你将自动获得一个对名为 `Microsoft.CSharp.dll` 的程序集的引用（你可以通过查看解决方案资源管理器的“引用”文件夹来亲自看到这一点）。这个库很小，只定义了一个命名空间（`Microsoft.CSharp.RuntimeBinder`），其中包含两个类（参见图 16-1）。

![9781484213339_Fig16-01.jpg](img/image01769.jpeg)

图 16-1. Microsoft.CSharp.dll 程序集

从它们的名称可以看出，这两个类都是强类型异常。最常见的类是 `RuntimeBinderException`，它表示当你尝试调用动态数据类型上实际不存在的成员时（如 `toupper()` 和 `Foo()` 方法的情况）会抛出的错误。如果你为确实存在的成员指定了错误的参数数据，也会引发同样的错误。

由于动态数据非常不稳定，每当你调用使用 C# `dynamic` 关键字声明的变量上的成员时，你可以将这些调用包装在适当的 `try`/`catch` 块中，并以优雅的方式处理错误，如下所示：

```
static void InvokeMembersOnDynamicData()
{
  dynamic textData1 = "Hello";

try
  {
    Console.WriteLine(textData1.ToUpper());
    Console.WriteLine(textData1.toupper());
    Console.WriteLine(textData1.Foo(10, "ee", DateTime.Now));
  }
  catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

如果你再次调用此方法，你会发现对 `ToUpper()` 的调用（注意大写的 *T* 和 *U*）可以正常工作；但是，随后你会发现错误数据显示在控制台上。

```
HELLO
’string’ does not contain a definition for ’toupper’
```

当然，将所有动态方法调用包装在 `try`/`catch` 块中的过程相当繁琐。只要你注意拼写和参数传递，这并非必需。但是，当你可能事先不知道目标类型上是否存在某个成员时，捕获异常会很方便。

## dynamic 关键字的作用域

回想一下，隐式类型数据（使用 `var` 关键字声明）仅适用于成员作用域内的局部变量。`var` 关键字永远不能用作返回值、参数或类/结构的成员。然而，`dynamic` 关键字并非如此。考虑以下类定义：

```
class VeryDynamicClass
{
  // 一个动态字段。
  private static dynamic myDynamicField;

// 一个动态属性。
  public dynamic DynamicProperty { get; set; }

// 一个动态返回类型和一个动态参数类型。
  public dynamic DynamicMethod(dynamic dynamicParam)
  {
    // 一个动态局部变量。
    dynamic dynamicLocalVar = "Local variable";

int myInt = 10;

if (dynamicParam is int)
    {
      return dynamicLocalVar;
    }
    else
    {
      return myInt;
    }
  }
}
```

你现在可以按预期调用公共成员；但是，由于你在操作动态方法和属性，你无法完全确定数据类型是什么！可以肯定的是，`VeryDynamicClass` 定义在实际应用程序中可能没什么用，但它确实说明了你可以应用此 C# 关键字的作用域。

# dynamic 关键字的限制

虽然可以使用 `dynamic` 关键字定义很多东西，但其用法也存在一些限制。虽然它们不是致命问题，但要知道，动态数据项在调用方法时不能使用 lambda 表达式或 C# 匿名方法。例如，即使目标方法确实接受一个接受 `string` 值并返回 `void` 的委托参数，以下代码也总是会导致错误：

```
dynamic a = GetDynamicObject();

// 错误！动态数据上的方法不能使用 lambda！
a.Method(arg => Console.WriteLine(arg));
```

要规避此限制，你需要直接使用底层委托，使用第 10 章中描述的技术。另一个限制是动态数据点无法理解任何扩展方法（参见第 11 章）。不幸的是，这也包括来自 LINQ API 的任何扩展方法。因此，使用 `dynamic` 关键字声明的变量在 LINQ to Objects 和其他 LINQ 技术中的用途有限。

```
dynamic a = GetDynamicObject();

// 错误！动态数据找不到 Select() 扩展方法！
var data = from d in a select d;
```

# dynamic 关键字的实际用途

鉴于动态数据不是强类型的，在编译时不会被检查，无法触发 IntelliSense，并且不能成为 LINQ 查询的目标，你完全有理由认为，仅仅为了使用而使用 `dynamic` 关键字是一种糟糕的编程实践。




然而，在少数情况下，`dynamic` 关键字可以大幅减少你需要手动编写的代码量。具体来说，如果你正在构建一个大量使用后期绑定（通过反射）的 .NET 应用程序，`dynamic` 关键字可以节省你的输入时间。同样，如果你正在构建一个需要与旧版 COM 库（例如 Microsoft Office 产品）通信的 .NET 应用程序，你可以通过 `dynamic` 关键字极大地简化你的代码库。最后一个例子是，使用 MVC 设计模式构建的网站经常使用 `ViewBag` 类型，该类型也可以通过 `dynamic` 关键字以简化的方式进行访问。

像任何“捷径”一样，你需要权衡利弊。使用 `dynamic` 关键字是在代码简洁性和类型安全性之间进行权衡。虽然 C# 本质上是一种强类型语言，但你可以在每次调用时选择启用（或禁用）动态行为。始终记住，你永远不需要使用 `dynamic` 关键字。你总是可以通过手动编写替代代码（通常代码量会多得多）来达到相同的最终结果。

![Image](img/image01664.jpeg) **源代码** `DynamicKeyword` 项目位于 `第 16 章` 子目录中。

# 动态语言运行时的作用

既然你已经更好地理解了“动态数据”的含义，那么让我们来学习它是如何被处理的。自 .NET 4.0 发布以来，公共语言运行时 (CLR) 得到了一个名为动态语言运行时 (DLR) 的补充运行时环境的支持。“动态运行时”的概念当然并不新鲜。事实上，许多编程语言，如 JavaScript、LISP、Ruby 和 Python，已经使用它多年了。简而言之，动态运行时允许动态语言在完全没有编译时检查的情况下，完全在运行时发现类型。

如果你有强类型语言（包括没有动态类型的 C#）的背景，这种运行时的概念可能看起来不太理想。毕竟，你通常希望尽可能收到编译时错误，而不是运行时错误。尽管如此，动态语言/运行时确实提供了一些有趣的功能，包括：

*   极其灵活的代码库。你可以在不大量更改数据类型的情况下重构代码。
*   一种与在不同平台和编程语言中构建的多种对象类型进行互操作的简单方法。
*   一种在运行时于内存中向类型添加或移除成员的方法。

DLR 的一个作用是使各种动态语言能够在 .NET 运行时上运行，并让它们能够与其他 .NET 代码进行互操作。两种使用 DLR 的流行动态语言是 IronPython 和 IronRuby。这些语言存在于一个动态的世界中，其中类型仅在运行时被发现。然而，这些语言可以访问丰富的 .NET 基类库。更棒的是，由于包含了 `dynamic` 关键字，它们的代码库可以与 C# 进行互操作（反之亦然）。

![Image](img/image01664.jpeg) **注意** 本章不会讨论如何使用 DLR 与动态语言集成。不过，你可以在 IronPython (`http://ironpython.codeplex.com`) 和 IronRuby (`http://rubyforge.org/projects/ironruby`) 网站上找到详细信息。

# 表达式树的作用

DLR 利用*表达式树*以中立的方式捕获动态调用的含义。例如，当 DLR 遇到一些 C# 代码，如下所示：

```
dynamic d = GetSomeData();
d.SuperMethod(12);
```

它会自动构建一个表达式树，其效果是说：“在对象 `d` 上调用名为 `SuperMethod` 的方法，并将数字 `12` 作为参数传入。” 这些信息（正式术语称为*有效载荷*）随后被传递给正确的运行时绑定器，该绑定器可能是 C# 动态绑定器、IronPython 动态绑定器，甚至（稍后会解释）是旧版 COM 对象。

从这里开始，请求被映射到目标对象所需的调用结构中。这些表达式树的好处（除了你不需要手动创建它们之外）在于，它允许你编写固定的 C# 代码语句，而无需担心底层目标实际上是什么（COM 对象、IronPython、IronRuby 代码库等）。图 16-2 从高层次说明了表达式树的概念。

![9781484213339_Fig16-02.jpg](img/image01770.jpeg)

图 16-2. 表达式树以中立的方式捕获动态调用，并由绑定器处理

# System.Dynamic 命名空间的作用

`System.Core.dll` 程序集包含一个名为 `System.Dynamic` 的命名空间。说实话，你很可能永远不需要使用这里面的类型。然而，如果你是一个语言供应商，希望让你的动态语言能够与 DLR 交互，你可以利用 `System.Dynamic` 命名空间来构建自定义的运行时绑定器。

再次强调，在本书中你不需要直接深入研究 `System.Dynamic` 中的类型；不过，如果你感兴趣，可以随时查阅 .NET Framework 4.6 SDK 文档来了解它。出于实用目的，只需知道这个命名空间提供了必要的底层结构，使动态语言能够“感知 .NET”。

# 表达式树的动态运行时查找

如前所述，DLR 会将表达式树传递给目标对象；然而，这种调度会受到几个因素的影响。如果动态数据类型在内存中指向一个 COM 对象，则表达式树会被发送到一个名为 `IDispatch` 的低级 COM 接口。你可能知道，这个接口是 COM 整合其自身动态服务集的方式。然而，COM 对象可以在不使用 DLR 或 C# `dynamic` 关键字的情况下在 .NET 应用程序中使用。但这样做（正如你将看到的）往往会导致更复杂的 C# 编码。

如果动态数据不指向 COM 对象，则表达式树可能会被传递给一个实现了 `IDynamicObject` 接口的对象。该接口在幕后使用，以允许像 IronRuby 这样的语言获取 DLR 表达式树并将其映射到 Ruby 特定的细节。

最后，如果动态数据指向的对象*不是* COM 对象，并且*没有*实现 `IDynamicObject`，那么该对象就是一个普通的、日常的 .NET 对象。在这种情况下，表达式树会被分派给 C# 运行时绑定器进行处理。将表达式树映射到 .NET 特定细节的过程涉及反射服务。

在表达式树被给定的绑定器处理之后，动态数据将被解析为真实的内存中数据类型，然后使用任何必要的参数调用正确的方法。现在，让我们看看 DLR 的一些实际用途，从简化后期绑定的 .NET 调用开始。

# 使用动态类型简化后期绑定调用

你可能决定使用 `dynamic` 关键字的一个场景是当你使用反射服务时，特别是在进行后期绑定方法调用时。在第 15 章中，你看到了几个这种类型的方法调用何时有用的例子，最常见的是当你构建某种可扩展应用程序时。当时，你学习了如何使用 `Activator.CreateInstance()` 方法创建一个 `object`，对于这个对象，你在编译时对其一无所知（除了它的显示名称）。然后你可以利用 `System.Reflection` 命名空间中的类型通过后期绑定来调用成员。回顾第 15 章中的以下示例：

```
static void CreateUsingLateBinding(Assembly asm)
{
  try
  {
    // 获取 Minivan 类型的元数据。
    Type miniVan = asm.GetType("CarLibrary.MiniVan");

    // 动态创建 Minivan 实例。
    object obj = Activator.CreateInstance(miniVan);

    // 获取 TurboBoost 的信息。
    MethodInfo mi = miniVan.GetMethod("TurboBoost");
```



```csharp
// 调用方法（若无参数则传入"null"）。
mi.Invoke(obj, null);
  }
  catch (Exception ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

虽然这段代码能按预期工作，但你可能也会觉得它有些笨拙。在这里，你必须手动使用 `MethodInfo` 类、手动查询元数据等等。下面是同一方法的另一个版本，这次使用了 C# 的 `dynamic` 关键字和 DLR：

```csharp
static void InvokeMethodWithDynamicKeyword(Assembly asm)
{
  try
  {
    // 获取 Minivan 类型的元数据。
    Type miniVan = asm.GetType("CarLibrary.MiniVan");

    // 动态创建 Minivan 并调用方法！
    dynamic obj = Activator.CreateInstance(miniVan);
    obj.TurboBoost();
  }
  catch (Exception ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

通过使用 `dynamic` 关键字声明 `obj` 变量，反射的繁重工作就由 DLR 代劳了。

# 利用 `dynamic` 关键字传递参数

当需要对带参数的方法进行后期绑定调用时，DLR 的实用性就更加明显了。当你使用“长格式”反射调用时，参数需要被打包成一个 `objects` 数组，然后传递给 `MethodInfo` 的 `Invoke()` 方法。

为了用一个新示例来说明，首先创建一个名为 `LateBindingWithDynamic` 的新 C# 控制台应用程序项目。接着，使用 **文件** → **添加** → **新建项目** 菜单选项，向当前解决方案添加一个名为 `MathLibrary` 的类库项目。将 `MathLibrary` 项目中初始的 `Class1.cs` 文件重命名为 `SimpleMath.cs`，并按如下方式实现该类：

```csharp
public class SimpleMath
{
  public int Add(int x, int y)
  {
    return x + y;
  }
}
```

编译好 `MathLibrary.dll` 程序集后，将该库的一个副本放到 `LateBindingWithDynamic` 项目的 `\bin\Debug` 文件夹中。（如果你点击解决方案资源管理器中每个项目的 **显示所有文件** 按钮，就可以直接在项目之间拖放文件。）此时，你的解决方案资源管理器应该类似于图 16-3。

![9781484213339_Fig16-03.jpg](img/image01771.jpeg)

图 16-3。`LateBindingWithDynamic` 项目拥有 `MathLibrary.dll` 的私有副本

> **注意** 请记住，后期绑定的全部意义在于允许应用程序创建一个在清单中没有记录的对象。这就是为什么你要手动将 `MathLibrary.dll` 复制到控制台项目的输出文件夹中，而不是使用 Visual Studio 引用该程序集。

现在，将 `System.Reflection` 命名空间导入到控制台应用程序项目的 `Program.cs` 文件中。接下来，向 `Program` 类添加以下方法，该方法使用典型的反射 API 调用来调用 `Add()` 方法：

```csharp
private static void AddWithReflection()
{
  Assembly asm = Assembly.Load("MathLibrary");
  try
  {
    // 获取 SimpleMath 类型的元数据。
    Type math = asm.GetType("MathLibrary.SimpleMath");

    // 动态创建 SimpleMath 实例。
    object obj = Activator.CreateInstance(math);

    // 获取 Add 方法的信息。
    MethodInfo mi = math.GetMethod("Add");

    // 调用方法（带参数）。
    object[] args = { 10, 70 };
    Console.WriteLine("Result is: {0}", mi.Invoke(obj, args));
  }
  catch (Exception ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

现在，考虑通过以下新方法，使用 `dynamic` 关键字对上述逻辑进行简化：

```csharp
private static void AddWithDynamic()
{
  Assembly asm = Assembly.Load("MathLibrary");

  try
  {
    // 获取 SimpleMath 类型的元数据。
    Type math = asm.GetType("MathLibrary.SimpleMath");

    // 动态创建 SimpleMath 实例。
    dynamic obj = Activator.CreateInstance(math);

    // 注意现在调用 Add() 是多么简单。
    Console.WriteLine("Result is: {0}", obj.Add(10, 70));
  }
  catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

相当不错！如果你从 `Main()` 方法中调用这两个方法，会看到相同的输出。然而，使用 `dynamic` 关键字时，你为自己节省了不少工作量。使用动态定义的数据，你不再需要手动将参数打包成对象数组、查询程序集元数据或其他此类细节。如果你正在构建一个大量使用动态加载/后期绑定的应用程序，我相信你能看到这些代码节省量会随着时间的推移而累积。

> **源代码** `LateBindingWithDynamic` 项目包含在第 16 章子目录中。

# 使用动态数据简化 COM 互操作

让我们看看 `dynamic` 关键字在 COM 互操作项目中的另一个有用场景。如果你没有太多 COM 开发背景，请注意，在接下来的这个示例中，编译后的 COM 库包含元数据，就像 .NET 库一样；但格式完全不同。因此，如果 .NET 程序需要与 COM 对象通信，首要任务是生成所谓的*互操作程序集*（下文将描述）。这样做非常简单。只需激活 **添加引用** 对话框，选择 **COM** 选项卡，然后找到你想要使用的 COM 库（参见图 16-4）。

![9781484213339_Fig16-04.jpg](img/image01772.jpeg)

图 16-4。添加引用对话框的 COM 选项卡会显示你机器上所有已注册的 COM 库

> **注意** 请注意，几个重要的 Microsoft 对象模型（包括 Office 产品）目前只能通过 COM 互操作来访问。因此，即使你没有直接构建 COM 应用程序的经验，也可能需要从 .NET 程序中使用它们。

一旦你选择了某个 COM 库，IDE 会生成一个新的程序集，其中包含 COM 元数据的 .NET 描述。正式地说，这些被称为*互操作性程序集*（或简称为*互操作程序集*）。互操作程序集不包含任何实现代码，除了少量用于帮助将 COM 事件转换为 .NET 事件的代码。然而，这些互操作程序集很有用，因为它们使你的 .NET 代码库免受 COM 内部复杂底层细节的影响。

在你的 C# 代码中，你可以直接针对互操作程序集进行编程，让 CLR（以及如果你使用 `dynamic` 关键字，则让 DLR）自动将 .NET 数据类型映射为 COM 类型，反之亦然。在幕后，数据通过运行时可调用包装器（RCW）在 .NET 和 COM 应用程序之间进行封送处理，RCW 基本上是一个动态生成的代理。这个 RCW 代理会将 .NET 数据类型封送并转换为 COM 类型，并将任何 COM 返回值映射为 .NET 等效值。

图 16-5 展示了 .NET 到 COM 互操作的总体情况。

![9781484213339_Fig16-05.jpg](img/image01773.jpeg)

图 16-5。.NET 程序通过名为 RCW 的代理与 COM 对象通信

# 主互操作程序集的作用

许多由 COM 库供应商（例如允许访问 Microsoft Office 产品对象模型的 Microsoft COM 库）创建的 COM 库都提供了一个“官方”的互操作程序集，称为*主互操作程序集*（PIA）。PIA 是经过优化的互操作程序集，它们清理（并可能扩展）了使用 **添加引用** 对话框引用 COM 库时通常生成的代码。



PIAs 通常列在“添加引用”对话框的“程序集”部分（位于“扩展”子区域下）。实际上，如果你从“添加引用”对话框的“COM”选项卡引用 COM 库，Visual Studio 不会像通常那样生成新的互操作库，而是会使用提供的 PIA。图 16-6 展示了 Microsoft Office Excel 对象模型的 PIA，你将在下一个示例中使用它。

![9781484213339_Fig16-06.jpg](img/image01774.jpeg)

图 16-6. PIA 列在“添加引用”对话框的“.NET”选项卡上

# 嵌入互操作元数据

在 .NET 4.0 发布之前，当 C# 应用程序使用 COM 库（无论是否为 PIA）时，你需要确保客户端计算机上存在互操作程序集的副本。这不仅增加了应用程序安装包的大小，而且安装脚本必须检查 PIA 程序集是否确实存在，如果不存在，则需将副本安装到全局程序集缓存（GAC）中。

然而，在 .NET 4.0 及更高版本中，你现在可以选择将互操作数据直接嵌入到编译后的 .NET 应用程序中。这样做之后，你不再需要随 .NET 应用程序一起分发互操作程序集的副本，因为必要的互操作元数据已硬编码在 .NET 程序中。

默认情况下，当你使用“添加引用”对话框选择 COM 库（无论是否为 PIA）时，IDE 会自动将该库的“嵌入互操作类型”属性设置为 `True`。你可以通过以下方式直接查看此设置：在“解决方案资源管理器”的“引用”文件夹中选择一个被引用的互操作库，然后查看“属性”窗口（参见图 16-7）。

![9781484213339_Fig16-07.jpg](img/image01775.jpeg)

图 16-7. 互操作程序集逻辑可以直接嵌入到你的 .NET 应用程序中

C# 编译器将仅包含你实际使用的互操作库部分。因此，如果真正的互操作库包含数百个 COM 对象的 .NET 描述，你将只引入在 C# 代码中实际使用的子集的定义。除了减少需要分发给客户端的应用程序大小之外，你还获得了更简单的安装路径，因为你无需在目标计算机上安装任何缺失的 PIA。

# 常见的 COM 互操作痛点

在下一个示例之前，让我们再介绍一个预备主题。在 DLR 发布之前，当你编写使用 COM 库（通过互操作程序集）的 C# 代码时，肯定会面临一些挑战。例如，许多 COM 库定义了接受可选参数的方法，而 C# 直到 .NET 3.5 才支持这些参数。这要求你为每个出现的可选参数指定值 `Type.Missing`。例如，如果一个 COM 方法接受五个参数，且所有参数都是可选的，你需要编写以下 C# 代码来接受默认值：

```
myComObj.SomeMethod(Type.Missing, Type.Missing, Type.Missing, Type.Missing, Type.Missing);
```

值得庆幸的是，鉴于如果你不指定特定值，`Type.Missing` 值将在编译时插入，你现在可以编写以下简化代码：

```
myComObj.SomeMethod();
```

与此相关的是，许多 COM 方法支持命名参数，正如你从第 4 章中回忆的那样，这允许你以任意顺序向成员传递值。鉴于 C# 支持相同的功能，你可以轻松地“跳过”一组你不关心的可选参数，只设置你关心的少数几个。

另一个常见的 COM 互操作痛点与许多 COM 方法被设计为接受和返回一种特定数据类型有关，这种数据类型被称为 `Variant`。与 C# 的 `dynamic` 关键字非常相似，`Variant` 数据类型可以动态地分配给任何类型的 COM 数据（字符串、接口引用、数值等）。在你拥有 `dynamic` 关键字之前，传递或接收 `Variant` 数据点需要一些额外的操作，通常是通过大量的强制转换操作。

当你将“嵌入互操作类型”属性设置为 `True` 时，所有 COM `Variant` 类型都会自动映射为 `dynamic` 数据。这不仅会减少在处理底层 COM `Variant` 数据类型时进行额外强制转换操作的需要，还会进一步隐藏一些 COM 复杂性，例如处理 COM 索引器。

为了展示 C# 的可选参数、命名参数和 `dynamic` 关键字如何协同工作以简化 COM 互操作，你现在将构建一个使用 Microsoft Office 对象模型的应用程序。在完成此示例的过程中，你将有机会使用这些新特性，也可以不使用它们，然后比较和对比工作量。

![Image](img/image01664.jpeg) **注意** 如果你没有 Windows Forms 背景，你可能只想将完成的解决方案加载到 Visual Studio 中并试验代码，而不是手动构建此应用程序。

# 使用 C# 动态数据进行 COM 互操作

假设你有一个 Windows Forms GUI 应用程序（名为 `ExportDataToOfficeApp`），其主窗口包含一个名为 `dataGridCars` 的 `DataGridView` 控件。同一个窗口有两个 `Button` 控件，第一个将弹出一个自定义对话框以向网格插入新数据行，第二个将把网格数据导出到 Excel 电子表格。图 16-8 显示了完成的 GUI。

![9781484213339_Fig16-08.jpg](img/image01776.jpeg)

图 16-8. COM 互操作示例的 GUI

`DataGridView` 控件通过处理窗体的 `Load` 事件填充了一些初始数据，如下所示（用作泛型 `List<T>` 类型参数的 `Car` 类是项目中一个具有 `Color`、`Make` 和 `PetName` 属性的简单类）：

```
public partial class MainForm : Form
{
  List<Car> carsInStock = null;

  public MainForm()
  {
    InitializeComponent();
  }

  private void MainForm_Load(object sender, EventArgs e)
  {
    carsInStock = new List<Car>
    {
      new Car {Color="Green", Make="VW", PetName="Mary"},
      new Car {Color="Red", Make="Saab", PetName="Mel"},
      new Car {Color="Black", Make="Ford", PetName="Hank"},
      new Car {Color="Yellow", Make="BMW", PetName="Davie"}
    };

    UpdateGrid();
  }

  private void UpdateGrid()
  {
    // Reset the source of data.
    dataGridCars.DataSource = null;
    dataGridCars.DataSource = carsInStock;
  }
}
```

“Add New Entry to Inventory”按钮的 `Click` 事件将启动一个自定义对话框，允许用户为 `Car` 对象输入新数据，如果用户单击“确定”按钮，数据将添加到网格中（我在此不赘述对话框背后的代码，请参阅提供的解决方案以了解详情）。但是，如果你正在跟着操作，请将 `NewCarDialog.cs`、`NewCarDialog.designer.cs` 和 `NewCarDialog.resx` 文件包含到你的项目中（所有这些文件都是本文代码下载的一部分）。完成此操作后，按如下方式实现主窗口上的“添加”按钮单击处理程序：

```
private void btnAddNewCar_Click(object sender, EventArgs e)
{
  NewCarDialog d = new NewCarDialog();
  if (d.ShowDialog() == DialogResult.OK)
  {
    // Add new car to list.
    carsInStock.Add(d.theCar);
    UpdateGrid();
  }
}
```



`Click`事件处理程序是“将当前库存导出到 Excel”按钮的核心。使用“添加引用”对话框，添加对`Microsoft.Office.Interop.Excel.dll`主互操作程序集的引用（如前文图 16-7 所示）。在窗体的主代码文件中添加以下命名空间别名。请注意，在与 COM 库交互时，定义别名并非强制要求。但这样做可以为所有导入的 COM 对象提供一个方便的限定符，如果某些 COM 对象的名称与.NET 类型冲突，这将非常有用。

```csharp
// 为 Excel 对象模型创建别名。
using Excel = Microsoft.Office.Interop.Excel;
```

实现此按钮的`Click`事件处理程序，以调用名为`ExportToExcel()`的私有辅助函数，如下所示：

```csharp
private void btnExportToExcel_Click(object sender, EventArgs e)
{
  ExportToExcel(carsInStock);
}
```

由于您使用 Visual Studio 导入了 COM 库，PIA 已自动配置，以便将使用的元数据嵌入到.NET 应用程序中（回顾“嵌入互操作类型”属性的作用）。因此，所有 COM `Variant`都被实现为`dynamic`数据类型。此外，您可以使用 C#可选参数和命名参数。鉴于此，请考虑以下`ExportToExcel()`的实现：

```csharp
static void ExportToExcel(List<Car> carsInStock)
{
  // 加载 Excel，然后创建一个新的空白工作簿。
  Excel.Application excelApp = new Excel.Application();
  excelApp.Workbooks.Add();

  // 此示例使用单个工作表。
  Excel._Worksheet workSheet = excelApp.ActiveSheet;

  // 在单元格中建立列标题。
  workSheet.Cells[1, "A"] = "Make";
  workSheet.Cells[1, "B"] = "Color";
  workSheet.Cells[1, "C"] = "Pet Name";

  // 现在，将 List<Car>中的所有数据映射到电子表格的单元格中。
  int row = 1;
  foreach (Car c in carsInStock)
  {
    row++;
    workSheet.Cells[row, "A"] = c.Make;
    workSheet.Cells[row, "B"] = c.Color;
    workSheet.Cells[row, "C"] = c.PetName;
  }

  // 为表格数据提供美观的外观和感觉。
  workSheet.Range["A1"].AutoFormat(
    Excel.XlRangeAutoFormat.xlRangeAutoFormatClassic2);

  // 保存文件，退出 Excel，并向用户显示消息。
  workSheet.SaveAs(string.Format(@"{0}\Inventory.xlsx", Environment.CurrentDirectory));
  excelApp.Quit();
  MessageBox.Show("The Inventory.xslx file has been saved to your app folder",
    "Export complete!");
}
```

此方法首先将 Excel 加载到内存中；但您不会在计算机桌面上看到它。对于此应用程序，您只对使用内部 Excel 对象模型感兴趣。但是，如果您确实想显示 Excel 的 UI，请使用以下附加代码行更新您的方法：

```csharp
static void ExportToExcel(List<Car> carsInStock)
{
  // 加载 Excel，然后创建一个新的空白工作簿。
  Excel.Application excelApp = new Excel.Application();

  // 继续操作，使 Excel 在计算机上可见。
  excelApp.Visible = true;
  // ...
}
```

创建空白工作表后，您添加三个列，其名称与`Car`类的属性类似。然后，您用`List<Car>`的数据填充单元格，并将文件保存为（硬编码的）名称`Inventory.xlsx`。

此时，如果您运行应用程序，添加一些新记录，并将数据导出到 Excel，您将能够打开`Inventory.xlsx`文件，该文件将保存到 Windows 窗体应用程序的`\bin\Debug`文件夹中。图 16-9 显示了一个可能的导出结果。

![9781484213339_Fig16-09.jpg](img/image01777.jpeg)

图 16-9. 将数据导出到 Excel 文件

### 不使用 C#动态数据的 COM 互操作

现在，如果您选择`Microsoft.Office.Interop.Excel.dll`程序集（在解决方案资源管理器中）并将其“嵌入互操作类型”属性设置为`False`，您将遇到新的编译器错误，因为 COM `Variant`数据不再被实现为动态数据，而是作为`System.Object`变量。这将要求您使用大量显式强制转换操作来更新`ExportToExcel()`。

同样，如果此项目是在.NET 3.5 或更早版本下编译的，您将不再受益于可选/命名参数，并且必须显式标记所有缺失的参数。以下是在早期 C#版本中所需的`ExportToExcel()`方法版本（请注意代码复杂性的增加）：

```csharp
static void ExportToExcel2008(List<Car> carsInStock)
{
  Excel.Application excelApp = new Excel.Application();

  // 必须标记缺失的参数！
  excelApp.Workbooks.Add(Type.Missing);

  // 必须将 Object 强制转换为 _Worksheet！
  Excel._Worksheet workSheet = (Excel._Worksheet)excelApp.ActiveSheet;

  // 必须将每个 Object 强制转换为 Range 对象，然后
  // 调用底层的 Value2 属性！
  ((Excel.Range)excelApp.Cells[1, "A"]).Value2 = "Make";
  ((Excel.Range)excelApp.Cells[1, "B"]).Value2 = "Color";
  ((Excel.Range)excelApp.Cells[1, "C"]).Value2 = "Pet Name";

  int row = 1;
  foreach (Car c in carsInStock)
  {
    row++;
    // 必须将每个 Object 强制转换为 Range 并调用底层的 Value2 属性！
    ((Excel.Range)workSheet.Cells[row, "A"]).Value2 = c.Make;
    ((Excel.Range)workSheet.Cells[row, "B"]).Value2 = c.Color;
    ((Excel.Range)workSheet.Cells[row, "C"]).Value2 = c.PetName;
  }

  // 必须调用 get_Range 方法，然后指定所有缺失的参数！
  excelApp.get_Range("A1", Type.Missing).AutoFormat(
    Excel.XlRangeAutoFormat.xlRangeAutoFormatClassic2,
    Type.Missing, Type.Missing, Type.Missing,
    Type.Missing, Type.Missing, Type.Missing);

  // 必须指定所有缺失的可选参数！
  workSheet.SaveAs(string.Format(@"{0}\Inventory.xlsx", Environment.CurrentDirectory),
    Type.Missing, Type.Missing, Type.Missing, Type.Missing, Type.Missing, Type.Missing,
    Type.Missing, Type.Missing, Type.Missing);

  excelApp.Quit();
  MessageBox.Show("The Inventory.xslx file has been saved to your app folder",
    "Export complete!");
}
```

虽然运行此程序的最终结果相同，但我相信您会同意，此版本的方法更加冗长。至此，我们对 C# `dynamic`关键字和 DLR 的探讨就结束了。我希望您能看到这些特性如何简化复杂的编程任务，并且（或许更重要的是）理解其中的权衡。当您选择使用动态数据时，您确实会失去相当多的类型安全性，并且您的代码库更容易出现更多的运行时错误。

虽然关于 DLR 肯定还有更多内容可讲，但本章试图侧重于在日常编程中实用且有用的主题。如果您想了解有关动态语言运行时高级功能的更多信息，例如与脚本语言的集成，请务必查阅.NET Framework 4.6 SDK 文档（从主题“动态语言运行时概述”开始）。

![Image](img/image01664.jpeg) **源代码** ExportDataToOfficeApp 项目包含在第 16 章子目录中。

## 总结

C# 4.0 中引入的`dynamic`关键字允许您定义其真实身份直到运行时才为人所知的数据。当由新的动态语言运行时处理时，自动创建的“表达式树”将被传递给正确的动态语言绑定器，在那里有效负载将被解包并发送到正确的对象成员。




利用动态数据和 DLR，许多复杂的 C# 编程任务可以大幅简化，尤其是将 COM 库整合到 .NET 应用程序中的工作。正如你在本章中所见，.NET 4.0 及更高版本为 COM 互操作提供了许多进一步的简化（这些与动态数据无关），例如将 COM 互操作数据嵌入到应用程序中、可选参数和命名参数。

虽然这些特性确实可以简化代码，但请始终记住，动态数据会使 C# 代码的类型安全性大大降低，并容易引发运行时错误。请务必权衡在 C# 项目中使用动态数据的利弊，并进行相应的测试！

# 第 17 章

![image](img/image01666.jpeg)

# 进程、应用程序域和对象上下文

在第 14 章和第 15 章中，你了解了 CLR 解析引用的外部程序集位置所采取的步骤，以及 .NET 元数据的作用。在本章中，你将更深入地探讨程序集如何由 CLR 承载的细节，并理解进程、应用程序域和对象上下文之间的关系。

简而言之，*应用程序域*（或简称为 *AppDomain*）是给定进程内的逻辑子划分，用于承载一组相关的 .NET 程序集。正如你将看到的，AppDomain 进一步细分为*上下文边界*，用于对具有相似特性的 .NET 对象进行分组。利用上下文的概念，CLR 能够确保具有特殊运行时需求的对象得到适当处理。

虽然确实，许多日常编程任务可能不直接涉及进程、AppDomain 或对象上下文，但在使用众多 .NET API（包括 Windows Communication Foundation (WCF)、多线程和并行处理以及对象序列化）时，理解这些主题非常重要。

# Windows 进程的作用

“进程”的概念早在 .NET 平台发布之前就已存在于基于 Windows 的操作系统中。简单来说，*进程*就是一个正在运行的程序。然而，从形式上讲，进程是一个操作系统级别的概念，用于描述一组资源（例如外部代码库和主线程）以及正在运行的应用程序所使用的必要内存分配。对于每个加载到内存中的 `*.exe`，操作系统都会在其生命周期内创建一个独立且隔离的进程。

使用这种应用程序隔离方法，结果是一个更加健壮和稳定的运行时环境，因为一个进程的失败不会影响另一个进程的功能。此外，一个进程中的数据不能被另一个进程直接访问，除非你使用分布式计算编程 API（例如 Windows Communication Foundation）。基于这些要点，你可以将进程视为正在运行的应用程序的一个固定、安全的边界。

现在，每个 Windows 进程都被分配一个唯一的进程标识符 (PID)，并且可以根据需要（以及通过编程方式）由操作系统独立加载和卸载。你可能知道，Windows 任务管理器实用程序（通过 Ctrl+Shift+Esc 组合键激活）的“进程”选项卡允许你查看有关给定机器上正在运行的进程的各种统计信息。“详细信息”选项卡允许你查看分配的 PID 和映像名称（参见图 17-1）。

![9781484213339_Fig17-01.jpg](img/image01778.jpeg)

图 17-1. Windows 任务管理器

![Image](img/image01664.jpeg) **注意** 在 Windows 10 中，你可以在“服务”选项卡上查看进程的 PID。

# 线程的作用

每个 Windows 进程都包含一个初始“线程”，它充当应用程序的入口点。第 19 章 将详细探讨在 .NET 平台下构建多线程应用程序的细节；然而，为了便于理解此处介绍的主题，你需要一些基本定义。首先，*线程*是进程内的一条执行路径。从形式上讲，由进程入口点创建的第一个线程称为*主线程*。任何 .NET 可执行程序（控制台应用程序、Windows 服务、WPF 应用程序等）都使用 `Main()` 方法标记其入口点。当调用此方法时，主线程会自动创建。

包含单个主执行线程的进程本质上是*线程安全*的，因为在任何给定时间只有一个线程可以访问应用程序中的数据。然而，如果这个单线程正在执行复杂操作（例如打印冗长的文本文件、执行数学密集型计算或尝试连接到千里之外的远程服务器），那么单线程进程（尤其是基于 GUI 的进程）通常会对用户显得有点反应迟钝。

鉴于单线程应用程序的这个潜在缺点，Windows API（以及 .NET 平台）使得主线程可以使用少量 Windows API 函数（例如 `CreateThread()`）来生成额外的辅助线程（也称为*工作线程*）。每个线程（主线程或辅助线程）都成为进程中的一条独特执行路径，并且可以并发访问进程内的所有共享数据点。

你可能已经猜到，开发人员通常会创建额外的线程来帮助提高程序的整体响应能力。多线程进程提供了一种错觉，即许多活动或多或少同时发生。例如，一个应用程序可能会生成一个工作线程来执行劳动密集型的工作单元（再次强调，例如打印大型文本文件）。当这个辅助线程忙碌工作时，主线程仍然对用户输入保持响应，这使整个进程有可能提供更高的性能。然而，实际情况可能并非如此：在单个进程中使用过多线程实际上会*降低*性能，因为 CPU 必须在进程中的活动线程之间切换（这需要时间）。

在某些机器上，多线程通常只是操作系统提供的一种错觉。拥有单个（非超线程）CPU 的机器实际上无法同时处理多个线程。相反，单个 CPU 会在一个时间单位（称为*时间片*）内执行一个线程，这部分取决于线程的优先级级别。当一个线程的时间片用完时，现有线程会被挂起，以允许另一个线程执行其任务。为了让线程记住在被踢出之前正在做什么，每个线程都被赋予写入线程本地存储 (TLS) 的能力，并提供一个单独的调用堆栈，如图 17-2 所示。

![9781484213339_Fig17-02.jpg](img/image01779.jpeg)

图 17-2. Windows 进程/线程关系

如果你对线程的主题不熟悉，不必担心细节。此时，只需记住线程是 Windows 进程内的一条独特执行路径。每个进程都有一个主线程（通过可执行文件的入口点创建），并且可能包含通过编程方式创建的额外线程。

# 在 .NET 平台下与进程交互




虽然进程和线程并非新概念，但在.NET 平台下与这些原语交互的方式已经发生了相当大的变化（变得更好）。为了铺平理解构建多线程程序集的道路（参见第 19 章），让我们首先了解如何使用.NET 基类库与进程交互。

`System.Diagnostics`命名空间定义了许多类型，允许你以编程方式与进程以及各种诊断相关类型（如系统事件日志和性能计数器）进行交互。在本章中，你只关注表 17-1 中定义的进程中心类型。

表 17-1. `System.Diagnostics`命名空间的选择成员

| `System.Diagnostics`命名空间的进程中心类型 | 含义 |
| --- | --- |
| `Process` | `Process`类提供对本地和远程进程的访问，还允许你以编程方式启动和停止进程。 |
| `ProcessModule` | 此类型表示加载到特定进程中的模块（`*.dll`或`*.exe`）。请注意，`ProcessModule`类型可以表示*任何*模块——基于 COM 的、基于.NET 的或传统的基于 C 的二进制文件。 |
| `ProcessModuleCollection` | 这提供了`ProcessModule`对象的强类型集合。 |
| `ProcessStartInfo` | 这指定了通过`Process.Start()`方法启动进程时使用的一组值。 |
| `ProcessThread` | 此类型表示给定进程中的线程。请注意，`ProcessThread`是用于诊断进程线程集的类型，不用于在进程中生成新的执行线程。 |
| `ProcessThreadCollection` | 这提供了`ProcessThread`对象的强类型集合。 |

`System.Diagnostics.Process`类允许你分析给定机器（本地或远程）上运行的进程。`Process`类还提供了允许你以编程方式启动和终止进程、查看（或修改）进程的优先级级别以及获取给定进程中活动线程和/或已加载模块列表的成员。表 17-2 列出了`System.Diagnostics.Process`的一些关键属性。

表 17-2. `Process`类型的选择属性

| 属性 | 含义 |
| --- | --- |
| `ExitTime` | 此属性获取与已终止进程关联的时间戳（以`DateTime`类型表示）。 |
| `Handle` | 此属性返回操作系统分配给该进程的句柄（由`IntPtr`表示）。这在构建需要与非托管代码通信的.NET 应用程序时很有用。 |
| `Id` | 此属性获取关联进程的 PID。 |
| `MachineName` | 此属性获取关联进程正在其上运行的计算机名称。 |
| `MainWindowTitle` | `MainWindowTitle`获取进程主窗口的标题（如果进程没有主窗口，你将收到一个空的`string`）。 |
| `Modules` | 此属性提供对强类型`ProcessModuleCollection`类型的访问，该类型表示当前进程中加载的模块集（`*.dll`或`*.exe`）。 |
| `ProcessName` | 此属性获取进程的名称（正如你所料，它是应用程序本身的名称）。 |
| `Responding` | 此属性获取一个值，指示进程的用户界面是否正在响应用户输入（或当前是否“挂起”）。 |
| `StartTime` | 此属性获取关联进程启动的时间（通过`DateTime`类型）。 |
| `Threads` | 此属性获取关联进程中正在运行的线程集（通过`ProcessThread`对象的集合表示）。 |

除了刚刚检查的属性之外，`System.Diagnostics.Process`还定义了一些有用的方法（参见表 17-3）。

表 17-3. `Process`类型的选择方法

| 方法 | 含义 |
| --- | --- |
| `CloseMainWindow()` | 此方法通过向进程的主窗口发送关闭消息来关闭具有用户界面的进程。 |
| `GetCurrentProcess()` | 此静态方法返回一个新的`Process`对象，该对象表示当前活动的进程。 |
| `GetProcesses()` | 此静态方法返回在给定机器上运行的新`Process`对象数组。 |
| `Kill()` | 此方法立即停止关联的进程。 |
| `Start()` | 此方法启动一个进程。 |

**枚举正在运行的进程**

为了说明操作`Process`对象的过程，创建一个名为`ProcessManipulator`的 C#控制台应用程序项目，并在`Program`类中定义以下静态辅助方法（确保在代码文件中导入`System.Diagnostics`命名空间）：

```csharp
static void ListAllRunningProcesses()
{
  // 获取本地机器上的所有进程，按 PID 排序。
  var runningProcs =
    from proc in Process.GetProcesses(".") orderby proc.Id select proc;

  // 打印每个进程的 PID 和名称。
  foreach(var p in runningProcs)
  {
    string info = string.Format("-> PID: {0}\tName: {1}",
      p.Id, p.ProcessName);
    Console.WriteLine(info);
  }
  Console.WriteLine("************************************\n");
}
```

静态`Process.GetProcesses()`方法返回一个`Process`对象数组，这些对象表示目标机器上正在运行的进程（此处显示的点符号表示本地计算机）。获得`Process`对象数组后，你可以调用表 17-2 和 17-3 中列出的任何成员。在这里，你只是显示每个进程的 PID 和名称，并按 PID 排序。假设`Main()`方法已更新为如下调用`ListAllRunningProcesses()`：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Processes *****\n");
  ListAllRunningProcesses();
  Console.ReadLine();
}
```

你将看到本地计算机上所有进程的名称和 PID。以下是我当前机器上的一些部分输出（你的输出很可能不同）：

```
***** Fun with Processes *****

-> PID: 0        Name: Idle
-> PID: 4        Name: System
-> PID: 108      Name: iexplore
-> PID: 268      Name: smss
-> PID: 432      Name: csrss
-> PID: 448      Name: svchost
-> PID: 472      Name: wininit
-> PID: 504      Name: csrss
-> PID: 536      Name: winlogon
-> PID: 560      Name: services
-> PID: 584      Name: lsass
-> PID: 592      Name: lsm
-> PID: 660      Name: devenv
-> PID: 684      Name: svchost
-> PID: 760      Name: svchost
-> PID: 832      Name: svchost
-> PID: 844      Name: svchost
-> PID: 856      Name: svchost
-> PID: 900      Name: svchost
-> PID: 924      Name: svchost
-> PID: 956      Name: VMwareService
-> PID: 1116     Name: spoolsv
-> PID: 1136     Name: ProcessManipulator.vshost
************************************
```

**调查特定进程**

除了获取给定机器上所有正在运行的进程的完整列表外，静态`Process.GetProcessById()`方法还允许你通过关联的 PID 获取单个`Process`对象。如果你请求访问一个不存在的 PID，则会抛出`ArgumentException`异常。例如，如果你有兴趣获取一个表示 PID 为 987 的进程的`Process`对象，你可以编写以下代码：

```csharp
// 如果没有 PID 为 987 的进程，将抛出运行时异常。
static void GetSpecificProcess()
{
  Process theProc = null;
  try
  {
    theProc = Process.GetProcessById(987);
  }
  catch(ArgumentException ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```



至此，您已经学会了如何获取所有进程的列表，以及如何通过 PID 查找特定进程。虽然发现 PID 和进程名称有一定用处，但 `Process` 类还允许您发现给定进程内使用的当前线程和库集合。接下来，我们看看如何做到这一点。

# 调查进程的线程集

线程集由强类型的 `ProcessThreadCollection` 集合表示，该集合包含若干独立的 `ProcessThread` 对象。为了说明这一点，假设已将以下额外的静态辅助函数添加到当前应用程序中：

```csharp
static void EnumThreadsForPid(int pID)
{
  Process theProc = null;
  try
  {
    theProc = Process.GetProcessById(pID);
  }
  catch(ArgumentException ex)
  {
    Console.WriteLine(ex.Message);
    return;
  }

  // 列出指定进程中每个线程的统计信息。
  Console.WriteLine("Here are the threads used by: {0}",
    theProc.ProcessName);
  ProcessThreadCollection theThreads = theProc.Threads;

  foreach(ProcessThread pt in theThreads)
  {
    string info =
    string.Format("-> Thread ID: {0}\tStart Time: {1}\tPriority: {2}",
      pt.Id , pt.StartTime.ToShortTimeString(), pt.PriorityLevel);
    Console.WriteLine(info);
  }
  Console.WriteLine("************************************\n");
}
```

如您所见，`System.Diagnostics.Process` 类型的 `Threads` 属性提供了对 `ProcessThreadCollection` 类的访问。在这里，我们打印了客户端指定进程中每个线程的分配线程 ID、启动时间和优先级级别。现在，按如下方式更新程序的 `Main()` 方法，以提示用户输入要调查的 PID：

```csharp
static void Main(string[] args)
{
...
  // 提示用户输入 PID 并打印出活动线程集。
  Console.WriteLine("***** Enter PID of process to investigate *****");
  Console.Write("PID: ");
  string pID = Console.ReadLine();
  int theProcID = int.Parse(pID);

  EnumThreadsForPid(theProcID);
  Console.ReadLine();
}
```

运行程序时，您现在可以输入机器上任何进程的 PID，并查看该进程中使用的线程。以下输出显示了 PID 为 108 的进程所使用的线程，该进程恰好是 Microsoft Internet Explorer：

```
***** Enter PID of process to investigate *****
PID: 108
Here are the threads used by: iexplore
-> Thread ID: 680       Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2040      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 880       Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3380      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3376      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3448      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3476      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2264      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2380      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2384      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 2308      Start Time: 9:05 AM      Priority: Normal
-> Thread ID: 3096      Start Time: 9:07 AM      Priority: Highest
-> Thread ID: 3600      Start Time: 9:45 AM      Priority: Normal
-> Thread ID: 1412      Start Time: 10:02 AM     Priority: Normal
```

除了 `Id`、`StartTime` 和 `PriorityLevel` 之外，`ProcessThread` 类型还有其他值得关注的成员。表 17-4 记录了一些有用的成员。

**表 17-4. ProcessThread 类型的部分成员**

| 成员 | 含义 |
| --- | --- |
| `CurrentPriority` | 获取线程的当前优先级 |
| `Id` | 获取线程的唯一标识符 |
| `IdealProcessor` | 设置此线程运行的首选处理器 |
| `PriorityLevel` | 获取或设置线程的优先级级别 |
| `ProcessorAffinity` | 设置关联线程可以在其上运行的处理器 |
| `StartAddress` | 获取操作系统调用以启动此线程的函数的内存地址 |
| `StartTime` | 获取操作系统启动线程的时间 |
| `ThreadState` | 获取此线程的当前状态 |
| `TotalProcessorTime` | 获取此线程使用处理器的总时间 |
| `WaitReason` | 获取线程等待的原因 |

在继续阅读之前，请注意，`ProcessThread` 类型*不是*用于在 .NET 平台下创建、挂起或终止线程的实体。相反，`ProcessThread` 是用于获取正在运行的进程中活动 Windows 线程的诊断信息的工具。同样，您将在第 19 章中研究如何使用 `System.Threading` 命名空间构建多线程应用程序。

# 调查进程的模块集

接下来，让我们看看如何遍历给定进程中托管的已加载模块数量。在讨论进程时，*模块*是一个通用术语，用于描述由特定进程托管的给定 `*.dll`（或 `*.exe` 本身）。当您通过 `Process.Modules` 属性访问 `ProcessModuleCollection` 时，您能够枚举进程中托管的*所有模块*：基于 .NET、基于 COM 或传统的基于 C 的库。思考以下额外的辅助函数，它将根据 PID 枚举特定进程中的模块：

```csharp
static void EnumModsForPid(int pID)
{
  Process theProc = null;
  try
  {
    theProc = Process.GetProcessById(pID);
  }
  catch(ArgumentException ex)
  {
    Console.WriteLine(ex.Message);
    return;
  }

  Console.WriteLine("Here are the loaded modules for: {0}",
    theProc.ProcessName);
  ProcessModuleCollection theMods = theProc.Modules;
  foreach(ProcessModule pm in theMods)
  {
    string info = string.Format("-> Mod Name: {0}", pm.ModuleName);
    Console.WriteLine(info);
  }
  Console.WriteLine("************************************\n");
}
```

为了查看一些可能的输出，让我们检查托管当前示例程序 (`ProcessManipulator`) 的进程的已加载模块。为此，请运行应用程序，通过任务管理器识别分配给 `ProcessManipulator.exe` 的 PID，并将此值传递给 `EnumModsForPid()` 方法（请确保相应地更新您的 `Main()` 方法）。完成后，您可能会惊讶地看到一个简单的控制台应用程序项目所使用的 `*.dll` 列表（`GDI32.dll`、`USER32.dll`、`ole32.dll` 等）。请考虑以下输出：

```
Here are the loaded modules for: ProcessManipulator
-> Mod Name: ProcessManipulator.exe
-> Mod Name: ntdll.dll
-> Mod Name: MSCOREE.DLL
-> Mod Name: KERNEL32.dll
-> Mod Name: KERNELBASE.dll
-> Mod Name: ADVAPI32.dll
-> Mod Name: msvcrt.dll
-> Mod Name: sechost.dll
-> Mod Name: RPCRT4.dll
-> Mod Name: SspiCli.dll
-> Mod Name: CRYPTBASE.dll
-> Mod Name: mscoreei.dll
-> Mod Name: SHLWAPI.dll
-> Mod Name: GDI32.dll
-> Mod Name: USER32.dll
-> Mod Name: LPK.dll
-> Mod Name: USP10.dll
-> Mod Name: IMM32.DLL
-> Mod Name: MSCTF.dll
-> Mod Name: clr.dll
-> Mod Name: MSVCR100_CLR0400.dll
-> Mod Name: mscorlib.ni.dll
-> Mod Name: nlssorting.dll
-> Mod Name: ole32.dll
-> Mod Name: clrjit.dll
-> Mod Name: System.ni.dll
-> Mod Name: System.Core.ni.dll
-> Mod Name: psapi.dll
-> Mod Name: shfolder.dll
-> Mod Name: SHELL32.dll
************************************
```

# 以编程方式启动和停止进程



# `System.Diagnostics.Process` 类：`Start()` 和 `Kill()` 方法

此处探讨的 `System.Diagnostics.Process` 类的最后两个方面是 `Start()` 和 `Kill()` 方法。顾名思义，这些成员分别提供了一种以编程方式启动和终止进程的方法。例如，请考虑以下静态 `StartAndKillProcess()` 辅助方法：

![Image](img/image01664.jpeg) **注意** 你必须以管理员权限运行 Visual Studio 才能启动新进程。否则，你将收到运行时错误。

```
static void StartAndKillProcess()
{
  Process ieProc = null;

// 启动 Internet Explorer，并导航到 facebook！
  try
  {
    ieProc = Process.Start("IExplore.exe", "www.facebook.com");
  }
  catch (InvalidOperationException ex)
  {
    Console.WriteLine(ex.Message);
  }

Console.Write("--> 按回车键终止 {0}...", ieProc.ProcessName);
  Console.ReadLine();

// 终止 iexplore.exe 进程。
  try
  {
    ieProc.Kill();
  }
  catch (InvalidOperationException ex)
  {
    Console.WriteLine(ex.Message);
  }
}
```

静态 `Process.Start()` 方法已被重载多次。至少，你需要指定要启动的进程的友好名称（例如 Microsoft Internet Explorer，`iexplore.exe`）。此示例使用了 `Start()` 方法的一个变体，该变体允许你指定要传递给程序入口点（即 `Main()` 方法）的任何附加参数。

调用 `Start()` 方法后，你将获得对新激活进程的引用。当你想终止该进程时，只需调用实例级别的 `Kill()` 方法即可。此处，你将 `Start()` 和 `Kill()` 的调用包装在 `try`/`catch` 块中，并处理任何 `InvalidOperationException` 错误。这在调用 `Kill()` 方法时尤其重要，因为如果在调用 `Kill()` 之前进程已被终止，则会引发此错误。

# 使用 `ProcessStartInfo` 类控制进程启动

`Start()` 方法还允许你传入 `System.Diagnostics.ProcessStartInfo` 类型，以指定关于给定进程应如何启动的附加信息。以下是 `ProcessStartInfo` 的部分定义（有关完整详细信息，请参阅 .NET Framework 4.5 SDK 文档）：

```
public sealed class ProcessStartInfo : object
{
  public ProcessStartInfo();
  public ProcessStartInfo(string fileName);
  public ProcessStartInfo(string fileName, string arguments);
  public string Arguments { get; set; }
  public bool CreateNoWindow { get; set; }
  public StringDictionary EnvironmentVariables { get; }
  public bool ErrorDialog { get; set; }
  public IntPtr ErrorDialogParentHandle { get; set; }
  public string FileName { get; set; }
  public bool LoadUserProfile { get; set; }
  public SecureString Password { get; set; }
  public bool RedirectStandardError { get; set; }
  public bool RedirectStandardInput { get; set; }
  public bool RedirectStandardOutput { get; set; }
  public Encoding StandardErrorEncoding { get; set; }
  public Encoding StandardOutputEncoding { get; set; }
  public bool UseShellExecute { get; set; }
  public string Verb { get; set; }
  public string[] Verbs { get; }
  public ProcessWindowStyle WindowStyle { get; set; }
  public string WorkingDirectory { get; set; }
}
```

为了说明如何微调进程启动，以下是 `StartAndKillProcess()` 的修改版本，它将加载 Microsoft Internet Explorer，导航到 `www.facebook.com`，并以最大化状态显示窗口：

```
static void StartAndKillProcess()
{
  Process ieProc = null;

// 启动 Internet Explorer，导航到 facebook，
  // 并以最大化窗口显示。
  try
  {
    ProcessStartInfo startInfo = new
      ProcessStartInfo("IExplore.exe", "www.facebook.com");
    startInfo.WindowStyle = ProcessWindowStyle.Maximized;

ieProc = Process.Start(startInfo);
  }
  catch (InvalidOperationException ex)
  {
    Console.WriteLine(ex.Message);
  }
...
}
```

很好！既然你已经了解了 Windows 进程的作用以及如何从 C# 代码与它们交互，那么你就可以准备研究 .NET 应用程序域的概念了。

![Image](img/image01664.jpeg) **源代码** `ProcessManipulator` 项目包含在 `Chapter 17` 子目录中。

# 理解 .NET 应用程序域

在 .NET 平台上，可执行文件并不像传统非托管应用程序那样直接托管在 Windows 进程中。相反，.NET 可执行文件由进程内的一个逻辑分区托管，该分区称为*应用程序域*。正如你将看到的，单个进程可能包含多个应用程序域，每个域都托管着一个 .NET 可执行文件。这种对传统 Windows 进程的额外细分提供了几个好处，其中一些如下：

- AppDomain 是 .NET 平台与操作系统无关特性的一个关键方面，因为这种逻辑划分抽象了底层操作系统表示已加载可执行文件方式的差异。
- 就处理能力和内存而言，AppDomain 的开销远低于完整的进程。因此，CLR 加载和卸载应用程序域的速度比正式进程快得多，并且可以显著提高服务器应用程序的可扩展性。
- AppDomain 为托管已加载的应用程序提供了更深层次的隔离。如果进程中的一个 AppDomain 发生故障，其余 AppDomain 仍能保持功能。

如前所述，单个进程可以托管任意数量的 AppDomain，每个 AppDomain 与此进程（或任何其他进程）中的其他 AppDomain 完全隔离。鉴于此，请注意，在一个 AppDomain 中运行的应用程序无法获取另一个 AppDomain 中的任何类型的数据（全局变量或静态字段），除非它们使用分布式编程协议（例如 Windows Communication Foundation）。

虽然单个进程*可能*托管多个 AppDomain，但通常情况并非如此。至少，一个操作系统进程将托管所谓的*默认应用程序域*。这个特定的应用程序域是在进程启动时由 CLR 自动创建的。此后，CLR 会根据需要创建额外的应用程序域。

# `System.AppDomain` 类

.NET 平台允许你使用 `mscorlib.dll` 的 `System` 命名空间中的 `AppDomain` 类，以编程方式监控 AppDomain、在运行时创建新的 AppDomain（或卸载它们）、将程序集加载到 AppDomain 中，以及执行大量其他任务。表 17-5 记录了 `AppDomain` 类的一些有用方法（有关完整详细信息，请参阅 .NET Framework 4.6 SDK 文档）。

**表 17-5.** `AppDomain` 的精选方法

| 方法 | 生命周期含义 |
| --- | --- |
| `CreateDomain()` | 此静态方法允许你在当前进程中创建一个新的 `AppDomain`。 |
| `ExecuteAssembly()` | 此方法根据文件名在应用程序域内执行 `*.exe` 程序集。 |
| `GetAssemblies()` | 此方法获取已加载到此应用程序域中的 .NET 程序集集合（基于 COM 或 C 的二进制文件将被忽略）。 |
| `GetCurrentThreadId()` | 此静态方法返回当前应用程序域中活动线程的 ID。 |
| `Load()` | 此方法用于将程序集动态加载到当前应用程序域中。 |
| `Unload()` | 这是另一个静态方法，允许你卸载给定进程中的指定 AppDomain。 |

![Image](img/image01664.jpeg) **注意** .NET 平台不允许你从内存中卸载特定的程序集。以编程方式卸载库的唯一方法是通过 `Unload()` 方法拆除托管应用程序域。



此外，`AppDomain`类定义了一组属性，当您想要监控给定应用程序域的活动时，这些属性会很有用。表 17-6 记录了一些核心属性。

表 17-6. `AppDomain`的精选属性

| 属性 | 含义 |
| --- | --- |
| `BaseDirectory` | 获取程序集解析器用于探测程序集的目录路径。 |
| `CurrentDomain` | 此静态属性获取当前执行线程的应用程序域。 |
| `FriendlyName` | 获取当前应用程序域的友好名称。 |
| `MonitoringIsEnabled` | 获取或设置一个值，该值指示是否为当前进程启用了应用程序域的 CPU 和内存监控。一旦为进程启用了监控，就无法禁用它。 |
| `SetupInformation` | 获取给定应用程序域的配置详细信息，由`AppDomainSetup`对象表示。 |

最后但同样重要的是，`AppDomain`类支持一组与应用程序域生命周期各个方面相对应的事件。表 17-7 显示了一些您可以挂钩的更有用的事件。

表 17-7. `AppDomain`类型的精选事件

| 事件 | 含义 |
| --- | --- |
| `AssemblyLoad` | 当程序集加载到内存中时发生。 |
| `AssemblyResolve` | 当程序集解析器找不到所需程序集的位置时，将触发此事件。 |
| `DomainUnload` | 当`AppDomain`即将从宿主进程中卸载时发生。 |
| `FirstChanceException` | 此事件允许您在 CLR 开始寻找合适的`catch`语句之前，收到应用程序域中已引发异常的通知。 |
| `ProcessExit` | 当默认应用程序域的父进程退出时，在默认应用程序域上发生。 |
| `UnhandledException` | 当异常未被异常处理程序捕获时发生。 |

# 与默认应用程序域交互

回想一下，当.NET 可执行文件启动时，CLR 会自动将其放入宿主进程的默认`AppDomain`中。这是自动且透明地完成的，您永远不需要编写任何特定代码来执行此操作。但是，您的应用程序可以使用静态的`AppDomain.CurrentDomain`属性来访问此默认应用程序域。获得此访问点后，您就可以挂钩任何感兴趣的事件，或使用`AppDomain`的方法和属性来执行一些运行时诊断。

要了解如何与默认应用程序域交互，请先创建一个名为`DefaultAppDomainApp`的新控制台应用程序项目。现在，使用以下逻辑更新您的`program`，该逻辑将使用`AppDomain`类的一些成员来显示有关默认应用程序域的一些详细信息：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with the default AppDomain *****\n");
        DisplayDADStats();
        Console.ReadLine();
    }

    private static void DisplayDADStats()
    {
        // Get access to the AppDomain for the current thread.
        AppDomain defaultAD = AppDomain.CurrentDomain;

        // Print out various stats about this domain.
        Console.WriteLine("Name of this domain: {0}", defaultAD.FriendlyName);
        Console.WriteLine("ID of domain in this process: {0}", defaultAD.Id);
        Console.WriteLine("Is this the default domain?: {0}",
            defaultAD.IsDefaultAppDomain());
        Console.WriteLine("Base directory of this domain: {0}", defaultAD.BaseDirectory);
    }
}
```

此示例的输出如下所示：

```
***** Fun with the default AppDomain *****

Name of this domain: DefaultAppDomainApp.exe
ID of domain in this process: 1
Is this the default domain?: True
Base directory of this domain: E:\MyCode\DefaultAppDomainApp\bin\Debug\
```

请注意，默认应用程序域的名称将与其中包含的可执行文件的名称相同（在此示例中为`DefaultAppDomainApp.exe`）。另请注意，基目录值（将用于探测外部所需的私有程序集）映射到已部署可执行文件的当前位置。

# 枚举已加载的程序集

还可以使用实例级方法`GetAssemblies()`发现给定应用程序域中所有已加载的.NET 程序集。此方法将返回一个`Assembly`对象数组，正如您从第 15 章中回忆的那样，该对象是`System.Reflection`命名空间的成员（因此不要忘记将此命名空间导入到您的 C#代码文件中）。

为了说明，在`Program`类中定义一个名为`ListAllAssembliesInAppDomain()`的新方法。此辅助方法将获取所有已加载的程序集，并打印每个程序集的友好名称和版本。

```csharp
static void ListAllAssembliesInAppDomain()
{
    // Get access to the AppDomain for the current thread.
    AppDomain defaultAD = AppDomain.CurrentDomain;

    // Now get all loaded assemblies in the default AppDomain.
    Assembly[] loadedAssemblies = defaultAD.GetAssemblies();
    Console.WriteLine("***** Here are the assemblies loaded in {0} *****\n",
        defaultAD.FriendlyName);
    foreach(Assembly a in loadedAssemblies)
    {
        Console.WriteLine("-> Name: {0}", a.GetName().Name);
        Console.WriteLine("-> Version: {0}\n", a.GetName().Version);
    }
}
```

假设您已更新`Main()`方法以调用此新成员，您将看到托管可执行文件的应用程序域当前正在使用以下.NET 库：

```
***** Here are the assemblies loaded in DefaultAppDomainApp.exe *****

-> Name: mscorlib
-> Version: 4.0.0.0

-> Name: DefaultAppDomainApp
-> Version: 1.0.0.0
```

现在要理解，随着您编写新的 C#代码，已加载程序集的列表随时可能发生变化。例如，假设您已更新`ListAllAssembliesInAppDomain()`方法以使用 LINQ 查询，该查询将按名称对已加载的程序集进行排序，如下所示：

```csharp
static void ListAllAssembliesInAppDomain()
{
    // Get access to the AppDomain for the current thread.
    AppDomain defaultAD = AppDomain.CurrentDomain;

    // Now get all loaded assemblies in the default AppDomain.
    var loadedAssemblies = from a in defaultAD.GetAssemblies()
        orderby a.GetName().Name select a;

    Console.WriteLine("***** Here are the assemblies loaded in {0} *****\n",
        defaultAD.FriendlyName);
    foreach (var a in loadedAssemblies)
    {
        Console.WriteLine("-> Name: {0}", a.GetName().Name);
        Console.WriteLine("-> Version: {0}\n", a.GetName().Version);
    }
}
```

如果您再次运行该程序，您将看到`System.Core.dll`和`System.dll`也已加载到内存中，因为 LINQ to Objects API 需要它们。

```
***** Here are the assemblies loaded in DefaultAppDomainApp.exe *****

-> Name: DefaultAppDomainApp
-> Version: 1.0.0.0

-> Name: mscorlib
-> Version: 4.0.0.0

-> Name: System
-> Version: 4.0.0.0

-> Name: System.Core
-> Version: 4.0.0.0
```

# 接收程序集加载通知

如果您希望在将新程序集加载到给定应用程序域时收到 CLR 的通知，您可以处理`AssemblyLoad`事件。此事件针对`AssemblyLoadEventHandler`委托进行类型化，该委托可以指向任何以`System.Object`作为第一个参数、以`AssemblyLoadEventArgs`作为第二个参数的方法。

让我们向当前的`Program`类添加一个名为`InitDAD()`的最终方法。顾名思义，此方法将初始化默认应用程序域，具体方式是通过合适的 lambda 表达式处理`AssemblyLoad`事件。


```csharp
private static void InitDAD()
{
  // 此逻辑将在应用程序域中加载任何程序集后，
  // 打印出该程序集的名称。
  AppDomain defaultAD = AppDomain.CurrentDomain;
  defaultAD.AssemblyLoad += (o, s) =>
    {
      Console.WriteLine("{0} 已被加载！", s.LoadedAssembly.GetName().Name);
    };
}
```

正如你所料，当你运行修改后的应用程序时，每当有新程序集被加载，你都会收到通知。这里，我们只是通过传入的 `AssemblyLoadedEventArgs` 参数的 `LoadedAssembly` 属性来打印程序集的友好名称。

![Image](img/image01664.jpeg) **源代码** `DefaultAppDomainApp` 项目位于 `Chapter 17` 子目录中。

# 创建新的应用程序域

回顾一下，单个进程能够通过静态的 `AppDomain.CreateDomain()` 方法托管多个应用程序域。虽然动态创建新的 `AppDomain` 对于大多数 .NET 应用程序来说是一项相当不常见的任务，但理解其基本操作仍然很重要。例如，正如你将在本书后面看到的，当你构建*动态程序集*（参见第 18 章）时，你需要将它们安装到自定义的 `AppDomain` 中。同样，一些 .NET 安全 API 也要求你了解如何构造新的 `AppDomain`，以便根据提供的安全凭据隔离程序集。

为了研究如何动态创建新的应用程序域（以及如何将新程序集加载到这些自定义宿主中），请创建一个名为 `CustomAppDomains` 的新控制台应用程序项目。`AppDomain.CreateDomain()` 方法已被多次重载。至少，你需要指定要构造的新应用程序域的友好名称。用以下代码更新你的 `Program` 类。这里，我们利用了上一个示例中的 `ListAllAssembliesInAppDomain()` 方法；不过，这次我们将要分析的 `AppDomain` 对象作为传入参数传递进去。

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 自定义 AppDomain 的乐趣 *****\n");

    // 显示默认 AppDomain 中所有已加载的程序集。
    AppDomain defaultAD = AppDomain.CurrentDomain;
    ListAllAssembliesInAppDomain(defaultAD);
    // 创建一个新的 AppDomain。
    MakeNewAppDomain();
    Console.ReadLine();
  }

  private static void MakeNewAppDomain()
  {
    // 在当前进程中创建一个新的 AppDomain 并
    // 列出已加载的程序集。
    AppDomain newAD = AppDomain.CreateDomain("SecondAppDomain");
    ListAllAssembliesInAppDomain(newAD);
  }

  static void ListAllAssembliesInAppDomain(AppDomain ad)
  {
    // 现在获取默认 AppDomain 中所有已加载的程序集。
    var loadedAssemblies = from a in ad.GetAssemblies()
                           orderby a.GetName().Name select a;

    Console.WriteLine("***** 以下是 {0} 中加载的程序集 *****\n",
      ad.FriendlyName);
    foreach (var a in loadedAssemblies)
    {
      Console.WriteLine("-> 名称: {0}", a.GetName().Name);
      Console.WriteLine("-> 版本: {0}\n", a.GetName().Version);
    }
  }
}
```

如果你运行当前示例，你会看到默认应用程序域（`CustomAppDomains.exe`）已加载了 `mscorlib.dll`、`System.dll`、`System.Core.dll` 和 `CustomAppDomains.exe`（基于当前项目的 C# 代码库）。然而，新的应用程序域只包含 `mscorlib.dll`，正如你所记得的，这是 CLR 为每个应用程序域始终加载的那个 .NET 程序集。

```
***** 自定义 AppDomain 的乐趣 *****

***** 以下是 CustomAppDomains.exe 中加载的程序集 *****

-> 名称: CustomAppDomains
-> 版本: 1.0.0.0

-> 名称: mscorlib
-> 版本: 4.0.0.0

-> 名称: System
-> 版本: 4.0.0.0

-> 名称: System.Core
-> 版本: 4.0.0.0

***** 以下是 SecondAppDomain 中加载的程序集 *****

-> 名称: mscorlib
-> 版本: 4.0.0.0
```

![Image](img/image01664.jpeg) **注意** 如果你调试此项目（通过 F5），你会发现每个 `AppDomain` 中加载了许多额外的程序集，这些程序集由 Visual Studio 调试进程使用。直接运行此项目（通过 Ctrl+F5）将只显示每个 `AppDomain` 直接包含的程序集。

如果你有传统 Windows 背景，这可能会显得违反直觉。（你可能认为，两个应用程序域都可以访问相同的程序集集合。）但请记住，程序集是加载到*应用程序域*中，而不是直接加载到进程本身。

## 将程序集加载到自定义应用程序域中

CLR 在需要时总是将程序集加载到默认应用程序域中。但是，如果你确实手动创建了新的 `AppDomain`，则可以使用 `AppDomain.Load()` 方法将程序集加载到该 `AppDomain` 中。另外，请注意，可以调用 `AppDomain.ExecuteAssembly()` 方法来加载 `*.exe` 程序集并执行其 `Main()` 方法。

假设你想将 `CarLibrary.dll` 加载到新的辅助 `AppDomain` 中。假设你已将此库复制到当前应用程序的 `\bin\Debug` 文件夹中，你可以像这样更新 `MakeNewAppDomain()` 方法（请确保导入 `System.IO` 命名空间，以便访问 `FileNotFoundException` 类）：

```csharp
private static void MakeNewAppDomain()
{
  // 在当前进程中创建一个新的 AppDomain。
  AppDomain newAD = AppDomain.CreateDomain("SecondAppDomain");

  try
  {
    // 现在将 CarLibrary.dll 加载到这个新域中。
    newAD.Load("CarLibrary");
  }
  catch (FileNotFoundException ex)
  {
    Console.WriteLine(ex.Message);
  }

  // 列出所有程序集。
  ListAllAssembliesInAppDomain(newAD);
}
```

这次，程序的输出将如下所示（注意 `CarLibrary.dll` 的存在）：

```
***** 自定义 AppDomain 的乐趣 *****

***** 以下是 CustomAppDomains.exe 中加载的程序集 *****

-> 名称: CustomAppDomains
-> 版本: 1.0.0.0

-> 名称: mscorlib
-> 版本: 4.0.0.0

-> 名称: System
-> 版本: 4.0.0.0

-> 名称: System.Core
-> 版本: 4.0.0.0

***** 以下是 SecondAppDomain 中加载的程序集 *****

-> 名称: CarLibrary
-> 版本: 2.0.0.0

-> 名称: mscorlib
-> 版本: 4.0.0.0
```

![Image](img/image01664.jpeg) **注意** 请记住，如果你调试此应用程序，你会看到每个应用程序域中加载了许多额外的库。

# 以编程方式卸载 AppDomain

需要指出的是，CLR 不允许卸载单个 .NET 程序集。但是，使用 `AppDomain.Unload()` 方法，你可以选择性地从其宿主进程中卸载给定的应用程序域。当你这样做时，应用程序域将依次卸载每个程序集。

回顾一下，`AppDomain` 类型定义了 `DomainUnload` 事件，当自定义应用程序域从包含它的进程中卸载时会触发该事件。另一个值得关注的事件是 `ProcessExit` 事件，当默认应用程序域从进程中卸载时会触发该事件（这显然意味着进程本身的终止）。

如果你想以编程方式从宿主进程中卸载 `newAD`，并在关联的应用程序域被销毁时得到通知，你可以用以下附加逻辑更新 `MakeNewAppDomain()`：

```csharp
private static void MakeNewAppDomain()
{
  // 在当前进程中创建一个新的 AppDomain。
  AppDomain newAD = AppDomain.CreateDomain("SecondAppDomain");
  newAD.DomainUnload += (o, s) =>
  {
    Console.WriteLine("第二个 AppDomain 已被卸载！");
  };

  try
  {
    // 现在将 CarLibrary.dll 加载到这个新域中。
    newAD.Load("CarLibrary");
  }
  catch (FileNotFoundException ex)
  {
    Console.WriteLine(ex.Message);
  }

  // 列出所有程序集。
  ListAllAssembliesInAppDomain(newAD);

  // 现在销毁这个 AppDomain。
  AppDomain.Unload(newAD);
}
```


若要在默认应用程序域被卸载时收到通知，请修改你的 `Main()` 方法，使其处理默认应用程序域的 `ProcessEvent` 事件，示例如下：

```
static void Main(string[] args)
{
  Console.WriteLine("***** 自定义 AppDomain 的乐趣 *****\n");

  // 显示默认 AppDomain 中所有已加载的程序集。
  AppDomain defaultAD = AppDomain.CurrentDomain;
  defaultAD.ProcessExit += (o, s) =>
  {
    Console.WriteLine("默认应用程序域已卸载！");
  };

  ListAllAssembliesInAppDomain(defaultAD);

  MakeNewAppDomain();
  Console.ReadLine();
}
```

至此，我们对 .NET 应用程序域的探讨就告一段落了。为了结束本章，让我们来看另一个层次的分区，它用于将对象分组到上下文边界中。

![Image](img/image01664.jpeg) **源代码** `CustomAppDomains` 项目包含在 `Chapter 17` 子目录中。

# 理解对象上下文边界

正如你刚才所见，`AppDomain` 是进程内的逻辑分区，用于托管 .NET 程序集。与此相关的是，一个给定的应用程序域可以进一步细分为多个上下文边界。简而言之，.NET 上下文为单个 `AppDomain` 提供了一种为给定对象建立“特定家园”的方式。

![Image](img/image01664.jpeg) **注意** 友情提示：虽然理解进程和应用程序域非常重要，但大多数 .NET 应用程序永远不会要求你处理对象上下文。我包含这些概述材料只是为了描绘一幅更完整的图景。

通过使用上下文，CLR 能够通过拦截进出给定上下文的方法调用，确保具有特殊运行时需求的对象以适当且一致的方式得到处理。这个拦截层允许 CLR 调整当前方法调用，以符合给定对象的上下文设置。例如，如果你定义了一个需要自动线程安全性的 C# 类类型（使用 `[Synchronization]` 属性），CLR 将在分配期间创建一个“同步上下文”。

正如进程定义了一个默认的 `AppDomain`，每个应用程序域都有一个默认上下文。这个默认上下文（有时称为*上下文 0*，因为它总是应用程序域中创建的第一个上下文）用于将没有特定或独特上下文需求的 .NET 对象分组在一起。正如你所料，绝大多数 .NET 对象都被加载到上下文 0 中。如果 CLR 确定一个新创建的对象有特殊需求，则会在宿主应用程序域内创建一个新的上下文边界。图 17-3 说明了进程/`AppDomain`/上下文的关系。

![9781484213339_Fig17-03.jpg](img/image01780.jpeg)

图 17-3. 进程、应用程序域和上下文边界

# 上下文灵活类型与上下文绑定类型

不需要任何特殊上下文处理的 .NET 对象被称为*上下文灵活对象*。这些对象可以从宿主 `AppDomain` 内的任何位置访问，而不会干扰对象的运行时需求。构建上下文灵活对象很容易，因为你只需什么都不做（具体来说，就是不给类型添加任何上下文属性，也不从 `System.ContextBoundObject` 基类派生）。示例如下：

```
// 上下文灵活对象被加载到上下文 0 中。
class SportsCar{}
```

另一方面，确实需要上下文分配的对象被称为*上下文绑定对象*，并且它们*必须*从 `System.ContextBoundObject` 基类派生。这个基类强化了一个事实，即所讨论的对象只能在其被创建的上下文中正常运行。考虑到 .NET 上下文的作用，可以想见，如果一个上下文绑定对象以某种方式最终进入一个不兼容的上下文，那么在最不合时宜的时候必定会发生糟糕的事情。

除了从 `System.ContextBoundObject` 派生之外，上下文敏感类型还会被一种特殊的 .NET 属性类别（毫不奇怪地）称为*上下文属性*所修饰。所有上下文属性都派生自 `ContextAttribute` 基类。让我们看一个例子。

# 定义上下文绑定对象

假设你想定义一个本质上自动线程安全的类（`SportsCarTS`），即使你没有在成员实现中硬编码线程同步逻辑。为此，从 `ContextBoundObject` 派生并应用 `[Synchronization]` 属性，如下所示：

```
using System.Runtime.Remoting.Contexts;

// 此上下文绑定类型只会被加载到
// 同步（因此是线程安全的）上下文中。
[Synchronization]
class SportsCarTS : ContextBoundObject
{}
```

使用 `[Synchronization]` 属性标记的类型会被加载到线程安全的上下文中。考虑到 `SportsCarTS` 类类型的特殊上下文需求，想象一下，如果一个已分配的对象从同步上下文移动到非同步上下文会发生什么问题。该对象突然不再线程安全，因此成为大规模数据损坏的候选对象，因为大量线程正试图与（现在线程不稳定的）引用对象进行交互。为了确保 CLR 不会将 `SportsCarTS` 对象移出同步上下文，只需从 `ContextBoundObject` 派生即可。

# 检查对象的上下文

尽管你编写的应用程序中很少有需要以编程方式与上下文交互的，但这里有一个说明性的例子。创建一个名为 `ObjectContextApp` 的新控制台应用程序项目。该应用程序定义了一个上下文灵活类（`SportsCar`）和一个上下文绑定类型（`SportsCarTS`），如下所示：

```
using System;
using System.Runtime.Remoting.Contexts; // 用于 Context 类型。
using System.Threading;  // 用于 Thread 类型。

// SportsCar 没有特殊的上下文
// 需求，将被加载到
// AppDomain 的默认上下文中。
class SportsCar
{
  public SportsCar()
  {
    // 获取上下文信息并打印上下文 ID。
    Context ctx = Thread.CurrentContext;
    Console.WriteLine("{0} 对象位于上下文 {1} 中",
      this.ToString(), ctx.ContextID);
    foreach(IContextProperty itfCtxProp in ctx.ContextProperties)
      Console.WriteLine("-> 上下文属性: {0}", itfCtxProp.Name);
  }
}

// SportsCarTS 要求被加载到
// 同步上下文中。
[Synchronization]
class SportsCarTS : ContextBoundObject
{
  public SportsCarTS()
  {
    // 获取上下文信息并打印上下文 ID。
    Context ctx = Thread.CurrentContext;
    Console.WriteLine("{0} 对象位于上下文 {1} 中",
      this.ToString(), ctx.ContextID);
    foreach(IContextProperty itfCtxProp in ctx.ContextProperties)
      Console.WriteLine("-> 上下文属性: {0}", itfCtxProp.Name);
  }
}
```

请注意，每个构造函数都通过静态的 `Thread.CurrentContext` 属性从当前执行线程获取一个 `Context` 对象。使用 `Context` 对象，你可以打印关于上下文边界的统计信息，例如其分配的 ID，以及通过 `Context.ContextProperties` 获取的一组描述符。此属性返回一个实现 `IContextProperty` 接口的对象数组，该接口通过 `Name` 属性公开每个描述符。现在，更新 `Main()` 以分配每个类类型的一个实例，如下所示：

```
static void Main(string[] args)
{
  Console.WriteLine("***** 对象上下文的乐趣 *****\n");

  // 对象在创建时将显示上下文信息。
  SportsCar sport = new SportsCar();
  Console.WriteLine();

  SportsCar sport2 = new SportsCar();
  Console.WriteLine();

  SportsCarTS synchroSport = new SportsCarTS();
  Console.ReadLine();
}
```



随着对象被实例化，类构造函数会输出各种与上下文相关的信息（“租约生命周期服务属性”打印输出是 .NET 远程处理层的一个底层方面，可以忽略）。

```
***** Fun with Object Context *****

ObjectContextApp.SportsCar object in context 0
-> Ctx Prop: LeaseLifeTimeServiceProperty

ObjectContextApp.SportsCar object in context 0
-> Ctx Prop: LeaseLifeTimeServiceProperty

ObjectContextApp.SportsCarTS object in context 1
-> Ctx Prop: LeaseLifeTimeServiceProperty
-> Ctx Prop: Synchronization
```

鉴于 `SportsCar` 类没有使用上下文特性进行限定，CLR 将 `sport` 和 `sport2` 分配到了上下文 0（即默认上下文）。然而，`SportsCarTS` 对象被加载到了一个独特的上下文边界中（其上下文 ID 被分配为 1），因为这种上下文绑定类型使用了 `[Synchronization]` 特性进行修饰。

![Image](img/image01664.jpeg) **源代码** `ObjectContextApp` 项目包含在 `Chapter 17` 子目录中。

## 总结进程、应用程序域和上下文

至此，你应该对 .NET 程序集如何由 CLR 托管有了更清晰的认识。以下是关键点：

- 一个 .NET 进程托管一个到多个应用程序域。每个 AppDomain 能够托管任意数量的相关 .NET 程序集。AppDomain 可以由 CLR（或通过 `System.AppDomain` 类型以编程方式）独立加载和卸载。
- 一个给定的 AppDomain 由一个到多个上下文组成。通过使用上下文，CLR 能够将“特殊需求”对象放入一个逻辑容器中，以确保其运行时需求得到满足。

如果前面的内容对你来说似乎有点过于底层，别担心。在大多数情况下，CLR 会自动为你处理进程、应用程序域和上下文的细节。不过，好消息是，这些信息为理解 .NET 平台下的多线程编程奠定了坚实的基础。

## 总结

本章的重点是详细考察 .NET 可执行映像如何由 .NET 平台托管。正如你所见，长期以来 Windows 进程的概念在底层已经发生了改变，以适应 CLR 的需求。单个进程（可以通过 `System.Diagnostics.Process` 类型以编程方式操作）现在由一个或多个应用程序域组成，这些应用程序域代表了进程内隔离且独立的边界。

正如你所见，单个进程可以托管多个应用程序域，每个应用程序域都能够托管和执行任意数量的相关程序集。此外，单个应用程序域可以包含任意数量的上下文边界。通过使用这种额外的类型隔离层级，CLR 可以确保特殊需求对象得到正确处理。

# 第 18 章

![image](img/image01666.jpeg)

# 理解 CIL 和动态程序集的作用

当你在构建一个完整的 .NET 应用程序时，你很可能会使用 C#（或类似的托管语言，如 Visual Basic），因为它具有固有的生产力和易用性。然而，正如你在第一章中学到的，托管编译器的作用是将 `*.cs` 代码文件转换为 CIL 代码、类型元数据和程序集清单。事实证明，CIL 是一种成熟的 .NET 编程语言，拥有自己的语法、语义和编译器（`ilasm.exe`）。

在本章中，你将了解 .NET 的母语。你将理解 CIL *指令*、CIL *特性*和 CIL *操作码*之间的区别。然后，你将学习 .NET 程序集的往返工程以及各种 CIL 编程工具的作用。本章的其余部分将引导你了解使用 CIL 语法定义命名空间、类型和成员的基础知识。本章最后将考察 `System.Reflection.Emit` 命名空间的作用，并探讨如何在运行时动态构建程序集（包含 CIL 指令）。

当然，很少有程序员需要每天处理原始的 CIL 代码。因此，我将从探讨几个理由开始本章，说明为什么了解这种底层 .NET 语言的语法和语义可能值得你花时间。

# 学习 CIL 语法的动机

CIL 是 .NET 平台真正的母语。当你使用你选择的托管语言（C#、VB、F# 等）构建 .NET 程序集时，相应的编译器会将你的源代码翻译成 CIL 代码。像任何编程语言一样，CIL 提供了许多结构性和实现性的标记。鉴于 CIL 只是另一种 .NET 编程语言，那么可以直接使用 CIL 和 .NET Framework SDK 附带的 CIL 编译器（`ilasm.exe`）来构建你的 .NET 程序集，这应该不足为奇。

虽然确实很少有（如果有的话！）程序员会选择直接用 CIL 构建整个 .NET 应用程序，但 CIL 仍然是一个极其有趣的智力追求。简而言之，你对 CIL 的语法理解得越深，你就越能进入高级 .NET 开发的领域。通过一些具体的例子，理解 CIL 的人能够做到以下几点：

- 反汇编现有的 .NET 程序集，编辑 CIL 代码，然后将更新后的代码库重新编译成修改后的 .NET 二进制文件。例如，在某些场景下，你可能需要修改 CIL 以与某些高级 COM 功能进行互操作。
- 使用 `System.Reflection.Emit` 命名空间构建动态程序集。此 API 允许你生成一个内存中的 .NET 程序集，并且可以选择将其持久化到磁盘。对于需要即时生成程序集的工具开发者来说，这是一种有用的技术。
- 理解 CTS 中那些不被高级托管语言支持，但确实存在于 CIL 层面的方面。可以肯定的是，CIL 是唯一允许你访问 CTS 所有方面的 .NET 语言。例如，使用原始 CIL，你可以定义全局级别的成员和字段（这在 C# 中是不允许的）。

再次强调，要说得非常清楚，如果你选择*不*关心 CIL 代码的细节，你仍然完全能够掌握 C# 和 .NET 基类库。在许多方面，了解 CIL 类似于 C(++) 程序员理解汇编语言。那些了解底层“粘合剂”来龙去脉的人能够为手头的任务创建相当高级的解决方案，并对底层编程（和运行时）环境有更深入的理解。所以，如果你准备好迎接挑战，让我们开始研究 CIL 的细节吧。

![Image](img/image01664.jpeg) **注意** 请理解，本章并非旨在全面介绍 CIL 的语法和语义。如果你需要对该主题进行全面研究，我建议从 ECMA 国际网站（`www.ecma-international.org`）下载官方的 ECMA 规范（ecma-335.pdf）。

## 检查 CIL 指令、特性和操作码

当你开始研究像 CIL 这样的底层语言时，你肯定会发现一些熟悉概念的新名称（而且通常听起来令人生畏）。例如，在本文的这个阶段，如果向你展示以下一组项目



```csharp
{new, public, this, base, get, set, explicit, unsafe, enum, operator, partial}
```

你很可能认为它们是 C# 语言的关键字（这没错）。然而，如果你更仔细地观察这个集合中的成员，你可能会发现，虽然每个条目确实是 C# 关键字，但它们的语义却截然不同。例如，`enum` 关键字定义了一个派生自 `System.Enum` 的类型，而 `this` 和 `base` 关键字则分别允许你引用当前对象或对象的父类。`unsafe` 关键字用于建立一段无法被 CLR 直接监控的代码块，而 `operator` 关键字则允许你构建一个隐藏的（特殊命名的）方法，当应用特定的 C# 运算符（例如加号）时，该方法会被调用。

与 C# 这样的高级语言形成鲜明对比的是，CIL 本身并不仅仅定义一组通用的关键字。相反，CIL 编译器所理解的标记集根据语义被细分为以下三大类：

*   CIL 指令
*   CIL 特性
*   CIL 操作码

每一类 CIL 标记都使用特定的语法来表达，这些标记组合起来构建一个有效的 .NET 程序集。

# CIL 指令的作用

首先，有一组众所周知的 CIL 标记用于描述 .NET 程序集的整体结构。这些标记被称为*指令*。CIL 指令用于告知 CIL 编译器如何定义将填充程序集的命名空间、类型和成员。

指令在语法上使用单个点 (`.`) 前缀来表示（例如，`.namespace`、`.class`、`.publickeytoken`、`.method`、`.assembly` 等）。因此，如果你的 `*.il` 文件（包含 CIL 代码的文件的常规扩展名）包含一个 `.namespace` 指令和三个 `.class` 指令，CIL 编译器将生成一个程序集，该程序集定义一个包含三个 .NET 类类型的 .NET 命名空间。

# CIL 特性的作用

在许多情况下，CIL 指令本身不足以完全表达给定 .NET 类型或类型成员的定义。鉴于此，许多 CIL 指令可以通过各种 CIL *特性* 进一步限定，以说明应如何处理该指令。例如，`.class` 指令可以用 `public` 特性（用于建立类型可见性）、`extends` 特性（用于显式指定类型的基类）和 `implements` 特性（用于列出该类型支持的接口集）来修饰。

![Image](img/image01664.jpeg) **注意** 不要将 .NET 特性（参见第 15 章）与 CIL 特性混淆，这是两个截然不同的概念。

# CIL 操作码的作用

一旦使用各种指令和相关特性以 CIL 定义了 .NET 程序集、命名空间和类型集，最后剩下的任务就是提供类型的实现逻辑。这是*操作码*的工作。遵循其他低级语言的传统，许多 CIL 操作码往往晦涩难懂，我们普通人完全无法发音。例如，如果你需要将一个 `string` 变量加载到内存中，你不会使用一个友好的名为 `LoadString` 的操作码，而是使用 `ldstr`。

公平地说，一些 CIL 操作码确实与它们的 C# 对应物非常自然地对应（例如，`box`、`unbox`、`throw` 和 `sizeof`）。正如你将看到的，CIL 的操作码总是在成员实现的范围内使用，并且与 CIL 指令不同，它们从不以点前缀编写。

# CIL 操作码与 CIL 助记符的区别

如上所述，诸如 `ldstr` 之类的操作码用于实现给定类型的成员。然而，实际上，像 `ldstr` 这样的标记是实际*二进制 CIL 操作码*的 *CIL 助记符*。为了澄清这种区别，假设你在 C# 中编写了以下方法：

```csharp
static int Add(int x, int y)
{
  return x + y;
}
```

两个数相加的操作由 CIL 操作码 `0X58` 表示。类似地，两个数相减的操作使用操作码 `0X59` 表示，而在托管堆上分配新对象的操作则使用 `0X73` 操作码完成。鉴于这一事实，需要理解的是，由 JIT 编译器处理的“CIL 代码”实际上只不过是一堆二进制数据。

值得庆幸的是，对于 CIL 的每个二进制操作码，都有一个对应的助记符。例如，可以使用 `add` 助记符代替 `0X58`，使用 `sub` 代替 `0X59`，使用 `newobj` 代替 `0X73`。鉴于这种操作码/助记符的区别，需要认识到，像 `ildasm.exe` 这样的 CIL 反编译器会将程序集的二进制操作码转换为其对应的 CIL 助记符。例如，以下是 `ildasm.exe` 为之前的 C# `Add()` 方法呈现的 CIL（你的确切输出可能因 .NET 版本而异）：

```
.method private hidebysig static int32 Add(int32 x,
  int32 y) cil managed
{
  // Code size 9 (0x9)
  .maxstack 2
  .locals init ([0] int32 CS$1$0000)
  IL_0000: nop
  IL_0001: ldarg.0
  IL_0002: ldarg.1
  IL_0003: add
  IL_0004: stloc.0
  IL_0005: br.s IL_0007
  IL_0007: ldloc.0
  IL_0008: ret
}
```

除非你在构建一些极其底层的 .NET 软件（例如自定义托管编译器），否则你永远不需要关心 CIL 的字面数值二进制操作码。出于所有实际目的，当 .NET 程序员谈论“CIL 操作码”时，他们指的是友好的字符串标记助记符集（正如我在本文中以及本章剩余部分所做的那样），而不是底层的数值。

### 压栈与弹栈：CIL 的基于栈的特性

高级 .NET 语言（例如 C#）试图尽可能隐藏底层的 CIL 细节。.NET 开发中一个特别隐蔽的方面是 CIL 是一种基于栈的编程语言。回想一下对集合命名空间的考察（参见第 9 章），`Stack<T>` 类可用于将值压入栈，以及将栈顶值弹出以供使用。当然，CIL 开发者不会使用 `Stack<T>` 类型的对象来加载和卸载待求值的值；然而，相同的压栈和弹栈思维模式仍然适用。

从形式上讲，用于保存一组待求值的值的实体被称为*虚拟执行栈*。正如你将看到的，CIL 提供了许多用于将值压入栈的操作码；这个过程称为*加载*。同样，CIL 还定义了许多额外的操作码，这些操作码通过称为*存储*的过程将栈顶值传输到内存中（例如，传输到局部变量）。

在 CIL 的世界中，不可能直接访问数据点，包括局部定义的变量、传入的方法参数或类型的字段数据。相反，你需要显式地将该项加载到栈上，然后才能将其弹出以供后续使用（请记住这一点，因为它将有助于解释为什么给定的 CIL 代码块看起来可能有点冗余）。

![Image](img/image01664.jpeg) **注意** 回想一下，CIL 不是直接执行的，而是按需编译的。在 CIL 代码的编译过程中，许多这些实现冗余会被优化掉。此外，如果你为当前项目启用了代码优化选项（使用 Visual Studio 项目属性窗口的“生成”选项卡），编译器也会移除各种 CIL 冗余。

为了理解 CIL 如何利用基于栈的处理模型，考虑一个简单的 C# 方法 `PrintMessage()`，它不接受任何参数并返回 `void`。在此方法的实现中，你只需将一个局部字符串变量的值打印到标准输出流，如下所示：

```csharp
public void PrintMessage()
{
  string myMessage = "Hello.";
  Console.WriteLine(myMessage);
}
```



如果你要研究 C# 编译器如何将此方法翻译为 CIL，首先会发现 `PrintMessage()` 方法使用 `.locals` 指令为局部变量定义了一个存储槽。随后，通过 `ldstr`（加载字符串）和 `stloc.0` 操作码（可理解为“将当前值存储到存储槽 0 的局部变量中”），将局部字符串加载并存储到该局部变量中。

接着，使用 `ldloc.0`（“加载索引 0 处的局部参数”）操作码将该值（同样位于索引 0）加载到内存中，供 `System.Console.WriteLine()` 方法调用（使用 `call` 操作码指定）使用。最后，函数通过 `ret` 操作码返回。以下是 `PrintMessage()` 方法的（带注释的）CIL 代码（为简洁起见，我已从列表中移除 `nop` 操作码）：

```
.method public hidebysig instance void PrintMessage() cil managed
{
  .maxstack 1
  // 定义一个局部字符串变量（位于索引 0）。
  .locals init ([0] string myMessage)

// 将值为 "Hello." 的字符串加载到堆栈上。
  ldstr " Hello."

// 将堆栈上的字符串值存储到局部变量中。
  stloc.0

// 加载索引 0 处的值。
  ldloc.0

// 使用当前值调用方法。
  call void [mscorlib]System.Console::WriteLine(string)
  ret
}
```

![Image](img/image01664.jpeg) **注意**  如你所见，CIL 支持使用双斜杠语法（以及 `/*...*/` 语法）编写代码注释。与 C# 一样，CIL 编译器会完全忽略代码注释。

现在你已经掌握了 CIL 指令、属性和操作码的基础知识，让我们从往返工程这一主题开始，看看 CIL 编程的实际应用。

# 理解往返工程

你已经知道如何使用 `ildasm.exe` 查看 C# 编译器生成的 CIL 代码（参见第 1 章）。然而，你可能不知道的是，`ildasm.exe` 允许你将加载到 `ildasm.exe` 中的程序集所包含的 CIL 转储到外部文件。一旦你获得了 CIL 代码，就可以自由地使用 CIL 编译器 `ilasm.exe` 编辑并重新编译代码库。

正式来说，这种技术被称为*往返工程*，在特定情况下非常有用，例如：

*   你需要修改一个已没有源代码的程序集。
*   你正在使用一个不太完美的 .NET 语言编译器，它生成了低效（或完全错误）的 CIL 代码，并且你想修改代码库。
*   你正在构建一个 COM 互操作库，并希望处理在转换过程中丢失的一些 COM IDL 属性（例如 COM `[helpstring]` 属性）。

为了演示往返过程，首先使用简单的文本编辑器（如记事本）创建一个新的 C# 代码文件（`HelloProgram.cs`），并定义以下类类型（如果你愿意，也可以使用 Visual Studio 创建一个新的控制台应用程序项目。但请务必删除 `AssemblyInfo.cs` 文件，以减少生成的 CIL 代码量）。

```
// 一个简单的 C# 控制台应用程序。
using System;

// 注意，我们没有将类包装在命名空间中，
// 以简化生成的 CIL 代码。
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("Hello CIL code!");
    Console.ReadLine();
  }
}
```

将文件保存到方便的位置（例如 `C:\RoundTrip`），并使用 `csc.exe` 编译程序，如下所示：

```
csc HelloProgram.cs
```

现在，用 `ildasm.exe` 打开 `HelloProgram.exe`，并使用文件 ![image](img/image01665.jpeg) 转储菜单选项，将原始 CIL 代码保存到与编译后的程序集相同的文件夹中的新 `*.il` 文件（`HelloProgram.il`）中（结果对话框中的所有默认值保持不变即可）。

![Image](img/image01664.jpeg) **注意**  当将程序集内容转储到文件时，`ildasm.exe` 还会生成一个 `*.res` 文件。在本章中，这些资源文件可以忽略（并删除），因为你不会用到它们。该文件包含一些底层的 CLR 安全信息（以及其他内容）。

现在，你可以使用你喜欢的文本编辑器查看 `HelloProgram.il`。以下是（经过轻微重新格式化和注释的）结果：

```
// 引用的程序集。
.assembly extern mscorlib
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
  .ver 4:0:0:0
}

// 我们的程序集。
.assembly HelloProgram
{
  /**** 为清晰起见，已移除 TargetFrameworkAttribute 数据！****/

.hash algorithm 0x00008004
  .ver 0:0:0:0
}
.module HelloProgram.exe
.imagebase 0x00400000
.file alignment 0x00000200
.stackreserve 0x00100000
.subsystem 0x0003
.corflags 0x00000003

// Program 类的定义。
.class private auto ansi beforefieldinit Program
  extends [mscorlib]System.Object
{
  .method private hidebysig static void Main(string[] args) cil managed
  {
    // 将此方法标记为可执行文件的
    // 入口点。
    .entrypoint
    .maxstack 8
    IL_0000: nop
    IL_0001: ldstr "Hello CIL code!"
    IL_0006: call void [mscorlib]System.Console::WriteLine(string)
    IL_000b: nop
    IL_000c: call string [mscorlib]System.Console::ReadLine()
    IL_0011: pop
    IL_0012: ret
  }

// 默认构造函数。
  .method public hidebysig specialname rtspecialname
    instance void .ctor() cil managed
 {
    .maxstack 8
    IL_0000: ldarg.0
    IL_0001: call instance void [mscorlib]System.Object::.ctor()
    IL_0006: ret
  }
}
```

首先，请注意 `*.il` 文件以声明当前程序集所编译时引用的每个外部程序集开头。在这里，你可以看到为始终存在的 `mscorlib.dll` 设置了一个 `.assembly extern` 标记。当然，如果你的类库使用了其他引用程序集中的类型，你会找到额外的 `.assembly extern` 指令。

接下来，你会找到 `HelloProgram.exe` 程序集的正式定义，它被分配了默认版本 `0.0.0.0`（因为你没有使用 `[AssemblyVersion]` 属性指定值）。该程序集还通过各种 CIL 指令（例如 `.module`、`.imagebase` 等）进行了进一步描述。

在记录了外部引用的程序集并定义了当前程序集之后，你会找到 `Program` 类型的定义。请注意，`.class` 指令具有各种属性（其中许多实际上是可选的），例如这里显示的 `extends`，它标记了该类型的基类：

```
.class private auto ansi beforefieldinit Program
  extends [mscorlib]System.Object
{ ... }
```

CIL 代码的主体部分代表了类的默认构造函数和 `Main()` 方法的实现，这两者都（部分地）使用 `.method` 指令定义。一旦使用正确的指令和属性定义了成员，它们就会使用各种操作码来实现。

关键是要理解，在 CIL 中与 .NET 类型（例如 `System.Console`）交互时，你*始终*需要使用该类型的完全限定名称。此外，该类型的完全限定名称*必须始终*以定义该程序集的友好名称（放在方括号内）作为前缀。请考虑以下 `Main()` 的 CIL 实现：

```
.method private hidebysig static void Main(string[] args) cil managed
{
  .entrypoint
  .maxstack 8
  IL_0000: nop
  IL_0001: ldstr "Hello CIL code!"
  IL_0006: call void [mscorlib]System.Console::WriteLine(string)
  IL_000b: nop
  IL_000c: call string [mscorlib]System.Console::ReadLine()
  IL_0011: pop
  IL_0012: ret
}
```



# CIL 代码深入解析

## 默认构造函数的 CIL 实现

默认构造函数的 CIL 代码实现使用了另一种“加载中心”指令（`ldarg.0`）。在这种情况下，加载到栈上的值不是由你指定的自定义变量，而是当前对象引用（稍后会详细介绍）。此外，请注意默认构造函数显式调用了基类构造函数，如下所示（在本例中，它是你的老朋友`System.Object`）：

```
.method public hidebysig specialname rtspecialname
  instance void .ctor() cil managed
{
  .maxstack 8
  IL_0000: ldarg.0
  IL_0001: call instance void [mscorlib]System.Object::.ctor()
  IL_0006: ret
}
```

# CIL 代码标签的作用

你一定注意到，每一行实现代码都以`IL_XXX:`形式的标记作为前缀（例如`IL_0000:`、`IL_0001:`等）。这些标记被称为*代码标签*，你可以任意命名（只要在同一成员作用域内不重复即可）。当你使用`ildasm.exe`将程序集转储到文件时，它会自动生成遵循`IL_XXX:`命名约定的代码标签。不过，你可以将它们改为更具描述性的标记。示例如下：

```
.method private hidebysig static void Main(string[] args) cil managed
{
  .entrypoint
  .maxstack 8
  Nothing_1: nop
  Load_String: ldstr "Hello CIL code!"
  PrintToConsole: call void [mscorlib]System.Console::WriteLine(string)
  Nothing_2: nop
  WaitFor_KeyPress: call string [mscorlib]System.Console::ReadLine()
  RemoveValueFromStack: pop
  Leave_Function: ret
}
```

事实上，大多数代码标签完全是可选的。只有在编写使用各种分支或循环结构的 CIL 代码时，代码标签才是真正必需的，因为你可以通过这些代码标签指定逻辑流向的位置。对于当前示例，你可以完全删除这些自动生成的标签，而不会产生任何不良影响，如下所示：

```
.method private hidebysig static void Main(string[] args) cil managed
{
  .entrypoint
  .maxstack 8
  nop
  ldstr "Hello CIL code!"
  call void [mscorlib]System.Console::WriteLine(string)
  nop
  call string [mscorlib]System.Console::ReadLine()
  pop
  ret
}
```

## 与 CIL 交互：修改 *.il 文件

既然你已经对基本 CIL 文件的组成有了更好的理解，让我们完成这个往返实验。这里的目标是按如下方式更新现有`*.il`文件中的 CIL：

1. 添加对`System.Windows.Forms.dll`程序集的引用。
2. 在`Main()`中加载一个本地字符串。
3. 使用本地字符串变量作为参数调用`System.Windows.Forms.MessageBox.Show()`方法。

第一步是添加一个新的`.assembly`指令（使用`extern`属性限定），指定你的程序集需要`System.Windows.Forms.dll`程序集。为此，在`mscorlib`的外部引用之后，用以下逻辑更新`*.il`文件：

```
.assembly extern System.Windows.Forms
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89)
  .ver 4:0:0:0
}
```

请注意，分配给`.ver`指令的值可能因开发机器上安装的 .NET 平台版本而异。这里使用的是`System.Windows.Forms.dll`版本 4.0.0.0，其公钥令牌为`B77A5C561934E089`。如果你打开 GAC（参见第 14 章）并找到你的`System.Windows.Forms.dll`程序集版本，可以直接复制正确的版本和公钥令牌值。

接下来，你需要修改`Main()`方法的当前实现。在`*.il`文件中找到此方法，并删除当前的实现代码（`.maxstack`和`.entrypoint`指令应保持不变），如下所示：

```
.method private hidebysig static void Main(string[] args) cil managed
{
  .entrypoint
  .maxstack 8
  // ToDo: Write new CIL code!
}
```

同样，这里的目标是将一个新的`string`推送到栈上，并调用`MessageBox.Show()`方法（而不是`Console.WriteLine()`方法）。回想一下，当指定外部类型的名称时，必须使用该类型的完全限定名称（结合程序集的友好名称）。另外请注意，在 CIL 中，每个方法调用都记录了完全限定的返回类型。记住这些要点，按如下方式更新`Main()`方法：

```
.method private hidebysig static void Main(string[] args) cil managed
{
  .entrypoint
  .maxstack 8

ldstr "CIL is way cool"
  call valuetype [System.Windows.Forms]
    System.Windows.Forms.DialogResult
    [System.Windows.Forms]
  System.Windows.Forms.MessageBox::Show(string)
  pop
  ret
}
```

实际上，你刚刚将 CIL 代码更新为对应以下 C# 类定义：

```
class Program
{
  static void Main(string[] args)
  {
    System.Windows.Forms.MessageBox.Show("CIL is way cool");
  }
}
```

## 使用 ilasm.exe 编译 CIL 代码

假设你已经保存了修改后的`*.il`文件，可以使用`ilasm.exe`（CIL 编译器）实用程序编译一个新的 .NET 程序集。虽然 CIL 编译器有许多命令行选项（所有选项都可以通过指定`-?`选项查看），但表 18-1 显示了核心的感兴趣标志。

表 18-1. 常用 ilasm.exe 命令行标志

| 标志 | 含义 |
| --- | --- |
| `/debug` | 包含调试信息（例如局部变量和参数名称，以及行号）。 |
| `/dll` | 生成`*.dll`文件作为输出。 |
| `/exe` | 生成`*.exe`文件作为输出。这是默认设置，可以省略。 |
| `/key` | 使用给定的`*.snk`文件以强名称编译程序集。 |
| `/output` | 指定输出文件名和扩展名。如果不使用`/output`标志，生成的文件名（不含文件扩展名）与第一个源文件的名称相同。 |

要将更新后的`HelloProgram.il`文件编译为新的 .NET `*.exe`，可以在开发人员命令提示符中发出以下命令：

```
ilasm /exe HelloProgram.il /output=NewAssembly.exe
```

假设一切顺利，你将看到如下所示的报告：

```
Microsoft (R) .NET Framework IL Assembler. Version 4.0.30319.33440
Copyright (c) Microsoft Corporation. All rights reserved.
Assembling ’HelloProgram.il’ to EXE --> ’NewAssembly.exe’
Source file is UTF-8

Assembled method Program::Main
Assembled method Program::.ctor
Creating PE file

Emitting classes:
Class 1: Program

Emitting fields and methods:
Global
Class 1 Methods: 2;

Emitting events and properties:
Global
Class 1
Writing PE file
Operation completed successfully
```

此时，你可以运行新应用程序。果然，控制台窗口不再显示消息，而是会看到一个显示你消息的消息框。虽然这个简单示例的输出并不惊人，但它确实说明了在 CIL 往返编程中的一个实际用途。

## peverify.exe 的作用

当使用 CIL 代码构建或修改程序集时，始终建议使用`peverify.exe`命令行工具验证编译后的二进制映像是否为格式良好的 .NET 映像，如下所示：

```
peverify NewAssembly.exe
```

此工具将检查指定程序集中的所有操作码，以确保它们是有效的 CIL 代码。例如，在 CIL 代码中，退出函数前评估栈必须始终为空。如果你忘记弹出任何剩余的值，`ilasm.exe`编译器仍然会生成编译后的程序集（因为编译器只关心*语法*）。而`peverify.exe`则关心*语义*。如果你确实忘记在退出给定函数前清空栈，`peverify.exe`会在你尝试运行代码库之前通知你。



![Image](img/image01664.jpeg) **源代码** `RoundTrip` 示例位于 `Chapter 18` 子目录中。

# 理解 CIL 指令与特性

现在你已经了解了如何使用 `ildasm.exe` 和 `ilasm.exe` 进行往返操作，接下来可以着手研究 CIL 本身的语法和语义了。接下来的章节将引导你完成创建包含一组类型的自定义命名空间的过程。不过，为了简单起见，这些类型暂时不包含其成员的实现逻辑。在理解了如何创建空类型之后，你就可以将注意力转向使用 CIL 操作码定义“真正”成员的过程。

# 在 CIL 中指定外部引用的程序集

使用你喜欢的编辑器创建一个名为 `CILTypes.il` 的新文件。CIL 项目需要完成的第一项任务是列出当前程序集所使用的外部程序集集合。在此示例中，你只会用到 `mscorlib.dll` 中的类型。为此，需要使用 `external` 属性来限定 `.assembly` 指令。当引用一个强命名程序集（如 `mscorlib.dll`）时，你还需要指定 `.publickeytoken` 和 `.ver` 指令，如下所示：

```
.assembly extern mscorlib
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
  .ver 4:0:0:0
}
```

![Image](img/image01664.jpeg) **注意** 严格来说，你不需要显式地将 `mscorlib.dll` 作为外部引用来引用，因为 `ilasm.exe` 会自动完成此操作。但是，对于 CIL 项目所需的每个外部 .NET 库，你都需要编写类似的 `.assembly extern` 指令。

# 在 CIL 中定义当前程序集

接下来的任务是使用 `.assembly` 指令定义你希望构建的程序集。在最简单的层面上，可以通过指定二进制文件的友好名称来定义程序集，如下所示：

```
// 我们的程序集。
.assembly CILTypes { }
```

虽然这确实定义了一个新的 .NET 程序集，但你通常会在程序集声明的作用域内放置额外的指令。在此示例中，请更新你的程序集定义，使用 `.ver` 指令包含版本号 1.0.0.0（请注意，每个数字标识符由*冒号*分隔，而不是 C# 风格的句点表示法），如下所示：

```
// 我们的程序集。
.assembly CILTypes
{
  .ver 1:0:0:0
}
```

鉴于 `CILTypes` 程序集是一个单文件程序集（参见第 14 章），你将使用以下单个 `.module` 指令来完成程序集定义，该指令标记了你的 .NET 二进制文件的正式名称 `CILTypes.dll`：

```
.assembly CILTypes
{
  .ver 1:0:0:0
}
// 我们单文件程序集的模块。
.module CILTypes.dll
```

除了 `.assembly` 和 `.module` 之外，还有一些 CIL 指令可以进一步限定你所编写的 .NET 二进制文件的整体结构。表 18-2 列出了一些更常见的程序集级别指令。

表 18-2. 其他以程序集为中心的指令

| 指令 | 含义 |
| --- | --- |
| `.mresources` | 如果你的程序集使用了内部资源（例如位图或字符串表），此指令用于标识包含要嵌入资源的文件名。 |
| `.subsystem` | 此 CIL 指令用于建立程序集希望在其中执行的优选 UI。例如，值 `2` 表示程序集应在 GUI 应用程序中运行，而值 `3` 表示控制台可执行文件。 |

# 在 CIL 中定义命名空间

现在你已经定义了程序集的外观（以及所需的外部引用），你可以使用 `.namespace` 指令创建一个 .NET 命名空间（`MyNamespace`），如下所示：

```
// 我们的程序集有一个命名空间。
.namespace MyNamespace {}
```

与 C# 类似，CIL 命名空间定义可以嵌套在更深层的命名空间中。这里不需要定义根命名空间；但为了便于讨论，假设你想创建以下名为 `MyCompany` 的根命名空间：

```
.namespace MyCompany
{
  .namespace MyNamespace {}
}
```

与 C# 类似，CIL 允许你按如下方式定义嵌套命名空间：

```
// 定义一个嵌套命名空间。
.namespace MyCompany.MyNamespace {}
```

# 在 CIL 中定义类类型

空的命名空间没什么意思，所以让我们来看看使用 CIL 定义类类型的过程。毫不奇怪，`.class` 指令用于定义一个新类。然而，这个简单的指令可以附加许多额外的属性，以进一步限定类型的性质。为了说明这一点，在你的命名空间中添加一个名为 `MyBaseClass` 的公共类。与 C# 一样，如果你没有指定显式的基类，你的类型将自动派生自 `System.Object`。

```
.namespace MyNamespace
{
  // 假定基类为 System.Object。
  .class public MyBaseClass {}
}
```

当你构建一个派生自 `System.Object` 以外的任何类的类类型时，你需要使用 `extends` 属性。每当需要引用在同一程序集中定义的类型时，CIL 要求你使用完全限定名称（但是，如果基类型在同一程序集中，你可以省略程序集的友好名称前缀）。因此，以下尝试扩展 `MyBaseClass` 的操作会导致编译器错误：

```
// 这不会编译通过！
.namespace MyNamespace
{
  .class public MyBaseClass {}

  .class public MyDerivedClass
      extends MyBaseClass {}
}
```

要正确定义 `MyDerivedClass` 的父类，你必须按如下方式指定 `MyBaseClass` 的完整名称：

```
// 这样更好！
.namespace MyNamespace
{
  .class public MyBaseClass {}

  .class public MyDerivedClass
      extends MyNamespace.MyBaseClass {}
}
```

除了 `public` 和 `extends` 属性之外，CIL 类定义还可以使用许多额外的限定符来控制类型的可见性、字段布局等。表 18-3 说明了一些（并非全部）可与 `.class` 指令结合使用的属性。

表 18-3. 与 `.class` 指令结合使用的各种属性

| 属性 | 含义 |
| --- | --- |
| `public`, `private`, `nested assembly`, `nested famandassem`, `nested family`, `nested famorassem`, `nested public`, `nested private` | CIL 定义了各种用于指定给定类型可见性的属性。如你所见，原始 CIL 提供了比 C# 更多的可能性。如果你感兴趣，请参阅 ECMA 335 了解详情。 |
| `abstract`, `sealed` | 这两个属性可以附加到 `.class` 指令上，分别用于定义抽象类或密封类。 |
| `auto`, `sequential`, `explicit` | 这些属性用于指示 CLR 如何在内存中布局字段数据。对于类类型，默认布局标志 (`auto`) 是合适的。如果你需要使用 P/Invoke 调用非托管 C 代码，更改此默认值可能会有所帮助。 |
| `extends`, `implements` | 这些属性允许你定义类型的基类（通过 `extends`）或在类型上实现接口（通过 `implements`）。 |

# 在 CIL 中定义和实现接口

尽管看起来可能很奇怪，但接口类型在 CIL 中也是使用 `.class` 指令定义的。然而，当 `.class` 指令附加了 `interface` 属性时，该类型就被实现为 CTS 接口类型。一旦定义了接口，就可以使用 CIL 的 `implements` 属性将其绑定到类或结构类型，如下所示：

```
.namespace MyNamespace
{
  // 一个接口定义。
  .class public interface IMyInterface {}

  // 一个简单的基类。
  .class public MyBaseClass {}
```

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


// `MyDerivedClass` 现在实现了 `IMyInterface`，并扩展了 `MyBaseClass`。
```
.class public MyDerivedClass
    extends MyNamespace.MyBaseClass
    implements MyNamespace.IMyInterface {}
```

![Image](img/image01664.jpeg) **注意** `extends` 子句必须位于 `implements` 子句之前。同样，`implements` 子句可以包含一个以逗号分隔的接口列表。

正如你在第 9 章中回忆的那样，接口可以作为其他接口类型的基接口，以构建接口层次结构。然而，与你可能想的相反，`extends` 属性不能用于从接口 B 派生接口 A。`extends` 属性仅用于限定类型的基类。当你想要扩展一个接口时，你将再次使用 `implements` 属性。示例如下：

```
// 在 CIL 中扩展接口。
.class public interface IMyInterface {}

.class public interface IMyOtherInterface
    implements MyNamespace.IMyInterface {}
```

# 在 CIL 中定义结构

如果类型扩展了 `System.ValueType`，则可以使用 `.class` 指令来定义 CTS 结构。同样，`.class` 指令必须使用 `sealed` 属性进行限定（因为结构永远不能作为其他值类型的基结构）。如果你尝试其他操作，`ilasm.exe` 将发出编译器错误。

```
// 结构定义始终是密封的。
.class public sealed MyStruct
    extends [mscorlib]System.ValueType{}
```

请注意，CIL 提供了一种简写符号来定义结构类型。如果你使用 `value` 属性，新类型将自动从 `[mscorlib]System.ValueType` 派生。因此，你可以如下定义 `MyStruct`：

```
// 声明结构的简写符号。
.class public sealed value MyStruct{}
```

# 在 CIL 中定义枚举

.NET 枚举（如你所回忆的）派生自 `System.Enum`，而 `System.Enum` 是一个 `System.ValueType`（因此也必须是密封的）。当你想用 CIL 定义枚举时，只需扩展 `[mscorlib]System.Enum`，如下所示：

```
// 一个枚举。
.class public sealed MyEnum
    extends [mscorlib]System.Enum{}
```

与结构定义类似，枚举可以使用 `enum` 属性的简写符号来定义。示例如下：

```
// 枚举简写。
.class public sealed enum MyEnum{}
```

稍后你将看到如何指定枚举的名称-值对。

![Image](img/image01664.jpeg) **注意** 另一种基本的 .NET 类型，委托，也有特定的 CIL 表示。详情请参见第 10 章。

# 在 CIL 中定义泛型

泛型类型在 CIL 语法中也有特定的表示。回顾第 9 章，一个给定的泛型类型或泛型成员可能有一个或多个类型参数。例如，`List<T>` 类型有一个类型参数，而 `Dictionary<TKey, TValue>` 有两个。在 CIL 中，类型参数的数量使用一个后倾的单引号（`` ` ``）后跟一个表示类型参数数量的数值来指定。与 C# 一样，类型参数的实际值被括在尖括号内。

![Image](img/image01664.jpeg) **注意** 在大多数键盘上，你可以在 Tab 键上方（以及 1 键左侧）的键上找到 `` ` `` 字符。

例如，假设你想创建一个 `List<T>` 变量，其中 `T` 的类型是 `System.Int32`。在 C# 中，你会输入以下内容：

```
void SomeMethod()
{
    List<int> myInts = new List<int>();
}
```

在 CIL 中，你会编写以下内容（它可以出现在任何 CIL 方法作用域内）：

```
// 在 C# 中：List<int> myInts = new List<int>();
newobj instance void class [mscorlib]
    System.Collections.Generic.List`1<int32>::.ctor()
```

请注意，这个泛型类被定义为 ``List`1<int32>``，因为 `List<T>` 有一个类型参数。但是，如果你需要定义一个 `Dictionary<string, int>` 类型，你可以这样做：

```
// 在 C# 中：Dictionary<string, int> d = new Dictionary<string, int>();
newobj instance void class [mscorlib]
    System.Collections.Generic.Dictionary`2<string,int32>::.ctor()
```

再举一个例子，如果你有一个泛型类型，它使用另一个泛型类型作为类型参数，你将编写如下 CIL 代码：

```
// 在 C# 中：List<List<int>> myInts = new List<List<int>>();
newobj instance void class [mscorlib]
    System.Collections.Generic.List`1<class
        [mscorlib]System.Collections.Generic.List`1<int32>>::.ctor()
```

## 编译 CILTypes.il 文件

即使你还没有向定义的类型中添加任何成员或实现代码，你也可以将这个 `*.il` 文件编译成一个 .NET DLL 程序集（你必须这样做，因为你没有指定 `Main()` 方法）。打开命令提示符，并向 `ilasm.exe` 输入以下命令：

```
ilasm /dll CilTypes.il
```

完成此操作后，你现在可以将编译后的程序集打开到 `ildasm.exe` 中，以验证每个类型的创建。确认程序集内容后，对其运行 `peverify.exe`，如下所示：

```
peverify CilTypes.dll
```

请注意，你会收到错误，因为你的所有类型都是完全空的。以下是部分输出：

```
Microsoft (R) .NET Framework PE Verifier. Version 4.0.30319.33440
Copyright (c) Microsoft Corporation. All rights reserved.

[MD]: Error: Value class has neither fields nor size parameter. [token:0x02000005]
[MD]: Error: Enum has no instance field. [token:0x02000006]
...
```

要了解如何用内容填充类型，你首先需要检查 CIL 的基本数据类型。

## .NET 基类库、C# 和 CIL 数据类型映射

表 18-4 说明了 .NET 基类类型如何映射到相应的 C# 关键字，以及每个 C# 关键字如何映射到原始 CIL。此外，表 18-4 记录了每种 CIL 类型使用的简写常量表示法。稍后你将看到，许多 CIL 操作码经常引用这些常量。

表 18-4. 将 .NET 基类类型映射到 C# 关键字，以及将 C# 关键字映射到 CIL

![Table18-4](img/image01781.jpeg)

![Image](img/image01664.jpeg) **注意** `System.IntPtr` 和 `System.UIntPtr` 类型映射到本机 `int` 和本机 `unsigned int`（了解这一点很有用，因为许多 COM 互操作和 P/Invoke 场景都广泛使用它们）。

# 在 CIL 中定义类型成员

正如你已经知道的，.NET 类型可能支持各种成员。枚举有一组名称-值对。结构和类可以有构造函数、字段、方法、属性、静态成员等。在本书前 17 章中，你已经看到了前面提到的项的局部 CIL 定义，但尽管如此，这里还是快速回顾一下各种成员如何映射到 CIL 原语。

# 在 CIL 中定义字段数据

枚举、结构和类都可以支持字段数据。在每种情况下，都将使用 `.field` 指令。例如，让我们为骨架 `MyEnum` 枚举注入一些生命，并定义以下三个名称-值对（请注意，值在括号内指定）：

```
.class public sealed enum MyEnum
{
    .field public static literal valuetype
        MyNamespace.MyEnum A = int32(0)
    .field public static literal valuetype
        MyNamespace.MyEnum B = int32(1)
    .field public static literal valuetype
        MyNamespace.MyEnum C = int32(2)
}
```

位于 .NET `System.Enum` 派生类型作用域内的字段使用 `static` 和 `literal` 属性进行限定。正如你所猜测的，这些属性将字段数据设置为可从类型本身访问的固定值（例如，`MyEnum.A`）。

![Image](img/image01664.jpeg) **注意** 分配给枚举值的值也可以使用 `0x` 前缀表示为十六进制。



# CIL 编程基础

当然，当您想要在类或结构中定义字段数据点时，您并不局限于公共静态字面量数据。例如，您可以更新`MyBaseClass`以支持两个私有实例级字段数据点，并设置为默认值：

```
.class public MyBaseClass
{
  .field private string stringField = "hello!"
  .field private int32 intField = int32(42)
}
```

与 C# 一样，类字段数据将自动初始化为适当的默认值。如果您希望允许对象用户在创建时为每个私有字段数据点提供自定义值，您（当然）需要创建自定义构造函数。

# 在 CIL 中定义类型构造函数

CTS 支持实例级和类级（静态）构造函数。在 CIL 中，实例级构造函数使用`.ctor`标记表示，而静态级构造函数通过`.cctor`（类构造函数）表示。这两个 CIL 标记都必须使用`rtspecialname`（返回类型特殊名称）和`specialname`属性进行限定。简而言之，这些属性用于标识特定的 CIL 标记，该标记可以被特定的 .NET 语言以独特方式处理。例如，在 C# 中，构造函数不定义返回类型；然而，在 CIL 中，构造函数的返回值确实是`void`。

```
.class public MyBaseClass
{
  .field private string stringField
  .field private int32 intField

.method public hidebysig specialname rtspecialname
    instance void .ctor(string s, int32 i) cil managed
  {
    // TODO: Add implementation code...
  }
}
```

请注意，`.ctor`指令已使用`instance`属性进行限定（因为它不是静态构造函数）。`cil managed`属性表示此方法的作用域包含 CIL 代码，而不是非托管代码，后者可能在平台调用请求期间使用。

# 在 CIL 中定义属性

属性和方法也有特定的 CIL 表示。举例来说，如果`MyBaseClass`被更新以支持一个名为`TheString`的公共属性，您将编写以下 CIL（再次注意`specialname`属性的使用）：

```
.class public MyBaseClass
{
...
  .method public hidebysig specialname
    instance string get_TheString() cil managed
  {
    // TODO: Add implementation code...
  }

.method public hidebysig specialname
    instance void set_TheString(string 'value') cil managed
  {
    // TODO: Add implementation code...
  }

.property instance string TheString()
  {
    .get instance string
      MyNamespace.MyBaseClass::get_TheString()
    .set instance void
      MyNamespace.MyBaseClass::set_TheString(string)
  }
}
```

在 CIL 中，属性映射到一对以`get_`和`set_`前缀命名的方法。`.property`指令使用相关的`.get`和`.set`指令将属性语法映射到正确的“特殊命名”方法。

![Image](img/image01664.jpeg) **注意** 请注意，属性`set`方法的传入参数被放在单引号中，这表示在方法作用域内赋值运算符右侧要使用的标记名称。

# 定义成员参数

简而言之，在 CIL 中指定参数与在 C# 中（或多或少）相同。例如，每个参数通过指定其数据类型后跟参数名称来定义。此外，与 C# 一样，CIL 提供了一种定义输入、输出和按引用传递参数的方法。同时，CIL 允许您定义参数数组参数（即 C# 的`params`关键字）以及可选参数。

为了说明在原始 CIL 中定义参数的过程，假设您想要构建一个方法，该方法接受一个`int32`（按值）、一个`int32`（按引用）、一个`[mscorlib]System.Collection.ArrayList`和一个输出参数（类型为`int32`）。在 C# 中，此方法看起来类似于以下内容：

```
public static void MyMethod(int inputInt,
  ref int refInt, ArrayList ar, out int outputInt)
{
  outputInt = 0; // Just to satisfy the C# compiler...
}
```

如果您将此方法映射到 CIL 术语，您会发现 C# 引用参数使用后缀在参数底层数据类型（`int32&`）上的与号（`&`）进行标记。

输出参数也使用`&`后缀，但它们进一步使用 CIL 的`[out]`标记进行限定。还要注意，如果参数是引用类型（在本例中为`[mscorlib]System.Collections.ArrayList`类型），则`class`标记会作为数据类型的前缀（不要与`.class`指令混淆！）。

```
.method public hidebysig static void MyMethod(int32 inputInt,
  int32& refInt,
  class [mscorlib]System.Collections.ArrayList ar,
  [out] int32& outputInt) cil managed
{
  ...
}
```

# 检查 CIL 操作码

您将在本章中检查的 CIL 代码的最后一个方面与各种操作码（opcodes）的作用有关。回想一下，操作码只是一个用于构建给定成员实现逻辑的 CIL 标记。完整的 CIL 操作码集合（相当庞大）可以分为以下几大类：

*   控制程序流的操作码
*   计算表达式的操作码
*   访问内存中值（通过参数、局部变量等）的操作码

为了深入了解通过 CIL 实现成员的世界，表 18-5 定义了一些与成员实现逻辑直接相关的更有用的操作码，并按相关功能分组。

表 18-5. 各种特定于实现的 CIL 操作码

| 操作码 | 含义 |
| --- | --- |
| `add`, `sub`, `mul`, `div`, `rem` | 这些 CIL 操作码允许您对两个值进行加、减、乘、除运算（`rem`返回除法运算的余数）。 |
| `and`, `or`, `not`, `xor` | 这些 CIL 操作码允许您对两个值执行按位运算。 |
| `ceq`, `cgt`, `clt` | 这些 CIL 操作码允许您以各种方式比较栈上的两个值。例如： |
|   | `ceq`: 比较是否相等 |
|   | `cgt`: 比较是否大于 |
|   | `clt`: 比较是否小于 |
| `box`, `unbox` | 这些 CIL 操作码用于在引用类型和值类型之间进行转换。 |
| `ret` | 此 CIL 操作码用于退出方法并向调用者返回值（如果需要）。 |
| `beq`, `bgt`, `ble`, `blt`, `switch` | 这些 CIL 操作码（以及许多其他相关操作码）用于控制方法内的分支逻辑。例如： |
|   | `beq`: 如果相等则跳转到代码标签 |
|   | `bgt`: 如果大于则跳转到代码标签 |
|   | `ble`: 如果小于或等于则跳转到代码标签 |
|   | `blt`: 如果小于则跳转到代码标签 |
|   | 所有分支相关的操作码都要求您指定一个 CIL 代码标签，以便在测试结果为真时跳转。 |
| `call` | 此 CIL 操作码用于调用给定类型上的成员。 |
| `newarr`, `newobj` | 这些 CIL 操作码允许您分别在内存中分配新的数组或新的对象类型。 |

下一大类 CIL 操作码（表 18-6 中显示了其子集）用于将参数加载（推入）到虚拟执行栈上。请注意这些特定于加载的操作码如何采用`ld`（加载）前缀。

表 18-6. CIL 的主要面向栈的操作码



| 操作码（Opcode） | 含义 |
| --- | --- |
| `ldarg`（包含多种变体） | 将方法的参数加载到栈上。除了通用的 `ldarg`（需配合标识参数的索引使用）外，还有许多其他变体。 |
| | 例如，带有数字后缀的 `ldarg` 操作码（`ldarg_0`）会硬编码要加载的参数。此外，`ldarg` 操作码的变体允许你使用表 18-4 中所示的 CIL 常量表示法来硬编码数据类型（如 `ldarg_I4` 用于 `int32`），以及同时指定数据类型和值（如 `ldarg_I4_5` 用于加载值为 `5` 的 `int32`）。 |
| `ldc`（包含多种变体） | 将一个常量值加载到栈上。 |
| `ldfld`（包含多种变体） | 将实例级字段的值加载到栈上。 |
| `ldloc`（包含多种变体） | 将局部变量的值加载到栈上。 |
| `ldobj` | 获取基于堆的对象所包含的所有值，并将它们放置在栈上。 |
| `ldstr` | 将一个字符串值加载到栈上。 |

除了加载专用的操作码集合外，CIL 还提供了许多*显式*将栈顶值弹出的操作码。正如本章前几个示例所示，弹出栈上的值通常涉及将该值存储到临时局部存储中以供后续使用（例如作为即将进行的方法调用的参数）。鉴于此，请注意，许多从虚拟执行栈中弹出当前值的操作码都带有 `st`（存储）前缀。表 18-7 列出了重点内容。

表 18-7. 各种以弹出为中心的操作码

| 操作码（Opcode） | 含义 |
| --- | --- |
| `pop` | 移除当前位于计算栈顶部的值，但不进行存储 |
| `starg` | 将栈顶的值存储到指定索引的方法参数中 |
| `stloc`（包含多种变体） | 从计算栈顶部弹出当前值，并将其存储到指定索引的局部变量列表中 |
| `stobj` | 将指定类型的值从计算栈复制到提供的内存地址中 |
| `stsfld` | 用计算栈中的值替换静态字段的值 |

请注意，各种 CIL 操作码会*隐式*地弹出栈上的值以执行当前任务。例如，如果你尝试使用 `sub` 操作码对两个数字进行减法运算，那么很明显，`sub` 必须先弹出接下来的两个可用值，然后才能执行计算。一旦计算完成，结果值（意料之中）会再次被压入栈中。

# `.maxstack` 指令

当你使用原始 CIL 编写方法实现时，需要注意一个名为 `.maxstack` 的特殊指令。顾名思义，`.maxstack` 规定了在方法执行期间，任何给定时刻可以压入栈中的最大变量数量。好消息是，`.maxstack` 指令有一个默认值（`8`），对于你可能编写的大多数方法来说，这个值应该是安全的。然而，如果你想明确指定，可以手动计算栈上的局部变量数量并显式定义该值，如下所示：

```
.method public hidebysig instance void
  Speak() cil managed
{
  // 在此方法的作用域内，栈上恰好有
  // 1 个值（字符串字面量）。
  .maxstack 1
  ldstr "Hello there..."
  call void [mscorlib]System.Console::WriteLine(string)
  ret
}
```

## 在 CIL 中声明局部变量

首先，我们来看看如何声明一个局部变量。假设你想在 CIL 中构建一个名为 `MyLocalVariables()` 的方法，该方法不接受参数并返回 `void`。在该方法内部，你想定义三个局部变量，类型分别为 `System.String`、`System.Int32` 和 `System.Object`。在 C# 中，这个成员看起来如下所示（回想一下，局部作用域的变量不会获得默认值，应在进一步使用前设置为初始状态）：

```
public static void MyLocalVariables()
{
  string myStr = "CIL code is fun!";
  int myInt = 33;
  object myObj = new object();
}
```

如果你要直接在 CIL 中构造 `MyLocalVariables()`，可以编写如下代码：

```
.method public hidebysig static void
  MyLocalVariables() cil managed
{
  .maxstack 8
  // 定义三个局部变量。
  .locals init ([0] string myStr, [1] int32 myInt, [2] object myObj)
  // 将一个字符串加载到虚拟执行栈上。
  ldstr "CIL code is fun!"
  // 弹出当前值并存储到局部变量 [0] 中。
  stloc.0

// 加载一个类型为 "i4"
  //（int32 的简写）且值为 33 的常量。
  ldc.i4 33
  // 弹出当前值并存储到局部变量 [1] 中。
  stloc.1

// 创建一个新对象并放置在栈上。
  newobj instance void [mscorlib]System.Object::.ctor()
  // 弹出当前值并存储到局部变量 [2] 中。
  stloc.2
  ret
}
```

如你所见，在原始 CIL 中分配局部变量的第一步是使用 `.locals` 指令，并配合 `init` 属性。在相关括号的作用域内，你的目标是将一个给定的数字索引关联到每个变量（此处显示为 `[0]`、`[1]` 和 `[2]`）。如你所见，每个索引都由其数据类型和一个可选的变量名标识。定义局部变量后，你将一个值加载到栈上（使用各种以加载为中心的操作码），然后将该值存储到局部变量中（使用各种以存储为中心的操作码）。

## 在 CIL 中将参数映射到局部变量

你已经了解了如何使用 `.locals init` 指令在原始 CIL 中声明局部变量；但是，你还没有确切了解如何将传入参数映射到局部方法。考虑以下静态 C# 方法：

```
public static int Add(int a, int b)
{
  return a + b;
}
```

这个看似简单的方法在 CIL 层面有很多内容。首先，必须使用 `ldarg`（加载参数）操作码将传入的参数（`a` 和 `b`）压入虚拟执行栈。接着，将使用 `add` 操作码弹出栈上的下两个值，计算它们的和，然后将结果值再次存储到栈上。最后，这个和通过 `ret` 操作码从栈上弹出并返回给调用者。如果你使用 `ildasm.exe` 反汇编这个 C# 方法，你会看到 `csc.exe` 注入了许多额外的标记，但 CIL 代码的核心非常简单。

```
.method public hidebysig static int32 Add(int32 a,
  int32 b) cil managed
{
  .maxstack 2
  ldarg.0 // 将 "a" 加载到栈上。
  ldarg.1 // 将 "b" 加载到栈上。
  add     // 将两个值相加。
  ret
}
```

### 隐藏的 `this` 引用

请注意，两个传入参数（`a` 和 `b`）在 CIL 代码中是通过它们的索引位置（索引 0 和索引 1）来引用的，因为虚拟执行栈从位置 0 开始索引。

在检查或编写 CIL 代码时需要注意的一点是，每个接受传入参数的非静态方法都会自动接收一个隐式的额外参数，该参数是对当前对象的引用（可以理解为 C# 中的 `this` 关键字）。鉴于此，如果 `Add()` 方法被定义为*非*静态，如下所示：

```
// 不再是静态方法！
public int Add(int a, int b)
{
  return a + b;
}
```



`a`和`b`参数使用`ldarg.1`和`ldarg.2`加载（而不是预期的`ldarg.0`和`ldarg.1`操作码）。原因同样是槽 0 实际上包含了隐式的`this`引用。考虑以下伪代码：

```
// 这仅仅是伪代码！
.method public hidebysig static int32 AddTwoIntParams(
  MyClass_HiddenThisPointer this, int32 a, int32 b) cil managed
{
  ldarg.0 // 将 MyClass_HiddenThisPointer 加载到堆栈上。
  ldarg.1 // 将 "a" 加载到堆栈上。
  ldarg.2 // 将 "b" 加载到堆栈上。
...
}
```

## 在 CIL 中表示迭代结构

C#编程语言中的迭代结构使用`for`、`foreach`、`while`和`do`关键字表示，每个关键字在 CIL 中都有特定的表示。考虑以下经典的`for`循环：

```
public static void CountToTen()
{
  for(int i = 0; i < 10; i++)
    ;
}
```

现在，你可能还记得，`br`操作码（`br`、`blt`等）用于在满足某些条件时控制流程中断。在这个例子中，你设置了一个条件：当局部变量`i`等于或大于 10 时，`for`循环应跳出其循环。每次循环，`i`的值增加 1，然后再次评估测试条件。

还要记住，当你使用任何 CIL 分支操作码时，你需要定义一个（或两个）特定的代码标签，标记条件为真时要跳转到的位置。考虑到这些，思考以下通过`ildasm.exe`生成的（增强的）CIL 代码（包括自动生成的代码标签）：

```
.method public hidebysig static void CountToTen() cil managed
{
  .maxstack 2
  .locals init ([0] int32 i) // 初始化局部整数 "i"。
  IL_0000: ldc.i4.0          // 将此值加载到堆栈上。
  IL_0001: stloc.0           // 将此值存储到索引 "0" 处。
  IL_0002: br.s IL_0008      // 跳转到 IL_0008。
  IL_0004: ldloc.0           // 加载索引 0 处变量的值。
  IL_0005: ldc.i4.1          // 将值 "1" 加载到堆栈上。
  IL_0006: add               // 将索引 0 处堆栈上的当前值相加。
  IL_0007: stloc.0
  IL_0008: ldloc.0           // 加载索引 "0" 处的值。
  IL_0009: ldc.i4.s 10       // 将值 "10" 加载到堆栈上。
  IL_000b: blt.s IL_0004     // 小于？如果是，则跳回 IL_0004
  IL_000d: ret
}
```

简而言之，这段 CIL 代码首先定义局部`int32`并将其加载到堆栈上。此时，你在代码标签`IL_0008`和`IL_0004`之间来回跳转，每次将`i`的值增加 1，并测试`i`是否仍然小于 10。如果是，则退出方法。

![Image](img/image01664.jpeg) **源代码** `CilTypes`示例包含在`Chapter 18`子目录中。

## 使用 CIL 构建.NET 程序集

现在你已经了解了原始 CIL 的语法和语义，是时候通过仅使用`ilasm.exe`和你选择的文本编辑器构建一个.NET 应用程序来巩固你当前的理解了。具体来说，你的应用程序将包含一个私有部署的单文件`*.dll`，其中包含两个类类型定义，以及一个基于控制台的`*.exe`，它与这些类型交互。

### 构建 CILCars.dll

首要任务是构建供客户端使用的`*.dll`。打开文本编辑器，创建一个名为`CILCars.il`的新`*.il`文件。这个单文件程序集将使用两个外部.NET 程序集。首先按如下方式更新你的代码文件：

```
// 引用 mscorlib.dll 和
// System.Windows.Forms.dll。
.assembly extern mscorlib
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
  .ver 4:0:0:0
}
.assembly extern System.Windows.Forms
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
  .ver 4:0:0:0
}

// 定义单文件程序集。
.assembly CILCars
{
  .hash algorithm 0x00008004
  .ver 1:0:0:0
}
.module CILCars.dll
```

该程序集将包含两个类类型。第一个类型`CILCar`定义了两个字段数据点（为简化示例，此处设为 public）和一个自定义构造函数。第二个类型`CILCarInfo`定义了一个名为`Display()`的静态方法，该方法接受`CILCar`作为参数并返回`void`。两个类型都在`CILCars`命名空间中。在 CIL 中，`CILCar`可以实现如下：

```
// CILCars.CILCar 类型的实现。
.namespace CILCars
{
  .class public auto ansi beforefieldinit CILCar
    extends [mscorlib]System.Object
  {
    // CILCar 的字段数据。
    .field public string petName
    .field public int32 currSpeed

// 自定义构造函数仅允许调用者
    // 分配字段数据。
    .method public hidebysig specialname rtspecialname
    instance void .ctor(int32 c, string p) cil managed
   {
    .maxstack 8

// 将第一个参数加载到堆栈上并调用基类构造函数。
    ldarg.0 // "this" 对象，而不是 int32！
    call instance void [mscorlib]System.Object::.ctor()

// 现在将第一个和第二个参数加载到堆栈上。
    ldarg.0 // "this" 对象
    ldarg.1 // int32 参数

// 将栈顶（int 32）成员存储到 currSpeed 字段中。
    stfld int32 CILCars.CILCar::currSpeed

// 加载字符串参数并存储到 petName 字段中。
    ldarg.0 // "this" 对象
    ldarg.2 // 字符串参数
    stfld string CILCars.CILCar::petName
    ret
  }
 }
}
```

请记住，任何非静态成员的真正第一个参数是当前对象引用，因此第一段 CIL 代码只是加载对象引用并调用基类构造函数。接下来，你将传入的构造函数参数压入堆栈，并使用`stfld`（存储到字段）操作码将它们存储到类型的字段数据中。

现在让我们实现此命名空间中的第二个类型：`CILCarInfo`。该类型的核心在于静态`Display()`方法。简而言之，此方法的作用是获取传入的`CILCar`参数，提取其字段数据的值，并在 Windows Forms 消息框中显示它们。以下是`CILCarInfo`的完整实现（应在`CILCars`命名空间内定义）及后续分析：

```
.class public auto ansi beforefieldinit CILCarInfo
  extends [mscorlib]System.Object
{
  .method public hidebysig static void
    Display(class CILCars.CILCar c) cil managed
  {
    .maxstack 8

// 我们需要一个局部字符串变量。
    .locals init ([0] string caption)

// 将字符串和传入的 CILCar 加载到堆栈上。
    ldstr "{0}’s speed is:"
    ldarg.0

// 现在将 CILCar 的 petName 值放到
    // 堆栈上，并调用静态的 String.Format() 方法。
    ldfld string CILCars.CILCar::petName
    call string [mscorlib]System.String::Format(string, object)
    stloc.0

// 现在加载 currSpeed 字段的值并获取其字符串
    // 表示形式（注意对 ToString() 的调用）。
    ldarg.0
    ldflda int32 CILCars.CILCar::currSpeed
    call instance string [mscorlib]System.Int32::ToString()
    ldloc.0

// 现在使用加载的值调用 MessageBox.Show() 方法。
    call valuetype [System.Windows.Forms]
        System.Windows.Forms.DialogResult
        [System.Windows.Forms]
        System.Windows.Forms.MessageBox::Show(string, string)
    pop
    ret
  }
}
```

尽管 CIL 代码量比你在`CILCar`实现中看到的要多一些，但事情仍然相当直接。首先，由于你定义的是一个静态方法，你无需关心隐藏的对象引用（因此，`ldarg.0`操作码确实加载了传入的`CILCar`参数）。

该方法首先将一个字符串（`"{0}’s speed is"`）加载到堆栈上，然后是`CILCar`参数。这两个值就位后，你加载`petName`字段的值，并调用静态的`System.String.Format()`方法，用`CILCar`的宠物名替换花括号占位符。



# 处理 `currSpeed` 字段并构建动态程序集

处理 `currSpeed` 字段时遵循相同的一般流程，但请注意，这里使用了 `ldflda` 操作码，该操作码会将参数地址加载到堆栈上。此时，调用 `System.Int32.ToString()` 将该地址处的值转换为字符串类型。最后，在两个字符串都按需格式化后，调用 `MessageBox.Show()` 方法。

至此，你可以使用 `ilasm.exe` 通过以下命令编译新的 `*.dll`：

```
ilasm /dll CILCars.il
```

并使用 `peverify.exe` 验证包含的 CIL，如下所示：

```
peverify CILCars.dll
```

## 构建 `CILCarClient.exe`

现在，你可以构建一个简单的 `*.exe` 程序集，其中包含一个 `Main()` 方法，该方法将执行以下操作：

* 创建一个 `CILCar` 对象
* 将该对象传递给静态方法 `CILCarInfo.Display()`

创建一个名为 `CarClient.il` 的新文件，并定义对 `mscorlib.dll` 和 `CILCars.dll` 的外部引用（别忘了将此 .NET 程序集的副本放在客户端应用程序目录中！）。接下来，定义一个操作 `CILCars.dll` 程序集的单一类型（`Program`）。以下是完整代码：

```
// 外部程序集引用。
.assembly extern mscorlib
{
  .publickeytoken = (B7 7A 5C 56 19 34 E0 89)
  .ver 4:0:0:0
}
.assembly extern CILCars
{
  .ver 1:0:0:0
}

// 我们的可执行程序集。
.assembly CarClient
{
  .hash algorithm 0x00008004
  .ver 1:0:0:0
}
.module CarClient.exe

// Program 类型的实现。
.namespace CarClient
{
  .class private auto ansi beforefieldinit Program
  extends [mscorlib]System.Object
  {
    .method private hidebysig static void
    Main(string[] args) cil managed
    {
      // 标记 *.exe 的入口点。
      .entrypoint
      .maxstack 8

// 声明一个局部 CILCar 变量，并将
      // 值推送到堆栈上以供构造函数调用。
      .locals init ([0] class
      [CILCars]CILCars.CILCar myCilCar)
      ldc.i4 55
      ldstr "Junior"

// 创建新的 CilCar；存储并加载引用。
      newobj instance void
        [CILCars]CILCars.CILCar::.ctor(int32, string)
      stloc.0
      ldloc.0

// 调用 Display() 并传入堆栈顶部的值。
      call void [CILCars]
        CILCars.CILCarInfo::Display(
           class [CILCars]CILCars.CILCar)
     ret
  }
 }
}
```

需要指出的一个重要操作码是 `.entrypoint`。回顾本章前面的讨论，此操作码用于标记 `*.exe` 的哪个方法充当模块的入口点。实际上，由于 `.entrypoint` 是 CLR 识别要执行的初始方法的方式，因此该方法可以任意命名，尽管这里使用了标准方法名 `Main()`。`Main()` 方法中剩余的 CIL 代码是基本的基于堆栈的值的压入和弹出操作。

但请注意，创建 `CILCar` 对象涉及使用 `newobj` 操作码。与此相关，回想一下，当你想使用原始 CIL 调用类型的成员时，需要使用双冒号语法，并且始终使用类型的完全限定名。至此，你可以使用 `ilasm.exe` 编译新文件，使用 `peverify.exe` 验证程序集，然后执行程序。在命令提示符中发出以下命令：

```
ilasm CarClient.il
peverify CarClient.exe
CarClient.exe
```

![Image](img/image01664.jpeg) **源代码**  CilCars 示例包含在 `第 18 章` 子目录中。

## 理解动态程序集

可以肯定地说，用 CIL 构建一个复杂的 .NET 应用程序将是一项相当耗费精力的工作。一方面，CIL 是一种极具表现力的编程语言，允许你与 CTS 允许的所有编程构造进行交互。另一方面，编写原始 CIL 既繁琐、容易出错，又令人痛苦。虽然知识就是力量，但你可能会想，将 CIL 语法规则牢记在心到底有多重要。答案是：“视情况而定。”可以肯定的是，你的大部分 .NET 编程工作都不需要你查看、编辑或编写 CIL 代码。然而，在掌握了 CIL 基础知识之后，你现在可以准备研究动态程序集（相对于静态程序集）的世界以及 `System.Reflection.Emit` 命名空间的作用。

你可能首先会问：“静态程序集和动态程序集之间到底有什么区别？”根据定义，*静态程序集* 是从磁盘存储直接加载的 .NET 二进制文件，这意味着在 CLR 请求它们时，它们位于硬盘驱动器上的某个物理文件中（如果是多文件程序集，则可能是一组文件）。正如你可能猜到的，每次编译 C# 源代码时，最终都会得到一个静态程序集。

另一方面，*动态程序集* 是在内存中即时创建的，使用的是 `System.Reflection.Emit` 命名空间提供的类型。`System.Reflection.Emit` 命名空间使得在*运行时*创建程序集及其模块、类型定义和 CIL 实现逻辑成为可能。完成此操作后，你可以自由地将内存中的二进制文件保存到磁盘。当然，这会生成一个新的静态程序集。可以肯定地说，使用 `System.Reflection.Emit` 命名空间构建动态程序集的过程确实需要对 CIL 操作码的性质有一定程度的理解。

尽管创建动态程序集是一项相当高级（且不常见）的编程任务，但在各种情况下它们都很有用。以下是一个示例：

* 你正在构建一个 .NET 编程工具，需要根据用户输入按需生成程序集。
* 你正在构建一个程序，需要根据获取的元数据动态生成远程类型的代理。
* 你想要加载一个静态程序集，并动态地将新类型插入到二进制映像中。

话虽如此，让我们来看看 `System.Reflection.Emit` 中的类型。

## 探索 `System.Reflection.Emit` 命名空间

创建动态程序集需要你对 CIL 操作码有一定的熟悉程度，但 `System.Reflection.Emit` 命名空间的类型会尽可能地隐藏 CIL 的复杂性。例如，无需直接指定定义类类型所需的 CIL 指令和属性，你可以简单地使用 `TypeBuilder` 类。同样，如果你想定义一个新的实例级构造函数，则无需发出 `specialname`、`rtspecialname` 或 `.ctor` 标记；相反，你可以使用 `ConstructorBuilder`。表 18-8 记录了 `System.Reflection.Emit` 命名空间的关键成员。

表 18-8. `System.Reflection.Emit` 命名空间的选定成员



| 成员 | 含义 |
| --- | --- |
| `AssemblyBuilder` | 用于在运行时创建程序集（`*.dll` 或 `*.exe`）。`*.exe` 必须调用 `ModuleBuilder.SetEntryPoint()` 方法来设置模块的入口点方法。如果未指定入口点，将生成 `*.dll`。 |
| `ModuleBuilder` | 用于定义当前程序集中的模块集合。 |
| `EnumBuilder` | 用于创建 .NET 枚举类型。 |
| `TypeBuilder` | 可用于在运行时在模块内创建类、接口、结构和委托。 |
| `MethodBuilder`、`LocalBuilder`、`PropertyBuilder`、`FieldBuilder`、`ConstructorBuilder`、`CustomAttributeBuilder`、`ParameterBuilder`、`EventBuilder` | 用于在运行时创建类型成员（例如方法、局部变量、属性、构造函数和属性）。 |
| `ILGenerator` | 将 CIL 操作码发射到给定的类型成员中。 |
| `OpCodes` | 提供映射到 CIL 操作码的大量字段。此类型与 `System.Reflection.Emit.ILGenerator` 的各种成员结合使用。 |

通常，`System.Reflection.Emit` 命名空间的类型允许你在构建动态程序集的过程中，以编程方式表示原始的 CIL 标记。你将在接下来的示例中看到许多这些成员；不过，`ILGenerator` 类型值得立即研究一下。

## System.Reflection.Emit.ILGenerator 的作用

顾名思义，`ILGenerator` 类型的作用是将 CIL 操作码注入到给定的类型成员中。但是，你不能直接创建 `ILGenerator` 对象，因为此类型没有公共构造函数；相反，你可以通过调用以构建器为中心的类型（例如 `MethodBuilder` 和 `ConstructorBuilder` 类型）的特定方法来接收 `ILGenerator` 类型。示例如下：

```
// 从名为 "myCtorBuilder" 的 ConstructorBuilder 对象获取 ILGenerator。
ConstructorBuilder myCtorBuilder =
  new ConstructorBuilder(/* ...各种参数... */);

ILGenerator myCILGen = myCtorBuilder.GetILGenerator();
```

一旦你拥有了 `ILGenerator`，就可以使用任意数量的方法发射原始的 CIL 操作码。表 18-9 记录了 `ILGenerator` 的部分（但不是全部）方法。

表 18-9. `ILGenerator` 的各种方法

| 方法 | 含义 |
| --- | --- |
| `BeginCatchBlock()` | 开始一个 `catch` 块 |
| `BeginExceptionBlock()` | 开始一个异常的作用域 |
| `BeginFinallyBlock()` | 开始一个 `finally` 块 |
| `BeginScope()` | 开始一个词法作用域 |
| `DeclareLocal()` | 声明一个局部变量 |
| `DefineLabel()` | 声明一个新标签 |
| `Emit()` | 被多次重载，以允许你发射 CIL 操作码 |
| `EmitCall()` | 将 `call` 或 `callvirt` 操作码推入 CIL 流 |
| `EmitWriteLine()` | 发射对 `Console.WriteLine()` 的调用，并带有不同类型的值 |
| `EndExceptionBlock()` | 结束一个异常块 |
| `EndScope()` | 结束一个词法作用域 |
| `ThrowException()` | 发射一条抛出异常的指令 |
| `UsingNamespace()` | 指定用于评估当前活动词法作用域的局部变量和监视的命名空间 |

`ILGenerator` 的关键方法是 `Emit()`，它与 `System.Reflection.Emit.OpCodes` 类类型协同工作。正如本章前面提到的，此类型公开了大量映射到原始 CIL 操作码的只读字段。所有这些成员的完整集合都在在线帮助中有文档记录，你将在接下来的页面中看到各种示例。

## 发射动态程序集

为了说明在运行时定义 .NET 程序集的过程，让我们逐步完成创建一个名为 `MyAssembly.dll` 的单文件动态程序集的过程。在此模块中，有一个名为 `HelloWorld` 的类。`HelloWorld` 类支持一个默认构造函数和一个自定义构造函数，用于为 `string` 类型的私有成员变量（`theMessage`）赋值。此外，`HelloWorld` 支持一个名为 `SayHello()` 的公共实例方法（向标准 I/O 流打印问候语）和另一个名为 `GetMsg()` 的实例方法（返回内部的私有字符串）。实际上，你将通过编程方式生成以下类类型：

```
// 此类将使用 System.Reflection.Emit 在运行时创建。
public class HelloWorld
{
  private string theMessage;
  HelloWorld() {}
  HelloWorld(string s) {theMessage = s;}

  public string GetMsg() {return theMessage;}
  public void SayHello()
  {
    System.Console.WriteLine("Hello from the HelloWorld class!");
  }
}
```

假设你已经创建了一个名为 `DynamicAsmBuilder` 的新 Visual Studio 控制台应用程序项目，并导入了 `System.Reflection`、`System.Reflection.Emit` 和 `System.Threading` 命名空间。在 `Program` 类中定义一个名为 `CreateMyAsm()` 的静态方法。这个单一方法负责以下事项：

*   定义动态程序集的特性（名称、版本等）
*   实现 `HelloClass` 类型
*   将内存中的程序集保存到物理文件

另请注意，`CreateMyAsm()` 方法接受一个 `System.AppDomain` 类型的参数，该参数将用于获取与当前应用程序域关联的 `AssemblyBuilder` 类型（有关 .NET 应用程序域的讨论，请参见第 17 章）。以下是完整的代码，随后进行分析：

```
// 调用者传入一个 AppDomain 类型。
public static void CreateMyAsm(AppDomain curAppDomain)
{
  // 建立程序集的一般特性。
  AssemblyName assemblyName = new AssemblyName();
  assemblyName.Name = "MyAssembly";
  assemblyName.Version = new Version("1.0.0.0");

  // 在当前 AppDomain 中创建新程序集。
  AssemblyBuilder assembly =
    curAppDomain.DefineDynamicAssembly(assemblyName,
    AssemblyBuilderAccess.Save);

  // 鉴于我们正在构建一个单文件程序集，
  // 模块的名称与程序集相同。
  ModuleBuilder module =
    assembly.DefineDynamicModule("MyAssembly", "MyAssembly.dll");

  // 定义一个名为 "HelloWorld" 的公共类。
  TypeBuilder helloWorldClass = module.DefineType("MyAssembly.HelloWorld",
    TypeAttributes.Public);

  // 定义一个名为 "theMessage" 的私有 String 成员变量。
  FieldBuilder msgField =
    helloWorldClass.DefineField("theMessage", Type.GetType("System.String"),
    FieldAttributes.Private);

  // 创建自定义构造函数。
  Type[] constructorArgs = new Type[1];
  constructorArgs[0] = typeof(string);
  ConstructorBuilder constructor =
    helloWorldClass.DefineConstructor(MethodAttributes.Public,
    CallingConventions.Standard,
    constructorArgs);
  ILGenerator constructorIL = constructor.GetILGenerator();
  constructorIL.Emit(OpCodes.Ldarg_0);
  Type objectClass = typeof(object);
  ConstructorInfo superConstructor =
    objectClass.GetConstructor(new Type[0]);
  constructorIL.Emit(OpCodes.Call, superConstructor);
  constructorIL.Emit(OpCodes.Ldarg_0);
  constructorIL.Emit(OpCodes.Ldarg_1);
  constructorIL.Emit(OpCodes.Stfld, msgField);
  constructorIL.Emit(OpCodes.Ret);

  // 创建默认构造函数。
  helloWorldClass.DefineDefaultConstructor(MethodAttributes.Public);
  // 现在创建 GetMsg() 方法。
  MethodBuilder getMsgMethod =
    helloWorldClass.DefineMethod("GetMsg", MethodAttributes.Public,
    typeof(string), null);
  ILGenerator methodIL = getMsgMethod.GetILGenerator();
  methodIL.Emit(OpCodes.Ldarg_0);
  methodIL.Emit(OpCodes.Ldfld, msgField);
  methodIL.Emit(OpCodes.Ret);
```



// 创建 `SayHello` 方法。
`MethodBuilder sayHiMethod = helloWorldClass.DefineMethod("SayHello", MethodAttributes.Public, null, null);`
`methodIL = sayHiMethod.GetILGenerator();`
`methodIL.EmitWriteLine("Hello from the HelloWorld class!");`
`methodIL.Emit(OpCodes.Ret);`

// "烘焙" `HelloWorld` 类。
//（烘焙是发出类型的正式术语。）
`helloWorldClass.CreateType();`

//（可选）将程序集保存到文件。
`assembly.Save("MyAssembly.dll");`

## 发出程序集和模块集

方法体首先使用 `AssemblyName` 和 `Version` 类型（定义在 `System.Reflection` 命名空间中）建立程序集的最小特征集。接下来，通过实例级别的 `AppDomain.DefineDynamicAssembly()` 方法获取 `AssemblyBuilder` 类型（回想一下，调用者会将一个 `AppDomain` 引用传递给 `CreateMyAsm()` 方法），如下所示：

```
// 建立程序集的一般特征
// 并获取对 AssemblyBuilder 类型的访问权限。
public static void CreateMyAsm(AppDomain curAppDomain)
{
  AssemblyName assemblyName = new AssemblyName();
  assemblyName.Name = "MyAssembly";
  assemblyName.Version = new Version("1.0.0.0");

  // 在当前 AppDomain 中创建新程序集。
  AssemblyBuilder assembly =
    curAppDomain.DefineDynamicAssembly(assemblyName,
    AssemblyBuilderAccess.Save);
...
}
```

如你所见，在调用 `AppDomain.DefineDynamicAssembly()` 时，必须指定要定义的程序集的访问模式，其最常见的值如表 18-10 所示。

表 18-10. `AssemblyBuilderAccess` 枚举的常见值

| 值 | 含义 |
| --- | --- |
| `ReflectionOnly` | 表示动态程序集只能被反射 |
| `Run` | 表示动态程序集可以在内存中执行，但不能保存到磁盘 |
| `RunAndSave` | 表示动态程序集可以在内存中执行，也可以保存到磁盘 |
| `Save` | 表示动态程序集可以保存到磁盘，但不能在内存中执行 |

下一个任务是为新程序集定义模块集。鉴于程序集是一个单文件单元，你只需要定义一个模块。如果要使用 `DefineDynamicModule()` 方法构建多文件程序集，则需要指定一个可选的第二个参数，该参数表示给定模块的名称（例如 `myMod.dotnetmodule`）。但是，在创建单文件程序集时，模块的名称将与程序集本身的名称相同。无论如何，一旦 `DefineDynamicModule()` 方法返回，你将获得一个有效的 `ModuleBuilder` 类型的引用。

```
// 单文件程序集。
ModuleBuilder module =
  assembly.DefineDynamicModule("MyAssembly", "MyAssembly.dll");
```

## `ModuleBuilder` 类型的作用

`ModuleBuilder` 是在开发动态程序集期间使用的关键类型。正如你所料，`ModuleBuilder` 支持许多成员，允许你定义给定模块中包含的类型集（类、接口、结构等）以及其中包含的嵌入资源集（字符串表、图像等）。表 18-11 描述了一些以创建为中心的方法。（请注意，每个方法都会返回一个与你想要构造的类型相关的类型。）

表 18-11. `ModuleBuilder` 类型的部分成员

| 方法 | 含义 |
| --- | --- |
| `DefineEnum()` | 用于发出 .NET 枚举定义 |
| `DefineResource()` | 定义要存储在此模块中的托管嵌入资源 |
| `DefineType()` | 构造一个 `TypeBuilder`，它允许你定义值类型、接口和类类型（包括委托） |

`ModuleBuilder` 类中需要了解的关键成员是 `DefineType()`。除了指定类型的名称（通过简单的字符串）之外，你还需要使用 `System.Reflection.TypeAttributes` 枚举来描述类型本身的格式。表 18-12 列出了 `TypeAttributes` 枚举的一些（但不是全部）关键成员。

表 18-12. `TypeAttributes` 枚举的部分成员

| 成员 | 含义 |
| --- | --- |
| `Abstract` | 指定该类型是抽象的 |
| `Class` | 指定该类型是一个类 |
| `Interface` | 指定该类型是一个接口 |
| `NestedAssembly` | 指定该类是嵌套的，具有程序集可见性，因此只能由其程序集中的方法访问 |
| `NestedFamANDAssem` | 指定该类是嵌套的，具有程序集和族可见性，因此只能由其族和程序集交集内的方法访问 |
| `NestedFamily` | 指定该类是嵌套的，具有族可见性，因此只能由其自身类型和任何子类型中的方法访问 |
| `NestedFamORAssem` | 指定该类是嵌套的，具有族或程序集可见性，因此只能由其族和程序集并集内的方法访问 |
| `NestedPrivate` | 指定该类是嵌套的，具有私有可见性 |
| `NestedPublic` | 指定该类是嵌套的，具有公共可见性 |
| `NotPublic` | 指定该类不是公共的 |
| `Public` | 指定该类是公共的 |
| `Sealed` | 指定该类是具体的，不能被扩展 |
| `Serializable` | 指定该类可以被序列化 |

## 发出 `HelloClass` 类型和字符串成员变量

现在你已经对 `ModuleBuilder.CreateType()` 方法的作用有了更好的理解，让我们来看看如何发出公共的 `HelloWorld` 类类型和私有字符串变量。

```
// 定义一个名为 "MyAssembly.HelloWorld" 的公共类。
TypeBuilder helloWorldClass = module.DefineType("MyAssembly.HelloWorld",
  TypeAttributes.Public);

// 定义一个名为 "theMessage" 的私有 String 成员变量。
FieldBuilder msgField =
  helloWorldClass.DefineField("theMessage",
  Type.GetType("System.String"),
  FieldAttributes.Private);
```

请注意 `TypeBuilder.DefineField()` 方法如何提供对 `FieldBuilder` 类型的访问。`TypeBuilder` 类还定义了其他方法，这些方法提供对其他“构建器”类型的访问。例如，`DefineConstructor()` 返回一个 `ConstructorBuilder`，`DefineProperty()` 返回一个 `PropertyBuilder`，等等。

## 发出构造函数

如前所述，`TypeBuilder.DefineConstructor()` 方法可用于为当前类型定义构造函数。然而，在实现 `HelloClass` 的构造函数时，你需要将原始 CIL 代码注入到构造函数体中，该代码负责将传入的参数分配给内部的私有字符串。要获取 `ILGenerator` 类型，你可以从你所引用的相应“构建器”类型（在本例中为 `ConstructorBuilder` 类型）调用 `GetILGenerator()` 方法。

`ILGenerator` 类的 `Emit()` 方法是负责将 CIL 放入成员实现中的实体。`Emit()` 本身频繁使用 `OpCodes` 类类型，该类使用只读字段公开 CIL 的操作码集。例如，`OpCodes.Ret` 表示方法调用的返回，`OpCodes.Stfld` 对成员变量进行赋值，`OpCodes.Call` 用于调用给定方法（在本例中为基类构造函数）。话虽如此，请思考以下构造函数逻辑：



```csharp
// 创建接受单个 System.String 参数的自定义构造函数。
Type[] constructorArgs = new Type[1];
constructorArgs[0] = typeof(string);
ConstructorBuilder constructor =
  helloWorldClass.DefineConstructor(MethodAttributes.Public,
  CallingConventions.Standard, constructorArgs);

// 现在将必要的 CIL 指令发射到构造函数中。
ILGenerator constructorIL = constructor.GetILGenerator();
constructorIL.Emit(OpCodes.Ldarg_0);
Type objectClass = typeof(object);
ConstructorInfo superConstructor = objectClass.GetConstructor(new Type[0]);
constructorIL.Emit(OpCodes.Call, superConstructor); // 调用基类构造函数。

// 将对象的 "this" 指针加载到栈上。
constructorIL.Emit(OpCodes.Ldarg_0);

// 将传入参数加载到虚拟栈上并存储到 msgField 中。
constructorIL.Emit(OpCodes.Ldarg_1);
constructorIL.Emit(OpCodes.Stfld, msgField); // 赋值 msgField。
constructorIL.Emit(OpCodes.Ret);             // 返回。
```

现在，你应该很清楚，一旦为类型定义了自定义构造函数，默认构造函数就会被静默移除。要重新定义无参构造函数，只需按如下方式调用 `TypeBuilder` 类型的 `DefineDefaultConstructor()` 方法：

```csharp
// 重新插入默认构造函数。
helloWorldClass.DefineDefaultConstructor(MethodAttributes.Public);
```

这一行调用会发射用于定义默认构造函数的标准 CIL 代码。

```cil
.method public hidebysig specialname rtspecialname
  instance void .ctor() cil managed
{
  .maxstack 1
  ldarg.0
  call instance void [mscorlib]System.Object::.ctor()
  ret
}
```

## 发射 `SayHello()` 方法

最后但同样重要的是，让我们检查一下发射 `SayHello()` 方法的过程。第一项任务是从 `helloWorldClass` 变量中获取一个 `MethodBuilder` 类型。完成此操作后，定义该方法并获取底层的 `ILGenerator` 来注入 CIL 指令，如下所示：

```csharp
// 创建 SayHello 方法。
MethodBuilder sayHiMethod =
  helloWorldClass.DefineMethod("SayHello",
  MethodAttributes.Public, null, null);
methodIL = sayHiMethod.GetILGenerator();

// 向控制台写入一行。
methodIL.EmitWriteLine("Hello from the HelloWorld class!");
methodIL.Emit(OpCodes.Ret);
```

这里你建立了一个公共方法（`MethodAttributes.Public`），它不接受任何参数也不返回任何值（由 `DefineMethod()` 调用中包含的 `null` 条目标记）。还要注意 `EmitWriteLine()` 调用。这个 `ILGenerator` 类的辅助成员可以以最小的麻烦自动向标准输出写入一行。

## 使用动态生成的程序集

现在你已经有了创建和保存程序集的逻辑，只需要一个类来触发这个逻辑。为了形成一个完整的循环，假设你当前的项目定义了一个名为 `AsmReader` 的第二个类。`Main()` 中的逻辑通过 `Thread.GetDomain()` 方法获取当前的 `AppDomain`，该域将用于承载你动态创建的程序集。一旦你有了引用，就可以调用 `CreateMyAsm()` 方法。

为了让事情更有趣一点，在调用 `CreateMyAsm()` 返回后，你将执行一些后期绑定（参见第 15 章）来将你新创建的程序集加载到内存中，并与 `HelloWorld` 类的成员进行交互。按如下方式更新你的 `Main()` 方法：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 神奇的动态程序集构建器应用 *****");
  // 获取当前线程的应用程序域。
  AppDomain curAppDomain = Thread.GetDomain();

  // 使用我们的辅助函数创建动态程序集。
  CreateMyAsm(curAppDomain);
  Console.WriteLine("-> 已完成创建 MyAssembly.dll。");

  // 现在从文件加载新程序集。
  Console.WriteLine("-> 正在从文件加载 MyAssembly.dll。");
  Assembly a = Assembly.Load("MyAssembly");

  // 获取 HelloWorld 类型。
  Type hello = a.GetType("MyAssembly.HelloWorld");

  // 创建 HelloWorld 对象并调用正确的构造函数。
  Console.Write("-> 输入要传递给 HelloWorld 类的消息：");
  string msg = Console.ReadLine();
  object[] ctorArgs = new object[1];
  ctorArgs[0] = msg;
  object obj = Activator.CreateInstance(hello, ctorArgs);

  // 调用 SayHello 并显示返回的字符串。
  Console.WriteLine("-> 通过后期绑定调用 SayHello()。");
  MethodInfo mi = hello.GetMethod("SayHello");
  mi.Invoke(obj, null);

  // 调用方法。
  mi = hello.GetMethod("GetMsg");
  Console.WriteLine(mi.Invoke(obj, null));
}
```

实际上，你刚刚创建了一个能够在运行时创建和执行 .NET 程序集的 .NET 程序集！至此，我们对 CIL 和动态程序集角色的探讨就结束了。我希望本章加深了你对 .NET 类型系统、CIL 的语法和语义，以及 C# 编译器在编译时如何处理代码的理解。

![Image](img/image01664.jpeg) **源代码** `DynamicAsmBuilder` 项目包含在第 18 章子目录中。

## 总结

本章概述了 CIL 的语法和语义。与 C# 等更高级的托管语言不同，CIL 不仅仅定义了一组关键字，还提供了指令（用于定义程序集及其类型的结构）、属性（进一步限定给定指令）和操作码（用于实现类型成员）。

你了解了一些以 CIL 为中心的编程工具，并学习了如何使用往返工程用新的 CIL 指令更改 .NET 程序集的内容。之后，你花时间学习了如何建立当前（及引用的）程序集、命名空间、类型和成员。最后，我以一个简单的示例结束，该示例仅使用 CIL、命令行工具和一些手动操作构建了一个 .NET 代码库和可执行文件。

最后，你初步了解了创建*动态程序集*的过程。使用 `System.Reflection.Emit` 命名空间，可以在运行时在内存中定义一个 .NET 程序集。正如你亲眼所见，使用这个特定的 API 需要你对 CIL 代码的语义有相当详细的了解。虽然构建动态程序集的需求对于大多数 .NET 应用程序来说肯定不是常见任务，但对于那些需要构建支持工具和其他编程实用程序的人来说，它可能非常有用。

---

# 第六部分

![image](img/image01666.jpeg)

## 介绍 .NET 基类库

### 第 19 章

![image](img/image01666.jpeg)

## 多线程、并行和异步编程

没有人喜欢使用一个执行时反应迟钝的应用程序。此外，没有人喜欢在应用程序中启动一个任务（可能是通过单击工具栏项启动的）而阻止程序的其他部分尽可能快地响应。在 .NET 发布之前，构建具有执行多个任务能力的应用程序通常需要编写使用 Windows 线程 API 的复杂 C++ 代码。值得庆幸的是，.NET 平台提供了多种方式让你构建能够在独特的执行路径上执行复杂操作的软件，而且痛点要少得多。

本章首先定义了“多线程应用程序”的整体性质。接下来，你将重新审视 .NET 委托类型，以研究其对*异步方法调用*的内在支持。正如你将看到的，这种技术允许你在辅助执行线程上调用方法，而无需手动创建或配置线程本身。

接下来，你将介绍自 .NET 1.0 以来就提供的原始线程命名空间，特别是 `System.Threading`。在这里，你将研究许多类型（`Thread`、`ThreadStart` 等），这些类型允许你显式创建额外的执行线程并同步你的共享资源，这有助于确保多个线程能够以非易失的方式共享数据。



本章剩余部分将探讨 .NET 开发者可用于构建多线程软件的三种较新技术，具体包括任务并行库（TPL）、并行 LINQ（PLINQ）以及 C# 中新增的内置异步关键字（`async` 和 `await`）。你将看到，这些特性可以极大地简化构建响应式多线程软件应用程序的方式。

## 进程/AppDomain/上下文/线程的关系

在第 17 章中，*线程*被定义为可执行应用程序内的一条执行路径。虽然许多 .NET 应用程序可以愉快且高效地运行在单线程环境中，但程序集的主线程（由 CLR 在 `Main()` 执行时创建）可以在任何时候创建辅助执行线程来执行额外的工作单元。通过创建额外的线程，你可以构建更具响应性的应用程序（但在单核机器上不一定执行得更快）。

`System.Threading` 命名空间随 .NET 1.0 发布，它提供了一种构建多线程应用程序的方法。`Thread` 类可能是核心类型，因为它代表一个给定的线程。如果你想以编程方式获取当前正在执行某个成员的线程的引用，只需调用静态的 `Thread.CurrentThread` 属性，如下所示：

```
static void ExtractExecutingThread()
{
  // Get the thread currently
  // executing this method.
  Thread currThread = Thread.CurrentThread;
}
```

在 .NET 平台上，应用程序域和线程之间*并非*直接一一对应。事实上，一个给定的 `AppDomain` 在任何时候都可以有多个线程在其中执行。此外，特定的线程在其生命周期内并不局限于单个应用程序域。线程可以自由地跨越应用程序域边界，这取决于 Windows 操作系统线程调度器和 .NET CLR 的决定。

虽然活动线程可以在 `AppDomain` 边界之间移动，但一个给定的线程在任何时间点都只能在一个应用程序域内执行（换句话说，单个线程不可能同时在多个 `AppDomain` 中工作）。当你想要以编程方式访问托管当前线程的 `AppDomain` 时，可以调用静态的 `Thread.GetDomain()` 方法，如下所示：

```
static void ExtractAppDomainHostingThread()
{
  // Obtain the AppDomain hosting the current thread.
  AppDomain ad = Thread.GetDomain();
}
```

单个线程也可能在任意时刻被移入特定的上下文，并且可能根据 CLR 的意愿被重新定位到新的上下文中。当你想要获取线程当前正在执行的上下文时，可以使用静态的 `Thread.CurrentContext` 属性（它返回一个 `System.Runtime.Remoting.Contexts.Context` 对象），如下所示：

```
static void ExtractCurrentThreadContext()
{
  // Obtain the context under which the
  // current thread is operating.
  Context ctx = Thread.CurrentContext;
}
```

再次强调，CLR 是负责将线程移入（和移出）应用程序域和上下文的实体。作为 .NET 开发者，你通常可以愉快地忽略给定线程最终的去向（或者它何时被放入新的边界）。尽管如此，你还是应该了解获取这些底层原语的各种方式。

## 并发问题

多线程编程的众多“乐趣”（读作：痛苦之处）之一在于，你几乎无法控制底层操作系统或 CLR 如何使用其线程。例如，如果你编写了一段创建新执行线程的代码，你无法保证该线程会立即执行。相反，这样的代码只是指示操作系统/CLR 尽快执行该线程（通常是在线程调度器轮到它的时候）。

此外，鉴于线程可以根据 CLR 的要求在应用程序和上下文边界之间移动，你必须注意应用程序的哪些方面是*线程易变的*（例如，容易受到多线程访问的影响），以及哪些操作是*原子的*（线程易变操作是危险的！）。

为了说明这个问题，假设一个线程正在调用某个特定对象的方法。现在假设该线程被线程调度器指示暂停其活动，以允许另一个线程访问同一个对象的同一个方法。

如果原始线程尚未完全完成其操作，那么第二个进入的线程可能会看到一个处于部分修改状态的对象。此时，第二个线程基本上是在读取虚假数据，这必然会导致极其奇怪（且难以发现）的 bug，这些 bug 甚至更难以重现和调试。

另一方面，原子操作在多线程环境中总是安全的。遗憾的是，.NET 基类库中很少有保证是原子的操作。即使是给成员变量赋值这样的操作也不是原子的！除非 .NET Framework 4.6 SDK 文档明确说明某个操作是原子的，否则你必须假定它是线程易变的并采取预防措施。

## 线程同步的作用

至此，应该清楚多线程程序本身是相当不稳定的，因为众多线程可以（或多或少）同时对共享资源进行操作。为了保护应用程序的资源免受可能的破坏，.NET 开发者必须使用任意数量的线程同步原语（例如锁、监视器、`[Synchronization]` 属性或语言关键字支持）来控制执行线程之间的访问。

虽然 .NET 平台无法完全消除构建健壮多线程应用程序的困难，但该过程已大大简化。通过使用 `System.Threading` 命名空间中定义的类型、任务并行库（TPL）以及 C# 的 `async` 和 `await` 语言关键字，你可以以最小的麻烦来使用多个线程。

在深入探讨 `System.Threading` 命名空间、TPL 以及 C# 的 `async` 和 `await` 关键字之前，你将首先研究 .NET 委托类型如何用于以异步方式调用方法。虽然自 .NET 4.6 以来，新的 C# `async` 和 `await` 关键字确实为异步委托提供了一种更简单的替代方案，但了解如何使用这种方法与代码交互仍然很重要（相信我；生产环境中有大量代码使用异步委托）。

## .NET 委托简要回顾

回顾一下，.NET 委托本质上是一个类型安全、面向对象的函数指针。当你定义一个 .NET 委托类型时，C# 编译器会构建一个派生自 `System.MulticastDelegate`（而 `System.MulticastDelegate` 又派生自 `System.Delegate`）的密封类。这些基类为每个委托提供了维护一个方法地址列表的能力，所有这些方法都可以在以后被调用。考虑以下在第 10 章中首次定义的 `BinaryOp` 委托：

```
// A C# delegate type.
public delegate int BinaryOp(int x, int y);
```

根据其定义，`BinaryOp` 可以指向任何接受两个整数（按值传递）作为参数并返回一个整数的方法。编译后，定义的程序集现在包含一个完整的类定义，该类定义在构建项目时根据委托声明动态生成。对于 `BinaryOp`，这个类大致如下所示（以伪代码形式展示）：



```csharp
public sealed class BinaryOp : System.MulticastDelegate
{
  public BinaryOp(object target, uint functionAddress);
  public int Invoke(int x, int y);
  public IAsyncResult BeginInvoke(int x, int y,
    AsyncCallback cb, object state);
  public int EndInvoke(IAsyncResult result);
}
```

回顾一下，生成的 `Invoke()` 方法用于以同步方式调用委托对象所维护的方法。因此，调用线程（例如应用程序的主线程）会被强制等待，直到委托调用完成。另外请回顾，在 C# 中，`Invoke()` 方法无需在代码中直接调用，而是在使用“常规”方法调用语法时，由底层间接触发。

考虑以下控制台应用程序（`SyncDelegateReview`），它以同步（即阻塞）方式调用静态 `Add()` 方法（请确保在 C# 代码文件中导入 `System.Threading` 命名空间，因为你会调用 `Thread.Sleep()` 方法）：

```csharp
namespace SyncDelegateReview
{
  public delegate int BinaryOp(int x, int y);

  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** 同步委托回顾 *****");

      // 打印执行线程的 ID。
      Console.WriteLine("Main() 在线程 {0} 上被调用。",
        Thread.CurrentThread.ManagedThreadId);

      // 以同步方式调用 Add()。
      BinaryOp b = new BinaryOp(Add);

      // 也可以写成 b.Invoke(10, 10);
      int answer = b(10, 10);

      // 这些代码行在 Add() 方法完成之前不会执行。
      Console.WriteLine("在 Main() 中执行更多工作！");
      Console.WriteLine("10 + 10 等于 {0}。", answer);
      Console.ReadLine();
    }

    static int Add(int x, int y)
    {
      // 打印执行线程的 ID。
      Console.WriteLine("Add() 在线程 {0} 上被调用。",
        Thread.CurrentThread.ManagedThreadId);

      // 暂停以模拟耗时操作。
      Thread.Sleep(5000);
      return x + y;
    }
  }
}
```

在 `Add()` 方法中，你调用了静态 `Thread.Sleep()` 方法，将调用线程暂停大约五秒钟，以模拟一个耗时任务。由于你是以同步方式调用 `Add()` 方法，因此 `Main()` 方法要等到 `Add()` 方法完成后才会打印操作结果。

接下来请注意，`Main()` 方法通过 `Thread.CurrentThread` 获取当前线程的访问权限，并通过 `ManagedThreadId` 属性打印线程的 ID。同样的逻辑也出现在静态 `Add()` 方法中。正如你可能预料的，由于此应用程序中的所有工作完全由主线程执行，你会发现控制台显示的是相同的 ID 值。

```
***** 同步委托回顾 *****
Main() 在线程 1 上被调用。
Add() 在线程 1 上被调用。
在 Main() 中执行更多工作！
10 + 10 等于 20。

按任意键继续 . . .
```

运行此程序时，你会注意到在 `Main()` 中执行最后的 `Console.WriteLine()` 逻辑之前，会有五秒钟的延迟。尽管许多（如果不是大多数）方法都可以同步调用且不会产生不良影响，但 .NET 委托可以在必要时被指示以异步方式调用其方法。

![Image](img/image01664.jpeg) **源代码**  `SyncDelegateReview` 项目位于 `Chapter 19` 子目录中。

## 委托的异步特性

如果你不熟悉多线程编程，可能会好奇异步方法调用究竟是什么。毫无疑问，某些编程操作需要花费时间。尽管前面的 `Add()` 纯粹是示例性质的，但想象一下，你构建了一个单线程应用程序，它正在调用远程 Web 服务操作上的方法、调用执行长时间数据库查询的方法、下载大型文档，或者向外部文件写入 500 行文本。在执行这些操作时，应用程序可能会在一段时间内看起来像挂起了一样。在当前任务处理完毕之前，程序的所有其他方面（例如菜单激活、工具栏点击或控制台输出）都会被暂停（这可能会让用户感到恼火）。

因此，问题在于，如何告诉委托在另一个执行线程上调用方法，以模拟多个任务“同时”执行？好消息是，每个 .NET 委托类型都自动具备这种能力。更好的消息是，你*无需*直接深入 `System.Threading` 命名空间的细节就能做到这一点（尽管这些实体自然可以协同工作）。

### `BeginInvoke()` 和 `EndInvoke()` 方法

当 C# 编译器处理 `delegate` 关键字时，动态生成的类会定义两个名为 `BeginInvoke()` 和 `EndInvoke()` 的方法。根据 `BinaryOp` 委托的定义，这些方法的原型如下：

```csharp
public sealed class BinaryOp : System.MulticastDelegate
{
  ...
  // 用于异步调用方法。
  public IAsyncResult BeginInvoke(int x, int y,
    AsyncCallback cb, object state);

  // 用于获取被调用方法的返回值。
  public int EndInvoke(IAsyncResult result);
}
```

传入 `BeginInvoke()` 的第一组参数将基于 C# 委托的格式（对于 `BinaryOp` 来说是两个整数）。最后两个参数始终是 `System.AsyncCallback` 和 `System.Object`。稍后你将研究这些参数的作用；不过目前，我会为每个参数提供 `null`。另外请注意，`EndInvoke()` 的返回值是一个整数，基于 `BinaryOp` 的返回类型，而该方法的唯一参数始终是 `IAsyncResult` 类型。

### `System.IAsyncResult` 接口

`BeginInvoke()` 方法始终返回一个实现 `IAsyncResult` 接口的对象，而 `EndInvoke()` 需要一个 `IAsyncResult` 兼容类型作为其唯一参数。从 `BeginInvoke()` 返回的 `IAsyncResult` 兼容对象基本上是一种耦合机制，允许调用线程稍后通过 `EndInvoke()` 获取异步方法调用的结果。`IAsyncResult` 接口（定义在 `System` 命名空间中）的定义如下：

```csharp
public interface IAsyncResult
{
  object AsyncState { get; }
  WaitHandle AsyncWaitHandle { get; }
  bool CompletedSynchronously { get; }
  bool IsCompleted { get; }
}
```

在最简单的情况下，你可以避免直接调用这些成员。你只需缓存 `BeginInvoke()` 返回的 `IAsyncResult` 兼容对象，并在准备好获取方法调用结果时将其传递给 `EndInvoke()`。正如你将看到的，当你想要“更深入地参与”获取方法返回值的过程时，可以调用 `IAsyncResult` 兼容对象的成员。

![Image](img/image01664.jpeg) **注意**  如果你异步调用一个返回 `void` 的方法，你可以简单地“触发后即忘”。在这种情况下，你永远不需要缓存 `IAsyncResult` 兼容对象，也根本不需要调用 `EndInvoke()`（因为没有返回值需要检索）。

## 异步调用方法



为了指导`BinaryOp`委托异步调用`Add()`，你需要修改上一个项目中的逻辑（你可以自由地向现有项目添加代码；不过，在你的实验下载文件中，你会找到一个名为`AsyncDelegate`的新控制台应用程序项目）。按如下方式更新之前的`Main()`方法：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Async Delegate Invocation *****");

  // Print out the ID of the executing thread.
  Console.WriteLine("Main() invoked on thread {0}.",
    Thread.CurrentThread.ManagedThreadId);

  // Invoke Add() on a secondary thread.
  BinaryOp b = new BinaryOp(Add);
  IAsyncResult iftAR = b.BeginInvoke(10, 10, null, null);

  // Do other work on primary thread...
  Console.WriteLine("Doing more work in Main()!");

  // Obtain the result of the Add()
  // method when ready.
  int answer = b.EndInvoke(iftAR);
  Console.WriteLine("10 + 10 is {0}.", answer);
  Console.ReadLine();
}
```

如果你运行此应用程序，你会发现显示了两个唯一的线程 ID，因为当前`AppDomain`内确实有多个线程在工作：

```
***** Async Delegate Invocation *****
Main() invoked on thread 1.
Doing more work in Main()!
Add() invoked on thread 3.
10 + 10 is 20.
```

除了唯一的 ID 值之外，你还会在运行应用程序时注意到，`Doing more work in Main()!`消息会立即显示，而辅助线程则忙于处理自己的事务。

## 同步调用线程

如果你仔细思考`Main()`的当前实现，你可能会意识到，调用`BeginInvoke()`和`EndInvoke()`之间的时间间隔明显少于五秒。因此，一旦`Doing more work in Main()!`打印到控制台，调用线程就会被阻塞，并等待辅助线程完成，然后才能获取`Add()`方法的结果。因此，你实际上是在进行另一次*同步调用*。

```csharp
static void Main(string[] args)
{
...
  BinaryOp b = new BinaryOp(Add);

  // Once the next statement is processed,
  // the calling thread is now blocked until
  // BeginInvoke() completes.
  IAsyncResult iftAR = b.BeginInvoke(10, 10, null, null);

  // This call takes far less than five seconds!
  Console.WriteLine("Doing more work in Main()!");

  // Now we are waiting again for other thread to complete!
  int answer = b.EndInvoke(iftAR);
...
}
```

显然，如果调用线程在各种情况下都有可能被阻塞，那么异步委托就会失去其吸引力。为了允许调用线程发现异步调用的方法是否已完成其工作，`IAsyncResult`接口提供了`IsCompleted`属性。使用此成员，调用线程能够在调用`EndInvoke()`之前确定异步调用是否确实已完成。

如果方法尚未完成，`IsCompleted`返回`false`，调用线程可以自由地继续其工作。如果`IsCompleted`返回`true`，调用线程能够以“最小阻塞”的方式获取结果。思考一下对`Main()`方法的以下更新：

```csharp
static void Main(string[] args)
{
...
  BinaryOp b = new BinaryOp(Add);
  IAsyncResult iftAR = b.BeginInvoke(10, 10, null, null);

  // This message will keep printing until
  // the Add() method is finished.
  while(!iftAR.IsCompleted)
  {
    Console.WriteLine("Doing more work in Main()!");
    Thread.Sleep(1000);
  }
  // Now we know the Add() method is complete.
  int answer = b.EndInvoke(iftAR);
...
}
```

在这里，你进入一个循环，该循环将持续处理`Console.WriteLine()`语句，直到辅助线程完成。在此之后，你可以获取`Add()`方法的结果，并且完全知道该方法确实已完成。对于此特定应用程序的正常运行，`Thread.Sleep(1000)`的调用并非必需；然而，通过强制主线程在每次迭代中等待大约一秒钟，可以防止同一条消息打印数百次。以下是输出（你的输出可能略有不同，具体取决于机器的速度以及线程何时激活）：

```
***** Async Delegate Invocation *****
Main() invoked on thread 1.
Doing more work in Main()!
Add() invoked on thread 3.
Doing more work in Main()!
Doing more work in Main()!
Doing more work in Main()!
Doing more work in Main()!
Doing more work in Main()!
10 + 10 is 20.
```

除了`IsCompleted`属性之外，`IAsyncResult`接口还提供了`AsyncWaitHandle`属性，用于更灵活的等待逻辑。此属性返回一个`WaitHandle`类型的实例，该实例公开了一个名为`WaitOne()`的方法。`WaitHandle.WaitOne()`的好处是你可以指定最大等待时间。如果超过了指定的时间量，`WaitOne()`返回`false`。思考以下更新的`while`循环，它不再使用对`Thread.Sleep()`的调用：

```csharp
while (!iftAR.AsyncWaitHandle.WaitOne(1000, true))
{
  Console.WriteLine("Doing more work in Main()!");
}
```

虽然`IAsyncResult`的这些属性确实提供了一种同步调用线程的方法，但它们并不是最有效的方法。在许多方面，`IsCompleted`属性就像一个非常烦人的经理（或同学），他不停地问：“你完成了吗？” 幸运的是，委托提供了许多额外的（且更优雅的）技术来获取异步调用的方法的结果。

![Image](img/image01664.jpeg) **源代码** `AsyncDelegate`项目位于`Chapter 19`子目录中。

## `AsyncCallback`委托的作用

与其轮询委托以确定异步调用的方法是否已完成，更有效的方法是让辅助线程在任务完成时通知调用线程。当你想要启用此行为时，你需要提供一个`System.AsyncCallback`委托的实例作为`BeginInvoke()`的参数，到目前为止该参数一直是`null`。然而，当你确实提供了一个`AsyncCallback`对象时，委托会在异步调用完成时自动调用指定的方法。

![Image](img/image01664.jpeg) **注意** 回调方法将在辅助线程上调用，而不是在主线程上。这在图形用户界面（WPF 或 Windows Forms）中使用线程时具有重要意义，因为控件具有线程关联性，这意味着它们只能由创建它们的线程操作。在本章后面，在考察任务并行库（TPL）和 C#的`async`和`await`关键字时，你将看到一些从 GUI 操作线程的示例。

像任何委托一样，`AsyncCallback`只能调用与特定模式匹配的方法，在这种情况下，该方法接受`IAsyncResult`作为唯一参数并且不返回任何内容。

```csharp
// Targets of AsyncCallback must match the following pattern.
void MyAsyncCallbackMethod(IAsyncResult itfAR)
```



假设你有一个控制台应用程序项目（`AsyncCallbackDelegate`），它使用了`BinaryOp`委托。不过，这次你不会轮询委托来判断`Add()`方法是否已完成，而是定义一个名为`AddComplete()`的静态方法来接收异步调用完成的通知。此外，本示例使用了一个类级别的静态`bool`字段，用于让主线程在`Main()`中保持运行一个任务，直到辅助线程完成。

![Image](img/image01664.jpeg) **注意**：严格来说，本示例中使用这个布尔变量并不是线程安全的，因为有两个不同的线程可以访问它的值。在当前示例中这是允许的；但作为一条非常好的经验法则，你必须确保可以在多个线程之间共享的数据被锁定。你将在本章后面看到如何做到这一点。

```
namespace AsyncCallbackDelegate
{
  public delegate int BinaryOp(int x, int y);

  class Program
  {
    private static bool isDone = false;

    static void Main(string[] args)
    {
      Console.WriteLine("***** AsyncCallbackDelegate Example *****");
      Console.WriteLine("Main() invoked on thread {0}.",
        Thread.CurrentThread.ManagedThreadId);

      BinaryOp b = new BinaryOp(Add);
      IAsyncResult iftAR = b.BeginInvoke(10, 10,
        new AsyncCallback(AddComplete), null);

      // Assume other work is performed here...
      while (!isDone)
      {
        Thread.Sleep(1000);
        Console.WriteLine("Working....");
      }
      Console.ReadLine();
    }

    static int Add(int x, int y)
    {
      Console.WriteLine("Add() invoked on thread {0}.",
      Thread.CurrentThread.ManagedThreadId);
      Thread.Sleep(5000);
      return x + y;
    }

    static void AddComplete(IAsyncResult itfAR)
    {
      Console.WriteLine("AddComplete() invoked on thread {0}.",
        Thread.CurrentThread.ManagedThreadId);
      Console.WriteLine("Your addition is complete");
      isDone = true;
    }
  }
}
```

同样，当`Add()`方法完成时，`AsyncCallback`委托会调用静态的`AddComplete()`方法。如果运行这个程序，你可以确认是辅助线程在调用`AddComplete()`回调。

```
***** AsyncCallbackDelegate Example *****
Main() invoked on thread 1.
Add() invoked on thread 3.
Working....
Working....
Working....
Working....
Working....
AddComplete() invoked on thread 3.
Your addition is complete
```

与本章中的其他示例一样，你的输出可能略有不同。实际上，你可能会在加法完成后看到最后一次“Working...”输出。这只是`Main()`中强制的一秒延迟的副产品。

## `AsyncResult`类的作用

目前，`AddComplete()`方法并没有打印操作的实际结果（两个数相加）。原因是`AsyncCallback`委托的目标（本例中是`AddComplete()`）无法访问在`Main()`作用域中创建的原始`BinaryOp`委托，因此你无法从`AddComplete()`内部调用`EndInvoke()`！

虽然你可以简单地将`BinaryOp`变量声明为类中的静态成员变量，以便两个方法都能访问同一个对象，但更优雅的解决方案是使用传入的`IAsyncResult`参数。

传入`AsyncCallback`委托目标的`IAsyncResult`参数实际上是`AsyncResult`类（注意没有`I`前缀）的一个实例，该类定义在`System.Runtime.Remoting.Messaging`命名空间中。`AsyncDelegate`属性返回对在其他地方创建的原始异步委托的引用。

因此，如果你想获取在`Main()`中分配的`BinaryOp`委托对象的引用，只需将`AsyncDelegate`属性返回的`System.Object`强制转换为`BinaryOp`类型。此时，你就可以按预期触发`EndInvoke()`。

```
// Don’t forget to import
// System.Runtime.Remoting.Messaging!
static void AddComplete(IAsyncResult itfAR)
{
  Console.WriteLine("AddComplete() invoked on thread {0}.",
    Thread.CurrentThread.ManagedThreadId);
  Console.WriteLine("Your addition is complete");

  // Now get the result.
  AsyncResult ar = (AsyncResult)itfAR;
  BinaryOp b = (BinaryOp)ar.AsyncDelegate;
  Console.WriteLine("10 + 10 is {0}.", b.EndInvoke(itfAR));
  isDone = true;
}
```

## 传递和接收自定义状态数据

关于异步委托，你需要了解的最后一个方面是`BeginInvoke()`方法的最后一个参数（到目前为止一直是`null`）。这个参数允许你从主线程向回调方法传递额外的状态信息。由于这个参数的原型是`System.Object`，你可以传递任何类型的数据，只要回调方法知道期望的是什么。为了演示，假设主线程想向`AddComplete()`方法传递一条自定义文本消息，如下所示：

```
static void Main(string[] args)
{
...
  IAsyncResult iftAR = b.BeginInvoke(10, 10,
    new AsyncCallback(AddComplete),
    "Main() thanks you for adding these numbers.");
...
}
```

要在`AddComplete()`的作用域内获取这些数据，请使用传入的`IAsyncResult`参数的`AsyncState`属性。请注意，需要进行显式强制转换；因此，主线程和辅助线程必须就`AsyncState`返回的底层类型达成一致。

```
static void AddComplete(IAsyncResult itfAR)
{
...
  // Retrieve the informational object and cast it to string.
  string msg = (string)itfAR.AsyncState;
  Console.WriteLine(msg);
  isDone = true;
}
```

以下是最终迭代的输出：

```
***** AsyncCallbackDelegate Example *****
Main() invoked on thread 1.
Add() invoked on thread 3.
Working....
Working....
Working....
Working....
Working....
AddComplete() invoked on thread 3.
Your addition is complete
10 + 10 is 20.
Main() thanks you for adding these numbers.
```

现在你已经了解了如何使用 .NET 委托自动派生一个辅助线程来执行异步方法调用，接下来你可以将注意力转向使用`System.Threading`命名空间直接与线程交互。回想一下，这个命名空间是自 1.0 版本以来就存在的原始 .NET 线程 API。

![Image](img/image01664.jpeg) **源代码** `AsyncCallbackDelegate`项目位于`Chapter 19`子目录中。

## `System.Threading`命名空间

在 .NET 平台上，`System.Threading`命名空间提供了许多类型，用于直接构建多线程应用程序。除了提供允许你与特定 CLR 线程交互的类型外，该命名空间还定义了允许访问 CLR 维护的线程池的类型、一个简单的（非 GUI 的）`Timer`类，以及许多用于提供对共享资源的同步访问的类型。表 19-1 列出了该命名空间的一些重要成员。（请务必查阅 .NET Framework 4.6 SDK 文档以获取完整详细信息。）

表 19-1. `System.Threading`命名空间的核心类型



| 类型 | 含义 |
| --- | --- |
| `Interlocked` | 此类型为多个线程共享的变量提供原子操作。 |
| `Monitor` | 此类型通过使用锁和等待/信号来提供线程对象的同步。C# 的 `lock` 关键字在底层使用了 `Monitor` 对象。 |
| `Mutex` | 此同步基元可用于应用程序域边界之间的同步。 |
| `ParameterizedThreadStart` | 此委托允许线程调用接受任意数量参数的方法。 |
| `Semaphore` | 此类型允许你限制可同时访问某个资源或特定类型资源的线程数量。 |
| `Thread` | 此类型表示在 CLR 中执行的线程。使用此类型，你可以在原始 AppDomain 中生成额外的线程。 |
| `ThreadPool` | 此类型允许你在给定进程中与 CLR 维护的线程池进行交互。 |
| `ThreadPriority` | 此枚举表示线程的优先级级别（`Highest`、`Normal` 等）。 |
| `ThreadStart` | 此委托用于指定给定线程要调用的方法。与 `ParameterizedThreadStart` 委托不同，`ThreadStart` 的目标必须始终具有相同的原型。 |
| `ThreadState` | 此枚举指定线程可能采用的有效状态（`Running`、`Aborted` 等）。 |
| `Timer` | 此类型提供了一种按指定时间间隔执行方法的机制。 |
| `TimerCallback` | 此委托类型与 `Timer` 类型结合使用。 |

## System.Threading.Thread 类

`System.Threading` 命名空间中最原始的类型是 `Thread`。此类表示特定 AppDomain 内给定执行路径的面向对象包装器。此类型还定义了许多方法（包括静态方法和实例方法），允许你在当前 AppDomain 中创建新线程，以及挂起、停止和销毁特定线程。请考虑 表 19-2 中核心静态成员的列表。

表 19-2. Thread 类型的关键静态成员

| 静态成员 | 含义 |
| --- | --- |
| `CurrentContext` | 此只读属性返回线程当前运行的上下文。 |
| `CurrentThread` | 此只读属性返回对当前正在运行的线程的引用。 |
| `GetDomain()` `GetDomainID()` | 这些方法返回对当前 AppDomain 的引用，或当前线程所在域的 ID。 |
| `Sleep()` | 此方法将当前线程挂起指定的时间。 |

`Thread` 类还支持多个实例级成员，其中一些如 表 19-3 所示。

表 19-3. Thread 类型的选定实例级成员

| 实例级成员 | 含义 |
| --- | --- |
| `IsAlive` | 返回一个布尔值，指示此线程是否已启动（且尚未终止或中止）。 |
| `IsBackground` | 获取或设置一个值，指示此线程是否为“后台线程”（稍后将详细介绍）。 |
| `Name` | 允许你为线程设置一个友好的文本名称。 |
| `Priority` | 获取或设置线程的优先级，其值可来自 `ThreadPriority` 枚举。 |
| `ThreadState` | 获取此线程的状态，其值可来自 `ThreadState` 枚举。 |
| `Abort()` | 指示 CLR 尽快终止线程。 |
| `Interrupt()` | 中断（例如，唤醒）当前线程的适当等待期。 |
| `Join()` | 阻塞调用线程，直到指定线程（调用 `Join()` 的线程）退出。 |
| `Resume()` | 恢复先前已挂起的线程。 |
| `Start()` | 指示 CLR 尽快执行线程。 |
| `Suspend()` | 挂起线程。如果线程已挂起，则调用 `Suspend()` 无效。 |



![Image](img/image01664.jpeg) **注意** 中止或挂起活动线程通常被认为是不好的做法。当你这样做时，线程在被干扰或终止时有可能（无论多小）"泄漏"其工作负载。

## 获取当前执行线程的统计信息

回想一下，可执行程序集的入口点（即 `Main()` 方法）在主执行线程上运行。为了说明 `Thread` 类型的基本用法，假设你有一个名为 `ThreadStats` 的新控制台应用程序项目。如你所知，静态的 `Thread.CurrentThread` 属性会检索一个代表当前正在执行线程的 `Thread` 对象。一旦获取了当前线程，你就可以打印出各种统计信息，如下所示：

```
// 确保导入 System.Threading 命名空间。
static void Main(string[] args)
{
  Console.WriteLine("***** 主线程统计信息 *****\n");

  // 获取并命名当前线程。
  Thread primaryThread = Thread.CurrentThread;
  primaryThread.Name = "ThePrimaryThread";

  // 显示宿主 AppDomain/Context 的详细信息。
  Console.WriteLine("当前 AppDomain 的名称: {0}",
    Thread.GetDomain().FriendlyName);
  Console.WriteLine("当前 Context 的 ID: {0}",
    Thread.CurrentContext.ContextID);

  // 打印关于此线程的一些统计信息。
  Console.WriteLine("线程名称: {0}",
    primaryThread.Name);
  Console.WriteLine("线程是否已启动?: {0}",
    primaryThread.IsAlive);
  Console.WriteLine("优先级级别: {0}",
    primaryThread.Priority);
  Console.WriteLine("线程状态: {0}",
    primaryThread.ThreadState);
  Console.ReadLine();
}
```

以下是当前输出：

```
***** 主线程统计信息 *****
当前 AppDomain 的名称: ThreadStats.exe
当前 Context 的 ID: 0
线程名称: ThePrimaryThread
线程是否已启动?: True
优先级级别: Normal
线程状态: Running
```

### Name 属性

虽然这段代码或多或少是不言自明的，但请注意 `Thread` 类支持一个名为 `Name` 的属性。如果你不设置此值，`Name` 将返回一个空 `string`。然而，一旦你为给定的 `Thread` 对象分配了一个友好的字符串名称，就可以大大简化调试工作。如果你使用的是 Visual Studio，可以在调试会话期间访问"线程"窗口（选择"调试"![image](img/image01665.jpeg)"窗口"![image](img/image01665.jpeg)"线程"）。如图 19-1 所示，你可以快速识别要诊断的线程。

![9781484213339_Fig19-01.jpg](img/image01782.jpeg)

图 19-1. 使用 Visual Studio 调试线程

### Priority 属性

接下来，请注意 `Thread` 类型定义了一个名为 `Priority` 的属性。默认情况下，所有线程的优先级级别都是 `Normal`。但是，你可以在线程生命周期的任何时刻使用 `ThreadPriority` 属性和相关的 `System.Threading.ThreadPriority` 枚举来更改它，如下所示：

```
public enum ThreadPriority
{
  Lowest,
  BelowNormal,
  Normal, // 默认值。
  AboveNormal,
  Highest
}
```

如果你将线程的优先级级别设置为默认值（`ThreadPriority.Normal`）以外的值，请理解你无法直接控制线程调度器何时在线程之间切换。实际上，线程的优先级级别向 CLR 提供了关于线程活动重要性的提示。因此，值为 `ThreadPriority.Highest` 的线程并不一定保证被赋予最高优先级。

同样，如果线程调度器正忙于处理某个任务（例如，同步对象、切换线程或移动线程），优先级级别很可能会相应改变。但是，在所有条件相同的情况下，CLR 会读取这些值并指示线程调度器如何最佳地分配时间片。具有相同线程优先级的线程应该获得相同的时间来执行其工作。

在大多数情况下，你很少（如果有的话）需要直接更改线程的优先级级别。理论上，可以提高一组线程的优先级级别，从而阻止较低优先级的线程以所需级别执行（因此要谨慎使用）。

![Image](img/image01664.jpeg) **源代码** `ThreadStats` 项目位于第 19 章子目录中。

## 手动创建辅助线程

当你想要以编程方式创建额外的线程来执行某些工作单元时，在使用 `System.Threading` 命名空间的类型时，请遵循以下可预测的流程：

1.  创建一个方法作为新线程的入口点。
2.  创建一个新的 `ParameterizedThreadStart`（或 `ThreadStart`）委托，将步骤 1 中定义的方法的地址传递给构造函数。
3.  创建一个 `Thread` 对象，将 `ParameterizedThreadStart/ThreadStart` 委托作为构造函数参数传递。
4.  建立任何初始线程特征（名称、优先级等）。
5.  调用 `Thread.Start()` 方法。这会尽快在步骤 2 创建的委托所引用的方法处启动线程。

如步骤 2 所述，你可以使用两种不同的委托类型来"指向"辅助线程将要执行的方法。`ThreadStart` 委托可以指向任何不带参数且不返回任何值的方法。当方法设计为在后台简单运行而无需进一步交互时，此委托非常有用。

`ThreadStart` 的明显限制是你无法传入参数进行处理。然而，`ParameterizedThreadStart` 委托类型允许一个类型为 `System.Object` 的单个参数。鉴于任何东西都可以表示为 `System.Object`，你可以通过自定义类或结构传入任意数量的参数。但请注意，`ParameterizedThreadStart` 委托只能指向返回 `void` 的方法。

### 使用 ThreadStart 委托

为了说明构建多线程应用程序的过程（并演示这样做的好处），假设你有一个控制台应用程序项目（`SimpleMultiThreadApp`），它允许最终用户选择应用程序是使用单个主线程执行其任务，还是使用两个独立的执行线程来分担其工作负载。

假设你已经导入了 `System.Threading` 命名空间，第一步是定义一个方法来执行（可能的）辅助线程的工作。为了专注于构建多线程程序的机制，此方法将简单地向控制台窗口打印一系列数字，每次循环暂停大约两秒钟。以下是 `Printer` 类的完整定义：

```
public class Printer
{
  public void PrintNumbers()
  {
    // 显示线程信息。
    Console.WriteLine("-> {0} 正在执行 PrintNumbers()",
      Thread.CurrentThread.Name);

    // 打印数字。
    Console.Write("你的数字: ");
    for(int i = 0; i < 10; i++)
    {
      Console.Write("{0}, ", i);
      Thread.Sleep(2000);
    }
    Console.WriteLine();
  }
}
```

现在，在 `Main()` 中，你将首先提示用户确定是使用一个线程还是两个线程来执行应用程序的工作。如果用户请求单个线程，你将简单地在主线程中调用 `PrintNumbers()` 方法。但是，如果用户指定两个线程，你将创建一个指向 `PrintNumbers()` 的 `ThreadStart` 委托，将此委托对象传递给新 `Thread` 对象的构造函数，并调用 `Start()` 来通知 CLR 此线程已准备好进行处理。

首先，设置对 `System.Windows.Forms.dll` 程序集的引用（并导入 `System.Windows.Forms` 命名空间），并在 `Main()` 中使用 `MessageBox.Show()` 显示一条消息（运行程序后你就会明白这样做的意义）。以下是 `Main()` 的完整实现：



```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 神奇的线程应用 *****\n");
  Console.Write("你想要 [1] 个还是 [2] 个线程？ ");
  string threadCount = Console.ReadLine();

  // 命名当前线程。
  Thread primaryThread = Thread.CurrentThread;
  primaryThread.Name = "主线程";

  // 显示线程信息。
  Console.WriteLine("-> {0} 正在执行 Main()",
    Thread.CurrentThread.Name);

  // 创建工作类。
  Printer p = new Printer();

  switch(threadCount)
  {
    case "2":
      // 现在创建线程。
      Thread backgroundThread =
        new Thread(new ThreadStart(p.PrintNumbers));
      backgroundThread.Name = "辅助线程";
      backgroundThread.Start();
      break;
    case "1":
      p.PrintNumbers();
      break;
    default:
      Console.WriteLine("我不知道你想要什么……给你 1 个线程。");
      goto case "1";
  }
  // 做一些额外的工作。
  MessageBox.Show("我很忙！", "在主线程上工作...");
  Console.ReadLine();
}
```

现在，如果你用单个线程运行这个程序，你会发现最终的消息框要等到所有数字序列打印到控制台后才会显示。由于你在每个数字打印后显式暂停大约两秒钟，这会导致最终用户体验不佳。然而，如果你选择两个线程，消息框会立即显示，因为有一个独立的 `Thread` 对象负责将数字打印到控制台。

![Image](img/image01664.jpeg) **源代码** `SimpleMultiThreadApp` 项目包含在 `第 19 章` 子目录中。

## 使用 `ParameterizedThreadStart` 委托

回想一下，`ThreadStart` 委托只能指向返回 `void` 且不带参数的方法。虽然这在某些情况下可能适用，但如果你想将数据传递给在辅助线程上执行的方法，则需要使用 `ParameterizedThreadStart` 委托类型。为了说明这一点，让我们重新创建本章前面创建的 `AsyncCallbackDelegate` 项目的逻辑，这次使用 `ParameterizedThreadStart` 委托类型。

首先，创建一个名为 `AddWithThreads` 的新控制台应用程序项目，并导入 `System.Threading` 命名空间。现在，鉴于 `ParameterizedThreadStart` 可以指向任何接受 `System.Object` 参数的方法，你将创建一个包含要相加数字的自定义类型，如下所示：

```csharp
class AddParams
{
  public int a, b;

  public AddParams(int numb1, int numb2)
  {
    a = numb1;
    b = numb2;
  }
}
```

接下来，在 `Program` 类中创建一个静态方法，该方法将接受一个 `AddParams` 参数并打印两个数字的和，如下所示：

```csharp
static void Add(object data)
{
  if (data is AddParams)
  {
    Console.WriteLine("Add() 中线程的 ID：{0}",
      Thread.CurrentThread.ManagedThreadId);

    AddParams ap = (AddParams)data;
    Console.WriteLine("{0} + {1} = {2}",
      ap.a, ap.b, ap.a + ap.b);
  }
}
```

`Main()` 中的代码很简单。只需使用 `ParameterizedThreadStart` 而不是 `ThreadStart`，如下所示：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 使用线程对象进行加法 *****");
  Console.WriteLine("Main() 中线程的 ID：{0}",
    Thread.CurrentThread.ManagedThreadId);

  // 创建一个 AddParams 对象以传递给辅助线程。
  AddParams ap = new AddParams(10, 10);
  Thread t = new Thread(new ParameterizedThreadStart(Add));
  t.Start(ap);

  // 强制等待以让其他线程完成。
  Thread.Sleep(5);

  Console.ReadLine();
}
```

## `AutoResetEvent` 类

在前几个示例中，你使用了一些粗略的方法来通知主线程等待辅助线程完成。在检查异步委托时，你使用了一个简单的 `bool` 变量作为切换标志；然而，这不是推荐的解决方案，因为两个线程可以访问同一个数据点，这可能导致数据损坏。一个更安全但仍然不理想的替代方案是调用 `Thread.Sleep()` 一段固定的时间。这里的问题是你不想等待超过必要的时间。

强制一个线程等待另一个线程完成的一种简单且线程安全的方法是使用 `AutoResetEvent` 类。在需要等待的线程（例如 `Main()` 方法）中，创建此类的一个实例，并向构造函数传递 `false` 以表示你尚未收到通知。然后，在你愿意等待的地方，调用 `WaitOne()` 方法。以下是对 `Program` 类的更新，它将使用一个静态级别的 `AutoResetEvent` 成员变量来实现这一点：

```csharp
class Program
{
  private static AutoResetEvent waitHandle = new AutoResetEvent(false);

  static void Main(string[] args)
  {
    Console.WriteLine("***** 使用线程对象进行加法 *****");
    Console.WriteLine("Main() 中线程的 ID：{0}",
      Thread.CurrentThread.ManagedThreadId);
    AddParams ap = new AddParams(10, 10);
    Thread t = new Thread(new ParameterizedThreadStart(Add));
    t.Start(ap);

    // 在此处等待，直到收到通知！
    waitHandle.WaitOne();
    Console.WriteLine("其他线程已完成！");

    Console.ReadLine();
  }
  ...
}
```

当其他线程完成其工作负载时，它将在 `AutoResetEvent` 类型的同一实例上调用 `Set()` 方法。

```csharp
static void Add(object data)
{
  if (data is AddParams)
  {
    Console.WriteLine("Add() 中线程的 ID：{0}",
      Thread.CurrentThread.ManagedThreadId);

    AddParams ap = (AddParams)data;
    Console.WriteLine("{0} + {1} = {2}",
      ap.a, ap.b, ap.a + ap.b);

    // 告诉其他线程我们已完成。
    waitHandle.Set();
  }
}
```

![Image](img/image01664.jpeg) **源代码** `AddWithThreads` 项目包含在 `第 19 章` 子目录中。

## 前台线程和后台线程

既然你已经了解了如何使用 `System.Threading` 命名空间以编程方式创建新的执行线程，让我们正式区分一下*前台线程*和*后台线程*。

*   *前台线程*能够阻止当前应用程序终止。CLR 不会关闭应用程序（即卸载宿主 AppDomain），直到所有前台线程都已结束。
*   *后台线程*（有时称为*守护线程*）被 CLR 视为可随时忽略的可丢弃执行路径（即使它们正在处理某个工作单元）。因此，如果所有前台线程都已终止，那么当应用程序域卸载时，任何和所有后台线程都会被自动终止。

需要注意的是，前台线程和后台线程*并不*等同于主线程和工作线程。默认情况下，你通过 `Thread.Start()` 方法创建的每个线程都自动是一个前台线程。再次强调，这意味着 AppDomain 不会卸载，直到所有执行线程都完成其工作单元。在大多数情况下，这正是你所需的行为。

然而，为了讨论起见，假设你想在应该表现为后台线程的辅助线程上调用 `Printer.PrintNumbers()`。再次强调，这意味着 `Thread` 类型指向的方法（通过 `ThreadStart` 或 `ParameterizedThreadStart` 委托）应该能够在所有前台线程完成其工作后安全地停止。配置这样一个线程只需将 `IsBackground` 属性设置为 `true`，如下所示：


```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 后台线程 *****\n");
  Printer p = new Printer();
  Thread bgroundThread =
    new Thread(new ThreadStart(p.PrintNumbers));

// 现在这是一个后台线程。
  bgroundThread.IsBackground = true;
  bgroundThread.Start();
}
```

请注意，这个 `Main()` 方法*没有*调用 `Console.ReadLine()` 来强制控制台保持可见，直到你按下回车键。因此，当你运行应用程序时，它会立即关闭，因为 `Thread` 对象已被配置为后台线程。由于 `Main()` 方法触发了主*前台*线程的创建，一旦 `Main()` 中的逻辑执行完毕，`AppDomain` 就会在辅助线程完成其工作之前卸载。

但是，如果你注释掉设置 `IsBackground` 属性的那一行，你会发现每个数字都会打印到控制台，因为所有前台线程必须完成其工作后，`AppDomain` 才会从宿主进程中卸载。

在大多数情况下，当所讨论的工作线程正在执行一个非关键任务，且该任务在程序的主要任务完成后不再需要时，将线程配置为后台类型会很有帮助。例如，你可以构建一个应用程序，每隔几分钟轮询电子邮件服务器以获取新邮件、更新当前天气状况或执行其他非关键任务。

## 并发问题

在构建多线程应用程序时，你的程序需要确保任何共享数据都能免受多个线程更改其值的可能性影响。由于 `AppDomain` 中的所有线程都可以并发访问应用程序的共享数据，想象一下如果多个线程同时访问同一数据点会发生什么。由于线程调度器会随机强制线程暂停其工作，如果线程 A 在完全完成其工作之前被踢出，会发生什么？线程 B 现在正在读取不稳定的数据。

为了说明并发问题，让我们再构建一个名为 `MultiThreadedPrinting` 的控制台应用程序项目。这个应用程序将再次使用之前创建的 `Printer` 类，但这次 `PrintNumbers()` 方法将强制当前线程暂停一段随机生成的时间。

```csharp
public class Printer
{
  public void PrintNumbers()
  {
...
    for (int i = 0; i < 10; i++)
    {
      // 让线程休眠一段随机时间。
      Random r = new Random();
      Thread.Sleep(1000 * r.Next(5));
      Console.Write("{0}, ", i);
    }
    Console.WriteLine();
  }
}
```

`Main()` 方法负责创建一个包含十个（唯一命名的）`Thread` 对象的数组，每个对象都在调用 `Printer` 对象的*同一个实例*上的方法，如下所示：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 同步线程 *****\n");

Printer p = new Printer();

// 创建 10 个线程，全部指向同一个对象上的同一个方法。
    Thread[] threads = new Thread[10];
    for (int i = 0; i < 10; i++)
    {
      threads[i] =
        new Thread(new ThreadStart(p.PrintNumbers));
      threads[i].Name = string.Format("工作线程 #{0}", i);
    }
    // 现在启动每个线程。
    foreach (Thread t in threads)
      t.Start();
    Console.ReadLine();
  }
}
```

在查看一些测试运行之前，让我们回顾一下问题。此 `AppDomain` 中的主线程通过生成十个辅助工作线程开始其生命周期。每个工作线程被告知在*同一个* `Printer` 实例上调用 `PrintNumbers()` 方法。由于你没有采取任何预防措施来锁定此对象的共享资源（控制台），因此当前线程很有可能在 `PrintNumbers()` 方法能够打印完整结果之前被踢出。因为你不知道这种情况何时（或是否）会发生，所以你必然会得到不可预测的结果。例如，你可能会看到如下所示的输出：

```
***** 同步线程 *****

-> 工作线程 #1 正在执行 PrintNumbers()
你的数字: -> 工作线程 #0 正在执行 PrintNumbers()
-> 工作线程 #2 正在执行 PrintNumbers()
你的数字: -> 工作线程 #3 正在执行 PrintNumbers()
你的数字: -> 工作线程 #4 正在执行 PrintNumbers()
你的数字: -> 工作线程 #6 正在执行 PrintNumbers()
你的数字: -> 工作线程 #7 正在执行 PrintNumbers()
你的数字: -> 工作线程 #8 正在执行 PrintNumbers()
你的数字: -> 工作线程 #9 正在执行 PrintNumbers()
你的数字: 你的数字: -> 工作线程 #5 正在执行 PrintNumbers()
你的数字: 0, 0, 0, 0, 1, 0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3, 2, 1, 0, 0, 4, 3,
4, 1, 2, 4, 5, 5, 5, 6, 6, 6, 2, 7, 7, 7, 3, 4, 0, 8, 4, 5, 1, 5, 8, 8, 9,
2, 6, 1, 0, 9, 1,
6, 2, 7, 9,
2, 1, 7, 8, 3, 2, 3, 3, 9,
8, 4, 4, 5, 9,
4, 3, 5, 5, 6, 3, 6, 7, 4, 7, 6, 8, 7, 4, 8, 5, 5, 6, 6, 8, 7, 7, 9,
8, 9,
8, 9,
9,
9,
```

现在再运行几次应用程序。这是另一种可能性（你的结果肯定会不同）：

```
***** 同步线程 *****
-> 工作线程 #0 正在执行 PrintNumbers()
-> 工作线程 #1 正在执行 PrintNumbers()
-> 工作线程 #2 正在执行 PrintNumbers()
你的数字: -> 工作线程 #4 正在执行 PrintNumbers()
你的数字: -> 工作线程 #5 正在执行 PrintNumbers()
你的数字: 你的数字: -> 工作线程 #6 正在执行 PrintNumbers()
你的数字: -> 工作线程 #7 正在执行 PrintNumbers()
你的数字: 你的数字: -> 工作线程 #8 正在执行 PrintNumbers()
你的数字: -> 工作线程 #9 正在执行 PrintNumbers()
你的数字: -> 工作线程 #3 正在执行 PrintNumbers()
你的数字: 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2,
2, 2, 2, 2, 2, 2, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4, 4,
 4, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 7, 7, 7, 7, 7, 7
, 7, 7, 7, 7, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 9,
9,
9,
9,
9,
9,
9,
9,
9,
9,
```

![Image](img/image01664.jpeg) **注意** 如果你无法生成不可预测的输出，请将线程数从 10 增加到 100（例如），或者在程序中引入另一个对 `Thread.Sleep()` 的调用。最终，你会遇到并发问题。

这里显然存在一些问题。当每个线程告诉 `Printer` 打印数字数据时，线程调度器正在后台愉快地交换线程。结果是输出不一致。你需要一种方法来以编程方式强制对共享资源进行同步访问。正如你所猜测的，`System.Threading` 命名空间提供了许多以同步为中心的类型。C# 编程语言还提供了一个特定的关键字，专门用于在多线程应用程序中同步共享数据。

## 使用 C# lock 关键字进行同步
```


同步访问共享资源的第一种技术是 C# 的 `lock` 关键字。该关键字允许你定义一个必须在线程间同步的语句范围。通过这种方式，进入的线程无法中断当前线程，从而防止其完成工作。`lock` 关键字要求你指定一个*令牌*（一个对象引用），线程必须获取该令牌才能进入锁范围。当你试图锁定一个*私有*实例级方法时，你可以简单地传入对当前类型的引用，如下所示：

```
private void SomePrivateMethod()
{
  // Use the current object as the thread token.
  lock(this)
  {
    // All code within this scope is thread safe.
  }
}
```

然而，如果你要锁定*公共*成员中的一段代码，更安全（且是最佳实践）的做法是声明一个私有的 `object` 成员变量作为锁令牌，如下所示：

```
public class Printer
{
  // Lock token.
  private object threadLock = new object();

public void PrintNumbers()
  {
    // Use the lock token.
    lock (threadLock)
    {
      ...
    }
  }
}
```

无论如何，如果你检查 `PrintNumbers()` 方法，你会发现线程争相访问的共享资源是控制台窗口。因此，如果你将与 `Console` 类型的所有交互都限定在锁范围内，如下所示：

```
public void PrintNumbers()
{
  // Use the private object lock token.
  lock (threadLock)
  {
    // Display Thread info.
    Console.WriteLine("-> {0} is executing PrintNumbers()",
      Thread.CurrentThread.Name);
    // Print out numbers.
    Console.Write("Your numbers: ");
    for (int i = 0; i < 10; i++)
    {
      Random r = new Random();
      Thread.Sleep(1000 * r.Next(5));
      Console.Write("{0}, ", i);
    }
    Console.WriteLine();
  }
}
```

你就有效地设计了一个允许当前线程完成其任务的方法。一旦线程进入锁范围，锁令牌（在此例中是对当前对象的引用）在其他线程中就无法访问，直到锁范围退出后锁被释放。因此，如果线程 A 获得了锁令牌，其他线程就无法进入任何使用相同锁令牌的`范围`，直到线程 A 释放该锁令牌。

![Image](img/image01664.jpeg) **注意** 如果你试图锁定静态方法中的代码，只需声明一个私有的静态对象成员变量作为锁令牌。

如果你现在运行该应用程序，你会看到每个线程都有充足的时间完成其任务。

```
*****Synchronizing Threads *****
-> Worker thread #0 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #1 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #3 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #2 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #4 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #5 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #7 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #6 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #8 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #9 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
```

![Image](img/image01664.jpeg) **源代码** `MultiThreadedPrinting` 项目包含在 `Chapter 19` 子目录中。

## 使用 `System.Threading.Monitor` 类型进行同步

C# 的 `lock` 语句实际上只是使用 `System.Threading.Monitor` 类的一种简写形式。经过 C# 编译器处理后，一个锁范围实际上解析为以下代码（你可以使用 `ildasm.exe` 验证）：

```
public void PrintNumbers()
{
  Monitor.Enter(threadLock);
  try
  {
    // Display Thread info.
    Console.WriteLine("-> {0} is executing PrintNumbers()",
      Thread.CurrentThread.Name);

// Print out numbers.
    Console.Write("Your numbers: ");
    for (int i = 0; i < 10; i++)
    {
      Random r = new Random();
      Thread.Sleep(1000 * r.Next(5));
      Console.Write("{0}, ", i);
    }
    Console.WriteLine();
  }
  finally
  {
    Monitor.Exit(threadLock);
  }
}
```

首先，请注意 `Monitor.Enter()` 方法是你指定给 `lock` 关键字的线程令牌的最终接收者。其次，锁范围内的所有代码都被包裹在一个 `try` 块中。相应的 `finally` 子句确保线程令牌被释放（通过 `Monitor.Exit()` 方法），无论是否发生任何运行时异常。如果你修改 `MultiThreadPrinting` 程序以直接使用 `Monitor` 类型（如上所示），你会发现输出是相同的。

现在，鉴于 `lock` 关键字似乎比显式使用 `System.Threading.Monitor` 类型需要更少的代码，你可能会想直接使用 `Monitor` 类型有什么好处。简而言之，答案是控制。如果你使用 `Monitor` 类型，你可以指示活动线程等待一段时间（通过静态的 `Monitor.Wait()` 方法），在当前线程完成时通知等待的线程（通过静态的 `Monitor.Pulse()` 和 `Monitor.PulseAll()` 方法），等等。

正如你所料，在大多数情况下，C# 的 `lock` 关键字就足够了。然而，如果你有兴趣查看 `Monitor` 类的其他成员，请查阅 .NET Framework 4.6 SDK 文档。

## 使用 `System.Threading.Interlocked` 类型进行同步

尽管在你查看底层 CIL 代码之前很难相信，但赋值和简单的算术运算*不是*原子性的。因此，`System.Threading` 命名空间提供了一种类型，允许你以原子方式操作单个数据点，其开销比 `Monitor` 类型更小。`Interlocked` 类定义了以下关键的静态成员，如表 19-4 所示。

表 19-4. `System.Threading.Interlocked` 类型的部分静态成员

| 成员 | 含义 |
| --- | --- |
| `CompareExchange()` | 安全地测试两个值是否相等，如果相等，则将其中一个值与第三个值交换 |
| `Decrement()` | 安全地将值减 1 |
| `Exchange()` | 安全地交换两个值 |
| `Increment()` | 安全地将值加 1 |

尽管一开始可能看起来不明显，但在多线程环境中，原子性地改变单个值的过程非常常见。假设你有一个名为 `AddOne()` 的方法，它递增一个名为 `intVal` 的整数成员变量。与其编写如下同步代码：

```
public void AddOne()
{
  lock(myLockToken)
  {
    intVal++;
  }
}
```

你可以通过静态的 `Interlocked.Increment()` 方法简化代码。只需将要递增的变量按引用传递。请注意，`Increment()` 方法不仅会调整传入参数的值，还会返回新值。

```
public void AddOne()
{
  int newVal = Interlocked.Increment(ref intVal);
}
```

除了 `Increment()` 和 `Decrement()` 之外，`Interlocked` 类型还允许你原子性地分配数值和对象数据。例如，如果你想将成员变量的值赋值为 `83`，你可以避免使用显式的 `lock` 语句（或显式的 `Monitor` 逻辑），而使用 `Interlocked.Exchange()` 方法，如下所示：


```csharp
public void SafeAssignment()
{
  Interlocked.Exchange(ref myInt, 83);
}
```

最后，如果你希望以线程安全的方式测试两个值是否相等并更改比较点，可以利用 `Interlocked.CompareExchange()` 方法，如下所示：

```csharp
public void CompareAndExchange()
{
  // 如果 i 的当前值为 83，则将 i 更改为 99。
  Interlocked.CompareExchange(ref i, 99, 83);
}
```

## 使用 [Synchronization] 特性进行同步

这里要讨论的最后一个同步原语是 `[Synchronization]` 特性，它是 `System.Runtime.Remoting.Contexts` 命名空间的成员。本质上，这个类级别的特性会锁定对象的所有实例成员代码，以实现线程安全。当 CLR 分配带有 `[Synchronization]` 特性的对象时，它会将该对象放置在一个同步上下文中。正如你可能从第 17 章回忆起的，不应从上下文边界移除的对象应派生自 `ContextBoundObject`。因此，如果你想让 `Printer` 类类型成为线程安全的（无需在类成员中显式编写线程安全代码），可以按如下方式更新定义：

```csharp
using System.Runtime.Remoting.Contexts;
...

// Printer 的所有方法现在都是线程安全的！
[Synchronization]
public class Printer : ContextBoundObject
{
  public void PrintNumbers()
  {
    ...
  }
}
```

在某些方面，这种方法可以被视为编写线程安全代码的懒人方式，因为你无需深入了解该类型的哪些方面真正操作了线程敏感数据。然而，这种方法的主要缺点是，即使某个给定方法没有使用线程敏感数据，CLR 仍然会锁定对该方法的调用。显然，这可能会降低类型的整体功能，因此请谨慎使用此技术。

## 使用计时器回调进行编程

许多应用程序需要按固定时间间隔调用特定方法。例如，你可能有一个应用程序需要通过给定的辅助函数在状态栏上显示当前时间。再比如，你可能希望应用程序每隔一段时间调用一个辅助函数来执行非关键的后台任务，例如检查新电子邮件。对于此类情况，你可以将 `System.Threading.Timer` 类型与一个名为 `TimerCallback` 的相关委托结合使用。

为了说明这一点，假设你有一个控制台应用程序项目（`TimerApp`），它将每秒打印一次当前时间，直到用户按下某个键终止应用程序。第一个明显的步骤是编写将由 `Timer` 类型调用的方法（请确保在你的代码文件中导入 `System.Threading`）。

```csharp
class Program
{
  static void PrintTime(object state)
  {
    Console.WriteLine("Time is: {0}",
      DateTime.Now.ToLongTimeString());
  }

  static void Main(string[] args)
  {
  }
}
```

请注意，`PrintTime()` 方法有一个 `System.Object` 类型的参数，并返回 `void`。这是不可选的，因为 `TimerCallback` 委托只能调用与此签名匹配的方法。传递给 `TimerCallback` 委托目标的值可以是任何类型的对象（在电子邮件的例子中，此参数可能代表在此过程中要与之交互的 Microsoft Exchange 服务器的名称）。还要注意，由于此参数确实是一个 `System.Object`，你可以使用 `System.Array` 或自定义类/结构来传递多个参数。

下一步是配置一个 `TimerCallback` 委托的实例，并将其传递给 `Timer` 对象。除了配置 `TimerCallback` 委托之外，`Timer` 构造函数还允许你指定要传递给委托目标的可选参数信息（定义为 `System.Object`）、轮询方法的间隔时间，以及在首次调用之前等待的时间（以毫秒为单位）。示例如下：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Working with Timer type *****\n");

  // 为 Timer 类型创建委托。
  TimerCallback timeCB = new TimerCallback(PrintTime);

  // 设置计时器设置。
  Timer t = new Timer(
    timeCB,     // TimerCallback 委托对象。
    null,       // 要传递给被调用方法的任何信息（null 表示无信息）。
    0,          // 开始前等待的时间（以毫秒为单位）。
    1000);      // 调用之间的时间间隔（以毫秒为单位）。

  Console.WriteLine("Hit key to terminate...");
  Console.ReadLine();
}
```

在这种情况下，`PrintTime()` 方法将大约每秒被调用一次，并且不会向该方法传递任何额外信息。以下是输出结果：

```
***** Working with Timer type *****

Hit key to terminate...
Time is: 6:51:48 PM
Time is: 6:51:49 PM
Time is: 6:51:50 PM
Time is: 6:51:51 PM
Time is: 6:51:52 PM
Press any key to continue . . .
```

如果你确实想发送一些信息供委托目标使用，只需将第二个构造函数参数的 `null` 值替换为适当的信息，如下所示：

```csharp
// 设置计时器设置。
Timer t = new Timer(timeCB, "Hello From Main", 0, 1000);
```

然后你可以按如下方式获取传入的数据：

```csharp
static void PrintTime(object state)
{
  Console.WriteLine("Time is: {0}, Param is: {1}",
    DateTime.Now.ToLongTimeString(), state.ToString());
}
```

![Image](img/image01664.jpeg) **源代码**  `TimerApp` 项目包含在第 19 章的子目录中。

## 理解 CLR 线程池

本章中你将探讨的下一个以线程为中心的主题是 CLR 线程池的作用。当你使用委托类型（通过 `BeginInvoke()` 方法）异步调用方法时，CLR 实际上并不会创建一个新线程。为了提高效率，委托的 `BeginInvoke()` 方法利用了由运行时维护的工作线程池。为了允许你与此等待线程池进行交互，`System.Threading` 命名空间提供了 `ThreadPool` 类类型。

如果你想将方法调用排队，以便由池中的工作线程处理，可以使用 `ThreadPool.QueueUserWorkItem()` 方法。此方法已被重载，允许你指定一个可选的 `System.Object` 作为自定义状态数据，以及一个 `WaitCallback` 委托的实例。

```csharp
public static class ThreadPool
{
  ...
  public static bool QueueUserWorkItem(WaitCallback callBack);
  public static bool QueueUserWorkItem(WaitCallback callBack,
                                      object state);
}
```

`WaitCallback` 委托可以指向任何以 `System.Object` 作为其唯一参数（表示可选的状态数据）且不返回任何内容的方法。请注意，如果在调用 `QueueUserWorkItem()` 时没有提供 `System.Object`，CLR 会自动传递一个 null 值。为了说明如何将方法排队供 CLR 线程池使用，请思考以下程序，该程序再次使用了 `Printer` 类型。然而，在这种情况下，你并没有手动创建 `Thread` 对象数组；而是将池中的成员分配给 `PrintNumbers()` 方法。

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with the CLR Thread Pool *****\n");

    Console.WriteLine("Main thread started. ThreadID = {0}",
      Thread.CurrentThread.ManagedThreadId);

    Printer p = new Printer();

    WaitCallback workItem = new WaitCallback(PrintTheNumbers);
```


// 将方法排队十次。
for (int i = 0; i < 10; i++)
{
    `ThreadPool.QueueUserWorkItem(workItem, p);`
}
`Console.WriteLine("所有任务已排队");`
`Console.ReadLine();`

static void `PrintTheNumbers(object state)`
{
    `Printer task = (Printer)state;`
    `task.PrintNumbers();`
}

此时，你可能会想，使用 CLR 维护的线程池是否比显式创建 `Thread` 对象更有优势。请考虑利用线程池的以下好处：

- 线程池通过最小化必须创建、启动和停止的线程数量来高效管理线程。
- 通过使用线程池，你可以专注于业务问题，而不是应用程序的线程基础设施。

然而，在某些情况下，手动管理线程更受青睐。示例如下：

- 如果你需要前台线程或必须设置线程优先级。池化线程*始终*是默认优先级（`ThreadPriority.Normal`）的后台线程。
- 如果你需要一个具有固定标识的线程，以便中止、挂起或按名称发现它。

![图片](img/image01664.jpeg) **源代码** `ThreadPoolApp` 项目包含在 `第 19 章` 子目录中。

至此，我们对 `System.Threading` 命名空间的探讨就结束了。可以肯定的是，理解本章迄今为止介绍的主题（尤其是在研究并发问题时）在创建多线程应用程序时将极具价值。基于这一基础，现在你将把注意力转向一些仅在 .NET 4.0 及更高版本中可用的、以线程为中心的新主题。首先，你将研究一种替代线程模型的作用，即 TPL。

## 使用任务并行库进行并行编程

在本章的这个阶段，你已经研究了两种编程技术（使用异步委托和通过 `System.Threading` 的成员），它们允许你构建多线程软件。回顾一下，这两种方法在任何版本的 .NET 平台上都能工作。

从 .NET 4.0 版本开始，微软引入了一种新的多线程应用程序开发方法，使用一个名为*任务并行库*（TPL）的并行编程库。通过使用 `System.Threading.Tasks` 中的类型，你可以构建细粒度、可扩展的并行代码，而无需直接处理线程或线程池。

然而，这并不意味着在使用 TPL 时你不会使用 `System.Threading` 中的类型。实际上，这两个线程工具包可以非常自然地协同工作。尤其因为 `System.Threading` 命名空间仍然提供了你之前研究过的大部分同步原语（`Monitor`、`Interlocked` 等）。话虽如此，你很可能会发现自己更倾向于使用 TPL 而不是原始的 `System.Threading` 命名空间，因为同样的任务集可以用更直接的方式完成。

![图片](img/image01664.jpeg) **注意** 与此相关的是，请注意 C# 的 `async` 和 `await` 关键字使用了 `System.Threading.Tasks` 命名空间中的各种成员。

## System.Threading.Tasks 命名空间

总的来说，`System.Threading.Tasks` 中的类型被称为*任务并行库*。TPL 将使用 CLR 线程池，自动将应用程序的工作负载动态分配到可用的 CPU 上。TPL 处理工作分区、线程调度、状态管理和其他底层细节。最终结果是，你可以最大化 .NET 应用程序的性能，同时避免直接处理线程的许多复杂性（参见图 19-2）。

![9781484213339_Fig19-02.jpg](img/image01783.jpeg)

图 19-2. `System.Threading.Tasks` 命名空间的成员

## Parallel 类的作用

TPL 的一个关键类是 `System.Threading.Tasks.Parallel`。这个类支持多种方法，允许你以并行方式遍历数据集合（具体来说，是实现 `IEnumerable<T>` 的对象）。如果你在 .NET Framework 4.6 SDK 文档中查找 `Parallel` 类，你会看到这个类支持两个主要的静态方法：`Parallel.For()` 和 `Parallel.ForEach()`，每个方法都定义了多个重载版本。

这些方法允许你编写一组将以并行方式处理的代码语句。从概念上讲，这些语句与你通常在普通循环结构（通过 C# 的 `for` 或 `foreach` 关键字）中编写的逻辑相同。其好处在于，`Parallel` 类会代表你从线程池中提取线程（并管理并发）。

这两个方法都要求你指定一个兼容 `IEnumerable` 或 `IEnumerable<T>` 的容器，该容器保存你需要以并行方式处理的数据。这个容器可以是一个简单的数组、一个非泛型集合（如 `ArrayList`）、一个泛型集合（如 `List<T>`），或者一个 LINQ 查询的结果。

此外，你需要使用 `System.Func<T>` 和 `System.Action<T>` 委托来指定将被调用来处理数据的目标方法。你在第 12 章研究 LINQ to Objects 时已经遇到过 `Func<T>` 委托。回顾一下，`Func<T>` 表示一个可以有给定返回值和可变数量参数的方法。`Action<T>` 委托与 `Func<T>` 类似，因为它允许你指向一个接受一定数量参数的方法。然而，`Action<T>` 指定了一个只能返回 `void` 的方法。

虽然你可以调用 `Parallel.For()` 和 `Parallel.ForEach()` 方法并传递一个强类型的 `Func<T>` 或 `Action<T>` 委托对象，但你可以通过使用合适的 C# 匿名方法或 lambda 表达式来简化编程。

## 使用 Parallel 类的数据并行性

使用 TPL 的第一种方式是执行*数据并行性*。简单来说，这个术语指的是使用 `Parallel.For()` 或 `Parallel.ForEach()` 方法以并行方式遍历数组或集合的任务。假设你需要执行一些劳动密集型的文件 I/O 操作。具体来说，你需要将大量 `*.jpg` 文件加载到内存中，将它们上下翻转，并将修改后的图像数据保存到新位置。

.NET Framework 4.6 SDK 文档提供了一个基于控制台的示例，正是这种情况；但是，你将看到如何使用图形用户界面来执行相同的总体任务，以便你可以研究使用“匿名委托”来允许辅助线程更新主用户界面线程（即 UI 线程）。

![图片](img/image01664.jpeg) **注意** 当你构建多线程图形用户界面（GUI）应用程序时，辅助线程永远不能直接访问用户界面控件。原因是控件（按钮、文本框、标签、进度条等）与创建它们的线程具有线程关联性。在下面的示例中，我将说明一种允许辅助线程以线程安全的方式访问 UI 项的方法。当你研究 C# 的 `async` 和 `await` 关键字时，你会看到一个更简化的方法。

为了说明这一点，创建一个名为 `DataParallelismWithForEach` 的 Windows 窗体应用程序，并使用解决方案资源管理器将 `Form1.cs` 重命名为 `MainForm.cs`。完成后，在你的主代码文件中导入以下命名空间：

```
// 确保你拥有这些命名空间！
using System.Threading.Tasks;
using System.Threading;
using System.IO;
```



