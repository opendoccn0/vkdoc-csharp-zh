# 显式模型绑定

显式模型绑定通过调用 `TryUpdateModelAsync()` 来执行，传入一个正在绑定的类型的实例以及要绑定的属性列表。然后，该方法使用反射来查找属性名称与请求中名称-值对名称之间的匹配。如果模型绑定失败，该方法返回 `false`，并以与隐式模型绑定相同的方式设置 `ModelState` 错误。

## 使用场景

使用显式模型绑定时，被绑定的类型不是操作方法（MVC/API）或处理程序方法（Razor Pages）的参数。例如，你可以像下面这样编写之前的 `Create()` 方法并使用显式模型绑定：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create()
{
    var newCar = new Car();
    if (await TryUpdateModelAsync(newCar, "", c => c.Color, c => c.PetName, c => c.MakeId))
    {
        //执行一些重要操作
    }
}
```

显式模型绑定也适用于 Razor 页面处理程序方法：

```csharp
public async Task<IActionResult> OnPostAsync()
{
    var newCar = new Car();
    if (await TryUpdateModelAsync(newCar, "", c => c.Color, c => c.PetName, c => c.MakeId))
    {
        //执行一些重要操作
    }
}
```

> **注意**：第二个参数（在这些示例中设置为空字符串）将在稍后的“处理属性名称前缀”部分中介绍。

## 工作原理

使用隐式模型绑定时，系统会为你创建一个实例。然而，使用显式模型绑定时，你必须先创建实例，然后调用 `TryUpdateModelAsync()`，该方法会尝试根据请求中发送的名称-值对来更新该实例的值。与隐式模型绑定一样，绑定引擎会忽略请求中名称-值对里没有匹配名称的任何属性。

## 预设属性值

由于使用显式模型绑定时你必须先创建实例，因此你可以在调用 `TryUpdateModelAsync()` 之前设置实例的属性，如下所示：

```csharp
var newCar = new Car
{
    Color = "Purple",
    MakeId = 1,
    PetName = "Prince"
};

if (await TryUpdateModelAsync(newCar, "", c => c.Color, c => c.PetName, c => c.MakeId))
{
    //执行一些重要操作
}
```

在前面的示例中，如果属性在请求的名称-值对中没有匹配的名称，则使用初始对象初始化设置的任何值都将保留其值。