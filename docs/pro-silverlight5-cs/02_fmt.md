# 二、控件

XAML（可扩展应用标记语言的缩写，发音为 *zammel*）是一种用于实例化 .NET 对象的标记语言。虽然 XAML 是一种可以应用于许多不同问题领域的技术，但它最初是作为 Windows 演示基础（WPF）的一部分而设计的，它允许 Windows 开发人员构建丰富的用户界面。您使用相同的标准来构建 Silverlight 应用的用户界面。

从概念上讲，XAML 扮演的角色很像 HTML，甚至更接近于它更严格的表亲 XHTML。XHTML 允许您定义组成普通网页的元素。类似地，XAML 允许您定义组成 XAML 内容区域的元素。要操作 XHTML 元素，可以使用客户端 JavaScript。要操作 XAML 元素，您需要编写客户端 C# 代码。最后，XAML 和 XHTML 共享许多相同的语法约定。像 XHTML 一样，XAML 是一种基于 XML 的语言，它由可以以任何方式嵌套的元素组成。

在这一章中，你将得到一个关于 XAML 的详细介绍，并考虑一个简单的单页应用。一旦你理解了 XAML 的广泛规则，你就会知道在 Silverlight 用户界面中什么是可能的，什么是不可能的——以及如何手工修改。通过探索 Silverlight XAML 文档中的标签，您还将了解更多关于支持 Silverlight 用户界面的对象模型，并为即将到来的更深入的探索做好准备。

最后，在本章的结尾，你将会考虑两个*标记扩展*，它们用 Silverlight 特有的特性扩展了 XAML。首先，您将看到如何使用 XAML 资源和 `StaticResource` 扩展来简化代码和重用标记。接下来，您将学习如何使用绑定扩展将两个元素链接在一起。这两种技术都是 Silverlight 开发的核心部分，您将在本书中看到它们的应用。

### XAML 基础知识

一旦你理解了一些基本规则，XAML 标准就相当简单了：

> XAML 文档中的每个元素都映射到一个 Silverlight 类的实例。元素的名称与类名*完全匹配*。例如，元素 `<Button>` 指示 Silverlight 创建一个按钮对象。
>
> *   Like any XML document, you can nest one element inside another. As you will see, XAML gives each profession the flexibility to decide how to deal with this situation. However, nesting is usually a way to express that *contains* -in other words, if you find a button element in a grid element, your user interface may include a grid containing buttons.
>
> *   You can set the attributes of each class through attributes. However, in some cases, an attribute is not enough to handle this task. In these cases, you will use nested tags with special syntax.

![images](img/square.jpg) **提示** 如果您对 XML 完全陌生，您可能会发现在处理 XAML 之前先回顾一下基础知识会更容易。要快速上手，请尝试在 `[www.w3schools.com/xml](http://www.w3schools.com/xml)` 的免费教程。

在继续之前，看一下这个基本的 XAML 文档，它代表一个空白页（由 Visual Studio 创建）。为了便于参考，这些线路已进行了编号：

```
1   <UserControl x:Class="SilverlightApplication1.MainPage"
2     
3     xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
4     xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
5     xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
6     mc:Ignorable="d" d:DesignWidth="640" d:DesignHeight="480">
7       
8       <Grid x:Name="LayoutRoot">
9       </Grid>
10  </UserControl>
```

该文档只包含两个元素——顶级 `UserControl` 元素，它包装了页面上的所有 Silverlight 内容，以及网格，您可以在其中放置所有元素。

与所有 XML 文档一样，只能有一个顶级元素。在前面的例子中，这意味着只要您用标签关闭 `UserControl` 元素，就结束了文档。没有更多的内容可以遵循。

#### XAML 命名空间

当您在 XAML 文件中使用类似于 `<UserControl>` 的元素时，Silverlight 解析器会识别出您想要创建 `UserControl` 类的实例。然而，它不一定知道*使用什么* `UserControl` 类。毕竟，即使 Silverlight 名称空间只包含一个同名的类，也不能保证您不会创建自己的同名类。显然，为了使用元素，您需要一种方法来指示 Silverlight 名称空间信息。

在 Silverlight 中，通过将 XML 名称空间映射到 Silverlight 名称空间来解析类。在前面显示的示例文档中，定义了四个名称空间：

```
2     
3     xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
4     xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
5     xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
```

`xmlns` 属性是 XML 世界中的一个专用属性，专门用于声明名称空间。这段标记声明了四个命名空间，您可以在使用 Visual Studio 或 Expression Blend 创建的每个页面中找到它们。

![images](img/square.jpg) **注意** XML 名称空间是使用属性声明的。这些属性可以放在任何元素的开始标记中。然而，按照惯例，需要在文档中使用的所有名称空间都应该在第一个标记中声明，就像本例中一样。一旦命名空间被声明，它就可以在文档中的任何地方使用。

##### 核心 Silverlight 命名空间

前两个名称空间是最重要的。您将需要它们来访问 Silverlight 运行时的重要部分：

> *   `http://schemas.microsoft.com/winfx/2006/xaml` 是 Silverlight 的核心命名空间。它包含所有基本的 Silverlight 类，包括 `UserControl` 和 `Grid`。通常，此命名空间在没有命名空间前缀的情况下声明，因此它成为整个文档的默认命名空间。换句话说，除非您另有指定，否则每个元素都自动放置在此命名空间中。
>
> *   `http://schemas.microsoft.com/winfx/2006/xaml` 是 XAML 的命名空间。它包含各种 XAML 实用程序函数，允许您影响文档的解释方式。此命名空间映射到前缀 `x`。这意味着您可以通过在 XML 元素或属性名称前加上它来应用命名空间前缀（如 `<x:ElementName>` 和 `x:Class="ClassName"`）。

名称空间信息允许 XAML 解析器找到正确的类。例如，当它查看 `UserControl` 和 `Grid` 元素时，会发现它们被放置在默认的 `http://schemas.microsoft.com/winfx/2006/xaml/presentation` 名称空间中。然后，它搜索相应的 Silverlight 名称空间，直到找到匹配的类系统。`Windows.UserControl` 和 `System.Windows.Controls.Grid`

## XML 名称空间和 SILVERLIGHT 名称空间

XML 命名空间名称与单个 Silverlight 命名空间不对应。相反，所有 Silverlight 命名空间共享同一个 XML 命名空间。XAML 的创造者选择这种设计有几个原因。按照惯例，XML 名称空间通常是 URIs（就像这里一样）。这些 URIs 看起来像是指向网络上的一个位置，但它们不是。之所以使用 URI 格式，是因为它使得不同的组织不太可能无意中用相同的名称空间创建不同的基于 XML 的语言。因为 `schemas.microsoft.com` 域名归微软所有，所以只有微软会在 XML 命名空间名称中使用它。

在 XAML 和 Silverlight 名称空间中使用的 XML 名称空间之间没有一对一映射的另一个原因是，这会使您的 XAML 文档变得非常复杂。如果每个 Silverlight 名称空间都有不同的 XML 名称空间，您需要为您使用的每个控件指定正确的名称空间，这很快就会变得混乱。相反，Silverlight 的创建者选择将所有包含用户界面元素的 Silverlight 名称空间映射到一个 XML 名称空间。这是因为在不同的 Silverlight 名称空间中，没有两个类共享相同的名称。

### 设计命名空间

除了这些核心名称空间之外，还有太多的专用名称空间，这两个名称空间都不是必需的:

> *   `xmlns:mc = "http://schemas.openxmlformats.org/markup-compatibility/2006"` 是 XAML 兼容名称空间。您可以使用它来告诉 XAML 解析器哪些信息必须处理，哪些信息可以忽略。

> *   `http://schemas.microsoft.com/expression/blend/2008` 是为 Expression Blend（以及现在的 Visual Studio 2010）中支持的设计特定 XAML 功能保留的名称空间。它主要用于设置页面设计图面的大小。

这两个名称空间都在下面显示的一行中使用:

```
mc:Ignorable="d" d:DesignWidth="640" d:DesignHeight="480">
```

`DesignWidth` 和 `DesignHeight` 属性是 `http://schemas.microsoft.com/expression/blend/2008` 命名空间的一部分。它们告诉设计工具在设计时将页面放大到 640×480 像素。如果没有这个细节，您将被迫使用一个压扁的设计图面，该设计图面不能提供用户界面的真实预览，或者使用 `Width` 和 `Height` 属性设置硬编码的大小（这并不理想，因为它会阻止您的页面在运行时调整大小以适应浏览器窗口）。

`Ignorable` 属性是 `http://schemas.openxmlformats.org/markup-compatibility/2006` 命名空间的一部分。它告诉 XAML 设计工具，可以安全地忽略文档中以 `d` 为前缀并放在 `http://schemas.microsoft.com/expression/blend/2008` 中的部分。换句话说，如果 XAML 解析器不理解 `DesignWidth` 和 `DesignHeight` 的细节，那么继续是安全的，因为它们并不重要。

![images](img/square.jpg) **注意** 在本书的例子中，你很少会看到这两个名称空间，因为它们并不是非常重要。它们仅供设计工具和 XAML 读者使用，不适用于 Silverlight 运行时。

### 自定义命名空间

在许多情况下，您会希望在 XAML 文件中访问自己的名称空间。最常见的例子是，如果您想要使用您（或其他开发人员）创建的自定义 Silverlight 控件。在这种情况下，您需要定义一个新的 XML 命名空间前缀，并将其映射到您的程序集。下面是您需要的语法:

```
<UserControl x:Class="SilverlightApplication1.MainPage"
  xmlns:w="clr-namespace:Widgets;assembly=WidgetLibrary"
  ... >
```

XML 名称空间声明设置了三条信息:

> *   **XML namespace prefix**: 您将使用该命名空间前缀在 XAML 页面中引用该命名空间。在此示例中，它是 `w`，但您可以选择任何不与其他命名空间前缀冲突的名称。

> *   **.NET namespace**: 在此示例中，该类位于 `Widgets` 命名空间中。如果您有要在多个命名空间中使用的类，可以将它们映射到不同的 XML 命名空间或相同的 XML 命名空间（只要没有冲突的类名）。

> *   **Assembly**: 在此示例中，该类是 `WidgetLibrary.dll` 程序集的一部分。（命名程序集时不包含 `.dll` 扩展名。）Silverlight 将在其所在的同一 XAP 包中查找项目程序集。

![images](img/square.jpg) **注意** 记住，Silverlight 使用精简版的 CLR。因此，Silverlight 应用不能使用完整的 .NET 类库程序集。相反，它需要使用 Silverlight 类库。通过选择 Silverlight 类库项目模板，可以在 Visual Studio 中轻松创建 Silverlight 类库。

如果要使用位于当前应用中的自定义控件，可以省略命名空间映射的程序集部分，如下所示:

```
xmlns:w="clr-namespace:Widgets"
```

一旦你绘制了你的 .NET 命名空间转换为 XML 命名空间，您可以在 XAML 文档的任何地方使用它。例如，如果 `Widgets` 名称空间包含一个名为 `HotButton` 的控件，您可以像这样创建一个实例:

```
<w:HotButton Content="Click Me!" Click="DoSomething"></w:HotButton>
```

在本书中，您将使用这种技术来访问 Silverlight 附加组件和 Silverlight 工具包中的控件。

#### 代码隐藏类

XAML 允许你构建一个用户界面，但是为了创建一个正常运行的应用，你需要一种方法来连接包含你的应用代码的事件处理程序。XAML 使用如下所示的 `Class` 属性简化了这一过程:

`1  <UserControl x:Class="SilverlightApplication1.MainPage"`

*x* 名称空间前缀将 `Class` 属性放在 XAML 名称空间中，这意味着这是 XAML 语言中更通用的部分，而不是特定的 Silverlight 成分。

事实上，`Class` 属性告诉 Silverlight 解析器生成一个具有指定名称的新类。该类派生自由 XML 元素命名的类。换句话说，该示例创建了一个名为 `SilverlightProject1` 的新类。从 `UserControl` 类派生的 `MainPage`。该类的自动生成部分与您在代码隐藏文件中提供的代码合并。

通常，每个 XAML 文件都有一个对应的代码隐藏类，包含客户端 C# 代码。Visual Studio 为 `MainPage.xaml` 文件创建一个名为 `MainPage.xaml.cs` 的代码隐藏类，下面是您将在 `MainPage.xaml.cs` 文件中看到的内容:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Shapes;

namespace SilverlightApplication1
{
    public partial class MainPage : UserControl
    {
        public MainPage()
        {
            InitializeComponent();
        }
    }
}
```

目前，主页类代码不包含任何真正的功能。但是，它包含了一个重要的细节——默认构造函数，当您创建该类的实例时，它会调用 `InitializeComponent()`。这将解析您的标记，创建相应的对象，设置它们的属性，并附加您定义的任何事件处理程序。

![images](img/square.jpg) **注意** `InitializeComponent()` 方法在 Silverlight 内容中起着关键作用。因此，永远不要从构造函数中删除 `InitializeComponent()` 调用。同样，如果向页面添加另一个构造函数，请确保它也调用 `InitializeComponent()`。

##### 命名元素

还有一个细节需要考虑。在代码隐藏类中，您通常希望以编程方式操作元素。例如，您可能希望动态读取或更改属性，或者附加和分离事件处理程序。为此，控件必须包含 XAML `Name` 属性。在前面的示例中，`Grid` 控件已经包含 `Name` 属性，因此您可以在代码隐藏文件中操作它。

```xml
<Grid x:Name="LayoutRoot">
</Grid>
```

`Name` 属性告诉 XAML 解析器向 `MainPage` 类的自动生成部分添加一个这样的字段:

```csharp
private System.Windows.Controls.Grid LayoutRoot;
```

现在，您可以通过使用 `LayoutRoot` 名称在页面类代码中与网格进行交互。

![images](img/square.jpg) **提示** 在传统的 Windows 窗体应用中，每个控件都有一个名字。在 Silverlight 应用中，没有这样的要求。如果您不想与代码中的某个元素进行交互，可以自由地从标记中移除它的 `Name` 属性。本书中的例子通常会在不需要的时候省略元素名，这使得标记更加简洁。

### XAML 的房产和事件

到目前为止，您已经考虑了一个相对不令人兴奋的例子——一个包含空网格控件的空白页面。在进一步介绍之前，有必要介绍一个包含几个元素的更真实的页面。图 2-1 显示了一个自动回答问题的例子。

![images](img/9781430234791_Fig02-01.jpg)

***图 2-1。**问一问八球，一切都会揭晓。*

八球页面包含四个元素:一个网格(Silverlight 中最常用的布局工具)、两个 `TextBox` 对象和一个按钮。排列和配置这些元素所需的标记比前面的例子要长得多。下面是一个简短的清单，用省略号(.。。)来展示整体结构:

```xml
<UserControl x:Class="EightBall.MainPage"
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
 Width="400" Height="300">
  <Grid x:Name="grid1">
    <Grid.Background>
      ...    
    </Grid.Background>
    <Grid.RowDefinitions>
      ...
    </Grid.RowDefinitions>
    <TextBox x:Name="txtQuestion" ... >
    </TextBox>
    <Button x:Name="cmdAnswer" ... >
    </Button>
    <TextBox x:Name="txtAnswer" ... >
    </TextBox>
  </Grid>
</UserControl>
```

在接下来的几节中，您将探索本文档的各个部分，并学习 XAML 的语法。

#### 简单属性和类型转换器

正如您已经看到的，XML 元素的属性设置了相应 Silverlight 对象的属性。例如，八球示例中的文本框配置对齐、边距和字体:

```xml
<TextBox x:Name="txtQuestion"
 VerticalAlignment="Stretch" HorizontalAlignment="Stretch"
 FontFamily="Verdana" FontSize="24" Foreground="Green" ... >
```

要做到这一点，`System.Windows.Controls.TextBox` 类必须提供以下属性:`VerticalAlignment`、`HorizontalAlignment`、`FontFamily`、`FontSize` 和 `Foreground`。在接下来的章节中，您将了解这些属性的具体含义。

![images](img/square.jpg) **提示** 有几个特殊字符不能直接输入到属性字符串中，包括引号、与号(&)和两个尖括号。要使用这些值，必须用等效的 XML 字符实体替换它们。那是引号的`&quot;`、`&amp;`和符号、`&lt;`和<(小于)字符、`&gt;`和>(大于)字符。当然，这个限制是 XML 的一个细节，如果你在代码中设置一个属性，它不会影响你。

为了让属性系统工作，XAML 解析器需要执行的工作可能比您最初意识到的要多一点。XML 属性中的值总是纯文本字符串。但是，对象属性可以是任意的。网络类型。在前面的示例中，有两个使用枚举的属性(`VerticalAlignment` 和 `HorizontalAlignment`)、一个字符串(`FontFamily`)、一个整数(`FontSize`)和一个 `Brush` 对象(前景)。

为了弥合字符串值和非字符串属性之间的差距，XAML 解析器需要执行转换。转换由*型转换器*执行，这是从 full 借来的一个基础设施。NET 框架。

本质上，类型转换器在生命中有一个角色—它提供可以转换特定的。NET 数据类型与任何其他。NET 类型，如本例中的字符串表示形式。XAML 解析器遵循两个步骤来查找类型转换器:

> 1.  It checks the property declaration for the `TypeConverter` property. (If it exists, the `TypeConverter` property indicates which class can perform the conversion. For example, when you use properties such as `foreground`, NET checks the declaration of `foreground` properties.

> 2.  如果属性声明中没有 `TypeConverter` 属性，XAML 解析器将检查相应数据类型的类声明。例如，`Foreground` 属性使用 `Brush` 对象。`Brush` 类（及其派生类）使用 `BrushConverter`，因为 `Brush` 类被 `TypeConverter`（`TypeOf(BrushConverter)`）的属性声明所修饰。

如果在属性声明或类声明中没有关联的类型转换器，XAML 解析器会生成一个错误。

这个系统简单而灵活。如果在类级别设置类型转换器，该转换器将应用于使用该类的每个属性。另一方面，如果您想要微调特定属性的类型转换方式，则可以在属性声明中使用 `TypeConverter` 属性。

在代码中使用类型转换器在技术上是可行的，但是语法有点复杂。直接设置属性几乎总是更好——不仅更快，而且还避免了错误键入字符串的潜在错误，这些错误直到运行时才会被发现。这个问题不会影响 XAML，因为 XAML 是在编译时被解析和验证的。

![images](img/square.jpg) **注** XAML 和所有基于 XML 的语言一样，*区分大小写*。这意味着你不能用 `<按钮>` 代替 `<Button>`。然而，类型转换器通常不区分大小写，这意味着 `Foreground="White"` 和 `Foreground="white"` 具有相同的结果。

有些类定义了内容属性，允许您在开始和结束标记之间提供属性值。例如，`Button` 类将 `Content` 指定为其内容属性，这意味着该标记:

`<Button>Click Me!</Button>`

相当于这样:

`<Button Content="Click Me!"></Button>`

尽管很方便，但你更可能在标记中看到第二种方法。它不仅是 Visual Studio 在使用属性窗口配置元素时使用的标准选项，也是 Silverlight 旧版本（直到 Silverlight 4）中许多控件唯一支持的选项。

#### 复杂属性

尽管类型转换器很方便，但它们并不适用于所有场景。例如，一些属性是完全成熟的对象，具有自己的属性集。虽然可以创建类型转换器可以使用的字符串表示形式，但是这种语法可能很难使用并且容易出错。

幸运的是，XAML 提供了另一种选择：*属性元素语法*。使用 property-element 语法，可以添加一个名为 *Parent.PropertyName* 的子元素。例如，网格有一个背景属性，允许您提供一个画笔，用于绘制元素后面的区域。如果你想使用一个比纯色填充更高级的复杂笔刷，你需要添加一个名为 `Grid.Background` 的子标签，如下图所示:

```xml
<Grid x:Name="grid1">
  <Grid.Background>
    ...    
  </Grid.Background>
  ...
</Grid>
```

让这个作品成功的关键细节是句号（.）在元素名称中。这将属性与其他类型的嵌套内容区分开来。

这仍然留下了一个细节——即，一旦确定了要配置的复杂属性，如何设置它呢？诀窍是这样的。在嵌套元素中，您可以添加另一个标记来实例化一个特定的类。在八球示例中（如[图 2-1](#fig_2_1) 所示），背景用渐变填充。要定义您想要的渐变，您需要创建一个 `LinearGradientBrush` 对象。

根据 XAML 规则，您可以使用名为 `LinearGradientBrush` 的元素创建 `LinearGradientBrush` 对象:

```xml
<Grid x:Name="grid1">
  <Grid.Background>
    <LinearGradientBrush>
    </LinearGradientBrush>
  </Grid.Background>
  ...
</Grid>
```

`LinearGradientBrush` 是 Silverlight 名称空间集的一部分，因此您可以继续为您的标记使用默认的 XML 名称空间。

然而，仅仅创建 `LinearGradientBrush` 是不够的——您还需要指定渐变中的颜色。你可以通过填充 `LinearGradientBrush` 具有 `GradientStop` 对象集合的 `GradientStops` 属性来实现。同样，`GradientStops` 属性太复杂，不能仅用属性值来设置。相反，您需要依赖属性元素语法:

```xml
<Grid x:Name="grid1">
  <Grid.Background>
    <LinearGradientBrush>
      <LinearGradientBrush.GradientStops>
      </LinearGradientBrush.GradientStops>
    </LinearGradientBrush>
  </Grid.Background>
  ...
</Grid>
```

最后，您可以用一系列 `GradientStop` 对象填充 `GradientStops` 集合。每个 `GradientStop` 对象都有一个偏移和颜色属性。您可以使用普通的属性-属性语法提供这两个值:

```xml
<Grid x:Name="grid1">
  <Grid.Background>
    <LinearGradientBrush>
      <LinearGradientBrush.GradientStops>
        <GradientStop Offset="0.00" Color="Yellow" />
        <GradientStop Offset="0.50" Color="White" />
        <GradientStop Offset="1.00" Color="Purple" />
      </LinearGradientBrush.GradientStops>
    </LinearGradientBrush>
  </Grid.Background>
  ...
</Grid>
```

![images](img/square.jpg) **注意** 你可以对任何属性使用属性元素语法。但是如果属性有合适的类型转换器，通常会使用更简单的属性-属性方法。这样做可以产生更紧凑的代码。

任何一组 XAML 标签都可以用一组执行相同任务的代码语句来代替。前面显示的标记用您选择的渐变填充背景，相当于下面的代码:

```csharp
LinearGradientBrush brush = new LinearGradientBrush();
GradientStop gradientStop1 = new GradientStop();
gradientStop1.Offset = 0;
gradientStop1.Color = Colors.Yellow;
brush.GradientStops.Add(gradientStop1);
GradientStop gradientStop2 = new GradientStop();
gradientStop2.Offset = 0.5;
gradientStop2.Color = Colors.White;
brush.GradientStops.Add(gradientStop2);
GradientStop gradientStop3 = new GradientStop();
gradientStop3.Offset = 1;
gradientStop3.Color = Colors.Purple;
brush.GradientStops.Add(gradientStop3);
grid1.Background = brush;
```

#### 附加属性

除了普通属性之外，XAML 还包含了附加属性的概念，这些属性可能应用于几个元素，但是在不同的类中定义。在 Silverlight 中，附加属性经常用于控制布局。

它是这样工作的。每个控件都有自己的一组内在属性。例如，文本框具有特定的字体、文本颜色和文本内容，由字体系列、前景和文本等属性决定。当您将控件放入容器中时，它会获得附加功能，具体取决于容器的类型。例如，如果您将文本框放在网格中，您需要能够选择它所在的网格单元格。这些附加详细信息是使用附加属性设置的。

附加属性总是使用由两部分组成的名称：*DefiningType.PropertyName*。这种由两部分组成的命名语法允许 XAML 分析器区分普通属性和附加属性。

在八球示例中，附加属性允许单个元素将其自身放置在（不可见）网格中的单独行上:

```xml
<TextBox ... Grid.Row="0">
</TextBox>
<Button ... Grid.Row="1">
</Button>
<TextBox ... Grid.Row="2">
</TextBox>
```

附加属性根本不是真正的属性。它们实际上被翻译成方法调用。XAML 解析器调用如下形式的静态方法：`DefiningType.SetPropertyName()`。例如，在前面的 XAML 代码片段中，定义类型是 `Grid` 类，属性是 `Row`，所以解析器调用 `Grid.SetRow()`。

当调用 `SetPropertyName()` 时，解析器传递两个参数：正在修改的对象和指定的属性值。例如，当您设置 `Grid.Row` 属性时，XAML 分析器执行以下代码：

```csharp
Grid.SetRow(txtQuestion, 0);
```

这种模式（调用定义类型的静态方法）很方便，隐藏了实际发生的事情。乍一看，这段代码意味着行号存储在 `Grid` 对象中。然而，行号实际上存储在它应用到的对象中——在本例中是 `TextBox` 对象。

这一花招之所以奏效，是因为 `TextBox` 是从 `DependencyObject` 基类派生的，所有 Silverlight 元素也是如此。`DependencyObject` 设计用于存储几乎无限的依赖属性集合（附加属性是依赖属性的一种类型）。

事实上，`Grid.SetRow()` 方法实际上是一种快捷方式，相当于调用 `DependencyObject.SetValue()` 方法，如下所示：

```csharp
txtQuestion.SetValue(Grid.RowProperty, 0);
```

附加属性是 Silverlight 的核心成分。它们充当通用的可扩展性系统。例如，通过将 `Row` 属性定义为附加属性，可以保证它可用于任何控件。另一种选择，使它成为一个基类的一部分，比如 `FrameworkElement`，会使事情变得复杂。它不仅会使公共接口变得杂乱，只有在某些情况下才有意义的属性（在这种情况下，当一个元素在网格中使用时），还会使添加需要新属性的新类型容器变得不可能。

#### 嵌套元素

正如您所看到的，XAML 文档被安排成一个嵌套很深的元素树。在当前示例中，`UserControl` 元素包含 `Grid` 元素，`Grid` 元素包含 `TextBox` 和 `Button` 元素。

XAML 允许每个元素决定如何处理嵌套元素。这种相互作用是通过三种机制中的一种来介导的，这三种机制按以下顺序进行评估：

> *   如果父级实现了 `IList<T>`，解析器会调用 `IList<T>.Add()` 方法并传入子元素。

> *   如果父级实现了 `IDictionary<T>`，解析器会调用 `IDictionary<T>.Add()` 并传入子元素。当使用字典集合时，您还必须设置 `x:Key` 属性来为每个项目指定一个键名。

> *   如果父元素被 `ContentProperty` 属性装饰，解析器会使用子元素来设置该属性。

例如，在本章前面，您看到了 `LinearGradientBrush` 如何使用如下语法保存 `GradientStop` 对象的集合：

```xml
<LinearGradientBrush>
  <LinearGradientBrush.GradientStops>
    <GradientStop Offset="0.00" Color="Yellow" />
    <GradientStop Offset="0.50" Color="White" />
    <GradientStop Offset="1.00" Color="Purple" />
  </LinearGradientBrush.GradientStops>
</LinearGradientBrush>
```

XAML 解析器识别 `LinearGradientBrush.GradientStops` 元素是一个复杂属性，因为它包含一个句点。但是，它需要以稍微不同的方式处理内部的标签（三个 `GradientStop` 元素）。在这种情况下，分析器识别出 `GradientStops` 属性返回 `GradientStopCollection` 对象，并且 `GradientStopCollection` 实现 `IList` 接口。因此，它假设（非常正确地）应该使用 `IList.Add()` 方法将每个 `GradientStop` 添加到集合中：

```csharp
GradientStop gradientStop1 = new GradientStop();
gradientStop1.Offset = 0;
gradientStop1.Color = Colors.Yellow;
IList list = brush.GradientStops;
list.Add(gradientStop1);
```

某些属性可能支持多种类型的集合。在这种情况下，您需要添加一个指定集合类的标记，如下所示：

```xml
<LinearGradientBrush>
  <LinearGradientBrush.GradientStops>
    <GradientStopCollection>
      <GradientStop Offset="0.00" Color="Yellow" />
      <GradientStop Offset="0.50" Color="White" />
      <GradientStop Offset="1.00" Color="Purple" />
    </GradientStopCollection>
  </LinearGradientBrush.GradientStops>
</LinearGradientBrush>
```

![images](img/square.jpg) **注意** 如果集合默认为 `null`，则需要包含指定集合类的标签，从而创建集合对象。如果集合中有一个默认实例，而您只需要填充它，那么您可以省略这一部分。

嵌套内容并不总是表示集合。例如，考虑 `Grid` 元素，它包含几个其他元素：

```xml
<Grid x:Name="grid1">
  ...
  <TextBox x:Name="txtQuestion" ... >
  </TextBox>
  <Button x:Name="cmdAnswer" ... >
  </Button>
  <TextBox x:Name="txtAnswer" ... >
  </TextBox>
</Grid>
```

这些嵌套标签不对应复杂属性，因为它们不包含句点。此外，网格控件不是一个集合，所以它不实现 `IList` 或 `IDictionary`。网格支持的是 `ContentProperty` 属性，它指示应该接收任何嵌套内容的属性。从技术上讲，`ContentProperty` 属性应用于派生网格的 `Panel` 类，如下所示：

```csharp
[ContentPropertyAttribute("Children")]
public abstract class Panel : FrameworkElement
```

这表明应该使用任何嵌套元素来设置 `Children` 属性。XAML 解析器根据 `ContentProperty` 是否是集合属性来区别对待它（在这种情况下，它实现 `IList` 或 `IDictionary` 接口）。因为 `Panel.Children` 属性返回 `UIElementCollection`，而 `UIElementCollection` 实现 `IList`，所以解析器使用 `IList.Add()` 方法将嵌套内容添加到网格中。

换句话说，当 XAML 解析器遇到前面的标记时，它会创建每个嵌套元素的实例，并使用网格将它传递给 `Grid.Children.Add()` 方法：

```csharp
txtQuestion = new TextBox();
...
grid1.Children.Add(txtQuestion);

cmdAnswer = new Button();
...
grid1.Children.Add(cmdAnswer);

txtAnswer = new TextBox();
...
grid1.Children.Add(txtAnswer);
```

接下来会发生什么完全取决于控件如何实现内容属性。网格以不可见的行和列的布局显示所有的元素，你会在第 3 章中看到。

**用 `VisualTreeHelper` 浏览嵌套元素**

Silverlight 提供了一个 `VisualTreeHelper` 类，允许您遍历层次结构元素。`VisualTreeHelper` 类为此提供了三个静态方法：`GetParent()`，它返回包含指定元素的元素；`GetChildrenCount()`，它指示指定元素中嵌套了多少个元素；和 `GetChild()`，它通过索引号位置检索嵌套元素之一。

VisualTreeHelper 的优势在于它以通用的方式工作，支持所有 Silverlight 元素，不管它们使用什么内容模型。例如，您可能知道列表控件通过 `items` 属性公开项，布局容器通过 `children` 属性提供它们的子级，内容控件通过 `content` 属性公开嵌套的内容元素，但是只有 `VisualTreeHelper` 可以使用相同的无缝代码对这三者进行挖掘。

使用 `VisualTreeHelper` 的缺点是它获得了元素的视觉组成的每个细节，包括一些对其功能不重要的细节。例如，当您使用 `VisualTreeHelper` 浏览 `ListBox` 时，您可能会遇到一些您不感兴趣的低级细节，例如它的边框、使其可滚动的 `ScrollViewer` 以及将项目排列在离散行中的网格。出于这个原因，使用 `VisualTreeHelper` 的唯一可行的方法是使用递归代码——本质上，您一直在树中挖掘，直到找到您感兴趣的元素类型，然后对其进行操作。以下示例使用此技术清除元素层次结构中的所有文本框:

```
private void Clear(DependencyObject element)

{

    // If this is a text box, clear the text.

    TextBox txt = element as TextBox;

    if (txt != null) txt.Text = "";

    // Check for nested children.

    int children = VisualTreeHelper.GetChildrenCount(element);

    for (int i = 0; i < children; i++)

    {

        DependencyObject child = VisualTreeHelper.GetChild(element, i);

        Clear(child);

    }

}
```

要将其设置为动态，请使用您想要检查的最顶层对象调用 `Clear()` 方法。下面是如何剖析整个当前页面:

```
Clear(this);
```

#### 事件

到目前为止，您看到的所有属性都映射到属性。但是，属性也可以用于附加事件处理程序。其语法是 `事件名称` =" `事件处理方法名称`。

例如，按钮控件提供了一个单击事件。您可以像这样附加一个事件处理程序:

```
<Button ... Click="cmdAnswer_Click">
```

这假定代码隐藏类中有一个名为 `cmdAnswer_Click` 的方法。事件处理程序必须具有正确的签名(即，它必须与 `Click` 事件的委托相匹配)。下面是实现这一目的的方法:

```
private void cmdAnswer_Click(object sender, RoutedEventArgs e)

{

    AnswerGenerator generator = new AnswerGenerator();

    txtAnswer.Text = generator.GetRandomAnswer(txtQuestion.Text);

}
```

在许多情况下，您将使用属性来设置属性并在同一个元素上附加事件处理程序。Silverlight 总是遵循相同的顺序:首先设置 `Name` 属性(如果设置了的话)，然后附加任何事件处理程序，最后设置属性。这意味着任何响应属性更改的事件处理程序都将在第一次设置属性时触发。

#### 完整的八球例子

现在你已经考虑了 XAML 的基本原理，你已经知道了足够的信息来浏览图 2-1 中的页面定义。以下是完整的 XAML 标记:

```
<UserControl x:Class="EightBall.MainPage"

 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

  <Grid x:Name="grid1">

    <Grid.RowDefinitions>

      <RowDefinition Height="*" />

      <RowDefinition Height="Auto" />

      <RowDefinition Height="*" />

    </Grid.RowDefinitions>

    <TextBox VerticalAlignment="Stretch" HorizontalAlignment="Stretch"

     Margin="10,10,13,10" x:Name="txtQuestion"

     TextWrapping="Wrap" FontFamily="Verdana" FontSize="24"

     Grid.Row="0" Text="[Place question here.]">

    </TextBox>

    <Button VerticalAlignment="Top" HorizontalAlignment="Left"

     Margin="10,0,0,20" Width="127" Height="23" x:Name="cmdAnswer"

     Click="cmdAnswer_Click" Grid.Row="1" Content="Ask the Eight Ball">

    </Button>

    <TextBox VerticalAlignment="Stretch" HorizontalAlignment="Stretch"

     Margin="10,10,13,10" x:Name="txtAnswer" TextWrapping="Wrap"

     IsReadOnly="True" FontFamily="Verdana" FontSize="24" Foreground="Green"

     Grid.Row="2" Text="[Answer will appear here.]">

    </TextBox>

    <Grid.Background>

      <LinearGradientBrush>

        <LinearGradientBrush.GradientStops>

          <GradientStop Offset="0.00" Color="Yellow" />

          <GradientStop Offset="0.50" Color="White" />

          <GradientStop Offset="1.00" Color="Purple" />

        </LinearGradientBrush.GradientStops>

      </LinearGradientBrush>

    </Grid.Background>

  </Grid>

</Window>
```

请记住，您可能不会为图形丰富的用户界面手动编写 XAML——这样做将是令人无法忍受的乏味。但是，您可能有充分的理由编辑 XAML 代码，以做出在设计器中难以完成的更改。你可能还会发现自己在回顾 XAML，以便更好地了解一个页面是如何工作的。

### XAML 资源

Silverlight 包括一个与 XAML 紧密集成的资源系统。使用资源，您可以执行以下操作:

> *   *Create invisible objects* : This is useful if other elements use these objects. For example, you can create a data object as a resource, and then use data binding to display its information in several elements.

> *   *Reuse object* : Once you define a resource, you can draw several elements on it. For example, you can define a brush for coloring multiple shapes. Later in this book, you will use resources to define styles and templates that can be reused between elements.

> *   *Concentrate on details* : Sometimes, it is easier to put frequently changed information in one place (a resource part) than to scatter it in complex tag files, because the latter is more difficult to track and change.

资源系统不应该与*汇编资源*混淆，汇编资源是可以嵌入到你编译的 Silverlight 汇编中的数据块。例如，添加到项目中的 XAML 文件作为程序集资源嵌入。你会在第 6 章的[中了解到更多关于装配资源的信息。](06.html#ch6)

#### 资源收集

每个元素都包含一个 `Resources` 属性，该属性存储资源的字典集合。`resources` 集合可以保存任何类型的对象，通过字符串进行索引。

尽管每个元素都包含 `Resources` 属性，但是定义资源最常见的方式是在页面级别。这是因为每个元素都可以访问它自己的资源集合中的资源以及它所有父元素的资源集合中的资源。因此，如果您在页面中定义了一个资源，页面上的所有元素都可以使用它。

例如，考虑八个球的例子。目前，绘制网格背景的 `GradientBrush` 是内联定义的(换句话说，它是在同一位置定义和设置的)。但是，您可以选择将画笔从网格标记中取出，并将其放入资源集合中:

```xml
<UserControl x:Class="EightBall.MainPage"
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <UserControl.Resources>
    <LinearGradientBrush x:Key="BackgroundBrush">
      <LinearGradientBrush.GradientStops>
        <GradientStop Offset="0.00" Color="Yellow" />
        <GradientStop Offset="0.50" Color="White" />
        <GradientStop Offset="1.00" Color="Purple" />
      </LinearGradientBrush.GradientStops>
    </LinearGradientBrush>
  </UserControl.Resources>
  ...
</UserControl>
```

唯一重要的新细节是添加到画笔中的 `Key` 属性(前面有 `x:` 名称空间前缀，将其放在 XAML 名称空间中，而不是 Silverlight 名称空间中)。`Key` 属性指定画笔在资源集合中的索引名称。您可以使用任何您想要的名称，只要您在需要检索资源时使用相同的名称。根据资源的功能(不会改变)而不是实现的具体细节(可能会改变)来命名资源是一个好主意。因此，`BackgroundBrush` 比 `LinearGradientBrush` 或 `ThreeColorBrush` 更好。

![images](img/square.jpg) **注意**你可以实例化任何。NET 类(包括您自己的自定义类)，只要它是 XAML 友好的。这意味着它需要有一些基本特征，比如一个公共的零参数构造函数和可写属性。

要在 XAML 标记中使用资源，您需要一种引用它的方法。这是通过使用一个*标记扩展*来完成的——一种以非标准方式设置属性的特殊类型的语法。标记扩展扩展了 XAML 语言，可以通过它们的花括号识别。要使用资源，可以使用名为 `StaticResource` 的标记扩展:

```xml
<Grid x:Name="grid1" Background="{StaticResource BackgroundBrush}">
```

这种重构并没有缩短八球示例所需的标记。然而，如果你需要在多个元素中使用同一个笔刷，资源方法是避免重复相同细节的最好方法。即使你不使用画笔超过一次，如果你的用户界面包括许多可能改变的图形细节，你可能仍然喜欢这种方法。例如，通过将所有画笔放在资源集合的前面和中心，您将更容易找到它们并更改它们。在 XAML，一些开发人员使用 `resources` 集合来设置他们创建的几乎每个复杂对象的属性。

![images](img/square.jpg) **注**静态*一词*源于 WPF 有两种资源，静态和动态。但是，Silverlight 只包含静态资源。

**自定义标记扩展**

Silverlight 5 打开了*自定义标记扩展*的大门，它可以用您的自定义快捷方式扩展 XAML 语言。自定义标记扩展对于构建扩展 Silverlight 的附加框架的人特别有用。

若要生成自定义标记扩展，请创建一个从 `MarkupExtension`(在 `System.Windows.Markup` 命名空间中)派生的类。这门课将由两件事组成。首先，它可以包含属性，这些属性是 XAML 解析器根据您的标记设置的。其次，它包含 `ProvideValue()` 方法，您可以覆盖该方法以将最终对象返回给 XAML 解析器。例如，考虑 `StaticResource` 标记扩展。它包括一个 `ResourceKey` 属性，该属性接受键名的文本(如“BackgroundBrush”)。当 XAML 解析器仔细检查这段标记时，它创建 `StaticResourceExtension` 对象，相应地设置其 `ResourceKey` 属性，然后调用 `ProvideValue()`。然后，`ProvideValue()` 方法搜索匹配的对象，并将其返回给 XAML 解析器。

尽管在本书中你会用到大量的标记扩展，但你不会自己创建。如果您对定制标记扩展有意义的一些特殊场景感兴趣，您可以在网上找到一些很好的例子。有关支持本地化的自定义标记扩展的示例，请参见`[http://tinyurl.com/6xwv3se](http://tinyurl.com/6xwv3se)`。有关简化托管扩展性框架的标记扩展，请参见`[http://tinyurl.com/6xm2sv5](http://tinyurl.com/6xm2sv5)`。关于可以创建打包 URIs 的标记扩展，在第 6 章的[中有解释，参见](06.html#ch6)`[http://tinyurl.com/6djjnyd](http://tinyurl.com/6djjnyd)`(尽管这个扩展是为 WPF 设计的，需要稍加调整才能在 Silverlight 中工作)。

#### 资源的层级

每个元素都有自己的资源集合，Silverlight 对元素树进行递归搜索，以找到所需的资源。例如，假设您有以下标记:

```xml
<UserControl x:Class="Resources.ResourceHierarchy"
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
 Width="400" Height="300">
  <Grid x:Name="LayoutRoot" Background="White">
    <StackPanel>
      <StackPanel.Resources>
        <LinearGradientBrush x:Key="ButtonFace">
          <GradientStop Offset="0.00" Color="Yellow" />
          <GradientStop Offset="0.50" Color="White" />
          <GradientStop Offset="1.00" Color="Purple" />
        </LinearGradientBrush>
      </StackPanel.Resources>
      <Button Content="Click Me First" Margin="5"
       Background="{StaticResource ButtonFace}"></Button>
      <Button Content="Click Me Next" Margin="5"
       Background="{StaticResource ButtonFace}"></Button>
    </StackPanel>
  </Grid>
</UserControl>
```

图 2-2 显示了这个标记创建的页面。

![images](img/9781430234791_Fig02-02.jpg)

***图 2-2。**用一支笔刷给两个按钮上色*

这里，两个按钮都将其背景设置为相同的资源。当遇到这个标记时，Silverlight 将检查按钮本身的资源集合，然后检查 `StackPanel`(定义它的地方)。如果 `StackPanel` 没有包含正确的资源，Silverlight 将继续搜索网格的资源集合，然后是 `UserControl`。如果仍然没有找到具有正确名称的资源，Silverlight 将通过检查 `App.xaml` 文件的 `<Application.Resources>` 部分中定义的应用资源来结束:

```xml
<Application
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
 x:Class="SilverlightApplication1.App">
```

<content>
### `<Application.Resources>`

```xml
<LinearGradientBrush x:Key="ButtonFace">
    <LinearGradientBrush.GradientStops>
        <GradientStop Offset="0.00" Color="Yellow" />
        <GradientStop Offset="0.50" Color="White" />
        <GradientStop Offset="1.00" Color="Purple" />
    </LinearGradientBrush.GradientStops>
</LinearGradientBrush>
```

`</Application.Resources>`

`</Application>`

将资源放在应用集合中的好处是，它们完全从页面的标记中移除，并且可以在整个应用中重用。在这个例子中，如果你打算在多个页面中使用画笔，这是一个很好的选择。

![images](img/square.jpg) **注意**在创建一个应用资源之前，要考虑复杂度和重用之间的权衡。添加应用资源可以让您更好地重用，但是它增加了复杂性，因为不能立即清楚哪些页面使用了给定的资源。(从概念上来说，它和一个有太多全局变量的旧式 C++程序是一样的。)如果您的对象被广泛重用，一个好的指导原则是使用应用资源。如果只在两三个页面中使用，考虑在每个页面中定义资源。

在标记中定义资源时，顺序很重要。经验法则是，在标记中引用资源之前，它必须出现。这意味着，尽管将`<StackPanel.Resources>`部分放在声明按钮的标记之后是完全有效的(从标记的角度来看),但这一更改将破坏当前的示例。当 XAML 解析器遇到对它不知道的资源的引用时，它抛出一个异常。

有趣的是，只要不在同一个集合中多次使用同一个资源名称，资源名称就可以重用。在这种情况下，Silverlight 使用它首先找到的资源。这允许您在应用资源集合中定义一个资源，然后在某些带有替换项的页面中用替换项有选择地重写它。

#### 访问代码中的资源

通常，您将在标记中定义和使用资源。但是，如果需要，您可以在代码中使用资源集合。最直接的方法是通过名称在适当的集合中查找您需要的资源。例如，如果您将`LinearGradientBrush`存储在关键字名称为`ButtonFace`的`<UserControl.Resources>`部分中，您可以使用如下代码:

```csharp
LinearGradientBrush brush = (LinearGradientBrush)this.Resources["ButtonFace"];

// Swap the color order.

Color color = brush.GradientStops[0].Color;

brush.GradientStops[0].Color = brush.GradientStops[2].Color;

brush.GradientStops[2].Color = color;
```

当你以这种方式改变一个资源时，每个使用该资源的元素会自动更新自身(见[图 2-3](#fig_2_3) )。换句话说，如果你有四个按钮使用`ButtonFace`笔刷，当这段代码运行时，它们都将得到反色。

![images](img/9781430234791_Fig02-03.jpg)

***图 2-3。**改变资源*

然而，有一个限制。因为 Silverlight 不支持动态资源，所以不允许您更改资源引用。这意味着您不能用新对象替换资源。下面是一个违反这一规则的代码示例，它将生成一个运行时错误:

```csharp
SolidColorBrush brush = new SolidColorBrush(Colors.Yellow);

this.Resources["ButtonFace"] = brush;
```

您可以通过添加`name`属性为您的资源命名，而不是在`Resources`集合中查找您想要的对象。然后，您可以在代码中通过名称直接访问它。但是，不能在同一个对象上同时设置名称和键，`StaticResource`标记扩展只识别键。因此，如果您创建一个命名资源，您将无法在带有`StaticResource`引用的标记中使用它。由于这个原因，使用键更为常见。

#### 用资源字典组织资源

如果您想在多个项目之间共享资源，或者只是改进一个复杂的、资源负载的项目的组织，您可以创建一个*资源字典*。资源字典只是一个 XAML 文档，它除了存储一组资源之外什么也不做。要在 Visual Studio 中创建资源字典，请在解决方案资源管理器中右键单击您的项目，选择“添加![images](img/arrow.jpg)新项”，选择 Silverlight 资源字典模板，提供您喜欢的任何名称，然后单击“添加”。

下面是一个名为`ElementBrushes.xaml`的资源字典示例，它定义了一个资源:

```xml
<ResourceDictionary
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <LinearGradientBrush x:Key="ButtonFace">
    <LinearGradientBrush.GradientStops>
      <GradientStop Offset="0.00" Color="Yellow" />
      <GradientStop Offset="0.50" Color="White" />
      <GradientStop Offset="1.00" Color="Purple" />
    </LinearGradientBrush.GradientStops>
  </LinearGradientBrush>
</ResourceDictionary>
```

要使用资源字典，您需要将它合并到应用中某个位置的资源集合中。您可以在特定页面中这样做，但更常见的是将其合并到应用的资源集合中，如下所示:

```xml
<Application
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
 x:Class="SilverlightApplication1.App">
  <Application.Resources>
    <ResourceDictionary>
      <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="ElementBrushes.xaml" />
      </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
  </Application.Resources>
</Application>
```

`MergedDictionaries`集合是`ResourceDictionary`对象的集合，您希望用它来补充您的资源集合。在这个例子中，只有一个，但是你可以任意组合。如果您想在资源字典中添加自己的资源*和* merge，只需将资源放在`MergedProperties`部分之前或之后，如下所示:

```xml
<Application.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
      <ResourceDictionary Source="BasicBrushes.xaml" />
      <ResourceDictionary Source="ButtonBrushes.xaml" />
    </ResourceDictionary.MergedDictionaries>
    <LinearGradientBrush x:Key="GraphicalBrush1" ... ></LinearGradientBrush>
    <LinearGradientBrush x:Key="GraphicalBrush2" ... ></LinearGradientBrush>
  </ResourceDictionary>
</Application.Resources>
```

![images](img/square.jpg) **注意**正如您之前了解到的，将同名的资源存储在不同但重叠的资源集合中是完全合理的。然而，合并使用相同资源名称的资源字典是不可接受的。如果有重复的，在编译应用时会收到一个异常。

使用资源字典的一个原因是定义应用外观的样式，您可以将这些样式动态应用于您的控件。(你将在第 14 章中学习如何发展这项技术。)另一个原因是存储需要本地化的内容(比如错误消息字符串)。

### 元素对元素绑定
</content>

在上一节中，您看到了如何使用 `StaticResource` 标记扩展，它为 XAML 提供了额外的功能（在这种情况下，能够轻松地引用在标记中其他地方定义的资源）。在本书的示例中，您将看到 `StaticResource` 的工作。另一个大量使用的标记扩展是绑定表达式，它建立了一种将信息从源对象传递到目标控件的关系。

在第 20 章中，您将使用绑定表达式创建数据绑定页面，允许用户查看和编辑链接数据对象中的信息。但是在本章中，您将快速了解一个更基本的技能——用绑定表达式将两个元素连接在一起的能力。

### 单向绑定

为了理解如何将一个元素绑定到另一个元素，考虑一下图 2-4 所示的简单窗口。它包含两个控件：一个 `Slider` 和一个带有单行文本的 `TextBlock`。如果向右拉动滑块中的滑块，文本的字体大小会立即增大。如果你向左拉，字体就会变小。

![images](img/9781430234791_Fig02-04.jpg)

**图 2-4。** 通过数据绑定链接控件

显然，使用代码创建这种行为并不困难。你只会对滑块做出反应。`ValueChanged` 事件并将当前值从滑块复制到 `TextBlock`。然而，数据绑定使它变得更加容易。

使用数据绑定时，不需要对源对象（在本例中是滑块）进行任何更改。就像平常一样，只需将其配置为正确的取值范围。

```xml
<Slider x:Name="sliderFontSize" Margin="3"
    Minimum="1" Maximum="40" Value="10">
</Slider>
```

绑定是在 `TextBlock` 元素中定义的。不使用文字值来设置 `FontSize`，而是使用绑定表达式，如下所示：

```xml
<TextBlock Margin="10" Text="Simple Text" x:Name="lblSampleText"
    FontSize="{Binding ElementName=sliderFontSize, Path=Value}" >
</TextBlock>
```

数据绑定表达式使用 XAML 标记扩展（因此有花括号）。您以单词 `Binding` 开始，后跟任何构造函数参数（本例中没有），然后是您想要通过名称设置的属性列表——在本例中是 `ElementName` 和 `Path`。`ElementName` 表示源元素。`Path` 指示源元素中的属性。因此，这个绑定表达式从滑块复制值。值属性添加到 `TextBlock`。`FontSize` 属性。

![images](img/square.jpg) **提示** 路径可以指向一个属性的一个属性（例如 `FontFamily.Source`）或属性使用的索引器（例如，`Content.Children[0]`）。还可以通过将属性名括在括号中来引用附加的属性（在另一个类中定义但应用于绑定元素的属性）。例如，如果您绑定到一个放置在网格中的元素，那么路径 `(Grid.Row)` 检索放置它的行号。

数据绑定的一个很好的特性是，无论源文件如何修改，目标文件都会自动更新。在本例中，只能以一种方式修改源，即通过用户与滑块的交互。但是，考虑一下这个例子的一个稍微修改的版本，它添加了几个按钮，每个按钮都将一个预设值应用到滑块上。单击其中一个按钮，这段代码将运行：

```csharp
private void cmd_SetLarge(object sender, RoutedEventArgs e)
{
    sliderFontSize.Value = 30;
}
```

这段代码设置滑块的值，进而通过数据绑定强制更改文本的字体大小。这与您自己移动滑块的效果相同。

然而，这段代码并不能很好地工作：

```csharp
private void cmd_SetLarge(object sender, RoutedEventArgs e)
{
    lblSampleText.FontSize = 30;
}
```

它直接设置文本框的字体。因此，滑块位置不会更新以匹配。更糟糕的是，这会清除字体大小绑定，并用文字值替换它。如果您现在移动滑块，文本块根本不会改变。

### 双向绑定

有趣的是，有一种方法可以迫使价值双向流动：从源到目标*和从目标到源*。诀窍是设置绑定的 `Mode` 属性。这是一个经过修改的双向绑定，允许您将更改应用到源或目标，并让等式的另一部分自动更新：

```xml
<TextBlock Margin="10" Text="Simple Text" Name="lblSampleText"
    FontSize="{Binding ElementName=sliderFontSize, Path=Value, Mode=TwoWay}" >
</TextBlock>
```

在这个例子中，没有理由使用双向绑定，因为你可以通过操作滑块的值来解决问题，而不是改变 `TextBlock` 的字体大小。然而，考虑这个例子的一个变化，包括一个用户可以精确设置字体大小的文本框（见[图 2-5](#fig_2_5) ）。

![images](img/9781430234791_Fig02-05.jpg)

**图 2-5。** 与文本框双向绑定

这里，文本框需要使用双向绑定，因为它既接收绑定的数据值，又设置它。当用户拖动滑块（或单击按钮）时，文本框会收到新的滑块值。当用户在文本框中键入新值时，绑定会将该值复制到滑块。

下面是您需要的双向绑定表达式：

```xml
<TextBox Text="{Binding ElementName=lblSampleText, Path=FontSize, Mode=TwoWay}">
</TextBox>
```

![images](img/square.jpg) **注意** 如果你用这个例子做实验，你会发现文本框只有在失去焦点的时候才会把它的值应用到滑块上。这是 Silverlight 中默认的更新行为，但是你可以通过在用户输入时强制立即更新来改变它——这个技巧你会在第 20 章中学到。

在第 20 章中，你会学到更多关于数据绑定的知识，当你把数据对象和集合加入到这个混合体中的时候。但是这个例子说明了两个要点——绑定扩展如何通过将不同对象的属性绑定在一起的能力来增强 XAML，以及如何在不需要代码的情况下创建基本的元素同步效果。

### 最后一个字

在本章中，您浏览了一个简单的 XAML 文件，同时学习了 XAML 的语法规则。您还考虑了 Silverlight 用来增强 XAML 的两个标记扩展：用于引用资源的 `StaticResource` 扩展和用于连接不同对象中的属性的 `Binding` 扩展。

当你设计一个应用时，你不需要手写你所有的 XAML。相反，您可以使用诸如 Visual Studio 或 Expression Blend 之类的工具来拖放页面。基于此，你可能会怀疑是否值得花这么多时间研究 XAML 的句法。答案是响亮的*是*。理解 XAML 对于 Silverlight 应用设计至关重要。理解 XAML 将帮助你学习 Silverlight 的关键概念，并确保你得到你真正想要的标记。更重要的是，至少用一些手写的 XAML 就可以轻松完成许多任务。在 Visual Studio 中，这些任务包括定义资源、创建控件模板、编写数据绑定表达式和定义动画。Expression Blend 有更好的设计支持，但在许多情况下，手动进行更改仍然比费力地通过一系列窗口更快。