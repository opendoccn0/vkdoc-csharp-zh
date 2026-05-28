# ASP.NET MVC 中的模型绑定

除了使用连续的数字索引值，我们还可以使用任意字符串键来定义集合项。当我们需要在客户端使用 JavaScript 动态添加或删除控件，并且不想操心维护索引顺序时，这种方法非常有用。要使用此选项，我们需要定义一个名为 `index` 的隐藏输入元素，用于指定该项的键，如清单 17-15 所示。

*清单 17-15. 为项指定任意键*

```
<h4>第一个人</h4>
<input type="hidden" name="index" value="firstPerson"/>
名: @Html.TextBox("[firstPerson].FirstName")
姓: @Html.TextBox("[firstPerson].LastName")

<h4>第二个人</h4>
<input type="hidden" name="index" value="secondPerson"/>
名: @Html.TextBox("[secondPerson].FirstName")
姓: @Html.TextBox("[secondPerson].LastName")
```

我们在输入元素的名称前添加了前缀，以匹配隐藏的 `index` 元素的值。

模型绑定器会检测到 `index`，并在绑定过程中使用它来关联数据值。

## 绑定到字典

默认模型绑定器能够绑定到字典，但前提是我们必须遵循一个非常特定的命名顺序。清单 17-16 提供了一个演示。

*清单 17-16. 绑定到字典*

```
<h4>第一个人</h4>
<input type="hidden" name="[0].key" value="firstPerson"/>
名: @Html.TextBox("[0].value.FirstName")
姓: @Html.TextBox("[0].value.LastName")

<h4>第二个人</h4>
<input type="hidden" name="[1].key" value="secondPerson"/>
名: @Html.TextBox("[1].value.FirstName")
姓: @Html.TextBox("[1].value.LastName")
```

当绑定到 `Dictionary<string, Person>` 或 `IDictionary<string, Person>` 时，字典将包含两个 `Person` 对象，分别位于键 `firstPerson` 和 `secondPerson` 下。我们可以通过如下所示的操作方法来接收数据：

```
[HttpPost]
public ViewResult Register(IDictionary<string, Person> people) {
    // ...
}
```

## 手动调用模型绑定

当操作方法定义参数时，模型绑定过程会自动执行，但我们可以根据需要直接控制该过程。这让我们能够更明确地控制模型对象的实例化方式、数据值的获取位置以及数据解析错误的处理方式。

清单 17-17 演示了一个手动调用绑定过程的操作方法。

*清单 17-17. 手动调用模型绑定过程*

```
[HttpPost]
public ActionResult RegisterMember() {
    Person myPerson = new Person();
    UpdateModel(myPerson);
    return View(myPerson);
}
```

`UpdateModel` 方法接受一个我们先前创建的模型对象作为参数，并尝试使用标准绑定过程为其公共属性获取值。手动调用模型绑定的一个原因是为了支持模型对象中的依赖注入（DI）。例如，如果我们正在使用一个应用程序范围的依赖解析器（我们在第 10 章中描述过），那么我们可以将 DI 添加到 `Person` 模型对象的创建过程中，如清单 17-18 所示。

*清单 17-18. 向模型对象创建添加依赖注入*

```
[HttpPost]
public ActionResult RegisterMember() {
    Person myPerson = (Person)DependencyResolver.Current.GetService(typeof(Person));
    UpdateModel(myPerson);
    return View(myPerson);
}
```

正如我们将要演示的，这并不是将 DI 引入绑定过程的唯一方法。我们将在本章后面向您展示其他方法。

## 将绑定限制到特定数据源

当我们手动调用绑定过程时，可以将绑定过程限制为单一数据源。默认情况下，绑定器会在四个位置查找数据：表单数据、路由数据、查询字符串以及任何上传的文件。清单 17-19 展示了如何将绑定器限制为仅在一个位置（本例中为表单数据）搜索数据。

*清单 17-19. 将绑定器限制到表单数据*

```
[HttpPost]
public ActionResult RegisterMember() {
    Person myPerson = (Person)DependencyResolver.Current.GetService(typeof(Person));
    UpdateModel(myPerson, new FormValueProvider(ControllerContext));
    return View(myPerson);
}
```

此版本的 `UpdateModel` 方法接受一个 `IValueProvider` 接口的实现，该实现成为绑定过程的唯一数据值来源。四个默认数据位置各自都有一个 `IValueProvider` 实现，如表 17-2 所示。

*表 17-2. 内置的 IValueProvider 实现*

| 数据源 | IValueProvider 实现 |
|--------|-------------------------------|
| `Request.Form` | `FormValueProvider` |
| `RouteData.Values` | `RouteDataValueProvider` |
| `Request.QueryString` | `QueryStringValueProvider` |
| `Request.Files` | `HttpFileCollectionValueProvider` |

表 17-2 中列出的每个类都接受一个 `ControllerContext` 构造函数参数，我们可以从同名的 `Controller` 属性中获取该参数，如清单所示。

限制数据源最常见的方法是仅查看表单值。我们可以使用一个巧妙的绑定技巧，这样就不必创建 `FormValueProvider` 的实例，如清单 17-20 所示。

*清单 17-20. 限制绑定器数据源*

```
[HttpPost]
public ActionResult RegisterMember(FormCollection formData) {
    Person myPerson = (Person)DependencyResolver.Current.GetService(typeof(Person));
    UpdateModel(myPerson, formData);
    return View(myPerson);
}
```

`FormCollection` 类实现了 `IValueProvider` 接口，如果我们定义操作方法接受此类型的参数，模型绑定器将为我们提供一个可以直接传递给 `UpdateModel` 方法的对象。

> **提示** `UpdateModel` 方法的其他重载版本允许我们指定要搜索的前缀，以及指定哪些模型属性应包含在绑定过程中。

## 处理绑定错误

用户不可避免地会提供无法绑定到相应模型属性的值——例如，无效的日期或文本形式的数值。当我们显式调用模型绑定时，我们有责任处理任何此类错误。模型绑定器通过抛出 `InvalidOperationException` 来表示绑定错误。错误的详细信息可以通过 `ModelState` 功能找到，我们将在第 18 章中描述。使用 `UpdateModel` 方法时，我们必须准备好捕获异常并使用 `ModelState` 向用户表达错误消息，如清单 17-21 所示。

*清单 17-21. 处理模型绑定错误*

```
[HttpPost]
public ActionResult RegisterMember(FormCollection formData) {
    Person myPerson = (Person)DependencyResolver.Current.GetService(typeof(Person));
    try {
        UpdateModel(myPerson, formData);
    } catch (InvalidOperationException ex) {
        // ...根据 ModelState 提供 UI 反馈
    }
    return View(myPerson);
}
```

作为替代方法，我们可以使用 `TryUpdateModel` 方法，如果模型绑定过程成功，则返回 `true`，如果存在错误，则返回 `false`，如清单 17-22 所示。

`清单 17-22. 使用 TryUpdateModel 方法`

```
[HttpPost]
public ActionResult RegisterMember(FormCollection formData) {
    Person myPerson = (Person)DependencyResolver.Current.GetService(typeof(Person));
    if (TryUpdateModel(myPerson, formData)) {
        // ...正常进行
    } else {
        // ...根据 ModelState 提供 UI 反馈
    }
}
```

选择 `TryUpdateModel` 而非 `UpdateModel` 的唯一原因是如果你不喜欢捕获和处理异常；在模型绑定过程中没有功能上的区别。

> **提示** 当自动调用模型绑定时，绑定错误不会通过异常发出信号。相反，我们必须通过 `ModelState.IsValid` 属性检查结果。我们将在第 18 章解释 `ModelState`。

### 使用模型绑定接收文件上传

### 接收上传文件

我们只需要定义一个接受 `HttpPostedFileBase` 类型参数的动作方法，就能接收上传的文件。模型绑定器会用上传文件对应的数据填充该参数。清单 17-23 展示了一个接收上传文件的动作方法。

`清单 17-23. 在动作方法中接收上传文件`

```
[HttpPost]
public ActionResult Upload(HttpPostedFileBase file) {
    // 将文件保存到服务器磁盘
    string filename = "myfileName"; // ... 选择一个文件名
    file.SaveAs(filename);

    // ... 或直接处理数据
    byte[] uploadedBytes = new byte[file.ContentLength];
    file.InputStream.Read(uploadedBytes, 0, file.ContentLength);
    // 现在对 uploadedBytes 进行处理
}
```

我们必须以特定格式创建 HTML 表单，以允许用户上传文件，如清单 17-24 中的视图所示。

`清单 17-24. 允许用户上传文件的视图`

```
@{
    ViewBag.Title = "Upload";
}

<form action="@Url.Action("Upload")" method="post" enctype="multipart/form-data">
    Upload a photo: <input type="file" name="photo" />
    <input type="submit" />
</form>
```

关键是将 `enctype` 属性的值设置为 `multipart/form-data`。如果不这样做，浏览器只会发送文件名，而不会发送文件本身。（这是浏览器的工作方式，并非 MVC 框架特有的行为。）

在清单中，我们使用字面 HTML 渲染了 `form` 元素。我们也可以使用 `Html.BeginForm` 辅助方法来生成该元素，但只能使用需要四个参数的重载版本。

我们认为字面 HTML 更具可读性。

### 自定义模型绑定系统

我们已经向您展示了默认的模型绑定过程。正如您所料，有几种不同的方式可以自定义绑定系统。在以下各节中，我们将展示一些示例。

### 创建自定义值提供程序

通过定义自定义值提供程序，我们可以将自己的数据源添加到模型绑定过程中。

值提供程序实现 `IValueProvider` 接口，该接口如清单 17-25 所示。

`清单 17-25. IValueProvider 接口`

```
namespace System.Web.Mvc {
    using System;

    public interface IValueProvider {
        bool ContainsPrefix(string prefix);
        ValueProviderResult GetValue(string key);
    }
}
```

模型绑定器调用 `ContainsPrefix` 方法来确定值提供程序能否解析给定前缀的数据。`GetValue` 方法返回给定数据键的值，如果提供程序没有合适的数据，则返回 `null`。清单 17-26 展示了一个值提供程序，它为名为 `CurrentTime` 的属性绑定时间戳。在实际应用中我们可能不需要这样做，但它提供了一个简单的演示。

`清单 17-26. 自定义 IValueProvider 实现`

```
public class CurrentTimeValueProvider : IValueProvider {
    public bool ContainsPrefix(string prefix) {
        return string.Compare("CurrentTime", prefix, true) == 0;
    }

    public ValueProviderResult GetValue(string key) {
        return ContainsPrefix(key) ?
            new ValueProviderResult(DateTime.Now, null, CultureInfo.InvariantCulture)
            : null;
    }
}
```

我们只想响应针对 `CurrentTime` 的请求。当收到此类请求时，我们返回静态属性 `DateTime.Now` 的值。对于所有其他请求，我们返回 `null`，表示无法提供数据。

我们必须将数据值作为 `ValueProviderResult` 类返回。该类有三个构造函数参数。第一个参数是我们想要与请求键关联的数据项。第二个参数用于跟踪模型绑定错误，不适用于我们的示例。最后一个参数是与值相关的区域性信息；我们指定了 `InvariantCulture`。

要向应用程序注册我们的值提供程序，需要创建一个工厂类，该类将创建提供程序的实例。这个类必须派生自抽象类 `ValueProviderFactory`。清单 17-27 展示了我们的 `CurrentTimeValueProvider` 的工厂类。

### 17-27. 自定义值提供器工厂类

```csharp
public class CurrentTimeValueProviderFactory : ValueProviderFactory {
    public override IValueProvider GetValueProvider(ControllerContext controllerContext) {
        return new CurrentTimeValueProvider();
    }
}
```

当模型绑定器想要获取绑定过程的值时，会调用 `GetValueProvider` 方法。我们的实现只是简单地创建并返回 `CurrentTimeValueProvider` 类的一个实例。

**第 17 章 ■ 模型绑定**

最后一步是将工厂类注册到应用程序中，我们在 `Global.asax` 的 `Application_Start` 方法中完成此操作，如清单 17-28 所示。

### 17-28. 注册值提供器工厂
```

## 17.3 模型绑定

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ValueProviderFactories.Factories.Insert(0, new CurrentTimeValueProviderFactory());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

我们通过向静态的`ValueProviderFactories.Factories`集合添加一个实例来注册工厂类。如前所述，模型绑定器会按顺序检查值提供器。如果我们希望自定义提供器优先于内置提供器，则必须使用`Insert`方法将我们的工厂放在集合的第一个位置，如清单所示。如果我们希望提供器作为备用方案，在其他提供器无法提供数据值时使用，则可以使用`Add`方法将工厂类追加到集合末尾，如下所示：

```csharp
ValueProviderFactories.Factories.Add(new CurrentTimeValueProviderFactory());
```

我们可以通过定义一个具有名为`CurrentTime`的`DateTime`参数的操作方法来测试我们的提供器，如清单 17-29 所示。

### 17-29. 使用自定义值提供器的操作方法

```csharp
public ActionResult Clock(DateTime currentTime) {
    return Content("The time is " + currentTime.ToLongTimeString());
}
```

因为我们的值提供器是模型绑定器请求数据的第一个提供器，所以我们能够提供一个将绑定到参数的值。

### 17.3.1 创建依赖感知的模型绑定器

我们展示了如何使用手动模型绑定将依赖注入引入绑定过程，但更优雅的方法是通过从`DefaultModelBinder`类派生并重写`CreateModel`方法来创建 DI 感知的绑定器，如清单 17-30 所示。

### 17-30. 创建 DI 感知的模型绑定器

```csharp
using System;
using System.Web.Mvc;

namespace MvcApp.Infrastructure {
    public class DIModelBinder : DefaultModelBinder {
        protected override object CreateModel(ControllerContext controllerContext,
            ModelBindingContext bindingContext, Type modelType) {
            return DependencyResolver.Current.GetService(modelType) ??
                base.CreateModel(controllerContext, bindingContext, modelType);
        }
    }
}
```

该类使用应用程序范围的依赖解析器来创建模型对象，并在需要时回退到基类实现（基类使用`System.Activator`类通过默认构造函数创建模型实例）。

> **提示** 有关我们的 Ninject 依赖解析器类的详细信息，请参见第 10 章。

我们必须将绑定器注册为应用程序的默认模型绑定器，我们在`Global.asax`的`Application_Start`方法中完成此操作，如清单 17-31 所示。

### 17-31. 注册默认模型绑定器

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ModelBinders.Binders.DefaultBinder = new DIModelBinder();
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

现在，模型绑定过程将能够创建具有依赖关系的模型对象。

### 17.3.2 创建自定义模型绑定器

我们可以通过为特定类型创建自定义模型绑定器来覆盖默认绑定器的行为。清单 17-32 提供了一个演示。

### 17-32. 自定义模型绑定器

```csharp
public class PersonModelBinder : IModelBinder {
    public object BindModel(ControllerContext controllerContext,
        ModelBindingContext bindingContext) {
        // 检查是否存在要更新的现有模型，若不存在则创建一个
        Person model = (Person)bindingContext.Model ??
            (Person)DependencyResolver.Current.GetService(typeof(Person));

        // 判断值提供程序是否包含所需的前缀
        bool hasPrefix = bindingContext.ValueProvider
            .ContainsPrefix(bindingContext.ModelName);
        string searchPrefix = (hasPrefix) ? bindingContext.ModelName + "." : "";

        // 填充模型对象的字段
        model.PersonId = int.Parse(GetValue(bindingContext, searchPrefix, "PersonId"));
        model.FirstName = GetValue(bindingContext, searchPrefix, "FirstName");
        model.LastName = GetValue(bindingContext, searchPrefix, "LastName");
        model.BirthDate = DateTime.Parse(GetValue(bindingContext, searchPrefix, "BirthDate"));
        model.IsApproved = GetCheckedValue(bindingContext, searchPrefix, "IsApproved");
        model.Role = (Role)Enum.Parse(typeof(Role), GetValue(bindingContext, searchPrefix, "Role"));

        return model;
    }

    private string GetValue(ModelBindingContext context, string prefix, string key) {
        ValueProviderResult vpr = context.ValueProvider.GetValue(prefix + key);
        return vpr == null ? null : vpr.AttemptedValue;
    }

    private bool GetCheckedValue(ModelBindingContext context, string prefix, string key) {
        bool result = false;
        ValueProviderResult vpr = context.ValueProvider.GetValue(prefix + key);
        if (vpr != null) {
            result = (bool)vpr.ConvertTo(typeof(bool));
        }
        return result;
    }
}
```

这个类中涉及的内容很多，因此我们将逐步分解并逐一讲解。

首先，我们获取要绑定到的模型对象，如下所示：

```csharp
Person model = (Person)bindingContext.Model ??
    (Person)DependencyResolver.Current.GetService(typeof(Person));
```

当手动调用模型绑定过程时，我们会将一个模型对象传递给 `UpdateModel` 方法；该对象可通过 `BindingContext` 类的 `Model` 属性获取。一个好的模型绑定器会检查模型对象是否可用，如果可用，则将其用于绑定过程。

否则，我们需要负责创建一个模型对象，这可以通过应用程序范围内的依赖解析器（我们在第 10 章中讨论过）来实现。

下一步是判断是否需要使用前缀来从值提供程序请求数据值：

```markdown
```csharp
bool hasPrefix = bindingContext.ValueProvider.ContainsPrefix(bindingContext.ModelName);
string searchPrefix = (hasPrefix) ? bindingContext.ModelName + "." : "";
```

`BindingContext.ModelName` 属性返回我们要绑定到的模型的名称。如果我们在视图中渲染了模型对象，生成的 HTML 中不会包含前缀，但 `ModelName` 仍会返回操作方法参数名称，因此我们通过值提供程序来检查该前缀是否存在。

我们通过 `BindingContext.ValueProvider` 属性访问值提供程序。这使我们能够统一访问所有可用的值提供程序，并且请求将按照本章前面讨论的顺序传递给它们。如果值数据中存在该前缀，我们将使用它。

接下来，我们使用值提供程序为 `Person` 模型对象的属性获取值。示例如下：

```csharp
model.FirstName = GetValue(bindingContext, searchPrefix, "FirstName");
```

我们在模型绑定器类中定义了一个名为 `GetValue` 的方法，该方法从统一的值提供程序中获取 `ValueProviderResult` 对象，并通过 `AttemptedValue` 属性提取字符串值。

我们在第 15 章中解释过，当渲染复选框时，HTML 辅助方法会创建一个隐藏的输入元素，以确保在复选框未选中时也能接收到值。这在模型绑定时会带来一个小问题，因为值提供程序会以字符串数组的形式同时提供两个值。为了解决这个问题，我们使用 `ValueProviderResult.ConvertTo` 方法来处理并给出正确的值：

```csharp
result = (bool)vpr.ConvertTo(typeof(bool));
```

■ **提示** 在此模型绑定器中，我们未执行任何输入验证，这意味着我们默认假设用户已为所有 `Person` 属性提供了有效值。我们将在第 18 章讨论验证，但目前我们主要关注基本的模型绑定过程。

设置好我们关注的属性后（为简化起见，我们省略了 `HomeAddress` 属性），我们返回填充后的模型对象。我们需要注册模型绑定器，这一步在 `Global.asax` 的 `Application_Start` 方法中完成，如清单 17-33 所示。

*清单 17-33. 注册自定义模型绑定器*

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ModelBinders.Binders.Add(typeof(Person), new PersonModelBinder());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

我们通过 `ModelBinders.Binders.Add` 方法注册绑定器，传入绑定器支持的类型以及绑定器类的实例。

### 创建模型绑定器提供程序

注册自定义模型绑定器的另一种方法是实现 `IModelBinderProvider` 接口来创建模型绑定器提供程序，如清单 17-34 所示。

*清单 17-34. 自定义模型绑定器提供程序*

```csharp
using System;
using System.Web.Mvc;
using MvcApp.Models;

namespace MvcApp.Infrastructure {
    public class CustomModelBinderProvider : IModelBinderProvider {
        public IModelBinder GetBinder(Type modelType) {
            return modelType == typeof(Person) ? new PersonModelBinder() : null;
        }
    }
}
```

如果我们有适用于多种类型的自定义绑定器，或者需要维护大量提供程序，这种方法更为灵活。我们在 `Global.asax` 的 `Application_Start` 方法中注册绑定器提供程序，如清单 17-35 所示。

*清单 17-35. 注册自定义绑定器提供程序*

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ModelBinderProviders.BinderProviders.Add(new CustomModelBinderProvider());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

### 使用 `ModelBinder` 特性

注册自定义模型绑定器的最后一种方法是将 `ModelBinder` 特性应用于模型类，如清单 17-36 所示。

*清单 17-36. 使用 `ModelBinder` 特性指定自定义模型绑定器*

```csharp
[ModelBinder(typeof(PersonModelBinder))]
public class Person {
    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    [DataType(DataType.Date)]
    public DateTime BirthDate { get; set; }
    public Address HomeAddress { get; set; }
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
```

`ModelBinder` 特性的唯一参数是绑定此类对象时应使用的模型绑定器类型。我们指定了自定义的 `PersonModelBinder` 类。在这三种方法中，我们倾向于实现 `IModelBinderProvider` 接口来处理复杂需求，这感觉与 MVC 框架其余部分的设计更为一致；或者，在仅需将自定义绑定器与特定模型类型关联时，直接使用 `[ModelBinder]`。不过，由于所有这些技术最终行为相同，因此使用哪种方法其实并不重要。

### 总结

在本章中，我们向您介绍了模型绑定过程的工作原理，展示了默认模型绑定器的运作方式以及该过程可被自定义的不同方法。许多 MVC 框架应用程序仅需默认模型绑定器，它能够很好地处理帮助器方法生成的 HTML。但对于更高级的应用程序，创建能够以更高效或更特定方式生成模型对象的自定义绑定器会非常有用。在下一章中，我们将向您展示如何验证模型对象，以及在接收到无效数据时如何向用户呈现有意义的错误信息。

## 第 18 章：模型验证
```