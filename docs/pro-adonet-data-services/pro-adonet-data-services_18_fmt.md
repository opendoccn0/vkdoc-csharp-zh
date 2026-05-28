# 排版后的文本

`napqnjjasopnejcWY`

`w`

`8dpih:'`

`8da]`:8pepha:?qopkianN]jgejc8+pepha:8+da]`:`'

`8^kù:8d-:?qopkianN]jgejc8+d-`:`'

`_qopkianKnànN]jgejc`

`8+^kù:8+dpih:`

`y*=oMqanu]^ha$%7`

`y`

**4.**

重新生成服务，按 `F5`，然后导航至 `dppl6++hk_]hdkop6--,-+Jknpdsej`*或 _+*

`?qopkianKnàno+ r]hqa`，即可在浏览器中查看 HTML 输出，如图 3-7 所示。

**图 3-7.** *客户排名页面*

## 第 3 章 N A D O . N E T 数 据 服 务 开 发

**99**

另一个想到的有用应用是图像处理。过去，编写代码来访问、插入和更新数据库中的图像通常很困难。通常需要对数据进行分块、处理二进制流等操作。现在，在 ADO.NET 数据服务中，客户端只需执行一个简单的 HTTP PUT 操作，图像就会直接上传到数据库中。此外，我们可以使用一个简单的数据中继器控件，指向我们的图像数据，该控件将一次性在浏览器中直接渲染这些图像的 `r]hqao` 集合。一旦 ADO.NET 数据服务团队发布了名为 `@]p]Oanre_a@]p]Okqn_a` 的 ASP.NET 数据源控件，这将变为可能。处理图像的能力已在 Windows Live Photo Atom API 中实现，该 API 允许网站使用 Atom 发布协议 (AtomPub) 查看和更新 Windows Live 相册。此 API 使用的语义与 ADO.NET 数据服务的语义类似。

### 数据拦截器

数据拦截器允许开发者在执行查询或更改之前在服务器上添加自定义业务逻辑。此逻辑在服务器上的处理请求/响应管道内运行，这就是使用“拦截器”这个名称的原因。数据拦截器通常用于在每个请求的基础上执行自定义验证和安全逻辑。可以创建两种类型的拦截器：查询拦截器和更改拦截器。拦截器仅对数据服务公开的实体集起作用。要创建拦截器，需要在数据服务上创建一个自定义方法，并使用 `WMqanuEjpan_alpknY` 或 `W?d]jcaEjpan_alpknY` 属性进行修饰。

#### 查询拦截器

查询拦截器本质上是一个 lambda 表达式，它在运行前被返回并添加到查询提供程序中。查询拦截器的一个实现示例如清单 3-18 所示。如果我们分解这个查询拦截器，我们拥有的表达式 `8Bqj_:` 接受一个输入值，即 `?qopkiano` 实体集，并根据 `?qopkiano` 实体集是否通过过滤器返回一个布尔值。实际的过滤器表达式（真/假）保存在创建的 lambda 表达式中：`_9:_*?kqjpnu99QO=`。此过滤器表达式实际上被传递给查询提供程序（`EMqanu]^ha8P:`），该提供程序将连同已指定的 URL 查询一起执行此表达式；也就是说，`+?qopkiano;behpan9?epuam#Jas Ukng#` 将连同对 `?kqjpnu` 的额外过滤器一起执行。从我们示例中的查询拦截器可以看出，这限制了用户查询美国以外的任何客户，这是一个简单的安全功能。

**清单 3-18.** *查询拦截器示例*

```
WMqanuEjpan_alpkn$?qopkiano%Y
lq^he_Atlnaooekj8Bqj_8?qopkiano(^kkh::KjMqanuejc?qopkiano$%
w
++Kjhunapqnj_qopkianobnkiQO=
napqnj_9:_*?kqjpnu99QO=7
y
```

**100**

第 3 章 N A D O . N E T 数 据 服 务 开 发

以下几点总结了查询拦截器的创建和错误处理：

- 在数据服务中创建一个公共方法，并使用 `WMqanuEjpan_alpkn$8AjpepuOap:Y` 进行修饰。给定的实体集字面量是应用于该实体集的拦截器。

- 该方法必须返回一个 lambda 表达式 `8Bqj_8P(^kkh::)`，并且不能接受任何参数。泛型类型 `8P:` 需要是拦截器所应用的基础实体集。

- 如果抛出错误，则处理完成，并在 HTTP 响应中返回该错误。

#### 什么是 Lambda 表达式？

##### Lambda 表达式

`lambda 表达式`是一种匿名函数，可包含表达式和语句，用于创建委托或表达式树类型。所有 lambda 表达式都使用 `=>` 运算符，表示左侧“流向”右侧。运算符左侧指定输入参数，右侧包含表达式或语句块。Lambda 函数分为两种类型：lambda 表达式和 lambda 语句。主要区别在于 lambda 表达式用于创建表达式树，而 lambda 语句用于构造字符串输出，不能用于表达式树。

`Expression<Func<int, bool>>`

`表达式树`是一种树形结构，每个节点代表正在使用的表达式的不同部分。

Lambda 表达式和表达式树是内容广泛的主题，超出了本书的讨论范围。如需更多信息，以下 *MSDN Magazine* 文章提供了很好的概述：`"Lambda Expressions"`（`msdn.microsoft.com/en-us/magazine/cc163362.aspx`）。此外，还有许多相关书籍，例如 Joseph C. Rattz, Jr. 所著的 *Pro LINQ: Language Integrated Query in C# 2008*（Apress, 2007）。

#### 更改拦截器

`更改拦截器`用于拦截对底层数据源的更改。当需要在允许更新之前应用验证或安全措施时，这非常有用。更改拦截器是一个返回 void 且仅接受两个参数的方法：一个实体集和一个 `UpdateOperations` 枚举。该枚举的 `UpdateOperations` 由数据服务自动设置为当前正在执行的 HTTP 操作；例如，`Change` 对应 `PUT`，`Insert` 对应 `POST`，`Delete` 对应 `DELETE`，而 `None` 表示不对资源执行任何操作。清单 3-19 所示的更改拦截器对插入或更新操作执行验证检查。

**清单 3-19.** *更改拦截器示例*

```
[ChangeInterceptor("Suppliers")]
public void OnSuppliersChange(Suppliers supplier, UpdateOperations action)
{
    if (action == UpdateOperations.Change || action == UpdateOperations.Insert)
    {
        // 联系人姓名必须仅包含字母数字字符
        if (!Regex.IsMatch(supplier.ContactName, @"^[a-zA-Z0-9]+$"))
        {
            throw new DataServiceException(400, "SuppliersContactName 包含无效字符");
        }
    }
}
```

以下要点总结了更改拦截器的创建和错误处理：

- 在数据服务中创建一个 `public` 方法，并使用 `[ChangeInterceptor("EntitySet")]` 进行修饰。给定的实体集字面量是应用于该实体集的拦截器。

- 该方法应返回 `void`，并且仅有两个参数：实体集和一个定义所请求操作（更新、删除、插入）的枚举。

- 实体集是一个对象引用，因此可以更改或设置为完全不同的对象。

- 如果抛出错误，则处理完成，错误将在 HTTP 响应中返回。对底层数据源所做的任何更改都将回滚。

### 服务操作

服务操作提供了从 URL 公开其他资源的另一种方式，可用于添加可能需要的额外业务逻辑、验证和安全规则。当需要添加不完全符合标准 ADO.NET 数据服务接口的内容时，这非常有用。服务操作通过使用 `[WebGet]` 属性（用于可寻址查询）或 `[WebInvoke]` 属性（用于插入、更新和删除操作）来实现。要实现服务操作，需要在数据服务上定义一个公共实例方法，该方法必须由这两个属性之一修饰。让我们在 Northwind 数据服务上实现两个服务操作，如清单 3-20 所示。

**清单 3-20.** *服务操作示例*