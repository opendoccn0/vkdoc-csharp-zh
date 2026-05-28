# 使用 Web API 创建和使用服务

- 使用 Web API 创建和使用服务
- 配置 Web API 以使用 XML 格式

> **注意**：本章并非旨在教授 WCF 和 Web API 的基础知识，而是侧重于 XML 与这些服务开发框架之间的关系。如果你不熟悉 WCF 和 Web API，建议先通过微软官方文档了解其基础知识。

## 基于操作的服务与基于资源的服务

广义上讲，服务可分为基于操作的服务和基于资源的服务。这是什么意思？以你在第 9 章开发的 `EmployeeManager` Web 服务为例，你根据需求向 Web 服务中添加了方法。在该示例中，你添加了五个方法来实现 CRUD 操作，但根据需求，你可以添加任意数量的方法。随后，你通过代理调用这些方法，从而显式地调用了服务的操作。这就是基于操作的服务的一个例子。

基于资源的服务是面向资源的。资源可以是任何东西，例如业务对象、数据库或文件。基于资源的服务允许你对资源执行操作，例如添加资源、更新资源、删除资源和获取资源。因此，基于资源的服务将自身限定于某个资源。这与基于操作的服务不同，后者可以自由执行你选择的任何操作。RESTful 服务就是基于资源的服务（你将在后续章节中了解更多关于 REST 的内容）。

每种服务开发方法都有其优缺点。本书不会深入探讨这些细节。只需知道 WCF 允许你开发这两种类型的服务，而 Web API 则允许你构建 RESTful 服务。在本章的后续部分，你将开发这两种类型的服务，并观察 XML 在整个过程中的作用。

## 理解 WCF 术语

在第 9 章中，你学习了 Web 服务描述语言（`WSDL`）。`WSDL` 使用了诸如端口、消息、服务类型、绑定和服务等术语。WCF 的术语与 `WSDL` 类似，但有一些差异。在本节中，你将学习 WCF 术语：

- `服务模型`：WCF 提供的用于构建软件组件的模型。

- `通道层`：WCF 中处理底层网络编程的部分。通道层中的类被 WCF 的高级类所使用。

- `服务`：一种响应网络通信的软件。一个服务有一个或多个终结点。与服务的通信会被重定向到其中一个终结点。

- `终结点`：实际的服务请求被重定向的位置。一个终结点由地址、绑定和协定组成。

- `地址`：即底层服务在网络上的唯一位置。客户端使用此地址与服务通信。地址采用统一资源定位符（URL）的形式，例如 `http://localhost:8000/MyService`。

- `绑定`：地址只是服务所在位置的 URL，但这还不够。你还需要知道用于通信的协议，例如 TCP 或 HTTP。这通过绑定来指定。绑定指定了用于编码请求和响应的协议，以及用于在网络中传输它们的协议。

- `协定`：服务公开的一组操作。换句话说，协定是在给定终结点上可用的一组操作。在代码层面，协定通过接口来定义。

- `服务类型`：实现协定的类。

## 创建和使用 WCF 服务

要创建和使用 WCF 服务，你基本上需要开发三个软件部分：

- 一个或多个服务类型
- 一个主机，用于在网络上发布服务类型公开的服务
- 一个客户端应用程序，用于使用服务类型公开的功能

WCF 的所有核心功能都位于 `System.ServiceModel.dll` 程序集中。

`System.ServiceModel` 命名空间包含许多与 WCF 相关的类和属性。因此，你必须引用此程序集，并在需要时导入 `System.ServiceModel` 命名空间。在接下来的几节中，你将学习如何开发这三个部分。

### 创建服务

创建 WCF 服务需要以下步骤：

1. 为服务定义协定。
2. 实现服务协定。
3. 定义数据结构（如果有），用于将数据从服务传输到客户端。

现在你对创建 WCF 服务所涉及的内容有了大致了解，让我们来创建一个服务。

首先，创建一个类型为 `WCF 服务库` 的新项目，并将其命名为 `EmployeeWCFService`（参见图 10-1）。

![A160895_2_En_10_Fig1_HTML.jpg](img/A160895_2_En_10_Fig1_HTML.jpg)

**图 10-1.** 创建新的 WCF 服务库

然后，使用“添加新项”对话框向项目添加一个接口，并将其命名为 `IEmployeeManager`。

> **注意**：当你创建类型为 `WCF 服务库` 的新项目时，Visual Studio 会默认添加一个用于创建新服务的模板。此外，Visual Studio 的“添加新项”对话框也提供了用于添加新 WCF 服务的模板。但是，为了清晰理解，我不会使用默认的代码模板。

在接口文件的顶部导入 `System.ServiceModel` 命名空间，并在接口中添加清单 10-1 所示的代码。

```
using System;
using System.Collections.Generic;
using System.Text;
using System.ServiceModel;
using System.Data;
namespace EmployeeWCFService
{
[ServiceContract]
public interface IEmployeeManager
{
[OperationContract]
List SelectAll();
[OperationContract]
EmployeeDataContract SelectByID(int id);
[OperationContract]
string Update(EmployeeDataContract emp);
}
}
```

**清单 10-1.** 创建 `IEmployeeManager` 接口

`IEmployeeManager` 接口充当 WCF 协定。该接口定义了三个方法：`SelectAll()`、`SelectByID()` 和 `Update()`。实现后，`SelectAll()` 方法将返回 Northwind 数据库的 `Employees` 表中的所有员工列表。`SelectByID()` 方法实现后将返回特定员工的详细信息。`EmployeeDataContract` 类将在本节后面定义和说明。请注意 `IEmployeeManager` WCF 协定的两点：

- 接口必须使用 `[ServiceContract]` 特性进行修饰。此特性表示被修饰的接口是一个 WCF 服务协定。
- 接口中的每个方法签名都必须使用 `[OperationContract]` 特性进行标记，该特性表示被修饰的方法将作为服务的一部分公开。在 WCF 中，方法被称为操作。

定义协定后，你需要实现它。为此，你需要创建一个实现协定接口的类。除了实现服务协定之外，你无需对服务类型进行任何特殊处理。

在我们的示例中，`EmployeeDataContract` 类用于将员工的详细信息从服务传输到客户端。这是服务的数据协定。因此，将 `EmployeeDataContract` 类添加到项目中。同时，添加对 `System.Runtime.Serialization` 程序集的引用。然后，在 `EmployeeDataContract` 类的顶部导入 `System.ServiceModel` 和 `System.Runtime.Serialization` 命名空间。清单 10-2 显示了构成 `Employee` 类的完整代码。

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.ServiceModel;
using System.Runtime.Serialization;
using System.Data;
namespace EmployeeWCFService
{
[DataContract]
public class EmployeeDataContract
{
[DataMember]
public int EmployeeID { get; set; }
[DataMember]
public string LastName { get; set; }
[DataMember]
public string FirstName { get; set; }
[DataMember]
public string HomePhone { get; set; }
[DataMember]
public string Notes { get; set; }
}
}
```

**清单 10-2.** `EmployeeDataContract` 类

# EmployeeDataContract 类与 WCF 服务实现

`EmployeeDataContract` 类由五个公共属性组成：`EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`。请注意该类是如何用 `[DataContract]` 属性标记的，以及各个属性是如何用 `[DataMember]` 属性标记的。这样，该类及其状态信息就会被序列化到客户端。任何时候，如果你想从服务方法返回自定义对象，都需要用 `[DataContract]` 属性标记这些类。此外，将要传输到客户端的类的每个成员都必须用 `[DataMember]` 属性标记。你可能会注意到，`[DataContract]` 属性的使用类似于 `[Serializable]` 属性。

> **注意**：你会发现这段代码很熟悉，因为在学习 XML 序列化的第 8 章中，你使用了 `[DataContract]` 和 `[DataMember]` 属性。

`EmployeeDataContract` 只是定义了 `EmployeeManager` 服务所需的数据契约。但是，你需要编写从 Northwind 数据库获取数据的代码。当然，你可以使用普通的 ADO.NET 代码来完成此任务。但为了节省时间和代码，我们将为此目的使用 Entity Framework Code-First。要生成 EF 模型和上下文，请在项目根目录中添加一个名为 `Models` 的新文件夹，右键单击它并打开“添加新项”对话框。然后在“数据”部分下，选择“ADO.NET 实体数据模型”（图 10-2）。

![A160895_2_En_10_Fig2_HTML.jpg](img/A160895_2_En_10_Fig2_HTML.jpg)

**图 10-2.** 添加 ADO.NET 实体数据模型

将模型命名为 `Northwind` 并单击“添加”。这将启动一个向导。选择“来自数据库的 Code First”选项（图 10-3），然后按照向导生成上下文和实体类。

![A160895_2_En_10_Fig3_HTML.jpg](img/A160895_2_En_10_Fig3_HTML.jpg)

**图 10-3.** 使用 Code-First 方法生成模型

成功运行向导后，会将 `Northwind.cs` 和 `Employee.cs` 文件添加到 `Models` 文件夹中。前者包含上下文类，而后者包含 `Employee` 实体类。由于这些类是自动生成的，因此此处不讨论它们。

## 实现服务契约

创建此服务的最后一步是在一个名为 `EmployeeManager` 的类中实现服务契约。清单 10-3 显示了 `EmployeeService` 类的完整代码。

```csharp
public class EmployeeManager:IEmployeeManager
{
public List SelectAll()
{
using (Northwind db = new Northwind())
{
var query = from e in db.Employees
orderby e.EmployeeID ascending
select new EmployeeDataContract()
{
EmployeeID = e.EmployeeID,
FirstName = e.FirstName,
LastName = e.LastName,
HomePhone = e.HomePhone,
Notes = e.Notes
};
return query.ToList();
}
}
public EmployeeDataContract SelectByID(int id)
{
using (Northwind db = new Northwind())
{
var query = from e in db.Employees
where e.EmployeeID == id
select new EmployeeDataContract()
{
EmployeeID = e.EmployeeID,
FirstName = e.FirstName,
LastName = e.LastName,
HomePhone = e.HomePhone,
Notes = e.Notes
};
return query.SingleOrDefault();
}
}
public string Update(EmployeeDataContract emp)
{
using (Northwind db = new Northwind())
{
Employee existing = db.Employees.Find(emp.EmployeeID);
existing.FirstName = emp.FirstName;
existing.LastName = emp.LastName;
existing.HomePhone = emp.HomePhone;
existing.Notes = emp.Notes;
db.SaveChanges();
return "Employee modified successfully!";
}
} }
```

**清单 10-3.** `EmployeeService` 类

`EmployeeManager` 类实现了 `IEmployeeManager` 接口。`SelectAll()` 方法用一个包含所有员工的列表填充并返回给调用者。请注意，`SelectAll()` 方法需要返回 `EmployeeDataContract` 对象。这是通过使用 LINQ to Entities 查询将数据从 `Employee` 对象映射到 `EmployeeDataContract` 对象来完成的。

`SelectByID()` 方法接受一个员工 ID。然后，它使用 LINQ to Entities 查询从数据库中获取该员工的详细信息。然后将 `EmployeeDataContract` 对象返回给调用者。

`Update()` 方法接受一个 `EmployeeDataContract` 对象。在内部，它根据其 `EmployeeID` 查找现有员工。然后使用 `EmployeeDataContract` 中的值修改现有员工的属性。`SaveChanges()` 方法将更改保存到数据库。一条指示员工已成功修改的消息被发送回调用者。

编译 `EmployeeWCFService` 项目以生成 `EmployeeWCFService.dll` 程序集。

## 托管服务

现在你已经创建了服务类型，是时候考虑托管它了。托管服务将使其在网络上可用，以便客户端应用程序可以使用它。托管服务有多种选择。其中一些包括：
- 创建一个控制台应用程序并将其用作主机。
- 在 IIS 中托管 WCF 服务。
- 在 Windows 服务应用程序中托管 WCF 服务。

在此示例中，我们使用控制台应用程序作为主机。在后面的部分中，你将学习使用 IIS 来托管 WCF 服务。

在与服务相同的解决方案中添加一个类型为“控制台应用程序”的新项目，并将其命名为 `EmployeeWCFServiceHost`。见图 10-4。

![A160895_2_En_10_Fig4_HTML.jpg](img/A160895_2_En_10_Fig4_HTML.jpg)

**图 10-4.** 创建控制台应用程序以托管 WCF 服务

添加对 `System.ServiceModel` 和 `EmployeeWCFService` 程序集的引用。新创建的控制台应用程序项目将已经包含一个 `App.config` 文件。在 Visual Studio 编辑器中打开 `App.config` 文件，并将清单 10-4 中显示的标记输入到 `<configuration>` 根元素内。

```
<system.serviceModel>
  <services>
    <!-- 服务配置将放在这里 -->
  </services>
  <behaviors>
    <!-- 行为配置将放在这里 -->
  </behaviors>
</system.serviceModel>
```

**清单 10-4.** 配置服务

配置文件中的 `<system.serviceModel>` 部分包含与托管 WCF 服务相关的所有配置设置。有两个子部分：`<services>` 和 `<behaviors>`。

前者包含一个或多个服务的配置信息，包括名称、终结点和地址。后者包含关于 `<services>` 部分中定义的服务所表现的行为的配置信息。**行为**是一个修改或扩展服务或客户端功能的类。它也可以修改通道设置。