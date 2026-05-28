# 三、使用 Azure SQL 数据库的地理空间

在这一章中，我们将向您简要介绍 Azure 的 SQL 数据库，以及如何使用它来托管您的地理空间数据。然后，我们将展示一个样例应用，它从`http://earthquake.usgs.gov/earthquakes/`获取地理空间地震数据，并将其存储在 SQL 数据库中。

## SQL 数据库概述

如果你熟悉 SQL Server，那么过渡到 Azure SQL 数据库是很简单的，因为后者只是建立在 Microsoft SQL Server 之上的关系数据库的基于云的实现。你会经常发现，在很多书籍和网上资源中，SQL 数据库都被称为 SQL Azure。实际上，它们是同一个东西，你可以把 SQL Azure 看作是 SQL Database 以前的名字，而 SQL Database 是 SQL Azure 的更新版本。

SQL Server 和 SQL 数据库之间有一些关键的区别。对于 SQL Server，它在本地托管，您负责管理数据库和物理硬件。SQL 数据库将逻辑管理从物理管理中抽象出来，因此您只需负责数据库、登录、用户和角色的管理。硬盘、服务器和存储等硬件都由 Windows Azure 负责。除了免除获取和维护硬件的责任之外，使用 SQL 数据库优于 SQL Server 的好处是，您可以访问高度可伸缩、高度可用、高度安全和高度可靠的服务。可扩展性之所以成为可能，是因为 SQL 数据库使您能够根据需要启动任意多的虚拟机。可用性之所以成为可能，是因为 SQL 数据库为您处理负载平衡。安全性和可靠性是可能的，因为 SQL 数据库跨不同位置复制您的数据，Windows Azure 会自动为您处理安全性。

您的数据库可能位于 Microsoft 数据中心的不同物理计算机上。一个关键的区别是，因为你的数据是自动复制的，你没有访问计算机的文件系统；SQL Server 备份和还原命令不适用于 SQL 数据库。但是，您可以将整个数据库复制到 SQL 数据库中的一个新数据库中。对于内部部署的 SQL Server 设置，您负责为服务器准备适当的系统、数据和软件，以便为网络运行做好准备。SQL 数据库会为您处理这一设置过程。您可以在创建 Windows Azure 帐户后立即开始此过程。

## 访问 SQL 数据库中的数据

访问 SQL 数据库中的数据有两种方式，如图[图 3-1](#Fig1) 所示：

*   应用在本地托管，并使用表格格式的数据流 (TDS) 通过安全套接字层(SSL)从 SQL 数据库传输数据
*   应用托管在 Windows Azure 上，数据库也驻留在 Windows Azure 上。这是我们在本章中使用的场景。您将使用基于 web 的客户端和 WCF 数据服务来访问 Azure 上托管的应用和数据。

![9781430261094_Fig03-01.jpg](img/9781430261094_Fig03-01.jpg)

[图 3-1](#_Fig1) 。访问 SQL 数据库中的数据有两种选择：应用代码在本地，应用代码在云中

这两个选项都是可行的选项，但具有不同的含义。当您在本地托管应用时，一个主要问题是网络延迟。传统上，您的应用和服务器都是本地托管的；但是，如果您将服务器迁移到云中，那么您必须考虑在服务器和应用之间传输数据的延迟。通过在 Azure 中托管您的应用和数据库，您可以最小化对数据库的请求的网络延迟。

## SQL 数据库架构概观

SQL 数据库体系结构分为四层：客户端层、服务层、平台层和基础设施层。图 3-2 显示了这些层。

![9781430261094_Fig03-02.jpg](img/9781430261094_Fig03-02.jpg)

[图 3-2](#_Fig2) 。SQL 数据库体系结构由四层组成：客户端、服务、平台和基础设施层

### 客户端层

客户端层可以驻留在本地或 Azure 上。这是最接近您的应用的层。SQL 数据库提供与 SQL 服务器相同的表格数据流(TDS)接口；因此，如果您熟悉 SQL server，那么对这些工具和库也很熟悉。

### 服务层

服务层提供三个功能：供应、计费和计量以及连接路由。

*   **供应：** 为数据库提供必要的系统、数据和软件，以便数据库可以用于网络。
*   **计费和计量：** 计费和计量负责监控每个 Windows Azure 帐户的使用情况。该服务允许 SQL 数据库上的多租户支持。
*   **连接路由：** 您的数据可能驻留在许多物理服务器上。服务层处理应用和各种服务器上的数据之间的所有连接。

### 平台层

平台层是数据驻留的地方。它由许多 SQL server 实例组成，每个实例都由 SQL 数据库结构管理。SQL 数据库结构是一个由紧密集成的网络、服务器和存储组成的分布式计算系统。它处理服务器之间的负载平衡、自动故障转移和自动数据复制。

### 基础设施层

基础设施层处理支持服务层的物理硬件和操作系统的 IT 管理。

## SQL 数据库供应模型

如[图 3-3](#Fig3) 所示，一个 Windows Azure 平台可以关联多个 SQL 数据库服务器，一个 SQL 数据库服务器可以关联多个数据库。

![9781430261094_Fig03-03.jpg](img/9781430261094_Fig03-03.jpg)

[图 3-3](#_Fig3) 。SQL 供应模型：每个 Azure 平台与多个服务器相关联，每个服务器可以与多个数据库相关联

SQL 数据库服务器是数据库的逻辑组，处理多个数据库之间的管理。SQL 数据库服务器包括类似于 SQL Server 实例中的登录。在供应过程中，每个 SQL 数据库服务器被分配一个唯一的域名，例如`servername.database.windows.net`，其中`服务器名称`是 SQL 数据库服务器的名称。

数据库是使用表、视图、索引和其他存储过程来包含数据的东西。在设置过程中，会创建一个主数据库，它会跟踪哪些登录有权创建数据库或其他登录。您必须连接到**主服务器**才能创建、更改或删除登录。

## SQL 数据库中的联盟

联合是由联合方案定义的数据库分区的集合，联合方案又定义了联合分布键，联合分布键决定了数据在联合数据库分区之间的分布。本质上，它是数据库的一个水平分区。例如，在一个 100 行的数据库中，行 1 到 50 可以在一个分区中，行 51 到 100 可以在另一个分区中。联合用于从应用的数据库部分获得更大的可伸缩性和性能。

联合中的每个数据库分区都被称为联合成员，有自己的模式，并包含与其范围对应的联合表行。例如，在我们前面的例子中，对于包含范围 1 到 50 的联邦成员，联邦表将包含第 1 到 50 行。联邦表是分布在联邦成员中的表。每个成员还可以包含引用表，这些引用表不支持联邦。换句话说，引用表完全包含在一个成员中，并且通常包含与该成员中的联邦表相关的引用信息。

通过联盟根数据库来访问联盟。根基于给定的联盟键值来执行到适当联盟成员的路由。每个根可能包含多个联盟，每个联盟都有自己的联盟方案。图 3-4 中的根数据库指向两个联邦，每个联邦有两个联邦数据库。

![9781430261094_Fig03-04.jpg](img/9781430261094_Fig03-04.jpg)

[图 3-4](#_Fig4) 。联盟根数据库指向多个联盟。每个联邦都包含联邦数据库

## SQL 数据库中的地理空间表示

自 SQL Server 2008 以来，微软一直支持地理空间类型。通过扩展，SQL 数据库可以表示和存储地理空间数据。在我们描述如何在 SQL 数据库中表示地理空间数据之前，我们将向您概述空间参考系统。

### 空间参考系统概述

空间参考系 (SRS) 是唯一表示地球上一点的系统。事实上，有许多空间参考系统，因此地球上的一个点有许多表示方式。SRS 必须能够指定使用的坐标类型(如纬度/经度或东/北坐标，指定这些坐标的测量位置、坐标单位以及坐标延伸的地球形状。

地球不是简单的球体，而是复杂的形状。它的形状称为大地水准面，代表地球，并且只代表地球。因为这是一个非常复杂的形状，所以用不同的椭球来近似表示。每种近似都会影响地球上不同位置的精度。一旦选择了正确的模型椭球体，它还必须通过使用参照系与地球对齐。这里也定义了不同的参照系。参考椭球和参考框架一起构成了一个*大地基准*，其中最著名的是 1984 年的*世界大地测量系统(WGS84)*。

纬度和经度是表示空间中一个点的两种比较常见的方式，它可以表示为十进制数(37.775192，122.419381)或度、分、秒(37° 46 ' 30.6906 "，-122° 25 ' 9.768”)。下一个挑战是在 2D 平面上呈现一个 3D 世界。这就是投射变得重要的地方。同样，有不同的方法将地球投影到 2D 平面上，其中最常见的是*墨卡托投影*。必应和谷歌地图都使用墨卡托投影。

### SQL 数据库空间数据类型

现在您对空间参考有了一个稍微好一点的概念，我们可以向您展示 SQL 数据库是如何支持这些数据的。SQL 数据库支持两种类型的空间数据：几何和地理。几何数据类型支持平面或(平面地球)数据。地理数据类型支持椭球(地球)数据。几何和地理数据类型都支持各种空间数据对象，如[图 3-5](#Fig5) 所示。数据对象可以分类如下：

## 几何类型

*   **单一几何:** 只包含一个离散的几何元素。SQL 数据库表示的单个几何图形是点（*点*）、曲线（*线串、圆串和复合串*）和表面（*多边形*和*曲线多边形*）。

*   **几何图形集合:** 包含一个或多个单一几何图形。有两种类型的几何集合：同构和异构。同构集合仅包含一种类型的单一几何，异构集合包含一种或多种单一几何。

![9781430261094_Fig03-05.jpg](img/9781430261094_Fig03-05.jpg)

[图 3-5](#_Fig5) 。SQL 数据库几何与 SQL Server 几何相同

[图 3-5](#Fig5) 描述了 SQL 数据库支持的不同类型的几何图形。

虽然几何和地理数据类型支持相同的几何，但它们表示类型的方式不同。例如，几何和地理数据类型都可以表示两个顶点之间的边，但是，在几何类型中，边是直线，而在地理类型中，边是椭圆弧。

## 空间数据类型方法

SQL 数据库还提供了操作空间数据类型的方法。有一些方法可以从众所周知的文本 (WKT) 输入：

*   `STGeomFromText`: 从 WKT 输入构建任何类型的几何实例
*   `STPointFromText`: 从 WKT 构建几何点
*   从 WKT 构建一个几何多点
*   从 WKT 构造一个几何线条
*   从 WKT 构造一个几何多线
*   `STPolyFromText`: 从 WKT 构建一个几何多边形
*   从 WKT 构造一个几何多边形
*   `STGeomColFromText`: 从 WKT 构建一个几何图形集合

还有从众所周知的二进制 (WKB) 输入、中构造几何图形的方法，除了输入之外，这些方法的功能与上述方法相同：`STGeomFromWKB`、`STPointFromWKB`、`STMPointFromWKB`、`STLineFromWKB`、`STMLineFromWKB`、`STPolyFromWKB`、`stmpolifromwkb`。

如何调用上述静态方法之一的示例如下：

```cs
DECLARE @g geometry;
SET @g = geometry::STPointFromText('POINT (100 100)', 0);
SELECT @g.ToString();
```

在下面的示例应用中，我们将使用这种空间类型来表示纬度和经度。

## 建立一个 SQL 数据库

在本节中，我们将描述如何设置 SQL 数据库。大部分数据库都可以通过管理门户进行设置和管理。或者，许多任务可以通过编程来处理。例如，您可以选择通过与您的 Azure 帐户相关联的管理门户创建表，也可以在您的代码中创建表。我们将在本章中向您展示如何做到这两点。完成以下步骤来创建 SQL 数据库：

1.  Log on to your management portal on the `www.windowsazure.com`. As always, you will need your Windows Live ID to login. Your management portal should appear as in [Figure 3-6](#Fig6). If you followed the example in [Chapter 2](02.html), then you should have one service listed under **all items**. In our case, it is the bingmapsonazure webpage we created in [Chapter 2](02.html).

    ![9781430261094_Fig03-06.jpg](img/9781430261094_Fig03-06.jpg)

    [图 3-6](#_Fig6) 。Windows Azure 的管理门户。除了处理您的云服务，您还可以在这里管理您的存储

2.  Click on SQL Databases on the left menu. If this is your first time, then you should have no SQL Databases in the portal, as is the case in [Figure 3-7](#Fig7). You can click `CREATE A SQL DATABASE`, to create your first database.

    ![9781430261094_Fig03-07.jpg](img/9781430261094_Fig03-07.jpg)

    [图 3-7](#_Fig7) 。没有与此帐户关联的 SQL 数据库。要创建一个，你点击`创建一个 SQL 数据库`

3.  You should name the database and choose a server. In [Figure 3-8](#Fig8), we have named the database `EarthquakeMap` and selected a `New SQL database server`. As explained earlier, once you complete the creation process, Azure will provide a servername for you in the provisioning process.

    ![9781430261094_Fig03-08.jpg](img/9781430261094_Fig03-08.jpg)

    [图 3-8](#Fig8) 。您可以为新数据库选择服务器的名称和类型

4.  您将被要求选择一个登录名和密码。记下你选择的内容，因为你需要登录信息来与数据库交互。

5.  Once you are done entering the server settings (login and password), you click on the check mark if you are satisfied with your choices, and you will have created your database! Your management portal will now list this database and server, as in [Figure 3-9](#Fig9).

    ![9781430261094_Fig03-09.jpg](img/9781430261094_Fig03-09.jpg)

    [图 3-9](#Fig9) 。管理门户列出了与您的帐户相关联的数据库和服务器

6.  You now have to configure the firewall settings. You must add your IP to the list of allowable addresses by clicking `Add to the Allowed IP Addresses` and then clicking `save` at the bottom of the page, as seen in [Figure 3-10](#Fig10).

    ![9781430261094_Fig03-10.jpg](img/9781430261094_Fig03-10.jpg)

    [图 3-10](#Fig10) 。通过将您的 IP 地址添加到允许的地址列表来配置您的防火墙设置

7.  通过单击数据库图标：![9781430261094_unFig03-01.jpg](img/9781430261094_unFig03-01.jpg) 返回到 SQL 数据库页面。

8.  Click on the white arrow listed by your database name to return to the management portal for the database.

    ![9781430261094_Fig03-11.jpg](img/9781430261094_Fig03-11.jpg)

    [图 3-11](#Fig11) 。SQL 数据库管理门户列出的创建的数据库

9.  The management portal for that database will appear as in [Figure 3-12](#Fig12). From this portal, you can design your database, connect to your database, and run queries on this database, among other services.

    ![9781430261094_Fig03-12.jpg](img/9781430261094_Fig03-12.jpg)

    [图 3-12](#Fig12) 。新创建的数据库的管理门户

10. 选择页面底部的`管理`图标。系统将提示您输入在步骤 4 中创建的登录名和密码。

11. 通过点击页面顶部的`New Query`图标来开始一个新查询：

    ![9781430261094_Fig03-13.jpg](img/9781430261094_Fig03-13.jpg)

    图 3-13。选择`New Query`将允许您查询新创建的数据库

    如果您没有看到此选项，您可能需要从[图 3-11](#Fig11) 中选择**对您的 SQL 数据库**运行 Transact-SQL 查询。

12. 您输入查询并点击 run。在下面的代码清单中，我们向您展示了如何为新创建的数据库创建新表的示例：

    ```cs
    -- Create the earthquakeData table.
        IF NOT EXISTS (SELECT * FROM sys.objects
            WHERE object_id = OBJECT_ID(N'[dbo].[EarthquakeData]')
            AND type in (N'U'))
        BEGIN
        CREATE TABLE [dbo].[EarthquakeData](
            [DateTime] [datetime] NOT NULL,
            [Position] [Geography] NOT NULL,
            [Depth] [float] NOT NULL,
            [Magnitude] [float] NOT NULL,
            [MagType] [nvarchar](50) NOT NULL,
            [NbStation] [int] NOT NULL,
            [Gap] [int] NOT NULL,
            [Distance] [float] NOT NULL,
            [RMS] [float] NOT NULL,
            [EventID] [nvarchar](50) NOT NULL,
            [Source] [float] NOT NULL,
            [Version] [float] NOT NULL
            )
        END;
        GO
    ```

13. 单击 Run 运行查询，现在您就有了一个服务器，它有一个包含一个表的数据库！！

## 将地理空间数据插入 SQL 数据库

在本节中，我们将向您展示如何将数据插入到 SQL 数据库中。在我们的图书示例中，我们正在创建一个显示地震数据的应用。您可以在以下网站检索在过去 2.5 天内发生的所有地震的每日更新：`http://on.doi.gov/1cXCj1C`。在图 3-14 中，你可以看到一个包含地震数据的样本 CVS 文件。

![9781430261094_Fig03-14.jpg](img/9781430261094_Fig03-14.jpg)

[图 3-14](#_Fig14) 。地震数据样本

1. 启动新的 Microsoft Visual Studio 2012 控制台应用项目。我们将我们的项目命名为`readGeospatialDataToSQL`。

2. 您现在需要一个类来保存所有的地震数据。我们创建如下所示的类`Earthquake`：

    ```cs
    using System;
    using Microsoft.Maps.MapControl.WPF;

    namespace readGeospatialDataToSQL
    {
        public class Earthquake
        {
            public DateTime When { get; set; }
            public Location Location { get; set; }
            public float Depth { get; set; }
            public float Magnitude { get; set; }
            public string MagType { get; set; }
            public int NbStation { get; set; }
            public int Gap { get; set; }
            public float Distance { get; set; }
            public float RMS { get; set; }
            public string Source { get; set; }
            public string EventID { get; set; }
            public float Version { get; set; }
            public string Title { get; set; }
            public string Description { get; set; }

            public Earthquake(DateTime when, Location where, float depth, float magnitude, string magType,
                int nbStation, int gap, float distance, float rms, string source, string eventId, float version,
                string title, string description = "")

            {
                When = when;
                Location = where;
                Depth = depth;
                Magnitude = magnitude;
                MagType = magType;
                NbStation = nbStation;
                Gap = gap;
                Distance = distance;
                RMS = rms;
                Source = source;
                EventID = eventId;
                Version = version;
                Title = title;
                Description = description;
            }
        }
    }
    ```

3. 此外，您还需要一个 CVS 文件阅读器`CVSFileReader.cs`。您可以在`http://www.blackbeltcoder.com/Articles/files/reading-and-writing-csv-files-in-c`找到它。我们已经重构了代码，只包含了阅读器，因为对于这个示例，我们不需要 CVS 编写器。

4. 现在，您已经准备好编写代码，将 CVS 地震数据文件读入地震对象：`private static List<Earthquake> _data = new List<Earthquake>();`，它是包含`GetRecentEarthquakes()`方法的类的成员。

```cs
public static void GetRecentEarthquakes()
{
    WebClient client = new WebClient();
    Uri quakeDataURL = new Uri("http://earthquake.usgs.gov/earthquakes/feed/v0.1/summary/2.5_day.csv");
    string quakeDataFile = "quake.csv";
    client.DownloadFile(quakeDataURL, quakeDataFile);
    CSVFileReader reader = new CSVFileReader(quakeDataFile);
    List<string> columns = new List<String>();
    bool readHeader = false;
    while (reader.ReadRow(columns))
    {
        Debug.Assert(true);
        if (readHeader)
        {
            DateTime when = DateTime.Parse(columns[0]);
            double lat = Convert.ToDouble(columns[1]);
            double lon = Convert.ToDouble(columns[2]);
            Location where = new Location(lat, lon);
            float depth = columns[3] != "" ? Convert.ToSingle(columns[3]) : 0.0f;
            float magnitude = columns[4] != "" ? Convert.ToSingle(columns[4]) : 0.0f;
            string magType = columns[5];
            int nbStation = columns[6] != "" ? Convert.ToInt16(columns[6]) : 0;
            int gap = columns[7] != "" ? Convert.ToInt16(columns[7]) : 0;
            float distance = columns[8] != "" ? Convert.ToSingle(columns[8]) : 0.0f;
            float rms = columns[9] != "" ? Convert.ToSingle(columns[9]) : 0.0f;
            string source = columns[10];
            string eventId = columns[11];
            float version = columns[12] != "" ? Convert.ToSingle(columns[12]) : 0.0f;
            _data.Add(new Earthquake(when,
                                    where,
                                    depth,
                                    magnitude,
                                    magType,
                                    nbStation,
                                    gap,
                                    distance,
                                    rms,
                                    source,
                                    eventId,
                                    version,
                                    "M " + columns[4]));
        }
        else
        {
            readHeader = true;
        }
    }
}
```

5. 最后，您可以编写代码将地震数据读入 SQL 数据库。前面，我们向您展示了如何通过管理门户创建表。在这里，我们将向您展示如何以编程方式创建表。您之前创建的 SQL server 登录名和密码将非常有用。用户名是登录名和服务器的组合，格式为 `<loginname>@<servername>`，例如 `myLogin`，您的服务器是 `myServername`，那么您的用户名将是 `myLogin@myServername`。

值得注意的是，`DateTime` 字段是使用参数 `@value` 插入到 SQL 数据库中的。这种抽象是必要的，因为 `DateTime` 类型需要在它们周围插入单引号，例如 ‘2013 01 07’，然而，它经常与字符串混淆。

另一个有趣的类型是几何类型，这是 SQL 数据库支持的地理空间类型之一，正如我们前面所描述的。这里我们使用了一个简单的几何图形 `Point`，来表示我们的纬度和经度。

```cs
public static void insertQuakeDataToSQL()
{
    // Provide the following information
    string userName = myLogin@myServername;
    string password = myPassword;
    string dataSource = "myServername.database.windows.net";
    string sampleDatabaseName = "EarthquakeMap";

    // Create a connection string for the sample database
    SqlConnectionStringBuilder connString2Builder;
    connString2Builder = new SqlConnectionStringBuilder();
    connString2Builder.DataSource = dataSource;
    connString2Builder.InitialCatalog = sampleDatabaseName;
    connString2Builder.Encrypt = true;
    connString2Builder.TrustServerCertificate = false;
    connString2Builder.UserID = userName;
    connString2Builder.Password = password;

    // Connect to the sample database and perform various operations
    using (SqlConnection conn = new SqlConnection(connString2Builder.ToString()))
    {
        string tableName = "earthquakeData";

        SqlCommand cmd = conn.CreateCommand();
        conn.Open();

        // Create a table
        cmd.CommandText = "CREATE TABLE " + tableName + "(" +
                          "DateTime datetime primary key," +
                          "Position geography," +
                          "Depth float," +
                          "Magnitude float," +
                          "MagType varchar(20)," +
                          "NbStation int," +
                          "Gap int," +
                          "Distance float," +
                          "RMS float," +
                          "Source varchar(20)," +
                          "EventID varchar(20)," +
                          "Version float," +
                          "Title varchar(20)," +
                          "Description varchar(30))";
        cmd.ExecuteNonQuery();

        string columnsToInsert = "INSERT INTO " + tableName + "(" +
                                 "DateTime," +
                                 "Position," +
                                 "Depth," +
                                 "Magnitude," +
                                 "MagType," +
                                 "NbStation," +
                                 "Gap," +
                                 "Distance," +
                                 "RMS," +
                                 "Source," +
                                 "EventID," +
                                 "Version," +
                                 "Title)";

        // INSERT data into SQL database
        foreach (var line in _data)
        {
            cmd = conn.CreateCommand();
            string valuesToInsert = " VALUES (" +
                                    "@value," +
                                    "geography::Point(" + line.Location.Latitude + "," +
                                    line.Location.Latitude + ", 4326), " +
                                    line.Depth + "," +
                                    line.Magnitude + ",'" +
                                    line.MagType + "'," +
                                    line.NbStation + ", " +
                                    line.Gap + ", " +
                                    line.Distance + ", " +
                                    line.RMS + ", '" +
                                    line.Source + "', '" +
                                    line.EventID + "', " +
                                    line.Version + ", '" +
                                    line.Title + "')";
            string commandString = columnsToInsert + valuesToInsert;
            cmd.CommandText = commandString;
            cmd.Parameters.AddWithValue("@value", line.When);
            cmd.ExecuteNonQuery();
            cmd.Dispose();
        }

        conn.Close();
    }
}
```

# 包扎

在本章中，您学习了在 SQL 数据库上托管地理空间数据。正如您可能注意到的，从 SQL Server 转换到 SQL 数据库非常简单。一个很好的区别是管理门户的可用性。在门户上，您可以创建、管理和删除数据库。当然，作为管理门户的替代方案，您仍然可以执行许多任务，比如以编程方式而不是在门户上创建表。

在本章的示例代码中，我们从政府地震网站`http://on.doi.gov/1cXCj1C`中提取了地理空间数据。我们将代码插入到一个地震类中，然后将数据插入到我们在本章中创建的 SQL 数据库中。在下一章中，您将了解 WCF，以及我们如何使用它来提供一个为客户端应用查询数据库的服务。