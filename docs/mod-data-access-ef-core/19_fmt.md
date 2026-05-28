# 十九、商业工具

本章介绍了可用于实体框架核心的商业工具。我绝不参与这些工具的开发或分发。

## 实体框架核心动力工具

微软为经典的实体框架提供了强大的工具，但是实体框架核心的重新发布现在由外部开发者实现。实体框架 Core Power Tools 是 Visual Studio 2017 的免费扩展。

|   | ![A461790_1_En_19_Figa_HTML.jpg](img/A461790_1_En_19_Figa_HTML.jpg) |
| --- | --- |
| 工具名称 | 实体框架核心动力工具 |
| 网站 | [`https://www.visualstudiogallery.msdn.microsoft.com/9674e1bb-d942-446a-9059-a8b4bd18dde2`](https://www.visualstudiogallery.msdn.microsoft.com/9674e1bb-d942-446a-9059-a8b4bd18dde2) |
| 制造商 | 埃里克·埃斯基科夫·詹森(MVP)， [`https://github.com/ErikEJ`](https://github.com/ErikEJ) |
| 免费版本 | 是 |
| 商业版 | 不 |

### 特征

安装后，可以通过 Visual Studio 解决方案资源管理器中项目的上下文菜单来访问实体框架核心功能工具(图 19-1 )。该附件提供以下功能:

![A461790_1_En_19_Fig1_HTML.jpg](img/A461790_1_En_19_Fig1_HTML.jpg)

图 19-1

Entity Framework Core Power Tools in the context menu of a project in Solution Explorer

*   用于对 SQL Server、SQL Compact 和 SQLite 中的现有数据库进行反向工程的图形用户界面
*   为给定的实体框架核心上下文创建图表的能力
*   为数据库模式创建图表的能力
*   显示 SQL DDL 命令的能力，用于为实体框架核心上下文及其实体类创建数据库模式

### 使用实体框架核心工具进行逆向工程

实体框架核心动力工具逆向工程由三个步骤组成。第一步，通过 Visual Studio 的标准对话框选择数据库(图 19-2 )。在第二步中，您选择桌子(图 19-3 )。您可以将表格选择保存为文本文件，并为新的调用重新加载(图 19-4 )。在第三步中，您设置选项，这些选项也是`Scaffold-DbContext` cmdlet 所允许的(图 19-5 )。之后，代码生成与`Scaffold-DbContext`中的相同(图 19-6 )。

Note

就像使用`Scaffold-DbContext`一样，在数据库改变后更新程序代码(从数据库更新模型)不是由 Power Tools 实现的。

![A461790_1_En_19_Fig2_HTML.jpg](img/A461790_1_En_19_Fig2_HTML.jpg)

图 19-2

Reverse engineering with Entity Framework Core Power Tools (step 1)

![A461790_1_En_19_Fig3_HTML.jpg](img/A461790_1_En_19_Fig3_HTML.jpg)

图 19-3

Reverse engineering with Entity Framework Core Power Tools (step 2)

![A461790_1_En_19_Fig4_HTML.jpg](img/A461790_1_En_19_Fig4_HTML.jpg)

图 19-4

Storage of the table selection in a text file

![A461790_1_En_19_Fig5_HTML.jpg](img/A461790_1_En_19_Fig5_HTML.jpg)

图 19-5

Reverse engineering with Entity Framework Core Power Tools (step 3)

![A461790_1_En_19_Fig6_HTML.jpg](img/A461790_1_En_19_Fig6_HTML.jpg)

图 19-6

Generated code with Entity Framework Core Power Tools reverse engineering

### 带有实体框架核心功能工具的图表

图 19-7 显示了实体框架核心模型的图形表示，作为一个由命令 Add DbContext Model Diagram 生成的有向图标记语言(DGML)文件。

![A461790_1_En_19_Fig7_HTML.jpg](img/A461790_1_En_19_Fig7_HTML.jpg)

图 19-7

Entity Framework Core model as a diagram with Entity Framework Core Power Tools

你也可以在运行时用扩展方法`AsDgml()`生成这个图，这个扩展方法在 NuGet 包`ErikEJ.EntityFrameworkCore.DgmlBuilder`中可用(清单 19-1 )。

```cs
using System;

namespace EFC_PowerTools
{
 class Program
 {
  static void Main(string[] args)
  {
   using (var ctx = new Wwwingsv2_ENContext())
   {
    var path = System.IO.Path.GetTempFileName() + ".dgml";
    System.IO.File.WriteAllText(path, ctx.AsDgml(), System.Text.Encoding.UTF8);
    Console.WriteLine("file saved:" + path);
   }

  }
 }
}
```

Listing 19-1Using AsDgml( )

## linqpad

语言集成查询(LINQ)因其静态类型而受到开发人员的欢迎。但是总是不得不运行编译器来尝试 LINQ 命令是很烦人的。当您在 Microsoft SQL Server 管理中使用查询编辑器时，您输入一个 SQL 命令，按 F5 键(或单击“执行”)，然后查看结果。微软曾经想过让 LINQ 的实体以同样的方式在 Management Studio 中运行实体框架，但至今没有任何成果。

第三方工具 LINQPad 允许 LINQ 命令的交互输入和在编辑器中的直接执行。您可以对 RAM 中的对象(对象的 LINQ)、实体框架/实体框架核心和各种其他 LINQ 提供者执行 LINQ 命令。

|   | ![A461790_1_En_19_Figb_HTML.jpg](img/A461790_1_En_19_Figb_HTML.jpg) |
| --- | --- |
| 工具名称 | linqpad |
| 网站(全球资讯网的主机站) | [`www.linqpad.net`](http://www.linqpad.net) |
| 制造商 | 约瑟夫·阿尔巴哈里，澳大利亚 |
| 免费版本 | 是 |
| 商业版 | 起价 45 美元 |

LINQPad 是免费的免费软件版本。但是如果你想享受 Visual Studio 风格的智能感知输入支持，你必须购买专业版或高级版。在高级版本中，也有许多包含的程序代码片段。同样，在高级版本中，您可以使用几个数据库来定义查询。当前版本 5 的系统要求是。NET 框架 4.6。只有 5MB 的大小，这个应用是非常轻量级的。该工具的作者说，“当你安装它的时候，它不会减慢你的电脑速度！”

### 使用 LINQPad

LINQPad 在左上角显示一个连接窗口(见图 19-8 )。在下面，您可以从提供的示例集合中进行选择(简单地说，来自 C# 6.0 这本书)或者保存您自己的命令(在我的查询下)。在主区域你会发现编辑器在顶部，输出区域在底部(见图 19-8 的中间/右侧)。

LINQPad 支持 C#、Visual Basic 的语法。NET，和 F# 以及 SQL 和实体 SQL(后者只针对经典的实体框架)。

![A461790_1_En_19_Fig8_HTML.jpg](img/A461790_1_En_19_Fig8_HTML.jpg)

图 19-8

LINQPad in action with LINQ to Objects

### 包括数据源

## 实体框架核心与 LINQPad

要针对实体框架核心上下文运行 LINQ 命令，必须使用添加连接添加连接。然而，该对话框目前仅显示 LINQ 到 SQL 和经典实体框架的驱动程序。通过查看更多驱动程序，您可以下载实体框架核心的驱动程序(图 19-9 )。

![A461790_1_En_19_Fig9_HTML.jpg](img/A461790_1_En_19_Fig9_HTML.jpg)

图 19-9

Adding Entity Framework Core drivers for LINQPad

添加驱动程序后，您应该能够选择实体框架核心(图 19-10 )。

![A461790_1_En_19_Fig10_HTML.jpg](img/A461790_1_En_19_Fig10_HTML.jpg)

图 19-10

Selecting Entity Framework Core as the LINQPad driver

选择提供者之后，您必须集成一个实体框架核心上下文。为此，使用浏览(见图 19-11 )来选择一个实现这种上下文的. NET 程序集。

**Note**

`LINQPad` 本身不为实体框架和实体框架核心创建上下文类。您总是需要使用 `Visual Studio` 或其他工具来创建和编译这样的类。

![A461790_1_En_19_Fig11_HTML.jpg](img/A461790_1_En_19_Fig11_HTML.jpg)

图 19-11

An Entity Framework Core context class has been selected

合并上下文后，你可以在 `LINQPad` 的左边看到现有的实体类(图 19-12 )。

![A461790_1_En_19_Fig12_HTML.jpg](img/A461790_1_En_19_Fig12_HTML.jpg)

图 19-12

After incorporating the context class

### 执行 LINQ 命令

一些命令可以直接从实体类的上下文菜单中执行(见图 19-13 )。

![A461790_1_En_19_Fig13_HTML.jpg](img/A461790_1_En_19_Fig13_HTML.jpg)

图 19-13

Predefined commands in the context menu of the entity class

在查询区域，您甚至可以输入命令(在支持输入的商业版本中)。图 19-14 显示了一个带有条件、预测和急切加载的 LINQ 命令。在急切加载的情况下，结果视图是分层的。

![A461790_1_En_19_Fig14_HTML.jpg](img/A461790_1_En_19_Fig14_HTML.jpg)

图 19-14

Execution of a custom LINQ command in LINQPad

除了结果视图之外，还可以在输出区域的其它选项卡中以下列格式显示“LINQ 到实体”命令:

*   lambda 语法中的 LINQ 命令

*   SQL 形式的 LINQ 命令

*   微软中间语言(IL)中的 LINQ 命令

*   LINQ 命令作为表达式树

### 节约

查询可以保存为文件扩展名为`.linq`的文本文件。

结果可以导出为 HTML、Word 和 Excel 格式。

### 其他 LINQPad 驱动程序

除了实体框架和实体框架核心驱动程序之外，`LINQPad` 还提供其他工具的驱动程序，如下所示:

*   开放数据协议(OData)源

*   关系数据库 Oracle、MySQL、SQLite、RavenDB

*   云服务微软 StreamInsight 和 Azure 表存储

*   Windows 事件跟踪(ETW)

*   ORM mappers Mindscape LightSpeed、LLBLGen Pro、DevExpress XPO、DevForce

*   NoSQL 数据库文件数据库

### 交互式程序代码输入

除了运行 LINQ 命令之外，`LINQPad` 工具还可以执行任何其他 `C#`、`F#` 和 `Visual Basic` 命令。可以在语言下选择表达模式和陈述模式。表达式模式捕捉单个表达式，然后打印结果，如`System.DateTime.Now.ToString(new System.Globalization.CultureInfo("ya-JP"))`所示。这些表达式应该以分号结束。一次只能做一个表情。如果编辑器中有多个表达式，必须首先标记要执行的表达式。

另一方面，在语句模式下，记录完整的程序代码片段，每个命令以分号结束。你用`Console.WriteLine()`发出命令。清单 19-2 显示了一个小的测试程序。

```cs
<Query Kind="Statements" />

for (int i = 0; i < 10; i++)
{
    Console.WriteLine(i);
}
```

Listing 19-2Small Test Program for LINQPad

也定义你自己的类型(`z.Classes`；见清单 19-3 是可能的。但是，请注意，`LINQPad` 将捕获的代码嵌入到自己的默认代码中。因此，以下规则适用:

*   要执行的主程序代码必须在顶部。

*   在下面的类型定义之前，它必须用一个额外的花括号括起来。

*   类型定义必须在末尾，并且最后一个类型定义不能有右花括号。

因此，在内部，`LINQPad` 显然用顶部的`main()`和底部的花括号来补充类型定义。

```cs
<Query Kind="Statements" />

var e = new Result() { a = 1, b = 20 };

for (int i = 0; i < e.b; i++)
{
    e.a += i;
    Console.WriteLine(i + ";" + e.a);
}
} // This extra parenthesis is required!

// The type definition must be after the main program!
class Result
{
    public int a { get; set; }
    public int b { get; set; }
// // here you have to omit the parenthesis!
```

Listing 19-3Small Test Program for LINQPad with Class Definition

### LINQPad 的结论

`LINQPad` 是一个非常有用的工具，可以用来学习 LINQ、测试 LINQ 命令，通常还可以用来测试 `C#`、`Visual Basic` 和 `F#` 中的命令，而无需启动像 `Visual Studio` 这样的重量级程序或在现有项目中安装一个变通例程。由于实用的导出功能，`LINQPad` 不仅可以用于开发，还可以在日常实践中用作专门的数据库查询工具。

## 实体开发者

微软还没有为实体框架核心提供 GUI 开发工具。DevArt 和产品实体开发人员已经弥合了这一差距。

在过去，DevArt 为经典的实体框架提供了比微软本身更多的工具功能。现在，它又以实体框架核心工具领先。Entity Developer 通过图形设计器支持实体框架核心中的反向工程和正向工程。

|   | ![A461790_1_En_19_Figc_HTML.jpg](img/A461790_1_En_19_Figc_HTML.jpg) |
| :--- | :--- |
| 工具名称 | 实体开发者 |
| 网站 | [`www.devart.com/entitydeveloper`](http://www.devart.com/entitydeveloper) |
| 制造商 | 捷克共和国德瓦特 |
| 免费版本 | 是 |
| 商业版 | 99.95 美元起 |

图 19-15 显示了可用的产品变型。免费速成版最多可以管理十个表的模型。

![A461790_1_En_19_Fig15_HTML.jpg](img/A461790_1_En_19_Fig15_HTML.jpg)

图 19-15

Variants of Entity Developer

安装 Entity Developer 时，除了独立的 Entity Developer 应用之外，安装程序已经提供了与 `Visual Studio 2015` 和 `Visual Studio 2017` 的 VSIX 集成。这个应用非常小，需要大约 60MB 的磁盘空间。

### 选择 ORM 技术

根据安装的变体，Entity Developer 在启动时提供不同的 ORM 技术。对于实体框架核心，创建一个`.efml`文件，对于经典实体框架，创建一个`.edml`文件，对于 Telerik 数据访问，创建一个`.daml`文件，对于 NHibernate，创建一个`.hbml`文件。选择 EF 核心模型后（见图 19-16），向导的第二步是逆向工程（这里称为数据库优先）和正向工程（这里称为模型优先）之间的决策，如图 19-17 所示。除了微软 SQL Server 之外，Entity Developer 还支持 Oracle、MySQL、PostgreSQL、SQLite 和 IBMs DB2 作为数据库，每一个都结合了 DevArt 自己的实体框架核心驱动（参见 [`https://www.devart.com/dotconnect/#database`](https://www.devart.com/dotconnect/#database)）。

> **Note**
>
> 在 Visual Studio 中使用 Entity Developer 时，ORM 技术没有选择向导；取而代之的是 DevArt EF 核心模型、DevArt NHibernate 模型等特定的元素模板。

![A461790_1_En_19_Fig16_HTML.jpg](img/A461790_1_En_19_Fig16_HTML.jpg)

图 19-16

Selecting the ORM technique in Entity Developer

![A461790_1_En_19_Fig17_HTML.jpg](img/A461790_1_En_19_Fig17_HTML.jpg)

图 19-17

Entity Developer templates within Visual Studio

### 使用实体开发人员进行逆向工程

然后，数据库首先选择一个现有的数据库，并选择工件（表、视图、存储过程和表值函数），就像在 Visual Studio 的经典实体框架向导中一样，但好处是开发人员可以向下选择列级别（图 19-18）。

接下来是代码生成命名约定向导中的一个页面，它远远超出了 Visual Studio 目前所提供的内容（图 19-19）。在下面的选项页面中，一些选项（如 N:M 关系和每类型继承表）是灰色的，因为实体框架核心尚不具备这些映射能力（图 19-20）。在倒数第二步中，您可以选择是将所有的工件都放在图表表面上，还是只将选定的工件放在表面上。也可以为每个模式名创建一个图表（图 19-21）。对于每个图表，都会创建一个`.view`文件。

在最后一步中，您选择代码生成模板。实体开发者提供直接应用多个代码生成模板（图 19-22）。

![A461790_1_En_19_Fig22_HTML.jpg](img/A461790_1_En_19_Fig22_HTML.jpg)

图 19-22

Selecting diagram content

![A461790_1_En_19_Fig21_HTML.jpg](img/A461790_1_En_19_Fig21_HTML.jpg)

图 19-21

Selecting model properties

![A461790_1_En_19_Fig20_HTML.jpg](img/A461790_1_En_19_Fig20_HTML.jpg)

图 19-20

Many settings for the naming conventions of classes and class members in the code to be generated in Entity Developer

![A461790_1_En_19_Fig19_HTML.jpg](img/A461790_1_En_19_Fig19_HTML.jpg)

图 19-19

Selection of artifacts down to the column level

![A461790_1_En_19_Fig18_HTML.jpg](img/A461790_1_En_19_Fig18_HTML.jpg)

图 19-18

Selection of the process model

图 19-23 显示了 Entity Developer 提供的模板，在 [`https://www.devart.com/entitydeveloper/templates.html`](https://www.devart.com/entitydeveloper/templates.html) 几乎没有记录。您必须弄清楚生成的代码是否符合您的需求。可以使用“复制到模型文件夹”功能将预定义的模板复制到您自己的应用文件夹中的模板文件中，然后在那里进行修改。这些模板类似于 Visual Studio 中使用的文本模板转换工具包（??）模板，但是它们不兼容。与 ?? 模板不同，DevArt 模板允许代码生成受属性网格中设置的参数的影响。例如，您可以为名为 EF Core 的选定模板指定以下内容：

*   您可以指定实体类和上下文类在不同文件夹中的着陆（这里您可以捕获相对或绝对路径）。

*   可能会生成分部类。

*   接口`INotifyPropertyChanging`和`INotifyPropertyChanged`可以在实体类中实现。

*   您可以设置实体类接收 Windows Communication Foundation（WCF）的注释`[DataContract]`和`[DataMember]`。

*   您可以设置实体类接收注释`[Serializable]`。

*   您可以覆盖实体类`Equals()`。

*   可以实现`IClonable`的实体类。

实体开发人员将图表名称、模板及其参数以及生成文件列表存储在一个`.edps`文件中。

![A461790_1_En_19_Fig23_HTML.jpg](img/A461790_1_En_19_Fig23_HTML.jpg)

图 19-23

Selecting the code generation template

完成非常灵活的助手后，当在设计器中查看模型时，您可能会有点失望，至少如果您选择了数据库视图。实体开发人员抱怨没有主键。这是因为实体框架核心尚未设置为映射视图，并像表一样处理视图，这些视图总是需要有一个主键。您必须在属性窗口中为每个数据库视图手动设置一个。

即使继承是可能的，表之间的关系也在 Entity Developer 和 Entity Framework Core 中建模为关联。对于经典的实体框架，实体开发人员可以选择识别每种类型的表继承，但是实体框架核心还不支持按类型的表继承。

现在，您可以在模型浏览器中调整图表或创建新图表（参见图 19-24 的左侧）。你可以从数据库浏览器中直接拖放额外的表、视图、过程和函数到模型中（见图 19-24 的右边），而不必在 Visual Studio 中反复运行向导。与 Visual Studio 中的经典实体框架工具一样，Entity Developer 可以管理每个重叠实体模型的多个图表。你可以通过拖放来改变实体类中属性的顺序，而奇怪的是，用微软的工具来改变顺序只能通过繁琐的上下文菜单或键盘快捷键来实现。不同实体之间也可以拖放属性。Entity Developer 允许将颜色分配给模型中的实体，以实现更好的视觉分离。然后，这种颜色会应用到实体所在的所有图中。在图表表面上，您还可以随时添加注释。

程序代码生成由菜单项“车型➤生成代码”（按键 F7）触发。标准代码生成模板 EF Core 创建了以下内容：

*   上下文类

*   每个表和每个视图一个实体类

*   存储过程的每个返回类型的类

使用存储过程和表值函数的程序代码在 context 类中，它可能很长。有趣的是，实体开发人员并不依赖实体框架核心来实现，而是通过`DataReader`拾取数据记录，并自己实现完整的映射（参见清单 19-4）。毕竟，Entity Developer 认识到清单中显示的存储过程`GetFlight`返回与表`Flight`相同的结构，因此在返回类型中使用实体类`Flight`。实体开发者或模板也可以通过扩展方法`FromSql()`使用实体框架核心。DevArt 自己实现的优点是它也适用于不返回实体类型的存储过程。实体框架核心还不能做到这一点。在这些情况下，Entity Developer 为返回类型创建自己的类。

![A461790_1_En_19_Fig24_HTML.jpg](img/A461790_1_En_19_Fig24_HTML.jpg)

图 19-24

Graphical designer in Entity Developer

## Listing 19-4 Mapping for the Stored Procedure GetFlight( )

```cs
public List<Flight> GetFlight(System.Nullable<int> FlightNo)
  {

   List<Flight> result = new List<Flight>();

   DbConnection connection = this.Database.GetDbConnection();
   bool needClose = false;
   if (connection.State != ConnectionState.Open)
   {
    connection.Open();
    needClose = true;
   }

   try
   {
    using (DbCommand cmd = connection.CreateCommand())
    {
     if (this.Database.GetCommandTimeout().HasValue)
      cmd.CommandTimeout = this.Database.GetCommandTimeout().Value;
     cmd.CommandType = CommandType.StoredProcedure;
     cmd.CommandText = @"Operation.GetFlight";

     DbParameter FlightNoParameter = cmd.CreateParameter();
     FlightNoParameter.ParameterName = "FlightNo";
     FlightNoParameter.Direction = ParameterDirection.Input;
     if (FlightNo.HasValue)
     {
      FlightNoParameter.Value = FlightNo.Value;
     }
     else
     {
      FlightNoParameter.DbType = DbType.Int32;
      FlightNoParameter.Size = -1;
      FlightNoParameter.Value = DBNull.Value;
     }
     cmd.Parameters.Add(FlightNoParameter);

     using (IDataReader reader = cmd.ExecuteReader())
     {
      while (reader.Read())
      {
       Flight row = new Flight();
       if (!reader.IsDBNull(reader.GetOrdinal("FlightNo")))
        row.FlightNo = (int)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"FlightNo")), typeof(int));

       if (!reader.IsDBNull(reader.GetOrdinal("Timestamp")))
        row.Timestamp = (byte[])Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Timestamp")), typeof(byte[]));
       else
        row.Timestamp = null;

       if (!reader.IsDBNull(reader.GetOrdinal("Airline")))
        row.Airline = (string)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Airline")), typeof(string));
       else
        row.Airline = null;

       if (!reader.IsDBNull(reader.GetOrdinal("Departure")))
        row.Departure = (string)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Departure")), typeof(string));

       if (!reader.IsDBNull(reader.GetOrdinal("Destination")))
        row.Destination = (string)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Destination")), typeof(string));

       if (!reader.IsDBNull(reader.GetOrdinal("FlightDate")))
        row.FlightDate = (System.DateTime)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"FlightDate")), typeof(System.DateTime));

       if (!reader.IsDBNull(reader.GetOrdinal("NonSmokingFlight")))
        row.NonSmokingFlight = (bool)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"NonSmokingFlight")), typeof(bool));

       if (!reader.IsDBNull(reader.GetOrdinal("Seats")))
        row.Seats = (short)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Seats")), typeof(short));

       if (!reader.IsDBNull(reader.GetOrdinal("FreeSeats")))
        row.FreeSeats = (short)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"FreeSeats")), typeof(short));
       else
        row.FreeSeats = null;

       if (!reader.IsDBNull(reader.GetOrdinal("Pilot_PersonID")))
        row.PilotPersonID = (int)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Pilot_PersonID")), typeof(int));
       else
        row.PilotPersonID = null;

       if (!reader.IsDBNull(reader.GetOrdinal("Memo")))
        row.Memo = (string)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Memo")), typeof(string));
       else
        row.Memo = null;

       if (!reader.IsDBNull(reader.GetOrdinal("Strikebound")))
        row.Strikebound = (bool)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"Strikebound")), typeof(bool));
       else
        row.Strikebound = null;

       if (!reader.IsDBNull(reader.GetOrdinal("`Utilization `")))
        row.Utilization = (int)Convert.ChangeType(reader.GetValue(reader.GetOrdinal(@"`Utilization `")), typeof(int));
       else
        row.Utilization = null;

       result.Add(row);
      }
     }
    }
   }
   finally
   {
    if (needClose)
     connection.Close();
   }
   return result;
  }
```

# 使用 Entity Developer 进行数据库建模与代码生成

如果您尚未执行这些步骤，现在可以将生成的程序代码包含在 Visual Studio 项目中。使用的模板文件可以在 Entity Developer 中随时调整（参见模型资源管理器中的分支模板）。还可以在 Entity Developer 中编辑模板，包括 IntelliSense 输入支持。

或者，您也可以使用已安装的 Visual Studio 扩展。在 Visual Studio 中，您会在类别数据下的元素模板中找到像 `DevArt EF Core Model` 这样的新条目。选择其中之一将打开与独立应用相同的助手，并最终打开相同的设计器（包括模型浏览器和模板编辑器）。好处是生成的程序代码自动属于 Visual Studio 项目，其中还包含了`.efml`文件。

如果数据库模式已更改，您可以使用菜单项“模型➤从数据库更新模型”来更新模型。您可以使用定义数据库类型的一般映射规则。工具➤选项➤服务器选项下的 .NET 类型。

数据预览也很有帮助（在实体类的上下文菜单中选择检索数据）；它包括导航到链接的数据记录和分层展开。您也可以直接从每个实体的上下文菜单中的图表或从数据库浏览器中的表或视图访问数据预览。

## 与实体开发人员一起进行正向工程设计

我现在将介绍实体开发人员的正向工程。选择 Model First 后，对话框 Model Properties 打开，因为既没有现有的数据库，也没有它的工件或任何命名约定可供选择。使用模型优先设置中的设置，您可以设置数据库模式生成的标准。

*   默认精度：对于十进制数，是逗号前的位数
*   默认小数位数：对于小数，是小数点后的位数
*   默认长度：对于字符串，最大字符数（空表示字符串不受限制）

在模型优先的情况下，向导的第三步也是最后一步是用于选择代码生成模板的对话框。

然后出现空的设计器界面，您可以使用模型资源管理器中的符号用类、枚举、关联和继承关系填充该界面。然后通过属性窗口配置它们（见图 19-25）。例如，您可以设置主键，启用`[ConcurrencyCheck]`注释，并指定一个属性为存在于数据库中但不存在于生成的实体类中的影子属性。实体框架核心中有一些不可用的选项，比如 N:M 映射，实体开发人员甚至没有在实体框架核心模型中提供。

![A461790_1_En_19_Fig25_HTML.jpg](img/A461790_1_En_19_Fig25_HTML.jpg)

图 19-25：在 Entity Developer 中创建和配置新属性

使用函数模型➤从模型更新数据库，您可以从中创建数据库模式。该向导要求目标数据库，该数据库必须已经存在。然后，向导会显示哪些架构更改将被传输到数据库，并提供不传输某些更改的选项。在最后一步中，您可以查看要执行的 SQL 脚本。实体开发者不使用实体框架核心的命令行模式迁移工具（`dotnet ef` 或 PowerShell cmdlets），相反，它使用自己的方法将现有模式与目标模式进行比较。但是，Entity Developer 也会尝试获取数据。使用重建数据库表选项，您可以使现有的表（包括它们的数据）消失。实体开发人员迁移中不存在名为`__EFMigrationsHistory`的附加表。您可以在“模型➤设置➤同步➤数据库命名”下定义要生成的数据库模式中的命名约定。

在模型➤的“从模型生成数据库脚本”菜单中，您可以为要生成的模式生成 SQL 脚本，而无需引用特定的数据库。这样，您可以配置目标数据库管理系统和版本（例如，对于 SQL Server），如 2000、2005、2008、2012、2014 和 Azure（但不是 SQL Server 2016）。

实体开发者用很多小事来支持。例如，先前指定的默认值“无名称”不仅输入到数据库模式中，还用于实体类的构造函数中（参见清单 19-5），它是通过模型➤生成的代码（F7）在逆向工程中生成的。在代码生成设置中，设置 `INotifyPropertyChanging` 和 WCF 数据协定属性已激活。用类和属性“名字”填充的注释已经输入到实体开发人员设计器中。此外，在 Entity Developer 中，您可以捕获对实体类型和属性的任何注释。为此，首先在上下文菜单中选择属性，然后选择。任何 .NET 属性。.NET 程序集。如果 .NET 属性需要参数，您可以在对话框中捕获它们。您可以在属性窗口中设置一些注释，如`[DisplayName]`、`[Range]`、`[RegularExpression]`（参见图 19-25 左下角的“验证”）。为了使验证注释在生成的程序代码中真正永久化，您必须在代码生成模板中选择一个验证框架。除了 .NET 验证批注，您可以选择旧的 .NET 企业库或 NHibernate 验证器。

有趣的是，您可以将属性网格扩展到任何设置。然后可以在代码生成过程中考虑这些设置。其他设置在“模型➤设置➤模型”下的树中定义，该树显示在“模型➤扩展属性”下，用于工件，如类、属性和关联。然后，您必须考虑这些附加设置在单独的`.tmpl`代码生成模板中的意义。

```cs
//-------------------------------------------------------------------------
// This is auto-generated code.
//-------------------------------------------------------------------------
// This code was generated by Entity Developer tool using EF Core template.
// Code is generated on: 31/12/2017 00:04:31
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//-------------------------------------------------------------------------

using System;
using System.Data;
using System.ComponentModel;
using System.Linq;
using System.Linq.Expressions;
using System.Data.Common;
using System.Collections.Generic;

namespace Model
{
    public partial class Person {

        public Person()
        {
            OnCreated();
        }

        public virtual string ID
        {
            get;
            set;
        }

        public virtual string Name
        {
            get;
            set;
        }

        public virtual System.DateTime Birthday
        {
            get;
            set;
        }

        #region Extensibility Method Definitions

        partial void OnCreated();

        #endregion
    }

}

//-------------------------------------------------------------------------
// This is auto-generated code.
//-------------------------------------------------------------------------
// This code was generated by Entity Developer tool using EF Core template.
// Code is generated on: 31/12/2017 00:04:31
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//-------------------------------------------------------------------------

using System;
using System.Data;
using System.Linq;
using System.Linq.Expressions;
using System.ComponentModel;
using System.Reflection;
using System.Data.Common;
using System.Collections.Generic;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Infrastructure;
using Microsoft.EntityFrameworkCore.Internal;
using Microsoft.EntityFrameworkCore.Metadata;

namespace Model
{

    public partial class Model : DbContext
    {

        public Model() :
            base()
        {
            OnCreated();
        }

        public Model(DbContextOptions<Model> options) :
            base(options)
        {
            OnCreated();
        }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (!optionsBuilder.Options.Extensions.OfType<RelationalOptionsExtension>().Any(ext => !string.IsNullOrEmpty(ext.ConnectionString) || ext.Connection != null))
            CustomizeConfiguration(ref optionsBuilder);
            base.OnConfiguring(optionsBuilder);
        }

        partial void CustomizeConfiguration(ref DbContextOptionsBuilder optionsBuilder);

        public virtual DbSet<Person> People
        {
            get;
            set;
        }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            this.PersonMapping(modelBuilder);
            this.CustomizePersonMapping(modelBuilder);

            RelationshipsMapping(modelBuilder);
            CustomizeMapping(ref modelBuilder);
        }

        #region Person Mapping

        private void PersonMapping(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Person>().ToTable(@"People");
            modelBuilder.Entity<Person>().Property<string>(x => x.ID).HasColumnName(@"ID").IsRequired().ValueGeneratedNever();
            modelBuilder.Entity<Person>().Property<string>(x => x.Name).HasColumnName(@"Name").IsRequired().ValueGeneratedNever();
            modelBuilder.Entity<Person>().Property<System.DateTime>(x => x.Birthday).HasColumnName(@"Birthday").HasColumnType(@"datetime2").IsRequired().ValueGeneratedNever();
            modelBuilder.Entity<Person>().HasKey(@"ID");
        }

        partial void CustomizePersonMapping(ModelBuilder modelBuilder);

        #endregion

        private void RelationshipsMapping(ModelBuilder modelBuilder)
        {
        }

        partial void CustomizeMapping(ref ModelBuilder modelBuilder);

        public bool HasChanges()
        {
            return ChangeTracker.Entries().Any(e => e.State == Microsoft.EntityFrameworkCore.EntityState.Added || e.State == Microsoft.EntityFrameworkCore.EntityState.Modified || e.State == Microsoft.EntityFrameworkCore.EntityState.Deleted);
        }

        partial void OnCreated();
    }
}
```

Listing 19-5 Example of an Entity Class Generated by Entity Developer

## 实体框架分析器

对象-关系映射意味着从 SQL 中抽象出来，自然会出现这样的问题：哪些命令以及有多少命令实际上被发送到数据库管理系统。您可以使用 DBMS 自己的探查器（如 Microsoft SQL Server 探查器）或特定于 ORM 的工具（如实体框架探查器）来监视通信。

几乎所有的 OR mappers 都使用自己的查询语言，比如 NHibernate 上的 HQL，Entity Framework 和 Entity Framework Core 上的 LINQ。这些语言在数据库无关的对象模型上工作，OR 映射器翻译成每个数据库管理系统的 SQL 方言。SQL 命令的自动生成总是对 ORM 的基本批评的起点，尤其是关于 SQL 优化器的仓库。事实上，并不是所有由 OR 映射器生成的 OR 语句都是最佳的。

使用 OR 映射器的软件开发人员的职责之一就是跟踪非优化的 SQL 和不利的加载策略。这就是冬眠犀牛公司的实体框架分析器的用武之地。它与实体框架核心和经典实体框架一起工作。

![A461790_1_En_19_Fig26_HTML.jpg](img/A461790_1_En_19_Fig26_HTML.jpg)

图 19-26

Entity Framework Profiler licensing options

|   | ![A461790_1_En_19_Figd_HTML.jpg](img/A461790_1_En_19_Figd_HTML.jpg) |
| --- | --- |
| 工具名称 | 实体框架分析器 |
| 网站 | [`www.efprof.com`](http://www.efprof.com) |
| 制造商 | 冬眠的犀牛，以色列 |
| 免费版本 | 不 |
| 商业版 | 每月 45 美元起 |

### 集成实体框架分析器

为了使实体框架探查器能够记录 or 映射器和数据库管理系统之间的活动，必须对要监控的应用进行“检测”。这需要对程序代码进行两处修改。

*   开发者必须有对`HibernatingRhinos.Profiler.CreateAppender.dll`的引用。

> **Tip**
>
> 这个程序集附带了实体框架分析器（文件夹`/Appender`）的三个版本：for .NET 3.5，对于 .NET 4.x，并作为 .NET 标准程序集（包括 .NET Core）。虽然您可以使用经典的 .NET 版本在 .NET Core 项目中，你不应该直接从`/Appender/netstandard/`文件夹中引用程序集。相反，你应该通过 NuGet (`Install-Package EntityFrameworkProfiler.Appender`)来安装它。否则，您可能会丢失依赖项。

*   在程序开始时（或者在程序中您希望开始分析的地方），程序行`HibernatingRhinos.Profiler.Appender.EntityFramework.EntityFrameworkProfiler.Initialize()`出现在程序代码中。

> **Tip**
>
> 实体框架探查器不要求应用在 Visual Studio 调试器中运行。如果应用是直接启动的，即使它是在发布模式下编译的，也可以进行记录。这是一行检测代码。因此，您可以创建应用，以便在需要时调用插装代码；例如，它可以由配置文件控制。

### 使用实体框架探查器监视命令

在要监控的应用之前，启动基于 WPF 的实体框架分析器用户界面(`EFProf.exe`)。启动要监控的应用后，实体框架概要分析器（在左侧列表中）显示实体框架类`ObjectContext`（或所有派生类）的所有已创建实例。不幸的是，单独的上下文实例没有命名；您必须自己在实体框架分析器用户界面中指定它们。

每个上下文包含通过上下文执行的 SQL 命令的数量以及相应的执行时间，包括 DBMS 中的执行时间和总时间，包括 RAM 中对象的具体化。例如，在图 19-27 中，问题出现了，许多对象上下文是在根本没有执行任何命令的情况下创建的。

> **Note**
>
> 实体框架分析器谈到了对象上下文，在经典的实体框架中，对象上下文是实体框架上下文的原始基类。在实体框架核心中，只有更现代的`DbContext`。实体框架探查器中的名称未更改。然而，实体框架分析器在实体框架和实体框架核心中都使用`DbContext`基类。

![A461790_1_En_19_Fig27_HTML.jpg](img/A461790_1_En_19_Fig27_HTML.jpg)

图 19-27

Entity Framework Profiler in action

在屏幕的右边部分，您会发现当前所选上下文的已执行命令列表。在详细信息下，您可以看到完整的带参数的 SQL 命令和相关的执行计划（见图 19-28）以及结果集。然而，要做到这一点，您必须在实体框架分析器中输入连接字符串（参见图 19-29）。

Stack Trace 选项卡显示哪个方法触发了一个 SQL 命令。双击“堆栈跟踪”选项卡中的条目可以直接在打开的 Visual Studio 窗口中找到匹配的代码，这很好。这将帮助您快速找到触发 SQL 命令的 LINQ 或 SQL 命令。

![A461790_1_En_19_Fig29_HTML.jpg](img/A461790_1_En_19_Fig29_HTML.jpg)

图 19-29

Displaying the result in the Entity Framework Profiler

![A461790_1_En_19_Fig28_HTML.jpg](img/A461790_1_En_19_Fig28_HTML.jpg)

图 19-28

Execution plan of the database management system in the Entity Framework Profiler

### 警报和建议

特别注意灰色圆圈（建议）和红色圆圈（警告）（见图 19-30）。这里，实体框架分析器帮助您发现潜在的问题。在图 19-30 中，这就是实体框架分析器所说的`SELECT N + 1`问题。一个接一个地执行大量类似的 SQL 命令表明这里错误地使用了延迟加载。你应该考虑急于装货。

Entity Framework Profiler 很好地展示了另一个问题，即不推荐在不同的线程中使用上下文对象。其他提示（见图 19-30）存在于查询使用许多连接，以通配符开始（如`% xy`），返回许多记录，并且不包含`TOP`语句（无界结果集）。最后一点是有争议的。这个提议的意图是，您不应该冒险要求比您实际预期需要的更多的记录。但是在实践中（除了使用滚动特性显式显示记录的应用），您通常无法设置永久适用的上限。当许多`INSERT`、`UPDATE`和`DELETE`命令被执行时，也有一个警告，你应该检查这不是由批量操作映射的。

![A461790_1_En_19_Fig30_HTML.jpg](img/A461790_1_En_19_Fig30_HTML.jpg)

图 19-30

Alerts and suggestions in the Entity Framework Profiler

### 分析

分析选项卡中的分析功能非常有用。您会发现评估显示了以下内容：

![A461790_1_En_19_Fig31_HTML.jpg](img/A461790_1_En_19_Fig31_HTML.jpg)

图 19-31

Analysis of Queries By Method

*   程序代码中的哪些方法触发了哪些 SQL 命令（按方法查询；参见图 19-31）
*   存在多少不同的命令（尽管名称为唯一查询，`INSERT`、`UPDATE`和`DELETE`命令也出现在这里！）
*   哪些命令持续时间最长（昂贵的查询）

一个有趣的功能是隐藏在文件➤导出到文件菜单。这将创建一个 JavaScript 丰富的 HTML 页面，看起来像实体框架分析器。您可以查看所有的上下文实例和 SQL 命令，并调用分析结果。但是，缺少堆栈跟踪和警告。

正常存储功能创建一个二进制文件，文件扩展名为`.efprof`。被监控的程序代码也可以通过调用 start 命令中的方法`InitializeOfflineProfiling(filename.efprof)`而不是`Initialize()`直接生成这样的文件。然后，在应用运行时，不必运行实体框架分析器 UI。因此，在目标系统上进行概要分析也是可能的，不会出现问题。

### 命令行支持和 API

就持续集成而言，您还可以从命令行运行实体框架分析器。但是每台计算机需要一个许可证。分析器本身在`HibernatingRhinos.Profiler.Integration.dll`中也有一个编程接口。

### 实体框架分析器的结论

Entity Framework Profiler 是一个有用的工具，可以用来了解基于 Entity Framework 核心的应用实际执行哪些 SQL 命令。但是，价格高。