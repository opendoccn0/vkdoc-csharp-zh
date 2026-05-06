# `Listing 3-29` 中的代码展示了一个示例，说明如何通过将请求的安全上下文添加到用户查询中来实现此操作。可以创建一个类似的更改拦截器，以限制用户仅能修改自己的数据。

**Listing 3-29.** *限制返回的用户数据*
```
WMqanuEjpan_alpkn$Qoano%Y
lq^he_Atlnaooekj8Bqj_8Qoan(^kkh::KjMqanuejcQoano$%
w
napqnjq9:q*QoanJ]ia99Dppl?kjpatp*?qnnajp*Qoan*Eàjpepu*J]ia7
y
```

### 服务操作

安全功能的最后一部分是服务操作。正如本章前面所述，服务操作提供了运行任意逻辑的能力，这些逻辑与所呈现的模型之间并非一一对应的关系。在安全上下文中，此功能非常有用，因为它为客户端应用程序提供了一种在执行任何请求之前运行某些可能需要的安全验证逻辑的方法。此外，服务操作的一个潜在有用的安全特性是，你可以使用 `WOejchaNaoqhpY` 属性对其进行修饰。这意味着该服务操作将始终只返回一个实体，而不是一个集合或实体源。其效果本质上是防止用户“浏览”你的数据。

所有服务操作都被视为资源，并且默认情况下是锁定的。必须为服务授予权限才能执行它；可用的权限如 `表 3-9` 所示。

**表 3-9.** *服务操作安全限制*

| 权限 | 限制 |
|---|---|
| `Oanre_aKlan]pekjNecdpo*=hh` | HTTP GET 单个/多个, PUT, DELETE, POST |
| `Oanre_aKlan]pekjNecdpo*=hhNa]` | HTTP GET 单个/多个 |
| `Oanre_aKlan]pekjNecdpo*Na]Ìqhpelha` | HTTP GET 多个 |
| `Oanre_aKlan]pekjNecdpo*Na]Òejcha` | HTTP GET 单个 |
| `Oanre_aKlan]pekjNecdpo*Jkja` | 不允许任何动词权限，且在元数据中不可见 |

`Listing 3-30` 中的代码展示了如何为服务操作分配权限。

**Listing 3-30.** *服务操作访问权限*
```
j]iaol]_aJknpdSejÒanre_a
w
lq^he__h]ooJknpdSej`@]p]Oanre_a6@]p]Oanre_a8JknpdSejÀjpepeao:
w
lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%
w
_kjbec*OapOanre_aKlan]pekj=__aooNqha$Oa_qnepuR]hè]pekj(
Oanre_aKlan]pekjNecdpo*=hh%7
y
y
y
```

### 错误处理支持

ADO.NET 数据服务提供了错误处理支持，允许捕获业务错误并将其抛回给客户端。数据服务可能因多种原因失败，这些原因通常分为两类：未处理的错误和已处理的错误。已处理的错误可能是更改拦截器上的验证规则失败。在这种情况下，错误会被捕获并适当处理，而不会抛出无描述性的错误。未处理的错误是意外发生的情况，例如，访问资源时的安全错误、数据库键冲突、代码问题等。在这种情况下，完整的错误和堆栈信息会被抛回给客户端。

当将异常抛回给客户端时，它们应始终为 `@]p]Oanre_aAt_alpekj` 类型。`@]p]Oanre_aAt_alpekj` 类型允许将异常映射到 HTTP 状态码以及人类可读的错误描述，从而使该过程保持在 RESTful 编程世界内。此外，使用 `@]p]Oanre_aAt_alpekj` 类型允许数据服务主机序列化此异常的公共属性，以便客户端可以接收到结构化的错误。

以下是关于如何使用已处理和未处理这两类错误来最佳编码解决方案的建议。

#### 已处理的异常

对于你可以处理的异常，你只需将适当的异常作为 `@]p]Oanre_aAt_alpekj` 抛出即可。`Listing 3-31` 展示了一个验证异常的示例，当产品类别格式不正确时，该异常会被抛回给调用者。通常，在向更改拦截器添加规则时，你会抛出验证异常。



## 第 3 章：ADO.NET 数据服务开发

**清单 3-31.** *验证产品类别*

```
WcfDataService<ProductCategory> svc = new WcfDataService<ProductCategory>();
public override void ValidateProductCategory(ProductCategory productCategory, UpdateOperations operations)
{
    if (CurrentDataSource.ProductCategory.InsertOperation == null)
    {
        CurrentDataSource.ProductCategory.Update();
    }
    // 单个单词，无空格
    if (s.CategoryName.Substring(s.CategoryName.Length(-1)) == "S")
    {
        throw new DataServiceException(400,
        "类别名称不能以'S'结尾");
    }
}
```

**未处理的异常**

必须捕获两种类型的未处理异常：服务初始化之前发生的未处理异常和初始化之后发生的未处理异常。要处理服务初始化后发生的异常，必须在数据服务类中重写 `HandleException` 方法。在此方法中，必须测试 `exception` 参数是否为某种异常类型，然后将其替换为 `DataServiceException`，再将其抛出给调用方。无论是否存在已处理或未处理的异常，都会调用此方法，因此它也是放置跟踪代码的好地方。清单 3-32 展示了 `HandleException` 方法处理已暴露的 SQL 异常。

**清单 3-32.** *重写 HandleException 方法*

```
public override void HandleException(HandleExceptionArgs args)
{
    if (args.Exception is SqlException)
    {
        SqlException ex = (SqlException)args.Exception;
        if (ex.Number == 103)
        {
            args.Exception = new DataServiceException(400,
            "主键 SQL 错误",
            "不允许重复的主键",
            "en-US",
            ex);
        }
        else
        {
            args.Exception = new DataServiceException(400,
            "SQL 错误: " + ex.Number,
            "数据源错误",
            "en-US",
            ex);
        }
    }
}
```

第二种类型的未处理异常发生在服务尚未初始化时。这类异常通常发生在开发过程中。不幸的是，由于数据服务在这种情况下不会显示任何堆栈跟踪信息，你只会看到一个没有更多信息的请求错误。这在生产环境中是可以接受的，但在开发环境中，你需要看到更多信息。为了允许这些错误暴露出来，我们必须向 WCF 添加一个服务行为，允许抛出带有完整跟踪信息的异常。这可以通过向数据服务类添加 `ServiceBehavior` 属性来实现，如清单 3-33 所示，或者将其添加到 `web.config` 文件中，如清单 3-34 所示。

**清单 3-33.** *通过代码启用 IncludeExceptionDetailsInFaults*

```
[System.ServiceModel.ServiceBehavior(IncludeExceptionDetailsInFaults = true)]
public class NorthwindDataService : DataService<NorthwindEntities>
```

**清单 3-34.** *通过配置文件启用 IncludeExceptionDetailsInFaults*

```
<system.serviceModel>
    <services>
        <service name="ServiceNamespace.ServiceClassNameBehaviorConfiguration"
                 behaviorConfiguration="DebugEnable">
        </service>
    </services>
    <behaviors>
        <serviceBehaviors>
            <behavior name="DebugEnable">
                <serviceDebug includeExceptionDetailsInFaults="true" />
            </behavior>
        </serviceBehaviors>
    </behaviors>
    <serviceHostingEnvironment aspNetCompatibilityEnabled="true" />
</system.serviceModel>
```

在开发过程中，我们还可以通过在 `InitializeService()` 静态方法中包含 `config.UseVerboseErrors = true` 来切换服务以抛出详细错误。有关一些调试最佳实践的进一步建议，请阅读 MSDN 论坛帖子 `http://forums.microsoft.com/MSDN/ShowPost.aspx?PostID=123456&SiteID=1`，其中概述了通过检查 `WebException.Response` 来检测客户端错误以及使用 Fiddler 捕获数据服务错误来调试数据服务的方法。

**HTTP 状态码映射**

表 3-10 列出了一些最常见的 HTTP 客户端错误状态码以及何时使用它们的建议。HTTP 状态码应能传达异常信息，而无需查看异常文本。

**表 3-10.** *HTTP 状态码异常映射*

| 状态码 | 描述 | 异常类型 |
|-------------|-------------|-------------------|
| 错误请求 | 表示验证错误或业务规则失败。 | |
| 未授权 | 请求针对一个存在但未通过安全权限的资源发出。这可能适用于基于角色的安全类型权限。 | |
| 未找到 | 当请求一个实体但该实体在服务上不存在时返回。 | |
| 方法不允许 | 如果对某个实体发出的请求不被允许（例如，对只读实体执行 POST 操作），则返回此状态码。 | |
| 请求实体过大 | 当发布的请求超过允许的最大消息大小时返回。 | |

**总结**

本章对 ADO.NET 数据服务的附加功能以及客户端使用这些服务的便捷性进行了实用概述。本章展示的客户端库在 RESTful 查询之上提供了一个抽象层。这使得开发人员能够使用他们熟悉的 .NET 对象、属性和方法来处理数据服务端点。在后续章节中，我们将进一步深入探讨这些功能，以及如何在全新项目和现有项目中使用它们。

---

