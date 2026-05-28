# 5. 本地数据访问 I：JET API 和应用程序数据

摘要

在上一章中，我们学习了如何使用`IndexedDB`作为本地存储选项之一。在本章中，我们将继续学习另外几个本地存储选项，即通过使用 XAML/C# 创建一个 Windows 8 密码管理器应用，来学习`JET API`和应用程序存储。

## 什么是 ESENT/Jet API？

`ESENT/JET API`是微软提供的一种索引顺序访问方法（ISAM）数据存储技术。自 Windows 2000 以来，`ESENT`运行时一直是 Windows 的一部分，并已用于 Microsoft Exchange、Active Directory、Windows Update 和桌面搜索等产品中。此应用程序使用索引或顺序游标导航从表中存储和检索数据。

## 为何使用 ESENT/Jet API

对于需要可靠、高性能、低开销地存储结构化或半结构化数据的应用程序，我们可以使用`ESENT`。`ESENT`引擎可以满足各种数据需求，从简单到无法在内存中存储的大型哈希表，到更复杂的、具有表、列和索引的应用程序。

`ESENT`融合了 ISAM 数据存储技术的所有优点，例如：

*   ACID 事务

*   快照隔离

*   并发访问存储

*   游标导航

*   高级索引：多值列、稀疏列和元组索引

*   固定列、可变列和标记列

*   数据完整性和一致性

*   列大小范围从 1 位到 2 GB

## 构建密码管理器应用

密码管理器应用有助于将银行信息、财务信息、健康信息、网站登录信息、在线订阅、信用卡、保险以及其他所有需要保密的内容存储在一个位置，方便随时访问。

### 搭建开发环境

首先，我们创建一个新的 Windows 应用商店空白应用（XAML）项目，并将其命名为`PasswordManager`。该应用将包含两个 XAML 页面。`MainPage.xaml`是起始页，用于列出数据库中所有已存储的密码信息。`PasswordDetail.xaml`则用于添加、删除或更新密码。

### 创建数据库

我们将创建一个名为`_PasswordDB`的数据库，其中包含两个表：`Categories`和`Passwords`。我们将在项目的 Models 文件夹中添加两个 POCO 类：`Category`（见代码清单 5-1）和`Password`，它们将代表这两个表，并且这两个类的结构将模拟表的列结构。

`Category`是一个查找表，用于将密码归类为银行、保险、网站、订阅等类别。

**代码清单 5-1. 表示`Category`表的`Category` POCO 类**

```csharp
public class Category
{
    public int CategoryId { get; set; }
    public string CategoryName { get; set; }
}
```

`Password`表用于存储密码信息（见代码清单 5-2）。

**代码清单 5-2. 存储密码详细信息的`Password`类**

```csharp
public class Password
{
    public Guid PasswordId { get; set; }
    public string Title { get; set; }
    public string UserName { get; set; }
    public string Passcode { get; set; }
    public string WebSite { get; set; }
    public string Key { get; set; }
    public int CategoryId { get; set; }
    public string Note { get; set; }
}
```

为了增加趣味性，我们将同时使用`ESENT`数据库和应用程序数据存储作为该应用的存储选项。应用程序数据存储是 Windows 8 应用可以使用`Windows.Storage`命名空间下的类将数据存储到本地、临时和漫游文件夹中的位置。我们将在本章后面进一步了解 Windows 8 应用程序数据存储。

为了在单个应用中使用两种不同的存储选项，我们创建了一个接口`IDataRespository`（见代码清单 5-1），以及两个独立的类`JetDataRepository`和`ApplicationDataRepository`，它们显式实现了`IDataRespository`接口的方法。`IDataRespository`接口包含多种方法，允许我们创建、实例化数据库，以及执行数据的添加、获取和删除操作，如代码清单 5-3 所示。

**代码清单 5-3. 定义用于创建、修改、读取、获取和删除数据的接口**

```csharp
public interface IDataRepository
{
    void CreateInstance();
    void AddCategory(Category cat);
    void DeletePassword(Guid id);
    void SavePassword(Password pwd, bool isnew);
    List<Category> GetCategories();
    List<Password> GetAllPasswords();
}
```

为了在`ESENT`和应用程序数据中创建、添加、修改和删除数据，我们需要在项目的引用中添加以下 DLL 的引用。

*   `ManagedEsent`

*   `WinRT Filebased Database`

`ESENT`数据库引擎是 Windows 的原生组件，因此要在托管环境中使用它，我们需要创建一个托管的`ESENT`互操作层。我们无需自行编写，而是使用一个现有的库：`ManagedEsent`。`ManagedEsent`提供了对`ESENT`（Windows 原生的可嵌入数据库引擎）的托管访问。`ManagedEsent`使用属于 Microsoft Windows 一部分的`esent.dll`，因此无需下载和安装额外的非托管二进制文件。

同样，我们无需从头构建一个将对象序列化并存储到应用程序存储中的数据库，而是使用一个现有的名为`WinRT File Based Database`的库，该库可在 NuGet 中找到，我们只需在项目中引用它即可。`WinRT File Based Database`包含一个简单而有效的 API，允许基于类创建表。每个数据库可以包含任意数量的表。所有操作都是异步的，以支持 Windows 8 风格的文件系统操作。它还支持表的水平分区，以实现更小的文件和更快的操作。

这两个 DLL 的引用通过 NuGet 包添加，如图 5-1 所示。

![A978-1-4302-4993-1_5_Fig1_HTML.jpg](img/A978-1-4302-4993-1_5_Fig1_HTML.jpg)

**图 5-1.** 使用 NuGet 添加对`ManagedEsent`和`WinRT`数据库的引用

所有文件就位后，我们的密码管理器应用解决方案资源管理器将如图 5-2 所示。现在，我们将研究实现`IDataRepository`接口的`JetDataRepository`和`ApplicationDataRepository`类。

![A978-1-4302-4993-1_5_Fig2_HTML.jpg](img/A978-1-4302-4993-1_5_Fig2_HTML.jpg)

**图 5-2.** 密码管理器 Windows 8 应用项目结构

### 创建 ESENT 数据仓库

`JetDataRepository`实现了`IDataRepository`，用于将数据存储到`ESENT`数据库中。`CreateInstance`方法用于创建`ESENT`数据库的实例（参见清单 5-4）。在此方法中，我们构建数据库文件路径，然后将该路径传递给`Instance`类，该类是`ManagedEsent` API 的一部分。`Instance`类封装了`JET_INSTANCE`以及`JetInit`和`JetTerm`。此类继承自`SafeHandle`，以确保`ESENT`实例始终被终止。

清单 5-4. 使用`CreateInstance`创建`ESENT`实例

```csharp
public void CreateInstance()
{
    _instancePath = Path.Combine(ApplicationData.Current.LocalFolder.Path, DatabaseName);
    _databasePath = Path.Combine(_instancePath, "_Password.edb");
```

`_instance = new Instance(_databasePath);`
`_instance.Parameters.CreatePathIfNotExist = true;`
`_instance.Parameters.TempDirectory = Path.Combine(_instancePath, "temp");`
`_instance.Parameters.SystemDirectory = Path.Combine(_instancePath, "system");`
`_instance.Parameters.LogFileDirectory = Path.Combine(_instancePath, "logs");`
`_instance.Parameters.Recovery = true;`
`_instance.Parameters.CircularLog = true;`
`_instance.Init();`
`CreateDatabase();`
`}`

注意
单个 ESENT 实例最多可以包含六个数据库，并为所有附加的数据库提供共享事务日志。

接下来，我们添加另一个方法 `CreateDatabase`，它在 `CreateInstance` 方法内部被调用，如清单 5-5 所示。

## 清单 5-5. 创建 ESENT 数据库和表

```csharp
private async void CreateDatabase()
{
    if (await IsFileExist(_databasePath))
        return;

    using (var session = new Session(_instance))
    {
        JET_DBID database;
        Api.JetCreateDatabase(session
            , _databasePath
            , null
            , out database
            , CreateDatabaseGrbit.None);

        // 创建数据库架构
        using (var transaction = new Transaction(session))
        {
            // 分类表的架构
            JET_TABLEID categoryTableId;
            Api.JetCreateTable(session
                , database
                , "Categories" //表名
                , 1
                , 100
                , out categoryTableId);

            JET_COLUMNID categoryColumnid;
            //CategoryId 列
            Api.JetAddColumn(session
                , categoryTableId
                , "CategoryId" //列名
                , new JET_COLUMNDEF
                {
                    cbMax = 16,
                    coltyp = JET_coltyp.IEEESingle,
                    grbit = ColumndefGrbit.ColumnFixed | ColumndefGrbit.ColumnNotNULL
                }
                , null
                , 0
                , out categoryColumnid);

            //CategoryName 列
            Api.JetAddColumn(session
                , categoryTableId
                , "CategoryName" //列名
                , new JET_COLUMNDEF
                {
                    coltyp = JET_coltyp.LongText,
                    cp = JET_CP.Unicode,
                    grbit = ColumndefGrbit.None
                }, null, 0, out categoryColumnid);

            //创建索引
            var categoryindexDef = "+CategoryId\0\0";
            Api.JetCreateIndex(session
                , categoryTableId
                , "CategoryId_index" //索引名
                , CreateIndexGrbit.IndexPrimary
                , categoryindexDef
                , categoryindexDef.Length
                , 100);

            //密码表的架构
            JET_TABLEID passwordTableid;
            Api.JetCreateTable(session
                , database
                , "Passwords" //表名
                , 1
                , 100
                , out passwordTableid);

            //为密码表创建列
            JET_COLUMNID passwordColumnid;
            Api.JetAddColumn(session
                , passwordTableid
                , "PasswordId" //列名
                , new JET_COLUMNDEF
                {
                    cbMax = 16,
                    coltyp = JET_coltyp.Binary,
                    grbit = ColumndefGrbit.ColumnFixed | ColumndefGrbit.ColumnNotNULL
                }
                , null
                , 0
                , out passwordColumnid);

            Api.JetAddColumn(session
                , passwordTableid
                , "Title" //列名
                , new JET_COLUMNDEF
                {
                    coltyp = JET_coltyp.LongText,
                    cp = JET_CP.Unicode,
                    grbit = ColumndefGrbit.None
                }
                , null
                , 0
                , out passwordColumnid);

            Api.JetAddColumn(session
                , passwordTableid
                , "UserName" //列名
                , new JET_COLUMNDEF
                {
                    coltyp = JET_coltyp.LongText,
                    cp = JET_CP.Unicode,
                    grbit = ColumndefGrbit.None
                }
                , null
                , 0
                , out passwordColumnid);

            Api.JetAddColumn(session
                , passwordTableid
                , "Passcode" //列名
                , new JET_COLUMNDEF
                {
                    coltyp = JET_coltyp.LongText,
                    cp = JET_CP.Unicode,
                    grbit = ColumndefGrbit.None
                }
                , null
                , 0
                , out passwordColumnid);

            Api.JetAddColumn(session
```

## 添加数据库列

首先，我们来为 `Passwords` 表创建所需的列。以下是添加 `WebSite`、`Key`、`CategoryId` 和 `Note` 列的代码：

```csharp
Api.JetAddColumn(session
, passwordTableid
, "WebSite" //列名
, new JET_COLUMNDEF
{
    coltyp = JET_coltyp.LongText,
    cp = JET_CP.Unicode,
    grbit = ColumndefGrbit.None
}
, null
, 0
, out passwordColumnid);

Api.JetAddColumn(session
, passwordTableid
, "Key" //列名
, new JET_COLUMNDEF
{
    coltyp = JET_coltyp.LongText,
    cp = JET_CP.Unicode,
    grbit = ColumndefGrbit.None
}
, null
, 0
, out passwordColumnid);

Api.JetAddColumn(session
, passwordTableid
, "CategoryId" //列名
, new JET_COLUMNDEF
{
    coltyp = JET_coltyp.IEEESingle,
    cp = JET_CP.Unicode,
    grbit = ColumndefGrbit.None
}
, null
, 0
, out passwordColumnid);

Api.JetAddColumn(session
, passwordTableid
, "Note" //列名
, new JET_COLUMNDEF
{
    coltyp = JET_coltyp.LongText,
    cp = JET_CP.Unicode,
    grbit = ColumndefGrbit.None
}
, null
, 0
, out passwordColumnid);
```

## 创建索引

接下来，为 `Passwords` 表创建主键索引：

```csharp
//为 Passwords 表创建索引
var indexDef = "+PasswordId\0\0";
Api.JetCreateIndex(session
, passwordTableid
, "PasswordId_index" //索引名
, CreateIndexGrbit.IndexPrimary
, indexDef
, indexDef.Length
, 100);
```

## 提交事务并关闭数据库

创建列和索引后，提交事务并关闭数据库：

```csharp
transaction.Commit(CommitTransactionGrbit.None);
}

Api.JetCloseDatabase(session, database, CloseDatabaseGrbit.None);
Api.JetDetachDatabase(session, _databasePath);
}
```

## 创建和填充默认数据

创建数据库和表之后，我们可以用默认分类和一些测试密码数据填充这些表，之后在 `CreateDatabase` 中调用 `CreateDefaultData` 方法，如清单 5-6 所示。

**清单 5-6. 向分类表和密码表插入默认值**

```csharp
private void CreateDefaultData()
{
    //添加分类
    AddCategory(new Category {
        CategoryId = 1
    , CategoryName = "Bank"
    });

    AddCategory(new Category {
        CategoryId = 2
    , CategoryName = "Web Site"
    });

    //添加密码
    SavePassword(new Password {
        PasswordId = Guid.NewGuid()
    , Title = "Capital One"
    , UserName = "vinodh-kumar"
    , WebSite = "www.capitalone.com"
    , Passcode = "book8data"
    , CategoryId = 1
    }
    , true);

    SavePassword(new Password {
        PasswordId = Guid.NewGuid()
    , Title = "Bank of America"
    , UserName = "vinodh-kumar"
    , Passcode = "boa8data"
    , CategoryId = 1
    , Key = "3121"
    , WebSite = "www.bankofamerica.com"
    }
    , true);
}
```

`CreateDefaultData` 调用 `AddCategory` 和 `SavePassword` 方法向分类表和密码表添加新行。要与 ESENT 数据进行交互，我们需要执行以下活动（参见清单 5-7）：

*   使用 `Instance` 对象创建一个新会话。
*   将数据库附加到会话并打开它。
*   为此会话启动一个新事务。
*   在事务中，选择我们要操作的活跃表。
*   可以执行数据操作，例如更新或删除表中的行。

**清单 5-7. 向分类表添加数据**

```csharp
public void AddCategory(Category ev)
{
    using (var session = new Session(_instance))
    {
        JET_DBID dbid;
        Api.JetAttachDatabase(session
        , _databasePath
        , AttachDatabaseGrbit.None);
        //打开数据库
        Api.JetOpenDatabase(session
        , _databasePath
        , String.Empty
        , out dbid
        , OpenDatabaseGrbit.None);
        //在一个事务内
        using (var transaction = new Transaction(session))
        {
            //打开表
            using (var table = new Table(session
            , dbid
            , "Categories"
            , OpenTableGrbit.None))
            {
                //插入行
                using (var updater = new Update(session, table, JET_prep.Insert))
                {
                    var columnId = Api.GetTableColumnid(session
                    , table
                    , "CategoryId"); //指向 CategoryId 列
                    Api.SetColumn(session
                    , table
                    , columnId
                    , ev.CategoryId);

                    var columnDesc = Api.GetTableColumnid(session
                    , table
                    , "CategoryName"); //指向 CategoryName 列
                    Api.SetColumn(session
                    , table
                    , columnDesc
                    , ev.CategoryName
                    , Encoding.Unicode);

                    updater.Save();
                }
            }
            transaction.Commit(CommitTransactionGrbit.LazyFlush);
        }
    }
}
```

如前所述，每当我们与 ESENT 数据交互时，都必须创建一个会话，附加并打开数据库，然后启动一个事务。接下来，我们将针对 `Passwords` 表的所有上述活动封装到 `ExecuteInTransaction` 方法中，并将使用此方法与 `Passwords` 表进行交互（CRUD），如清单 5-8 所示。

**清单 5-8. ExecuteInTransaction 封装了 ESENT 活动**

```csharp
private IList<Password> ExecuteInTransaction(Func<Session, Table, IList<Password>> dataFunc)
{
    IList<Password> results;
    using (var session = new Session(_instance))
    {
        JET_DBID dbid;
        Api.JetAttachDatabase(session, _databasePath, AttachDatabaseGrbit.None);
        Api.JetOpenDatabase(session, _databasePath, String.Empty, out dbid, OpenDatabaseGrbit.None);
        using (var transaction = new Transaction(session))
        {
            using (var table = new Table(session, dbid, "Passwords", OpenTableGrbit.None))
            {
                results = dataFunc(session, table);
            }
            transaction.Commit(CommitTransactionGrbit.None);
        }
    }
    return results;
}
```

## 添加密码

接下来，我们将添加一个方法 `SavePassword`，它使用 `ExecuteInTransaction`（参见清单 5-8）方法。此方法将 `Password` 对象作为参数之一，并将值设置到 `Passwords` 表中的相应列。当调用 ESENT 的 `Update` 对象中的 `Save` 方法时，如清单 5-9 所示，它将向 `Passwords` 表插入或更新一行。

**清单 5-9. 向密码表添加或更新密码**

```csharp
public void SavePassword(Password pwd, bool isnew)
{
    ExecuteInTransaction((session, table) =>
    {
        using (var updater = new Update(session, table, isnew ? JET_prep.Insert : JET_prep.Replace))
        {
            //根据 isnew 参数设置密码 ID
            if (isnew)
            {
                var columnId = Api.GetTableColumnid(session, table, "PasswordId");
                Api.SetColumn(session, table, columnId, pwd.PasswordId);
            }
            //Title
            var columnTitle = Api.GetTableColumnid(session, table, "Title");
            Api.SetColumn(session, table, columnTitle, pwd.Title, Encoding.Unicode);
            //UserName
            var columnUserName = Api.GetTableColumnid(session, table, "UserName");
            Api.SetColumn(session, table, columnUserName, pwd.UserName, Encoding.Unicode);
            //Passcode
            var columnPasscode = Api.GetTableColumnid(session, table, "Passcode");
            Api.SetColumn(session, table, columnPasscode, pwd.Passcode, Encoding.Unicode);
            //WebSite
            var columnWebSite = Api.GetTableColumnid(session, table, "WebSite");
            Api.SetColumn(session, table, columnWebSite, pwd.WebSite, Encoding.Unicode);
            //Key
            var columnKey = Api.GetTableColumnid(session, table, "Key");
            Api.SetColumn(session, table, columnKey, pwd.Key, Encoding.Unicode);
            //CategoryId
            var columnCategoryId = Api.GetTableColumnid(session, table, "CategoryId");
            Api.SetColumn(session, table, columnCategoryId, pwd.CategoryId);
            //Note
            var columnNote = Api.GetTableColumnid(session, table, "Note");
            Api.SetColumn(session, table, columnNote, pwd.Note, Encoding.Unicode);
            updater.Save();
        }
        return null;
    });
}
```

### 删除密码

与 `SavePassword`（见代码清单 5-9）方法类似，`DeletePassword` 也调用了 `ExecuteInTransaction` 方法（见代码清单 5-8）来设置 ESENT，以便从 `Passwords` 表中删除一行。在此方法中，我们以密码 ID 作为参数，使用 JET API 的 `MakeKey` 方法查找与密码 ID 匹配的键，然后使用 `JetDelete` 删除选定的记录，如代码清单 5-10 所示。

代码清单 5-10. 使用 `DeletePassword` 从 `Passwords` 表中删除行

```csharp
public void DeletePassword(Guid id)
{
    ExecuteInTransaction((session, table) =>
    {
        Api.JetSetCurrentIndex(session, table, null);
        Api.MakeKey(session, table, id, MakeKeyGrbit.NewKey);
        if (Api.TrySeek(session, table, SeekGrbit.SeekEQ))
        {
            Api.JetDelete(session, table);
        }
        return null;
    });
}
```

### 检索密码

与前两个方法类似，首先调用 `ExecuteInTransaction`，然后使用 JET API 的 `TryMoveFirst` 和 `TryMoveNext` 方法遍历 `Passwords` 表中的所有记录，并将当前正在构建的记录传递给 `GetPassword` 方法。`GetPassword` 使用 `JetRetrieveColumn` 获取所有列的值，并将其赋值给 `Password` 对象的相应属性。检索完成后，将 `Password` 对象添加到集合中（见代码清单 5-11）。

代码清单 5-11. 从 `Passwords` 表中检索密码

```csharp
public List<Password> GetAllPasswords()
{
    List<Password> results = null;
    ExecuteInTransaction((session, table) =>
    {
        results = new List<Password>();
        if (Api.TryMoveFirst(session, table))
        {
            do
            {
                //调用 GetPassword 方法，根据表行创建密码对象
                results.Add(GetPassword(session, table));
            }
            while (Api.TryMoveNext(session, table));
        }
        return results;
    });
    return results;
}

private Password GetPassword(Session session, Table table)
{
    var password = new Password();
    //检索 PasswordId 列
    var columnId = Api.GetTableColumnid(session, table, "PasswordId");
    //将其赋值给 PasswordId 属性
    password.PasswordId = Api.RetrieveColumnAsGuid(session, table, columnId) ?? Guid.Empty;
    //检索 Title
    var columnTitle = Api.GetTableColumnid(session, table, "Title");
    password.Title = Api.RetrieveColumnAsString(session, table, columnTitle, Encoding.Unicode);
    //检索 UserName
    var columnUsername = Api.GetTableColumnid(session, table, "UserName");
    password.UserName = Api.RetrieveColumnAsString(session, table, columnUsername, Encoding.Unicode);
    //检索 Passcode
    var columnPasscode = Api.GetTableColumnid(session, table, "Passcode");
    password.Passcode = Api.RetrieveColumnAsString(session, table, columnPasscode, Encoding.Unicode);
    //检索 WebSite
    var columnWebSite = Api.GetTableColumnid(session, table, "WebSite");
    password.WebSite = Api.RetrieveColumnAsString(session, table, columnWebSite, Encoding.Unicode);
    //检索 Key
    var columnKey = Api.GetTableColumnid(session, table, "Key");
    password.Key = Api.RetrieveColumnAsString(session, table, columnKey, Encoding.Unicode);
    //检索 Note
    var columnNote = Api.GetTableColumnid(session, table, "Note");
    password.Note = Api.RetrieveColumnAsString(session, table, columnNote, Encoding.Unicode);
    //检索 CategoryId
    var columnCategoryId = Api.GetTableColumnid(session, table, "CategoryId");
    password.CategoryId = Api.RetrieveColumnAsInt32(session, table, columnCategoryId) ?? -1;
    return password;
}
```

由于 `IDataRepository` 的所有方法都在 `JetDataRepository` 中实现了，我们将对 `ApplicationDataRepository` 进行同样的操作，它用于在应用程序存储中存储数据。在进一步讨论之前，有必要先简要介绍一下应用程序数据存储。

## 使用应用程序数据存储

Windows 8/RT 中安装的每个应用都会被分配空间用于存储应用程序数据。此应用程序存储可用于存储应用的设置、偏好、上下文、应用状态和文件。其他应用无法访问它，只能通过 WinRT 提供的 API 进行访问。

为了存储和检索应用程序数据，我们应该使用 `ApplicationData` 类，它是 `Windows.Store` 命名空间的一部分。这些数据可以通过三种不同的方式进行存储。

*   本地应用程序数据：将数据存储在本地。仅当你有充分理由不将设置漫游到云端时，才使用本地存储。
*   漫游应用程序数据：数据将在用户安装了该应用的所有设备上同步。如果我们使用漫游，而用户没有 Microsoft 帐户，那么数据将存储在本地。
*   临时应用程序数据：数据在应用程序会话期间临时存储，系统维护任务可以随时将其删除。

在对应用程序数据存储进行此非常简短的介绍之后，我们现在在 `ApplicationDataRepository` 类中实现 `IDataRepository` 方法。`ApplicationDataRepository` 类中的所有方法都很直接，我们将简要介绍每一个方法。

### 基于 WinRT 文件的数据库

基于 WinRT 文件的数据库是使用 WinRT 框架编写的一种基于文件系统的数据库。该 API 允许我们基于类来创建表。每个数据库由许多表组成，这些表被序列化并存储在应用程序数据存储中。

与 ESANT 数据库类似，我们在 `CreateInstance` 方法（如清单 5-12 所示）中要做的第一件事是，如果数据库和表尚不存在，则创建它们。如果已存在，则打开数据库，检索表对象并将其分配给 `ApplicationDataRepository` 类中的相应属性。

**清单 5-12. 创建应用程序存储数据库和表**

```
public async void CreateInstance()
{
    var exists = await Database.DoesDatabaseExistsAsync(DatabaseName,
        StorageLocation.Local);
    if (!exists)
    {
        _database = await Database.CreateDatabaseAsync(DatabaseName,
            StorageLocation.Local);
        _database.CreateTable<Category>();
        _database.CreateTable<Password>();
        var categoriesTable = await _database.Table<Category>();
        var passwordsTable = await _database.Table<Password>();
        Categories = categoriesTable;
        Passwords = passwordsTable;
        CreateDefaultData();
        SaveResult result = await _database.SaveAsync();
        if (result.Error == null)
        {
            Debug.WriteLine(result.Error == null ?
                "Database created with Defult data"
                : result.Error.Message);
        }
    }
    else
    {
        _database = await Database.OpenDatabaseAsync(DatabaseName,
            true,
            StorageLocation.Local);
        Categories = await _database.Table<Category>();
        Passwords = await _database.Table<Password>();
    }
}

public Table<Category> Categories
{ get; set; }

public Table<Password> Passwords
{ get; set; }
```

接下来，我们使用 `CreateDefaultData` 方法（如清单 5-13 所示）将默认值插入到 `Categories` 表中，并将测试数据插入到 `Passwords` 表中。该方法在 `CreateInstance` 方法内部被调用，其调用方式与我们之前在 `JetDataRepository` 中的方式非常相似。

**清单 5-13. 使用 `CreateDefaultData` 将默认值插入表中**

```
private void CreateDefaultData()
{
    //添加分类
    Categories.Add(new Category
    {
        CategoryId = 1,
        CategoryName = "Bank"
    });
    Categories.Add(new Category
    {
        CategoryId = 2,
        CategoryName = "Web Site"
    });
    //添加密码
    Passwords.Add(new Password
    {
        PasswordId = Guid.NewGuid(),
        Title = "Capital One",
        UserName = "vinodh-kumar",
        WebSite = "www.capitalone.com",
        Passcode = "book8data",
        CategoryId = 1
    });
    Passwords.Add(new Password
    {
        PasswordId = Guid.NewGuid(),
        Title = "Bank of America",
        UserName = "vinodh-kumar",
        Passcode = "boa8data",
        CategoryId = 1,
        Key = "3121",
        WebSite = "www.bankofamerica.com"
    });
}
```

`AddCategory` 方法接受一个 `Category` 对象作为参数，并将其添加到 `Categories` 集合中。然后，它异步调用基于 WinRT 文件的数据库实例的 `Save` 方法，如清单 5-14 所示。此 `Save` 方法序列化 `Categories` 对象并将其存储在应用程序数据存储中。

**清单 5-14. 使用 AddCategory 向 Category 表添加一行**

```
public async void AddCategory(Category category)
{
    Categories.Add(category);
    SaveResult result = await _database.SaveAsync();
    if (result.Error == null)
    {
        Debug.WriteLine(result.Error == null
            ? "Saved Category"
            : result.Error.Message);
    }
}
```

与 `AddCategory` 方法类似，`SavePassword` 方法接受 `Password` 对象作为参数，如果该对象是新的，则将其添加到 `Passwords` 集合中，然后调用数据库对象的 `Save` 方法，如清单 5-15 所示。

**清单 5-15. 使用 `SavePassword` 添加或更新 Password 表中的行**

```
public async void SavePassword(Password password, bool isnew=true)
{
    if (isnew)
    {
        Passwords.Add(password);
    }
    SaveResult result = await _database.SaveAsync();
    if (result.Error == null)
    {
        Debug.WriteLine(result.Error == null
            ? "Saved Password"
            : result.Error.Message);
    }
}
```

`DeletePassword` 方法从 `Passwords` 表中删除 `Password` 行，如清单 5-16 所示。此方法接受密码 ID 作为参数，并使用它来获取与该密码 ID 对应的 `Password` 对象。在调用数据库对象的 `Save` 方法以从 `Passwords` 表中永久删除该行之前，会先从 `Passwords` 集合中移除此 `Password` 对象。

**清单 5-16. 使用 DeletePassword 从 Passwords 表中删除一行**

```
public async void DeletePassword(Guid id)
{
    var password = Passwords.Where(p => p.PasswordId == id).FirstOrDefault();
    Passwords.Remove(password);
    SaveResult result = await _database.SaveAsync();
    if (result.Error == null)
    {
        Debug.WriteLine(result.Error == null
            ? "Delete Password"
            : result.Error.Message);
    }
}
```

`GetCategories` 和 `GetAllPasswords` 方法将列出 `Categories` 和 `Password` 数据，如清单 5-17 所示。

清单 5-17. GetCategories 和 GetAllPasswords 用于从表中检索数据

```csharp
public List<Category> GetCategories()
{
    if (Categories == null) return null;
    return Categories.ToList();
}

public List<Password> GetAllPasswords()
{
    if (Passwords == null) return null;
    return Passwords.ToList();
}
```

现在，所有 CRUD 方法都已就绪，我们将把数据库集成到我们的密码管理器应用程序中。我们要做的第一件事是在`App.xaml`的`Launch`事件中创建两个`Repository`类的实例，并调用`CreateInstance`方法。我们还将这些实例分配给`PasswordDB`属性，以便可以在整个应用程序中使用它。尽管我们将集成两种不同的存储方法，但密码管理器应用程序一次只能使用一个数据库。添加此数据库切换的理想位置是在应用程序设置页面中，但为简洁起见，我们在此处创建一个布尔属性，该属性可以在运行应用程序之前手动更改。请参见清单 5-19。

清单 5-19. OnLaunched 将创建 DataRepository 类的实例

```csharp
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    Frame rootFrame = Window.Current.Content as Frame;
    // 应用程序默认使用应用程序数据存储
    // 将 UseApplicationStorage 设置为 false 以使用 Jet 数据存储
    UseApplicationStorage = true;
    IDataRepository dr = null;
    if (UseApplicationStorage)
    {
        dr = new ApplicationDataRepository();
    }
    else
    {
        dr = new JetDataRepository();
    }
    dr.CreateInstance();
    App.PasswordDB = dr;
    // 为简洁起见，省略了其他代码
}

public static IDataRepository PasswordDB
{
    get;
    set;
}

public static bool UseApplicationStorage
{
    get;
    set;
}
```

### 设计应用启动页面

`MainPage.xaml` 是该应用的启动页面（见图 5-3）。此页面包含一个`GridView`控件，用于列出存储在`Passwords`表中的所有密码。`GridView`中每个项目的布局由`PasswordDataTemplate`驱动。该模板与我们在第 1 章中用于显示《纽约时报》畅销书排行榜的`BookDataTemplate`非常相似。`MainPage.xaml` 还包含三个应用栏按钮（见代码清单 5-20），每个按钮的功能如下所示。

![A978-1-4302-4993-1_5_Fig3_HTML.jpg](img/A978-1-4302-4993-1_5_Fig3_HTML.jpg)

图 5-3. 密码管理器应用显示已存储的密码

*   **刷新**：用于刷新网格中显示的项目。
*   **添加**：导航至`PasswordDetail.xaml`（见图 5-3）。
*   **编辑**：导航至`PasswordDetail.xaml`，并将`GridView`中选中的密码作为页面参数传递。

代码清单 5-20. MainPage.xaml 包含一个带有项目模板的 GridView，用于显示密码详情

```xml
<common:LayoutAwarePage
    x:Name="pageRoot"
    x:Class="PasswordManager.MainPage"
    DataContext="{Binding DefaultViewModel, RelativeSource={RelativeSource Self}}"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
```

## MainPage.xaml 与代码隐藏

`MainPage.xaml` 定义了密码管理应用的主界面。其核心部分是一个用于显示密码列表的 `GridView` 控件。以下是简化后的 XAML 结构示例，展示了关键的布局元素和数据模板。

```xml
<Page
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">
    <!--为提升可读性，精简了标记-->
    <Page.Resources>
        <!--DataTemplate-->
        <DataTemplate x:Key="PasswordDataTemplate">
            <Grid Width="250" Height="150">
                <StackPanel>
                    <!--用户名-->
                    <StackPanel Orientation="Horizontal">
                        <TextBlock Text="用户名:"/>
                        <TextBlock Text="{Binding UserName}"/>
                    </StackPanel>
                    <!--密码-->
                    <StackPanel Orientation="Horizontal">
                        <TextBlock Text="密码:"/>
                        <TextBlock Text="{Binding Passcode}"/>
                    </StackPanel>
                    <!--密钥-->
                    <StackPanel Orientation="Horizontal">
                        <TextBlock Text="密钥:"/>
                        <TextBlock Text="{Binding Key}"/>
                    </StackPanel>
                </StackPanel>
                <StackPanel VerticalAlignment="Bottom">
                    <!--标题-->
                    <TextBlock Text="{Binding Title}"/>
                    <!--网站-->
                    <TextBlock Text="{Binding WebSite}"/>
                </StackPanel>
            </Grid>
        </DataTemplate>
    </Page.Resources>
    <!--应用栏-->
    <common:LayoutAwarePage.BottomAppBar>
        <AppBar IsOpen="True">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition/>
                    <ColumnDefinition/>
                </Grid.ColumnDefinitions>
                <StackPanel Orientation="Horizontal"/>
                <StackPanel Grid.Column="1" Orientation="Horizontal">
                    <!-- 刷新按钮 -->
                    <Button Style="{StaticResource RefreshAppBarButtonStyle}" Click="Refresh_Click" />
                    <!--新建密码按钮-->
                    <Button Style="{StaticResource AddAppBarButtonStyle}" Click="Add_Click" />
                    <!--编辑密码按钮-->
                    <Button Style="{StaticResource EditAppBarButtonStyle}" Click="Edit_Click"/>
                </StackPanel>
            </Grid>
        </AppBar>
    </common:LayoutAwarePage.BottomAppBar>
    <!--页面布局-->
    <Grid Style="{StaticResource LayoutRootStyle}" Margin="0">
        <Grid.RowDefinitions>
            <RowDefinition Height="140"/>
            <RowDefinition Height="48"/>
            <RowDefinition Height="275*"/>
        </Grid.RowDefinitions>
        <!-- 用于显示密码详细信息的 GridView -->
        <GridView
            Grid.Row="2"
            Name="gvPasswords"
            ItemTemplate="{StaticResource PasswordDataTemplate}"
            Grid.RowSpan="2"/>
        <!-- 返回按钮和页面标题 -->
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>
            <Button
                x:Name="backButton"
                Click="GoBack"
                IsEnabled="{Binding Frame.CanGoBack, ElementName=pageRoot}"
                Style="{StaticResource BackButtonStyle}"/>
            <TextBlock
                x:Name="pageTitle"
                Text="{StaticResource AppName}"
                Grid.Column="1"
                IsHitTestVisible="false"
                Style="{StaticResource PageHeaderTextStyle}"/>
        </Grid>
        <TextBlock
            x:Name="pageSubTitle"
            Text="所有密码"
            IsHitTestVisible="false"
            Style="{StaticResource PageSubheaderTextStyle}"
            Margin="120,0,30,20"
            Grid.Row="1"/>
    </Grid>
</common:LayoutAwarePage>
```

### 代码隐藏逻辑

`MainPage.xaml` 页面的代码隐藏包含一个方法 `LoadAllPasswords`，以及应用栏上每个按钮的三个点击事件。`LoadAllPasswords` 在页面启动时以及点击刷新按钮时被调用。此方法使用 `DataRepository` 类中的 `GetAllPasswords` 方法（参见清单 5-17）获取 `Passwords` 集合对象，并将其绑定到 `GridView` 的 `ItemsSource` 属性。`Add_Click` 和 `Edit_Click` 事件将用户导航到 `PasswordDetail.xaml` 页面（参见清单 5.21）。

**清单 5-21. MainPage.xaml 代码隐藏将密码集合绑定到 GridView**

```csharp
public sealed partial class MainPage : PasswordManager.Common.LayoutAwarePage
{
    public MainPage()
    {
        this.InitializeComponent();
    }
    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        LoadAllPasswords();
    }
    private void Refresh_Click(object sender, Windows.UI.Xaml.RoutedEventArgs e)
    {
        LoadAllPasswords();
    }
    private void LoadAllPasswords()
    {
        gvPasswords.ItemsSource = App.PasswordDB.GetAllPasswords();
    }
    private void Add_Click(object sender, Windows.UI.Xaml.RoutedEventArgs e)
    {
        var rootFrame = new Frame();
        rootFrame.Navigate(typeof(PasswordDetail));
        Window.Current.Content = rootFrame;
        Window.Current.Activate();
    }
    private void Edit_Click(object sender, Windows.UI.Xaml.RoutedEventArgs e)
    {
        var rootFrame = new Frame();
        rootFrame.Navigate(typeof(PasswordDetail), gvPasswords.SelectedValue);
        Window.Current.Content = rootFrame;
        Window.Current.Activate();
    }
}
```

## 添加和更新密码

`PasswordDetail.xaml` 是一个非常简单的页面（参见图 5-3），用于添加新密码或更新、删除现有密码（参见清单 5-22）。此页面包含输入密码信息所需的控件。此外，此页面上还有两个用于保存和删除密码的应用栏按钮。

**清单 5-22. PasswordDetail.xaml 包含用于输入密码信息的控件**

```xml
<common:LayoutAwarePage
    x:Name="pageRoot"
    x:Class="PasswordManager.PasswordDetail"
    DataContext="{Binding DefaultViewModel, RelativeSource={RelativeSource Self}}"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">
```

```xml
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d">
<!--为提升可读性，精简了标记-->
<!--应用栏按钮-->
<common:LayoutAwarePage.BottomAppBar>
    <AppBar IsOpen="True">
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition/>
                <ColumnDefinition/>
            </Grid.ColumnDefinitions>
            <StackPanel
                        Orientation="Horizontal"
                        Grid.Column="1" HorizontalAlignment="Right">
                        <!--保存按钮-->
                <Button
                            Style="{StaticResource SaveAppBarButtonStyle}"
                            Click="Save_Click"/>
                        <!--删除按钮-->
                <Button
                            x:Name="btnDelete"
                            Style="{StaticResource DeleteAppBarButtonStyle}"
                            Click="Delete_Click"
                            IsEnabled="False"/>
            </StackPanel>
        </Grid>
    </AppBar>
</common:LayoutAwarePage.BottomAppBar>
<!--页面布局-->
<Grid Style="{StaticResource LayoutRootStyle}">
    <Grid.RowDefinitions>
        <RowDefinition Height="140"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>
    <!-- 返回按钮和页面标题 -->
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto"/>
            <ColumnDefinition Width="*"/>
        </Grid.ColumnDefinitions>
        <Button
            x:Name="backButton"
            Click="GoBack"
            IsEnabled="{Binding Frame.CanGoBack, ElementName=pageRoot}"
            Style="{StaticResource BackButtonStyle}"/>
        <TextBlock
            x:Name="pageTitle"
            Grid.Column="1"
            Text="{StaticResource AppName}"
            Style="{StaticResource PageHeaderTextStyle}"/>
    </Grid>
    <!--密码详情-->
    <StackPanel Grid.Row="1">
        <TextBlock Text="添加密码"/>
        <!--标题-->
        <StackPanel>
            <TextBlock Text="标题"/>
            <TextBox x:Name="txtTitle"/>
        </StackPanel>
        <!--用户名-->
        <StackPanel>
            <TextBlock Text="用户名"/>
            <TextBox x:Name="txtUserName"/>
        </StackPanel>
        <!--密码-->
        <StackPanel>
            <TextBlock Text="密码"/>
            <TextBox x:Name="txtPassword"/>
        </StackPanel>
        <!--类别-->
        <StackPanel>
            <TextBlock Text="类别"/>
            <ComboBox x:Name="cboCategory"/>
        </StackPanel>
        <!--网站-->
        <StackPanel>
            <TextBlock Text="网站"/>
            <TextBox x:Name="txtWebSite"/>
        </StackPanel>
        <!--密钥-->
        <StackPanel>
            <TextBlock Text="密钥"/>
            <TextBox x:Name="txtKey"/>
        </StackPanel>
        <!--备注-->
        <StackPanel>
            <TextBlock Text="备注"/>
            <TextBox x:Name="txtNote"/>
        </StackPanel>
    </StackPanel>
</Grid>
</common:LayoutAwarePage>
```

`PasswordDetail.xaml` 页面的代码隐藏包含保存和删除密码所需的代码。首先，当页面被调用以编辑现有密码对象时，会将值分配给相应的控件进行编辑，如清单 5-23 所示。

## 清单 5-23. 将密码值分配给控件

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    cboCategory.DisplayMemberPath = "CategoryName";
    List<Category> categories = null;
    categories = App.PasswordDB.GetCategories();
    cboCategory.ItemsSource = categories;
    if (e.Parameter != null)
    {
        _password = (Password)e.Parameter;
        if (_password != null)
        {
            txtTitle.Text = _password.Title ?? "";
            txtUserName.Text = _password.UserName ?? "";
```

清单 5-24. 创建用于保存的 Password 对象

```
private void Save_Click(object sender, Windows.UI.Xaml.RoutedEventArgs e)
{
    Password pwd;
    pwd = _password == null ? new Password() : _password;
    pwd.PasswordId = _password == null ? Guid.NewGuid() : _password.PasswordId;
    pwd.Title = txtTitle.Text;
    pwd.UserName = txtUserName.Text;
    pwd.Passcode = txtPassword.Text;
    pwd.Key = txtKey.Text;
    pwd.WebSite = txtWebSite.Text;
    pwd.Note = txtNote.Text;
    Category category = (Category)cboCategory.SelectedValue;
    pwd.CategoryId = category.CategoryId;
    App.PasswordDB.SavePassword(pwd, _password == null ? true : false);
    NagivateToMainPage();
}
```

当点击保存按钮时，会调用 `Save_Click` 事件。在此事件中，我们创建一个 `Password` 对象，并将其作为参数传递给 `DataRepository` 实例中的 `SavePassword` 方法，以便将对象保存到数据库。

清单 5-25. 使用 DataRepository 的 DeletePassword 方法删除密码

```
private void Delete_Click(object sender, Windows.UI.Xaml.RoutedEventArgs e)
{
    App.PasswordDB.DeletePassword(_password.PasswordId);
    NagivateToMainPage();
}
```

在删除按钮的点击事件中，会调用 `DataRepository` 类中的 `DeletePassword` 方法。这会删除密码表中对应的行，并导航回 `MainPage.xaml`。

现在所有代码都已就位，当我们运行密码管理器应用时，它将显示我们添加到密码表中的默认密码，如图 5-4 所示。从此以后，我们将能够添加新密码，以及更新和删除现有密码。

![A978-1-4302-4993-1_5_Fig4_HTML.jpg](img/A978-1-4302-4993-1_5_Fig4_HTML.jpg)

图 5-4. 用于添加或编辑密码的密码详情页面

## 改进思路

密码管理器应用可以进一步开发和改进，使其成为一个功能完备的密码管理应用程序。以下是可以添加的一些功能。

*   如您所见，开发此应用的目的是展示 ESENT 数据库和应用程序数据存储的使用，因此我们没有编写加密数据的代码。这应该是我们要做的第一个改进。
*   我们按类别存储密码，但考虑到本章的篇幅，我们尚未实现此功能。这可以作为一个增强点，同时还可以添加使用 Windows 搜索功能进行搜索的选项。
*   备份和导出功能会很有帮助。
*   目前，我们将应用存储在应用程序本地存储中。相反，我们可以使用漫游存储，以便数据在用户的所有计算机和设备之间同步。

## 结论

在本章中，我们通过构建一个密码管理器应用，学习了如何使用 ESENT 数据库和应用程序数据存储作为本地存储选项。这里的目标是使用现有库对 ESENT 和应用程序存储进行中级介绍，以便能够轻松地选择本地数据存储选项。

在下一章中，我们将学习另一种更广泛使用的本地存储选项：Sqlite。一如既往，我们将构建一个使用 Sqlite 作为本地存储数据库的应用。