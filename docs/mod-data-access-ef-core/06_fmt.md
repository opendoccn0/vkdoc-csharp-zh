# 六、定制数据库模式

在许多情况下，实体框架核心可以在正向工程中仅基于来自对象模型的约定来创建数据库模式。然而，前一章已经表明，约定并不总是足以创建有效的数据库模式。计算机需要软件开发人员的指导来创建复合主键，创建用于继承类的主键，以及停用级联删除；否则，数据库会导致循环删除操作。

在其他情况下，尽管实体框架核心可以创建数据库模式，但结果并不令人满意。这两种情况在前一章中都有介绍(参见表名和字符串列的长度)。

在本章中，您将学习如何通过实体类中的数据注释或通过`OnModelCreating()`方法中的 Fluent API 显式配置来覆盖或补充约定。

## 本章中的示例

虽然前一章使用了 World Wide Wings 对象模型版本 2 的初级阶段，但本书现在将涵盖完整的对象模型版本 2。你会在项目`EFC_GO`、`EFC_DA`、`EFC_Console`中的项目文件夹`EFC_WWWings`中找到程序代码(见图 6-1 )。

![A461790_1_En_6_Fig1_HTML.jpg](img/A461790_1_En_6_Fig1_HTML.jpg)

图 6-1

Solution EFC_WWWings

## 惯例与配置

有两种方法可以在实体框架核心中配置数据库模式。

*   实体类中的数据注释

*   在 context 类的`OnModelCreating()`方法中使用 Fluent API

这里列出了三个基本规则:

*   通过数据注释或 Fluent API 进行的配置比约定更重要。换句话说，配置会覆盖个别情况下的约定。微软使用“配置前的约定”来谈论实体框架核心然而，这意味着目标是按照惯例尽可能地使显式配置变得多余。

*   当存在冲突的数据注释和流畅的 API 调用时，流畅的 API 调用总是胜出。

*   您可以通过 Fluent API 表达所有配置选项。其中的一部分也可以通过数据注释来实现。

## 持久类与瞬态类

持久类是来自对象模型的类，其实例存储在数据库中。在实体框架核心中，持久类也称为实体类。相比之下，瞬态类只有完全位于主存中的易变实例。

基本上每个。NET 类是瞬态的。如果下列任一项为真，则实体框架核心使类持久化:

*   上下文类中有一个`DbSet<EntityClass>`

*   在 Fluent API 中有一个对`modelBuilder.Entity<EntityClass>()`的调用

*   另一个持久类通过导航属性引用这个类

使用第二个选项通常没有意义，因为没有`DbSet<EntityClass>`或导航属性，通过实体框架核心的数据访问类就不可用。

如果一个持久类与一个瞬态类有关系，开发人员有时可能希望定义与第三条规则的偏差。在这种情况下，开发人员必须用 Fluent API 中的`[NotMapped]`或`modelBuilder.Ignore<Class>()`来注释要保持瞬态的相关类。

如果您不想在数据库中持久化持久化类的单个属性，也可以在类的属性级别使用`[NotMapped]`,因为默认情况下，实体框架核心持久化具有 getter 和 setter 的实体类的所有属性。Fluent API 为此使用了`Ignore()`方法，但这一次它是在调用`Entity<T>(): modelBuilder.Entity<EntityClass>().Ignore(x => x.Property)`之后这样做的。

特别是，如果实体类属性具有更复杂的。实体框架核心无法映射的. NET 数据类型。例如，这适用于类`system.Xml.XmlDocument`。实体框架核心无法生成数据库架构，并给出以下错误:“键{'TempId'}包含处于影子状态的属性，并且被从' XmlSchemaCompilationSettings '到' XmlSchemaSet '的关系引用。编译设置。为此关系配置一个非影子主体密钥。尽管在 Microsoft SQL Server 和其他数据库管理系统中有 XML 数据类型，但在实体框架核心中，有一个到。NET 类`system.Xml.XmlDocument`还没有实现。

## 数据库模式中的名称

按照惯例，实体框架核心分配以下内容:

*   每个表都获得在`DbSet<EntityClass>`的上下文类中使用的属性名。

*   对于每个没有`DbSet <entity class>`的实体类，实体框架核心使用类名作为表名。

*   每一列都获得实体类中属性的名称。

要改变这一点，您可以使用表 6-1 中描述的选项。

表 6-1

Changing Conventionally Specified Table and Column Names in the Database Schema

|   | 数据注释 | 流畅的 API |
| :-- | :-- | :-- |
| 表名 | 在一个类的前面:`[Table("TableName")]`或者带有模式名的附加说明:`[Table("TableName", schema = "SchemaName")]`如果没有模式名，表总是以默认模式结束，默认模式是`dbo`。 | `modelBuilder.Entity<EntityClass>().ToTable("TableName");`或`modelBuilder.Entity<EntityClass>().ToTable("TableName", schema: "SchemaName");` |
| 列名 | 在一个属性前面:`[Column("Column Name")]` | `modelBuilder.Entity<EntityClass>().Property(b => b.Property).HasColumnName("Column Name");` |

## 表中列的顺序

实体框架核心按如下方式对表中的列进行排序:

1.  首先，主键列按字母顺序出现。

2.  然后所有其他列按字母顺序出现。

3.  稍后添加的列不会按顺序排序，而是添加在后面。

与经典的实体框架不同，实体框架核心不遵循源代码中属性的顺序。微软在 [`https://github.com/aspnet/EntityFramework/issues/2272`](https://github.com/aspnet/EntityFramework/issues/2272) 对此解释如下:“在 EF6 中，我们试图让列顺序与类中属性的顺序相匹配。问题是反射可能在不同的架构上返回不同的顺序。”

在经典的实体框架中，顺序可以通过注释`[Column(Order = Number)]`来配置。但是，这只会影响第一次创建表时的情况，不会影响以后添加的列，因为在许多数据库管理系统中，在现有列之间对新列进行排序需要重新构建表。根据微软的说法，“没有任何方法可以做到这一点，因为 SQL Server 需要重建表(重命名现有表，创建新表，复制数据，删除旧表)来重新排序列”( [`https://github.com/aspnet/EntityFramework/issues/2272`](https://github.com/aspnet/EntityFramework/issues/2272) )。因此，微软决定不尊重实体框架核心中注释`[Column]`的`Order`属性。

## 列类型/数据类型

. NET 类型的数据库架构中使用的数据库类型不是由实体框架核心决定的，而是由数据库提供程序决定的。例如，表 6-2 显示了在 Microsoft SQL Server、SQLite 和 DevArt Oracle provider 中默认选择的内容。

Note

虽然列类型到的映射是固定的。NET 数据类型在实体框架核心 2.0 中，微软将在实体框架核心 2.1 中引入值转换器；参见附录 C 。值转换器允许在读取或写入数据库时转换属性值。

表 6-2

Mapping .NET Data Types to Column Types

| 。网络数据类型 | Microsoft SQL Server 列类型 | SQLite 列类型 | Oracle 列类型 |
| :-- | :-- | :-- | :-- |
| `Byte` | `Tinyint` | `INTEGER` | `NUMBER(5, 0)` |
| `Short` | `Smalintl` | `INTEGER` | `NUMBER(5, 0)` |
| `Int32` | `Int` | `INTEGER` | `NUMBER(10, 0)` |
| `Int64` | `Bitint` | `INTEGER` | `NUMBER(19, 0)` |

| `DateTime` | `DateTime2` | `TEXT` | `TIMESTAMP(7)` |
|---|---|---|---|
| `DateTimeOffset` | `datetimeoffset` | `TEXT` | `TIMESTAMP(7) WITH TIME ZONE` |
| `TimeSpan` | `time` | `TEXT` | `INTERVAL DAY(2) TO SECOND(6)` |
| `String` | `nvarchar(MAX)` | `TEXT` | `NCLOB` |
| `String limited length` | `nvarchar(x)` | `TEXT` | `NVARCHAR2(x)` |
| `Guid` | `Uniqueidentifier` | `BLOB` | `RAW(16)` |
| `Float` | `Real` | `REAL` | `BINARY_FLOAT` |
| `Double` | `Float` | `REAL` | `BINARY_DOUBLE` |
| `Decimal` | `decimal(18,2)` | `TEXT` | `NUMBER` |
| `Byte[]` | `varbinary(MAX)` | `BLOB` | `BLOB` |
| `[Timestamp] Byte[]` | `Rowversion` | `BLOB` | `BLOB` |
| `Byte` | `Tinyint` | `INTEGER` | `NUMBER(5, 0)` |
| 其他数组类型，如`short[]`、`int[]`和`string[]` | 实体框架核心尚不支持映射。您将得到以下错误:“无法映射属性“xy ”,因为它的类型为“Int16[]”,这不是受支持的基元类型或有效的实体类型。请显式映射此属性，或者使用“[NotMapped]”属性或使用“EntityTypeBuilder”忽略它。“OnModelCreating”中的“Ignore”。 |
| 茶 | 实体框架核心尚不支持映射。您将看到以下错误:“属性“xy”的类型为“char ”,当前数据库提供程序不支持该类型。请更改属性 CLR 类型，或者使用“[NotMapped]”特性或使用“EntityTypeBuilder”忽略该属性。“OnModelCreating”中的“Ignore”。 | 整数 | 实体框架核心尚不支持映射。您将看到以下错误:“属性“xy”的类型为“char ”,当前数据库提供程序不支持该类型。请更改属性 CLR 类型，或者使用“[NotMapped]”特性或使用“EntityTypeBuilder”忽略该属性。“OnModelCreating”中的“Ignore”。 |
| 文件 | 实体框架核心尚不支持映射。您将得到以下错误:“实体类型“XmlSchemaCompilationSettings”需要定义主键。” |

如果您不同意这种数据类型等效，您必须使用数据注释`[Column]`或使用 Fluent API 中的`HasColumnType()`。

这里有一个例子:

```cs
[Column(TypeName = "varchar(200)")]
modelBuilder.Entity<Entitätsklasse>()
.Property(x => x.Destination).HasColumnType("varchar(200)")
```

**Caution**

经典实体框架从 5.0 版本开始支持的`DbGeometry`和`DbGeography`类还不能在实体框架核心中使用。到目前为止，SQL Server 的`Geometry`和`Geography`列类型还没有映射。

## 必填字段和可选字段

约定声明，只有数据库中的那些列才被创建为“可空的”，其中。对象模型中的. NET 类型也可以允许空值(或在 Visual Basic 中为空)。网)。换句话说，它可以接受`string`、`byte[]`，以及显式的可空值类型`Nullable<int>`、`int?`、`Nullable<DateTime>`、`DateTime?`，以此类推。

使用注释`[Required]`或`modelBuilder.Entity<EntityClass>().Property(x => x.Propertyname).IsRequired()`，您可以确定一个属性在数据库中不应该为空，即使该属性在您的代码中实际上允许为空或不允许任何内容。不能使用批注或 Fluent API 强制可为空的列；如果数据库允许列中有空值，但代码中相应的属性不可为空，则会出现运行时错误。

**Note**

因为…的行为。NET 值类型，可能有必要将一个列声明为具有`[Required]`属性的`int?`，以确保该值是实际提供的，而不只是设置为。净默认值为 0。

## 字段长度

第五章中生成的数据库模式的一个显著缺点是生成了所有长数据类型`nvarchar(max)`的字符串列。默认情况下，实体框架核心将作为主键的字符串列限制为 450 个字符。

您可以用注释`[MaxLength(number)]`或`[StringLength(number)]`或`modelBuilder.Entity<EntityClass>().Property(x => x.PropertyName).HasMaxLength(number)`定义长度限制。

## 主键

按照惯例，表的主键是一个名为`ID`或`Id`或`ClassNameID`或`ClassNameId`的属性。这些名字的大小写不相关。不幸的是，如果您在一个类中使用了这些变体中的一种以上(在 C# 中所有四种都是可能的，但在 Visual Basic 中只有两种是可能的。NET，因为这种语言是不区分大小写的)，实体框架核心按照程序代码中的顺序获取第一个匹配的属性。与此约定相对应的所有其他属性都成为表中的普通列。

如果另一个属性要成为主键，必须用`[Key]`对其进行注释，或者在 Fluent API: `modelBuilder.Entity<EntityClass>().HasKey(x => x.Property)`中编写。与经典的实体框架相反，复合主键不再能够通过数据注释在实体框架核心中指定；它们只能通过 Fluent API 来指定，就像在`builder.Entity<Booking>().HasKey(x => new { x.FlightNo, x.Passenger ID })`中一样。

对于整数主键(`byte`、`short`、`int`、`long`)，Entity Framework Core 在数据库模式中创建默认标识列(也称为自动递增列)。文档是这样写的:“按照惯例，整数或 GUID 数据类型的主键将被设置为在 add 上生成值”( [`https://docs.microsoft.com/en-us/ef/core/modeling/generated-properties`](https://docs.microsoft.com/en-us/ef/core/modeling/generated-properties) )。整数是一个容易让人误解的通称(因为这个句子对于`byte`、`short`、`long`也是成立的)。如果不希望自动增加列，请在属性前使用注释`[DatabaseGenerated(DatabaseGeneratedOption.None)]`或在`OnModelCreating()`中使用`modelBuilder.Entity<class>().Property(x => x.PropertyName).ValueGeneratedNever()`。

## 关系和外键

实体框架核心自动将引用另一个实体类的一个或多个实例的属性视为导航属性。这允许您创建实体之间的关系(例如 1:1 和 1:N 的主从关系)。

对于集合，开发者可以使用`ICollection`或者任何其他基于它的接口(比如`IList`，也可以使用任何`ICollection<T>`-实现类(比如`List<T>`或者`HashSet<T>`)。Entity Framework Core 自动在数据库模式的表中的以下位置创建外键列:

*   在 1:N 关系的 N 端
*   在 1:0/1 关系的一方

外键列包含导航属性的名称以及相关实体类的主键的名称。对于每个外键列，Entity Framework Core 会自动在数据库中生成一个索引。

对于清单 6-1 中的程序代码(将实体类型`AircraftType`引入到 World Wide Wings 示例中)，外键列`AircraftTypeTypeId`在`Flight`表中创建(`Type`出现两次，因为它同时属于类名和主键名)。要让实体框架核心使用一个更简单的名称，您可以在导航属性上使用注释`[ForeignKey("AircraftTypeId")]`。在 Fluent API 中，这有点复杂，因为在调用方法`HasForeignKey()`以获得`Set`外键列的名称之前，您必须用`HasOne()`、`HasMany()`、`WithOne()`和`WithMany()`显式地表示基数。

```markdown
你可以选择从哪个方向来建立这种关系。因此，下面的命令行相当于前面的命令行。在程序代码中包含这两条指令并不是错误，而是不必要的。

```cs
builder.Entity<AircraftType>().HasMany(t => t.FlightSet).WithOne(t => t.AircraftType).HasForeignKey("AircraftTypeTypeId");
```

这个外键列也可以通过外键属性显式映射到对象模型中（参见清单 6-1 中的 `public byte AircraftTypeID {get; set;}`）。但是，这种显式映射不是强制性的。

> **Tip**
> 通过对象模型中的属性显示外键列的优点是，可以通过外键建立关系，而不必加载完整的相关对象。按照约定，如果某个属性与实体框架核心默认为外键列选择的名称相匹配，则实体框架核心会自动将该属性视为外键属性。

## 可选关系和强制关系

清单 6-1 介绍了实体类型 `AircraftType` 和 `AircraftTypeDetail`。一个 `Aircraft` 正好有一个 `AircraftType`，一个 `AircraftType` 正好有一个 `AircraftTypeDetail`。

```cs
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;

namespace BO
{
    /// <summary>
    /// AircraftType has a dependent object  AircraftTypeDetail (1:1)
    /// AircraftTypeDetail uses the same primary key as AircraftType
    /// </summary>
    public class AircraftType
    {
        [Key]
        public byte TypeID { get; set; }
        public string Manufacturer { get; set; }
        public string Name { get; set; }
        // Navigation Property 1:N
        public List<Flight> FlightSet { get; set; }
        // Navigation Property 1:1, unidirectional, no FK Property
        public AircraftTypeDetail Detail { get; set; }
    }
}

using System.ComponentModel.DataAnnotations;

namespace BO
{
    /// <summary>
    /// AircraftTypeDetail is a dependent object (1:1) of AircraftType
    /// AircraftTypeDetail uses the same primary key as AircraftType
    /// </summary>
    public class AircraftTypeDetail
    {
        [Key]
        public byte AircraftTypeID { get; set; }
        public byte? TurbineCount { get; set; }
        public float? Length { get; set; }
        public short? Tare { get; set; }
        public string Memo { get; set; }

        public AircraftType AircraftType { get; set; }
    }
}

using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using EFCExtensions;

namespace BO
{
    public class Flight
    {
        #region Key
        public int FlightNo { get; set; }
        #endregion

        // ...

        #region Related Objects
        public ICollection<Booking> BookingSet { get; set; }
        public Pilot Pilot { get; set; }
        public Pilot Copilot { get; set; }
        [ForeignKey("AircraftTypeID")]
        public AircraftType AircraftType { get; set; }

        // Explicit foreign key properties for the navigation properties
        public int PilotId { get; set; } // mandatory!
        public int? CopilotId { get; set; } // optional
        public byte? AircraftTypeID { get; set; } // optional
        #endregion
    }
}

using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;

namespace BO
{
    [Serializable]
    public partial class Pilot : Employee
    {
        // PK is inherited from Employee

        // ...

        #region Related Objects
        public virtual ICollection<Flight> FlightAsPilotSet { get; set; }
        public virtual ICollection<Flight> FlightAsCopilotSet { get; set; }
        #endregion
    }
}
```

*Listing 6-1 New Entity Classes `AircraftType` and `AircraftTypeDetail` with the Relevant Cutouts from the Related `Flight` and `Pilot` Classes*

在清单 6-1 中，`Flight` 和 `AircraftType` 之间的关系是一种强制关系，即每个航班必须被分配一个 `AircraftType`，因为外键属性 `AircraftTypeID` 必须被分配一个值。见图 6-2。

要使这种关系成为可选的，即允许没有分配 `AircraftType` 的 `Flight` 对象，属性必须允许外键列为零或为零。在这种情况下，就必须有：`public byte? AircraftTypeNr {get; set; }`。您还可以在 Fluent API 中创建与 `IsRequired()` 的强制关系，即使外键列允许 null 或空，如下所示：

```cs
builder.Entity<Flight>()
    .HasOne(f => f.AircraftType)
    .WithMany(t => t.FlightSet)
    .IsRequired()
    .HasForeignKey("AircraftTypeID");
```

> **Note**
> 如果没有显式外键属性，默认情况下，该关系是可选的。同样，您需要调用方法 `IsRequired()` 来强制强制关系。

![A461790_1_En_6_Fig2_HTML.jpg](img/A461790_1_En_6_Fig2_HTML.jpg)

*图 6-2 `Flight` 与 `AircraftType` 和 `AircraftTypeDetail` 之间的关系*

## 单向和双向关系
```

# 实体框架核心中的关系与索引

在对象模型中，两个实体类之间的关系可以是双向的；也就是说，有双向导航属性，既有从`Flight`到`AircraftType`（通过类`Flight`中的`AircraftType`属性），也有从`AircraftType`到`Flight`（通过类`AircraftType`中的`FlightSet`属性）。或者，单向关系是允许的，因为在两个类中的一个类中简单地省略了导航（参见`AircraftTypeDetail`和`AircraftTypeDetail`之间的关系，这是单向的）。清单 6-1 显示了`AircraftType`有一个名为`Detail`的导航属性，它引用了一个`AircraftTypeDetail`对象。但是在`AircraftTypeDetail`的实现中，没有`AircraftType`的导航属性。然而，双向关系通常是有意义的，因此对象模型更容易使用，特别是因为它们不占用数据库中的额外空间，只占用主存中的最小空间。

在双向关系中，实体框架核心使用约定来找到两个匹配的导航属性及其基数。因此，如果`Flight`有一个类型为`AircraftType`的导航属性，而`AircraftType`有一个类型为`List<Flight>`的导航属性，那么实体框架核心会自动假设 1:N 关系。

然而，这种基于约定的机制对于`Flight` `Pilot`关系是不可能的，因为在`Flight`类中有两个类型为`Pilot`（名为`Pilot`和`Copilot`）的导航属性，在`Pilot`类中有两个类型为`List<Flight>`（`FlightAsPilotSet`和`FlightAsCopilotSet`）的导航属性。在这一点上，你必须给实体框架核心关于什么属于一起的相关提示。这可以通过数据注释`[InverseProperty("FlightAsPilotSet")]`或`[InverseProperty("FlightAsCopilotSet")]`或 Fluent API 来完成，如下所示：

```cs
builder.Entity<Pilot>().HasMany(p => p.FlightAsCopilotSet)
.WithOne(p => p.Copilot).HasForeignKey(f => f.CopilotId);
builder.Entity<Pilot>().HasMany(p => p.FlightAsPilotSet)
.WithOne(p => p.Pilot).HasForeignKey(f => f.PilotId);
```

在 World Wide Wings 示例中，`Flight`和`Pilot`在导航属性`Pilot`上的关系是强制关系；`Copilot`是可选的。

取消副驾驶，让飞机在紧急情况下由空乘人员降落（就像 1997 年的电影《乱流》中一样）顺便提一下，这是爱尔兰瑞安航空公司的老板迈克尔·奥利里在 2010 年提出的真实建议（见 [`www.dailymail.co.uk/news/article-1308852/Let-stewardesses-land-plane-crisis-says-Ryanair-boss-Airline-wants-ditch-pilots.html`](http://www.dailymail.co.uk/news/article-1308852/Let-stewardesses-land-plane-crisis-says-Ryanair-boss-Airline-wants-ditch-pilots.html)）。

## 一对一的关系

清单 6-1 还显示了`AircraftType`和`AircraftTypeDetail`之间的 1:1 关系。这是一种强制关系；也就是说，每个`AircraftType`对象必须正好有一个`AircraftTypeDetail`对象，因为类之间的关系不受外键列的支持。`AircraftType`和`AircraftTypeDetail`具有名称和类型相同的主键属性。因此，这种关系从`AircraftType.TypeID`到`AircraftTypeDetail.AircraftTypeID`产生。

`AircraftType.TypeID`被创建为自动增量值。Entity Framework Core 非常聪明，它还创建了一个自动递增的值`AircraftTypeDetail.AircraftTypeID`，因为这两个数字必须真正对应，这样关系才能起作用。

如果`AircraftType.TypeID`不是一个自动增加的值，实体框架核心会为`AircraftTypeDetail.AircraftTypeID`做一个，这会导致问题。`AircraftType.TypeNr`没有自动增加的值，但是实体框架核心仍然不存储在源代码中明确分配的值。实体框架核心然后为`AircraftType.TypeID`使用自动增量值，这是`AircraftTypeDetail.AircraftTypeID`指定的。只有当`AircraftType.TypeID`和`AircraftTypeDetail.AircraftTypeID`都设置为`ValueGeneratedNever()`时，您才能自由设置数值。在这里，你必须帮点忙，将`AircraftTypeDetail.AircraftTypeID`配置为没有自动增量值。

```cs
builder.Entity<AircraftTypeDetail>().Property(x => x.AircraftTypeID).ValueGeneratedNever();
```

如果实体类`AircraftTypeDetail`有不同的主键名（例如，`No`），实体框架核心将创建这个主键列作为自动增值列，并在`AircraftType`表中添加一个外键列（名为`DetailNo`）。这种关系将是 1:0/1 的关系，所以可能有没有`AircraftTypeDetail`对象的`AircraftType`对象。那么你就不容易从数据中看出这种关系；例如，`AircraftType`对象#456 可以与`AircraftTypeDetail`对象#72 相关联。

一个`DbSet<AircraftTypeDetail>`不必存在于上下文类中。另外，`AircraftType`和`AircraftTypeDetail`之间的关系是单向关系，因为从`AircraftType`到`AircraftTypeDetail`只有一种导航类型，而从`AircraftTypeDetail`到`AircraftType`没有。从实体框架核心的角度来看，这很好，在这种情况下，`AircraftTypeDetail`作为一个纯粹依赖于`AircraftType`的对象存在在技术上是非常合适的。

## 指数

实体框架核心自动为所有外键列分配一个索引。此外，您可以使用 Fluent API 中的方法`HasIndex()`来分配任意索引（可能会添加`IsUnique()`和`ForSqlServerIsClustered()`）。语法比经典的实体框架更简单。然而，与传统的实体框架不同，您不能在实体框架核心中使用数据注释进行索引。

以下是一些例子：

```cs
// Index with one column
modelBuilder.Entity<Flight>().HasIndex(x => x.FreeSeats);
// Index with two columns
modelBuilder.Entity<Flight>().HasIndex(f => new {f.Departure, f.Destination});
// Unique Index: Then there could be only one Flight on each Flight route ...
modelBuilder.Entity<Flight>().HasIndex(f => new {f.Departure, f.Destination}).IsUnique();
// Unique Index and Clustered Index: there can only be one CI per table (usually PK)
modelBuilder.Entity<Flight>().HasIndex(f => new {f.Departure, f.Destination}).IsUnique().ForSqlServerIsClustered();
```

实体框架核心用前缀`IX_`命名数据库中的索引。

使用`HasName()`，您可以影响数据库中索引的名称，就像在`modelBuilder.Entity<Flight>().HasIndex(x=>x.FreeSeats).HasName("Index_FreeSeats");`中一样。

在图 6-3 中，有三个外键关系索引，其中一个基于主键。其余两个是手动创建的。

![A461790_1_En_6_Fig3_HTML.jpg](img/A461790_1_En_6_Fig3_HTML.jpg)

图 6-3：Indexes in SQL Server Management Studio

## Fluent API 的语法选项

对于较大的对象模型，实体框架核心上下文类中的`OnModelCreating()`方法中的 Fluent API 配置可能会变得非常大。因此，Entity Framework Core 提供了各种不同的选项来构建不同的内容，而不是迄今为止显示的顺序调用。

### 顺序配置

这些语句的起点是清单 6-2 中所示的实体类`Flight`的顺序配置。

```cs
modelBuilder.Entity<Flight>().HasKey(f => f.FlightNo);
modelBuilder.Entity<Flight>().Property(b => b.FlightNo).ValueGeneratedNever();

// ----------- Length and null values
modelBuilder.Entity<Flight>().Property(f => f.Memo).HasMaxLength(5000);
modelBuilder.Entity<Flight>().Property(f => f.Seats).IsRequired();

// ----------- Calculated column
modelBuilder.Entity<Flight>().Property(p => p.Utilization)
         .HasComputedColumnSql("100.0-(([FreeSeats]*1.0)/[Seats])*100.0");

// ----------- Default values
modelBuilder.Entity<Flight>().Property(x => x.Price).HasDefaultValue(123.45m);
modelBuilder.Entity<Flight>().Property(x => x.Departure).HasDefaultValue("(not set)");
modelBuilder.Entity<Flight>().Property(x => x.Destination).HasDefaultValue("(not set)");
modelBuilder.Entity<Flight>().Property(x => x.Date).HasDefaultValueSql("getdate()");

//// ----------- Indexes
//// Index over one column
modelBuilder.Entity<Flight>().HasIndex(x => x.FreeSeats).HasName("Index_FreeSeats");
//// Index over two columns
modelBuilder.Entity<Flight>().HasIndex(f => new { f.Departure, f.Destination });

Listing 6-2Fluent API Calls for the Entity Class Flight Without Structuring
```

### 通过 Lambda 语句构建

这种结构化形式通过在方法`Entity()`中输入带有命令序列的 lambda 表达式，消除了`modelBuilder.Entity<Flight>()`的不断重复；见清单 6-3 。

```cs
modelBuilder.Entity<Flight>(f =>
{
 // ----------- PK
 f.HasKey(x => x.FlightNo);
 f.Property(x => x.FlightNo).ValueGeneratedNever();
 //// ----------- Length and null values
 f.Property(x => x.Memo).HasMaxLength(5000);
 f.Property(x => x.Seats).IsRequired();
 // ----------- Calculated column
 f.Property(x => x.Utilization)
 .HasComputedColumnSql("100.0-(([FreeSeats]*1.0)/[Seats])*100.0");

 // ----------- Default values
 f.Property(x => x.Price).HasDefaultValue(123.45m);
 f.Property(x => x.Departure).HasDefaultValue("(not set)");
 f.Property(x => x.Destination).HasDefaultValue("(not set)");
 f.Property(x => x.Date).HasDefaultValueSql("getdate()");

 // ----------- Indexes
 // Index with one column
 f.HasIndex(x => x.FreeSeats).HasName("Index_FreeSeats");
 // Index with two columns
 f.HasIndex(x => new { x.Departure, x.Destination });
});

Listing 6-3Fluent API Calls Structured by Lambda Statement
```

### 子程序结构化

在清单 6-4 所示的结构化形式中，实体类的配置存储在一个子程序中。

```cs
modelBuilder.Entity<Flight>(ConfigureFlight);

private void ConfigureFlight(EntityTypeBuilder<Flight> f)
  {
   // ----------- PK
   f.HasKey(x => x.FlightNo);
   f.Property(x => x.FlightNo).ValueGeneratedNever();
   //// ----------- Length and null values
   f.Property(x => x.Memo).HasMaxLength(5000);
   f.Property(x => x.Seats).IsRequired();
   // ----------- Calculated column
   f.Property(x => x.Utilization)
    .HasComputedColumnSql("100.0-(([FreeSeats]*1.0)/[Seats])*100.0");

   // ----------- Default values
   f.Property(x => x.Price).HasDefaultValue(123.45m);
   f.Property(x => x.Departure).HasDefaultValue("(not set)");
   f.Property(x => x.Destination).HasDefaultValue("(not set)");
   f.Property(x => x.Date).HasDefaultValueSql("getdate()");

   // ----------- Indexes
   // Index with one column
   f.HasIndex(x => x.FreeSeats).HasName("Index_FreeSeats");
   // Index with two columns
   f.HasIndex(x => new { x.Departure, x.Destination });
  }

Listing 6-4Fluent API Calls Structured by Subroutine
```

### 通过配置类构建

在 Entity Framework Core 2.0 中，微软引入了另一个结构化选项。继经典实体框架中存在的`EntityTypeConfiguration<T>`继承类中的配置外包之后，实体框架核心现在提供了`IEntityTypeConfiguration <EntityType>`接口，使用该接口可以为实体类型实现单独的配置类；见清单 6-5 。

## 使用 Fluent API 进行批量配置

```cs
using BO;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace DA
{
    /// <summary>
    /// Configuration Class for Entity Class Flight
    /// EFCore >= 2.0
    /// </summary>
    class FlightETC : IEntityTypeConfiguration<Flight>
    {
        public void Configure(EntityTypeBuilder<Flight> f)
        {
            // ----------- PK
            f.HasKey(x => x.FlightNo);
            f.Property(x => x.FlightNo).ValueGeneratedNever();
            //// ----------- Length and null values
            f.Property(x => x.Memo).HasMaxLength(5000);
            f.Property(x => x.Seats).IsRequired();
            // ----------- Calculated column
            f.Property(x => x.Utilization)
                .HasComputedColumnSql("100.0-(([FreeSeats]*1.0)/[Seats])*100.0");

            // ----------- Default values
            f.Property(x => x.Price).HasDefaultValue(123.45m);
            f.Property(x => x.Departure).HasDefaultValue("(not set)");
            f.Property(x => x.Destination).HasDefaultValue("(not set)");
            f.Property(x => x.Date).HasDefaultValueSql("getdate()");

            // ----------- Indexes
            // Index with one column
            f.HasIndex(x => x.FreeSeats).HasName("Index_FreeSeats");
            // Index with two columns
            f.HasIndex(x => new { x.Departure, x.Destination });
        }
    }
}
```

`Listing 6-5` Fluent API Calls Structured by `IEntityTypeConfiguration`

您可以通过调用`OnModelCreating()`中的`modelBuilder.ApplyConfiguration<EntityClass>(ConfigurationObject)`来使用这个配置类，如下所示:

```cs
modelBuilder.ApplyConfiguration<Flight>(new FlightETC());
```

Fluent API 中的另一个选项是不配置每个单独的实体类，而是一次配置几个。被传递的`ModelBuilder`对象的子对象`Model`通过`GetEntityTypes()`用接口`IMutableEntityType`以对象的形式提供了所有实体类的列表。此接口提供对实体类的所有配置选项的访问。清单 6-6 中的示例显示如下:

*   它避免了上下文类中所有表名都被命名为属性名`DbSet<EntityClass>`的惯例。使用`entity.Relational().TableName = entity.DisplayName()`，所有的表都被命名为实体类。例外只是那些有`[Table]`注释的类，所以你有机会设置与规则的个别偏差。

*   确保以字母`NO`结尾的属性自动成为主键，并且这些主键没有自动递增的值。

```cs
protected override void OnModelCreating(ModelBuilder builder)
{
    ...
    #region Bulk configuration via model class for all table names
    foreach (IMutableEntityType entity in modelBuilder.Model.GetEntityTypes())
    {
        // All table names = class names (~ EF 6.x),
        // except the classes that have a [Table] annotation
        var annotation = entity.ClrType.GetCustomAttribute<TableAttribute>();
        if (annotation == null)
        {
            entity.Relational().TableName = entity.DisplayName();
        }
    }
    ...
    #region Bulk configuration via model class for primary key
    foreach (IMutableEntityType entity in modelBuilder.Model.GetEntityTypes())
    {
        // properties ending in the letters "NO" automatically become the primary key and there are no auto increment values for these primary keys.
        var propNr = entity.GetProperties().FirstOrDefault(x => x.Name.EndsWith("No"));
        if (propNr != null)
        {
            entity.SetPrimaryKey(propNr);
            propNr.ValueGenerated = ValueGenerated.Never;
        }
    }
}
```

`Listing 6-6` Bulk Configuration in the Fluent API