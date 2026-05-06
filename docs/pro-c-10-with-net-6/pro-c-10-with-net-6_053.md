# 新配置系统

新配置系统从 `ConfigurationBuilder` 开始。配置构建器将开始查找所添加文件的路径，通过 `SetBasePath()` 方法设置。然后通过 `AddJsonFile()` 方法添加配置文件，该方法接受三个参数。第一个参数是文件的路径和名称。由于该文件与基路径位于同一位置，因此字符串中不包含任何路径信息，只有文件名。第二个参数设置文件是可选的（`true`）还是必需的（`false`），最后一个参数决定配置是否应使用文件监视器来监视文件中的任何更改（`true`），还是在运行时忽略任何更改（`false`）。最后一步是使用 `Build()` 方法将配置构建成 `IConfiguration` 的实例。此实例提供对所有已配置值的访问。

> **注意：** 文件监视器在[第 20 章](https://doi.org/10.1007/978-1-4842-7869-7_20)中介绍。

一旦拥有 `IConfiguration` 的实例，就可以像在 .NET 4.8 中调用 `ConfigurationManager` 一样，从配置文件中获取值。将以下代码添加到 `Main()` 方法的底部，运行应用时，你将看到值被写入控制台：

```
Console.WriteLine($"我的汽车名称是 {config["CarName"]}");
```

如果请求的名称在配置中不存在，结果将为 `null`。以下代码仍然可以正常运行而不会抛出异常；只是第一行不显示名称，第二行显示 `True`：

```
Console.WriteLine($"我的汽车名称是 {config["CarName2"]}");
Console.WriteLine($"CarName2 是否为 null？{config["CarName2"] == null}");
```

还有一个 `GetValue()` 方法（及其泛型版本 `GetValue<T>()`），可以从配置中检索原始类型值。以下示例展示了这两种获取 `CarName` 的方法：

```
Console.WriteLine($"我的汽车名称是 {config.GetValue(typeof(string),"CarName")}");
Console.WriteLine($"我的汽车名称是 {config.GetValue<string>("CarName")}");
```

如果请求的名称不存在，这些方法会返回默认值（例如，引用类型返回 `null`，数值类型返回 `0`）。以下代码为 `CarName2` 属性返回 `0`：

```
Console.WriteLine($"我的汽车名称是 {config.GetValue<int>("CarName2")}");
```

如果找到的名称对应的值无法隐式转换为请求的数据类型，这些方法将抛出异常。例如，尝试将 `CarName` 属性转换为 `int` 会抛出 `InvalidOperationException`，如下代码所示：

```
try
{
    Console.WriteLine($"我的汽车名称是 {config.GetValue<int>("CarName")}");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"发生异常：{ex.Message}");
}
```

> **注意：** `GetValue()` 方法设计用于处理原始类型。对于复杂类型，请使用 `Bind()` 或 `Get()`/`Get<T>()` 方法，这些方法在“处理对象”部分中介绍。

## 多个配置文件

可以向配置系统中添加多个配置文件。当使用多个文件时，配置属性是累加的，除非任何名称-值对的名称发生冲突。当存在名称冲突时，最后添加的配置生效。要查看实际效果，请添加另一个名为 `appsettings.development.json` 的文件，并将项目设置为始终将其复制到输出目录。

```
<ItemGroup>
    <None Update="appsettings.development.json">
        <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </None>
</ItemGroup>
```

将 JSON 更新为以下内容：

```json
{
    "CarName": "Logan"
}
```

现在将创建 `IConfiguration` 接口实例的代码更新为以下内容（粗体部分为更新内容）：

```
IConfiguration config = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", true, true)
    .AddJsonFile("appsettings.development.json", true, true)
    .Build();
```

运行此程序时，你将看到汽车名称确实是 `Logan`，而不是 `Suzy`。



