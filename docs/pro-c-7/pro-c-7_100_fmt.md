# 测试驱动 AutoLotDAL_Core2

在您可以使用控制台应用程序测试数据访问代码之前，您需要决定是在测试中使用完整的依赖注入，还是仅使用无参构造函数创建新的上下文，并使用`OnConfiguring()`方法中的回退配置。对于这些示例，我将使用回退机制。

打开`AutoLotDAL_Core2_TestDriver`项目中的`Program.cs`文件。在文件顶部添加以下`using`语句：

```csharp
using System;
using System.Linq;
using AutoLotDAL_Core2.DataInitialization;
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Models;
using AutoLotDAL_Core2.Repos;
using Microsoft.EntityFrameworkCore;
```

将`Main()`方法更新为以下内容：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with ADO.NET EF Core 2 *****\n");
    using (var context = new AutoLotContext())
    {
        MyDataInitializer.RecreateDatabase(context);
        MyDataInitializer.InitializeData(context);
        foreach (Inventory c in context.Cars)
        {
            Console.WriteLine(c);
        }
    }
    Console.WriteLine("***** Using a Repository *****\n");
    using (var repo = new InventoryRepo())
    {
        foreach (Inventory c in repo.GetAll())
        {
            Console.WriteLine(c);
        }
    }
    Console.ReadLine();
}
```

运行此代码首先会删除并创建数据库（使用迁移），填充数据，然后检索记录，首先使用`AutoLotContext`，然后使用`InventoryRepo`。

请随意从第 22 章版本中复制额外的测试代码，以测试新数据访问层的其他功能。

### 源代码

您可以在第 32 章子目录中找到更新后的`AutoLotDAL_Core2`示例。

### 总结

本章向您介绍了 Entity Framework 的最新版本 EF Core 2.0。EF 允许您针对与业务领域紧密映射的概念模型进行编程。虽然您可以以任何方式重塑实体，但 EF 运行时会确保更改后的数据映射到正确的物理表数据。

您从学习 EF 6 和 EF Core 之间的一些差异开始本章，然后将 EF 6 数据访问层转换为使用 EF Core 2.0 的跨平台版本。这个新版本将作为您将在第 33 章和第 34 章中构建的 ASP.NET Core 项目的数据访问层。