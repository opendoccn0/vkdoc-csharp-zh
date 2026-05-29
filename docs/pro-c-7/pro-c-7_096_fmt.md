# 使用迁移创建数据库

迁移在 EF Core 中得到了更好的改进。EF 6 迁移会创建数据库定义的哈希值，并将其存储在数据库的迁移表中。如果两个开发人员进行了更改，由于哈希是单向的，无法合并这些更改。这使得在团队环境中使用迁移变得非常困难。

EF Core 已完全从过程中移除了哈希值。数据库中只存储迁移的名称和 EF 版本号。数据库定义存储在一个名为`<contextname>ModelSnapshot.cs`的 C# 文件中。然后开发人员可以使用标准的差异工具来解决任何冲突的更改。

迁移可以使用包管理器控制台命令（例如`add-migration`、`update-database`等）或新的 .NET Core CLI 来运行。学习 .NET Core CLI 版本的优势在于它可以从任何命令行运行，而不仅仅是包管理器控制台。

## 使用 EF .NET CLI 命令

在使用 EF .NET CLI 命令之前，你的项目文件必须配置正确的包。这在本章前面已经通过将以下项添加到`AutoLotDAL_Core2`项目文件中完成：

你需要位于定义 .NET Core CLI 命令选项的项目文件所在的目录中。打开命令提示符并导航到包含`AutoLotDAL_Core2.csproj`项目文件的目录。你也可以从包管理器控制台执行这些命令，因为它兼作命令提示符。只需确保切换到正确的目录。你可以使用以下命令执行此操作（假设你刚刚打开了包管理器控制台）：

```
cd .\AutoLotDAL_Core2
```

要查看使用 .NET CLI 的 EF 可用命令的完整列表，请在命令提示符下执行以下命令：

```
dotnet ef
```

这将显示 EF 独角兽的 ASCII 艺术图和可用命令列表。要获取有关任何命令的更多信息，请使用`-h`（或`--help`）选项执行该命令。

```
dotnet ef migrations -h
```

要添加迁移以创建数据库，请确保保存所有文件，构建项目（为了安全起见），然后执行以下命令：

```
dotnet ef migrations add Initial --context AutoLotDAL_Core2.EF.AutoLotContext -o EF\Migrations
```

迁移将被命名为`Initial`，使用完全限定的`AutoLotContext`，并将生成的迁移放置在`EF\Migrations`目录中。这将创建用于更新数据库的时间戳文件（类似于 EF 6 迁移），并创建存储完整数据库模型的`AutoLotContextModelSnapshot.cs`文件。

要应用此迁移，只需执行以下命令：

```
dotnet ef database update
```