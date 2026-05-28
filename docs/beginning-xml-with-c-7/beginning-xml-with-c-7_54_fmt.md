# 13. 使用 LINQ to XML

传统上，软件系统使用不同的方法从不同的数据存储中访问数据。例如，为了从关系数据库、平面文件和 XML 文件中访问数据，开发人员需要学习和掌握不同的对象模型。这些对象模型在使用语法和底层哲学上通常完全不同。从 .NET Framework 3.5 开始，Microsoft 引入了语言集成查询 (LINQ) 技术，简化了使用不同数据源时涉及的麻烦。LINQ 主要有三种形式：LINQ to Objects、LINQ to ADO.NET 和 LINQ to XML。

本章涵盖了 LINQ to XML 的特性，并简要介绍了 LINQ 的基础知识。但请记住，任何对 LINQ 的详细讨论都超出了本书的范围。本章仅限于以下主题：
- LINQ 表达式简介
- LINQ to XML 的功能
- 何时使用 LINQ to XML
- 使用 LINQ to XML 加载和保存 XML 文档
- 使用 LINQ to XML 操作 XML 文档
- 使用 LINQ to XML 验证 XML 文档
- 使用 LINQ to XML 转换 XML 文档

## LINQ 概述

假设你正在开发一个复杂的应用程序，该应用程序需要处理存储在 SQL Server、逗号分隔文件、内存集合和 XML 文件中的数据。你的任务是开发一组类，用于在这些数据存储中读写数据。你可能已经猜到，你最终可能会得到多种数据访问策略和对象模型，每种都专门针对特定类型的数据源。如果你能对所有数据源使用一种统一的数据访问方式，那岂不是很好？这就是 LINQ 的意义所在。LINQ 提供了一种统一的方式来访问驻留在内存集合、数据库和 XML 文件中的数据。图 13-1 展示了 LINQ 的整体架构。

![A160895_2_En_13_Fig1_HTML.jpg](img/A160895_2_En_13_Fig1_HTML.jpg)

图 13-1. LINQ 的架构

LINQ 架构的最底层由支持 LINQ 的数据源组成。支持 LINQ 的数据源通常是实现了 `IEnumerable<T>` 或 `IQueryable<T>` 泛型接口的对象。你可能会想，关系数据库和 XML 文件如何实现这些接口；LINQ to ADO.NET 和 LINQ to XML 类提供了所有必要的基础设施，用于将数据从这些源提取到实现了 `IEnumerable<T>` 或 `IQueryable<T>` 接口的集合中。

.NET Framework 提供了所谓的标准查询运算符，它们可以针对任何支持 LINQ 的数据源工作，并提供诸如查询、过滤、排序和分组数据等功能。你可以直接在 LINQ 数据源上使用标准查询运算符。然而，为了让事情更简单，C# 提供了语言关键字和构造，用于原生地执行 LINQ 任务。这意味着查询底层数据存储现在已成为 C# 编程语言本身集成的功能。使用这些功能，你可以编写所谓的 LINQ 查询表达式或 LINQ 查询。

> **注意：** 尽管你可以使用标准查询运算符来处理支持 LINQ 的数据源，但在本章中，我将使用 C# 语言关键字来编写 LINQ 查询。

## 使用 LINQ 查询

为了感受 LINQ 在代码层面的工作方式，让我们开发一个简单的示例。通过这个示例，你将学习如何对泛型集合进行分组、排序、过滤和选择数据。示例应用程序如图 13-2 所示。

![A160895_2_En_13_Fig2_HTML.jpg](img/A160895_2_En_13_Fig2_HTML.jpg)

图 13-2. 基本的 LINQ 操作

该应用程序用 `Employees` 表中的数据填充一个 `Employee` 对象的泛型列表。应用程序的用户界面由一系列组合框组成，这些组合框列出了 `Employee` 表的列（`EmployeeID`、`FirstName`、`LastName`、`BirthDate` 和 `Country`）。要对列表中的数据进行分组、排序、过滤和选择，你可以从组合框中选择所需的字段，然后单击“显示”按钮。相应操作的结果会显示在一个只读的 `TextBox` 控件中。

在深入了解 LINQ 查询的细节之前，你首先需要创建 `Employee` 类。清单 13-1 展示了 `Employee` 类的完整代码。

```csharp
public class Employee
{
    public int EmployeeID { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime BirthDate { get; set; }
    public string Country { get; set; }
    public static List<Employee> GetEmployees()
    {
        SqlConnection cnn = new SqlConnection(@"data source=.\sqlexpress;
initial catalog=northwind;integrated security=true");
        cnn.Open();
        SqlCommand cmd = new SqlCommand(
            "SELECT employeeid,firstname,lastname,birthdate,country FROM employees");
        cmd.Connection = cnn;
        SqlDataReader reader = cmd.ExecuteReader();
        List<Employee> items = new List<Employee>();
        while (reader.Read())
        {
            Employee item = new Employee();
            item.EmployeeID = reader.GetInt32(0);
            item.FirstName = reader.GetString(1);
            item.LastName = reader.GetString(2);
            item.BirthDate = reader.GetDateTime(3);
            item.Country = reader.GetString(4);
            items.Add(item);
        }
        reader.Close();
        cnn.Close();
        return items;
    }
}
```

清单 13-1. `Employee` 类

`Employee` 类包含五个公共属性，即 `EmployeeID`、`FirstName`、`LastName`、`BirthDate` 和 `Country`。静态方法 `GetEmployees()` 连接到 Northwind 数据库，并从 `Employees` 表中获取所有记录。然后将这些值填充到一个 `Employee` 对象列表中。最后，将该列表返回给调用者。

创建 `Employee` 类后，你可以从窗体的 `Load` 事件中调用其 `GetEmployees()` 方法（参见清单 13-2）。

```csharp
List employees = null;
private void Form1_Load(object sender, EventArgs e)
{
employees = Employee.GetEmployees();
}
```

清单 13-2. 将 Employee 对象存储到泛型列表中

请注意，在清单 13-2 中，泛型列表是在类级别声明的，因为多个函数需要访问这些数据。窗体的 `Load` 事件处理程序仅调用 `GetEmployees()` 方法，并将返回的数据存储到列表中。

## 使用 LINQ 对数据进行分组

清单 13-3 展示了“显示”按钮的 `Click` 事件处理程序，该程序根据所选字段对数据进行分组。

```markdown
# 使用 LINQ 对数据进行分组

```csharp
private void button1_Click(object sender, EventArgs e)
{
    txtResults.Clear();
    if (comboBox1.SelectedItem.ToString() == "Country")
    {
        var result = from employee in employees
                     group employee by employee.Country;
        foreach (var group in result)
        {
            OutputResults("Group :" + group.Key);
            foreach (Employee emp in group)
            {
                OutputResults(emp);
            }
        }
    }
    ...
}
```

代码首先确定用于分组的字段（此处我们展示了处理国家/地区字段的代码）。然后，它构建一个 `LINQ` 查询表达式，根据该字段对列表中的项目进行分组。请注意，代码中使用了 C# 语言扩展 `var`、`from` 和 `group` 关键字来支持 `LINQ`。在使用 `LINQ` 时，编写查询时通常无法确定查询的返回类型。为了表示这种匿名类型，C# 使用了 `var` 关键字。随后的 `LINQ` 查询表明，您希望从 `employees` 集合中获取所有项目，并按 `Country` 值对它们进行分组。在运行时，此 `LINQ` 查询会返回一个字典。

外层的 `foreach` 循环遍历该字典中的所有项目。每次迭代时，都会使用 `OutputResults()` 辅助方法（稍后讨论）将字典项的键输出到文本框中。内层的 `foreach` 循环遍历组中的所有员工，并将其详细信息输出到文本框中。清单 13-3 仅展示了针对 `Country` 字段的代码，但其他字段将遵循相同的结构。`OutputResults()` 辅助方法有两个重载，如清单 13-4 所示。

```csharp
private void OutputResults(Employee emp)
{
    txtResults.Text += "[" + emp.EmployeeID + "] ";
    txtResults.Text += emp.FirstName + " " + emp.LastName +
        "(" + emp.BirthDate.ToShortDateString() + ")," +
        emp.Country + "\r\n";
}
private void OutputResults(string msg)
{
    txtResults.Text += msg + "\r\n";
}
```

`OutputResults()` 辅助方法的第一个重载接受一个 `Employee` 对象，并将其属性值追加到文本框内容中。第二个重载仅接受一个字符串值，并将其追加到文本框内容中。

# 使用 LINQ 对数据进行排序

现在让我们实现排序功能。排序操作在第二个“显示”按钮的 `Click` 事件处理程序中完成。该事件处理程序的部分代码如清单 13-5 所示。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    txtResults.Clear();
    if (comboBox2.SelectedItem.ToString() == "Country")
    {
        var result = from employee in employees
                     orderby employee.Country
                     select employee;
        foreach (var employee in result)
        {
            OutputResults(employee);
        }
    }
    ...
}
```

`LINQ` 查询中的 `orderby` 子句根据指定的字段对结果进行排序。清单 13-5 中的代码根据 `Country` 值对数据进行排序。请注意 `select` 关键字的使用，它决定了要获取的内容。我们将在后续章节中重新讨论 `select` 关键字。然后，`foreach` 循环遍历结果并将其输出到文本框中。

# 使用 LINQ 对数据进行筛选

员工列表包含系统中所有员工的详细信息。通常，您需要根据某些条件处理总数据的一个子集。`LINQ` 查询的 `where` 子句允许您根据某些条件筛选数据。在我们的示例中，第三个“显示”按钮的 `Click` 事件处理程序根据相应文本框中输入的条件筛选员工列表。相关代码的一部分如清单 13-6 所示。

```csharp
private void button3_Click(object sender, EventArgs e)
{
    txtResults.Clear();
    if (comboBox3.SelectedItem.ToString() == "Country")
    {
        var result = from employee in employees
                     where employee.Country==textBox1.Text
                     select employee;
        foreach (var employee in result)
        {
            OutputResults(employee);
        }
    }
    ...
}
```

清单 13-6 中的代码根据文本框中提供的特定国家/地区筛选员工列表。我们的示例使用了 C# 的 `==` 运算符。您还可以使用 `&&`（与）和 `||`（或）运算符来创建更复杂的条件。然后，结果会像之前一样输出到文本框中。

# 使用 LINQ 对数据进行投影

到目前为止，在所有 `LINQ` 查询中，我们都获取了整个 `Employee` 实例。如果我们只想要 `Employee` 实例的一部分或某些计算后的数据，该怎么办？这时 `select` 子句就派上用场了。`select` 子句可用于控制结果的形状（也称为投影）。在我们的示例中，输出字段的组合框决定了输出中将返回哪些字段。输出的实际形状由第四个“显示”按钮的 `Click` 事件中的 `LINQ` 查询决定（参见清单 13-7）。

```csharp
private void button4_Click(object sender, EventArgs e)
{
    txtResults.Clear();
    if(comboBox4.SelectedIndex==0)
    {
        var result = from employee in employees
                     select new
                     { employee.EmployeeID, employee.FirstName, employee.LastName };
        foreach (var emp in result)
        {
            OutputResults("[" + emp.EmployeeID + "] " +
                emp.FirstName + " " + emp.LastName);
        }
    }
    ...
}
```

代码首先确定要选择 `Employee` 对象的哪些字段。然后，它构造一个新的匿名对象，该对象包含 `EmployeeID`、`FirstName` 和 `LastName` 属性。结果随后输出到文本框中。

现在您可以运行应用程序并测试这些 `LINQ` 查询的工作方式。

# 经典 XML 技术与 LINQ to XML 的对比

既然您对 `LINQ` 有了一定的了解，那么让我们将重点转向 `LINQ to XML`。在深入实际编码之前，了解经典 `XML` 技术（`XML DOM`、`XSLT`、`XSD` 等）与 `LINQ to XML` 之间的关键区别将大有裨益。以下各节总结了这些关键区别。

## 处理 XML 片段

在诸如 `XML DOM` 之类的经典 `XML` 技术中，您主要处理的是 `XML` 文档，因此需要从上到下访问 `XML` 数据。这种机制并非在所有场景中都理想，因为在处理 `XML` 时，您的主要关注点是元素和属性。然而，使用传统的 `DOM` 方法，您会增加一层额外的复杂性。`LINQ to XML` 允许您直接处理 `XML` 元素和属性，而无需关心文档节点。这种直接访问方式使您能够更轻松地处理由元素和属性组成的 `XML` 片段。

## XML 树的可视化构建

在使用 `XML DOM` 时，您需要创建 `XML` 文档的各个部分（元素、属性、文本节点等），然后将它们添加到文档中。这种创建 `XML` 文档的方式无法提供关于文档嵌套的任何视觉提示。`LINQ to XML` 提供了所谓的功能构造，它允许您以一种能够直观展示 `XML` 结构嵌套方式的方法来创建 `XML` 树，您将在本章后面看到这一点。

## 命名空间处理的简便性
```