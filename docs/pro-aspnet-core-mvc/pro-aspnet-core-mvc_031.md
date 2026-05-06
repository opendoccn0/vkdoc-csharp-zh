# 配置默认验证错误消息

我在第 26 章中描述的模型绑定过程在尝试提供调用操作方法所需的数据值时，会执行其自身的验证。要了解其工作原理，请启动应用程序，清除 `Appointment Date` 字段的内容，然后提交表单。你将看到显示的验证错误消息之一已更改，并且与传递给操作方法中 `AddModelError` 方法的任何字符串都不匹配。

```
The value '' is invalid
```

当模型绑定过程找不到属性的值，或者找到值但无法解析时，它会将此消息添加到 `ModelStateDictionary` 中。在这种情况下，出现错误是因为表单数据中发送的空字符串无法解析为 `Appointment` 类的 `Date` 属性的 `DateTime` 对象。

模型绑定器有一组预定义的消息用于验证错误。可以通过将函数分配给 `IModelBindingMessageProvider` 接口定义的属性来将这些消息替换为自定义消息，如表 27-6 所述。

**表 27-6.** `IModelBindingMessageProvider` 属性

| 名称 | 描述 |
| --- | --- |
| `ValueMustNotBeNullAccessor` | 分配给此属性的函数用于在模型属性的值为 `null` 且该属性不可为 null 时生成验证错误消息。 |
| `MissingBindRequiredValueAccessor` | 分配给此属性的函数用于在请求不包含必需属性的值时生成验证错误消息。 |
| `MissingKeyOrValueAccessor` | 分配给此属性的函数用于在字典模型对象所需的数据包含 null 键或值时生成验证错误消息。 |
| `AttemptedValueIsInvalidAccessor` | 分配给此属性的函数用于在模型绑定系统无法将数据值转换为所需的 C# 类型时生成验证错误消息。 |
| `UnknownValueIsInvalidAccessor` | 分配给此属性的函数用于在模型绑定系统无法将数据值转换为所需的 C# 类型时生成验证错误消息。 |
| `ValueMustBeANumberAccessor` | 分配给此属性的函数用于在数据值无法解析为 C# 数值类型时生成验证错误消息。 |
| `ValueIsInvalidAccessor` | 分配给此属性的函数用于生成作为最后手段使用的备用验证错误消息。 |

分配给表 27-6 中描述的属性的函数都会接收一个包含来自请求的数据值的字符串，并返回一个包含错误消息的字符串。

自定义函数可以在 `Startup` 类中作为选项进行配置，如清单 27-13 所示，其中我替换了默认的 `ValueMustNotBeNullAccessor` 函数。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
namespace ModelValidation {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc().AddMvcOptions(opts => {
opts.ModelBindingMessageProvider.ValueMustNotBeNullAccessor =
value => "Please enter a value";
});
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
Listing 27-13.
Replacing a Model Binding Message Function in the Startup.cs File
```

`MvcOptions.ModelBindingMessageProvider` 返回一个实现 `IModelBindingMessageProvider` 接口的 `ModelBindingMessageProvider` 对象，可用于替换默认的消息生成函数。该清单定义了一个返回消息 `Please enter a value` 的函数；如果你启动应用程序并在清除 `Appointment Date` 字段后提交表单，你可以输入一个值，如图 27-4 所示。

![A338050_6_En_27_Fig4_HTML.jpg](img/A338050_6_En_27_Fig4_HTML.jpg)

**图 27-4.** 更改模型绑定错误消息

