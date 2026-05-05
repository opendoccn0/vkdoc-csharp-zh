# 第 2 章 — VISUAL STUDIO 2010 简介

## VISUAL STUDIO 的历史

`Visual Studio` 有着悠久的历史。第一个版本被称为“`Visual Studio 97`”，它最广为人知的是 `Visual Basic 5.0`。1998 年，微软发布了 `Visual Studio 6.0`。该版本包含了 `Visual Basic 6.0`，以及微软第一个基于 Web 的开发工具 `Visual InterDev 1.0`，该工具用于开发 `ASP` 应用程序。



接下来是微软.NET 和 ASP.NET 1.0 的引入，这催生了`Visual Studio.NET`。随着微软不断改进并发布新版本的`.NET`和`ASP.NET`，它还通过发布`Visual Studio 2003`和`Visual Studio 2005`来持续增强`Visual Studio`。此外，微软还推出了一系列免费开发工具，称为`Visual Studio Express`工具，以及`Visual Studio Team System`，后者可供大型编程团队用于构建企业级系统。

微软发布了代号为`Orcas`的`Visual Studio 2008`，并增加了许多功能，例如增强的 JavaScript 调试以及一些 IDE 改进。

至于`Visual Studio 2010`，微软从头开始，在`WPF`之上开发了 IDE，以实现许多新功能。

## `Visual Studio 2010`的新特性

微软在`Visual Studio 2010`中引入了多种新功能，其中许多旨在帮助开发者使用`Silverlight`及相关微软技术（如`Windows Communication Foundation (WCF)`、`ADO.NET Data Services`和`Ajax`）构建 RIA。让我们看看`Visual Studio 2010`中对`Silverlight`应用程序开发者特别有用的一些新功能。

### 多显示器支持

如今，开发者通常会在开发工作站上连接多个显示器，但遗憾的是，以前版本的`Visual Studio`从未充分利用这一额外空间。开发者可以将额外的屏幕用于其他应用程序，但通常能够同时查看多个源文件会非常方便。`Visual Studio 2010`通过允许开发者将源文件、窗口等从`Visual Studio`主 IDE 中拖出并移动到其他显示器，增加了对多显示器的支持。以图 2-1 为例：`Visual Studio 2010`在左侧显示器上打开，我们正在查看`MainPage.xaml`。然而，我想同时检查 UI 所绑定的类。为此，我可以简单地将该类从 IDE 中的停靠位置拖出，并移动到第二个显示器。对于工具箱、属性窗口或`Visual Studio 2010`中的任何窗口，我都可以执行相同的操作。这是一个非常棒的新功能！

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00251.jpeg)

**图 2-1.** 多显示器支持

### 源代码编辑器的缩放支持

由于`Visual Studio 2010`几乎完全用`Windows Presentation Foundation (WPF)`重写，因此添加了许多用户界面增强功能。其中一项增强功能是能够放大和缩小源代码编辑器。此功能允许您只需使用鼠标滚轮即可放大源代码。这在演示期间特别有用；然而，有时开发者也能从缩放功能中受益。例如，如果您想查看源代码的更大范围，可以缩小并从更远的距离查看源代码，如图 2-2 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00278.jpeg)

**图 2-2.** 在源代码编辑器中缩小

### 改进的 IntelliSense

每个使用过`Visual Studio`的开发者都依赖`IntelliSense`。当它消失时，您会真正注意到自己有多么依赖它，并发现您实际上已经变得多么离不开它。尽管`IntelliSense`已经很出色，但在`Visual Studio 2010`中它变得更好。部分字符串匹配的加入使得`IntelliSense`能够根据开发者输入的内容更智能地显示条目。

例如，如果开发者输入`OC`，`IntelliSense`将显示诸如`ObservableCollection`之类的条目，如图 2-3 所示（注意，字母`OC`是帕斯卡命名法对象的大写字母）。此外，如果您输入`collect`，`ObservableCollection`也会出现，因为该子串包含在对象名称中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00133.jpeg)

**图 2-3.** `Visual Studio 2010`中改进的`IntelliSense`

除了部分字符串匹配之外，`IntelliSense`的性能也得到了显著提升。这使得开发者可以在编码时无需等待`IntelliSense`，从而保持工作流畅。

### 添加引用性能

在`Visual Studio 2008`及更早版本中，开发者注意到当打开“添加引用”对话框（如图 2-4 所示）时，需要相当长的时间才能完全显示组件列表，尤其是 COM 组件。在`Visual Studio 2010`中，“添加引用”对话框经历了多次性能改进，这将有助于防止开发者等待`Visual Studio` IDE。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00282.jpeg)

**图 2-4.** “添加引用”对话框

### 引用高亮

当您单击某个符号（类名、变量、对象、字段等）内的任意位置时，该项目的所有实例都会在当前文档中被高亮显示，如图 2-5 所示。这不是简单的文本匹配；编辑器足够智能，能够理解不同变量的作用域。因此，即使您有两个名称相同但属于不同对象的项目，它们也不会同时被高亮显示。

您还可以通过按`Ctrl+Shift+Up`移动到下一个实例，或按`Ctrl+Shift+Down`移动到上一个实例，轻松地在不同的高亮实例之间导航。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00254.jpeg)

**图 2-5.** 高亮引用

### 框选

`Visual Studio 2010`的另一个酷炫功能是框选。考虑以下源代码的情况：

```
public string Nickname { get; set; }
public string Notes { get; set; }
public string Card1 { get; set; }
public string Card2 { get; set; }
```

假设您想将所有属性从`public`更改为`private`。在`Visual Studio 2010`中，您可以按住`Alt`键并拖动鼠标框选`public`声明部分，如图 2-6 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00087.jpeg)

**图 2-6.** `Visual Studio 2010`中的框选

更棒的是，一旦您选择了这个框，就可以同时编辑所有行。选中后，只需输入`private`，它就会自动替换每一行中的`public`，如图 2-7 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00273.jpeg)

**图 2-7.** 在`Visual Studio 2010`中编辑框选内容

### 调用层次结构窗口

“调用层次结构”窗口显示关于给定成员的两个列表：首先，对该成员的所有调用（传入），然后是该成员的所有调用（传出）。在每个列表中，您可以进一步深入每个成员，查看其传入和传出调用，从而形成一个非常有用的调用层次结构。

要打开“调用层次结构”窗口，只需右键单击任何方法、属性或构造函数，然后选择“查看调用层次结构”。“调用层次结构”窗口的示例如图 2-8 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00294.jpeg)

**图 2-8.** “调用层次结构”窗口

### 代码生成

`Visual Studio 2008`引入了根据源代码中的给定调用生成方法存根的功能。



考虑以下调用方法 `NewMethod` 的代码行，该方法尚不存在，并向其传递一个整数和一个字符串：

`Person.NewMethod(123, "Bob");`

如果你输入这行代码，Visual Studio 将提供为 `NewMethod` 生成方法存根的选项。选择此选项后，Visual Studio 会在 `Person` 类中自动创建以下方法存根：

```
class Person
{
    internal static void NewMethod(int p, string p_2)
    {
        throw new NotImplementedException();
    }
}
```

Visual Studio 2010 扩展了此代码生成功能，现在允许你自动生成类、结构和枚举。

## 扩展管理器

在 Visual Studio 2008 及更早版本中，管理扩展和控件一直是一个令人头疼的问题。Visual Studio 2010 引入了扩展管理器。它允许你轻松浏览在线库以获取各种扩展，并管理当前开发环境中已安装的扩展。你可以通过从“工具”菜单中选择“扩展管理器”来查看扩展管理器。扩展管理器如图 2-9 所示。

**图 2-9.** 扩展管理器

## 在 Visual Studio 中构建你的第一个 Silverlight 应用程序

探索 Visual Studio IDE 的最佳方式就是亲自动手实践。让我们来构建一个 Silverlight 应用程序。

### 试一试：Silverlight 5 中的 Hello World

在本练习中，你将构建 Hello World Silverlight 5 应用程序。我个人讨厌 Hello World 示例，但它经常被使用，因为它非常简单且能提供良好的入门体验。我又怎能打破传统呢？让我们开始吧。

1. 启动 Visual Studio 2010，然后从主菜单中选择“文件” ➤ “新建” ➤ “项目”。

2. 在“新建项目”对话框中，选择“Visual C#”作为项目类型，然后在该类型下的列表中选择“Silverlight”。选择“Silverlight 应用程序”作为模板，并将项目命名为 `HelloWorld`，如图 2-10 所示。然后点击“确定”。

**图 2-10.** 创建新的 Silverlight 项目

3. Visual Studio 将显示“新建 Silverlight 应用程序”对话框，告知你 Silverlight 应用程序需要托管在 HTML 网页中。它提供了将 Silverlight 应用程序托管在网站或项目中的选项。对于本练习，请选择“Web 应用程序项目”，并保留默认名称 `HelloWorld.Web`，如图 2-11 所示。然后点击“确定”。有关为自己的 Silverlight 应用程序选择使用网站还是 Web 应用程序项目的更多信息，请参阅下一节。

**图 2-11.** “新建 Silverlight 应用程序”对话框

4. Visual Studio 现在将为你创建基础项目。请注意，解决方案中创建了两个项目：一个名为 `HelloWorld.Web`，另一个名为 `HelloWorld`，如图 2-12 所示。

**图 2-12.** Visual Studio 2010 中创建的默认 Silverlight 项目

5. Visual Studio 已经打开了 `MainPage.xaml` 文件，你将在此处开始工作。让我们首先添加一个 `TextBlock` 控件，它将显示我们的“Hello World!”消息。在 `Canvas` 对象中添加 `TextBlock`，如下所示：

```
<UserControl x:Class="HelloWorld.MainPage"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <TextBlock x:Name="HelloMessage" Text="Hello World!" FontSize="30" />
    </Grid>
</UserControl>
```

6. 保存项目并按 F5 运行。如果你看到“调试未



在弹出的对话框中，选择“修改 Web.config 以启用调试”，然后点击“确定”。结果应如图 2-13 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00293.jpeg)

## 第 2 章 — Visual Studio 2010 简介

***图 2-13.** 你在 Visual Studio 2010 中的第一个 Silverlight 应用程序*

7. 我知道这没什么意思，所以让我们通过设置 `MainPage.xaml.cs` 代码隐藏文件中的显示消息来稍微改变一下。在代码隐藏文件中，你会注意到 `Page` 类的一个构造函数，其中包含一个名为 `InitializeComponent()` 的方法。在该方法下方，按如下方式修改 `TextBlock` 的 `Text` 属性（以粗体显示的行）：

```
namespace HelloWorld
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
            this.HelloMessage.Text = "Hello Universe!";
        }
    }
}
```

8. 重新生成应用程序，并再次运行。你的结果应如图 2-14 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00038.jpeg)

## 第 2 章 — Visual Studio 2010 简介

***图 2-14.** 我们在 Visual Studio 2010 中第一个 Silverlight 应用程序的最终结果*

9. 关闭应用程序。

大功告成！你已经构建了第一个 Silverlight 应用程序。当然，这个应用程序非常简单，但你已经了解了 Visual Studio 2010 的工作原理。

## 托管 Silverlight 应用程序：网站还是 Web 应用程序？

在 Visual Studio 2010 中，应该使用网站项目还是 Web 应用程序项目来托管你的 Silverlight 应用程序？网站项目和 Web 应用程序项目之间的主要区别在于文件的编译和部署方式。两者各有优缺点。最终，选择很大程度上取决于用户的偏好。让我们快速了解一下每种方法。

### 使用 Visual Studio 网站

Visual Studio 网站不过是一个文件夹中的一组文件和文件夹。没有项目文件。相反，该站点仅包含特定文件夹下的所有文件，包括所有文本文件、图像和其他文件类型。

Visual Studio 网站是在运行时动态编译的。不会创建程序集，也不会有 `bin` 目录。

以下是使用 Visual Studio 网站的一些优点：

- 不需要为站点创建项目文件或虚拟目录。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 — Visual Studio 2010 简介

- 只需复制包含站点的文件夹，即可轻松部署或共享站点。

以下是这种方法的一些缺点：

- 没有可以双击在 Visual Studio 中打开站点的项目文件。相反，你必须在打开 Visual Studio 后浏览到该文件夹。
- 默认情况下，站点目录中的所有文件都包含在网站项目中。如果站点目录中有你不想成为网站一部分的文件，则必须重命名该文件，并添加扩展名 `.exclude`。

### 使用 Visual Studio Web 应用程序项目

Visual Studio Web 应用程序项目是 Visual Studio 2005 之前使用的更传统的 Web 项目类型。当微软开发者引入“网站”概念时，他们没有考虑到许多习惯于基于项目的解决方案方法的开发者。为了适应这些开发者，微软宣布 Visual Studio 2005 Web 应用程序项目作为 Visual Studio 2005 的附加组件。在 Visual Studio 2008 和 2010 中，此项目类型再次成为 Visual Studio 的一部分。

以下是使用 Web 应用程序项目的一些优点：

- 所有代码文件都被编译成一个单独的程序集，放置在 `bin` 目录中。
- 你可以轻松地从项目中排除文件，因为项目中的所有文件都在项目文件中定义。
- 更容易从旧版本的 Visual Studio 迁移。

一个缺点是，如果你打算与他人共享你的解决方案，可能会更加困难。



