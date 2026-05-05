# 第 12 章 ■ 应用程序配置与动态加载

`ConfigurationInfo` 用于存储配置文件中的信息。配置信息通过 `Dictionary` 进行交叉引用，其中键为 `EasyName` 数据成员。

为了解析配置信息并创建 `ConfigurationInfo` 的各个实例，我们使用以下代码（`ConfigurationLoader` 的一部分）：

```csharp
public void Load() {
    string value = ConfigurationManager.AppSettings["assemblies"];
    string[] values = value.Split(',');

    for (int c1 = 0; c1 < values.Length; c1 += 3) {
        _availableTypes.Add(
            values[c1],
            new ConfigurationInfo {
                EasyName = values[c1],
                TypeName = values[c1 + 1],
                AssemblyName = values[c1 + 2]
            });
    }
}
```

我们通过 `AppSettings` 读取配置，然后将其拆分为字符串元素值的数组。每次处理三个数组元素来遍历该数组。每次迭代都会创建一个 `ConfigurationInfo` 实例。处理完缓冲区后，就可以使用以下 `ConfigurationLoader` 方法动态实例化一个类型：

```csharp
using System.Reflection;
...
public RequestedType Instantiate<RequestedType>(string identifier) {
    if (_availableTypes.ContainsKey(identifier)) {
        ConfigurationInfo info = _availableTypes[identifier];
        AssemblyName assemblyName =
            AssemblyName.GetAssemblyName(info.AssemblyName);
        Assembly assembly = Assembly.Load(assemblyName);
        object obj = assembly.CreateInstance(info.TypeName);
        return (RequestedType)obj;
    }
    else {
        throw new ArgumentException("identifier (" +
            identifier + ") is not a listed type");
    }
}
```

如果你查看 `Instantiate()` 方法的声明，会发现它是一个 .NET 泛型方法（在第 11 章中讨论过）。其思路是实例化一个类型并自动转换为请求类型。这样做可以避免我们使用 `object` 类型来定义 `Instantiate()`。`identifier` 参数是一个字符串，用于搜索 `Dictionary` 数据成员 `_availableTypes`。如果 `identifier` 存在于 `_availableTypes` 中，则检索 `ConfigurationInfo`

**335**

实例并用于实例化该类型。如果 `identifier` 不存在，则抛出异常。

前面示例中的加粗代码很特殊，因为它与你迄今为止在本书中遇到的任何内容都不同。.NET 内置了动态执行代码的能力，正如这三行非常强大的代码所示。第一行加粗代码使反射功能可用，第二行用于加载程序集。因此，例如，如果参数 `identifier` 等于 `Impl1`，第一行加粗代码将引用并动态加载程序集 `Implementations1.dll`。但这里有一个问题：只有当 `Implementations1.dll` 存在于本地目录或 GAC 中时，才能动态加载该程序集。作为替代方案，我们可以在程序集定义中指定完整路径。这种策略的缺点是，我们的程序集必须始终位于不同机器的同一位置，这并不实用。

当第二行加粗代码为变量 `assembly` 赋值时，它指向一个已加载的 .NET 程序集的引用。程序集将被解析，然后就可以实例化一个类型。

第三行加粗代码调用 `CreateInstance()` 方法，参数是你想要实例化的类型名称（包括命名空间）。因此，例如，如果 `Implementations1.dll` 已加载，你可以实例化类型 `Implementations1.Implementation`。即使 `Implementations1.Implementation` 是一个私有类，实例化也能成功，因为我们使用的是动态编程原理。

然而，实例化类型的能力并不一定意味着我们能够使用该类型。



