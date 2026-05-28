# 探索清单

在从客户端应用程序使用 `CarLibrary.dll` 之前，让我们先了解一下代码库在底层是如何组成的。假设你已经编译了这个项目，通过文件 ![image](img/image01665.jpeg) 打开菜单将 `CarLibrary.dll` 加载到 `ildasm.exe` 中，并导航到 `CarLibrary` 项目的 `\bin\Debug` 子目录。完成后，你应该会在 IL 反汇编工具中看到你的库（参见图 14-4）。

![9781484213339_Fig14-04.jpg](img/image01738.jpeg)

图 14-4. `CarLibrary.dll` 已加载到 `ildasm.exe` 中

现在，双击 `MANIFEST` 图标打开 `CarLibrary.dll` 的清单。清单中的第一个代码块指定了当前程序集正常运行所需的所有外部程序集。回想一下，`CarLibrary.dll` 使用了 `mscorlib.dll` 和 `System.Windows.Forms.dll` 中的类型，这两个程序集都使用 `.assembly extern` 标记列在清单中，如下所示：

```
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
```

这里，每个 `.assembly extern` 块都由 `.publickeytoken` 和 `.ver` 指令限定。仅当程序集已配置了*强名称*时，才会出现 `.publickeytoken` 指令（有关强名称的更多详细信息，请参阅本章后面的“理解强名称”一节）。`.ver` 标记（当然）定义了被引用程序集的数字版本标识符。

在外部引用之后，你会看到许多 `.custom` 标记，它们标识了程序集级别的属性（版权信息、公司名称、程序集版本等）。以下是这部分清单数据的一个（非常）简略的列表：

```
.assembly CarLibrary
{
  .custom instance void ...AssemblyDescriptionAttribute...
  .custom instance void ...AssemblyConfigurationAttribute...
  .custom instance void ...RuntimeCompatibilityAttribute...
  .custom instance void ...TargetFrameworkAttribute...
  .custom instance void ...AssemblyTitleAttribute...
  .custom instance void ...AssemblyTrademarkAttribute...
  .custom instance void ...AssemblyCompanyAttribute...
  .custom instance void ...AssemblyProductAttribute...
  .custom instance void ...AssemblyCopyrightAttribute...
...
  .ver 1:0:0:0
}
.module CarLibrary.dll
```

通常，这些设置是通过当前项目的属性编辑器以可视方式建立的。现在，切换回 `Visual Studio`，如果你在解决方案资源管理器中单击“属性”图标，则可以单击（自动选中的）“应用程序”选项卡上的“程序集信息”按钮。这将调出图 14-5 中所示的 GUI 编辑器。

![9781484213339_Fig14-05.jpg](img/image01739.jpeg)

图 14-5. 使用 `Visual Studio` 的属性编辑器编辑程序集信息

当你保存更改时，GUI 编辑器会更新项目的 `AssemblyInfo.cs` 文件，该文件由 `Visual Studio` 维护，可以通过展开解决方案资源管理器中的“属性”节点来查看（参见图 14-6）。

![9781484213339_Fig14-06.jpg](img/image01740.jpeg)

图 14-6. 当你使用 GUI 属性编辑器时，`AssemblyInfo.cs` 文件会更新

如果你查看这个 C# 文件的内容，你会看到许多 `.NET` `属性`被夹在方括号之间。示例如下：

```
[assembly: AssemblyTitle("CarLibrary")]
[assembly: AssemblyDescription("")]
[assembly: AssemblyConfiguration("")]
[assembly: AssemblyCompany("")]
[assembly: AssemblyProduct("CarLibrary")]
[assembly: AssemblyCopyright("Copyright © 2015")]
[assembly: AssemblyTrademark("")]
[assembly: AssemblyCulture("")]
```

第 15 章 将深入探讨属性的作用，所以现在不必纠结于细节。目前只需知道，`AssemblyInfo.cs` 中的大部分属性将用于更新程序集清单中的 `.custom` 标记值。