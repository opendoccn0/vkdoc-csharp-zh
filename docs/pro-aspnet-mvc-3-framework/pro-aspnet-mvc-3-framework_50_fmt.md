# 模型绑定

## 使用自定义数据前缀

当我们像这样渲染对象时，模板化视图助手会对 HTML 元素的 `name` 属性应用前缀。这是为了将数据与主视图模型的数据分开。前缀取自变量名 `myPerson`。例如，以下是视图为 `FirstName` 属性渲染的 HTML：

```
<input class="text-box single-line" id="myPerson_FirstName" name="myPerson.FirstName"
type="text" value="Jane" />
```

此元素的 `name` 属性值是通过将属性名与变量名 `myPerson.FirstName` 前缀拼接而成的。模型绑定器期望这种处理方式，并在查找数据时将操作方法参数名作为可能的前缀。如果我们的表单提交到的操作方法具有以下签名：

```
public ActionResult Index(Person firstPerson, Person myPerson) {
```

第一个参数对象将使用无前缀的数据进行绑定，第二个参数将通过查找以参数名开头的数据进行绑定——即 `myPerson.FirstName`、`myPerson.LastName` 等。

如果我们不希望参数名以这种方式与视图内容绑定，那么可以使用 `Bind` 属性指定自定义前缀，如清单 17-6 所示。

`清单 17-6. 使用 Bind 属性指定自定义数据前缀`

```
public ActionResult Register(Person firstPerson,
[Bind(Prefix="myPerson")] Person secondPerson)
```

我们将 `Prefix` 属性的值设置为 `myPerson`。这意味着默认模型绑定器将使用 `myPerson` 作为数据项的前缀，即使参数名是 `secondPerson`。

## 选择性绑定属性

假设 `Person` 类的 `IsApproved` 属性特别敏感。我们可以使用第 16 章中的技术防止该属性在模型 HTML 中被渲染，但恶意用户可以在提交表单时简单地在 URL 后追加 `?IsAdmin=true`。如果这样做，模型绑定器会愉快地发现并在绑定过程中使用该数据值。

幸运的是，我们可以使用 `Bind` 属性来包含或排除模型属性，使其不参与绑定过程。要指定只应包含某些属性，我们设置 `Include` 属性属性的值，如清单 17-7 所示。

`清单 17-7. 使用 Bind 属性在绑定过程中包含模型属性`

```
public ActionResult Register([Bind(Include="FirstName, LastName")] Person person) {
```

该清单指定在绑定过程中只应包含 `FirstName` 和 `LastName` 属性；其他 `Person` 属性的值将被忽略。或者，我们可以指定排除某些属性，如清单 17-8 所示。

`清单 17-8. 使用 Bind 属性从绑定过程中排除模型属性`

```
public ActionResult Register([Bind(Exclude="IsApproved, Role")] Person person) {
```

此清单告诉模型绑定器在绑定过程中包含所有 `Person` 属性，但 `IsApproved` 和 `Role` 除外。

当我们像这样使用 `Bind` 属性时，它仅适用于单个操作方法。如果我们希望将策略应用于所有控制器中的所有操作方法，那么可以在模型类本身上使用 `Bind` 属性，如清单 17-9 所示。

`清单 17-9. 在模型类上使用 Bind 属性`

```
[Bind(Exclude="IsApproved")]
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

该属性的效果与应用于操作方法参数时相同，但每当绑定 `Person` 对象时，模型绑定器都会应用它。

> **提示** 如果 `Bind` 属性同时应用于模型类和操作方法参数，则只有在属性的两次应用都不排除该属性时，该属性才会被包含在过程中。这意味着应用于模型类的策略无法通过向操作方法参数应用限制较少的策略来覆盖。

## 绑定到数组和集合

默认模型绑定器的一个优雅特性是它如何处理具有相同名称的多个数据项。例如，考虑清单 17-10 中所示的视图。

`清单 17-10. 渲染具有相同名称的 HTML 元素的视图`

```
@{
ViewBag.Title = "Movies";
}
Enter your three favorite movies:
@using (Html.BeginForm()) {
@Html.TextBox("movies")
@Html.TextBox("movies")
@Html.TextBox("movies")
<input type=submit />
}
```

我们使用 `Html.TextBox` 助手创建了三个输入元素；这些元素都将以 `movies` 作为 `name` 属性的值创建，如下所示：

```
<input id="movies" name="movies" type="text" value="" />
<input id="movies" name="movies" type="text" value="" />
<input id="movies" name="movies" type="text" value="" />
```

我们可以使用如清单 17-11 所示的操作方法来接收用户输入的值。

`清单 17-11. 在操作方法中接收多个数据项`

```
[HttpPost]
public ViewResult Movies(List<string> movies) {
...
```

模型绑定器将找到用户提供的所有值，并将它们以 `List<string>` 的形式传递给 `Movies` 操作方法。绑定器足够智能，可以支持不同的参数类型；我们可以选择将数据作为 `string[]` 甚至 `IList<string>` 接收。

## 绑定到自定义类型的集合

多值绑定技巧非常棒，但如果希望它适用于自定义类型，那么我们必须以特定格式生成 HTML。清单 17-12 展示了如何使用 `Person` 对象数组来实现这一点。

`清单 17-12. 为自定义对象集合生成 HTML`

```
@model List<MvcApp.Models.Person>
@for (int i = 0; i < Model.Count; i++) {
<h4>Person Number: @i</h4>
@:First Name: @Html.EditorFor(m => m[i].FirstName)
@:Last Name: @Html.EditorFor(m => m[i].LastName)
}
```

模板化助手生成的 HTML 会将每个属性的名称前缀上对象在集合中的索引，如下所示：

```
...
<h4>Person Number: 0</h4>First Name: <input class="text-box single-line"
name="[0].FirstName" type="text"
value="Joe" />Last Name: <input class="text-box single-line" name="[0].LastName"
type="text"
value="Smith" />
<h4>Person Number: 1</h4>First Name: <input class="text-box single-line"
name="[1].FirstName" type="text"
value="Jane" />Last Name: <input class="text-box single-line" name="[1].LastName"
type="text"
value="Doe" />
...
```

要绑定到此数据，我们只需定义一个接受视图模型类型集合参数的操作方法，如清单 17-13 所示。

`清单 17-13. 绑定到索引集合`

```
[HttpPost]
public ViewResult Register(List<Person> people) {
...
```

因为我们绑定到一个集合，默认模型绑定器将搜索以索引为前缀的 `Person` 类属性的值。当然，我们不必使用模板化助手来生成 HTML；我们可以在视图中显式地执行此操作，如清单 17-14 所示。

## 清单 17-14. 创建将绑定到集合的 HTML 元素

```
<h4>First Person</h4>
First Name: @Html.TextBox("[0].FirstName")
Last Name: @Html.TextBox("[0].LastName")
<h4>Second Person</h4>
First Name: @Html.TextBox("[1].FirstName")
Last Name: @Html.TextBox("[1].LastName")
```

只要我们确保正确生成索引值，模型绑定器就能找到并绑定到我们定义的所有数据元素。

### 绑定到具有非连续索引的集合