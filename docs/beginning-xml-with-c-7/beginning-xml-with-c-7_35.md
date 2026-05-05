# 理解 DataSet 与 DataAdapter

`DataSet` 和 `SqlDataAdapter` 这两个类共同提供了一种在离线模式下处理数据库数据的方式。`DataSet` 对象是完全离线的，甚至可以手动创建。`SqlDataAdapter` 类负责用数据库中的数据填充 `DataSet`，随后将对 `DataSet` 所做的更改传播回数据库。在接下来的章节中，你将学习 `DataSet` 和 `DataAdapter` 的架构，以及如何使用它们。

## 理解 DataSet

`DataSet` 是一个用于离线存储查询结果以便进一步处理的对象，可以看作是数据库在内存中的表示。`DataSet` 由一个或多个 `DataTable` 对象组成，而这些 `DataTable` 对象又由 `DataRow` 对象的集合构成。图 7-3 完整展示了 `DataSet` 的内部结构。

![A160895_2_En_7_Fig3_HTML.jpg](img/A160895_2_En_7_Fig3_HTML.jpg)

图 7-3. DataSet 架构

如图所示，`DataSet` 有两个主要的集合：

- `Tables` 集合通过 `Tables` 属性公开，由一个 `DataTableCollection` 对象组成，该对象可以包含零个或多个 `DataTable` 对象。每个 `DataTable` 代表来自底层数据源的一组数据。
- `Relations` 集合通过 `Relations` 属性公开，由一个 `DataRelationCollection` 对象组成。`DataRelationCollection` 对象又包含零个或多个 `DataRelation` 对象。每个 `DataRelation` 对象代表两个 `DataTable` 对象之间的父子关系。

如前所述，`DataTable` 是一组数据，由行和列组成。`DataTable` 类具有以下三个重要的集合：

- `Columns` 集合通过 `Columns` 属性公开，是 `DataColumnCollection` 类的一个实例。它包含零个或多个 `DataColumn` 对象。每个 `DataColumn` 对象代表 `DataTable` 的一列或一个字段，类似于数据库中的列。这些列定义了 `DataTable` 的结构。
- `Rows` 集合通过 `Rows` 属性公开，是 `DataRowCollection` 类的一个实例。它包含零个或多个 `DataRow` 对象。每个 `DataRow` 类似于数据库中的一条记录，包含 `DataTable` 的实际数据。
- 就像数据库表一样，`DataTable` 也可以有约束，例如唯一键约束和外键约束。`Constraints` 集合通过 `Constraints` 属性公开，是 `ConstraintCollection` 类的一个实例。它可以包含零个或多个 `UniqueConstraint` 或 `ForeignKeyConstraint` 类的实例。

除了上述类之外，还有一个名为 `DataView` 的特殊对象，它基于 `DataTable`。顾名思义，`DataView` 用于通过对 `DataTable` 中的数据进行排序和过滤来呈现不同的数据视图。请注意，`DataView` 不能独立存在，它始终基于一个 `DataTable`。

通常，你会用来自数据源（例如 SQL Server 数据库）的数据填充 `DataSet`。然而，`DataSet` 是完全离线的。前面解释的大多数 `DataSet` 对象都可以独立创建，无需与任何数据源交互。这意味着你甚至可以在不连接任何数据源的情况下，以编程方式创建 `DataSet`。例如，你可能希望将逗号分隔的字符串数据列表导入到数据库表中。在这种情况下，你可以以编程方式创建 `DataSet` 和 `DataTable` 对象并填充数据。之后，你可以将这些数据保存到数据库表中。

## 理解 DataAdapter

`DataAdapter` 是底层数据源和 `DataSet` 之间的桥梁。当你想要执行以下任何操作时，`DataAdapter` 就会发挥作用：

- 用数据库数据填充 `DataSet`
- 在通过添加、删除或更新 `DataRow` 对象修改 `DataSet` 后，更新数据源

在查看如何填充 `DataSet` 和更新数据源的示例之前，你需要了解 `DataAdapter` 的架构。请看图 7-4。

![A160895_2_En_7_Fig4_HTML.jpg](img/A160895_2_En_7_Fig4_HTML.jpg)

图 7-4. DataAdapter 架构

如图 7-4 所示，`DataAdapter` 使用四个 `Command` 对象来执行 `SELECT`、`INSERT`、`UPDATE` 和 `DELETE` 查询。每个命令分别由 `DataAdapter` 的 `SelectCommand`、`InsertCommand`、`UpdateCommand` 和 `DeleteCommand` 属性表示。请注意，这些 `Command` 对象与你之前在连接数据访问中看到的相同。但是，每个对象都被分配了从数据源中选择、插入、更新和删除记录的特定任务。与标准的 `Command` 对象一样，这些 `command` 对象的 `CommandText` 属性可以是任何有效的 SQL 查询或存储过程。

`DataAdapter` 提供了 `Fill()` 方法，该方法使用由 `SelectCommand` 属性指定的 `Command` 对象来填充 `DataSet`。如果你更改了通过上述方法填充的 `DataSet`，并希望将更改传播回底层数据源，则需要将其他属性（`InsertCommand`、`UpdateCommand` 等）设置为有效的 `Command` 实例。`DataAdapter` 提供了另一个名为 `Update()` 的方法，该方法使用由 `InsertCommand`、`UpdateCommand` 和 `DeleteCommand` 属性指定的 `Command` 对象，将更改从 `DataSet` 带回到底层数据源。

## 使用 DataSet 和 DataAdapter

为了理解如何使用 `DataSet` 和 `DataAdapter` 来操作数据，你将创建一个如图 7-5 所示的应用程序。

![A160895_2_En_7_Fig5_HTML.jpg](img/A160895_2_En_7_Fig5_HTML.jpg)

图 7-5. 演示 DataSet 功能的应用程序

该应用程序是一个典型的数据录入界面。组合框显示所有员工 ID 的列表。选择员工 ID 后，该员工的详细信息（名字、姓氏、家庭电话和备注）将显示在文本框中。插入、更新和删除按钮分别执行相应的操作。所有操作——`INSERT`、`UPDATE` 和 `DELETE`——都在 `DataSet` 上执行，而不是针对实际的数据库表。完成所有操作后，你可以单击“保存”按钮，将所有这些更改应用到实际数据库中。该应用程序使用 Northwind 数据库的 `Employees` 表。

现在，让我们逐步剖析该应用程序，看看 `DataSet` 和 `DataAdapter` 是如何被使用的。

### 填充 DataSet

如果你查看上述应用程序的源代码，会发现有几个变量是在窗体级别声明的。声明如代码清单 7-3 所示。

```
string strConn = @"data source=.\sqlexpress;initial catalog=northwind; ➥
integrated security=true";
DataSet ds = new DataSet();
SqlDataAdapter da = new SqlDataAdapter();
SqlConnection cnn;
```

代码清单 7-3. 窗体级变量

`strConn` 字符串变量存储数据库连接字符串，该字符串使用本地安装的 SQL Server Express（如 `data source` 属性所示）。然后声明了 `DataSet`、`SqlDataAdapter` 和 `SqlConnection` 类型的变量。在声明这些变量之前，必须确保已导入 `System.Data` 和 `System.Data.SqlClient` 命名空间。

窗体的 `Form_Load` 事件处理程序包含代码清单 7-4 中所示的代码。


```csharp
private void Form1_Load(object sender, EventArgs e)
{
    cnn = new SqlConnection(strConn);
    SqlCommand cmdEmployees = new SqlCommand();
    cmdEmployees.CommandText = "SELECT * FROM employees";
    cmdEmployees.Connection = cnn;
    da.SelectCommand = cmdEmployees;
    da.Fill(ds, "Employees");
    FillEmployees();
}
```
*列表 7-4. 填充 DataSet*

该代码创建了一个 `SqlCommand` 对象，并将其 `CommandText` 属性设置为从 `Employees` 表中获取所有记录。`Connection` 属性被设置为之前创建的 `SqlConnection` 对象。刚创建的 `SqlCommand` 对象被赋值给 `SqlDataAdapter` 实例的 `SelectCommand` 属性。`SelectCommand` 属性决定了稍后要填充到 `DataSet` 中的记录。

接下来，调用了 `SqlDataAdapter` 的 `Fill()` 方法。它接受两个参数：要填充的 `DataSet` 和结果 `DataTable` 的名称。请注意，代码既没有打开连接也没有关闭连接。这是因为 `SqlDataAdapter` 类在内部为我们处理了这些操作。最后，调用了辅助方法 `FillEmployees()`，并用员工 ID 列表填充了组合框。`FillEmployees()` 方法将在后面讨论。

> **注意**  
> 只有当连接是由 `SqlDataAdapter` 自身打开时，`SqlDataAdapter` 类才会自动为我们关闭连接。如果在调用 `Fill()` 方法之前连接已经打开，`SqlDataAdapter` 将不会自动关闭它。

## 从 DataSet 访问数据

当您从组合框中选择一个员工 ID 时，员工详细信息应显示在其他文本框中。相关代码编写在组合框的 `SelectedIndexChanged` 事件中，如列表 7-5 所示。

```csharp
private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    string id = comboBox1.SelectedItem.ToString();
    DataRow[] rows = ds.Tables["Employees"].Select($"EmployeeID={id}");
    textBox1.Text = rows[0]["firstname"].ToString();
    textBox2.Text = rows[0]["lastname"].ToString();
    textBox3.Text = rows[0]["homephone"].ToString();
    textBox4.Text = rows[0]["notes"].ToString();
}
```
*列表 7-5. 从 DataSet 访问数据*

该代码首先将选中的员工 ID 存储在一个字符串变量中。为了从 `DataSet` 中找到对应的员工记录，我们使用了 `DataTable` 的 `Select()` 方法，该方法接受选择条件并返回一个匹配这些条件的 `DataRow` 对象数组。在我们的示例中，我们需要选择 `EmployeeID` 列值与组合框中选中的值相匹配的员工。`EmployeeID` 是 `Employees` 表的主键列，因此我们知道它只会返回一个 `DataRow`。可以使用典型的数组表示法来访问 `DataRow`。请注意如何使用列名来访问各个列的值。您也可以使用列索引来代替列名。各个列的值会显示在相应的文本框中。

## 添加新行

在输入要添加的新员工详细信息并单击“插入”按钮后，新行将被添加到基础 `DataTable` 中。实现此功能的代码如列表 7-6 所示。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    DataRow row = ds.Tables["Employees"].NewRow();
    row["employeeid"] = comboBox1.Text;
    row["firstname"] = textBox1.Text;
    row["lastname"] = textBox2.Text;
    row["homephone"] = textBox3.Text;
    row["notes"] = textBox4.Text;
    ds.Tables["Employees"].Rows.Add(row);
    FillEmployees();
}
```
*列表 7-6. 添加新的 DataRow*

该代码通过在 `Employees DataTable` 上调用 `NewRow()` 方法创建了一个新的 `DataRow`。`NewRow()` 方法在内存中创建一个新的独立行，其架构与基础 `DataTable` 匹配。然后，为 `DataRow` 的各个列值赋值。新创建的行还不是 `DataTable` 的一部分，因此要将其添加到 `DataTable` 中，需要调用 `Rows` 集合的 `Add()` 方法。最后，重新填充组合框，以便显示新添加的员工 ID。

## 更新现有行

要更新现有行，必须首先找到它，然后更新列值。要查找特定行，可以使用我们之前使用的同一个 `Select()` 方法。如列表 7-7 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    if (comboBox1.SelectedItem == null)
    {
        MessageBox.Show("请选择员工 ID！");
        return;
    }
    string id = comboBox1.SelectedItem.ToString();
    DataRow[] rows = ds.Tables["Employees"].Select($"EmployeeID={id}");
    rows[0].BeginEdit();
    rows[0]["firstname"] = textBox1.Text;
    rows[0]["lastname"] = textBox2.Text;
    rows[0]["homephone"] = textBox3.Text;
    rows[0]["notes"] = textBox4.Text;
    rows[0].EndEdit();
}
```
*列表 7-7. 更新 DataRow*

该代码通过使用 `DataTable` 的 `Select()` 方法选择要更新的员工记录。`DataRow` 类的 `BeginEdit()` 方法使该行进入编辑模式。然后对列值进行赋值。最后，调用 `DataRow` 类的 `EndEdit()` 方法。这将把更改保存到基础 `DataTable` 中。

## 删除行

要删除一行，必须首先定位它，然后对其调用 `Delete()` 方法。如列表 7-8 所示。

```csharp
private void button3_Click(object sender, EventArgs e)
{
    if (comboBox1.SelectedItem == null)
    {
        MessageBox.Show("请选择员工 ID！");
        return;
    }
    string id = comboBox1.SelectedItem.ToString();
    DataRow[] rows = ds.Tables["Employees"].Select($"EmployeeID={id}");
    rows[0].Delete();
    FillEmployees();
}
```
*列表 7-8. 删除 DataRow*

该代码通过使用 `DataTable` 类的 `Select()` 方法检索要删除的行。`DataRow` 类的 `Delete()` 方法将基础行标记为删除。最后，重新填充组合框，以便已删除的员工 ID 不再显示。

## 使用 DataRow 状态

在前面的章节中，您对 `DataTable` 中的 `DataRow` 对象执行了插入、更新和删除操作。每当您对 `DataRow` 执行这些操作（插入、更新或删除）中的任何一个时，其 `RowState` 属性都会自动受到影响。`RowState` 属性是 `DataRowState` 类型的枚举，指示 `DataRow` 的状态。表 7-1 显示了 `DataRowState` 枚举的各种可能值。

**表 7-1. DataRowState 枚举**

| RowState 设置 | 描述 |
| --- | --- |
| `Unchanged` | 自该行放入 `DataSet` 以来未发生更改。 |
| `Added` | 该行是新添加到 `DataTable` 中的。 |
| `Modified` | 该行已被更改。 |
| `Deleted` | 该行已从 `DataTable` 中删除。 |
| `Detached` | 该行已创建但尚未附加到 `DataTable`。 |

辅助函数 `FillEmployees()` 使用了 `RowState` 属性，如列表 7-9 所示。

```csharp
private void FillEmployees()
{
    comboBox1.Items.Clear();
    foreach (DataRow row in ds.Tables["Employees"].Rows)
    {
        if (row.RowState != DataRowState.Deleted)
        {
            comboBox1.Items.Add(row["EmployeeID"].ToString());
        }
    }
}
```
*列表 7-9. 使用 RowState 属性*
```


`FillEmployees()`方法简单地遍历`Employees DataTable`中的每一行`DataRow`，并将`EmployeeID`添加到组合框中。请注意标记为**粗体**的代码。在向组合框添加任何值之前，代码会检查该行的`RowState`是否为`Deleted`。只有`RowState`不是`Deleted`的行才会被添加到组合框中。

## 将更改保存到数据库

到目前为止，我们所做的所有更改都只保存在`DataSet`中；它们尚未提交回数据库。您可以通过对记录进行一些更改，然后在不单击“保存”按钮的情况下关闭应用程序来测试这一点。您将观察到更改丢失了。“保存”按钮的`Click`事件处理程序包含将更改从`DataSet`传播回数据库的代码。清单 7-10 展示了此代码。

```
private void button4_Click(object sender, EventArgs e)
{
SqlCommand cmdInsert = new SqlCommand();
SqlCommand cmdUpdate = new SqlCommand();
SqlCommand cmdDelete = new SqlCommand();
cmdInsert.Connection = cnn;
cmdUpdate.Connection = cnn;
cmdDelete.Connection = cnn;
cmdInsert.CommandText =
"INSERT INTO employees(firstname,lastname,homephone,notes)
VALUES(@fname,@lname,@phone,@notes)";
cmdUpdate.CommandText =
"UPDATE employees SET firstname=@fname,lastname=@lname,homephone=@phone
WHERE employeeid=@empid";
cmdDelete.CommandText = "DELETE FROM employees WHERE employeeid=@empid";
SqlParameter[] pInsert = new SqlParameter[4];
pInsert[0] = new SqlParameter("@fname", SqlDbType.VarChar);
pInsert[0].SourceColumn = "firstname";
pInsert[1] = new SqlParameter("@lname", SqlDbType.VarChar);
pInsert[1].SourceColumn = "lastname";
pInsert[2] = new SqlParameter("@phone", SqlDbType.VarChar);
pInsert[2].SourceColumn = "homephone";
pInsert[3] = new SqlParameter("@notes", SqlDbType.VarChar);
pInsert[3].SourceColumn = "notes";
foreach (SqlParameter p in pInsert)
{
cmdInsert.Parameters.Add(p);
}
SqlParameter[] pUpdate = new SqlParameter[5];
pUpdate[0] = new SqlParameter("@fname", SqlDbType.VarChar);
pUpdate[0].SourceColumn = "firstname";
pUpdate[1] = new SqlParameter("@lname", SqlDbType.VarChar);
pUpdate[1].SourceColumn = "lastname";
pUpdate[2] = new SqlParameter("@phone", SqlDbType.VarChar);
pUpdate[2].SourceColumn = "homephone";
pUpdate[3] = new SqlParameter("@notes", SqlDbType.VarChar);
pUpdate[3].SourceColumn = "notes";
pUpdate[4] = new SqlParameter("@empid", SqlDbType.VarChar);
pUpdate[4].SourceColumn = "employeeid";
foreach (SqlParameter p in pUpdate)
{
cmdUpdate.Parameters.Add(p);
}
SqlParameter[] pDelete = new SqlParameter[1];
pDelete[0] = new SqlParameter("@empid", SqlDbType.VarChar);
pDelete[0].SourceColumn = "employeeid";
foreach (SqlParameter p in pDelete)
{
cmdDelete.Parameters.Add(p);
}
da.InsertCommand = cmdInsert;
da.UpdateCommand = cmdUpdate;
da.DeleteCommand = cmdDelete;
da.Update(ds,"Employees");
ds.AcceptChanges();
}
清单 7-10.
将 DataSet 更改保存到数据库
```

该代码创建了三个`SqlCommand`对象，分别用于`INSERT`、`UPDATE`和`DELETE`操作。这些`SqlCommand`对象的`Connection`属性被设置为最初在顶部声明的同一个`SqlConnection`对象。每个`SqlCommand`的`CommandText`属性被设置为相应的 SQL 语句。请注意使用`@`字符来表示参数。对于这些参数占位符中的每一个，都需要创建一个`SqlParameter`对象。这是通过声明三个`SqlParameter`对象数组来完成的：`pInsert`、`pUpdate`和`pDelete`。

然后，通过在`SqlParameter`类的构造函数中传递参数名称和参数数据类型，将每个数组元素实例化为一个`SqlParameter`对象。`SqlParameter`的`SourceColumn`属性指定了将为该参数提供值的`DataColumn`的名称。来自相应数组的所有参数都被添加到各自`SqlCommand`对象的`Parameters`集合中。这三个`SqlCommand`对象被分配给我们在顶部声明的`SqlDataAdapter`实例的`InsertCommand`、`UpdateCommand`和`DeleteCommand`属性。

然后调用`SqlDataAdapter`类的`Update()`方法，该方法将所有更改（插入、更新和删除）从`DataSet`带回数据库。`Update()`方法接受两个参数：要更新的`DataSet`，以及要更新的`DataSet`中`DataTable`的名称。将更改保存到底层数据库后，所有`DataRow`对象的`RowState`属性必须变为`Unchanged`。这是通过调用`DataSet`类的`AcceptChanges()`方法来完成的。

就是这样！您现在可以运行应用程序并测试其预期功能。

## 将 DataSet 内容保存为 XML

`DataSet`类的强大功能之一是您可以将其序列化为 XML 格式，这意味着关系数据可以保存为 XML 格式。此功能在脱机模式下工作以及将数据传输到异构系统时非常有用。

`DataSet`类的`WriteXml()`方法将`DataSet`的内容以 XML 格式写入流或物理文件。您还可以选择添加架构信息。为了说明`WriteXml()`的用法，您需要创建一个如图 7-6 所示的应用程序。

![A160895_2_En_7_Fig6_HTML.jpg](img/A160895_2_En_7_Fig6_HTML.jpg)

图 7-6.
将 DataSet 内容写入 XML 文件的应用程序

该应用程序包含一个用于指定输出 XML 文件路径的文本框。前两个单选按钮指定是否包含架构信息。最后一个单选按钮指定是否要将原始值和当前值都写入文件。如果选择此单选按钮，则原始值和当前值的 DiffGram 将被写入文件。

> **注意**
> DiffGram 是一种特殊的 XML 格式，用于存储原始行值和当前行值。SQL Server 2000 引入了通过 UpdateGram 更新数据库的功能。DiffGram 是 UpdateGram 的一个子集。

如果选中，复选框将在浏览器中打开保存的 XML 文件。“保存”按钮实际将`DataSet`写入指定的文件。“保存”按钮的`Click`事件处理程序包含清单 7-11 中所示的代码。

```
private void button1_Click(object sender, EventArgs e)
{
DataSet ds = new DataSet();
SqlDataAdapter da =
new SqlDataAdapter("SELECT employeeid,firstname,lastname,homephone,notes
FROM employees",
@"data source=.\sqlexpress;initial catalog=northwind;
integrated security=true");
da.Fill(ds, "employees");
if (radioButton1.Checked)
{
ds.WriteXml(textBox1.Text, XmlWriteMode.IgnoreSchema);
}
if (radioButton2.Checked)
{
ds.WriteXml(textBox1.Text, XmlWriteMode.WriteSchema);
}
if (radioButton3.Checked)
{
foreach (DataRow row in ds.Tables[0].Rows)
{
row.SetModified();
}
ds.WriteXml(textBox1.Text, XmlWriteMode.DiffGram);
}
if (checkBox1.Checked)
{
Process.Start(textBox1.Text);
}
}
清单 7-11.
使用 WriteXml() 方法
```

该代码创建了一个新的`DataSet`和一个`SqlDataAdapter`。`SqlDataAdapter`构造函数的一个重载接受`SELECT`查询和数据库连接字符串，我们使用的正是这个重载。然后通过使用`DataAdapter`的`Fill()`方法来填充`DataSet`。`DataTable`的名称被指定为`employees`。



随后，一系列 `if` 条件检查单选按钮的状态。在每个 `if` 条件中，都会调用 `DataSet` 类的 `WriteXml()` 方法，该方法将 `DataSet` 的内容写入指定的流或磁盘文件。请注意，尽管每个 `if` 条件都调用了 `WriteXml()`，但第二个参数——`XmlWriteMode`——在每种情况下都不同。

`XmlWriteMode` 枚举控制两件事。首先，它指定是否将架构信息与 XML 内容一起写入。其次，它决定输出的 XML 数据是仅包含当前值，还是同时包含原始值和当前值。正如你在前面的示例中看到的，后一种格式称为 DiffGram。`XmlWriteMode` 枚举的三个可能值如表 7-2 所示。

表 7-2. XmlWriteMode 值

| 值 | 描述 |
| --- | --- |
| `IgnoreSchema` | 将 `DataSet` 的内容作为 XML 数据写入。不写入 XSD 架构信息。 |
| `WriteSchema` | 将 `DataSet` 的内容作为 XML 数据写入。同时，将 XSD 架构信息与数据一起写入。 |
| `DiffGram` | 将 `DataSet` 的内容作为 DiffGram XML 标记写入。DiffGram 存储当前列值和原始列值。 |

请注意 `radioButton3` 的 `if` 条件。因为我们没有对 `DataSet` 本身进行任何更改，所以代码特意将每一行标记为已修改。这是通过使用 `DataRow` 类的 `SetModified()` 方法完成的。这样，我们将能够看到 DiffGram 格式如何存储旧值和新值。

最后，保存的 XML 文件通过使用 `Process` 类的 `Start()` 方法在浏览器中打开。图 7-7 显示了在不保存任何架构信息的情况下运行应用程序的示例。类似地，图 7-8 和图 7-9 分别显示了包含架构信息和 DiffGram 的输出 XML 文件。

![A160895_2_En_7_Fig9_HTML.jpg](img/A160895_2_En_7_Fig9_HTML.jpg)

图 7-9. 以 DiffGram 格式将 DataSet 写入 XML

![A160895_2_En_7_Fig8_HTML.jpg](img/A160895_2_En_7_Fig8_HTML.jpg)

图 7-8. 将 DataSet 与架构信息一起写入 XML

![A160895_2_En_7_Fig7_HTML.jpg](img/A160895_2_En_7_Fig7_HTML.jpg)

图 7-7. 将 DataSet 写入 XML（不含架构信息）

请注意图 7-8 中架构信息是如何发出的。同时，仔细检查图 7-9。此 XML 输出采用 DiffGram 格式。看看 `<diffgr:before>` 部分如何存储 `DataRows` 的原始值，而当前值则显示在顶部。

## 仅保存架构

`WriteXml()` 方法写入数据，并可选择写入 XSD 架构信息。如果你只需要提取架构信息而不需要数据本身，该怎么办？`WriteXmlSchema()` 方法通过仅写入 `DataSet` 的架构而不写入数据来完成此任务。为了说明 `WriteXmlSchema()` 的用法，你可以修改前面的应用程序以包含一个额外的单选按钮。应用程序的新界面如图 7-10 所示。

![A160895_2_En_7_Fig10_HTML.jpg](img/A160895_2_En_7_Fig10_HTML.jpg)

图 7-10. 用于说明 `WriteXmlSchema()` 方法的应用程序

如果你选择新添加的标题为“仅保存架构”的单选按钮，则只会保存 `DataSet` 的架构。代码清单 7-12 显示了修改后的代码版本。

```
private void button1_Click(object sender, EventArgs e)
{
DataSet ds = new DataSet();
SqlDataAdapter da =
new SqlDataAdapter("SELECT employeeid,firstname,lastname,homephone,notes
FROM employees",
@"data source=.\sqlexpress;initial catalog=northwind;
integrated security=true");
da.Fill(ds, "employees");
if (radioButton1.Checked)
{
ds.WriteXml(textBox1.Text, XmlWriteMode.IgnoreSchema);
}
if (radioButton2.Checked)
{
ds.WriteXml(textBox1.Text, XmlWriteMode.WriteSchema);
}
if (radioButton3.Checked)
{
foreach (DataRow row in ds.Tables[0].Rows)
{
row.SetModified();
}
ds.WriteXml(textBox1.Text, XmlWriteMode.DiffGram);
}
if (radioButton4.Checked)
{
ds.WriteXmlSchema(textBox1.Text);
}
if (checkBox1.Checked)
{
Process.Start(textBox1.Text);
}
}
代码清单 7-12. 使用 WriteXmlSchema() 方法
```

请注意以粗体标记的代码。该代码通过传递将存储架构信息的文件来调用 `WriteXmlSchema()` 方法。你将观察到，通过此方法获得的架构与通过 `WriteXml()` 方法并使用 `XmlWriteMode.WriteSchema` 获得的架构相同。但是，没有数据被写入文件。

## 将 DataSet 内容提取为 XML 字符串

`WriteXml()` 和 `WriteXmlSchema()` 方法分别将 XML 数据和架构写入流或文件。有时你可能希望将 XML 数据和架构作为字符串获取，而不是写入文件。这可以通过两种方法实现：

*   `GetXml()` 方法仅以字符串形式返回 `DataSet` 的 XML 格式内容。不返回架构信息。
*   类似地，`GetXmlSchema()` 方法以字符串形式返回 `DataSet` 的 XML 架构。由于这些方法返回字符串，因此它们比 `WriteXml()` 和 `WriteXmlSchema()` 产生更多的开销。

## 将 XML 数据读入 DataSet

在前面的章节中，你学习了如何将 `DataSet` 内容序列化为 XML 数据。有时你可能需要执行相反的操作——也就是说，你可能需要将 XML 数据读入 `DataSet` 并进一步处理它。`DataSet` 类的 `ReadXml()` 方法是我们已经讨论过的 `WriteXml()` 方法的对应方法，它允许你将 XML 数据读入 `DataSet`。

**注意**

在以下示例中，你将经常需要包含架构和数据的 XML 文件。建议你运行前面的示例（图 7-10）并将生成的 XML 文件保存到磁盘上以备后用。

为了说明 `ReadXml()` 的用法，你需要开发一个如图 7-11 所示的应用程序。

![A160895_2_En_7_Fig11_HTML.jpg](img/A160895_2_En_7_Fig11_HTML.jpg)

图 7-11. 将 XML 数据读入 DataSet 的应用程序

该应用程序包含一个用于接受源 XML 文件路径的文本框。还有一组单选按钮，用于控制 `DataSet` 将如何读取 XML 文档。“读取”按钮触发读取操作。代码清单 7-13 显示了将 XML 数据读入 `DataSet` 的完整代码。

```
private void button1_Click(object sender, EventArgs e)
{
DataSet ds = new DataSet();
XmlReadMode mode=XmlReadMode.Auto;
if (radioButton1.Checked)
{
mode = XmlReadMode.Auto;
}
if (radioButton2.Checked)
{
mode = XmlReadMode.DiffGram;
}
if (radioButton3.Checked)
{
mode = XmlReadMode.Fragment;
}
if (radioButton4.Checked)
{
mode = XmlReadMode.IgnoreSchema;
}
if (radioButton5.Checked)
{
mode = XmlReadMode.InferSchema;
}
if (radioButton6.Checked)
{
mode = XmlReadMode.ReadSchema;
}
ds.ReadXml(textBox1.Text, mode);
MessageBox.Show("XML file read successfully!");
}
代码清单 7-13. 使用 ReadXml() 方法
```



```markdown
该代码创建了一个新的 `DataSet` 对象，然后声明了一个枚举类型 `XmlReadMode` 的变量。此枚举在决定如何将 XML 数据加载到 `DataSet` 中起着重要作用。你可以在表 7-3 中看到 `XmlReadMode` 枚举的所有可能值。随后，一系列 `if` 条件会检查各个单选按钮的状态，并设置 `XmlReadMode` 变量的值。最后，调用了 `DataSet` 类的 `ReadXml()` 方法。

`ReadXml()` 方法有多个重载。我们使用的那个重载接受要读取的 XML 文件名和 `XmlReadMode` 值。`ReadXml()` 完成后，`DataSet` 会根据源 XML 文档填充 `DataTable` 对象。例如，如果你使用我们之前创建的 `EmployeesTable.xml` 文件，你的 `DataSet` 将包含一个名为 `employees` 的 `DataTable`。

**表 7-3.** XmlReadMode 值

| 值 | 描述 |
| --- | --- |
| `Auto` | 使用其余值中最合适的读取模式（默认值） |
| `DiffGram` | 加载 DiffGram 并应用更改 |
| `Fragment` | 加载 XML 片段，例如使用 `FOR XML` 子句时创建的片段 |
| `IgnoreSchema` | 忽略源 XML 文档中存在的内联架构 |
| `InferSchema` | 根据现有数据推断架构，并将数据加载到 `DataSet` 中 |
| `ReadSchema` | 读取 XML 文档中存在的内联架构 |

`XmlReadMode` 选项需要更多解释，因为在读取操作期间存在多种可能性。接下来将讨论这些选项。

## 使用自动读取操作

`XmlReadMode` 枚举的 `Auto` 选项在加载 XML 数据时使用最合适的机制。如果数据是 DiffGram，它会将 `XmlReadMode` 设置为 `DiffGram`。如果 `DataSet` 已有架构或 XML 文档包含内联架构，它会将 `XmlReadMode` 设置为 `ReadSchema`。最后，如果 `DataSet` 尚未有架构且 XML 文档不包含内联架构，它会将 `XmlReadMode` 设置为 `InferSchema`。

## 读取 DiffGram

`XmlReadMode` 枚举的 `DiffGram` 选项专门用于 DiffGram。通常，这些 DiffGram 是通过使用 `DataSet` 的 `WriteXml()` 方法生成的。`DataSet` 的架构和 DiffGram 必须匹配才能成功读取数据。由于 DiffGram 存储了 `DataRows` 的原始值和当前值，因此在 DiffGram 加载到 `DataSet` 后会应用这些更改。

## 读取 XML 片段

在本章前面的部分中，你了解到 SQL Server 以 `FOR XML` 子句的形式为普通的 `SELECT` 语句提供了一个扩展。你还看到了 `FOR XML` 子句如何以片段形式返回 XML 数据。如果你想将这些 XML 片段加载到 `DataSet` 中，必须将 `XmlReadMode` 设置为 `Fragment`。

## 忽略架构信息

你想要加载到 `DataSet` 中的 XML 文档可能包含嵌入的架构信息。如果你想忽略此架构，必须使用 `XmlReadMode` 枚举的 `IgnoreSchema` 选项。如果 `DataSet` 已有架构，而正在加载的 XML 数据与此架构不匹配，则数据将被丢弃。

## 推断架构信息

`XmlReadMode` 的 `InferSchema` 选项会忽略源 XML 数据中的架构信息（如果存在），并将数据加载到 `DataSet` 中。如果 `DataSet` 已有其架构，则会扩展该架构以适应新数据。但是，如果现有架构与新推断的架构之间存在任何不匹配，则会引发异常。

## 读取架构信息

`XmlReadMode` 的 `ReadSchema` 选项从源 XML 文档中读取内联架构，并将架构和数据加载到 `DataSet` 中。如果 `DataSet` 已包含架构，则会根据新架构进行扩展。但是，现有架构与新架构之间的任何不匹配都会导致抛出异常。

## 基于 XML 文件动态生成菜单

`ReadXml()` 方法在幕后执行了许多操作，使我们的任务更加轻松。为了体验它的功能，你将开发一个动态添加菜单项的 Windows 应用程序。该应用程序将类似于图 7-12 中所示的应用程序。

![A160895_2_En_7_Fig12_HTML.jpg](img/A160895_2_En_7_Fig12_HTML.jpg)

**图 7-12.** 显示动态加载菜单项的表单

该表单包含一个 MenuStrip 控件。菜单项存储在一个 XML 文件中，如清单 7-14 所示。将此文件保存为应用程序 `Bin\Debug` 文件夹中的 `menus.xml`。

```
New
Open
Close

Cut
Copy
Paste

Help
Search
About
```

**清单 7-14.** 表示菜单结构的 XML 文件

XML 文件的根元素是 `<menus>`。内部可以有零个或多个 `<topmenu>` 项，它们代表顶级菜单项。`<topmenu>` 的 `text` 属性指示该菜单的文本。`<topmenu>` 元素可以包含零个或多个 `<submenu>` 元素，这些元素指示顶级菜单的子菜单。子菜单的文本在 `<submenu>` 元素的值中指定。

让我们看看如何将此文件加载到 `DataSet` 中以及如何访问数据。清单 7-15 显示了包含所需代码的表单的 `Load` 事件处理程序。

```
private void Form1_Load(object sender, EventArgs e)
{
DataSet ds = new DataSet();
ds.ReadXml($"{Application.StartupPath}\\menus.xml");
foreach (DataRow topmenu in ds.Tables[0].Rows)
{
ToolStripMenuItem item = new ToolStripMenuItem(topmenu["text"].ToString());
menuStrip1.Items.Add(item);
DataRow[] submenus= topmenu.GetChildRows(ds.Relations[0]);
foreach (DataRow submenu in submenus)
{
item.DropDownItems.Add(submenu[0].ToString());
}
}
}
```

**清单 7-15.** 动态添加菜单项

该代码创建了一个新的 `DataSet` 并读取了我们之前创建的 `menus.xml` 文件。在读取此文件时，`DataSet` 会执行一些有趣的操作：

1.  它观察文件中 XML 数据的嵌套，并创建两个 `DataTable` 对象。第一个 `DataTable` 存储所有顶级菜单，第二个 `DataTable` 存储所有子菜单。
2.  它在顶级菜单 `DataTable` 中创建 `DataRow` 对象，并向它们添加一个 `DataColumn`。这些列中包含的值是 `<topmenu>` 元素的 `text` 属性的值。
3.  它对子菜单 `DataTable` 执行类似的操作，但将 `<submenu>` 项的元素值加载到列中。
4.  它通过自动向这两个 `DataTable` 对象添加一个整数列，在两个表之间设置一个 `DataRelation`。

然后，代码遍历第一个 `DataTable`（存储顶级菜单的 `DataTable`）中的所有行，并将 `ToolStripMenuItem` 对象添加到 `MenuStrip`。对顶级菜单 `DataTable` 的每个 `DataRow` 调用 `GetChildRows()` 方法。此方法接受一个 `DataRelation` 对象，并返回子表中与该关系匹配的所有 `DataRow` 对象。在我们的例子中，子菜单 `DataTable` 是子 `DataTable`。`GetChildRows()` 的返回值是一个 `DataRow` 对象数组。第二个 `foreach` 循环遍历此数组的所有元素，并将子项添加到 `ToolStripMenuItem` 类的 `DropDownItems` 集合中。

如果你运行该应用程序，应该会看到类似于图 7-12 的内容。

## 仅读取架构信息
```


`ReadXmlSchema()`方法允许你读取数据和可选的架构信息。然而，有时你可能只需要从 XML 文件中提取架构信息，而不需要数据。`DataSet`类提供了两个方法，允许你从源 XML 中提取架构信息，它们是`ReadXmlSchema()`和`InferXmlSchema()`。

`ReadXmlSchema()`接受带有内联架构的 XML，并仅读取其中的架构部分。然后该架构被加载到`DataSet`中。如果你的 XML 文档不包含内联架构怎么办？这时`InferXmlSchema()`方法就派上用场了。`InferXmlSchema()`方法会观察提供的 XML 标记，然后自动创建一个匹配的架构。该架构随后被加载到`DataSet`中。

为了说明这两种方法，你需要开发一个如图 7-13 所示的应用程序。

![A160895_2_En_7_Fig13_HTML.jpg](img/A160895_2_En_7_Fig13_HTML.jpg)

**图 7-13.** 读取架构的应用程序

该应用程序包含一个用于指定源 XML 文件的文本框。两个单选按钮用于决定调用`ReadXmlSchema()`还是`InferXmlSchema()`。读取按钮的代码将架构读入`DataSet`，并在消息框中显示。读取架构的代码如清单 7-16 所示。

```
private void button1_Click(object sender, EventArgs e)
{
DataSet ds = new DataSet();
if (radioButton1.Checked)
{
ds.ReadXmlSchema(textBox1.Text);
}
if (radioButton2.Checked)
{
ds.InferXmlSchema(textBox1.Text,null);
}
MessageBox.Show(ds.GetXmlSchema());
}
```

**清单 7-16.** 使用`ReadXmlSchema()`和`InferXmlSchema()`方法

代码创建了一个新的`DataSet`对象。根据选中的单选按钮，代码调用`ReadXmlSchema()`或`InferXmlSchema()`。`ReadXmlSchema()`接受源 XML 文档作为参数，并将文档中的内联架构加载到`DataSet`中。不加载数据。

`InferXmlSchema()`方法接受源 XML 文档和一个命名空间数组（在我们的示例中为`null`），并从数据中推断出架构。同样，不加载数据。通过调用`DataSet`的`GetXmlSchema()`方法，在消息框中显示加载的架构。图 7-14 显示了使用`ReadXmlSchema()`加载的架构，而图 7-15 显示了使用`InferXmlSchema()`加载的架构。

![A160895_2_En_7_Fig15_HTML.jpg](img/A160895_2_En_7_Fig15_HTML.jpg)

**图 7-15.** 使用`InferXmlSchema()`方法提取的架构

![A160895_2_En_7_Fig14_HTML.jpg](img/A160895_2_En_7_Fig14_HTML.jpg)

**图 7-14.** 使用`ReadXmlSchema()`方法提取的架构

如你所见，在我们的示例中，两种方法加载的架构是相同的。

## 创建类型化 DataSet

在讨论`DataSet`和`DataAdapter`时，我们开发了一个应用程序，允许我们对`DataSet`执行插入、更新和删除操作，然后将这些更改保存回数据库（见图 7-6）。在该应用程序中，我们经常使用诸如`Tables`和`Rows`之类的集合。在从`DataRow`访问其值时，我们还需要记住列名。你不觉得以这种方式访问数据有点繁琐吗？为了更清楚地说明，请看清单 7-17 和 7-18。

```
private void button2_Click(object sender, EventArgs e)
{
DataRow row = ds.Tables["Employees"].NewRow();
row["employeeid"] = comboBox1.Text;
row["firstname"] = textBox1.Text;
row["lastname"] = textBox2.Text;
row["homephone"] = textBox3.Text;
row["notes"] = textBox4.Text;
ds.Tables["Employees"].Rows.Add(row);
FillEmployees();
}
```

**清单 7-17.** 使用非类型化 DataSet 插入 DataRow


```csharp
private void button2_Click(object sender, EventArgs e)
{
    EmployeesDataSet.EmployeesRow row = ds.Employees.NewEmployeesRow();
    row.EmployeeID = int.Parse(comboBox1.Text);
    row.FirstName = textBox1.Text;
    row.LastName = textBox2.Text;
    row.HomePhone = textBox3.Text;
    row.Notes = textBox4.Text;
    ds.Employees.AddEmployeesRow(row);
    FillEmployees();
}
```
*清单 7-18. 使用类型化数据集插入 DataRow*

这两个清单都展示了将新的 `DataRow` 插入到 `DataTable` 中的代码。请仔细对比这两个清单。在清单 7-17 中，我们通过双引号指定 `Employees DataTable` 及其列来访问它们。这意味着你在编码时需要记住这些名称。然而，清单 7-18 看起来则不同。你会注意到它使用 `Employees` 属性来创建新行。此外，它使用诸如 `FirstName` 和 `LastName` 这样的列名，就好像它们是属性一样。显然，第二个版本编码起来要容易得多，也更加整洁，这正体现了类型化 `DataSet` 的作用。

类型化 `DataSet` 是一个内部派生自基类 `DataSet` 的类。它进一步扩展了该基类，并添加了某些属性和方法，从而让开发者的工作更加轻松。使用类型化 `DataSet` 时，你可以通过强类型名称来访问 `DataTable` 和 `DataColumn` 对象，而无需使用集合语法。类型化 `DataSet` 附带了一个 XSD 架构，该架构定义了 `DataSet` 的 `DataTable` 和 `DataColumn` 对象。

## 使用 Visual Studio 创建类型化 DataSet

既然你已经了解了什么是类型化 `DataSet`，那么让我们为 `Employees` 表创建一个。为此，你首先需要向项目中添加一个类型化 `DataSet`。图 7-16 展示了 Visual Studio 的“添加新项”对话框，通过该对话框你可以添加新的类型化 `DataSet`。

![A160895_2_En_7_Fig16_HTML.jpg](img/A160895_2_En_7_Fig16_HTML.jpg)

*图 7-16. 向项目中添加新的类型化 DataSet*

进入 `DataSet` 设计器后，你可以看到 `DataSet` 工具箱，如图 7-17 所示。

![A160895_2_En_7_Fig17_HTML.jpg](img/A160895_2_En_7_Fig17_HTML.jpg)

*图 7-17. DataSet 工具箱*

如你所见，工具箱中包含诸如 `DataTable` 和 `Relation` 之类的项，你可以将它们拖放到 `DataSet` 设计器上。在我们的示例中，你需要将一个 `DataTable` 拖放到 `DataSet` 设计器上，并将其 `Name` 属性设置为 `Employees`。要向 `DataTable` 添加列，你可以右键单击它，然后添加所需数量的列（见图 7-18）。

![A160895_2_En_7_Fig18_HTML.jpg](img/A160895_2_En_7_Fig18_HTML.jpg)

*图 7-18. 向 DataTable 添加列*

然后，可以通过属性窗口设置每个列的名称和数据类型。例如，图 7-19 展示了 `EmployeeID` 列的属性窗口。

![A160895_2_En_7_Fig19_HTML.jpg](img/A160895_2_En_7_Fig19_HTML.jpg)

*图 7-19. 设置 EmployeeID 列的属性*

设计完 `Employees DataTable` 后，它应该如图 7-20 所示。

![A160895_2_En_7_Fig20_HTML.jpg](img/A160895_2_En_7_Fig20_HTML.jpg)

*图 7-20. DataSet 设计器中的 Employees DataTable*

当你在设计器中设计 `DataSet` 时，Visual Studio 会创建一个继承自 `DataSet` 类的类，并向其添加某些属性和方法。它还会创建一些支持文件，正如你在解决方案资源管理器中所见（见图 7-21）。

![A160895_2_En_7_Fig21_HTML.jpg](img/A160895_2_En_7_Fig21_HTML.jpg)

*图 7-21. EmployeesDataSet 及其关联文件*

接下来，你需要设计应用程序的主窗体，如图 7-22 所示。

![A160895_2_En_7_Fig22_HTML.jpg](img/A160895_2_En_7_Fig22_HTML.jpg)


### 图 7-22. 使用类型化 `DataSet` 的应用程序

该应用程序的行为与前面图 7-6 中所示的完全相同，但这次它使用了我们的类型化 `DataSet`。清单 7-19 展示了窗体级别的变量声明。

```
private string strConn = @"data source=.\sqlexpress;
initial catalog=northwind;integrated security=true";
EmployeesDataSet ds = new EmployeesDataSet();
SqlDataAdapter da = new SqlDataAdapter();
SqlConnection cnn;
清单 7-19.
声明类型化 DataSet 变量
```

请注意用粗体标记的那一行。代码声明了一个类型化 `DataSet` 的变量，其名称与 `DataSet` XSD 架构文件相同。这个类型化 `DataSet` 在窗体的 `Load` 事件中被填充。`Load` 事件中的代码与之前保持一致，但为了完整性，它显示在清单 7-20 中。

```
private void Form1_Load(object sender, EventArgs e)
{
cnn = new SqlConnection(strConn);
SqlCommand cmdEmployees = new SqlCommand();
cmdEmployees.CommandText = "SELECT * FROM employees";
cmdEmployees.Connection = cnn;
da.SelectCommand = cmdEmployees;
da.Fill(ds, "Employees");
FillEmployees();
}
清单 7-20.
填充类型化 DataSet
```

该代码使用 `SqlDataAdapter` 并调用其 `Fill()` 方法来填充类型化 `DataSet`。这里需要注意的一点是，在 `Fill()` 方法中指定的 `DataTable` 名称必须与你创建的类型化 `DataSet` 中的 `DataTable` 名称匹配。清单 7-21 展示了负责插入、更新和删除 `DataRow` 对象的修改后的代码版本。

```
private void button2_Click(object sender, EventArgs e)
{
EmployeesDataSet.EmployeesRow row = ds.Employees.NewEmployeesRow();
row.EmployeeID = int.Parse(comboBox1.Text);
row.FirstName = textBox1.Text;
row.LastName = textBox2.Text;
row.HomePhone = textBox3.Text;
row.Notes = textBox4.Text;
ds.Employees.AddEmployeesRow(row);
FillEmployees();
}
private void button1_Click(object sender, EventArgs e)
{
string id = comboBox1.SelectedItem.ToString();
EmployeesDataSet.EmployeesRow[] rows =
(EmployeesDataSet.EmployeesRow[])ds.Employees.Select($"EmployeeID={id}");
rows[0].BeginEdit();
rows[0].FirstName = textBox1.Text;
rows[0].LastName = textBox2.Text;
rows[0].HomePhone = textBox3.Text;
rows[0].Notes = textBox4.Text;
rows[0].EndEdit();
}
private void button3_Click(object sender, EventArgs e)
{
string id = comboBox1.SelectedItem.ToString();
EmployeesDataSet.EmployeesRow[] rows =
(EmployeesDataSet.EmployeesRow[])ds.Employees.Select($"EmployeeID={id}");
rows[0].Delete();
FillEmployees();
}
清单 7-21.
从类型化 DataSet 中插入、更新和删除数据
```

请注意对原始代码所做的更改。在“插入”按钮的 `Click` 事件处理程序中，通过调用 `NewEmployeesRow()` 创建新的 `DataRow`。类型化 `DataSet` 会自动将可用的 `DataTable` 对象显示为属性，并且每个 `DataTable` 都提供 `NewEmployeesRow()` 方法来创建新行。新创建的行类型为 `EmployeesRow`，这是 Visual Studio 在 `EmployeesDataSet` 类中生成的一个类。`EmployeesRow` 将行的每一列公开为一个属性，然后可以为这些属性分配新值。然后，通过使用其 `AddEmployeesRow()` 方法，将新创建的行添加到 `Employees DataTable` 中。在“更新”和“删除”按钮的 `Click` 事件处理程序中也有类似的修改。

### 使用 `xsd.exe` 工具创建类型化 `DataSet`

虽然 Visual Studio 提供了创建类型化 `DataSet` 的可视化方式，但 .NET Framework 也提供了一个名为 `xsd.exe` 的命令行工具，它可以为你生成类型化 `DataSet`。该工具接受一个用于 `DataSet` 的 XML 架构，并输出类型化 `DataSet` 类。虽然我们不会详细讨论 `xsd.exe` 工具，但这里有一个使用示例：

```
xsd.exe EmployeesDataSet.xsd /dataset /language:CS /namespace:MyTypedDataSets
```

该命令接受一个 XML 架构文件的名称（本例中为 `EmployeesDataSet.xsd`）。`/dataset` 开关指示该工具应基于此 XML 架构生成类型化 `DataSet`。`/language` 开关指定用于类型化 `DataSet` 类的语言。在我们的示例中，我们指定语言为 C#（`CS`）。最后，`/namespace` 开关指定类型化 `DataSet` 类将放置的命名空间。

上述命令的输出将是一个名为 `EmployeesDataSet.cs` 的类文件。你可以将此类文件单独编译成程序集，或将其与其他类一起添加到现有项目中。

### 总结

ADO.NET 是整个 .NET Framework 中非常重要的部分。现代数据驱动应用程序倾向于同时处理关系型和层次型数据存储。ADO.NET 对象模型虽然主要倾向于关系型数据库管理系统（RDBMS），但与 XML 紧密集成。

本章深入介绍了 ADO.NET 的 XML 特性。你学习了如何在连接模式和断开连接模式下处理 XML 数据。`DataSet` 类是 ADO.NET 断开连接模型的基石，它允许你读写 XML 数据，并处理架构。此外，类型化 `DataSet` 通过提供类型化的 `DataTable` 和 `DataColumn` 名称，使你的开发更加容易。

## 8. XML 序列化

你的 .NET 应用程序由一个或多个类组成。这些类的对象用于存储状态信息。只要你的对象在应用程序的内存中可用，这些状态信息就随时可用。但是，如果你想在应用程序关闭后持久化对象状态，该怎么办？起初，你可能会考虑将对象状态保存在关系数据库中。然而，数据库通常以关系格式存储信息，而对象通常具有层次结构。此外，你需要自己创建许多数据库表。将对象数据存储在数据库中会带来自身的开销。如果整个对象状态可以存储到某种介质并在以后检索，那岂不是很好？这就是序列化所提供的功能。

序列化是将对象状态持久化到介质的过程。该介质可以是物理磁盘文件、内存，甚至是网络流。序列化的对象以后可以通过称为反序列化的过程在你的应用程序中检索。.NET Framework 为序列化提供了广泛的支持，并在许多地方使用序列化。Web 服务、WCF 服务和 Web API 是大量使用序列化的几个地方。在本章中，你将学习以下主题：

*   理解序列化的类型
*   使用 `XmlSerializer` 类以 XML 格式序列化对象状态
*   使用 `DataContractSerializer` 类以 XML 格式序列化对象状态
*   使用 `SoapFormatter` 类以 SOAP 格式序列化对象状态
*   借助某些属性自定义序列化过程

### 理解序列化的类型

序列化可以根据序列化的格式或序列化的深度进行分类。在 .NET Framework 中，你可以用来序列化数据的三种常用格式如下：

*   **二进制**：这种格式在性能方面通常优于其他格式。然而，在可扩展性和跨应用程序集成方面，其他格式更好。
*   **XML**：以这种方式序列化的对象存储为纯 XML。如果你与多个异构系统通信，这种格式将证明是有用的。例如，你的 .NET 应用程序可以将对象序列化为 XML 文档，而 Java 应用程序可以使用其标准 XML 解析器读取这些序列化的对象，并进一步处理数据。



# 简单对象访问协议（SOAP）

以此方式序列化的对象按照 SOAP 标准存储信息。SOAP 是 Web 服务的核心支柱。SOAP 协议基于 XML。

使用二进制格式进行序列化超出了本书的讨论范围。本章将讨论使用 XML 和 SOAP 格式的序列化。

> **注意：** 在现代 Web 应用程序中，JSON 作为一种数据传输格式越来越受欢迎。使用 JSON 的应用程序需要一种机制来以 JSON 格式序列化和反序列化对象。尽管 WCF 和 Web API 可以处理 JSON 数据，但本书将不对此进行讨论。

另一种对序列化进行分类的方式是基于序列化的深度。基于序列化深度的两种类型如下：

- **深度序列化**：序列化类中所有公共、受保护和私有成员。
- **浅度序列化**：仅序列化类中的公共成员。

在 .NET Framework 中，序列化的深度取决于你用于序列化和反序列化对象的序列化器类。

## XML 序列化中涉及的类

有三个核心类用于执行 XML 和 SOAP 格式的序列化：

- `XmlSerializer` 类以 XML 格式序列化对象。它位于 `System.Xml.Serialization` 命名空间中。`System.Xml.Serialization` 命名空间物理上位于 `System.Xml.dll` 程序集中。使用 `XmlSerializer` 进行的序列化本质上是浅度的。
- `DataContractSerializer` 类以 XML 格式序列化对象。它是作为 Windows Communication Foundation (WCF) 的一部分添加的，位于 `System.Runtime.Serialization` 命名空间中。使用 `DataContractSerializer` 进行的序列化本质上是深度的。
- `SoapFormatter` 类以 SOAP 格式序列化对象。它位于 `System.Runtime.Serialization.Formatters.Soap` 命名空间中。`System.Runtime.Serialization.Formatters.Soap` 命名空间物理上位于 `System.Runtime.Serialization.Formatters.Soap.dll` 程序集中。使用 `SoapFormatter` 进行的序列化本质上是深度的。

## 使用 `XmlSerializer` 序列化和反序列化对象

现在你已经对序列化有了基本的了解，让我们直接深入 XML 序列化。你将构建一个应用程序，通过使用 `XmlSerializer` 类来演示序列化和反序列化过程。应用程序的用户界面如图 8-1 所示。

![A160895_2_En_8_Fig1_HTML.jpg](img/A160895_2_En_8_Fig1_HTML.jpg)

**图 8-1.** 用于演示 XML 序列化的应用程序

该应用程序包含一个名为 `Employee` 的类，该类有五个公共属性：`EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`。有五个文本框用于接受这些属性的值。Serialize 和 Deserialize 这两个按钮分别负责序列化和反序列化 `Employee` 对象。复选框决定是否在浏览器中打开序列化后的 XML 文档以供查看。

在使用 `XmlSerializer` 类之前，你应该创建清单 8-1 中所示的 `Employee` 类。

```csharp
public class Employee
{
    public int EmployeeID { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string HomePhone { get; set; }
    public string Notes { get; set; }
}
```

**清单 8-1.** Employee 类

该类包含五个公共属性，用于存储关于员工的各种信息，即 `EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`。

Serialize 按钮的 `Click` 事件处理程序包含清单 8-2 中所示的代码。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    Employee emp = new Employee();
    emp.EmployeeID = int.Parse(textBox1.Text);
    emp.FirstName = textBox2.Text;
    emp.LastName = textBox3.Text;
    emp.HomePhone = textBox4.Text;
    emp.Notes = textBox5.Text;
    FileStream stream =
        new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Create);
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    serializer.Serialize(stream, emp);
    stream.Close();
    if (checkBox1.Checked)
    {
        Process.Start($"{Application.StartupPath}\\employee.xml");
    }
}
```

**清单 8-2.** 以 XML 格式序列化对象

该代码创建了一个 `Employee` 类的实例。然后，它将各个文本框中的值赋给 `Employee` 类的相应属性。接着创建一个 `FileStream` 用于写入物理磁盘文件（`Employee.xml`）。在实际序列化对象时会使用此流。然后，代码创建了一个 `XmlSerializer` 类的对象。如前所述，`XmlSerializer` 类允许你以 XML 格式序列化数据。

`XmlSerializer` 构造函数有多个重载，代码使用了接受要序列化对象的类类型的那个重载。通过使用 `typeof` 关键字获取 `Employee` 类的类型信息。`XmlSerializer` 的 `Serialize()` 方法将对象序列化到指定的 `Stream`、`TextWriter` 或 `XmlWriter`。

因为我们的示例使用 `FileStream` 来序列化 `Employee` 对象，所以在序列化完成后，流被关闭。最后，通过使用 `Process` 类的 `Start()` 方法，在浏览器中显示来自 XML 文件的序列化数据。

Deserialize 按钮的 `Click` 事件处理程序包含清单 8-3 中所示的代码。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    FileStream stream =
        new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Open);
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    Employee emp = (Employee)serializer.Deserialize(stream);
    stream.Close();
    textBox1.Text = emp.EmployeeID.ToString();
    textBox2.Text = emp.FirstName;
    textBox3.Text = emp.LastName;
    textBox4.Text = emp.HomePhone;
    textBox5.Text = emp.Notes;
}
```

**清单 8-3.** 使用 `XmlSerializer` 类进行反序列化

该代码创建了一个指向序列化过程中创建的同一文件的 `FileStream`。请注意，这次文件是以 `Open` 模式打开的，而不是 `Create` 模式。然后像之前一样创建了一个 `XmlSerializer` 对象。

`XmlSerializer` 类的 `Deserialize()` 方法接受一个 `Stream`、`TextReader` 或 `XmlReader`，从中读取对象进行反序列化。然后它返回反序列化后的对象。反序列化的数据总是作为对象返回，需要强制转换为 `Employee` 类型。然后将反序列化对象的各种属性值赋给相应的文本框。

要测试该应用程序，你可以运行它，在文本框中输入一些值，然后单击 Serialize 按钮。图 8-2 显示了通过运行上述应用程序获得的示例 XML 文档。

![A160895_2_En_8_Fig2_HTML.jpg](img/A160895_2_En_8_Fig2_HTML.jpg)

**图 8-2.** 序列化为 XML 文档的 Employee 对象

仔细检查生成的 XML 标记。类名（`Employee`）成为了根元素的名称。诸如 `<EmployeeID>`、`<FirstName>` 和 `<LastName>` 之类的元素与 `Employee` 类的相应属性同名。现在关闭应用程序并再次运行。这次单击 Deserialize 按钮。你会发现文本框显示了你在上次运行应用程序时指定的属性值。

## 处理反序列化期间引发的事件



假设一个应用程序正在序列化对象，而另一个应用程序正在反序列化它们。如果序列化的对象包含一些额外的属性和元素，该怎么办？反序列化此类对象的应用程序必须有一些方法来指示这种差异。幸运的是，`XmlSerializer`类带有某些事件来处理这种情况。当类的结构与序列化的 XML 不匹配时，这些事件会在反序列化过程中被触发。表 8-1 列出了这些事件。

**表 8-1. `XmlSerializer`类的事件**

| 事件名称 | 描述 |
| :--- | :--- |
| `UnknownAttribute` | 当正在反序列化的数据包含意外属性时，会引发此事件。该事件接收一个类型为`XmlAttributeEventArgs`的事件参数，该参数提供有关该事件的更多信息。 |
| `UnknownElement` | 当正在反序列化的数据包含意外元素时，会引发此事件。该事件接收一个类型为`XmlElementEventArgs`的事件参数，该参数提供有关该事件的更多信息。 |
| `UnknownNode` | 当正在反序列化的数据包含意外节点时，会引发此事件。该事件接收一个类型为`XmlNodeEventArgs`的事件参数，该参数提供有关该事件的更多信息。 |
| `UnreferencedObject` | 当正在反序列化的数据包含未使用或未被引用的已识别类型时，会引发此事件。该事件接收一个类型为`UnreferencedObjectEventArgs`的事件参数，该参数提供有关该事件的更多信息。此事件仅适用于 SOAP 编码的 XML。 |

为了说明这些事件的用法，您需要将之前的应用程序修改为清单 8-4 中所示的应用程序。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    FileStream stream =
        new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Open);
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    serializer.UnknownAttribute +=
        new XmlAttributeEventHandler(serializer_UnknownAttribute);
    serializer.UnknownElement +=
        new XmlElementEventHandler(serializer_UnknownElement);
    serializer.UnknownNode += new XmlNodeEventHandler(serializer_UnknownNode);
    Employee emp = (Employee)serializer.Deserialize(stream);
    stream.Close();
    textBox1.Text = emp.EmployeeID.ToString();
    textBox2.Text = emp.FirstName;
    textBox3.Text = emp.LastName;
    textBox4.Text = emp.HomePhone;
    textBox5.Text = emp.Notes;
}
void serializer_UnknownNode(object sender, XmlNodeEventArgs e)
{
    MessageBox.Show($"Unknown Node {e.Name} found at Line {e.LineNumber}");
}
void serializer_UnknownElement(object sender, XmlElementEventArgs e)
{
    MessageBox.Show($"Unknown Element {e.Element.Name} found at Line {e.LineNumber}");
}
void serializer_UnknownAttribute(object sender, XmlAttributeEventArgs e)
{
    MessageBox.Show($"Unknown Attribute {e.Attr.Name} found at Line {e.LineNumber}");
}
```
**清单 8-4. `XmlSerializer`类的事件**

请注意以粗体标记的代码。在声明了`XmlSerializer`类的实例之后，它连接了三个事件处理程序——`UnknownAttribute`、`UnknownElement`和`UnknownNode`——它们只是显示一个消息框，显示属性、元素或节点的名称以及遇到该属性、元素或节点的行号。请注意如何使用事件参数参数来提取有关意外内容的信息。

要测试这些事件，请手动修改序列化的 XML 文件，如清单 8-5 所示。

```xml
<Employee>
  <EmployeeID>1</EmployeeID>
  <FirstName>Nancy</FirstName>
  <LastName>Davolio</LastName>
  <HomePhone>(206) 555-9857</HomePhone>
  <Notes>Education includes a BA in psychology from Colorado State University in 1970. She also completed "The Art of the Cold Call." Nancy is a member of Toastmasters International.</Notes>
  <OfficePhone>(206) 555-1234</OfficePhone>
</Employee>
```
**清单 8-5. 手动修改序列化的 XML**

请注意以粗体标记的标记。我们手动向 XML 文件添加了一个`EmpCode`属性和一个`<OfficePhone>`元素。保存文件并运行应用程序。这次，当您单击“反序列化”按钮时，您将看到通知您差异的消息框。图 8-3 显示了这样一个消息框。

![A160895_2_En_8_Fig3_HTML.jpg](img/A160895_2_En_8_Fig3_HTML.jpg)

**图 8-3. 反序列化过程中遇到的意外内容**

## 序列化和反序列化复杂类型

在前面的示例中，我们序列化了简单类型；`Employee`类的成员是简单类型，例如整数和字符串。然而，现实世界中的类通常是复杂的。它们可能包含类类型、枚举类型甚至数组的成员。`XmlSerializer`类为这种复杂类型提供了支持，这就是您将在下一个示例中看到的内容。

应用程序的用户界面现在变为如图 8-4 所示。

![A160895_2_En_8_Fig4_HTML.jpg](img/A160895_2_En_8_Fig4_HTML.jpg)

**图 8-4. 用于说明复杂类型 XML 序列化的应用程序**

前五个文本框与上一个示例中的相同。但是，六个文本框和一个组合框是新增的。新添加的文本框捕获员工的电子邮件、街道、城市、州、国家和邮政编码信息。组合框捕获员工类型（永久或合同）。

为了存储员工的地址信息，您需要向`Employee`类添加一个名为`Address`的属性。`Address`属性本身是`Address`类型。`Address`类如清单 8-6 所示。

```csharp
public class Address
{
    public string Street { get; set; }
    public string City { get; set; }
    public string State { get; set; }
    public string Country { get; set; }
    public string PostalCode { get; set; }
}
```
**清单 8-6. `Address`类**

此类有五个公共属性，分别用于存储街道地址、城市、州、国家和邮政编码。

为了存储员工类型，您需要向`Employee`类添加一个名为`Type`的属性。`Type`属性将是`EmployeeType`类型的枚举，它包含两个值：`Permanent`和`Contract`。`EmployeeType`枚举如清单 8-7 所示。

```csharp
public enum EmployeeType
{
    Permanent, Contract
}
```
**清单 8-7. `EmployeeType`枚举**

电子邮件信息存储在一个名为`Emails`的属性中。一个员工可以有多个电子邮件地址，因此此属性是字符串数组类型。清单 8-8 显示了`Employee`类的修改版本。

```csharp
public class Employee
{
    public int EmployeeID { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string HomePhone { get; set; }
    public string Notes { get; set; }
    public string[] Emails { get; set; }
    public EmployeeType Type { get; set; }
    public Address Address { get; set; } = new Address();
}
```
**清单 8-8. 添加了`Address`、`Type`和`Emails`属性后的`Employee`类**

请注意以粗体标记的属性定义。三个公共属性——`Address`、`Type`和`Emails`——分别是`Address`、`EmployeeType`和字符串数组类型。`Serialize`按钮的`Click`事件处理程序中的代码现在更改为清单 8-9 中所示的代码。



```csharp
private void button1_Click(object sender, EventArgs e)
{
    Employee emp = new Employee();
    emp.EmployeeID = int.Parse(textBox1.Text);
    emp.FirstName = textBox2.Text;
    emp.LastName = textBox3.Text;
    emp.HomePhone = textBox4.Text;
    emp.Notes = textBox5.Text;
    emp.Type = (comboBox1.SelectedIndex == 0 ? EmployeeType.Permanent : EmployeeType.Contract);
    emp.Address.Street = textBox6.Text;
    emp.Address.City = textBox7.Text;
    emp.Address.State = textBox8.Text;
    emp.Address.Country = textBox9.Text;
    emp.Address.PostalCode = textBox10.Text;
    emp.Emails = textBox11.Text.Split(',');
    FileStream stream = new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Create);
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    serializer.Serialize(stream, emp);
    stream.Close();
    if (checkBox1.Checked)
    {
        Process.Start($"{Application.StartupPath}\\employee.xml");
    }
}
```
**清单 8-9.** 序列化复杂类型

这段代码与前面的示例基本相同。不过，它将新添加的属性设置为文本框和组合框中对应的值。请注意复杂属性 `Address` 是如何设置的。同时，注意电子邮件文本框中以逗号分隔的电子邮件是如何通过 `Split()` 方法转换为字符串数组的。在通过调用 `Serialize()` 序列化 `Employee` 对象后，序列化后的 XML 文档如图 8-5 所示。

![A160895_2_En_8_Fig5_HTML.jpg](img/A160895_2_En_8_Fig5_HTML.jpg)

**图 8-5.** 复杂类型的序列化 XML

请仔细检查序列化后的 XML 数据。地址由 `<Address>` 节点表示，其名称源自 `Employee` 类的 `Address` 属性。`<Address>` 节点有五个子节点：`<Street>`、`<City>`、`<State>`、`<Country>` 和 `<PostalCode>`。它们的名称源自 `Address` 类的相应属性。

`<Type>` 元素表示 `Employee` 类的 `Type` 属性。枚举值 `Permanent` 存储在 XML 标记中。最后，`<Emails>` 节点表示 `Emails` 属性，其子节点就是各个数组元素。由于电子邮件存储在字符串数组中，因此各个值被包含在 `<string></string>` 元素中。

清单 8-10 显示了“反序列化”按钮的 `Click` 事件中的代码。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    FileStream stream = new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Open);
    XmlSerializer serializer = new XmlSerializer(typeof(Employee));
    Employee emp = (Employee)serializer.Deserialize(stream);
    stream.Close();
    textBox1.Text = emp.EmployeeID.ToString();
    textBox2.Text = emp.FirstName;
    textBox3.Text = emp.LastName;
    textBox4.Text = emp.HomePhone;
    textBox5.Text = emp.Notes;
    comboBox1.SelectedIndex = (emp.Type == EmployeeType.Permanent ? 0 : 1);
    textBox6.Text = emp.Address.Street;
    textBox7.Text = emp.Address.City;
    textBox8.Text = emp.Address.State;
    textBox9.Text = emp.Address.Country;
    textBox10.Text = emp.Address.PostalCode;
    textBox11.Text = string.Join(",", emp.Emails);
    stream.Close();
}
```
**清单 8-10.** 反序列化复杂类型

这段代码与前面的示例非常相似。它使用 `XmlSerializer` 类反序列化之前序列化的 `Employee` 对象。然后将属性值分配给窗体上的各种控件。请注意 `Emails` 属性是如何通过 `string` 类的 `Join()` 方法转换为逗号分隔的字符串的。在序列化复杂类型时，以下几点值得注意：

-   要序列化和反序列化枚举值，序列化对象的应用程序和反序列化它的应用程序必须定义相同的枚举。
-   在序列化对象属性时，对象的所有公共成员都会被序列化。成员名称被分配给生成的 XML 中的子元素。
-   在反序列化过程中，`XmlSerializer` 会实例化主类（`Employee`）以及所有子类（`Address`），并为相应的属性赋值。
-   在序列化数组时，一个 XML 元素代表该数组。各个数组元素构成该元素的子元素。各个数组元素根据数组的数据类型被包含在一个元素中。
-   在反序列化时，`XmlSerializer` 会创建一个与序列化元素数量相同的数组。然后相应地分配数组元素的值。

## 序列化与继承

序列化不仅限于简单类型和复杂类型。它同样适用于继承类。假设你有一个名为 `Manager` 的类，它继承自我们的 `Employee` 类。现在当你序列化 `Manager` 时，`Employee` 基类和 `Manager` 的所有公共属性都会被序列化。在较长的继承链中也是如此。

为了演示如何序列化继承类，我们需要向应用程序添加一个名为 `Manager` 的类。`Manager` 类继承自 `Employee` 类（参见清单 8-1），并通过添加一个整数属性 `NoOfSubordinates` 来扩展它。`Manager` 类如清单 8-11 所示。

```csharp
public class Manager : Employee
{
    public int NoOfSubordinates { get; set; }
}
```
**清单 8-11.** Manager 类

这段代码创建了一个名为 `Manager` 的类，它继承自 `Employee` 类。然后添加了一个整数属性 `NoOfSubordinates`，用于存储经理的下属人数。为了容纳这个额外的属性，应用程序的用户界面发生了变化，如图 8-6 所示。

![A160895_2_En_8_Fig6_HTML.jpg](img/A160895_2_En_8_Fig6_HTML.jpg)

**图 8-6.** 演示继承类序列化的应用程序

该应用程序与图 8-1 中的几乎相同，但多了一个用于输入经理下属人数的文本框。清单 8-12 显示了“序列化”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    Manager manager = new Manager();
    manager.EmployeeID = int.Parse(textBox1.Text);
    manager.FirstName = textBox2.Text;
    manager.LastName = textBox3.Text;
    manager.HomePhone = textBox4.Text;
    manager.Notes = textBox5.Text;
    manager.NoOfSubordinates = int.Parse(textBox6.Text);
    FileStream stream = new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Create);
    XmlSerializer serializer = new XmlSerializer(typeof(Manager));
    serializer.Serialize(stream, manager);
    stream.Close();
    if (checkBox1.Checked)
    {
        Process.Start($"{Application.StartupPath}\\employee.xml");
    }
}
```
**清单 8-12.** 序列化继承的 Manager 类

这段代码与我们之前使用的代码基本相同，但它使用的是 `Manager` 类而不是 `Employee` 类。创建了一个 `Manager` 实例，并设置了其所有属性。然后通过传递 `Manager` 类的 `Type` 信息创建了一个 `XmlSerializer` 实例。最后，通过调用 `XmlSerializer` 的 `Serialize()` 方法序列化 `Manager` 实例。图 8-7 显示了生成的 XML 输出。

![A160895_2_En_8_Fig7_HTML.jpg](img/A160895_2_En_8_Fig7_HTML.jpg)

**图 8-7.** Manager 类的序列化 XML



注意所有来自`Employee`基类以及`Manager`类的公共属性是如何被序列化的。反序列化`Manager`类的代码与我们之前使用的代码非常相似。清单 8-13 展示了这段代码。

```
private void button2_Click(object sender, EventArgs e)
{
FileStream stream =
new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Open);
XmlSerializer serializer = new XmlSerializer(typeof(Manager));
Manager manager = (Manager)serializer.Deserialize(stream);
stream.Close();
textBox1.Text = manager.EmployeeID.ToString();
textBox2.Text = manager.FirstName;
textBox3.Text = manager.LastName;
textBox4.Text = manager.HomePhone;
textBox5.Text = manager.Notes;
textBox6.Text = manager.NoOfSubordinates.ToString();
}
Listing 8-13.
Deserializing the Manager Class
```

这段代码的唯一区别在于，它在反序列化过程中使用了`Manager`而不是`Employee`。

## 自定义序列化的 XML

`XmlSerializer`类会自动使用公共成员的名称作为生成的 XML 元素的名称。这在许多情况下是符合要求的。然而，有时你可能需要自定义序列化的 XML 数据以满足你的需求。在前一个演示复杂类型序列化的示例中，我们得到了如清单 8-14 所示的 XML 文档。

```

Nancy
Davolio
(206) 555-9857
Education includes a BA in psychology from Colorado State University in 1970\. She also completed "The Art of the Cold Call." Nancy is a member of Toastmasters International.
Permanent

nancy@localhost

507 - 20th Ave. E. Apt. 2A
Seattle
Washington
USA

Listing 8-14.
Serialized XML Document Without Any Customization
```

但是，如果你希望生成的 XML 结构类似于清单 8-15 呢？

```

Nancy
Davolio

Education includes a BA in psychology from Colorado State University in 1970\. She also completed "The Art of the Cold Call." Nancy is a member of Toastmasters International.

Permanent Employee

nancy@localhost

507 - 20th Ave. E. Apt. 2A
Seattle
Washington
USA

Listing 8-15.
Serialized XML After Customization
```

仔细观察清单 8-15。有一些显著的变化：

*   文档的根元素是`<MyEmployee>`，而不是`<Employee>`。
*   元素名称与公共属性名称完全不同。
*   员工 ID 作为`EmployeeCode`属性存储。
*   `EmployeeType`枚举值与实际的枚举项文本不同。
*   电子邮件地址存储为`<Email>`元素，而不是`<string>`元素。
*   `HomePhone`属性值即使它是类的公共成员，也不会被序列化。

为了实现这样的自定义，`System.Xml.Serialization`命名空间提供了多个属性。你需要使用这些属性来装饰你的类、枚举和属性，以自定义它们的序列化方式。清单 8-16 展示了应用了许多这些属性后的`Employee`类和`EmployeeType`枚举。

```
[XmlRoot(ElementName="MyEmployee")]
public class Employee
{
[XmlAttribute(AttributeName = "EmployeeCode")]
public int EmployeeID { get; set; }
[XmlElement(ElementName = "FName")]
public string FirstName { get; set; }
[XmlElement(ElementName = "LName")]
public string LastName { get; set; }
[XmlIgnore]
public string HomePhone { get; set; }
[XmlElement(ElementName = "Remarks")]
public string Notes { get; set; }
[XmlArray(ElementName = "EmailAddresses")]
[XmlArrayItem(ElementName = "Email")]
public string[] Emails { get; set; }
[XmlElement(ElementName = "EmployeeType")]
public EmployeeType Type { get; set; }
[XmlElement(IsNullable = true)]
public Address Address { get; set; } = new Address();
}
public enum EmployeeType
{
[XmlEnum(Name="Permanent Employee")]
Permanent,
[XmlEnum(Name = "Employee on contract")]
Contract
}
Listing 8-16.
Customizing Serialization by Using Attributes
```

让我们逐步剖析上述清单，看看每个属性的意义。

### 更改 XML 文档根元素

默认情况下，`XmlSerializer`类使用类名作为 XML 根元素的名称。要改变这种行为，你可以使用`[XmlRoot]`属性装饰你的类。`[XmlRoot]`属性有一个名为`ElementName`的属性，用于指定 XML 文档根元素的新名称。`[XmlRoot]`属性必须应用于类定义，因此我们将其放置在`Employee`类的顶部。

### 更改元素名称

默认情况下，`XmlSerializer`类使用公共成员的名称来分配给输出的 XML 元素。例如，`FirstName`属性会被序列化为`<FirstName>`元素。可以通过使用`[XmlElement]`属性来改变这种默认行为。`[XmlElement]`属性有一个名为`ElementName`的属性，用于指定生成的 XML 元素的名称。`[XmlElement]`属性应用于将被序列化的公共成员，因此`FirstName`、`LastName`、`Notes`、`Type`和`Address`属性都使用了`[XmlElement]`属性进行装饰。

### 将成员序列化为属性

默认情况下，类的所有公共成员在输出文档中都会被序列化为 XML 元素。`[XmlAttribute]`属性允许你改变这种默认行为。`[XmlAttribute]`属性的`AttributeName`属性指定了生成的 XML 属性的名称。`[XmlAttribute]`应用于你想要序列化为属性的公共成员。在我们的示例中，我们将`[XmlAttribute]`属性添加到了`EmployeeID`属性上。

### 在序列化过程中忽略公共成员

默认情况下，类的所有公共成员都会被序列化，但有时这并不是你想要的。例如，如果你在公共属性中存储信用卡信息，出于明显的安全原因，你可能不希望序列化它。可以通过使用`[XmlIgnore]`属性装饰公共成员，使其在序列化过程中被忽略。在我们的示例中，`HomePhone`属性被标记为此属性。

### 更改数组和数组元素名称

`Employee`类有一个名为`Emails`的属性，其类型为字符串数组。在默认命名方案下，当此属性被序列化时，会创建一个名为`Emails`的 XML 节点。该节点进一步包含子节点，每个子节点包含数组元素的值。子元素的名称与数组的数据类型相同（在我们的示例中是`<string>`）。你可以借助`[XmlArray]`和`[XmlArrayElement]`属性来改变这种行为。前者标记数组类型的公共成员，并指定该成员的 XML 元素名称。后者属性控制分配给各个数组成员的 XML 元素的名称。在我们的示例中，`Emails`属性将被序列化为`<EmailAddresses>`，并且每个数组元素将被包含在一个`<Email>`元素内。



# 在序列化过程中忽略空对象

`Employee` 类有一个 `Address` 属性，该属性属于对象类型。如果此属性为 null，`XmlSerializer` 仍会为其生成一个空的 XML 元素，但你可以使用 `[XmlElement]` 特性来改变这一行为。`[XmlElement]` 特性的 `IsNullable` 布尔属性指示当成员为 null 时是否生成空的 XML 元素。将此属性设置为 `true` 后，如果 `Address` 属性为 null，则不会生成空的 XML 元素。

# 更改枚举标识符

`EmployeeType` 枚举有两个值：`Permanent` 和 `Contract`。默认情况下，当序列化 `EmployeeType` 类型的成员时，这些枚举标识符的值会出现在序列化的 XML 中。`[XmlEnum]` 特性指定了用于序列化的替代值（而非实际的标识符名称），该特性应用于枚举标识符上。`[XmlEnum]` 特性的 `Name` 属性指定了将用于序列化（而非标识符名称）的文本。

# 使用 `DataContractSerializer` 序列化和反序列化对象

在前面的章节中，你使用了 `XmlSerializer` 类来序列化和反序列化对象。`XmlSerializer` 自 .NET Framework 1.1 版本起就已可用。随着 Windows Communication Foundation (WCF) 的出现，又添加了另一个名为 `DataContractSerializer` 的类，它也可用于 XML 序列化。`DataContractSerializer` 类是 WCF 服务的默认序列化器，但你也可以像使用 `XmlSerializer` 那样，用它来序列化和反序列化你的对象。

为了使用 `DataContractSerializer`，你需要为你的类添加几个特性：

*   该类必须使用 `[DataContract]` 特性进行修饰。
*   你想要序列化的类的每个成员都必须使用 `[DataMember]` 特性进行标记。未使用 `[DataMember]` 修饰的成员在序列化过程中将被忽略。

> **注意：** 我们将在第 10 章讨论 WCF 服务时，重新审视 `[DataContract]` 和 `[DataMember]` 特性。届时，你将更清楚地了解 WCF 如何使用这些特性。在此，只需说明它们是使用 `DataContractSerializer` 类序列化对象所必需的即可。

为了说明 `DataContractSerializer` 类的使用，你将开发一个与 `XmlSerializer` 类似的应用程序（见图 8-1）。当然，你需要修改 `Employee` 类以及序列化和反序列化 `Employee` 对象的代码，具体如下所述。

首先，打开 `Employee` 类并进行修改，如代码清单 8-17 所示。

```
[DataContract]
public class Employee
{
[DataMember]
public int EmployeeID { get; set; }
[DataMember]
public string FirstName { get; set; }
[DataMember]
public string LastName { get; set; }
[DataMember]
public string HomePhone { get; set; }
[DataMember]
public string Notes { get; set; }
}
代码清单 8-17.
使用 [DataContract] 和 [DataMember] 特性标记类
```

添加到 `Employee` 类上的 `[DataContract]` 特性表明 `Employee` 类是一个数据协定，可以被 `DataContractSerializer` 序列化。添加到 `Employee` 类属性上的 `[DataMember]` 特性表明该成员是数据协定的一部分，可以被 `DataContractSerializer` 序列化。

接下来，修改“序列化”按钮的 `Click` 事件处理程序，如代码清单 8-18 所示。

```
private void button1_Click(object sender, EventArgs e)
{
Employee emp = new Employee();
emp.EmployeeID = int.Parse(textBox1.Text);
emp.FirstName = textBox2.Text;
emp.LastName = textBox3.Text;
emp.HomePhone = textBox4.Text;
emp.Notes = textBox5.Text;
FileStream stream = new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Create);
DataContractSerializer serializer = new DataContractSerializer(typeof(Employee));
serializer.WriteObject(stream, emp);
stream.Close();
if (checkBox1.Checked)
{
Process.Start($"{Application.StartupPath}\\employee.xml");
}
}
代码清单 8-18.
使用 DataContractSerializer 序列化数据
```

代码清单 8-18 中显示的大部分代码对你来说应该很熟悉，除了用粗体标记的行。第一行粗体代码通过传递 `Employee` 类的类型信息创建了一个 `DataContractSerializer` 实例。第二行调用了 `DataContractSerializer` 的 `WriteObject()` 方法。`WriteObject()` 方法接受两个参数——一个用于写入数据的流对象，以及要序列化的对象。

如果你运行应用程序，在填写各个文本框后点击“序列化”按钮，生成的 XML 文档应类似于图 8-8。

![A160895_2_En_8_Fig8_HTML.jpg](img/A160895_2_En_8_Fig8_HTML.jpg)

图 8-8. 由 `DataContractSerializer` 序列化的 XML

为了反序列化之前使用 `DataContractSerializer` 序列化的 XML，你可以使用 `ReadObject()` 方法。代码清单 8-19 展示了“反序列化”按钮的 `Click` 事件处理程序，说明了 `ReadObject()` 的用法。

```
private void button2_Click(object sender, EventArgs e)
{
FileStream stream = new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Open);
DataContractSerializer serializer = new DataContractSerializer(typeof(Employee));
Employee emp = (Employee)serializer.ReadObject(stream);
stream.Close();
textBox1.Text = emp.EmployeeID.ToString();
textBox2.Text = emp.FirstName;
textBox3.Text = emp.LastName;
textBox4.Text = emp.HomePhone;
textBox5.Text = emp.Notes;
}
代码清单 8-19.
使用 DataContractSerializer 序列化数据
```

注意用粗体标记的代码。第一行通过传递 `Employee` 类的类型信息创建了一个 `DataContractSerializer` 实例。第二行随后调用了 `DataContractSerializer` 上的 `ReadObject()` 方法。要读取的流作为参数提供给 `ReadObject()`。`ReadObject()` 读取一个对象，然后将其强制转换为 `Employee` 类型。

如果你再次运行应用程序并点击“反序列化”按钮，你会发现所有文本框都填充了正确的值。

# 自定义序列化的 XML

你一定已经注意到，`DataContractSerializer` 默认使用类名和属性名作为生成的 XML 元素名称。你可以通过在 `[DataContract]` 和 `[DataMember]` 特性中指定名称来自定义 XML 元素名称。代码清单 8-20 展示了如何实现这一点。

```
[DataContract(Name ="MyEmployee")]
public class Employee
{
[DataMember(Name ="EmployeeCode")]
public int EmployeeID { get; set; }
[DataMember(Name = "FName")]
public string FirstName { get; set; }
[DataMember(Name = "LName")]
public string LastName { get; set; }
[IgnoreDataMember]
public string HomePhone { get; set; }
[DataMember(Name = "Remarks")]
public string Notes { get; set; }
}
代码清单 8-20.
自定义 XML 元素名称
```



`[DataContract]`属性现在将其`Name`属性指定为`MyEmployee`。因此，根元素名称将为`MyEmployee`。添加到`EmployeeID`、`FirstName`、`LastName`和`Notes`属性的`[DataMember]`属性分别将其`Name`属性设置为`EmployeeCode`、`FName`、`LName`和`Remarks`。`HomePhone`属性使用`[IgnoreDataMember]`属性进行修饰，表明`HomePhone`不会被序列化。

图 8-9 展示了刚刚讨论的自定义后生成的示例 XML。

![A160895_2_En_8_Fig9_HTML.jpg](img/A160895_2_En_8_Fig9_HTML.jpg)

**图 8-9.** XML 元素名称现已自定义

如您所见，XML 元素名称现在符合我们的`Name`属性。此外，`HomePhone`未被序列化。如果您反序列化此 XML，您会发现除`HomePhone`之外的所有文本框都按预期填充。`HomePhone`文本框因显而易见的原因保持为空。

## 使用 SoapFormatter 序列化和反序列化对象

在本章开头，您了解到基于格式（二进制、XML 和 SOAP）存在三种序列化风格。将对象序列化为二进制格式超出了本书的范围，并且您已经学习了如何使用`XmlSerializer`和`DataContractSerializer`类以 XML 格式序列化对象。现在是时候学习如何使用`SoapFormatter`类以 SOAP 格式序列化对象了。

> **注意**
> 本节中使用的`SoapFormatter`类现已视为过时。我们在此讨论它是因为一些较旧的应用程序可能仍在使用它。此外，它让您有机会熟悉 SOAP 格式，而无需深入了解 ASMX Web 服务或 WCF 服务的细节。

SOAP 是一种行业标准，构成了 Web 服务的支柱之一。尽管 SOAP 与 Web 服务一起被广泛使用，但您也可以将其用作对象序列化的编码格式。

当您使用`XmlSerializer`类序列化对象时，无需对类本身进行任何特殊处理。但是，当您想使用 SOAP 作为序列化格式时，必须使用`[Serializable]`属性标记您的类。只有这样，您的类才能被序列化。

`SoapFormatter`类负责处理以 SOAP 格式序列化对象的所有复杂细节。`SoapFormatter`类位于`System.Runtime.Serialization.Formatters.Soap`命名空间中，该命名空间物理上位于`System.Runtime.Serialization.Formatters.Soap.dll`程序集中。

让我们重新审视本章开始时开发的应用程序（见图 8-1），并对其进行修改以使用`SoapFormatter`代替`XmlSerializer`。应用程序的用户界面保持不变，但我们序列化和反序列化对象的方式有所不同。

首先，您需要使用`[Serializable]`属性标记`Employee`类。修改后的`Employee`类如清单 8-21 所示。

```
[Serializable]
public class Employee
{
    public int EmployeeID { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string HomePhone { get; set; }
    public string Notes { get; set; }
}
```

**清单 8-21.** 使用 `[Serializable]` 属性标记类

如您所见，`[Serializable]`属性是一个类级别的属性。因此，它被放置在`Employee`类的顶部，并将其标记为可序列化的类。清单 8-22 显示了“序列化”按钮的`Click`事件处理程序。这次代码使用了`SoapFormatter`类。

```
private void button1_Click(object sender, EventArgs e)
{
    Employee emp = new Employee();
    emp.EmployeeID = int.Parse(textBox1.Text);
    emp.FirstName = textBox2.Text;
    emp.LastName = textBox3.Text;
    emp.HomePhone = textBox4.Text;
    emp.Notes = textBox5.Text;
    FileStream stream =
        new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Create);
    SoapFormatter formatter = new SoapFormatter();
    formatter.Serialize(stream, emp);
    stream.Close();
    if (checkBox1.Checked)
    {
        Process.Start($"{Application.StartupPath}\\employee.xml");
    }
}
```

**清单 8-22.** 使用 `SoapFormatter` 类序列化对象

代码创建了一个`Employee`类的实例，并将其属性设置为文本框中输入的值。然后创建一个`FileStream`对象，并创建一个用于写入序列化数据的文件。接着创建一个`SoapFormatter`对象。`SoapFormatter`的`Serialize()`方法接受两个参数：一个是要写入序列化数据的流，另一个是要序列化的对象。此操作的对应部分在“反序列化”按钮的`Click`事件处理程序中执行，如清单 8-23 所示。

```
private void button2_Click(object sender, EventArgs e)
{
    FileStream stream =
        new FileStream($"{Application.StartupPath}\\employee.xml", FileMode.Open);
    SoapFormatter formatter = new SoapFormatter();
    Employee emp = (Employee)formatter.Deserialize(stream);
    textBox1.Text = emp.EmployeeID.ToString();
    textBox2.Text = emp.FirstName;
    textBox3.Text = emp.LastName;
    textBox4.Text = emp.HomePhone;
    textBox5.Text = emp.Notes;
    stream.Close();
}
```

**清单 8-23.** 使用 `SoapFormatter` 类进行反序列化

代码打开一个指向之前序列化对象时所用同一文件的流。然后创建一个`SoapFormatter`实例。`SoapFormatter`的`Deserialize()`方法读取流并反序列化对象。`Deserialize()`的返回值类型为`object`，因此需要将其类型转换为`Employee`类。检索到`Employee`对象后，其属性值被分配给相应的文本框。如果您运行应用程序并序列化`Employee`对象，您应该会看到类似于图 8-10 的输出。

![A160895_2_En_8_Fig10_HTML.jpg](img/A160895_2_En_8_Fig10_HTML.jpg)

**图 8-10.** 以 SOAP 格式序列化的对象

如您所见，XML 输出现在是 SOAP 格式。还提到了一些与 SOAP 相关的命名空间。请注意，XML 元素名称与属性名称不同，而是使用属性名称形成了唯一的元素名称。与本质上是浅层序列化的 XML 序列化不同，通过`SoapFormatter`类完成的 SOAP 序列化是深层序列化。它会序列化对象的私有、受保护和公共成员。

## 自定义 SOAP 序列化

在前一节中，您使用了 SOAP 序列化的默认行为来序列化和反序列化对象。如果需要，您也可以自定义 SOAP 序列化过程。有两种方法可以实现这一点：

*   实现`ISerializable`接口。
*   使用某些序列化和反序列化属性。

第一种方法自 .NET Framework 1.1 起可用。后一种方法是在 .NET 2.0 中引入的。在我们的示例中，我们将使用这两种方法来自定义序列化过程。

我们将使用在上一节中演示`SoapFormatter`类时开发的同一个应用程序。假设您想要自定义生成的 SOAP 消息中元素的名称。您还希望控制哪些属性被序列化。



最后，假设你还想保护序列化后的 XML 数据，防止普通用户轻易查看。你希望对正在序列化的数据实现 Base64 编码，这样普通读者就无法轻易读取文件内容。这些数据需要采用 Base64 编码方案进行编码，并在反序列化时进行解码。

打开你之前创建的 `Employee` 类，并为其实现 `ISerializable` 接口。作为实现的一部分，你需要做两件事：

-   实现 `GetObjectData()` 方法。
-   添加一个处理反序列化的构造函数。

清单 8-24 展示了添加到 `Employee` 类中的 `GetObjectData()` 方法。

```
public void GetObjectData(SerializationInfo info, StreamingContext context)
{
info.AddValue("EmpCode", EmployeeID, typeof(int));
info.AddValue("FName", FirstName, typeof(string));
info.AddValue("LName", LastName, typeof(string));
info.AddValue("Remarks", Notes, typeof(string));
}
清单 8-24.
添加到 Employee 类的 GetObjectData() 方法
```

`GetObjectData()` 方法有两个参数——`SerializationInfo` 和 `StreamingContext`。`GetObjectData()` 方法在你对 `SoapFormatter` 对象调用 `Serialize()` 方法后被调用。

`GetObjectData()` 内部的代码使用 `SerializationInfo` 对象的 `AddValue()` 方法来决定哪些值将被序列化。例如，第一次调用 `AddValue()` 指定了 `EmployeeID` 值将作为 `EmpCode` 元素被序列化。值的类型也通过第三个参数指定。请注意，我们没有序列化 `Employee` 类的 `HomePhone` 属性。其他属性分别被序列化为 `EmpCode`、`FName`、`LName` 和 `Remarks`。

接下来，向 `Employee` 类添加一个与清单 8-25 所示签名匹配的构造函数。当你调用 `SoapFormatter` 对象的 `Deserialize()` 方法时，将调用此构造函数。

```
protected Employee(SerializationInfo info, StreamingContext context)
{
EmployeeID = (int)info.GetValue("EmpCode", typeof(int));
FirstName = (string)info.GetValue("FName", typeof(string));
LastName = (string)info.GetValue("LName", typeof(string));
Notes = (string)info.GetValue("Remarks", typeof(string));
HomePhone = "";
}
清单 8-25.
处理反序列化的构造函数
```

该构造函数接受与 `GetObjectData()` 方法相同的两个参数。此构造函数的目的是检索先前序列化的值并将其分配给属性。

这是通过 `SerializationInfo` 类的 `GetValue()` 方法完成的。`GetValue()` 方法接受要检索的值关联的名称及其数据类型。检索到值后，将其强制转换并分配给正在构造的 `Employee` 对象的相应属性。请注意，`HomePhone` 属性被分配了一个空字符串值，因为我们在序列化过程中忽略了它。

现在，向前面的应用程序添加两个名为 `Encode()` 和 `Decode()` 的辅助函数，如清单 8-26 所示。

```
private string Encode(string str)
{
byte[] data = ASCIIEncoding.ASCII.GetBytes(str);
return Convert.ToBase64String(data);
}
private string Decode(string str)
{
byte[] data=Convert.FromBase64String(str);
return ASCIIEncoding.ASCII.GetString(data);
}
清单 8-26.
使用 Base64 编码对数据进行编码和解码
```

确保将这些辅助方法添加到 `Employee` 类中。`Encode()` 函数接受一个需要以 Base64 格式编码的字符串。然后，它使用 `ASCIIEncoding` 类的 `GetBytes()` 方法将该字符串转换为字节数组。接着，将该字节数组提供给 `Convert` 类的 `ToBase64String()` 方法，该方法返回一个表示所提供字节数组的 Base64 编码字符串。

`Decode()` 函数接受一个需要解码回纯文本字符串表示的 Base64 编码字符串。然后，它调用 `Convert` 类的 `FromBase64String()` 方法，并将提供的 Base64 字符串传递给它。`FromBase64String()` 方法返回一个字节数组，表示所提供字符串的解码版本。通过使用 `ASCIIEncoding` 类的 `GetString()` 方法，将该字节数组转换为字符串。

现在，我们需要向 `Employee` 类添加四个方法，如清单 8-27 所示。

```
[OnSerializing]
public void OnSerializing(StreamingContext context)
{
FirstName = Encode(FirstName);
LastName = Encode(LastName);
HomePhone = Encode(HomePhone);
Notes = Encode(Notes);
}
[OnSerialized]
public void OnSerialized(StreamingContext context)
{
FirstName = Decode(FirstName);
LastName = Decode(LastName);
HomePhone = Decode(HomePhone);
Notes = Decode(Notes);
}
[OnDeserializing]
public void OnDeserializing(StreamingContext context)
{
//此处无代码
}
[OnDeserialized]
public void OnDeserialized(StreamingContext context)
{
FirstName = Decode(FirstName);
LastName = Decode(LastName);
HomePhone = Decode(HomePhone);
Notes = Decode(Notes);
}
清单 8-27.
自定义 SOAP 序列化和反序列化
```

这四个方法分别用 `[OnSerializing]`、`[OnSerialized]`、`[OnDeserializing]` 和 `[OnDeserialized]` 属性标记。这些属性允许你通过使用前置和后置方法来定制序列化和反序列化过程：

-   标记有 `[OnSerializing]` 的方法在数据被序列化之前由序列化框架自动调用。
-   标记有 `[OnSerialized]` 的方法在序列化完成时被调用。
-   类似地，标记有 `[OnDeserializing]` 和 `[OnDeserialized]` 的方法分别在反序列化操作之前和之后被调用。

所有这些方法都必须接受一个 `StreamingContext` 类型的参数。`StreamingContext` 参数提供了关于序列化或反序列化过程的额外信息。

在我们的示例中，`OnSerializing()` 方法调用我们之前创建的 `Encode()` 辅助方法，将属性值编码为 Base64 格式。因此，被序列化的数据不是纯文本字符串，而是 Base64 字符串。序列化完成后，我们可能仍然需要相同数据的纯文本字符串格式。这就是为什么在 `OnSerialized()` 方法中调用 `Decode()` 方法的原因。

在我们的示例中，`OnDeserializing()` 方法不包含任何代码。但是，如果你想在反序列化发生之前执行一些代码，你可以在此方法中添加自定义逻辑。先前序列化的数据被反序列化后，应该以纯文本字符串格式（而非 Base64 格式）提供值。因此，`OnDeserialized()` 方法调用 `Decode()` 并将 Base64 值转换为纯文本。图 8-11 显示了序列化后的示例 SOAP 数据。

![A160895_2_En_8_Fig11_HTML.jpg](img/A160895_2_En_8_Fig11_HTML.jpg)

图 8-11.

序列化后的 Base64 编码数据

请注意整个数据是如何以 Base64 格式序列化的。同时注意元素名称是如何从 `GetObjectData()` 方法中指定的值中选取的。

如果你点击“反序列化”按钮，你会发现除了 `HomePhone` 之外的所有文本框都填充了正确的值。这是因为我们在序列化过程中忽略了 `HomePhone`。

## 总结

在本章中，我们详细研究了 XML 序列化过程。.NET Framework 本身在许多地方（包括 Web 服务和 WCF 服务）都使用了序列化。`XmlSerializer`、`DataContractSerializer` 和 `SoapFormatter` 这三个类允许你在 XML 和 SOAP 中序列化对象。`XmlSerializer` 被 XML Web 服务用于执行序列化。`DataContractSerializer` 被 WCF 服务和 Web API 用于执行序列化。



# XML 序列化与 Web 服务

使用 `XmlSerializer` 进行的 XML 序列化可以通过 `[XmlRoot]` 和 `[XmlElement]` 等各种属性进行自定义。使用 `DataContractSerializer` 进行的 XML 序列化可以通过 `[DataContract]` 和 `[DataMember]` 等属性进行自定义。使用 `SoapFormatter` 进行的 SOAP 序列化可以通过实现 `ISerializable` 接口进行自定义。你还可以使用 `[OnSerializing]` 和 `[OnDeserialized]` 等属性来控制数据的前期处理和后期处理。

在下一章中，你将学习 XML Web 服务。你还将了解更多关于 SOAP 协议及相关标准的知识。

## 9. Web 服务中的 XML

分布式应用程序开发的概念并不新鲜。诸如分布式组件对象模型（DCOM）、远程方法调用（RMI）和公共对象请求代理体系结构（CORBA）等分布式技术已经存在多年。然而，这些技术中没有一种是明确的行业标准。这正是基于标准的服务介入之处。服务将某些功能作为 API（应用程序编程接口）公开，供客户端使用。客户端与服务之间的数据传输通常以双方都知晓的格式（例如二进制、SOAP、XML 和 JSON）进行。

.NET Framework 允许你通过三种主要方式构建服务——Web 服务（也称为 ASMX Web 服务或 XML Web 服务）、Windows Communication Foundation（WCF）和 Web API。这些框架是根据各自时代流行的行业趋势和需求在不同时间点开发的。Web 服务允许你通过 HTTP 构建基于 SOAP 的服务。WCF 是一个通用的服务开发框架，可以处理各种通信通道（如 TCP 和 HTTP）以及格式（如二进制、SOAP、XML 和 JSON）。Web API 是一个用于构建基于 HTTP 的 RESTful 服务的框架。本章讨论第一种类型——Web 服务。另外两种类型将在下一章讨论。

需要注意的是，Web 服务现在被认为是较旧的服务开发方式。尽管 .NET Framework 和 Visual Studio 仍然支持它们，但现代应用程序更倾向于使用 WCF 和 Web API 而非 Web 服务。然而，本章仍然讨论 Web 服务，因为这将使你熟悉基于 XML 的协议和标准，如 SOAP 和 WSDL。

请记住，本章的目的并非详细教授你 Web 服务开发。它主要侧重于构建基本的数据驱动型 ASMX Web 服务以及 XML 所扮演的角色。具体来说，你将学习以下主题：

- 什么是 Web 服务
- 使用 .NET Framework 创建和使用 Web 服务
- 什么是 SOAP 以及 Web 服务如何使用它
- 什么是 WSDL 及其用途

## 什么是 Web 服务？

借助你可能使用 .NET Framework 构建的组件，可以最好地理解 Web 服务的概念。什么是组件？组件是可重用的软件片段，为你的应用程序提供特定功能。例如，为银行应用程序开发的组件可能提供贷款计算、利息计算等服务。如果你在其他任何地方需要相同的业务逻辑，这样的组件将非常有用。组件还将你的业务逻辑与应用程序的其余部分隔离开来。此类组件不向你的应用程序提供任何用户界面。它们只是向你提供所需的服务。

通常，组件与你的应用程序位于同一台机器上。如果它们要位于完全独立的服务器上呢？如果涉及的网络不是局域网而是互联网呢？如果你想在 Unix 机器上托管组件并从 Windows 机器上使用它们呢？这就是 Web 服务发挥作用的地方。

你可以将 Web 服务视为驻留在 Web 服务器上的组件，而应用程序通过网络使用它们。更正式地说，Web 服务可以定义为一组可编程的 API，可以通过网络使用 XML、SOAP 和 HTTP 进行调用。

Web 服务是一种行业标准，没有哪家公司拥有 Web 服务。三个标准——XML、SOAP 和 HTTP——是 Web 服务基础设施的支柱。以下是关于 Web 服务需要记住的一些要点：

- Web 服务标准是与平台无关的行业标准。
- Web 服务不提供任何用户界面。它们仅为你的应用程序提供功能或服务。
- Web 服务使用 XML、SOAP 和 HTTP 作为通信协议。
- Web 服务使用与 Web 应用程序相同的请求-响应模型。
- Web 服务与其客户端之间的所有通信都以纯文本格式进行。
- 只要客户端与该服务器具有网络连接，Web 服务就可以驻留在任何 Web 服务器上。
- Web 服务及其客户端可以使用完全不同的平台开发。例如，你可以使用 .NET Framework 开发 Web 服务，并在 Java 应用程序中使用它。
- .NET Framework 下的 Web 服务也称为 ASMX Web 服务，这是由于其 Web 服务文件使用的文件扩展名（`*.asmx`）。

## 创建和使用 Web 服务

构建 Web 服务需要三个基本步骤：

- 创建 Web 服务
- 为 Web 服务创建代理
- 创建使用该 Web 服务的客户端应用程序

现代软件开发平台在执行远程通信时通常会引入代理的概念。代理是一个代表其他实体的实体，并向你的客户端应用程序伪装代理本身即是实际的 Web 服务。通过这样做，代理使你免受底层网络编程细节（例如套接字编程、底层协议、通信格式和安全性）的影响。你的客户端应用程序从不直接与 Web 服务通信。所有通信（请求和响应）都通过代理进行路由。

如果代理想要伪装代理本身即是 Web 服务，它必须看起来像 Web 服务。这需要 Web 服务的详细描述或元数据。Web 服务标准提供了所谓的 Web 服务描述语言（WSDL）。WSDL 是一种描述 Web 服务的 XML 方言，列出了诸如 Web 服务公开的函数、其参数、数据类型和返回值等详细信息。代理是使用 Web 服务的此 WSDL 文档生成的。

.NET Framework Web 服务使用的文件扩展名是 `.asmx`。Web 服务的 `.asmx` 文件可以像 ASP.NET Web Forms 一样拥有代码隐藏文件。

### 创建 Web 服务

要使用 Visual Studio 创建 Web 服务，你需要创建一个名为 `EmployeeWebService` 的新 Web 应用程序，然后向其添加一个 ASMX Web 服务。图 9-1 显示了 Visual Studio 的“新建项目”对话框。

![A160895_2_En_9_Fig1_HTML.jpg](img/A160895_2_En_9_Fig1_HTML.jpg)

**图 9-1.** 在 Visual Studio 中创建新的 Web 应用程序项目

选择 ASP.NET Web 应用程序作为项目类型并单击“确定”后，选择“空”作为项目模板。同时确保选中“Web Forms”复选框。此对话框如图 9-2 所示。

![A160895_2_En_9_Fig2_HTML.jpg](img/A160895_2_En_9_Fig2_HTML.jpg)

**图 9-2.** 使用空项目模板创建 Web Forms 项目

创建项目后，在项目根文件夹下添加一个名为 `Services` 的文件夹。然后右键单击 Services 文件夹，选择“添加” ➤ “新建项”。这将打开“添加新项”对话框，如图 9-3 所示。

![A160895_2_En_9_Fig3_HTML.jpg](img/A160895_2_En_9_Fig3_HTML.jpg)

**图 9-3.**



# 向项目中添加新的 Web 服务 (ASMX)

搜索 Web 服务，或从列表中定位 Web 服务条目。将 Web 服务名称指定为 `EmployeeManager.asmx`，然后点击“添加”按钮。

现在，你应该能看到 `EmployeeManager.asmx` 及其代码隐藏文件 `EmployeeManager.asmx.cs`。`.asmx` 文件包含清单 9-1 所示的标记。

```
清单 9-1.
@WebService 指令
```

`@WebService` 指令指明这是一个 Web 服务。请注意，`CodeBehind` 属性指向 `EmployeeManager.asmx.cs` 文件。`Class` 属性指定了 `CodeBehind` 文件中包含 Web 服务功能的类。如果你打开 `EmployeeManager.asmx.cs` 文件，应该会看到类似清单 9-2 的内容。

```
[WebService(Namespace = "http://tempuri.org/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
public class EmployeeManager : System.Web.Services.WebService
{
[WebMethod]
public string HelloWorld()
{
return "Hello World";
}
}
清单 9-2.
Web 服务类
```

这里我们有一个名为 `EmployeeManager` 的类，它继承自 `System.Web.Services.WebService` 类。实际上，继承 `WebService` 类并非强制要求，但这样做可以为你提供额外的功能，例如状态维护。在这个类内部，我们有一个名为 `HelloWorld()` 的公共方法。该方法本身并没有什么特别之处——你一定在自己的应用程序中编写过许多类似的方法。然而，使其特殊的是 `WebMethod` 属性，该属性使方法可通过网络调用——也就是说，客户端应用程序可以通过网络调用此方法。你的类可以包含任意数量的公共或私有方法。但是，只有那些公共的并且带有 `WebMethod` 属性的方法才可通过网络调用。

请注意，`Service` 类带有 `[WebService]` 和 `[WebServiceBinding]` 属性。`[WebService]` 属性用于指定关于 Web 服务的一些额外信息，例如其描述和命名空间。`Namespace` 属性指示用于 XML Web 服务的默认 XML 命名空间。XML 命名空间允许你唯一地标识 XML 文档中的元素和属性。每个 Web 服务都需要有一个唯一的 XML 命名空间来标识自身，以便客户端应用程序能够将其与其他 Web 服务区分开来。默认情况下，此命名空间设置为 `http://tempuri.org/`，但建议你将其更改为其他 URI。例如，你可以使用公司的域名作为命名空间。请注意，尽管很多时候 XML 命名空间是 URL，但它们不必指向 Web 上的实际资源。`[WebServiceBinding]` 属性指定该服务使用的 WSDL 绑定。你可以将 WSDL 绑定视为定义一组 Web 服务操作的接口。`ConformsTo` 属性指定 Web 服务互操作性 (WSI) 规范。WS-I 组织为跨多个平台的 Web 服务互操作性提供了指导方针。

运行应用程序，你应该会看到类似图 9-4 的内容。

![A160895_2_En_9_Fig4_HTML.jpg](img/A160895_2_En_9_Fig4_HTML.jpg)

图 9-4.

Web 服务帮助页面

你可能想知道，既然我们知道 Web 服务没有用户界面，为什么我们的 Web 服务会显示这个用户界面。实际上，这并不是 Web 服务的用户界面。这个界面被称为 Web 服务帮助页面，它允许你测试你的 Web 服务。由于 Web 服务本身没有用户界面，你或你的客户端如何测试它们以查看其功能是否正常呢？为了在这种情况下帮助你，ASP.NET 会自动生成这些帮助页面。在帮助页面的顶部，你会看到一个标题为“服务说明”的链接。只需点击它，就会显示你的 Web 服务的 WSDL（见图 9-5）。

![A160895_2_En_9_Fig5_HTML.jpg](img/A160895_2_En_9_Fig5_HTML.jpg)

图 9-5.

Web 服务的 WSDL

看一下地址栏。你在查询字符串中看到 `WSDL` 了吗？这就是如何手动检索任何 ASP.NET Web 服务的 WSDL 的方法。只需在 Web 服务 URL 的末尾附加 `WSDL`，即可获得 WSDL。点击“后退”按钮返回上一页。你会注意到 Web 方法（操作）的列表。点击 `HelloWorld` Web 方法。你将进入另一个帮助页面，在此页面中可以执行此 Web 方法（见图 9-6）。

![A160895_2_En_9_Fig6_HTML.jpg](img/A160895_2_En_9_Fig6_HTML.jpg)

图 9-6.

调用 Web 方法

在点击“调用”按钮之前，先看看它下面的内容。你应该会看到标记，如清单 9-3 和 9-4 所示。

```
POST /EmployeeWebService/EmployeeManager.asmx HTTP/1.1
Host: localhost
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/HelloWorld"

清单 9-3.
SOAP 请求
```

```
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

string

清单 9-4.
SOAP 响应
```

这两个块表示发送到 Web 服务的 SOAP 请求和从 Web 服务接收到的 SOAP 响应。如你所见，SOAP 请求和响应包含一个名为 `<soap:Envelope>` 的标签。其中有一个名为 `<soap:Body>` 的必需标签。`Body` 标签包含正在传递或返回的 XML 数据。在 `<soap:Envelope>` 标签内，可以有一个可选的 `<soap:Header>` 标签，用于向 Web 服务传递任意数据。

现在点击“调用”按钮。帮助页面将执行 Web 方法并打开另一个窗口以显示 Web 方法的响应（见图 9-7）。

![A160895_2_En_9_Fig7_HTML.jpg](img/A160895_2_En_9_Fig7_HTML.jpg)

图 9-7.

Hello World 响应

现在关闭浏览器并返回 Visual Studio。修改 `HelloWorld()` 方法，如清单 9-5 所示。

```
[WebMethod]
public string HelloWorld(string name)
{
return "Hello " + name;
}
清单 9-5.
带字符串参数的 Web 方法
```

这里我们向 `HelloWorld()` 方法添加了一个字符串参数。该方法现在返回 `Hello` 与提供的名称拼接后的结果。再次运行 Web 服务。这次你应该会看到一个帮助页面，如图 9-8 所示，用于调用 Web 方法。

![A160895_2_En_9_Fig8_HTML.jpg](img/A160895_2_En_9_Fig8_HTML.jpg)

图 9-8.

使用字符串参数调用 Web 方法

ASP.NET 会自动为你生成一个文本框来输入参数。当然，这只适用于原始数据类型，例如字符串和整数。对于数组、对象或集合参数，ASP.NET 将无法做到这一点。

## 为 Web 方法设置描述

你可以通过使用 `WebMethod` 属性的 `Description` 属性为 Web 方法设置描述。此描述将显示在帮助页面上。清单 9-6 中的代码说明了其用法。


```csharp
[WebMethod(Description = "这是对 Web 方法的描述")]
public string HelloWorld()
{
    return "Hello World";
}
```
*列表 9-6. 使用 Description 属性*

## 添加用于 CRUD 功能的 Web 方法

现在让我们添加一些更有意义的 Web 方法，并执行一些数据库操作。

在本节中，您将为 `EmployeeManager` Web 服务添加五个 Web 方法。这些方法将实现 CRUD（创建、读取、更新和删除）功能，并对 Northwind 数据库的 `Employees` 表执行相应的数据库操作。

本示例将使用 Entity Framework (EF) 代码优先方法来执行数据库操作。许多现代应用程序都使用 Entity Framework 来处理数据库任务。我们在此使用 EF 只是为了节省时间并简化代码。如果您愿意，也可以使用 ADO.NET 代码来代替 Entity Framework。

> **注意**  
> 尽管本节未使用任何高级 EF 概念，但假定您已基本熟悉 Entity Framework 代码优先方法。如果您不熟悉，建议在继续本节之前先学习 EF 代码优先的基础知识。

确保在解决方案资源管理器中打开了刚刚创建的项目。请注意，项目根目录下有一个 `Models` 文件夹。我们将使用此文件夹来存储 Entity Framework 模型。右键单击 `Models` 文件夹，然后从快捷菜单中选择 **添加 ➤ 新建项**。在 **添加新项** 对话框中，选择 **ADO.NET 实体数据模型** 条目（参见图 9-9）。

![A160895_2_En_9_Fig9_HTML.jpg](img/A160895_2_En_9_Fig9_HTML.jpg)

*图 9-9. 添加 EF 数据模型*

将模型名称指定为 `Northwind`，然后单击 **添加** 按钮。这将打开一个向导，如图 9-10 所示。

![A160895_2_En_9_Fig10_HTML.jpg](img/A160895_2_En_9_Fig10_HTML.jpg)

*图 9-10. 使用代码优先方法生成上下文*

此对话框允许您选择如何创建上下文。选择 **来自数据库的 Code First** 选项，然后单击 **下一步**。

下一个对话框（参见图 9-11）允许您指定数据库连接字符串信息。根据您的数据库设置和安全凭据输入这些详细信息。准备就绪后，单击 **下一步**。

![A160895_2_En_9_Fig11_HTML.jpg](img/A160895_2_En_9_Fig11_HTML.jpg)

*图 9-11. 指定数据库连接字符串详细信息*

向导的下一步（参见图 9-12）允许您选择一个或多个要使用的数据库表。在我们的示例中，您只需要一个表——`Employees`。选择该表并完成向导。

![A160895_2_En_9_Fig12_HTML.jpg](img/A160895_2_En_9_Fig12_HTML.jpg)

*图 9-12. 选择 Employees 表*

成功完成向导后，会将两个文件添加到 `Models` 文件夹中——`Northwind.cs` 和 `Employee.cs`。前者包含一个继承自 `DbContext` 的类，后者包含 `Employee` 实体类。

由于我们只对五个列感兴趣——`EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`——请从 `Employee` 实体类中删除所有其他属性。列表 9-7 显示了最终的 `Employee` 类。

```csharp
public partial class Employee
{
    public int EmployeeID { get; set; }
    public string LastName { get; set; }
    public string FirstName { get; set; }
    public string HomePhone { get; set; }
    public string Notes { get; set; }
}
```
*列表 9-7. 最终的 Employee 实体类*

`Employee` 类包含五个公共属性，这些属性映射到 `Employees` 表的相应列。此外，修改 `Northwind` 上下文类以匹配列表 9-8。

```csharp
public partial class Northwind : DbContext
{
    public Northwind()
        : base("name=Northwind")
    {
    }

    public virtual DbSet<Employee> Employees { get; set; }
}
```
*列表 9-8. Northwind 上下文类*
```


