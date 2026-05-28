# Northwind 上下文与 CRUD Web 方法

Northwind 上下文包含一个名为 `Employees` 的 `DbSet`。至此，我们的 EF 模型就完成了，接下来可以开始为 `EmployeeManager` Web 服务添加 CRUD 功能。

现在，我们将为 `EmployeeManager` Web 服务添加五个 Web 方法。这些 Web 方法分别是 `SelectAll()`、`SelectByID()`、`Insert()`、`Update()` 和 `Delete()`。这些 Web 方法各自执行相应的操作。让我们逐一讨论它们。

## SelectAll() Web 方法

清单 9-9 展示了 `SelectAll()` Web 方法。

```csharp
[WebMethod]
public List SelectAll()
{
    using (Northwind db = new Northwind())
    {
        return db.Employees.OrderBy(e => e.EmployeeID).ToList();
    }
}
```
清单 9-9. `SelectAll()` Web 方法

`SelectAll()` Web 方法返回一个 `Employee` 对象的 `List`。在方法内部，它创建了一个 `Northwind` 上下文对象。然后，它使用 `Employees DbSet` 选择所有 `Employee` 对象，按 `EmployeeID` 排序，最后将列表返回给调用方。请注意，`SelectAll()` 以及所有其他方法都使用了 `[WebMethod]` 特性进行修饰。

## SelectByID() Web 方法

接下来，添加 `SelectByID()` Web 方法，如清单 9-10 所示。

```csharp
[WebMethod]
public Employee SelectByID(int id)
{
    using (Northwind db = new Northwind())
    {
        return db.Employees.Find(id);
    }
}
```
清单 9-10. `SelectByID()` Web 方法

`SelectByID()` Web 方法接受一个表示 `EmployeeID` 的整数 ID 参数，并返回一个与该值匹配的 `Employee` 对象。在方法内部，它使用 `Employees DbSet` 上的 `Find()` 方法来获取具有匹配 ID 的 `Employee` 对象。

## Insert() Web 方法

现在添加 `Insert()` Web 方法，如清单 9-11 所示。

```csharp
[WebMethod]
public string Insert(Employee obj)
{
    using (Northwind db = new Northwind())
    {
        db.Employees.Add(obj);
        db.SaveChanges();
        return "Employee added successfully!";
    }
}
```
清单 9-11. `Insert()` Web 方法

`Insert()` Web 方法接受一个包含待添加员工详细信息的 `Employee` 对象，并返回一条成功消息。在方法内部，它使用 `Add()` 方法将 `obj` 添加到 `Employees DbSet`。然后调用 `SaveChanges()` 方法将更改持久化到数据库。最后，向调用方返回一条成功消息。

## Update() Web 方法

现在该添加 `Update()` Web 方法了，如清单 9-12 所示。

```csharp
[WebMethod]
public string Update(Employee emp)
{
    using (Northwind db = new Northwind())
    {
        db.Entry(emp).State = EntityState.Modified;
        db.SaveChanges();
        return "Employee modified successfully!";
    }
}
```
清单 9-12. `Update()` Web 方法

`Update()` Web 方法接受一个需要在数据库中更新的 `Employee` 对象。在方法内部，它将实体的 `State` 属性更改为 `Modified`。这是通过上下文的 `Entry()` 方法和 `EntityState` 枚举来完成的。和之前一样，调用 `SaveChanges()` 将更改保存到物理数据库。最后，向调用方返回一条成功消息。

## Delete() Web 方法

通过添加 `Delete()` Web 方法来完成 `EmployeeManager` Web 服务，如清单 9-13 所示。

```csharp
[WebMethod]
public string Delete(int id)
{
    using (Northwind db = new Northwind())
    {
        Employee emp = db.Employees.Find(id);
        db.Employees.Remove(emp);
        db.SaveChanges();
        return "Employee deleted successfully!";
    }
}
```
清单 9-13. `Delete()` Web 方法

`Delete()` Web 方法接受一个待删除员工的 `EmployeeID`。在方法内部，它使用 `Employees DbSet` 的 `Find()` 方法找到该员工。然后，它使用 `Remove()` 方法将该员工从 `Employees DbSet` 中移除。调用 `SaveChanges()` 将更改保存到物理数据库。最后，向调用方发送一条成功消息。

## 测试与结果

至此，`EmployeeManager` Web 服务就完成了。在浏览器中运行它以显示其帮助页面。这次你将看到新添加的五个 Web 方法，如图 9-13 所示。

![A160895_2_En_9_Fig13_HTML.jpg](img/A160895_2_En_9_Fig13_HTML.jpg)

图 9-13. 列出所有 CRUD Web 方法的 Web 服务帮助页面

虽然你无法通过帮助页面调用所有方法（因为其中一些方法需要 `Employee` 对象作为参数），但你可以尝试执行 `SelectAll()`、`SelectByID()` 和 `Delete()` Web 方法。对 `EmployeeID` 为 `1` 的员工运行 `SelectByID()` 后的示例结果如图 9-14 所示。

![A160895_2_En_9_Fig14_HTML.jpg](img/A160895_2_En_9_Fig14_HTML.jpg)

图 9-14. `SelectByID()` 返回单个员工

如你所见，数据正在以 XML 文档的形式通过网络发送。