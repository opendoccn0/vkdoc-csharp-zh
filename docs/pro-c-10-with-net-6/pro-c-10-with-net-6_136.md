# 显式模型验证

显式模型验证通过调用 `TryValidateModel()` 执行，并传入一个待验证类型的实例。此调用的结果是一个包含所有无效属性的已填充 `ModelState` 实例。有效属性不会像绑定/验证组合那样被写入 `ModelState` 对象。

以下列代码为例。此方法使用显式绑定，省略了 `Color` 属性。由于颜色属性是必需的，`ModelState` 报告为无效。更新 `Color` 后，调用显式验证，`ModelState` 仍然无效：

```
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> CreateCar()
{
    var newCar = new Car();
    if (await TryUpdateModelAsync(newCar, "", c => c.PetName, c => c.MakeId))
    {
        //car is bound and valid - save it
    }
    var isValid = ModelState.IsValid; //false
    newCar.Color = "Purple";
    TryValidateModel(newCar);
    isValid = ModelState.IsValid; //still false
    //rest of the method
}
```

为了使已通过验证的对象能够被重新验证，必须清除 `ModelState`，如下面对方法的更新所示：

```
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> CreateCar()
{
    var newCar = new Car();
    if (await TryUpdateModelAsync(newCar, "", c => c.PetName, c => c.MakeId))
    {
        //car is bound and valid - save it
    }
    var isValid = ModelState.IsValid; //false
    newCar.Color = "Purple";
    TryValidateModel(newCar);
    isValid = ModelState.IsValid; //still false
    ModelState.Clear();
    TryValidateModel(newCar);
    isValid = ModelState.IsValid; //true
    //rest of the method
}
```

请注意，调用 `Clear()` 会清除所有 `ModelState` 数据，包括绑定信息。

