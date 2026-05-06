# 第 16 章 ■ 模型模板

### 使用模型元数据


### 模板化辅助方法对我们的应用程序和模型数据类型没有特殊了解，因此我们最终得到的 HTML 往往并非所需。图 16-4 渲染出的 HTML 存在若干问题；我们先举两个例子。第一个问题是 `PersonId` 属性被显示出来——我们很少希望允许用户编辑记录标识符，尤其是当这些标识符由后台某个数据库生成并管理时。第二个问题是我们的 `BirthDate` 属性显示为日期*和*时间——而我们当然只想要日期。

在这些情况下，我们不能责怪模板化辅助方法；生成的 HTML 是基于对我们需求的最佳猜测。幸运的是，我们可以使用模型元数据来向辅助方法提供关于如何处理模型类型的指令。元数据通过特性（attributes）来表达，其中特性和参数值为视图辅助方法提供一系列指令。在接下来的章节中，我们将展示如何使用元数据来为辅助方法提供关于标签、显示和编辑器的指示。

### 使用元数据控制编辑和可见性

在我们的 `Person` 类中，`PersonId` 属性是我们不希望用户能够看到或编辑的属性。大多数模型类至少有一个这样的属性，通常与底层存储机制相关——例如，由关系数据库管理的主键。我们可以使用 `HiddenInput` 特性，该特性会使辅助方法渲染一个隐藏的输入字段，如清单 16-6 所示。

*清单 16-6. 使用 `HiddenInput` 特性*

```
public class Person {
    [HiddenInput]
    public int PersonId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime BirthDate { get; set; }
    public Address HomeAddress { get; set; }
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
```

当应用此特性后，`Html.EditorFor` 和 `Html.EditorForModel` 辅助方法将渲染被修饰属性的只读视图，如图 16-5 所示（图中展示的是 `EditorForModel` 辅助方法）。

![Image 168](img/index-544_1.png)

第 16 章 ■ 模型模板

*图 16-5. 在编辑器中强制使用只读视图*

`PersonId` 属性的值被显示出来，但用户无法编辑它。为该属性生成的 HTML 如下：

```
<div class="editor-field">
    <input id="PersonId" name="PersonId" type="hidden" value="1" />
</div>
```

属性的值（此处为 1）被原样渲染，但辅助方法还包含一个该属性的隐藏输入元素，这在编辑器与表单一起使用时很有帮助——我们将在第 17 章讨论模型绑定时以及第 18 章讨论模型验证时回到这个主题。如果我们想完全隐藏一个属性，可以将 `DisplayName` 特性中的 `DisplayValue` 属性值设置为 `false`，如清单 16-7 所示。

*清单 16-7. 使用 `HiddenInput` 特性隐藏属性*

```
public class Person {
    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    ...
}
```

当我们在 `Person` 对象上使用 `Html.EditorForModel` 辅助方法时，会创建一个隐藏输入，以便 `PersonId` 属性的值能够包含在任何表单提交中。这会产生对用户隐藏 `PersonId` 属性的效果，如图 16-6 所示。

![Image 169](img/index-545_1.png)

第 16 章 ■ 模型模板

*图 16-6. 对用户隐藏模型对象属性*

如果我们选择为各个属性渲染 HTML，仍然可以通过使用 `Html.EditorFor` 辅助方法为 `PersonId` 属性创建隐藏输入，如下所示：

```
@Html.EditorFor(m => m.PersonId)
```

`HiddenInput` 属性会被检测到，如果 `DisplayValue` 为 `true`，则会生成以下 HTML：

```
<input id="PersonId" name="PersonId" type="hidden" value="1" />
```

### 从基架中排除属性

如果我们想从生成的 HTML 中排除某个属性，可以使用 `ScaffoldColumn` 特性。



`HiddenInput`属性将属性的值包含在隐藏输入元素中，而`ScaffoldColumn`属性允许我们将属性标记为对脚手架过程不可用。以下是该属性的使用示例：

```csharp
public class Person {

    [ScaffoldColumn(false)]
    public int PersonId { get; set; }
    ...
}
```

当脚手架辅助方法看到`ScaffoldColumn`属性时，它们会完全跳过该属性；不会创建隐藏输入元素，并且该属性的任何细节都不会包含在生成的 HTML 中。生成的 HTML 外观将与使用`HiddenInput`属性时相同，但在表单提交期间不会返回该属性的值——这会影响模型绑定，我们将在本章后面讨论。`ScaffoldColumn`属性对逐属性辅助方法（如`EditorFor`）没有影响。如果在视图中调用`@Html.EditorFor(m => m.PersonId)`，即使存在`ScaffoldColumn`属性，也会为`PersonId`属性生成编辑器。

### 使用元数据设置标签

默认情况下，`Label`、`LabelFor`、`LabelForModel`和`EditorForModel`辅助方法使用属性名称作为它们生成的标签元素的内容。例如，如果我们像这样渲染一个标签：

```csharp
@Html.LabelFor(m => m.BirthDate)
```

生成的 HTML 元素将如下所示：

```html
<label for="BirthDate">BirthDate</label>
```

当然，我们赋予属性的名称通常不是我们希望向用户显示的内容。为此，我们可以应用`System.ComponentModel`命名空间中的`DisplayName`属性，将我们想要的值作为参数传入；清单 16-8 演示了这一点。

*清单 16-8. 使用`DisplayName`属性定义标签*

```csharp
public class Person {

    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    public string FirstName { get; set; }
    public string LastName { get; set; }

    [Display(Name="Date of Birth")]
    public DateTime BirthDate { get; set; }

    public Address HomeAddress { get; set; }
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
```

当标签辅助方法为`BirthDate`属性渲染标签元素时，它们会检测到`Display`属性，并使用`Name`参数的值作为内部文本，如下所示：

```html
<label for="BirthDate">Date of Birth</label>
```

辅助方法也能识别`DisplayName`属性，我们可以以相同的方式应用它。该属性的优点是可以应用于类，这使我们能够使用`Html.LabelForModel`辅助方法。清单 16-9 展示了在`Person`类本身上使用该属性。

*清单 16-9. 在类上使用`DisplayName`属性*

```csharp
[DisplayName("Person Details")]
public class Person {

    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    public string FirstName { get; set; }
    public string LastName { get; set; }

    [Display(Name="Date of Birth")]
    public DateTime BirthDate { get; set; }

    public Address HomeAddress { get; set; }
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
```

我们也可以将`DisplayName`属性应用于属性，但我们通常只对模型类使用此属性。一旦应用了此属性，如果我们调用以下辅助方法：

```csharp
@Html.LabelForModel()
```

将生成以下 HTML：

```html
<label for="">Person Details</label>
```

### 使用元数据设置数据值

我们还可以使用元数据来提供关于如何显示模型属性的说明；这就是我们解决出生日期属性包含时间问题的方法。我们需要的属性是`DataType`，如清单 16-10 所示。

*清单 16-10. 使用`DataType`属性*

```csharp
public class Person {

    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    public string FirstName { get; set; }
    public string LastName { get; set; }

    [DataType(DataType.Date)]
    [Display(Name="Date of Birth")]
    public DateTime BirthDate { get; set; }
}
```

![Image 170](img/index-548_1.png)



`public Address HomeAddress { get; set; }`

`public bool IsApproved { get; set; }`

`public Role Role { get; set; }`

`}`

`DataType`属性从`DataType`枚举中获取一个值作为参数。在示例中，我们指定了`DataType.Date`值，这会导致模板化帮助器将`BirthDate`属性的值渲染为不带时间的日期。你可以在图 16-7 中看到此效果。

*图 16-7. 使用`DataType`属性*

表 16-3 描述了`DataType`枚举中最有用的值。

*表 16-3. `DataType`枚举的值*

| 值 | 描述 |
| --- | --- |
| `DateTime` | 显示日期和时间（这是`System.DateTime`值的默认行为） |
| `Date` | 显示`DateTime`的日期部分 |
| `Time` | 显示`DateTime`的时间部分 |
| `Text` | 显示单行文本 |
| `MultilineText` | 在`textarea`元素中渲染值 |
| `Password` | 显示数据，使单个字符被遮蔽 |
| `Url` | 将数据显示为 URL（使用 HTML `a`元素） |
| `EmailAddress` | 将数据显示为电子邮件地址（使用带有`mailto` href 的`a`元素） |

这些值的效果取决于它们所关联的属性类型以及我们使用的帮助器。例如，`MultilineText`值会导致那些为属性创建编辑器的帮助器创建一个 HTML `textarea`元素，但会被显示帮助器忽略。这是合理的——`textarea`元素允许用户编辑值，但当我们以只读形式显示数据时，这没有意义。同样，`Url`值仅对显示帮助器有效，这些帮助器会渲染一个 HTML `a`元素来创建链接。

### 使用元数据选择显示模板

顾名思义，模板化帮助器使用显示模板生成 HTML。所使用的模板基于正在处理的属性类型以及所使用的帮助器种类。我们可以使用`UIHint`属性来指定我们想要用于渲染属性 HTML 的模板，如清单 16-11 所示。

*清单 16-11. 使用`UIHint`属性*

```csharp
public class Person {

    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    [UIHint("MultilineText")]
    public string FirstName { get; set; }

    public string LastName { get; set; }

    [DataType(DataType.Date)]
    [Display(Name="Date of Birth")]
    public DateTime BirthDate { get; set; }

    public Address HomeAddress { get; set; }

    public bool IsApproved { get; set; }

    public Role Role { get; set; }

}
```

在清单中，我们指定了`MultilineText`模板，当与编辑器帮助器（如`EditorFor`或`EditorForModel`）一起使用时，该模板会为`FirstName`属性渲染一个 HTML `textarea`元素。表 16-4 展示了 MVC 框架包含的内置模板集。

*表 16-4. 内置的 MVC 框架视图模板*

| 值 | 效果（编辑器） | 效果（显示器） |
| --- | --- | --- |
| `Boolean` | 为`bool`值渲染一个复选框。对于可为空的`bool?`值，会创建一个`select`元素，其中包含 True、False 和 Not Set 选项。 | 与编辑器帮助器相同，但额外添加了`disabled`属性，用于渲染只读 HTML 控件。 |
| `Collection` | 为`IEnumerable`序列中的每个元素渲染适当的模板。序列中的元素不必是相同类型。 | 与编辑器帮助器相同。 |
| `Decimal` | 渲染一个单行文本框输入元素，并将数据值格式化为显示两位小数。 | 渲染数据值，格式化为两位小数。 |
| `EmailAddress` | 在单行文本框输入元素中渲染值。 | 使用 HTML `a`元素和格式化为`mailto` URL 的`href`属性渲染一个链接。 |
| `HiddenInput` | 创建一个隐藏的输入元素。 | 渲染数据值并创建一个隐藏的输入元素。 |
| `Html` | 在单行文本框输入元素中渲染值。 | 使用 HTML `a`元素渲染一个链接。 |
| `MultilineText` | 渲染一个包含数据值的 HTML `textarea`元素。 | 渲染数据值。 |
| `Object` | 见本表后的说明。 | 见本表后的说明。 |



### 密码

在单行文本框中渲染值。渲染数据值元素，使字符不被遮蔽。可显示但可编辑。

### 字符串

在单行文本框中渲染值。渲染数据值元素。

### 文本

与`String`模板相同。

### 网址

在单行文本框中渲染值。使用 HTML `a`元素渲染链接。内部 HTML 和`href`属性均设置为数据值。

## 第 16 章：模型模板

**注意：** 使用`UIHint`属性时必须谨慎。如果我们选择的模板无法应用于所应用属性的类型，将会收到异常——例如，将`Boolean`模板应用于字符串属性。

`Object`模板是一个特例——它是脚手架辅助器用于为视图模型对象生成 HTML 的模板。该模板检查对象的每个属性，并为属性类型选择最合适的模板。`Object`模板会考虑诸如`UIHint`和`DataType`属性之类的元数据。

### 将元数据应用于伙伴类

并非总是能够将元数据应用于实体模型类。当模型类是自动生成的时，通常会出现这种情况，例如有时使用 ORM 工具（如 Entity Framework）时（尽管不是我们在 SportsStore 应用程序中使用 Entity Framework 的方式）。我们对自动生成的类所做的任何更改（例如应用属性）都将在工具下次更新类时丢失。

这个问题的解决方案是确保模型类被定义为`partial`，并创建第二个包含元数据的分部类。许多自动生成类的工具默认会创建分部类，包括 Entity Framework。清单 16-12 展示了修改后的`Person`类，使其看起来像是自动生成的——没有元数据，并且该类被定义为`partial`。

*清单 16-12. 分部模型类*

```
public partial class Person {
    public int PersonId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime BirthDate { get; set; }
    public Address HomeAddress { get; set; }
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
```

下一步是定义另一个与清单 16-13 中对应的分部`Person`类。前一个类我们无法修改——我们做的任何更改在类重新生成时都会丢失，因此我们创建第二个分部`Person`类，以便能够进行持久性的添加。当编译器构建我们的应用程序时，这两个分部类会被合并。

清单 16-11 展示了我们可以修改的分部类。

*清单 16-13. 定义元数据伙伴类*

```
[MetadataType(typeof(PersonMetadataSource))]
public partial class Person {
}
```

分部类必须具有相同的名称，并在同一个命名空间中声明——当然，还必须使用`partial`关键字声明。就元数据而言，关键新增内容是`MetadataType`属性，它允许我们通过将伙伴类的类型作为参数传递，将伙伴类与`Person`类关联起来。

在清单中，我们指定了`Person`类的元数据可以在名为`PersonMetadataSource`的类中找到，如清单 16-14 所示。

*清单 16-14. 定义元数据类*

```
class PersonMetadataSource {
    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    [DataType(DataType.Date)]
    public DateTime BirthDate { get; set; }
}
```

伙伴类只需要包含我们想要应用元数据的属性——例如，我们不必复制`Person`类的所有属性。在清单中，我们使用了`HiddenInput`属性来隐藏`PersonId`属性，并使用了`DataType`属性来确保`BirthDate`属性正确显示。

### 处理复杂类型参数

模板化过程依赖于我们在上一节中描述的`Object`模板。每个属性都会被检查，并选择一个模板来渲染表示该属性及其数据值的 HTML。

您可能已经注意到，当我们使用脚手架辅助器`EditorForModel`和`DisplayForModel`时，并非所有属性都被渲染了。特别是，`HomeAddress`属性被忽略了。这是因为`Object`模板仅对*简单类型*进行操作——特别是那些可以使用`System.ComponentModel.TypeDescriptor`类的`GetConverter`方法从字符串值解析的类型。这包括 C#内置类型，如`int`、`bool`和`double`，以及许多常见的框架类型，包括`Guid`和`DateTime`。

这种策略的结果是脚手架不是递归的。给定一个要处理的对象，脚手架模板化视图辅助器只会为简单属性类型生成 HTML，并忽略任何本身是复杂对象的属性。虽然这可能不方便，但这是一个明智的策略；MVC 框架不知道我们的模型对象是如何创建的，如果`Object`模板是递归的，那么我们很容易触发 ORM 的延迟加载功能，这将导致我们读取并渲染底层数据库中的每个对象。如果我们想为复杂属性渲染 HTML，我们必须显式地这样做，如清单 16-15 所示的视图所示。

*清单 16-15. 处理复杂类型属性*

```
@model MVCApp.Models.Person
@{
    ViewBag.Title = "Index";
}
<h4>Person</h4>
<div class="column">
    @Html.EditorForModel()
</div>
<div class="column">
    @Html.EditorFor(m => m.HomeAddress)
</div>
```

我们可以使用`EditorForModel`来处理视图模型对象的简单属性，然后使用对`Html.EditorFor`的显式调用来为`HomeAddress`属性生成 HTML。

图 16-8 展示了渲染此视图的效果。

*图 16-8. 显式处理复杂类型属性*

`HomeAddress`属性的类型返回一个`Address`对象，我们可以像对`Person`类一样，将相同的元数据应用于`Address`类。当我们在`HomeAddress`属性上使用`EditorFor`辅助器时，`Object`模板会被显式调用，因此所有元数据约定都会得到遵守。

### 自定义模板化视图辅助器系统

我们已经向您展示了如何使用元数据来塑造模板化辅助器渲染数据的方式，但这是 MVC 框架，因此有一些高级选项可以让我们完全自定义模板化辅助器。在以下部分中，我们将向您展示如何补充或替换内置支持以创建非常具体的结果。

### 创建自定义编辑器模板

自定义模板化辅助器最简单的方法之一是创建自定义模板。这允许我们精确地渲染我们想要的 HTML。作为示例，我们将为`Person`类中的`Role`属性创建一个自定义模板。该属性的类型是`Role`枚举中的一个值，但默认的渲染方式存在问题。清单 16-16 展示了一个使用模板化辅助器为此属性渲染 HTML 的简单视图。

*清单 16-16. 对 Person.Role 属性进行操作的视图*

```
@model MVCApp.Models.Person
<p>
    @Html.LabelFor(m => m.Role):
    @Html.EditorFor(m => m.Role)
</p>
<p>
    @Html.LabelFor(m => m.Role):
    @Html.DisplayFor(m => m.Role)
</p>
```

这是一个非常简单的视图；我们为`Role`属性渲染标签、编辑器和显示内容。

图 16-9 展示了渲染此视图的输出。

*图 16-9. 为 Person.Role 属性渲染模板*



标签和显示模板都没问题，但我们不喜欢编辑器的渲染方式。`Role` 枚举中只定义了三个值（`Admin`、`User` 和 `Guest`），但生成的 HTML 却允许用户为该属性提供任意值。这远非理想情况。当然，我们可以使用 `Html.DropDownListFor` 辅助方法，但这也不理想，因为我们不希望每次需要 `Role` 编辑器时都手动重复编写它。

相反，我们将创建一个自定义编辑器视图，这本质上意味着在特定位置创建一个分部视图（我们在第 15 章中介绍过分部视图）。首先，我们需要在项目的 `~/Views/Shared` 文件夹中创建一个名为 `EditorTemplates` 的文件夹。然后右键单击新文件夹，从弹出菜单中选择“添加视图”。将视图名称设置为 `Role`，勾选创建强类型视图的选项，将模型类设置为 `Role`，并勾选创建分部视图的选项，如图 16-10 所示。

*图 16-10. 创建用作模板的分部视图*

创建好新的分部视图后，我们可以添加标准的 Razor 语法来生成所需的编辑器。创建 HTML 的方法有很多种——最简单的是混合使用静态 HTML 元素和 Razor 标签，如清单 16-17 所示。

*清单 16-17. 自定义视图编辑器模板*

```
@model Role

<select id="Role" name="Role">
@foreach (Role value in Enum.GetValues(typeof(Role))) {
    <option value="@value" @(Model == value ? "selected=\"selected\"" : "")>@value
    </option>
}
</select>
```

此视图创建了一个 HTML `select` 元素，并为 `Role` 枚举中的每个值填充了一个 `option` 元素。我们在 `foreach` 循环中检查传入的值是否与当前元素匹配，以便正确设置 `selected` 属性。

当我们为此属性渲染编辑器时，将使用我们的分部视图来生成 HTML。图 16-11 展示了我们的分部视图对 `Html.EditorForModel` 辅助方法的影响。无论我们使用哪个内置编辑器辅助方法，它们都会找到并使用我们的 `Role.cshtml` 模板。

*图 16-11. 自定义编辑器模板的效果*

模板的名称对应的是参数的*类型*，而不是其名称；我们的自定义模板将用于任何 `Role` 类型的属性。作为一个简单示例，清单 16-18 包含一个使用 `Role` 枚举的简单模型类。

*清单 16-18. 使用 Role 枚举的简单模型类*

```
public class SimpleModel {
    public string Name { get; set; }
    public Role Status { get; set; }
}
```

图 16-12 展示了将 `Html.EditorForModel` 辅助方法应用于 `SimpleModel` 对象的效果——我们可以看到 `Role.cshtml` 模板已被用于为 `Status` 属性渲染编辑器。

*图 16-12. 为 Role 属性渲染编辑器*

**理解模板搜索顺序**

我们的 `Role.cshtml` 模板之所以有效，是因为 MVC 框架在针对给定的 C# 类型使用内置模板之前，会先查找自定义模板。实际上，MVC 框架遵循一个非常具体的顺序来查找合适的模板：

1. 传递给辅助方法的模板——例如，`Html.EditorFor(m => m.SomeProperty, "MyTemplate")` 将导致使用 `MyTemplate`。
2. 由元数据属性（例如 `UIHint`）指定的任何模板。
3. 与元数据指定的任何数据类型（例如 `DataType` 属性）关联的模板。
4. 与正在处理的数据类型的 .NET 类名对应的任何模板。
5. 如果正在处理的数据类型是简单类型，则使用内置的 `String` 模板。
6. 与数据类型的基类对应的任何模板。
7. 如果数据类型实现了 `IEnumerable`，则将使用内置的 `Collection` 模板。



### 8. 如果以上方法均无效，则将使用 `Object` 模板——但需遵循脚手架不递归的规则。

上述部分步骤依赖于内置模板，这些模板在表 16-4 中进行了描述。在模板搜索过程的每个阶段，MVC 框架都会查找名为 `EditorTemplates/<名称>` 或 `DisplayTemplates/<名称>` 的模板。对于我们的 `Role` 模板，我们满足了搜索过程中的第 4 步：我们创建了一个名为 `Role.cshtml` 的模板，并将其放置在 `~/Views/Shared/EditorTemplates` 文件夹中。

自定义模板的查找方式与常规视图相同，这意味着我们可以创建特定于控制器的自定义模板，并将其放置在 `~/Views/<控制器>/EditorTemplates` 文件夹中，以覆盖 `~/Views/Shared` 文件夹中的模板。在第 15 章中，我们将更详细地解释视图的定位方式。

![图 176](img/index-558_1.png)

### 创建自定义显示模板

创建自定义显示模板的过程与创建自定义编辑器模板类似，区别在于我们将模板放置在 `DisplayTemplates` 文件夹中。清单 16-19 展示了 `Role` 枚举的一个自定义显示模板；我们已将此文件创建为 `~/Views/Shared/DisplayTemplates/Role.cshtml`。

*清单 16-19. 一个自定义显示模板*

```
@model Role

@foreach (Role value in Enum.GetValues(typeof(Role))) {

    if (value == Model) {

        <b>@value</b>

    } else {

        @value

    }

}
```

此模板列出了 `Role` 枚举中的所有值，并用粗体突出显示与模型值对应的那个值。图 16-13 展示了为 `Person.Role` 属性渲染显示内容的效果。

*图 16-13. 使用自定义显示模板*

### 创建通用模板

我们并不局限于创建特定类型的模板。例如，我们可以创建一个适用于所有枚举的模板，然后通过 `UIHint` 属性指定使用此模板。如果你查看“理解模板搜索顺序”边栏中的模板搜索序列，你会看到使用 `UIHint` 属性指定的模板优先于特定类型的模板。

清单 16-20 展示了位于 `~/Views/Shared/EditorTemplates` 文件夹中名为 `Enum.cshtml` 的模板。此模板是对 C# 枚举的更通用处理。

*清单 16-20. 一个通用的枚举编辑器模板*

```
@model Enum

@Html.DropDownListFor(m => m, Enum.GetValues(Model.GetType())

    .Cast<Enum>()

    .Select(m => {

        string enumVal = Enum.GetName(Model.GetType(), m);

        return new SelectListItem() {

            Selected = (Model.ToString() == enumVal),

            Text = enumVal,

            Value = enumVal

        };

    }))
```

此模板的视图模型类型是 `Enum`，这使我们能够处理任何枚举。我们本可以再次使用静态 HTML 和 Razor 标签来创建模板，但我们想展示可以使用其他 HTML 辅助方法来构建模板；在此例中，我们使用了强类型的 `DropDownListFor` 辅助方法，并运用了一些 LINQ 魔法将枚举值转换为 `SelectListItems`。清单 16-21 展示了应用于 `Person.Role` 属性的 `UIHint` 模板。

*清单 16-21. 使用 UIHint 属性指定自定义模板*

```
public partial class Person {

    public int PersonId { get; set; }

    public string FirstName { get; set; }

    public string LastName { get; set; }

    public DateTime BirthDate { get; set; }

    public Address HomeAddress { get; set; }

    public bool IsApproved { get; set; }

    [UIHint("Enum")]

    public Role Role { get; set; }

}
```

这种方法提供了一个更通用的解决方案，但它缺乏特定类型模板所具有的自动优雅性。拥有一个可以广泛应用的模板可能更方便——只要你能正确应用这些属性。

### 替换内置模板

如果我们创建一个与某个内置模板同名的自定义模板，MVC 框架将优先使用自定义版本而非内置版本。清单 16-22 展示了 `Boolean` 模板的替代品，该模板用于渲染 `bool` 和 `bool?` 值。表 16-4 描述了其他内置模板的功能。

![图 177](img/index-560_1.png)

*清单 16-22. 替换内置模板*

```
@model bool?

@if (ViewData.ModelMetadata.IsNullableValueType && Model == null) {

    @:True False <b>Not Set</b>

} else if (Model.Value) {

    @:<b>True</b> False Not Set

} else {

    @:True <b>False</b> Not Set

}
```

我们采用了与内置 `Boolean` 模板不同的方法——所有值都被视为可为空，我们只是简单地突出显示与模型对象对应的值。这样做除了演示如何覆盖内置模板之外，没有其他令人信服的理由。清单中的模板是一个显示模板，因此我们将其放置在 `~/Views/Shared/DisplayTemplates` 文件夹中。

> **注意** 在为具有可为空等效类型的类型创建模板时，将视图模型类型设置为可为空类型是明智的。例如，在清单 16-22 中，我们指定模型类型为 `bool?` 而不是 `bool`。MVC 框架期望模板能够处理 null 值，如果你的模型类型不支持这一点，则会抛出异常。我们可以通过读取 `ViewData.ModelMetadata.IsNullableValueType` 属性来确定视图模型对象是否可为空，如清单所示。

当我们为 `bool` 或 `bool?` 值渲染显示内容时，将使用我们的自定义模板。图 16-14 展示了一个输出示例。

*图 16-14. 使用自定义模板覆盖内置模板*

> **提示** 内置模板的自定义替代品的搜索顺序遵循标准模板搜索模式。我们将视图放置在 `~/Views/Shared/DisplayTemplates` 文件夹中，这意味着在任何需要 `Boolean` 模板的情况下，MVC 框架都将使用此模板。我们可以通过将模板放置在 `~/Views/<控制器>/DisplayTemplates` 文件夹中，将模板的焦点缩小到单个控制器。

### 使用 `ViewData.TemplateInfo` 属性

MVC 框架提供了 `ViewData.TemplateInfo` 属性，以简化自定义视图模板的编写。该属性返回一个 `TemplateInfo` 对象。表 16-5 描述了此类中最有用的成员。

*表 16-5. `TemplateInfo` 类的有用成员*

| 成员 | 描述 |
|--------|-------------|
| `FormattedModelValue` | 返回当前模型的字符串表示形式，同时考虑格式化元数据（例如 `DataType` 属性）。详情请参阅下一节的说明。 |
| `GetFullHtmlFieldId()` | 返回一个可用于 HTML `id` 属性的字符串。 |
| `GetFullHtmlFieldName()` | 返回一个可用于 HTML `name` 属性的字符串。 |
| `HtmlFieldPrefix` | 返回字段前缀；详情请参阅下一节的说明。 |

### 尊重数据格式化

`TemplateInfo` 属性中最有用的可能是 `FormattedModelValue`，它使我们能够尊重格式化元数据，而无需自己检测和处理这些属性。清单 16-23 展示了一个名为 `DateTime.cshtml` 的自定义模板，它为 `DateTime` 对象生成一个编辑器。

*清单 16-23. 在自定义视图模板中考虑格式化元数据*

```
@model DateTime

@Html.TextBox("", ViewData.TemplateInfo.FormattedModelValue)
```

这是一个非常简单的模板。我们只需调用 `Html.TextBox` 辅助方法，并传入 `ViewData.TemplateInfo.FormattedModelValue` 属性的值。如果我们对 `Person` 模型类中的 `BirthDate` 属性应用 `DataType` 属性，如下所示：

```
...

[DataType(DataType.Date)]

public DateTime BirthDate { get; set; }

...
```

那么 `FormattedModelValue` 属性返回的值将只是 `DateTime` 值的日期部分。图 16-15 展示了该模板的输出。

![图 178](img/index-562_1.png)



### 使用 FormattedModelValue 属性考虑格式元数据

处理 HTML 前缀

当渲染视图层次结构时，MVC 框架会跟踪我们正在渲染的属性名称，并通过 `TemplateInfo` 对象的 `HtmlFieldPrefix` 属性为我们提供唯一的引用点。这在处理嵌套对象时尤其有用，例如 `Person` 类的 `HomeAddress` 属性（它是一个 `Address` 对象）。如果我们为这样的属性渲染模板：

```
@Html.EditorFor(m => m.HomeAddress.PostalCode)
```

那么传递给模板的 `HtmlFieldPrefix` 值将是 `HomeAddress.PostalCode`。我们可以利用此信息确保生成的 HTML 元素能够被唯一标识——通常的做法是通过 `id` 和 `name` 属性来实现。`HtmlFieldPrefix` 属性返回的值通常不能直接用作属性值，因此 `TemplateInfo` 对象提供了 `GetFullHtmlFieldId` 和 `GetFullHtmlFieldName` 方法，将唯一 ID 转换为可用的形式。当我们学习第 17 章的模型绑定时，HTML 前缀的值将变得显而易见。

### 向模板传递附加元数据

有时，我们希望向模板提供无法通过内置属性表达的额外指示。我们可以使用 `AdditionalMetadata` 属性来实现这一点，如清单 16-24 所示。

*清单 16-24. 使用 AdditionalMetadata 属性*

```
[AdditionalMetadata("RenderList", "true")]
public bool IsApproved { get; set; }
```

我们将 `AdditionalMetadata` 属性应用于 `IsApproved` 属性；该属性接受键/值参数来传递我们想要的信息。在此示例中，我们定义了一个键 `RenderList`，用于指定 `bool` 属性的编辑器应该是下拉列表（`RenderList` 为 `true`）还是文本框（`RenderList` 为 `false`）。我们通过模板中的 `ViewData` 属性检测这些值，如编辑器模板 `Boolean.cshtml` 在清单 16-25 中所示。

*清单 16-25. 使用 AdditionalMetadata 值*

```
@model bool?

@{
    bool renderList = true;
    if (ViewData.ModelMetadata.AdditionalValues.ContainsKey("RenderList")) {
        renderList =
            bool.Parse(ViewData.ModelMetadata.AdditionalValues["RenderList"].ToString());
    }
}

@if (renderList) {
    SelectList list = ViewData.ModelMetadata.IsNullableValueType ?
        new SelectList(new [] {"True", "False", "Not Set"}, Model) : new SelectList(new [] {"True", "False"}, Model);
    @Html.DropDownListFor(m => m, list)
} else {
    @Html.TextBoxFor(m => m)
}
```

我们可以通过 `ViewData.ModelMetadata.AdditionalValues` 集合访问属性中的键/值对，如清单中粗体所示。重要的是，不要假设你正在检查的附加值一定存在。在替换内置模板时尤其如此，因为很难预先确定你的模板将用于哪些模型对象。

### 理解元数据提供程序系统

到目前为止，我们展示的元数据示例都依赖于 `DataAnnotationsModelMetadataProvider` 类，该类负责检测和处理我们添加到类中的属性，以便处理模板和格式选项。

模型元数据系统的基础是 `ModelMetadata` 类，它包含许多指定模型或属性应如何渲染的属性。`DataAnnotationsModelMetadata` 处理我们应用的属性，并在 `ModelMetadata` 对象中设置属性值，然后将其传递给模板系统进行处理。表 16-6 显示了 `ModelMetadata` 类中最有用的属性。

*表 16-6. ModelMetadata 类的有用成员*

| 成员 | 描述 |
|--------|-------------|
| `DataTypeName` | 提供关于数据项含义的信息；该值由 `DataType` 属性的值设置。 |



### `DisplayFormatString`

返回一个复合格式字符串，例如 `{0:2}`。该值可以直接通过 `DisplayFormat` 特性（通过为 `DataFormatting` 属性提供值）设置，也可以间接通过其他特性设置。例如，传递给 `DataType` 特性的 `DataType.Currency` 值会生成一个格式字符串，该字符串会产生两位小数和一个货币符号。

### `DisplayName`

返回数据项的人类可读名称；该值通过 `Display` 或 `DisplayName` 特性设置。

### `EditFormatString`

与 `DisplayFormatString` 对应的编辑器版本。

### `HideSurroundingHtml`

如果应隐藏 HTML 元素，则返回 `true`；通过将 `HiddenInput` 特性与 `DisplayValue` 值 `false` 一起使用，可将其设置为 `true`。

### `Model`

返回正在处理的模型对象。

### `NullDisplayText`

返回当值为 `null` 时应显示的字符串。

### `ShowForDisplay`

如果项目应包含在显示（而非编辑）脚手架中，则返回 `true`。通过 `ScaffoldColumn` 特性设置。

### `ShowForEdit`

如果项目应包含在编辑（而非显示）脚手架中，则返回 `true`。通过 `ScaffoldColumn` 特性设置。

### `TemplateHint`

返回应用于渲染项目的模板名称。通过 `UIHint` 特性设置。

`DataAnnotationsModelMetadataProvider` 类根据我们应用的特性设置表 16-6 中的值。该类的名称源于这些特性大多（但并非全部）来自 `System.ComponentModel.DataAnnotations` 命名空间。

### 创建自定义模型元数据提供程序

如果数据注解系统不符合我们的需求，我们可以创建自定义模型元数据提供程序。提供程序必须派生自抽象的 `ModelMetadataProvider` 类，如清单 16-26 所示。

**清单 16-26. `ModelMetadataProvider` 类**

```csharp
namespace System.Web.Mvc {

using System.Collections.Generic;

public abstract class ModelMetadataProvider {

public abstract IEnumerable<ModelMetadata> GetMetadataForProperties(

object container, Type containerType);

public abstract ModelMetadata GetMetadataForProperty(

Func<object> modelAccessor, Type containerType, string propertyName);

public abstract ModelMetadata GetMetadataForType(

Func<object> modelAccessor, Type modelType);

}

}
```

我们可以实现这些方法中的每一个来创建自定义提供程序。一种更简单的方法是从 `AssociatedMetadataProvider` 派生一个类，该类为我们处理反射，并且只需要我们实现一个方法。清单 16-27 显示了以这种方式创建的骨架元数据提供程序。

**清单 16-27. 骨架自定义模型元数据提供程序**

```csharp
public class CustomModelMetadataProvider : AssociatedMetadataProvider{

protected override ModelMetadata CreateMetadata(

IEnumerable<Attribute> attributes,

Type containerType,

Func<object> modelAccessor,

Type modelType,

string propertyName) {

//... 实现代码写在这里...

}

}
```

对于正在渲染的每个模型对象或属性，MVC 框架都会调用此 `CreateMetadata` 方法。表 16-7 描述了这些参数。我们的描述针对的是单个属性被渲染的情况，因为这是最常见的用法，但如果我们渲染脚手架模板，该方法也会针对视图模型本身被调用。在我们的示例中，这意味着会先为 `Person` 对象调用一次，然后为 `Person` 类定义的每个属性各调用一次。

**表 16-7. `CreateMetadata` 方法的参数**

| 参数 | 描述 |
|-----------|-------------|
| `attributes` | 应用于该特性的属性集 |
| `containerType` | 包含当前属性的对象的类型 |
| `modelAccessor` | 返回属性值的 `Func` |
| `modelType` | 当前属性的类型 |
| `propertyName` | 当前属性的名称 |

我们可以自由实现任何我们选择的元数据策略。清单 16-28 展示了一种简单的方法，用于格式化某些属性的名称。

**清单 16-28. 一个简单的自定义模型元数据提供程序**



```csharp
public class CustomModelMetadataProvider : AssociatedMetadataProvider
{
    protected override ModelMetadata CreateMetadata(
        IEnumerable<Attribute> attributes,
        Type containerType,
        Func<object> modelAccessor,
        Type modelType,
        string propertyName)
    {
        ModelMetadata metadata = new ModelMetadata(this, containerType, modelAccessor,
            modelType, propertyName);

        if (propertyName != null && propertyName.EndsWith("Name"))
        {
            metadata.DisplayName = propertyName.Substring(0, propertyName.Length - 4);
        }

        return metadata;
    }
}
```

我们实现的第一部分创建了 `ModelMetadata` 对象，该对象必须从 `CreateMetadata` 方法返回；`ModelMetadata` 的构造函数参数与方法参数完美对应。创建结果对象后，我们可以通过设置表 16-6 中描述的属性来表达我们的策略。在这个简单的示例中，如果属性名称以 `Name` 结尾，我们将移除名称的最后四个字符，例如，`FirstName` 将变为 `First`。

我们在 `Global.asax` 的 `Application_Start` 方法中注册我们的提供程序，如清单 16-29 所示。

![图片 179](img/index-567_1.png)

**第 16 章 ■ 模型模板**

*清单 16-29. 注册自定义模型元数据提供程序*

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ModelMetadataProviders.Current = new CustomModelMetadataProvider();
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

我们将静态属性 `ModelMetadataProviders.Current` 的值设置为自定义类的一个实例。MVC 框架仅支持一个提供程序，因此我们的元数据将是唯一被使用的元数据。图 16-16 展示了我们的提供程序的效果，我们在 `Person` 对象上使用了 `Html.EditorForModel` 辅助方法。

*图 16-16. 自定义模型元数据提供程序的效果*

### 自定义数据注解模型元数据提供程序

自定义模型元数据提供程序的问题在于，我们会失去数据注解元数据带来的好处。如果你查看图 16-16，可以看到我们生成的 HTML 存在本章开始时提到的某些相同问题；例如，`PersonId` 属性可见且可编辑，`BirthDate` 显示时带有时间。但这并非全是坏事；我们的自定义模板仍然被使用。

例如，`Role` 属性的编辑器是一个下拉列表。

如果我们想要实现自定义策略，*同时*又想利用数据注解属性，那么我们可以从 `DataAnnotationsModelMetadataProvider` 派生出自定义元数据提供程序。该类派生自 `AssociatedMetadataProvider`，因此我们只需重写 `CreateMetadata` 方法，如清单 16-30 所示。

![图片 180](img/index-568_1.png)

**第 16 章 ■ 模型模板**

*清单 16-30. 从 AssociatedMetadataProvider 派生自定义元数据提供程序*

```csharp
public class CustomModelMetadataProvider : DataAnnotationsModelMetadataProvider {
    protected override ModelMetadata CreateMetadata(
        IEnumerable<Attribute> attributes,
        Type containerType,
        Func<object> modelAccessor,
        Type modelType,
        string propertyName) {

        ModelMetadata metadata = base.CreateMetadata(attributes, containerType,
            modelAccessor, modelType, propertyName);

        if (propertyName != null && propertyName.EndsWith("Name")) {
            metadata.DisplayName = propertyName.Substring(0, propertyName.Length - 4);
        }

        return metadata;
    }
}
```

重要的变化在于，我们调用了 `CreateMetadata` 方法的基类实现，以获取一个考虑了数据注解属性的 `ModelMetadata` 对象。然后，我们可以应用自定义策略来覆盖由 `DataAnnotationsModelMetadataProvider` 类定义的值——这样我们既获得了属性系统的优势，又拥有了自定义策略的灵活性。图 16-17 展示了这对我们的 `Person` 编辑器的影响。

*图 16-17. 将数据注解元数据与自定义策略相结合*

**第 16 章 ■ 模型模板**

### 总结

在本章中，我们向你展示了可通过模板化视图辅助方法访问的模型模板系统。设置所需的模板、元数据和提供程序可能需要一些时间，但一旦这些就绪，创建视图将是一个更简单、更便捷的过程。

---

**第 17 章**

■ ■ ■

**模型绑定**

*模型绑定* 是利用浏览器在 HTTP 请求中发送的数据创建 .NET 对象的过程。每次我们定义带有参数的操作方法时，都在依赖模型绑定过程——参数对象由模型绑定创建。在本章中，我们将向你展示模型绑定系统的工作原理，并演示为高级用途对其进行自定义所需的技术。

### 理解模型绑定

假设我们在控制器中定义了一个操作方法，如清单 17-1 所示。

*清单 17-1. 一个简单的操作方法*

```csharp
using System;
using System.Web.Mvc;
using MvcApp.Models;

namespace MvcApp.Controllers {
    public class HomeController : Controller {
        public ViewResult Person(int id) {
            // 从存储库中获取人员记录
            Person myPerson = null; //...此处为检索逻辑...
            return View(myPerson);
        }
    }
}
```

我们的操作方法定义在 `HomeController` 类中，这意味着 Visual Studio 为我们创建的默认路由将允许我们调用该操作方法。提醒一下，以下是默认路由：

```csharp
routes.MapRoute(
    "Default", // 路由名称
    "{controller}/{action}/{id}", // 带参数的 URL
    new { controller = "Home", action = "Index", id = UrlParameter.Optional }
);
```

当我们收到对诸如 `/Home/Person/23` 这样的 URL 的请求时，MVC 框架必须将请求的详细信息进行映射，以便能够将适当的值或对象作为参数传递给我们的操作方法。

*操作调用器*（负责调用操作方法的组件）在调用操作方法之前，负责获取参数的值。默认的操作调用器 `ControllerActionInvoker`（在第 11 章中介绍）依赖于*模型绑定器*，这些绑定器由 `IModelBinder` 接口定义，如清单 17-2 所示。

*清单 17-2. IModelBinder 接口*

```csharp
namespace System.Web.Mvc {
    public interface IModelBinder {
        object BindModel(ControllerContext controllerContext,
            ModelBindingContext bindingContext);
    }
}
```

一个 MVC 应用程序中可以有多个模型绑定器，每个绑定器可以负责绑定一个或多个模型类型。当操作调用器需要调用操作方法时，它会查看该方法定义的参数，并为每个参数类型找到负责的模型绑定器。

在清单 17-1 的情况下，操作调用器会发现操作方法有一个 `int` 参数，因此它会定位负责绑定 `int` 值的绑定器，并调用其 `BindModel` 方法。如果没有绑定器处理 `int` 值，则会使用*默认模型绑定器*。

模型绑定器负责生成合适的操作方法参数值，这通常意味着转换请求数据的某些元素（例如表单或查询字符串值），但 MVC 框架对数据获取方式没有任何限制。我们将在本章后面展示一些自定义绑定器的示例，并介绍传递给 `IModelBinder.BindModel` 方法的 `ModelBindingContext` 类的一些特性（关于 `ControllerContext` 类的详细信息，请参见第 12 章，它是 `BindModel` 的另一个参数）。

### 使用默认模型绑定器

尽管一个应用程序可以有多个绑定器，但大多数应用程序仅依赖内置的绑定器类 `DefaultModelBinder`。当操作调用器找不到用于绑定该类型的自定义绑定器时，就会使用这个绑定器。

默认情况下，此模型绑定器会搜索四个位置（如表 17-1 所示），以查找与正在绑定的参数名称匹配的数据。

**第 17 章 ■ 模型绑定**



### 表 17-1. `DefaultModelBinder` 类查找参数数据的顺序

**来源** | **描述**
--- | ---
`Request.Form` | 用户在 HTML 表单元素中提供的值
`RouteData.Values` | 使用应用程序路由获取的值
`Request.QueryString` | 请求 URL 的查询字符串部分包含的数据
`Request.Files` | 作为请求一部分上传的文件（有关文件上传的详细信息，请参阅“使用模型绑定接收文件上传”部分）

这些位置按顺序进行搜索。例如，对于清单 17-1 中所示的操作方法，`DefaultModelBinder` 类会检查我们的操作方法，发现有一个名为 `id` 的参数。然后它会按如下方式查找值：

1. `Request.Form["id"]`
2. `RouteData.Values["id"]`
3. `Request.QueryString["id"]`
4. `Request.Files["id"]`

> **提示** 当接收到 JSON 数据时，还有另一个数据源会被使用。我们将在第 19 章中详细解释 JSON 并演示其工作原理。

一旦找到值，搜索就会停止。在我们的示例中，会搜索表单数据和路由数据值，但由于在第二个位置会找到名为 `id` 的路由段，因此根本不会搜索查询字符串和上传的文件。

> **注意** 你可以看到操作方法参数的名称有多么重要——参数名称和请求数据项的名称必须匹配，`DefaultModelBinder` 类才能找到并使用该数据。

## 第 17 章：模型绑定

### 绑定到简单类型

处理简单参数类型时，`DefaultModelBinder` 会尝试使用 `System.ComponentModel.TypeDescriptor` 类将从请求数据中获取的字符串值转换为参数类型。

如果该值无法转换——例如，如果我们为需要 `int` 值的参数提供了 `apple` 值——那么 `DefaultModelBinder` 将无法绑定到模型。

如果我们想避免这个问题，可以修改参数。我们可以使用可空类型，如下所示：

```csharp
public ViewResult RegisterPerson(int? id) {
```

如果采用这种方法，当在请求中找不到匹配且可转换的数据时，`id` 参数的值将为 `null`。或者，我们可以通过提供默认值来使参数成为可选参数，以便在没有可用数据时使用，如下所示：

```csharp
public ViewResult RegisterPerson(int id = 23) {
```

### 区分区域性的解析

`DefaultModelBinder` 类使用不同的区域性设置来执行来自请求数据不同区域的类型转换。从 URL（路由和查询字符串数据）获取的值使用不区分区域性的解析进行转换，但从表单数据获取的值则会考虑区域性进行转换。

这导致的最常见问题与 `DateTime` 值有关。不区分区域性的日期预期采用通用格式 `yyyy-mm-dd`。表单日期值预期采用服务器指定的格式。这意味着设置为英国区域性的服务器会期望日期采用 `dd-mm-yyyy` 格式，而设置为美国区域性的服务器则会期望 `mm-dd-yyyy` 格式，不过在这两种情况下，`yyyy-mm-dd` 格式也是可以接受的。

如果日期值格式不正确，则无法转换。这意味着我们必须确保 URL 中包含的所有日期都使用通用格式表示。在处理用户提供的日期值时，我们也必须小心。默认绑定器假定用户将使用服务器区域性的格式来表示日期，这在拥有国际用户的 MVC 应用程序中并不总是会发生。

### 绑定到复杂类型

当操作方法参数是复杂类型（换句话说，任何无法使用 `TypeConverter` 类转换的类型）时，`DefaultModelBinder` 类会使用反射来获取公共属性集，然后依次绑定到每个属性。清单 17-3 显示了我们在上一章中使用的 `Person` 类。我们将再次使用它来演示复杂类型的模型绑定。

*清单 17-3. 一个复杂模型类*

```csharp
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

默认模型绑定器会检查类属性，看它们是否为简单类型。如果是，则绑定器会在请求中查找与属性同名的数据项。也就是说，`FirstName` 属性会导致绑定器查找名为 `FirstName` 的数据项。

如果该属性是另一个复杂类型，则会对新类型重复此过程；获取公共属性集，然后绑定器尝试为所有这些属性查找值。不同之处在于属性名称是嵌套的。例如，`Person` 类的 `HomeAddress` 属性是 `Address` 类型，如清单 17-4 所示。

*清单 17-4. 一个嵌套模型类*

```csharp
public class Address {
    public string Line1 { get; set; }
    public string Line2 { get; set; }
    public string City { get; set; }
    public string PostalCode { get; set; }
    public string Country { get; set; }
}
```

当查找 `Line1` 属性的值时，模型绑定器会查找 `HomeAddress.Line1` 的值——换句话说，就是模型对象中的属性名称与属性类型中的属性名称的组合。

### 创建易于绑定的 HTML

创建遵循此命名格式的 HTML 的最简单方法是使用模板化视图助手，我们在第 16 章中对此进行了描述。当我们在具有 `Person` 视图模型的视图中调用 `@Html.EditorFor(m => m.FirstName)` 时，会得到以下 HTML：

```html
<input class="text-box single-line" id="FirstName" name="FirstName"
    type="text" value="Joe" />
```

当我们调用 `@Html.EditorFor(m => m.HomeAddress.Line1)` 时，会得到以下内容：

```html
<input class="text-box single-line" id="HomeAddress_Line1" name="HomeAddress.Line1"
    type="text" value="123 North Street" />
```

你可以看到 HTML 的 `name` 属性会自动设置为模型绑定器要查找的值。我们可以手动创建 HTML，但我们更喜欢在这种工作中使用模板化助手的便利性。

### 指定自定义前缀

我们可以为默认模型绑定器在搜索数据项时指定一个自定义前缀。如果我们在发送给客户端的 HTML 中包含了额外的模型对象，这会很有用。

例如，考虑清单 17-5 中所示的视图。

*清单 17-5. 向响应中添加额外的视图模型对象数据*

```csharp
@using MvcApp.Models;
@model MvcApp.Models.Person

@{
    Person myPerson = new Person() {
        FirstName = "Jane", LastName = "Doe"
    };
}

@using (Html.BeginForm()) {
    @Html.EditorFor(m => myPerson)
    @Html.EditorForModel()
    <input type="submit" value="Submit" />
}
```

我们在此视图中使用了 `EditorFor` 助手来为我们在视图中创建并填充的 `Person` 对象生成 HTML，尽管这也可以很容易地通过 `ViewBag` 传递给视图。lambda 表达式的输入是模型对象（由 `m` 表示），但我们忽略它，并返回我们的第二个 `Person` 对象作为要渲染的目标。我们还调用了 `EditorForModel` 助手，以便发送给用户的 HTML 包含来自两个 `Person` 对象的数据。



