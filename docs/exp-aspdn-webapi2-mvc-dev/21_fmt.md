# 二十一、URL 路由：第二部分

在本章中，我将继续描述 Web API URL 路由特性，重点是直接路由，它是通过将属性应用于控制器和动作方法来定义的。我还向您展示了定制路由过程的不同方式。表 [21-1](#Tab1) 总结了本章内容。

表 21-1。Chapter Summary

| 问题 | 解决办法 | 列表 |
| --- | --- | --- |
| 定义一条直接路线。 | 将`Route`属性应用于一个或多个动作方法或控制器本身。 | 1, 2, 10, 11 |
| 定义一个将在控制器中所有直接路由中使用的公共前缀。 | 将`RoutePrefix`属性应用于控制器类。 | three |
| 在直接路线中定义可选航段。 | 向段名称添加问号，并定义默认参数名称。 | 4, 5 |
| 在直接路线中定义默认航段。 | 为布线模板中的段指定一个值。 | six |
| 限制直接路线。 | 将约束简写添加到管线模板中的管段。 | 7, 8, 16–20 |
| 更改直接路由的优先级。 | 设置`Route`属性的`Order`属性。 | nine |
| 在没有控制器的情况下处理由基于竞争的路由匹配的请求。 | 创建自定义路由处理程序。 | 12, 13 |
| 将信息从路由传递到其他组件。 | 使用数据令牌。 | 14, 15 |

## 准备示例项目

我将继续使用 Dispatch 项目，但是我将删除我在第 20 章中添加的自定义路由，这样应用只有在`WebApiConfig.cs`文件中定义的默认路由配置，如清单 21-1 所示。

清单 21-1。WebApiConfig.cs 文件的内容

```csharp
using System.Web.Http;

namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

移除自定义路由意味着我在[第 20 章](20.html)中添加的客户端无法指向`Today`控制器中的动作方法，因为默认的基于约定的路由没有捕获到`action`值，并且有多个动作已经用`HttpGet`属性修饰过。要查看删除自定义路线的效果，启动应用并使用浏览器导航到`/Home/Today` URL。点击 Get Day 按钮会产生 500(内部服务器错误)信息，如图 [21-1](#Fig1) 所示。

![A978-1-4842-0085-8_21_Fig1_HTML.jpg](img/A978-1-4842-0085-8_21_Fig1_HTML.jpg)

图 21-1。The effect of removing custom routes from the example application

## 了解直接路由

使用控制器类和动作方法的属性来应用直接路线，而不是在`WebApiConfig.cs`文件中。直接布线支持与基于约定的布线相同的所有功能，包括布线模板、固定和可变段、默认值和约束，但它们直接应用于控制器类。在接下来的部分中，我将向您展示如何创建直接路由，并演示它们是如何工作的。表 [21-2](#Tab2) 将直接路由放在上下文中。

表 21-2。Putting Direct Routing in Context

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 直接路由允许通过将属性应用于动作方法或控制器类来定义路由。 |
| 你应该什么时候使用它？ | 请参阅“选择基于约定或直接路由”边栏。 |
| 你需要知道什么？ | 可选线段、默认线段值和线段约束等功能都将应用于路径模板。 |

### 选择基于约定或直接路由

这两种布线方式的区别在于各条布线的定义方式。正如你在[第 20 章](20.html)中看到的，基于约定的路由将所有路由放在`WebApiConfig.cs`文件中。相比之下，直接路由通过使用属性来定义路由。

创建的路线或评估路线的方式在技术上没有区别，在选择路线风格时，您应该选择您认为合适的路线。对我来说，这是基于约定的路由，因为我喜欢将应用的不同部分分开，但对许多其他人来说，直接路由的吸引力在于，您可以通过查看控制器类来了解路由与操作方法之间的关系。

有些程序员坚信一种路由方法优于另一种，但是他们将自己的偏好误认为是不存在的可感知的好处，不管他们提倡哪种路由风格。您可以使用任何一种技术来匹配 URL 的任何模式，并且可以安全地忽略任何有异议的人。

如果您对某一种路由方式没有偏好，也不用担心。Web API 允许基于约定的路由和直接路由在一个应用中共存，您可以很容易地进行试验，看看什么最适合您。如果您不知道从哪里开始，那么我建议您从基于约定的路由开始。如果你发现自己茫然地盯着`WebApiConfig.cs`文件中的路线，试图记住你的目标，那么试试直接路线。或者，如果您尝试直接路由，但是您总是对请求匹配的方式感到惊讶，因为您忘记了在哪里应用了属性，那么基于约定的路由值得一试。

底线是这两种技术在幕后工作相同，并且产生相同的结果:用于匹配请求的一个或多个路由。生成这些路径所遵循的路径完全取决于您，您应该花时间进行实验，直到找到一种您感觉舒适的方法。

### 创建直接路线

直接路由特性的核心是`Route`属性，它由`System.Web.Http`名称空间中的`RouteAttribute`类定义。`Route`属性定义了表 [21-3](#Tab3) 中显示的属性。

表 21-3。The Properties Defined by the Route Attribute

| 名字 | 描述 |
| --- | --- |
| `Name` | 指定路线的名称。生成传出 URL 时会使用路由名称。 |
| `Template` | 指定将用于匹配请求的路由模板。详情见下一节。 |
| `Order` | 指定应用路由的顺序；参见“在控制器中订购直接路线”一节。 |

只有三个属性，但是正如您将了解到的，直接路由设法将许多功能打包到其中，尤其是路由模板。

#### 应用路径属性

要创建一个直接路由，只需将`Route`属性应用于一个动作方法，并定义一个与您感兴趣的 URL 相匹配的路由模板。属性的多个实例可以应用于一个动作方法，并且您可以根据需要将该属性应用于任意多个动作方法。清单 21-2 显示了在`Today`控制器的动作方法中添加了`Route`属性。

清单 21-2。在 TodayController.cs 文件中定义直接路线

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    public class TodayController : ApiController {
        [HttpGet]
        [Route("api/today/dayofweek")]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        [Route("api/today/dayofweek/{day}")]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        [Route("getdaynumber")]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

我已经将`Route`属性应用于控制器中的所有三个动作方法。我使用了最简单的属性形式，它将一个路由模板作为其参数。我定义的前两个路由模板(针对`DayOfWeek`方法的两个版本)与我在[第 20 章](20.html)中演示的 URL 模式相匹配:有一个`api`前缀，后跟固定和可变段。

第三次使用`Route`属性——在`DayNumber`方法上——遵循不同的模式，只是为了演示您可以定义匹配任何类型 URL 的路由模板，即使路由模板模式与控制器定义的其他模式不一致。

注意，我不必指定`controller`或`action`路径数据值。定位`Route`属性并设置直接路由的配置过程使用应用属性的上下文来生成控制器和动作方法选择过程所需的信息。

**Note**

在幕后，Web API 实际上并不为直接路由设置`controller`和`action`路由数据值。直接路由使用数据令牌功能，该功能允许将数据从路由传递到标准路由数据之外的系统中的其他组件。定义了一个数据令牌，其中包含对路径所应用的操作方法的引用，这意味着该方法不必从路径数据值中定位。这是一种优化，因为直接路线系统必须定位动作方法以找到`Route`属性实例，并且使用路线数据将意味着将该信息呈现为`controller`和`action`值，这将在以后用于再次定位动作方法。这种方法的缺点是数据令牌的含义被硬编码到选择控制器和动作方法的默认类中，这意味着您必须在自定义实现中复制行为。

要测试新路线，启动应用并使用浏览器导航到`/Home/Today` URL。当你点击 Get Day 按钮时，客户端请求的 URL 将被匹配到从`Route`属性生成的路由中的一个，并使用相应的动作方法来处理该请求，如图 [21-2](#Fig2) 所示。

![A978-1-4842-0085-8_21_Fig2_HTML.jpg](img/A978-1-4842-0085-8_21_Fig2_HTML.jpg)

图 21-2。

The effect of creating direct routes

### 定义通用前缀

可以将`RoutePrefix`属性应用于控制器，为用`Route`属性定义的路由定义一个公共前缀，这有助于简化属性的使用。在清单 21-3 中，你可以看到我是如何将`RoutePrefix`属性添加到`Today`控制器中的。

清单 21-3。在 TodayController.cs 文件中应用通用前缀

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    public class TodayController : ApiController {
        [HttpGet]
        [Route("dayofweek")]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        [Route("dayofweek/{day}")]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        [Route("~/getdaynumber")]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

我已经使用了`RoutePrefix`属性定义了一个`api/today`的公共前缀，并更新了应用于`DayofWeek`方法的`Route`属性的模板。

我为`DayNumber`方法定义的路由模板没有与控制器中的其他直接路由共享一个公共前缀。为了防止前缀被应用，我更新了路由模板，使其以`~/`开头，如下所示:

```csharp
...
[Route("~/getdaynumber")]
...
```

### 定义可选段

直接布线直接在布线模板中支持可选段，这提供了比基于约定的布线更自然的语法。在清单 21-4 中，你可以看到我是如何使`id`段在一条路线中是可选的，并使用它来折叠两个动作方法。

清单 21-4。在 TodayController.cs 文件中定义可选段

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    public class TodayController : ApiController {
        //[HttpGet]
        //[Route("dayofweek")]
        //public string DayOfWeek() {
        //    return DateTime.Now.ToString("dddd");
        //}

        [HttpGet]
        [Route("dayofweek/{day?}")]
        public string DayOfWeek(int day = -1) {
            if (day != -1) {
                return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
            } else {
                return DateTime.Now.ToString("dddd");
            }
        }

        [HttpGet]
        [Route("~/getdaynumber")]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

可选网段在直接路由中的总体效果是相同的，但在实现上有一些重要的差异。首先，通过在变量名后追加一个`?`字符将段标记为可选的，这样`day`段就变成了`day?`段，如下所示:

```csharp
...
[Route("dayofweek/{day?}")]
...
```

我还必须在动作方法参数上设置一个默认值，如下所示:

```csharp
...
public string DayOfWeek(int day = -1)
...
```

属性生成的路由将匹配带时间段的 URL(比如 T1)和不带时间段的 URL(比如 T2)。对于不包含`day`段的 URL，路由数据将不包含`day`值，而是使用默认参数值。

**Caution**

如果您定义了可选的路径模板段，但忘记设置默认参数值，则路径不会正确匹配 URL。

在清单中，我将默认参数值-1 赋给了`day`参数，并检查该值，看是否应该返回今天的名称或一周中某一天的名称。

然而，这种方法有一个问题，那就是我无法判断我是否收到了一个值`-1`，是因为客户端请求了一个没有`day`段的 URL，还是因为提供了`day`段，但值为-1。这似乎是一个微妙的区别，但是带有`-1`(意为`/api.today/dayofweek/-1`)的`day`段的 URL 是我应该使用错误来处理的，因为没有相应的星期几。(我将在第 18 章的[中解释如何使用模型验证功能来处理这种错误。)清单中显示的操作方法通过忽略问题并假装发送了不同的 URL 来处理格式错误的请求，这很可能会导致混乱。清单 21-5 显示了我如何修改 action 方法来更好地利用直接路由可选段。](18.html)

清单 21-5。处理 TodayController.cs 文件中的可选段

```csharp
...
[HttpGet]
[Route("dayofweek/{day?}")]
public IHttpActionResult DayOfWeek(int day = -1) {
    if (RequestContext.RouteData.Values.ContainsKey("day")) {
        return day != -1
            ? Ok(Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString())
            : (IHttpActionResult)BadRequest("Value Out of Range");
    } else {
        return Ok(DateTime.Now.ToString("dddd"));
    }
}
...
```

在这个动作方法的实现中，我通过`RequestContext.RouteData`属性获得了`IHttpRouteData`对象，并检查是否有一个`day`路由变量。(`RequestContext`属性由`ApiController`类定义，它是`Today`控制器的基础，我在第 22 章的[中描述过。)](22.html)

我已经将 action 方法的返回类型更改为`IHttpActionResult`，这允许我在请求 URL 包含一个为`-1`的`day`段时发送一个错误响应，否则发送一个成功响应。

**Tip**

在本例中，我只向您展示了如何区分默认参数值和客户端提供的值。有关如何正确验证数据的详细信息，请参见第 18 章。

### 定义默认段值

直接路线还在路线模板中定义默认段值。清单 21-6 显示了我如何将在`Today`控制器中定义的可选段更改为一个有默认值的段。

清单 21-6。在 TodayController.cs 文件中定义默认段值

```csharp
...
[HttpGet]
[Route("dayofweek/{day=-1}")]
```

# 直接路由

`public string DayOfWeek(int day) {`

`if (day != -1) {`

`return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();`

`} else {`

`return DateTime.Now.ToString("dddd");`

`}`

`}`

`...`

默认值是通过在段名后使用等号后跟默认值来定义的，按字面意思表示，如下所示:

`...`

`[Route("dayofweek/{day=-1}")]`

`...`

定义缺省值意味着我不需要定义缺省参数值，但也意味着我不能判断请求是否包含匹配的段(这与基于约定的路由提供的缺省段值的行为相同)，所以我回到了 action 方法的更简单的实现。

## Tip

在路由中定义的默认段值和用于可选段的默认参数值之间有一个重要的区别:默认段值是通过我在第 2 部分中描述的参数/模型绑定过程来处理的。如果您使用绑定来验证数据，这可能很有用，但这也意味着没有对默认值的编译时检查。请注意测试您的默认值是否有效，无论它们是在直接路由还是基于约定的路由中定义的。

## 对直接路线应用约束

除了默认段和可选段，直接布线模板也用于应用约束。正如我在第 20 章中解释的那样，`System.Web.Http.Routing.Constraints` 名称空间包含了可以用来约束路由匹配的 URL 范围的类。清单 21-7 显示了我如何将一个约束应用到我在 `Today` 控制器中定义的直接路线的 `day` 段变量中。

清单 21-7。在 `TodayController.cs` 文件中约束路由

`...`

`[HttpGet]`

`[Route("dayofweek/{day:int=-1}")]`

`public string DayOfWeek(int day) {`

`if (day != -1) {`

`return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();`

`} else {`

`return DateTime.Now.ToString("dddd");`

`}`

`}`

`...`

## Caution

正如我在第 20 章中解释的那样，约束应该只用于管理路由匹配的 URL 集，而不是验证客户端发送的数据。参见第 18 章了解模型验证特性的细节，这就是数据应该如何被验证。

通过在段名后使用冒号(`:` 字符),后跟所需约束的简写引用来应用约束。每个约束类都有一个简写名称，我在清单中使用的 `int` 应用了 `IntRouteConstraint` 类，其效果是只匹配 URL，其中的 `day` 段可以被解析为 `int` 值。

`...`

`[Route("dayofweek/{day:int}")]`

`...`

在这个例子中，我在默认值旁边应用了约束，但是这不是必需的，默认值和约束是相互独立的。表 21-4 列出了简写值和它们代表的类。

表 21-4。直接路由模板中使用的约束类的简写引用

| 速记 | 班级 | 描述 |
| --- | --- | --- |
| `alpha` | `AlphaRouteConstraint` | 当段变量仅包含字母字符时匹配路线 |
| `bool` | `BoolRouteConstraint` | 当航段变量仅包含 `true` 或 `false` 时匹配一条路线 |
| `datetime` | `DateTimeRouteConstraint` | 当段变量可以被解析为一个 `DateTime` 对象时，匹配一条路线 |
| `decimal` `double` `float` `int` | `DecimalRouteConstraint` `DoubleRouteConstraint` `FloatRouteConstraint` `IntRouteConstraint` | 当段变量可以被解析为一个 `decimal`、`double`、`float`、`int` 或 `long` 值时，匹配一条路线 |
| `maxlength` `minlength` | `MaxLengthRouteConstraint` `MinLengthRouteConstraint` | 当线段变量是具有最大或最小长度的 `string` 时，匹配一条路线 |
| `max` `min` | `MaxRouteConstraint` `MinRouteConstraint` | 当航段变量是具有最大值或最小值的 `int` 时，匹配一条路线 |
| `range` | `RangeRouteConstraint` | 当航段变量是一个值范围内的 `int` 时，匹配一条路线 |
| `regex` | `RegexRouteConstraint` | 当段变量与正则表达式匹配时，匹配路径 |

配置约束的参数是在路径模板中定义的。在清单 21-8 中，你可以看到我是如何应用 `range` 约束来限制 `day` 段匹配的值的范围的。

清单 21-8。在 `TodayController.cs` 文件中使用带参数的直接路线约束

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    public class TodayController : ApiController {
        [HttpGet]
        [Route("dayofweek")]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        [Route("dayofweek/{day:range(0, 6)}")]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        [Route("~/getdaynumber")]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

我使用了 `range` 简写来将 `RangeRouteConstraint` 类应用到 `day` 段，如果段值是 0 到 6 之间的一个 `int`，我指定的参数将允许路由匹配一个 URL。约束路由意味着我不能使用可选的段(这两个是相反的功能)，所以我恢复了不带参数的 `DayOfWeek` 方法的版本。

## 在控制器中排序直接路线

正如我在第 20 章中所解释的，URL 路由系统会在应用中列举路由，直到找到一个匹配当前请求的路由。不需要努力寻找最佳匹配，只寻找第一个匹配，之后所有未测试的路由都会被忽略。当使用基于约定的路由时，路由添加到 `HttpRouteCollection` 类的顺序用于指定根据请求测试路由的顺序。

对于直接路由，由 `Route` 属性定义的路由被自动排序，因此最具体的路由被首先注册，而不管动作方法在控制器类中定义的顺序。

为了确定控制器中直接路由的应用顺序，URL 路由功能会计算每个直接路由的路由模板中每个段的优先级。优先级是一个十进制值，然后用于对路由进行排序，使最低值首先匹配。对于每个分段，根据分段类型进行评分，如表 21-5 所述。

表 21-5。分配给直接路由段类型的分数

| 段类型 | 得分 |
| --- | --- |
| 固定段 | one |
| 带约束的可变线段 | Two |
| 无约束的可变段 | three |
| 带约束的总括段 | four |
| 没有约束的总括段 | five |

分数连接在一起(不是相加)形成一个小数值。为了解释这是如何工作的，表 21-6 显示了 `Today` 控制器中一条直接路线的路段，以及路段类型和分数。(注意，包含了由 `RoutePrefix` 属性定义的段。)

表 21-6。示例直接路由的分数

| 段 | 段类型 | 得分 |
| --- | --- | --- |
| `api` | 固定段 | one |
| `today` | 固定段 | one |
| `dayofweek` | 固定段 | one |

## 路由优先级与顺序

将各个分数连接起来，形成优先值`1.112`（第一个分数始终表示为整数，随后的分数表示为小数）。表 21-7 显示了`Today`控制器中定义的所有路径及其优先级值。

表 21-7。The Precedence Values for the Direct Routes in the Today Controller

| 途径 | 优先 |
| --- | --- |
| `api/today/dayofweek` | One point one one |
| `api/today/dayofweek/{day:range(0, 6)}` | One point one one two |
| `getdaynumber` | One |

优先级最低的路由用于首先匹配请求，从而产生以下路由顺序：

`/getdaynumber` (precedence 1.0)   `/api/today/dayofweek` (precedence 1.11)   `/api/today/dayofweek/{day}` (precedence 1.112)

优先级系统通常会创建一个有用的路由排序，但是如果一个控制器定义了两个具有相同优先级的路由，您可能会得到奇怪的结果，因为 Web API 会将路由模板作为字母字符串进行比较。

使用字母表来解决路线排序不是特别有用，但是您可以使用由`Route`属性定义的`Order`属性来控制路线检查的顺序，如清单 21-9 所示。

清单 21-9。将 Order 属性应用于 TodayController.cs 文件中的 Route 属性

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    public class TodayController : ApiController {
        [HttpGet]
        [Route("dayofweek")]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        [Route("dayofweek/{day:range(0, 6)}")]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        [Route("~/getdaynumber", Order=1)]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

默认情况下，路径的`Order`值为`0`，具有最低`Order`值的路径首先被检查。通过将`Order`属性设置为`1`，我已经降级了为`DayNumber`方法定义的路由，产生了以下路由顺序：

`/api/today/dayofweek` (order 0, precedence 1.11)   `/api/today/dayofweek/{day}` (order 0, precedence 1.112)   `/getdaynumber` (order 1, precedence 1.0)

> **Note**
> 首先检查`Order`值，但是如果存在具有相同`Order`值的路由，则考虑优先分数。

### 创建控制器范围的直接路由

在上一节中，我将`Route`属性应用于各个操作方法来创建直接路径，但是您也可以将该属性应用于控制器类来创建直接路径，该路径应用于任何尚未定义直接路径的操作方法。清单 21-10 展示了我如何将`Route`属性应用到`Today`控制器上。

清单 21-10。将 Route 属性应用于 TodayController.cs 文件中的控制器

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    [Route("{action=DayOfWeek}")]
    public class TodayController : ApiController {
        [HttpGet]
        //[Route("dayofweek")]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        [Route("dayofweek/{day:range(0, 6)}")]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        //[Route("~/getdaynumber", Order=1)]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

我已经用模板`{action=DayOfWeek}`将`Route`属性应用于类，该模板与`RoutePrefix`模板相结合来创建这个模板：

`api/today/{action=DayOfWeek}`

通过为`action`变量提供一个默认值，我创建了一个匹配指定动作方法的 URL 的路由（比如`/api/today/daynumber`和`/api/today/dayofweek`）。路由模板还将匹配一个没有指定操作方法（`/api/today`）的 URL，并且默认使用`DayOfWeek`方法。

我将`Route`属性应用于带参数的`DayOfWeek`方法，这意味着它不会被控制器范围的`Route`属性覆盖。然而，如果我将`Route`属性应用于一个控制器，我通常更喜欢在那个级别定义所有的路由，因为我最终忘记了还定义了特定于方法的路由。清单 21-11 显示了我如何在`Today`控制器中整合所有的直接路线。

清单 21-11。合并 TodayController.cs 文件中的直接路线

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    [Route("{action=DayOfWeek}")]
    [Route("{action=DayOfWeek}/{day:range(0, 6)}")]
    public class TodayController : ApiController {
        [HttpGet]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

> **Tip**
> 这是我的个人实践，我怀疑它的出现是因为我试图在使用`Route`属性的同时重新创建基于约定的路由的集中化。如果您喜欢在整个应用中定义直接路线，那么您不需要采用这种约定。

## 自定义 URL 路由

正如您已经了解到的，路由系统的默认行为为管理 web 服务呈现给客户的 API 提供了很大的灵活性。也就是说，如果您发现您无法创建您想要的行为，有几种方法可以定制路由过程，如下一节所述。

### 使用路由特定的消息处理程序

如果使用基于约定的路由，可以指定一个消息处理程序，当路由匹配请求时，该处理程序将用于处理请求，从而允许在标准调度处理程序链之外处理请求。（此功能不适用于直接路由。）清单 21-12 显示了`CustomRouteHandler.cs`文件的内容，我将它添加到了`Infrastructure`文件夹中。

清单 21-12。CustomRouteHandler.cs 文件的内容

```csharp
using System.Net;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
```

`namespace Dispatch.Infrastructure {`

`public class CustomRouteHandler : HttpMessageHandler {`

`protected override Task<HttpResponseMessage> SendAsync(`

`HttpRequestMessage request, CancellationToken cancellationToken) {`

`return Task.FromResult<HttpResponseMessage>(`

`request.CreateResponse(HttpStatusCode.OK, "Today"));`

`}`

`}`

`}`

## Tip

当我需要支持不太适合 Web API 模型的遗留 API 时，我发现特定于路由的消息处理程序非常有用，在这种情况下，将客户端重定向到其他 URL 或为某些请求返回固定响应会非常有用。否则，我会谨慎地使用 technique，因为它改变了应用中正常的请求流，并创建了一个特殊的请求类别，需要对每个新版本进行彻底的测试。

当我在第 19 章的[中向您展示如何向调度链添加消息处理程序时，我从`DelegatingHandler`类派生了我的自定义类，以便 Web API 可以提供对链中的下一个处理程序的引用。](19.html)

为路由设置处理程序时没有链，所以我直接从`HttpMessageHandler`派生了`CustomRouteHandler`类。我已经实现了`SendAsync`方法，因此我创建并返回了一个`HttpResponseMessage`，其结果是 200 (OK)状态代码和字符串`Today`。

## 注册路线和处理程序

在定义路由时，可以使用一个版本的`MapHttpRoute`扩展方法来指定一个定制的处理程序，如清单 21-13 所示。

清单 21-13。在 WebApiConfig.cs 文件中使用自定义处理程序创建路由

```csharp
using System.Web.Http;
using Dispatch.Infrastructure;
namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.Routes.MapHttpRoute(
                name: "CustomHandler",
                routeTemplate: "api/{controller}/{action}",
                defaults: null,
                constraints: null,
                handler: new CustomRouteHandler());
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

我已经定义了一个路由模板，它将匹配所有以`/api`开头的三段 URL。`null`值告诉路由系统我不想使用默认值或约束。最后一个参数是当路由匹配时应该用来处理请求的处理程序，它是我在上一节中定义的`CustomRouteHandler`类的一个实例。

要测试定制处理程序，启动应用并使用浏览器导航到`/Home/Today` URL。当您单击 Get Day 按钮时，客户端将向`/api/today/dayofweek` URL 发送一个 Ajax 请求。URL 将被新路由匹配，使用`CustomRouteHandler`类向客户端发送`Today`响应，如图 [21-3](#Fig3) 所示。

![A978-1-4842-0085-8_21_Fig3_HTML.jpg](img/A978-1-4842-0085-8_21_Fig3_HTML.jpg)

图 21-3。

Using a custom message handler in a route

## 使用数据令牌

可以用数据令牌来定义路由，数据令牌表示为一个`Dictionary<string, object>`，用于向将处理请求的对象提供附加信息。我不喜欢使用数据令牌，原因我在侧栏“数据令牌的问题”中解释过，我建议您谨慎使用它们。

清单 21-14 显示了我如何在`WebApiConfig.cs`文件中用一个定制的消息处理程序重新定义了路由，这样它就定义了数据令牌。没有版本的`MapHttpRoute`扩展方法允许指定数据令牌，所以我必须使用由`HttpRouteCollection`对象定义的`CreateRoute`和`Add`方法，如[第 20 章](20.html)所述。

清单 21-14。在 WebApiConfig.cs 文件中使用数据令牌定义路由

```csharp
using System.Web.Http;
using Dispatch.Infrastructure;
using System.Collections.Generic;
namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.Routes.Add(
                "CustomHandler",
                config.Routes.CreateRoute(
                    routeTemplate: "api/{controller}/{action}",
                    defaults: null,
                    constraints: null,
                    dataTokens: new Dictionary<string, object> {
                        { "response", "Tomorrow" }
                    },
                    handler: new CustomRouteHandler()));
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

我用来设置`CreateRoute`方法的`dataToken`参数的`Dictionary`包含一个单键`response`。清单 21-15 显示了我如何在`CustomRouteHandler`类中使用这个键来设置响应客户端的数据。

清单 21-15。使用 CustomRouteHandler.cs 文件中的数据令牌

```csharp
using System.Net;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
namespace Dispatch.Infrastructure {
    public class CustomRouteHandler : HttpMessageHandler {
        protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage
            request, CancellationToken cancellationToken) {
            string responseString
                = (string)request.GetRequestContext()
                    .RouteData.Route.DataTokens["response"];
            return Task.FromResult<HttpResponseMessage>(
                request.CreateResponse(HttpStatusCode.OK, responseString));
        }
    }
}
```

数据令牌是为路由定义的，而不是为路由匹配的每个请求定义的，它们是通过由`IHttpRoute`接口定义的`DataTokens`属性访问的，我在[第 20 章](20.html)中描述过。为了获得与请求匹配的`IHttpRoute`实现对象，我调用了`HttpRequestMessage`对象上的`GetRequestContext`扩展方法来获得`HttpRequestContext`类的实例，然后读取`Route`属性。

## THE PROBLEM WITH DATA TOKENS

# 内置处理程序和路由类使用数据令牌相互通信

内置处理程序和路由类使用数据令牌相互通信。一个例子是直接路由的优先信息，我在本章前面已经描述过了。数据令牌的问题在于，它们在路由处理程序和其他组件(通常是选择将处理请求的控制器和动作方法的类)之间创建了耦合。这种耦合使得在不理解数据标记的用途和含义的情况下，很难创建 Web API 接口的自定义实现，这是没有文档记录的。在直接路由优先的情况下，你要么需要花一些时间使用调试器和源代码来弄清楚它们是如何工作的，这正是我在本章中所做的，要么从头开始重新创建这个特性，这需要更多的工作和测试。我的建议是，在您自己的代码中避免使用数据标记，并在创建 Web API 接口的自定义实现时仔细检查它们的使用。

## 查看数据令牌的效果

您可以通过启动应用并使用浏览器导航到`/Home/Today` URL 来查看数据令牌的效果。当您单击 Get Day 按钮时，客户端将发送一个请求，该请求将与清单 21-14 中定义的路由相匹配，自定义处理程序将读取令牌值以产生结果，如图 [21-4](#Fig4) 所示。

![A978-1-4842-0085-8_21_Fig4_HTML.jpg](img/A978-1-4842-0085-8_21_Fig4_HTML.jpg)

图 21-4。

Using a data token

## 将自定义约束应用于直接路线

在[第 20 章](20.html)中，我向您展示了如何将自定义约束应用于基于约定的路由，但是直接路由会在路由模板中应用约束，这是一个问题，因为没有自定义类的内置简写名称。

幸运的是，定义一个新的简写名称是一件简单的事情。为了演示这是如何工作的，我定义了一个新的约束，将`SpecificValueConstraint.cs`文件添加到`Infrastructure`文件夹中，并用它来定义清单 21-16 中所示的类。

清单 21-16。`SpecificValueConstraint.cs` 文件的内容

```csharp
using System.Collections.Generic;
using System.Net.Http;
using System.Web.Http.Routing;

namespace Dispatch.Infrastructure {
    public class SpecificValueConstraint : IHttpRouteConstraint {
        private int targetValue;
        public SpecificValueConstraint(int value) {
            targetValue = value;
        }
        public bool Match(HttpRequestMessage request, IHttpRoute route,
            string parameterName, IDictionary<string, object> values,
            HttpRouteDirection routeDirection) {
            int candidateValue;
            return (values.ContainsKey(parameterName))
                && int.TryParse(values[parameterName].ToString(), out candidateValue)
                && targetValue == candidateValue;
        }
    }
}
```

该约束检查段变量是否为指定的`int`值，并将阻止路由匹配请求，除非它是。

### 注册和使用约束速记名

在清单 21-17 中，你可以看到我是如何在`WebApiConfig.cs`文件中为约束创建一个简写名称的。

清单 21-17。在 `WebApiConfig.cs` 文件中注册速记约束名

```csharp
using System.Web.Http;
using Dispatch.Infrastructure;
using System.Collections.Generic;
using System.Web.Http.Routing;

namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            //config.Routes.Add(
            //    "CustomHandler",
            //    config.Routes.CreateRoute(
            //        routeTemplate: "api/{controller}/{action}",
            //        defaults: null,
            //        constraints: null,
            //        dataTokens: new Dictionary<string, object> {
            //            { "response", "Tomorrow" }
            //        },
            //        handler: new CustomRouteHandler()));

            DefaultInlineConstraintResolver resolver
                = new DefaultInlineConstraintResolver();
            resolver.ConstraintMap.Add("specval", typeof(SpecificValueConstraint));
            config.MapHttpAttributeRoutes(resolver);
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

> **Tip**
> 注意，我已经注释掉了使用定制处理程序的基于约定的路由，这样它就不会抢占在`Today`控制器上定义的直接路由。

`DefaultInlineConstraintResolver`类用于解析速记约束名称，并定义一个名为`ConstraintMap`的属性，该属性返回一个用于将速记名称映射到约束类型的字典。

在清单中，我创建了一个`DefaultInlineConstraintResolver`类的新实例，并使用`ConstraintMap.Add`方法定义了一个新的简写名称`specval`，来表示`SpecificValueConstraint`类。然后，我调用`MapHttpAttributeRoutes`方法来设置直接路线，将`DefaultInlineConstraintResolver`对象作为参数传入。最后一步是使用我在清单 21-17 中定义的简写名称将约束应用到直接路由。在清单 21-18 中，您可以看到我如何在`Today`类中更新直接路线。

清单 21-18。在 `TodayController.cs` 文件中使用自定义约束

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    [Route("{action=DayOfWeek}")]
    [Route("{action=DayOfWeek}/{day:specval(2)}")]
    public class TodayController : ApiController {
        // ...action methods omitted for brevity...
    }
}
```

有了这个改变，自定义约束将阻止高亮显示的路线匹配，除非`day`段变量是`2`。

### 应用路线范围的自定义约束

上一节中的自定义约束在单个可变线段上操作，这适合在布线模板中应用约束的直接布线模型。然而，对于不特定于某个段的约束来说，它不起作用，比如我在第 20 章中定义的`UserAgentConstraint`类。这个约束适用于整个路线，这意味着我不能在路线模板中使用它。

Web API URL 系统包括抽象的`RouteFactoryAttribute`类，可以用来创建不适合标准直接路由系统的路由。`RouteFactoryAttribute`类定义了表 [21-8](#Tab8) 中所示的`virtual`属性，这些属性可以在派生类中被覆盖。

表 21-8。

The Virtual Properties Defined by the `RouteFactoryAttribute` Class

| 名字 | 描述 |
| --- | --- |
| `Constraints` | 返回应用于路线的约束集 |
| `DataTokens` | 返回路由的数据令牌 |

| `Order` | 返回将用于排序路线的`Order`值 |

为了将`UserAgentConstraint`应用到直接路由，我在`Infrastructure`文件夹中添加了一个名为`UserAgentConstraintRouteAttribute.cs`的类文件，并用它来定义清单 21-19 中所示的类。

清单 21-19。`useragentconstraintrouteattribute . cs` 文件的内容

```csharp
using System.Collections.Generic;
using System.Web.Http.Routing;

namespace Dispatch.Infrastructure {
    public class UserAgentConstraintRouteAttribute : RouteFactoryAttribute {
        public UserAgentConstraintRouteAttribute(string template)
            : base(template) { }

        public override IDictionary<string, object> Constraints {
            get {
                IDictionary<string, object> constraints
                    = base.Constraints ?? new Dictionary<string, object>();
                constraints.Add("useragent", new UserAgentConstraint("Chrome"));
                return constraints;
            }
        }
    }
}
```

`UserAgentConstraintRouteAttribute`类从`RouteFactoryAttribute`派生并覆盖`Constraints`属性以返回由基类定义的约束集(或者如果需要的话创建一个新字典)。我向集合中添加了一个`UserAgentConstraint`类的新实例，如下所示:

```csharp
constraints.Add("useragent", new UserAgentConstraint("Chrome"));
```

您可以使用任何键来注册约束对象，只要它不对应于路径模板中的可变线段名称。清单 21-20 展示了我如何在`Today`控制器中用`UserAgentConstraintRoute`替换`Route`属性。

清单 21-20。在 `TodayController.cs` 文件中使用自定义路由属性

```csharp
using System;
using System.Web.Http;
using Dispatch.Infrastructure;

namespace Dispatch.Controllers {
    [RoutePrefix("api/today")]
    [Route("{action=DayOfWeek}")]
    [UserAgentConstraintRoute("{action=DayOfWeek}/{day:specval(2)}")]
    public class TodayController : ApiController {
        // ...action methods omitted for brevity...
    }
}
```

其效果是除了在路线模板中定义的每段约束外，还将`UserAgentConstraint`应用于路线。

## 摘要

在这一章中，我描述了 Web API direct routes 是如何工作的，它允许你在动作方法或控制器上定义路径，而不是在`WebApiConfig.cs`文件中。我解释了如何使用`Route`属性创建直接路线，如何定义可选的航段，如何使用默认值定义航段，以及如何应用约束。在本章的最后，我向您展示了如何定制路由过程。在下一章，我将继续描述分派过程，并解释如何使用控制器和动作方法来处理请求。