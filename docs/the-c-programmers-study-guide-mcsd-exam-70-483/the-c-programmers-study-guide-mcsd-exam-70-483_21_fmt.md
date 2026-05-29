# 12. 使用数据

处理数据是开发应用程序的重要组成部分。一个普通的应用程序将数据存储在内存中，但当该应用程序结束时，数据就会丢失。在这种情况下，当你不想丢失数据时，.NET 框架为你提供了一种交互式的方式来持久化存储数据。这可以通过与数据库或外部 Web 服务交互来实现，以便在你需要时插入或检索数据。

在本章中，我们将学习：

1. 使用数据库
2. 使用 XML 和 JSON 数据
3. 使用 Web 服务

## 使用数据库

.NET 框架提供了 `System.Data.dll` 命名空间，使用其中的类可以与关系数据库系统进行交互。这些类属于 ADO.NET，它包含三个概念部分：

1. 连接层
2. 断开连接层
3. 实体框架

### ADO.NET

ADO.NET 是一组用于与数据库交互的面向对象库。它使你能够连接到数据库并对其执行不同的数据库相关操作，例如 CRUD 操作（创建、读取、更新和删除数据）。根据 MSDN 的说法：

> “ADO.NET 是一组为 .NET Framework 程序员公开数据访问服务的类。ADO.NET 提供了丰富的组件集，用于创建分布式、数据共享的应用程序。它是 .NET Framework 不可或缺的一部分，提供对关系数据、XML 数据和应用程序数据的访问。”

`System.Data` 提供了不同的类型（类或接口等），这些类型为不同的数据提供程序提供数据访问。

### 数据提供程序

.NET 框架允许你使用不同类型的数据库，例如 Microsoft SQL Server、Oracle 和 MySQL 数据库。`System.Data.dll` 提供了不同的数据提供程序来与不同的数据库一起工作。数据提供程序用于连接到数据库、执行命令和检索结果。例如，如果你想使用 MS SQL Server 数据库，.NET 为此提供了一个数据提供程序，即 `System.Data.SqlClient` 命名空间（为 Microsoft SQL Server 数据库提供数据访问）和 `System.Data.OleDb` 命名空间。有关数据提供程序的更多信息，请访问：

[`https://msdn.microsoft.com/en-us/library/a6cd7c08(v=vs.110).aspx`](https://msdn.microsoft.com/en-us/library/a6cd7c08(v=vs.110).aspx)

我们将在本章中讨论与 MS SQL Server 数据库的交互。

### 连接

在确定数据提供程序后，与特定数据库建立连接是进行后续操作的关键。你必须与数据库建立连接才能进行进一步交互。`ADO.NET` 提供了用于与特定数据库建立连接的类。连接字符串是必需的，它包含连接数据库所需的所有信息，包括数据位置、数据库名称、数据提供程序以及数据库身份验证。

`DbConnection` 类是一个提供连接相关功能的基类。`SqlConnection` 派生自 `DbConnection` 类，可用于与 SQL Server 数据库建立连接。要使用连接字符串连接到特定数据库，你必须先打开连接才能继续后续操作。

以下步骤展示了如何连接到 MS SQL Server 数据库：

**步骤 1：**

在 Visual Studio 中右键单击你的项目，然后依次单击**添加** ➤ **新建项**。选择 `DataSet` 并为其命名（本例中命名为 `Sample.xsd`）。

![A430224_1_En_12_Fig1_HTML.jpg](img/A430224_1_En_12_Fig1_HTML.jpg)

图 12-1. 选择 DataSet

之后，`Sample.xsd` 窗口将出现在你面前。

**步骤 2：**

通过转到**服务器资源管理器**来添加数据连接。在**服务器资源管理器**中，右键单击**数据连接** ➤ **添加连接**；将打开一个向导，你需要在其中指定服务器名称并选择你在 SQL Server 中创建的数据库。在本例中，我添加了 `School` 数据库，该数据库包含两个表：`Student`（`StudentID`、`StudentName`）和 `Class`（`ClassID`、`ClassName`、`StudentID`：作为外键）。

![A430224_1_En_12_Fig2_HTML.jpg](img/A430224_1_En_12_Fig2_HTML.jpg)

图 12-2. 选择 DataSet 后选择数据源

选择数据库后，单击**确定**。

**步骤 3：**

将添加的连接（从**服务器资源管理器**中）拖入 `Sample.xsd`（你面前打开的窗口）并保存 `Sample.xsd`。

![A430224_1_En_12_Fig3_HTML.jpg](img/A430224_1_En_12_Fig3_HTML.jpg)

图 12-3. 将添加的数据库从服务器资源管理器拖入 Sample.xsd

**步骤 4：**

添加组件后，现在你可以与数据库进行交互。清单 12-1 展示了如何连接到已添加的数据库：

```
string connectionString = "YOUR CONNECTION STRING HERE";
SqlConnection con = new SqlConnection(connectionString);
con.Open();
```

清单 12-1. C# 中的连接

**注意**

要获取连接字符串，请右键单击你的连接（从**服务器资源管理器**中），然后单击**属性**。查找**连接字符串**属性，你可以在其中找到你的连接字符串。只需复制并粘贴到你的代码中即可。

你也可以使用提供的 `SqlConnectionStringBuilder` 类动态构建连接字符串。清单 12-2 展示了连接字符串的动态构建：

```
SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
builder.DataSource = "";
builder.InitialCatalog = "";
builder.IntegratedSecurity = true;
string connectionString = builder.ToString();
```

清单 12-2. 连接字符串的动态构建

**注意**

执行操作后必须关闭连接。连接打开时间过长会带来问题，因为其他用户将无法连接。服务器允许特定数量的连接，如果超出限制，由于已分配的连接（仍处于打开状态）繁忙，服务器将不允许任何其他用户连接。

### 命令

`ADO.NET` 提供了 `SqlCommand` 类，用于针对数据库执行语句（命令/查询）。通过使用此类，你可以执行插入、删除、更新或存储过程命令。清单 12-3 展示了如何发出特定查询的命令：

```
string command = "select *  from Student";
SqlCommand cmd = new SqlCommand(command,con);
```

清单 12-3. C# 中的命令

`SqlCommand` 需要一个要执行的命令（语句/查询）和一个连接（连接字符串），编写的命令将在该连接上执行。此代码知道要在哪个连接上执行哪个命令（换句话说，通过哪条路径执行什么操作）。

## ADO.NET 的概念组成部分

从概念上讲，`ADO.NET` 由三层组成，即与数据库交互的不同方式。每一层都有其根据场景的适用性。这些层的详细信息如下所述。

### 连接层

在连接层中，你将数据库作为数据源进行连接，并通过编写 SQL 来执行查询。这些查询由 `ADO.NET` 使用，并转发到你选择的数据库。

在这种与数据库交互的方式中，你通常使用 `Connection`、`Command` 和 `DataReader` 对象。

#### ExecuteNonQuery

`ExecuteNonQuery` 是在 `Command`（`SqlCommand`）对象上执行的方法，用于执行由 `Command` 对象指定的语句，它不返回结果集，而是返回查询执行所影响的数据库中的行数。它通常在 `Command` 对象上调用，该对象包含插入、删除和更新查询。这些查询不返回任何记录，只返回受影响的行数；因此，这类查询由 `ExecuteNonQuery` 方法执行。

清单 12-4 展示了 `ExecuteNonQuery` 的示例：

```
string connectionString = "YOUR CONNECTION STRING HERE";
SqlConnection con = new SqlConnection(connectionString);
con.Open();
string command = "Insert into Student values(1,'Hamza Ali')";
SqlCommand cmd = new SqlCommand(command, con);
int result = cmd.ExecuteNonQuery();
con.Close();
if (result > 0)
    Console.WriteLine("Data is Inserted");
else
    Console.WriteLine("Error while inserting");
```

清单 12-4. 对 `Insert` 命令执行 `ExecuteNonQuery`

此代码基本上是在 `Student` 表中插入数据。`ExecuteNonQuery()` 返回受影响的行数。

**提示**

当数据库相关操作完成后，请尝试立即关闭连接。在这种情况下，建议使用 `Using` 块。

#### `ExecuteScalar`

当你编写返回单个值的查询时，`ExecuteScalar` 方法也在 `Command` 对象上执行。这适用于在查询中使用聚合函数的情况。

清单 12-5 展示了如何使用 `ExecuteScalar` 方法：

```
string con = "YOUR CONNECTION STRING HERE";
string command = "select count(*) from Student";
SqlCommand cmd = new SqlCommand(command, con);
var noOfStudents = cmd.ExecuteScalar();
con.Close();
Console.WriteLine(noOfStudents);
```

清单 12-5. 对聚合函数执行 `ExecuteScalar`

`ExecuteScalar` 返回一个 `Object` 类型的单个值，你可以将其转换为相应的类型。

#### `ExecuteReader`

`ExecuteReader` 方法也在 `Command` 对象上调用，用于需要检索数据的情况，例如执行“select”查询。该方法返回一个 `SqlDataReader` 对象，该对象在读取器打开期间始终保持与数据库的连接。`SqlDataReader` 是一个只进的结果集，这意味着你无法移动到任何之前的记录，并且一次只能读取一条记录。你可以通过索引号或列名读取表的特定列。清单 12-6 展示了 `ExecuteReader` 方法的使用：

代码片段

```
string con = "YOUR CONNECTION STRING HERE";
string command = "select * from Student";
SqlCommand cmd = new SqlCommand(command, con);
SqlDataReader reader = cmd.ExecuteReader();
int StudentID = 0;
string StudentName = null;
if (reader.HasRows)
{
while (reader.Read())
{
StudentID = int.Parse(reader[0].ToString());//0 index means first clm in the table which is StudentID
StudentName = reader["StudentName"].ToString();//it will fetch the value of provided clm name
}
}
reader.Close();
con.Close();
Console.WriteLine("ID is: " + StudentID);
Console.WriteLine("Name is: " + StudentName);
```

清单 12-6. 在 `Select` 命令中使用 `ExecuteReader`

`SqlDataReader` 提供了一些属性，例如 `HasRows`（用于检查 `SqlDataReader` 对象是否有行）、`FieldCount`、`IsClosed`、`Item[Int32]` 和 `Item[string]`。

最后两个属性是索引器，我们在上面的示例中已经使用过。它们用于根据列名（`string`）或索引号（`int`）获取特定的列值。

`Read()` 方法从数据库中读取记录，并准备读取下一条记录，而循环会迭代并继续执行下一条记录，直到最后一条记录，循环结束。

你必须先关闭读取器对象，然后再关闭连接对象。忘记关闭连接可能会影响性能。你可以使用 `Using` 块来避免此类问题。

注意

你可以使用 `OleDbDataReader` 类代替 `SqlDataReader` 类来从 Microsoft Access 检索数据。

#### `ExecuteXMLReader`

`ExecuteXmlReader` 方法也在 `Command` 对象上调用，与 `ExecuteReader` 类似，但区别在于它返回一个 `XmlReader` 对象，用于将数据表示为 XML。

### 断开连接层

在断开连接层中，你通常使用 `DataSet` 和 `DataTable`，它们在内存中复制关系数据库的结构。`DataSet` 是在对连接的数据库执行查询后创建的。它可以在内存中进行操作，并通过 `DataAdapter` 将对数据库的更改提交。`DataTable` 和 `DataSet` 是从数据库检索结果的另一种方式。

#### `DataTable`

`DataTable` 与 `DataReader` 类似，但 `DataTable` 还可以向前和向后移动。它与数据库断开连接，你可以对 `DataTable` 中的数据进行更改，并将这些更改提交或更新到数据库。

#### `DataSet`

`DataSet` 是 `DataTable` 的容器。你可以编写一个返回多个结果集的查询，这些结果集可以包含在 `DataSet` 中。然后，你可以对接收到的 `DataSet` 执行进一步的操作，例如过滤或排序等。这些更新操作在内存中进行。

#### `DataAdapter`

`DataAdapter` 是在处理断开连接层时的重要对象。它充当内存中数据与数据库之间的桥梁。`DataAdapter` 填充 `DataTable` 或 `DataSet`，并将内存中的数据重新连接到数据库。当数据在内存中时，你可以执行插入、更新、删除或读取查询，然后重新连接到数据库以提交更改。

清单 12-7 展示了如何使用断开连接层执行面向数据库的操作：

代码片段

```
string con = "YOUR CONNECTION STRING HERE";
string command = "select * from Student";
SqlDataAdapter ad = new SqlDataAdapter(command, con);
DataTable tbl = new DataTable();
ad.Fill(tbl);//Now the data in DataTable (memory)
con.Close();//connection closed
foreach (DataRow item in tbl.Rows)
{
Console.WriteLine("ID is: " + item[0]);
Console.WriteLine("Name is: " + item[1]);
}
```

清单 12-7. 断开连接层操作

当调用 `DataAdapter` 的 `Fill` 方法时，将执行一个查询，并且 `Fill()` 方法将填充 `DataTable`（获取数据并映射到 `DataTable`）。`DataTable` 不需要保持连接打开来填充数据，这与 `DataReader`（在连接层中）的情况不同。这就是断开连接层的优点，并且它比连接层具有更好的性能，因为它处理的是内存中的数据，访问速度更快。

当期望多个结果集时，你也可以使用 `DataSet` 代替 `DataTable`。工作原理相同，只是它可以返回多个表。`DataSet` 具有 `Table` 属性，通过该属性你可以迭代特定表的数据。

如前所述，你可以对 `DataTable` 或 `DataSet` 执行进一步的操作，例如插入、删除等（内存中的数据），并且这些操作与在连接层中执行的操作相比，性能更快。因为在连接层中，数据库是连接的，ADO.NET 架构会获取查询并将其映射到数据库（与映射相比更耗时），或者对内存中存在但不在外部位置的数据执行某些函数（这是断开连接层的情况）。

清单 12-8 展示了在 `DataTable` 中插入数据并将更改提交到数据库的过程：

代码片段

```
string connectionString = "YOUR CONNECTION STRING HERE";
SqlConnection con = new SqlConnection(connectionString);
con.Open();
string command = "select * from Student";//Currently has One Row(for example)
SqlDataAdapter ad = new SqlDataAdapter(command, con);
DataTable tbl = new DataTable();
ad.Fill(tbl);//Now the data in DataTable (memory)
//Data in Memory (One Row)
foreach (DataRow item in tbl.Rows)
{
Console.WriteLine("ID is: " + item[0]);
Console.WriteLine("Name is: " + item[1]);
}
//New Record to add in DataTable
DataRow newRow = tbl.NewRow();
newRow["StudentID"] = 2;
newRow["StudentName"] = "Ali Asad";
tbl.Rows.Add(newRow);
//Two Rows(As new row added to DataTable)
foreach (DataRow item in tbl.Rows)
{
Console.WriteLine("ID is: " + item[0]);
Console.WriteLine("Name is: " + item[1]);
}
//Now newRow has to add in Database(Pass newRow Parameters to this insert query)
string newCommand = @"Insert into Student(StudentID,StudentName)
Values(@StudentID,@StudentName)";
SqlCommand insertCommand = new SqlCommand(newCommand, con);
//Create the parameters
insertCommand.Parameters.Add(new SqlParameter("@StudentID", SqlDbType.Int, Int32.MaxValue,"StudentID"));
insertCommand.Parameters.Add(new SqlParameter("@StudentName",  SqlDbType.VarChar, 40,"StudentName"));
//Associate Insert Command to DataAdapter so that it could add into Database
ad.InsertCommand = insertCommand;
ad.Update(tbl);
con.Close();
```

Listing 12-8. Insertion of data (disconnected layer)

在此示例中，使用了`Command`对象的`Parameter`属性，该属性接受与参数相关的新数据，例如列名、列大小和参数名。`newRow`已添加到`DataTable`中（内存中的新记录），但未添加到数据库中，但随后使用了`DataAdapter`的`Update()`方法，该方法重新连接到数据库以获取更改（即，将更新后的`DataTable`映射到数据库）。

你可以类似地执行其他操作，例如，要删除数据，编写一个删除查询，并将其与`DataAdapter`对象关联，如`da.DeleteCommand=""`; 等。

### Entity Framework

`Connected`和`Disconnected`层强制你以数据库物理模式的方式处理数据。这些层与关系型数据库紧密耦合，因为用户需要使用`SQL`执行查询，并需记住`Connection`、`Command`、`DataReader`、`DataSet`和`DataAdapter`等对象。与这些层不同，`Entity Framework`提供了面向对象的方式来与数据库交互。使用`ADO.NET`的这一概念层，你无需担心`Connection`或`Command`之类的对象。这类工作由`Entity Framework`自动处理。

与`ADO.NET`类似，`ADO.NET Entity Framework`也是一组用于以不同概念方式与数据库交互的库。

`Entity Framework`是`ADO.NET`的对象关系映射框架。它提供了一个图形视图，你可以在其中拖放数据库对象，并在数据库发生更改时更新此视图。这被称为对象关系映射器（`ORM`）。对于`SQL`知识薄弱或不具备`SQL`知识的人来说，这是一种更优的数据库交互方式，因为它将数据库模式映射为`C#`类，从而提供了面向对象的数据库交互。它还能使与数据库交互的代码更简洁，并自行处理许多事情。

使用`LINQ`代替`SQL`，你可以将`LINQ`的某种类型与`ADO.NET`（数据库）提供的数据源一起使用。

> **注意**
>
> 当你对`ADO.NET`数据源执行`LINQ`查询时，`Entity Framework`运行时会为你生成合适的`SQL`语句。但与`Connected`和`Disconnected`层相比，这会降低性能。

`Entity Framework`（`EF`）通常有四种使用方式：

1. `EF Designer from database`

2. `Empty EF Designer model`

3. `Empty Code First model`

4. `Code first from database`

这些方式可以通过`Entity Data Model Wizard`使用，但`Code first from database`方式也可以不使用`Entity Data Model Wizard`。

每种方式都有其适用场景。我们将采用`EF Designer from database`方式来与数据库交互。

要使用`Entity Framework`方式（`EF Designer from database`）通过`Entity Data Model Wizard`与数据库交互：

**步骤 1：**

右键单击项目，点击`Add` ➤ `New Item`。选择`ADO.NET Entity Data Model`，任意命名（本例中命名为`Sample`），然后点击`Add`按钮。

![A430224_1_En_12_Fig4_HTML.jpg](img/A430224_1_En_12_Fig4_HTML.jpg)

图 12-4. 选择`ADO.NET Entity Data Model`

**步骤 2：**

点击`Add`按钮后，下一步是选择模型内容。选择第一项`EF Designer from database`，然后点击`Next`按钮。

![A430224_1_En_12_Fig5_HTML.jpg](img/A430224_1_En_12_Fig5_HTML.jpg)

图 12-5. 选择模型内容

**步骤 3：**

点击`Next`按钮后，下一步是选择数据连接。从下拉框中选择（将选择数据连接并生成连接字符串。注意下方文本框中的名称，它将作为数据库的对象。你可以更改此名称。我将其命名为`SchoolDB`），然后点击`Next`按钮（跳至步骤 5）；如果没有，则点击当前窗口中的`New Connection`按钮（跳至步骤 4）。

**步骤 4：**

如果你点击了`New Connection`按钮，则指定服务器名称和数据库，然后点击`OK`按钮。

![A430224_1_En_12_Fig6_HTML.jpg](img/A430224_1_En_12_Fig6_HTML.jpg)

图 12-6. 选择数据源/连接字符串

（当你指定服务器名称后，`Connect to a database`面板将允许输入。）数据连接将被选中并生成连接字符串。点击`Next`按钮。

**步骤 5：**

点击`Next`按钮后，选择你的数据库对象和设置。这里有`Tables`、`View`和`Stored Procedures and Functions`的复选框。选择你想要添加的数据库对象对应的复选框。

![A430224_1_En_12_Fig7_HTML.jpg](img/A430224_1_En_12_Fig7_HTML.jpg)

图 12-7. 选择你的数据库对象和设置

本例中我选择了`Tables`。选择后，点击`Finish`按钮。

向导现已完成。必要的引用和一个名为`Sample.edmx`的文件将被添加到你的项目中。

![A430224_1_En_12_Fig8_HTML.jpg](img/A430224_1_En_12_Fig8_HTML.jpg)

图 12-8. 已添加数据库的`edmx`文件

现在你可以与数据库交互了。

清单 12-9 展示了如何使用`Entity Framework`获取所有学生数据：

代码片段

```
//Database object
SchoolDB db = new SchoolDB();
//LINQ query to get students
var students = (from p in db.Students
select p).ToList();
foreach (var student in students)
{
Console.WriteLine("ID is: " + student.StudentID);
Console.WriteLine("Name is: " + student.StudentName);
}
Listing 12-9.
Read data using EF
```

仅此而已！这就是`Entity Framework`的强大之处。除了处理相关对象外，你无需其他任何东西。`SchoolDB`是代表你的数据库的名称。它包含数据库中的所有内容。你可以使用其对象来访问或使用数据库内容，例如访问表等。

清单 12-10 展示了如何使用`EF`向学生表添加记录（新学生）：

代码片段

```
//Database object
SchoolDB db = new SchoolDB();
//Add new Student
Student st = new Student();
st.StudentID = 3;
st.StudentName="Mubashar Rafique";
db.Students.Add(st);
db.SaveChanges();
Console.WriteLine("Student Added!");
Listing 12-10.
Insertion of data using EF
```

这就像在`List`中添加列表项一样简单。`db`是数据库的对象，你可以像`db.Students`一样访问其表，要添加新学生对象，在`db.Students`上调用`Add()`方法，如`db.Students.Add(st);`。这会将`st`学生添加到`Students`中，保存数据库后，新学生将被添加到你的数据库中。

你可以使用`LINQ`执行其他操作，如更新、删除和查找。

清单 12-11 展示了这些功能：

代码片段

```
//Database object
SchoolDB db = new SchoolDB();
//Find specific Studnet by ID (let say id is 2)
var std = (from p in db.Students
where p.StudentID == 2
select p).FirstOrDefault();
if (std != null)//if student is found
{
//Show the record
Console.WriteLine("ID is: " + std.StudentID + " Name is: " +  std.StudentName);
}
if (std != null)//if student is found
{
//update the record.
std.StudentName = "Updated Name";
db.SaveChanges();
}
if (std != null)//if student is found
{
//delete the record
db.Students.Remove(std);
db.SaveChanges();
}
Listing 12-11.
Find, Update, and Delete using EF
```

使用其他层（`Connected`和`Disconnected`）执行这些操作，远不如使用此层方便。对于`SQL`知识不多或对`Connected`或`Disconnected`层感到困扰的开发者来说，使用`EF`与数据库交互是更好的选择。

> **注意**  

> 每一层都有其适用场景，选择使用哪一层取决于具体场景和效率。

## 使用 XML 和 JSON 数据

`XML`和`JSON`主要用于不同应用程序或不同平台之间的网络通信。我们将简要介绍这两种在互联网上传递消息/数据的格式。

### XML 数据

XML（可扩展标记语言）主要用于存储和传输数据。.NET 框架提供了用于处理 XML 的类。这些类位于 `System.Xml.dll` 中。你可以读取 XML 文档，也可以创建它们，并执行编辑和解析等其他操作，还可以将 XML 文档存储在内存或磁盘上。

我们主要使用三个类来处理 XML 数据：

1.  `XmlDocument`：该类将整个 XML 读入内存，并允许你导航和编辑 XML。

2.  `XmlReader`：该类逐个元素地读取 XML，读取当前元素，然后移动到下一个。它只在内存中保存当前元素，而不是保存整个文档或 XML；因此它速度快且内存消耗少。

3.  `XmlWriter`：该类用于创建 XML。它是一种写入 XML 数据的快速方法。

**注意**

`LINQ to XML` 提供了与 XML 数据交互的灵活方式。

例如，我们有一个示例 XML 文件，并希望读取此数据：

```
Hamza Ali
```

清单 12-12 展示了如何使用 `XmlReader` 读取上述 XML：

代码片段

```
string xml = @"

Hamza Ali
";
//将 xml 字符串作为流读取
StringReader sReader = new StringReader(xml);
//读取器需要将 xml 数据作为流（xmlReader 已就绪）
XmlReader xReader = XmlReader.Create(sReader);
while (xReader.Read())//读取整个 xml
{
Console.WriteLine(xReader.Value);
}
清单 12-12.
使用 XmlReader 读取 XML
```

你也可以使用 `XmlDocument` 来读取 XML：

```
//将 xml 字符串作为流读取
StringReader sReader = new StringReader(xml);
XmlDocument doc = new XmlDocument();
doc.Load(sReader);
foreach (XmlNode item in doc.DocumentElement)
{
Console.WriteLine(item.InnerText);
}
```

`DocumentElement` 获取 XML 的根元素。如果你想创建一个 XML 文档，在这种情况下将使用 `XmlWriter`。清单 12-13 展示了如何使用 `XmlWriter` 写入 XML 数据：

代码片段

```
//用于存储 xml 的流
StringWriter stream = new StringWriter();
using (XmlWriter writer = XmlWriter.Create(stream, new XmlWriterSettings() { Indent = true }))//Indent 用于元素之间的间距
{
writer.WriteStartDocument();//开始文档
writer.WriteStartElement("Student");//写入元素 "Student"
writer.WriteAttributeString("ID", "1");//Student 的属性 "ID"，值为 1
writer.WriteElementString("Name", "Hamza Ali"); //Student 内部的 "Name" 元素，内部文本为 "Hamza Ali"
writer.WriteEndElement();
}
Console.WriteLine(stream.ToString());//显示写入的 xml
清单 12-13.
使用 XmlWriter 写入 XML 数据
```

你可以进一步将 `stream` 存储到文件中。

### JSON 数据

JSON 是另一种用于在互联网上传输数据的格式。这些类型的格式（XML 和 JSON）被 Web 服务或 Web API 使用。它比 XML 更轻量级，也更易于人类阅读。你通常使用那些用于以 JSON 格式序列化数据的类。基本上，JSON 数据的使用与第 11 章讨论的 JSON 序列化相同。.NET 提供了一个 `JavaScriptSerializer` 类用于 JSON 数据解析。此外，我们使用 `Newtonsoft.Json` 库来解析 JSON 数据。你可以访问以下链接，了解如何使用 `Newtonsoft.json` 消费 JSON 数据：

[`http://www.newtonsoft.com/json`](http://www.newtonsoft.com/json)

## 使用 Web 服务

Web 服务是从远程位置存储和检索数据的另一种方式。数据可以通过这些服务在不同的应用程序之间传输。

你只需要知道 Web 服务的地址并知道如何调用它。调用背后的实现对其使用者完全隐藏。

.NET 框架提供了开发此类服务的功能。你可以使用 .NET 的 WCF（Windows Communication Foundation）技术以及用于创建 Web 服务（ASMX 服务）的可视化设计类来开发此类服务。（此功能包含在 .NET Framework 3.5 及更低版本中。）这是一种创建 Web 服务的旧方法。

### ASMX Web 服务

使用“用于 Web 服务的可视化设计类”创建 Web 服务主要有两个步骤：

1.  创建 Web 服务

2.  创建代理并消费 Web 服务

#### 创建 Web 服务

以下步骤展示了创建 Web 服务的方法：

**步骤 1：**

打开 VS，通过导航到“Web”创建一个新项目，然后选择 ASP.NET 空 Web 应用程序。随意命名（在此示例中，我将其命名为 `WebServiceInCSharp`），然后单击“确定”按钮（选择的框架应为“.NET Framework 3.5”）。

![A430224_1_En_12_Fig9_HTML.jpg](img/A430224_1_En_12_Fig9_HTML.jpg)

图 12-9. 新建 ASP.NET 空 Web 应用程序项目

**步骤 2：**

创建项目后，右键单击项目 ➤ 添加 ➤ 新建项。选择 Web 服务 (ASMX) 并随意命名（在此示例中，我将其命名为 `SampleService`），然后单击“添加”按钮。

![A430224_1_En_12_Fig10_HTML.jpg](img/A430224_1_En_12_Fig10_HTML.jpg)

图 12-10. 添加 ASMX Web 服务

**步骤 3：**

添加 `SampleService` 后，`SampleService.asmx` 将被添加到你的项目中，这是一个可视化设计类，即你的 Web 服务。它看起来像：

```csharp
namespace WebServiceInCSharp
{
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // 要允许使用 ASP.NET AJAX 从脚本调用此 Web 服务，请取消注释以下行。
    // [System.Web.Script.Services.ScriptService]
    public class SampleService : System.Web.Services.WebService
    {
        [WebMethod]
        public string HelloWorld()
        {
            return "Hello World";
        }
    }
}
```

清单 12-14. ASMX Web 服务类

在这个类中，你可以添加你的逻辑和方法，以便在客户端公开这些方法以供消费此 Web 服务。

**注意**

在 ASMX Web 服务中，服务类由 `WebService` 属性实现，该类的（服务）方法由 `WebMethod` 实现。这些属性对于公开服务是必需的，否则该服务（如果缺少 `WebService` 属性）将不会暴露给客户端；并且如果类由 `WebService` 属性实现，其方法（如果未由 `WebMethod` 属性实现）也不会暴露给客户端。服务暴露给客户端意味着方法原型暴露给客户端使用，但其实现保持隐藏。

你的服务已准备好供客户端使用。接下来的步骤是可选的。（按照以下步骤在浏览器中测试你创建的服务。）

**步骤 1：**

我还在 `SampleService.asmx` 文件中（在 `HelloWorld` 方法下的 `SampleService` 类中）添加了另外两个函数，例如：

```csharp
[WebMethod]
public int Add(int a, int b)
{
    return a + b;
}
[WebMethod]
public int Subtract(int a, int b)
{
    return a - b;
}
```

要测试此服务，请右键单击 `SampleService.asmx` ➤ 在浏览器中查看。

你服务中编写的方法列表会列在你面前。该视图可以让你像客户端一样使用它（它基本上公开了 Web 服务的方法）。

![A430224_1_En_12_Fig11_HTML.jpg](img/A430224_1_En_12_Fig11_HTML.jpg)

图 12-11. 服务公开的方法列表

**步骤 2：**

单击其中任何一个来测试该方法。（单击 Add。）

![A430224_1_En_12_Fig12_HTML.jpg](img/A430224_1_En_12_Fig12_HTML.jpg)

图 12-12. 调用服务的 Add 方法

正如你从代码中看到的，`Add()` 方法接受两个名为 `a` 和 `b` 的参数并返回一个结果。这里也是如此。

**步骤 3：**

调用该方法后，结果将以 XML 形式查看，如前所述，XML 和 JSON 用于通过网络传输数据，并且主要由 Web 服务或 Web API 使用。

![A430224_1_En_12_Fig13_HTML.jpg](img/A430224_1_En_12_Fig13_HTML.jpg)

图 12-13. Add 方法的 XML 格式响应

以上就是创建和测试已创建的 Web 服务的步骤。

#### 创建代理并使用服务

创建代理非常重要，因为它会在客户端应用程序中注册，并允许将 Web 服务的方法作为客户端本地的本地方法来使用。

为此，您必须遵循以下步骤：

**步骤 1：**

在您的解决方案中创建另一个项目（C# 控制台项目），并为其任意命名。右键单击“引用”➤ “添加服务引用”。点击“发现”按钮，它将获取您解决方案中的 Web 服务。您可以为要使用的 Web 服务提供任何地址（外部地址）。

![A430224_1_En_12_Fig14_HTML.jpg](img/A430224_1_En_12_Fig14_HTML.jpg)

图 12-14. 向客户端项目添加服务引用

您可以更改已发现 Web 服务的命名空间。（我将其命名为 `MyService`，稍后将在代码中使用。）

**步骤 2：**

点击“确定”按钮后，会添加一个包含必要 DLL 的“服务引用”文件夹。现在，在您的代码文件（Program 文件）中，只需编写以下代码片段：

```csharp
//创建服务的代理以使用其方法
MyService.SampleServiceSoapClient proxy = new MyService.SampleServiceSoapClient();
int addResult = proxy.Add(5, 10);
int subtractResult = proxy.Subtract(100, 40);
Console.WriteLine("加法结果是: " + addResult);
Console.WriteLine("减法结果是: " + subtractResult);
```

清单 12-15. 创建代理以使用 Web 服务

`MyService` 是在此项目中添加 `SampleService` 时添加的命名空间。您可以使用已编写的类（上述代码中）创建代理。

当服务发生更改时，您只需更新对该服务的引用即可。这可以通过展开客户端项目中的“服务引用”文件夹来完成。右键单击您的服务，然后点击“更新服务引用”。

**注意**

您的服务类是 `SampleService`，但在创建代理时，您必须在类名后加上 `SoapClient`（后缀），即 `SampleServiceSoapClient`。如果服务类名是 `MyService`，则代理类将是 `MyServiceSoapClient`。

### WCF Web 服务

根据 MSDN 的说法：

> Windows Communication Foundation (WCF) 是一个用于构建面向服务应用程序的框架。使用 WCF，您可以将数据作为异步消息从一个服务端点发送到另一个服务端点。服务端点可以是 IIS 托管的持续可用服务的一部分，也可以是应用程序中托管的服务。

现代 Web 服务正在使用 WCF 创建。您可以通过以下链接遵循简单的 WCF 入门指南：

[`https://msdn.microsoft.com/zh-cn/library/ms734712(v=vs.110).aspx`](https://msdn.microsoft.com/zh-cn/library/ms734712(v=vs.110).aspx)

**注意**

在 WCF Web 服务中，服务类由 `ServiceContract` 属性（类似于 ASMX 中的 `WebService`）实现，其方法由 `OperationContract`（类似于 ASMX 中的 `WebMethod`）实现。

### WCF Web 服务与 ASMX Web 服务对比

表 1-1. WCF 与 ASMX Web 服务对比

| WCF 服务 | ASMX 服务 |
| --- | --- |
| 1. WCF 服务可以托管在 IIS、WAS、控制台、WCF 提供的主机中 | 1. ASMX 服务只能托管在 IIS 中。 |
| 2. 它支持多种通信协议，例如 HTTP、TCP、MSMQ 和 NamedPipes。 | 2. 它仅支持 HTTP。 |
| 3. 它使用 `DataContractSerializer`。 | 3. 它使用 `XmlSerializer`。 |

## 总结

1. ADO.NET 是一组用于与数据库交互的面向对象库。

2. 在连接层中，您连接到数据库作为数据源，并通过编写 SQL 来执行查询。这些查询由 ADO.NET 使用，并转发到您选择的数据库。

3. 在断开连接层中，您通常使用 `DataSets` 和 `DataTables`，它们在内存中复制关系数据库的结构。`DataSet` 是对已连接数据库执行查询的结果。

4. Entity Framework 是 ADO.NET 的对象关系映射框架。

5. Web 服务是 Internet 上可用的虚拟软件，客户端使用它来在标准化的 XML 或 JSON 消息系统中公开其服务。

6. ASMX Web 服务是一个可视化设计的类（服务），可在 .NET Framework 3.5 中创建。

7. WCF Web 服务是 ASMX Web 服务的演进，现代服务正在通过 .NET Framework 使用 WCF 进行开发。

## 代码挑战

### 挑战 1：创建 ASMX Web 服务

创建一个包含一个表（Student）的 School 数据库，该表包含必填字段（StudentID 作为主键和 StudentName）。创建一个名为 `SchoolService` 的 Web 服务，并包含 ADO.NET 以实现数据库交互。该服务应包含两个方法，用于添加和读取所有学生（学生应以 JSON 格式返回给客户端）。创建一个控制台项目（客户端），该项目公开此服务并使用服务中编写的方法。

[提示] 创建一个名为 `SchoolService` 的 Asp.NET 空 Web 项目，然后添加一个名为 `SchoolWebService` 的 ASMX Web 服务。编写用于添加学生的 `Add()` 方法和用于读取所有学生的 `ReadAll()` 方法。将 ADO.NET 组件添加到此项目中，以将服务与数据库连接。创建另一个类（可序列化），以便数据可以以序列化形式发送。如果不使数据可序列化，则无法将其发送回客户端。

## 实践考试题

### 问题 1

您想从 Microsoft Access 2013 中检索数据，并且该数据应为只读。您应该使用哪个类？

1. `SqlDataAdapter`

2. `DbDataAdapter`

3. `OleDbDataReader`

4. `SqlDataReader`

### 问题 2

假设您创建了名为 `SampleService` 的 ASMX Web 服务。您将使用哪个类来为此服务创建代理？

1. `SampleServiceSoapClient`

2. `SampleService`

3. `SampleServiceClient`

4. `SampleServiceSoapProxy`

### 问题 3

选择用于插入查询的正确代码片段（选择 C# 代码片段，语法正确）：

```
A) SqlConnection con=new SqlConnection(“连接字符串”);
SqlCommand cmd=new SqlCommand(insertQuery,con);
Con.open();
Cmd.ExecuteNonQuery();
Con.close();
B) Using(SqlConnection con=new SqlConnection(“连接字符串”))
{
SqlCommand cmd=new SqlCommand(insertQuery,con);
Cmd.ExecuteNonQuery();
}
C) SqlConnection con=new SqlConnection(“连接字符串”);
Using( SqlCommand cmd=new SqlCommand(insertQuery,con))
{
Con.open();
Cmd.ExecuteNonQuery();
}
D) Using(SqlConnection con=new SqlConnection(“连接字符串”))
{
SqlCommand cmd=new SqlCommand(insertQuery,con);
Con.Open();
Cmd.ExecuteNonQuery();
}
```

### 答案

1. C

2. A

3. A, D