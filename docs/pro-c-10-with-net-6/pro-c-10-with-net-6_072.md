# 表映射方案

EF Core 中有两种类到表的映射方案：*每个层次结构一张表*（TPH）和*每个类型一张表*（TPT）。TPH 映射是默认方案，它将继承层次结构映射到单个表。TPT 映射在 EF Core 5 中引入，它将层次结构中的每个类映射到其自己的表。

> **注意** 类也可以映射到视图和原始 SQL 查询。这些被称为*查询类型*，将在本章后面介绍。

## 每个层次结构一张表映射

考虑以下示例，该示例展示了[第 20 章](https://doi.org/10.1007/978-1-4842-7869-7_20)中的 `Car` 类被拆分为两个类：一个基类（`BaseEntity`）用于 `Id` 和 `TimeStamp` 属性，其余属性保留在 `Car` 类中。TPH 示例的代码位于本章源代码的 `AutoLot.TPH` 项目中。

```csharp
//BaseEntity.cs

namespace AutoLot.TPH.Models;
```


```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    public byte[] TimeStamp { get; set; }
}

//Car.cs
namespace AutoLot.TPH.Models;
public class Car : BaseEntity
{
    public string Color { get; set; }
    public string PetName { get; set; }
    public int MakeId { get; set; }
}
```

为了让 EF Core 知道某个实体类是对象模型的一部分，需要为该实体添加一个 `DbSet<T>` 属性。创建一个 `ApplicationDbContext` 类，并将其更新为以下内容：

```csharp
using Microsoft.EntityFrameworkCore;
using AutoLot.TPH.Models;
namespace AutoLot.TPH;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }

    public DbSet<Car> Cars { get; set; }
}
```

请注意 `ApplicationDbContext` 类中的 `DbSet<T>` 属性。这告诉 EF Core，`Car` 类映射到数据库中的 `Cars` 表（更多信息请参见“实体约定”部分）。另外，请注意 `BaseEntity` 类没有 `DbSet<T>` 属性。这是因为在 TPH 方案中，整个层次结构会变成*一个*表。继承链中各个表的属性会被折叠到拥有 `DbSet<T>` 属性的表中。以下 SQL 展示了这一点：

```sql
CREATE TABLE [dbo].Cars NOT NULL,
    [Color] NVARCHAR NULL,
    [PetName] NVARCHAR NULL,
    [MakeId] [INT] NOT NULL,
    [TimeStamp] VARBINARY NULL,
    CONSTRAINT [PK_Cars] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )
    WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF,
          IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON,
          OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
```

## 按类型映射表

为了探索 TPT 映射方案，可以使用 `BaseEntity` 和 `Car` 类，即使基类被标记为抽象类。由于 TPH 是默认方案，必须指示 EF Core 将每个类映射到一个表。这可以通过数据注解（本章稍后介绍）或 Fluent API 来实现。要使用 TPT 映射方案，请在 `ApplicationDbContext` 的 `OnModelCreating()` 方法中使用以下 Fluent API 代码。

这些示例位于本章代码示例的 `AutoLot.TPT` 项目中。

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<BaseEntity>().ToTable("BaseEntities");
    modelBuilder.Entity<Car>().ToTable("Cars");
}
```

EF Core 将创建两个表，如下所示。索引也表明 `BaseEntities` 表和 `Cars` 表之间存在一对一映射。

```sql
CREATE TABLE [dbo].BaseEntities NOT NULL,
    [TimeStamp] VARBINARY NULL,
    CONSTRAINT [PK_BaseEntities] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF,
           ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF)
    ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

CREATE TABLE [dbo].Cars NULL,
    [PetName] NVARCHAR NULL,
    [MakeId] [INT] NOT NULL,
    CONSTRAINT [PK_Cars] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS
           = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[Cars] WITH CHECK ADD CONSTRAINT [FK_Cars_BaseEntities_Id] FOREIGN
KEY([Id])
REFERENCES [dbo].[BaseEntities] ([Id])
GO

ALTER TABLE [dbo].[Cars] CHECK CONSTRAINT [FK_Cars_BaseEntities_Id]
GO
```

> **注意** 按类型映射表可能会对性能产生显著影响，在使用此映射方案之前应予以考虑。有关更多信息，请参阅文档：[`docs.microsoft.com/en-us/ef/core/performance/modeling-for-performance#inheritance-mapping`](https://docs.microsoft.com/en-us/ef/core/performance/modeling-for-performance#inheritance-mapping)


