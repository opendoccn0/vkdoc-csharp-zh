# 6. 本地数据访问 III：SQLite

摘要

在最后两章中，我们了解了如何使用 Jet API、应用程序存储和 IndexedDB 在本地读写数据。在本章中，我们将讨论 Windows 8 应用的另一个本地存储选项：SQLite。本章首先介绍 SQLite，然后我们将探讨在项目中包含 SQLite 所需的各种设置过程。我们还将学习使用 sqlite-net（一个 SQLite 包装器）。一如既往，我们将在本章结束时开发一个使用 SQLite 作为数据存储选项的 Windows 8 应用。我们在此账单提醒应用中使用 MVVM Light 作为 MVVM 框架，通过这种方式，我们学习如何在项目中集成和使用 MVVM Light（最流行的 MVVM 框架之一）。

在最后两章中，我们了解了如何使用 Jet API、应用程序存储和 IndexedDB 在本地读写数据。在本章中，我们将讨论 Windows 8 应用的另一个本地存储选项：SQLite。本章首先介绍 SQLite，然后我们将探讨在项目中包含 SQLite 所需的各种设置过程。我们还将学习使用 sqlite-net（一个 SQLite 包装器）。一如既往，我们将在本章结束时开发一个使用 SQLite 作为数据存储选项的 Windows 8 应用。我们在此账单提醒应用中使用 MVVM Light 作为 MVVM 框架，通过这种方式，我们学习如何在项目中集成和使用 MVVM Light（最流行的 MVVM 框架之一）。

## SQLite 简介

SQLite 是一个软件库，它实现了一个自包含、无服务器、零配置、事务性的 SQL 数据库引擎。它是一个基于文件的数据库，无需像 SQLServer、Oracle 等数据库引擎即可使用。SQLite 是一个关系数据库管理系统，包含在一个小型 C 编程库中。SQLite 是世界上部署最广泛的 SQL 数据库引擎，其源代码存在于公共领域。它可免费用于私人和商业目的。

SQLite 在特性上与 SQL Server Compact 非常相似，但与 SQL Server Compact（在大多数情况下是操作系统（Windows Phone OS、Windows Mobile OS）的一部分）不同，SQLite 是一个嵌入式数据库，必须显式地包含在应用中，并在应用内进程中运行。任何 SQLite 数据库文件都可以从一个平台复制到另一个平台，而无需考虑 CPU 的字节顺序。

## 集成 SQLite

现在我们将了解如何集成 SQLite。SQLite 开发团队通过打包二进制文件的方式，使其能够根据 CPU 架构拉取正确的 DLL，从而简化了在 Windows 8 应用中集成 SQLite 的过程。要从 Visual Studio 的“工具”菜单安装 SQLite，请选择“扩展和更新”菜单。这将打开“扩展和更新”对话框窗口。在搜索词中搜索 `sqlite`。这将显示适用于 Windows Runtime 的 SQLite 包，如图 6-1 所示。

![A978-1-4302-4993-1_6_Fig1_HTML.jpg](img/A978-1-4302-4993-1_6_Fig1_HTML.jpg)

图 6-1. 搜索结果显示了适用于 Windows Runtime 的 SQLite 包

点击“下载”按钮将安装 SQLite 运行时并重启 Visual Studio。安装完成后，您可以使用引用管理器在项目中引用 SQLite。SQLite 将显示在“Windows”部分下的“扩展”中，如图 6-2 所示。

![A978-1-4302-4993-1_6_Fig2_HTML.jpg](img/A978-1-4302-4993-1_6_Fig2_HTML.jpg)

图 6-2. 为适用于 Windows Runtime 的 SQLite 添加项目引用

我们还应该引用 Microsoft Visual C++ 运行时包，因为适用于 Windows Runtime 的 SQLite 依赖于它。事实上，所有本机库都需要 Visual C++ 运行时包。

现在，当您编译项目时，会出现编译时错误，因为我们无法将项目目标设置为“任何 CPU”；因此，我们需要转到项目的“配置管理器”对话框，将目标平台更改为 X86，如图 6-3 所示。要针对多种架构（如 X86、x64 和 ARM），我们需要创建三个独立的包——每个架构一个——然后将这些包上传到 Windows 应用商店，如图 6-4 和 6-5 所示。

![A978-1-4302-4993-1_6_Fig5_HTML.jpg](img/A978-1-4302-4993-1_6_Fig5_HTML.jpg)

图 6-5. 将所有三个包添加到 Windows 应用商店应用提交向导

![A978-1-4302-4993-1_6_Fig4_HTML.jpg](img/A978-1-4302-4993-1_6_Fig4_HTML.jpg)

图 6-4. 创建针对所有三种架构的包

![A978-1-4302-4993-1_6_Fig3_HTML.jpg](img/A978-1-4302-4993-1_6_Fig3_HTML.jpg)

图 6-3. 从 Visual Studio 配置管理器更改目标平台

此时，SQLite 库已成为项目的一部分，但我们还需要一个 C# 中的托管包装器来与 C++ 库交互。由于编写类似的内容不在本书的讨论范围内，我们使用一个基于 LINQ 的开源包装器 sqlite-net，我们可以从 NuGet 获取它（参见图 6-6）。

![A978-1-4302-4993-1_6_Fig6_HTML.jpg](img/A978-1-4302-4993-1_6_Fig6_HTML.jpg)

图 6-6. 将 sqlite-net 库添加到项目

## MVVM Light 工具包简介

最流行的 MVVM 框架之一是 MVVM Light 工具包，它是一个多功能框架，允许您构建自定义应用程序。它有助于解决构建 MVVM 应用程序中的一些关键点。MVVM Light 最初由 Laurent Bugnion 为 Silverlight 和 Windows Phone 开发，后来移植到 Windows 8 应用。MVVM Light 工具包包含多个组件，使编写 MVVM 应用程序更加容易，包括以下内容。

*   `ObservableObject:` 此类基本上实现了 `INotifyPropertyChanged`，可以在不需要 `ViewModelBase` 但仍需要 `INotifyPropertyChanged` 功能的地方使用。
*   `ViewModelBase:` 此类可用作 ViewModel 的基类，并实现了 `INotifyPropertyChanged`。
*   `Messenger`: 此类用于在应用程序内部进行通信。
*   `RelayCommand`: 它实现了 `ICommand` 接口，按钮控件需要该接口将调用传递给 ViewModel 中的函数。
*   Visual Studio 项目模板。

适用于 Visual Studio 2012 的 MVVM Light 工具包可以从 [`http://mvvmlight.codeplex.com/`](http://mvvmlight.codeplex.com/) 下载。

安装工具包后，您将看到 Visual Studio 2012 的“新建项目”对话框中有一个新的项目模板，如图 6-7 所示。

![A978-1-4302-4993-1_6_Fig7_HTML.jpg](img/A978-1-4302-4993-1_6_Fig7_HTML.jpg)

图 6-7. MVVM Light Windows 应用商店应用项目模板

我们也可以通过从 NuGet 获取 MVVM Light 来将其包含在现有项目中，如图 6-8 所示。

![A978-1-4302-4993-1_6_Fig8_HTML.jpg](img/A978-1-4302-4993-1_6_Fig8_HTML.jpg)

图 6-8. 从 NuGet 包引用 MVVM Light

## 构建账单提醒 Windows 8 应用

### 既然我们已经了解了 SQLite 和 MVVM Light 的基础知识，我们将运用这些技能来构建一个简单的账单提醒 Windows 8 应用。通过构建此应用，您将学习如何集成 SQLite 并将其用作 Windows 8 应用中的本地数据库。您还将学习应用一些 MVVM 和 XAML 技术，如 ViewModelLocator、IOC、EventAggregator、RelayCommand 和 ValueConverter。了解这些技术将帮助您理解一些常见的 MVVM 实现实践，这些实践在使用其他 MVVM 框架（如 Caliburn.Micro 和 Prism）时也可以应用。

我们的账单提醒应用是一个个人理财应用程序，有助于跟踪个人的账单。使用此应用，用户可以创建账单提醒。如图 6-9 所示，此应用在起始页显示最近的账单，并提供一个将账单标记为已支付的选项。

![A978-1-4302-4993-1_6_Fig9_HTML.jpg](img/A978-1-4302-4993-1_6_Fig9_HTML.jpg)

图 6-9. 账单提醒应用起始页列出了最近的账单

### 项目结构

该项目包含三个主要文件夹，分别对应 Model、ViewModel 和 View。图 6-10 所示的项目结构与我们在第 1 章中创建的纽约时报畅销书 MVVM 示例非常相似。

![A978-1-4302-4993-1_6_Fig10_HTML.jpg](img/A978-1-4302-4993-1_6_Fig10_HTML.jpg)

图 6-10. 账单提醒应用项目结构

### 创建数据库表

我们的账单提醒应用的主要功能是帮助跟踪账单。在此应用中，我们可以创建新账单、编辑账单以及将账单标记为已支付。为此，我们创建三个 SQLite 数据库表。

*   Category：这是一个查找表，用于将账单分组到不同的类别，例如信用卡、贷款等。
*   Bill：此表存储账单详细信息。
*   Paid Bill：此表用于跟踪已支付账单的详细信息。

sqlite-net 的方法类似于其他基于 ORM 的数据库，如适用于 Windows Phone 的 SQLCE。因此，我们将为需要创建的每个表创建一个类，并使用属性来增强这些属性（参见图 6-11）。这将让 sqlite-net 在 SQLite 中生成表时分配匹配的列属性。

![A978-1-4302-4993-1_6_Fig11_HTML.jpg](img/A978-1-4302-4993-1_6_Fig11_HTML.jpg)

图 6-11. 账单提醒 SQLite 表的类图

这些类（如清单 6-1 所示）通过 sqlite-net 库支持的属性进行了增强。让我们简要了解一下每个属性的功能。

*   PrimaryKey：用于唯一标识表中的每条记录。
*   AutoIncrement：与 PrimaryKey 列结合使用，以便在每次插入新行时自动创建一个值。
*   MaxLength：用于指定可以存储在列中的最大字符数。
*   Indexed：用于很可能在查询中用作 WHERE 子句、ORDER BY 或 JOIN 的列。在适当的列上建立索引可以提高性能。

清单 6-1. Category、Bill 和 PaidBill 类

`public class Category`
`{`
    `[PrimaryKey, AutoIncrement]`
    `public int CategoryID { get; internal set; }`
    `[MaxLength(50)]`
    `public string Name { get; internal set; }`
`}`
`public class Bill`
`{`
    `[PrimaryKey, AutoIncrement]`
    `public int BillID { get; internal set; }`
    `[MaxLength(150)]`
    `public string Name { get; internal set; }`
    `public DateTime DueDate { get; internal set; }`
    `public bool IsRecurring { get; internal set; }`
    `public int CategoryID{get; internal set; }`
    `public Decimal Amount { get; internal set; }`
`}`
`public class PaidBill`
`{`
    `[PrimaryKey]`
    `public int PaidBillID { get; internal set; }`
    `[Indexed]`
    `public int BillID { get; internal set; }`
    `public DateTime PaidDate { get; internal set; }`
    `public Decimal Amount { get; internal set; }`
`}`

注意 我们有意省略了本章中的一些代码（如值转换器），以简化说明并提高可读性。您可以从 APress 网站下载的源代码包含完整的实现。

如前所述，SQLite 数据库是一个单文件数据库。让我们将其命名为 `billreminder.sqlite`，并将该文件存储在应用的本地文件夹中。要创建数据库，请将清单 6-2 中所示的代码添加到 `APP.xaml` 的 `OnLaunched` 方法中。

清单 6-2. 创建包含三个表的 SQLite 数据库

`private string dBPath = string.Empty;`
`public string DBPath`
`{`
    `get`
    `{`
        `return dBPath;`
    `}`
    `set`
    `{`
        `if (dBPath == value)`
        `{`
            `return;`
        `}`
        `dBPath = value;`
    `}`
`}`
`protected override void OnLaunched(LaunchActivatedEventArgs args)`
`{`
    `Frame rootFrame = Window.Current.Content as Frame;`
    `// 当窗口已有内容时，不要重复应用初始化，`
    `// 只需确保窗口处于活动状态`
    `if (rootFrame == null)`
    `{`
        `// 创建一个框架作为导航上下文并导航到第一个页面`
        `rootFrame = new Frame();`
        `dBPath = Path.Combine(`
            `Windows.Storage.ApplicationData.Current.LocalFolder.Path,`
            `"billreminder.sqlite");`
        `// 初始化数据库`
        `using (var db = new SQLite.SQLiteConnection(dBPath))`
        `{`
            `// 如果表不存在则创建它们`
            `db.CreateTable<Category>();`
            `db.CreateTable<Bill>();`
            `db.CreateTable<PaidBill>();`
            `LoadDefaultData();`
            `}`
        `// 将框架放入当前窗口`
        `Window.Current.Content = rootFrame;`
    `}`
    `if (rootFrame.Content == null)`
    `{`
        `if (!rootFrame.Navigate(typeof(MainPage), args.Arguments))`
        `{`
            `throw new Exception("Failed to create initial page");`
        `}`
    `}`
    `// 确保当前窗口处于活动状态`
    `Window.Current.Activate();`
    `DispatcherHelper.Initialize();`
`}`

清单 6-2 中的代码创建数据库和表（如果尚未创建），并将调用 `LoadDefaultData` 方法以将默认值插入到 Category 表中。我们使用了 sqlite-net 的 `SQLLiteConnection` 类来创建表。`SQLLiteConnection` 类的 `CreateTable` 方法接受一个类作为参数，用于根据该类的属性和特性在数据库中创建一个表（参见清单 6-3）。

清单 6-3. 将默认数据加载到 Category 表中

`private void LoadDefaultData()`
`{`
    `using (var db = new SQLite.SQLiteConnection(dBPath))`
    `{`
        `if (!db.Table<Category>().Any())`
        `{`
            `db.Insert(new Category()`
            `{`
                `Name = "信用卡"`
            `});`
            `db.Insert(new Category()`
            `{`
                `Name = "贷款"`
            `});`
            `db.Insert(new Category()`
            `{`
                `Name = "公用事业"`
            `});`
        `}`
    `}`
`}`

### 模型

除了我们已经讨论过的 ORM 类文件（Category、Bill 和 PaidBill）之外，Model 文件夹还包括 `IDataService` 接口和 `DataService` 类。`DataService` 类是所有数据库交互（如创建、读取、更新和删除（CRUD）操作的方法）的中央存储库。清单 6-4 显示了 `DataService` 类中用于插入、更新和读取账单的三个方法。在每个方法中，在使用 `SQLiteConnection` 建立连接后，我们使用 `Insert`、`Update` 或 `Get` 方法来添加、更新或读取账单数据。

清单 6-4. 用于添加、更新和检索账单的方法

`public void AddBill(Bill bill)`
`{`
    `using (var db = new SQLite.SQLiteConnection(DBPath))`
    `{`
        `db.Insert(bill);`
    `}`
`}`
`public void UpdateBill(Bill bill)`
`{`
    `using (var db = new SQLite.SQLiteConnection(DBPath))`
    `{`
        `db.Update(bill);`
    `}`
`}`
`public Bill GetBillByID(int billID)`
`{`
    `using (var db = new SQLite.SQLiteConnection(DBPath))`
    `{`
        `return db.Get<Bill>(billID);`
    `}`
`}`

`DataService` 类还包括一个 `GetBills` 方法，该方法将日期作为参数。此方法通过使用 `SQLiteConnection` 对象的 `Query` 方法执行 SQL 查询来获取给定月份的所有账单（参见清单 6-5）。`Query` 方法的泛型参数指定要为每一行创建的对象的类型。它可以是您的表类之一，也可以是任何其他具有与查询返回的列匹配的公共属性的类。

清单 6-5. GetBills 方法获取给定月份的所有账单

`public ObservableCollection<Billtem> GetBills(DateTime month)`
`{`
    `DateTime fromDate = new DateTime(month.Year, month.Month, 1);//该月的第一天`
    `DateTime toDate = fromDate.AddMonths(1).AddDays(-1);// 该月的最后一天`
    `string sql = string.Format("SELECT b.BillID,b.Name, c.Name as Category, b.DueDate, p.PaidDate, b.Amount, p.Amount as PaidAmount FROM Bill b Join Category c on b.CategoryID= c.CategoryID LEFT JOIN PaidBill p on (p.BillID = b.BillID ) WHERE (b.IsRecurring = 1 or b.DueDate BETWEEN '{0}' AND '{1}')", fromDate.ToString("MM/dd/yyy"), toDate.ToString("MM/dd/yyy"));`
    `var bills = new ObservableCollection<Billtem>();`
    `using (var db = new SQLite.SQLiteConnection(DBPath))`
    `{`
        `var query = db.Query<Billtem>(sql);`
        `foreach (var item in query)`
        `{`
            `Billtem bi = new Billtem(this);`
            `bi.BillID = item.BillID;`
            `bi.Name = item.Name;`
            `bi.Category = item.Category;`
            `bi.DueDate = item.DueDate;`
            `bi.Amount = item.Amount;`
            `bi.PaidAmount = item.PaidAmount;`
            `bi.PaidDate = item.PaidDate;`
            `if (bi.PaidAmount > 0 && bi.PaidDate > DateTime.MinValue)`
            `{`
                `bi.IsPaid = true;`
            `}`
            `bills.Add(bi);`
        `}`
    `}`
    `return bills;`
`}`

为了匹配查询的公共属性，我们创建了一个新类 `Billtem`，如清单 6-6 所示。此类继承自 MVVM Light 的 `ObservableObject`，而后者又实现了 `INotifyPropertyChanged`。

清单 6-6. 保存账单信息的 BillItem 类的属性

`public class Billtem : ObservableObject`
`{`
    `private readonly IDataService _dataService;`
    `public Billtem() { }`
    `public Billtem(IDataService dataService)`
    `{`
        `_dataService = dataService;`
    `}`
    `public int BillID { get; set; }`
    `private string _name = string.Empty;`
    `public string Name`
    `{`
        `get`
        `{`
            `return _name;`
        `}`
        `set`
        `{`
            `if (_name == value)`
            `{`
                `return;`
            `}`
            `_name = value;`
            `RaisePropertyChanged("Name");`
        `}`
    `}`
    `private string _category = string.Empty;`
    `public string Category`
    `{`
        `get`
        `{`
            `return _category;`
        `}`
        `set`
        `{`
            `if (_category == value)`
            `{`
                `return;`
            `}`
            `_category = value;`
            `RaisePropertyChanged("Category");`
        `}`
    `}`
    `private DateTime _dueDate = System.DateTime.Today;`
    `public DateTime DueDate`
    `{`
        `get`
        `{`
            `return _dueDate;`
        `}`
        `set`
        `{`
            `if (_dueDate == value)`
            `{ return; }`
            `_dueDate = value;`
            `RaisePropertyChanged("DueDate");`
        `}`
    `}`
    `private DateTime _paidDate = System.DateTime.Today;`
    `public DateTime PaidDate`
    `{`
        `get`
        `{`
            `return _paidDate;`
        `}`
        `set`
        `{`
            `if (_paidDate == value)`
            `{ return; }`
            `_paidDate = value;`
            `RaisePropertyChanged("PaidDate");`
        `}`
    `}`
    `private Decimal _amount = 0;`
    `public Decimal Amount`
    `{`
        `get`
        `{`
            `return _amount;`
        `}`
        `set`
        `{`
            `if (_amount == value)`
            `{ return; }`
            `_amount = value;`
            `RaisePropertyChanged("Amount");`
        `}`
    `}`
    `private Decimal _paidAmount = 0;`
    `public Decimal PaidAmount`
    `{`
        `get`
        `{`
            `return _paidAmount;`
        `}`
        `set`
        `{`
            `if (_paidAmount == value)`
            `{ return; }`
            `_paidAmount = value;`
            `RaisePropertyChanged("PaidAmount");`
        `}`
    `}`
    `private bool _isPaid ;`
    `public bool IsPaid`
    `{`
        `get`
        `{`
            `return _isPaid;`
        `}`
        `set`
        `{`
            `if (_isPaid == value)`
            `{ return; }`
            `_isPaid = value;`
            `RaisePropertyChanged("IsPaid");`
        `}`
    `}`
`}`

`BillItem` 类还包括一个 `RelayCommand`，当通过按下“支付”按钮将账单标记为已支付时，该命令会被调用，如图 6-9 所示。`RelayCommand` 将调用传递给 `ExecutePayCommand` 方法，该方法又调用 `DataService` 类中的 `MarkPaid` 方法，如清单 6-7 所示。

清单 6-7. BillItem 类中的 RelayCommand 调用 ExecutePayCommand 方法

`private RelayCommand _payCommand;`
`public RelayCommand PayCommand`
`{`
    `get`
    `{`
        `return _payCommand`
            `?? (_payCommand = new RelayCommand(ExecutePayCommand));`
    `}`
`}`
`private void ExecutePayCommand()`
`{`
    `PaidAmount = Amount;`
    `_dataService.MarkPaid(BillID, PaidAmount);`
    `IsPaid = true;`
`}`

然后，`MarkPaid` 方法通过使用 `SQLiteConnection` 对象的 `Execute` 方法在 `PaidBill` 表中插入一行，如清单 6-8 所示。

清单 6-8. MarkPaid 方法在 PaidBill 表中插入一行

`public void MarkPaid(int billID, decimal amount)`
`{`
    `using (var db = new SQLite.SQLiteConnection(DBPath))`
    `{`
        `db.Execute("INSERT INTO PaidBill (BillID, PaidDate, Amount) values (?,?,?)"`
            `, billID`
            `, DateTime.Today.ToString("MM/dd/yyyy")`
            `, amount);`
    `}`
`}`

### ViewModel

ViewModel 文件夹包含 `ViewModelLocator` 和两个 ViewModel：`MainViewModel` 和 `BillViewModel`。`ViewModelLocator` 是由 MVVM Light 启用的 ViewModel 存储库，它从 `XAML` 内部定位 ViewModel 并将其连接到 View 的 `DataContent`。

`App.xaml` 定义了定位器的一个全局实例，如清单 6-9 所示，各个视图可以将它们的 `DataContent` 绑定到定位器的属性，这些属性提供各个 ViewModel。

清单 6-9. App.xaml 中 ViewModelLocator 的全局实例

`<Application.Resources>`
   `<vm:ViewModelLocator x:Key="Locator"`
                                 `d:IsDataSource="True" />`
    `</Application.Resources>`

MVVM Light 还通过包含一个简单的 IOC 容器以及框架，简化了注册服务和 ViewModel 的过程，如清单 6-10 所示。

清单 6-10. SimpleIOC 容器注册 DataService、NavigationService、MainViewModel 和 BillViewModel

`public class ViewModelLocator`
`{`
    `static ViewModelLocator()`
    `{`
        `ServiceLocator.SetLocatorProvider(() => SimpleIoc.Default);`
        `SimpleIoc.Default.Register<IDataService, DataService>();`
        `SimpleIoc.Default.Register<INavigationService>(() => new NavigationService());`
        `SimpleIoc.Default.Register<MainViewModel>();`
        `SimpleIoc.Default.Register<BillViewModel>();`
    `}`
    `[System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Performance",`
        `"CA1822:MarkMembersAsStatic",`
        `Justification = "This non-static member is needed for data binding purposes.")]`
    `public MainViewModel Main`
    `{`
        `get`
        `{`
            `return ServiceLocator.Current.GetInstance<MainViewModel>();`
        `}`
    `}`
    `[System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Performance",`
        `"CA1822:MarkMembersAsStatic",`
        `Justification = "This non-static member is needed for data binding purposes.")]`
    `public BillViewModel Bill`
    `{`
        `get`
        `{`
            `return ServiceLocator.Current.GetInstance<BillViewModel>();`
        `}`
    `}`
`}`

如清单 6-11 所示，ViewModel 作为 `ViewModelLocator` 的属性公开，并且可以在 `XAML` 中数据绑定到 View 的 `DataContext`。

清单 6-11. MainViewModel 数据绑定到 MainPage.xaml 的 DataContext

`<Page x:Class="BillReminder.MainPage" xmlns="` [`http://schemas.microsoft.com/winfx/2006/xaml/presentation`](http://schemas.microsoft.com/winfx/2006/xaml/presentation) `"`
      `xmlns:x="` [`http://schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) `"`
      `xmlns:d="` [`http://schemas.microsoft.com/expression/blend/2008`](http://schemas.microsoft.com/expression/blend/2008) `"`
      `xmlns:mc="` [`http://schemas.openxmlformats.org/markup-compatibility/2006`](http://schemas.openxmlformats.org/markup-compatibility/2006) `"`
      `xmlns:ignore="` [`http://www.ignore.com`](http://www.ignore.com/) `"`
      `mc:Ignorable="d ignore"`
      `d:DesignHeight="768"`
      `d:DesignWidth="1366"`
      `DataContext="{Binding Main, Source={StaticResource Locator}}">`

#### MainViewModel

`MainViewModel` 构造函数接受 `IDataService` 和 `INavigationService` 作为参数，因为 `SimpleIoc` 容器会自动创建所有对象。此 ViewModel 包含一个名为 `Bills` 的 `BillItem ObservableCollection` 属性。此属性使用 `DataService` 的 `GetBills` 方法检索最近的账单，并将绑定到 `MainPage.xaml` 中的 GridView 控件。`MainViewModel` 还有两个附加属性。

*   SelectedBill：此属性用于查看是否在 `MainPage.xaml` GridView 控件中选择了任何账单，并绑定到 GridView 的 `SelectedItem` 元素属性。
*   ShowAppBar：此属性的目的是在从 GridView 中选择账单时打开 `MainPage.xaml` 的应用栏。应用栏包含一个用于编辑所选账单的按钮控件。`ShowAppBar` 绑定到 AppBar 的 `IsOpen` 元素属性（参见清单 6-12）。

清单 6-12. ShowAppBar 属性绑定到 MainPage.xaml 的 AppBar IsOpen 属性

`<AppBar IsOpen="{Binding ShowAppBar, Mode=TwoWay}">`
  `<Grid>`
    `<Grid.ColumnDefinitions>`
      `<ColumnDefinition/>`
      `<ColumnDefinition/>`
    `</Grid.ColumnDefinitions>`
    `<StackPanel Orientation="Horizontal"/>`
    `<StackPanel Grid.Column="1" HorizontalAlignment="Right" Orientation="Horizontal">`
    `<Button x:Name="EditButton"`
          `Style="{StaticResource EditAppBarButtonStyle}"`
           `Command="{Binding EditCommand, Mode=OneWay}"`
           `/>`
      `<Button x:Name="AddButton"`
          `Style="{StaticResource AddAppBarButtonStyle}"`
           `Command="{Binding AddCommand, Mode=OneWay}"`
           `/>`
    `</StackPanel>`
  `</Grid>`
`</AppBar>`

`MainViewModel` 还实现了两个 `RelayCommands`，用户可以通过它们添加新账单或编辑所选账单，如清单 6-13 所示。`AddCommand` 将调用传递给 `ExecuteAddCommand` 方法，该方法又导航到 `Bill.xaml` 页面。`EditCommand` 也用于导航到 `Bill.xaml`，但它还使用 MVVM Light 的 `Messaging` 事件聚合器发送所选的 `Bill` 对象。

清单 6-13. MainViewModel 类

`public class MainViewModel : ViewModelBase`
`{`
  `private readonly IDataService _dataService;`
  `private readonly INavigationService _navigationService;`
  `public MainViewModel(IDataService dataService, INavigationService navigationService)`
  `{`
    `_dataService = dataService;`
    `_navigationService = navigationService;`
  `}`
  `public ObservableCollection<Billtem> Bills`
  `{`
    `get`
    `{`
       `return _dataService.GetBills(DateTime.Now);`
    `}`
  `}`
  `private Billtem _selectedBill = null;`
  `public Billtem SelectedBill`
  `{`
    `get`
    `{`
      `return _selectedBill;`
    `}`
    `set`
    `{`
      `_selectedBill = value;`
      `ShowAppBar = true;`
      `RaisePropertyChanged("SelectedBill");`
    `}`
  `}`
  `private bool _showAppBar;`
  `public bool ShowAppBar`
  `{`
    `get`
    `{`
      `return _showAppBar;`
    `}`
    `set`
    `{`
      `_showAppBar = value;`
      `RaisePropertyChanged("ShowAppBar");`
    `}`
  `}`
  `private RelayCommand _addCommand;`
  `public RelayCommand AddCommand`
  `{`
    `get`
    `{`
      `return _addCommand`
        `?? (_addCommand = new RelayCommand(ExecuteAddCommand));`
    `}`
  `}`
  `private RelayCommand _editCommand;`
  `public RelayCommand EditCommand`
  `{`
    `get`
    `{`
      `return _editCommand`
        `?? (_editCommand = new RelayCommand(ExecuteEditCommand));`
    `}`
  `}`
  `private void ExecuteAddCommand()`
  `{`
     `_navigationService.Navigate(typeof(BillView));`
  `}`
  `private void ExecuteEditCommand()`
  `{`
    `_navigationService.Navigate(typeof(BillView));`
    `Messenger.Default.Send<Billtem>(SelectedBill);`
  `}`
`}`

#### BillViewModel

`BillViewModel`（参见清单 6-14）是 `Bill.xaml` 的 ViewModel。`BillViewModel` 具有绑定到 `Bill.xaml` 中控件的属性，这些属性随后用于添加或编辑账单。

清单 6-14. BillViewModel 类中的属性

`public class BillViewModel : ViewModelBase`
`{`
  `public int BillID { get; set; }`
  `private string _title = string.Empty;`
  `public string Title`
  `{`
    `get`
    `{`
      `return _title;`
    `}`
    `set`
    `{`
      `if (_title == value)`
      `{`
        `return;`
      `}`
      `_title = value;`
      `RaisePropertyChanged("Title");`
    `}`
  `}`
  `private string _name = string.Empty;`
  `public string Name`
  `{`
    `get`
    `{`
      `return _name;`
    `}`
    `set`
    `{`
      `if (_name == value)`
      `{`
        `return;`
      `}`
      `_name = value;`
      `RaisePropertyChanged("Name");`
    `}`
  `}`
  `private Category _selectedCategory = null;`
  `public Category SelectedCategory`
  `{`
    `get`
    `{`
      `return _selectedCategory;`
    `}`
    `set`
    `{`
      `_selectedCategory = value;`
      `RaisePropertyChanged("SelectedCategory");`
    `}`
  `}`
  `private DateTime _dueDate = System.DateTime.Today;`
  `public DateTime DueDate`
  `{`
    `get`
    `{`
      `return _dueDate;`
    `}`
    `set`
    `{`
      `if (_dueDate == value)`
      `{ return; }`
      `_dueDate = value;`
      `RaisePropertyChanged("DueDate");`
    `}`
  `}`
  `private Decimal _amount = 0;`
  `public Decimal Amount`
  `{`
    `get`
    `{`
      `return _amount;`
    `}`
    `set`
    `{`
      `if (_amount == value)`
      `{ return; }`
      `_amount = value;`
      `RaisePropertyChanged("Amount");`
    `}`
  `}`
  `private bool _isrecurring = true;`
  `public bool Isrecurring`
  `{`
    `get`
    `{`
      `return _isrecurring;`
    `}`
    `set`
    `{`
      `_isrecurring = value;`
      `RaisePropertyChanged("Isrecurring");`
    `}`
  `}`
  `public IList<Category> Categories`
  `{`
    `get`
    `{`
      `return _dataService.GetCategories();`
    `}`
  `}`
`}`

在 `BillViewModel` 构造函数中，我们注册了 MVVM Light 的 `Messenger` 事件聚合器，以便可以在此处接收从 `MainViewModel` 的 `EditCommand`（参见清单 6-15）发送的 `Bill` 对象。

清单 6-15. BillViewModel 的私有字段和构造函数

      `private readonly IDataService _dataService;`
`private readonly INavigationService _navigationService;`
`public BillViewModel(IDataService dataService, INavigationService navigationService)`
`{`
  `_dataService = dataService;`
  `_navigationService = navigationService;`
  `Title = "账单提醒";`
  `Messenger.Default.Register<Billtem>(this, message =>`
  `{`
    `Bill bill = _dataService.GetBillByID(message.BillID);`
    `BillID = bill.BillID;`
    `Name = bill.Name;`
    `Amount = bill.Amount;`
    `DueDate = bill.DueDate;`
    `Isrecurring = bill.IsRecurring;`
    `SelectedCategory = _dataService.GetCategoryByID(bill.CategoryID);`
  `});`
`}`

此外，我们还有两个 `RelayCommands`，如清单 6-16 所示。一个是 `SaveCommand`，用于根据操作调用 `DataService` 类中的 `AddBill` 或 `UpdateBill` 来保存账单。`BackCommand` 用于导航回 `MainPage.xaml`。

清单 6-16. BillViewModel 的 RelayCommands

`private RelayCommand _saveCommand;`
`public RelayCommand SaveCommand`
`{`
  `get`
  `{`
    `return _saveCommand`
      `?? (_saveCommand = new RelayCommand(ExecuteSaveCommand));`
  `}`
`}`
`private void ExecuteSaveCommand()`
`{`
  `if (BillID > 0)`
  `{`
    `_dataService.UpdateBill(new Bill()`
    `{`
      `BillID = BillID,`
      `Name = _name,`
      `Amount = _amount,`
      `IsRecurring = _isrecurring,`
      `CategoryID = _selectedCategory.CategoryID,`
      `DueDate = _dueDate`
    `});`
  `}`
  `else`
  `{`
    `_dataService.AddBill(new Bill()`
    `{`
      `Name = _name,`
      `Amount = _amount,`
      `IsRecurring = _isrecurring,`
      `CategoryID = _selectedCategory.CategoryID,`
      `DueDate = _dueDate`
    `});`
  `}`
  `_navigationService.Navigate(typeof(MainPage));`
`}`
`private RelayCommand _backCommand;`
`public RelayCommand BackCommand`
`{`
  `get`
  `{`
    `return _backCommand`
      `?? (_backCommand = new RelayCommand(ExecuteBackCommand));`
  `}`
`}`
`private void ExecuteBackCommand()`
`{`
  `_navigationService.GoBack();`
`}`

### 视图

`MainPage.xaml` 是账单提醒 Windows 8 应用的起始页面。其代码如清单 6-17 所示。此视图包含一个 GridView 控件和两个用于导航到 `Bill.xaml` 页面的应用栏按钮。GridView 控件绑定到 `MainViewControl` 中的 `Bill` 属性，并显示最近的账单。我们使用数据模板来自定义在 GridView 中展示账单信息的方式。显示的账单信息有两种模式，具体取决于 `Bill` 对象的 `IsPaid` 属性的状态。如果 `IsPaid` 属性为 false，则显示一个用于输入账单金额的文本框和一个用于将账单标记为已支付的按钮。此按钮命令绑定到 `MainViewModel` 中的 `PaidCommand`。但是，如果账单已支付，则使用 `ValueConverter BoolToValueConverter` 将此控件的 `Visibility` 属性设置为 `Collapsed`。

清单 6-17. MainPage.Xaml

`<Page x:Class="BillReminder.MainPage"`
      `mc:Ignorable="d ignore"`
      `d:DesignHeight="768"`
      `d:DesignWidth="1366"`
````````````````` `DataContext="{Binding Main, Source={StaticResource Locator}}">`
   `<Page.Resources>`
       `<ResourceDictionary>`
       `<!--转换器声明-->`
             `<converters:DateTimeToStringConverter`
   `x:Key="DateTimeToStringConverter"/>`
             `<converters:DecimalToStringConverter`
   `x:Key="DecimalToStringConverter"/>`
             `<converters:VisibilityConverter`
   `x:Key="VisibilityConverter"`
   `TrueValue="Collapsed"`
   `FalseValue="Visible"/>`
             `<converters:VisibilityConverter`
   `x:Key="InverseVisibilityConverter"`
   `TrueValue="Visible" FalseValue="Collapsed"/>`
       `<!--用于显示账单信息的数据模板-->`
           `<DataTemplate x:Key="BillDataTemplate">`
               `<Grid`
    `Background="{StaticResource ListViewItemPlaceholderBackgroundThemeBrush}">`
                   `<Grid.ColumnDefinitions>`
                       `<ColumnDefinition Width="195*"/>`
                       `<ColumnDefinition Width="97*"/>`
                   `</Grid.ColumnDefinitions>`
                   `<Grid.RowDefinitions>`
                       `<RowDefinition Height="34*"/>`
                       `<RowDefinition Height="42*"/>`
                       `<RowDefinition Height="51*"/>`
                   `</Grid.RowDefinitions>`
                   `<TextBlock`
   `Text="{Binding Name}"`
   `Grid.ColumnSpan="2"/>`
                   `<StackPanel Grid.Row="1" Grid.ColumnSpan="2">`
                       `<TextBlock`
   `Text="{Binding DueDate, Mode= TwoWay, Converter={StaticResource DateTimeToStringConverter}}"/>`
                       `<TextBox`
   `Visibility="{Binding IsPaid,Converter={StaticResource VisibilityConverter}}"`
   `Text="{Binding Amount, Mode=TwoWay, Converter={StaticResource DecimalToStringConverter}}" />`
                       `<TextBlock`
   `Visibility="{Binding IsPaid,Converter={StaticResource InverseVisibilityConverter}}"`
   `Text="{Binding PaidAmount, Mode=TwoWay, Converter={StaticResource DecimalToStringConverter}}"/>`
                   `</StackPanel>`
                   `<StackPanel Grid.Row="2" Grid.Column="1">`
                       `<TextBlock`
   `Visibility="{Binding IsPaid,Converter={StaticResource InverseVisibilityConverter}}"`
   `Text="已支付" />`
                       `<Button`
   `Content="支付"`
   `Visibility="{Binding IsPaid,Converter={StaticResource VisibilityConverter}}"`
   `Command="{Binding PayCommand, Mode=OneWay}"/>`
                   `</StackPanel>`
               `</Grid>`
           `</DataTemplate>`
           `<ResourceDictionary.MergedDictionaries>`
               `<ResourceDictionary Source="../Skins/MainSkin.xaml" />`
           `</ResourceDictionary.MergedDictionaries>`
       `</ResourceDictionary>`
   `</Page.Resources>`
`<Page.BottomAppBar>`
       `<AppBar`
    `IsOpen="{Binding ShowAppBar, Mode=TwoWay}">`
`<Grid>`
            `<Grid.ColumnDefinitions>`
             `<ColumnDefinition/>`
    `<ColumnDefinition/>`
   `</Grid.ColumnDefinitions>`
    `<StackPanel Grid.Column="1">`
     `<!--编辑应用栏按钮-->`
     `<Button x:Name="EditButton"`
                             `Style="{StaticResource EditAppBarButtonStyle}"`
                             `Command="{Binding EditCommand, Mode=OneWay}" />`
      `<!--添加应用栏按钮-->`
     `<Button x:Name="AddButton"`
                              `Style="{StaticResource AddAppBarButtonStyle}"`
                              `Command="{Binding AddCommand, Mode=OneWay}"/>`
     `</StackPanel>`
    `</Grid>`
`</AppBar>`
`</Page.BottomAppBar>`
   `<Grid`
       `Background="{StaticResource ApplicationPageBackgroundThemeBrush}">`
       `<Grid.RowDefinitions>`
           `<RowDefinition Height="140"/>`
           `<RowDefinition Height="*"/>`
       `</Grid.RowDefinitions>`
       `<Grid>`
           `<Grid.ColumnDefinitions>`
               `<ColumnDefinition Width="Auto"/>`
               `<ColumnDefinition Width="*"/>`
           `</Grid.ColumnDefinitions>`
           `<TextBlock x:Name="PageTitle"`
                      `Text="账单提醒"`
                      `Grid.Column="1"`
                      `Style="{StaticResource PageHeaderTextStyle}"/>`
       `</Grid>`
      `<!--用于显示最近账单的 GridView-->`
       `<GridView x:Name="BillGridView"`
                 `Grid.Row="1"`
                 `Margin="110,50,0,0"`
                 `Foreground="White"`
                 `SelectionMode="Single"`
                 `IsSwipeEnabled="True"`
                 `IsItemClickEnabled="True"`
   `ItemsSource="{Binding Bills}"`
   `Header="最近账单"`
   `FontSize="32"`
   `ItemTemplate="{StaticResource BillDataTemplate}"`
                 `SelectedItem ="{Binding SelectedBill, Mode=TwoWay}" >`
           `<GridView.ItemsPanel>`
              `<ItemsPanelTemplate>`
                   `<WrapGrid`
   `Orientation="Horizontal" />`
               `</ItemsPanelTemplate>`
           `</GridView.ItemsPanel>`
       `</GridView>`
  `</Grid>`
`</Page>`

注意 我们有意省略了本章中与控件样式和定位相关的大部分 XAML 代码，以简化说明并提高可读性。您可以从 APress 网站下载的源代码包含完整的实现。

`BillView.xaml` 用于创建和编辑账单。此页面（如图 6-12 所示）包含 TextBox、ComboBox 和 CheckBox 等控件，这些控件绑定到 BillViewModel 的属性。

![A978-1-4302-4993-1_6_Fig12_HTML.jpg](img/A978-1-4302-4993-1_6_Fig12_HTML.jpg)

图 6-12. BillView.xaml 显示账单详情

此外，页面上还有两个按钮。“保存”按钮用于将 `Bill` 对象保存到数据库，此按钮的命令属性绑定到 BillViewModel 的 `SaveCommand`。“返回”按钮用于导航回 `MainPage.xaml`。此页面有一个 ComboBox，允许用户选择账单类别。此 ComboBox 绑定到 ViewModel 的 `Categories` 属性，`SelectedItem` 双向绑定到 `SelectedCategory` 属性（参见清单 6-18）。

清单 6-18. Bill.xaml

`<Page x:Class="BillReminder.Views.BillView"`
    `x:Name="pageRoot"`
```````````````` `mc:Ignorable="d ignore"`
      `d:DesignHeight="768"`
      `d:DesignWidth="1366"`
      `DataContext="{Binding Bill, Source={StaticResource Locator}}">`
   `<Page.Resources>`
        `<ResourceDictionary>`
            `<converters:DateTimeToStringConverter`
  `x:Key="DateTimeToStringConverter"/>`
            `<converters:DecimalToStringConverter`
  `x:Key="DecimalToStringConverter"/>`
        `</ResourceDictionary>`
    `</Page.Resources>`
`<Page.BottomAppBar>`
`<AppBar IsOpen="True">`
`<Grid>`
  `<Grid.ColumnDefinitions>`
    `<ColumnDefinition/>`
    `<ColumnDefinition/>`
  `</Grid.ColumnDefinitions>`
  `<StackPanel Orientation="Horizontal"/>`
  `<StackPanel Grid.Column="1">`
  `<!--账单编辑按钮-->`
  `<Button x:Name="EditButton"`
                       `Style="{StaticResource SaveAppBarButtonStyle}"`
                       `Command="{Binding SaveCommand, Mode=OneWay}" />`
        `</StackPanel>`
`</Grid>`
`</AppBar>`
`</Page.BottomAppBar>`
    `<Grid Background="{StaticResource ApplicationPageBackgroundThemeBrush}">`
        `<Grid.RowDefinitions>`
            `<RowDefinition Height="140"/>`
            `<RowDefinition Height="*"/>`
        `</Grid.RowDefinitions>`
        `<Grid>`
            `<Grid.ColumnDefinitions>`
                `<ColumnDefinition Width="Auto"/>`
                `<ColumnDefinition Width="*"/>`
            `</Grid.ColumnDefinitions>`
            `<Button`
  `x:Name="backButton"`
  `Command="{Binding BackCommand, Mode=OneWay}"`
  `Style="{StaticResource BackButtonStyle}"/>`
            `<TextBlock x:Name="pageTitle"`
  `Text="账单提醒"`
  `Style="{StaticResource PageHeaderTextStyle}"`
  `Grid.Column="1"/>`
        `</Grid>`
    `<!--用于输入账单详细信息的控件-->`
        `<StackPanel Grid.Row="1">`
          `<StackPanel>`
            `<TextBlock`
    `Text="{Binding Title}"/>`
          `</StackPanel>`
          `<StackPanel Orientation="Horizontal">`
            `<TextBlock`
      `Text="账单名称"/>`
            `<TextBox`
      `Text="{Binding Name, Mode=TwoWay}"/>`
          `</StackPanel>`
          `<StackPanel Orientation="Horizontal">">`
            `<TextBlock Text="类别"/>`
            `<ComboBox`
      `ItemsSource="{Binding Categories}"`
      `DisplayMemberPath="Name"`
      `SelectedItem="{Binding SelectedCategory, Mode=TwoWay}"/>`
          `</StackPanel>`
          `<StackPanel Orientation="Horizontal">`
            `<TextBlock`
      `Text="到期日期"/>`
                  `<TextBox`
                        `Text="{Binding DueDate, Converter={StaticResource DateTimeToStringConverter}, Mode=TwoWay}"/>`
          `</StackPanel>`
          `<StackPanel Orientation="Horizontal">`
            `<TextBlock`
      `Text="金额"/>`
                  `<TextBox`
                        `Text="{Binding Amount, Converter={StaticResource DecimalToStringConverter}, Mode=TwoWay}"/>`
          `</StackPanel>`
          `<StackPanel Orientation="Horizontal">`
            `<TextBlock`
      `Text="周期性？"/>`
            `<CheckBox`
      `IsChecked="{Binding IsRecurring, Mode=TwoWay}"/>`
          `</StackPanel>`
        `</StackPanel>`
   `</Grid>`
`</Page>`

现在所有代码都已就位，当我们运行账单提醒应用时，用户将能够创建账单，并将最近的账单标记为已支付，如图 6-9 所示。

## 改进思路

账单提醒应用可以进一步开发和改进，使其成为一个功能完备的财务管理应用程序。以下是可以添加的一些功能。

*   扩展应用，增加对收入和支出登记的支持，使其成为一个完整的个人理财应用。
*   通过支持不同的语言、货币和格式来本地化应用。
*   包含带有动态图表和报表的支出分析工具。
*   支持动态磁贴和账单提醒通知。

## 结论

本章向您介绍了 SQLite、SQLite 包装器 sqlite-net 和 MVVM Light，并讨论了如何使用此框架构建一个真实的 Windows 8 应用。具体来说，讨论了如何将 SQLite 集成到 Windows 8 应用中，并将其用作本地数据库来存储数据，以及如何构建基于 MVVM 模式的应用。

通过本章，我们结束了本书的第二部分，该部分解释了各种 Windows 8 应用本地存储选项。在下一部分中，我们将介绍各种远程数据访问选项，包括 Windows Azure 移动服务。

