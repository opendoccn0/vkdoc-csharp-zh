# 7. 反射生成的代码

生成的代码始终是在编译时未知的代码。生成代码的全部意义在于使部署后更容易更改业务规则。这就是反射的用武之地。反射允许你在运行时访问有关代码的元数据。借助它，你可以加载程序集、发现程序集中的类型、创建这些类型的实例，并系统地执行在这些类型中发现的任何方法。这正是评估新业务逻辑所需要的。

反射可能看起来像魔法，但实际上它只是仔细应用一些有用的编程技巧来构建有用的处理逻辑。

## 加载程序集

在使用反射执行任何操作之前，需要先加载要反射的程序集。这看似是一项简单的任务，但其中有一些细微之处需要考虑。程序集对象公开了用于加载程序集的静态方法。当你有多个选项时，并不总能清楚哪个是最佳选择：

- 使用 `AssemblyName` 加载

- 使用 `Byte[]` 加载

- 使用字符串加载

- 使用 `LoadFile`

- 使用 `LoadFrom`

> **注意**
>
> 这些方法中的每一个都提供了用于指定证据的重载，但这些重载自 .NET Framework 版本 4 起已过时，应避免使用。

`AssemblyName` 重载允许你指定与程序集关联的简单名称、版本、区域性和加密密钥。这使你可以非常明确地指定所需的程序集，而无需提供程序集的实际路径。这在许多情况下可能很有用，但出于这些目的，你可以完全控制路径，因此这不是问题。

使用 `Byte[]` 选项进行加载类似于你在第 6 章末尾看到的内容，即从编译器发出的内存流中加载程序集。在这种情况下，你将直接从文件读取程序集到 `Byte[]` 中，并将该 `Byte[]` 传递给 `Load` 方法。这样做的好处是不会锁定磁盘上包含该程序集的文件。

> **注意**
>
> 此方法仅在加载程序集并在类型中执行方法的项目引用了第 7 章中提到的 `CommonProject` 时才有效。

`LoadFile` 和 `LoadFrom` 非常相似，但存在细微差别，可能导致混淆。出于这些目的，你可能永远不会注意到这些差异，但它们仍然很重要。最根本的区别在于依赖项的解析方式。`LoadFile` 只会加载指定的程序集。如果存在任何依赖项，它们将不会被内部的依赖项解析逻辑处理。`LoadFrom` 使用内部的依赖项解析逻辑，并将自动尝试为你加载所有依赖的程序集。此外，`LoadFrom` 可能不会加载预期的版本。如果已加载了具有相同标识的不同版本，则必须使用先前加载的版本。

> **注意**
>
> 加载程序集涉及许多细微差别。你可能会遇到上下文、解析依赖项、加载多个版本等问题。基于有限的范围，你可以绕过许多这些细微差别，因为你使用的是已加载的程序集，并且你可以严格控制生成的程序集中的依赖项。

本章的其余代码基于从 `Byte[]` 加载程序集。如果你正在使用依赖注入框架，或者已经有首选的加载程序集的方法，那么其余涉及反射的示例无论你如何加载程序集都适用。

通过 `Byte[]` 加载具有以下优点：

- 原始文件不会被锁定，并且可以在不影响正在运行的应用程序的情况下被覆盖。

- 加载过程不会像其他各种方法那样产生探测程序集的开销。

- 我们有可能同时加载多个版本。如果你有实现不同日期特定业务逻辑的不同程序集，这会很有用。

- 我们不必担心程序集探测会将我们重定向到不同的版本。我们从读取 `Byte[]` 的位置获得精确的位。

清单 7-1 展示了一个非常简单的通过 `Byte[]` 加载的实现。为简单起见，省略了关键的错误处理。

```csharp
public Assembly LoadByteArray()
{
    var source = File.ReadAllBytes(PathToAssembly);
    var assembly = Assembly.Load(source);
    return assembly;
}
```

*清单 7-1. 从 `Byte[]` 加载程序集*

## 监控更改

因为在此示例中你从 `Byte[]` 加载了程序集，所以底层文件没有被锁定。该文件可以随时替换为更新后的逻辑。这意味着你需要能够检测到文件已更改，并根据需要刷新已加载的程序集。

> **提示**
>
> 由于加载程序集是一项开销较大的操作，因此你不希望在每次引用它时都重新加载。为了提高性能并仍然对更改做出响应，你可以在引用程序集时检查文件，并且仅当文件已更改时才重新加载它。

清单 7-2 展示了一个更新的 `LoadByteArray` 方法，该方法使用缓存，仅当底层文件自上次加载程序集以来发生更改时才返回新的程序集。

```csharp
public Assembly LoadByteArray()
{
    var file = new FileInfo(PathToAssembly);
    if (localAssembly == null)
    {
        InternalLoadAssembly(file);
    }
    if (file.LastWriteTimeUtc > lastModificationDate)
    {
        InternalLoadAssembly(file);
    }
    return localAssembly;
}

private void InternalLoadAssembly(FileInfo file)
{
    var source = File.ReadAllBytes(file.FullName);
    localAssembly = Assembly.Load(source);
    lastModificationDate = file.LastWriteTimeUtc;
}
```

*清单 7-2. 使用缓存加载程序集*

有了这种缓存机制，我们每次请求程序集时都能获得最新的副本，而无需承担每次都重新加载的开销。

## 发现类型

通常，每种类型都会包含针对单一规则类型的方法。例如，你可能有一个用于通用核保规则的类型，其中包含针对最高贷款价值比规则和最高贷款金额规则的独立类型；或者你可能为提供的每个贷款项目设置独立的类型。在保险保单管理系统中，你可以为承保范围的资格规则设置一个类型。在内容管理系统中，你可以为各种问候语设置一个类型，或者为电商网站确定运费和促销活动的规则设置一个类型。任意数量的业务规则都可以嵌入到生成的程序集中。

一旦你有了一个程序集，就可以使用两种方法来获取该程序集中的类型——`GetType` 和 `GetTypes`。如果你知道自己只对单个类型感兴趣，那么应该使用 `GetType()` 方法。如果你对多个类型感兴趣，则调用 `GetTypes()` 方法，并在返回的类型列表中搜索你需要的那些类型。

**提示**

如果你只需要一个类型，请使用 `GetType()` 显式获取它。如果你需要多个类型，请调用 `GetTypes()`，然后根据返回的类型数组搜索你需要的那些类型。

**警告**

调用 `GetTypes()` 并非没有风险。如果任何类型无法加载，整个调用将失败并抛出 `ReflectionTypeLoadException` 异常，你将无法获取任何数据。

清单 7-3 展示了如何通过名称显式搜索来查找 `UnderwritingRules`。这里，我们指定如果未找到类型则不抛出异常。相反，该方法将返回一个空值，你可以更明确地处理它。我们还指定在搜索时不忽略大小写。进行不区分大小写的搜索会降低搜索速度，并且没有必要，因为我们都应该知道 C# 是区分大小写的。

```csharp
private static Type GetUnderwritingRules (Assembly assembly)
{
    var throwOnError = false;
    var ignoreCase = false;
    var type = assembly.GetType("UnderwritingRules", throwOnError, ignoreCase);
    return type;
}
```

*清单 7-3. 查找 `UnderwritingRules` 类*

如果你需要多个类型，可以通过一次调用 `GetTypes()` 来检索所有类型，然后过滤结果，如清单 7-4 所示。

```csharp
private static IEnumerable<Type> GetFullUnderwritingRules(Assembly assembly)
{
    var targetTypes = new[] { "UnderwritingRules", "MaxLTV", "MaxLoanAmount", "Fixed", "ARM" };
    var types = assembly.GetTypes().Where(t => targetTypes.Contains(t.FullName));
    return types;
}
```

*清单 7-4. 根据名称获取多个类型*

一旦我们有了一个 `Type` 对象，名称并不是唯一可以用于过滤的值。你可以修改代码生成器，添加一个自定义属性，然后使用该属性进行过滤。假设所有生成的规则都位于类声明中添加了 `UnderwritingRuleAttribute` 的类中。无论涉及多少类型，你都可以使用清单 7-5 中所示的代码获取所有类型。

### 清单 7-5. 根据属性获取类型

```csharp
private static IEnumerable GetFullUnderwritingRulesByAttribute(Assembly assembly)
{
    var types = assembly.GetTypes().Where
    (t => t.GetCustomAttribute() != null);
    return types;
}
```

你也可以通过基类来识别核保规则。假设所有生成的规则都位于派生自 `BaseUnderwritingRule` 的类中。你可以使用清单 7-6 中所示的代码获取所有类型。

### 清单 7-6. 根据基类获取类型

```csharp
private static IEnumerable GetFullUnderwritingRulesByBaseClass (Assembly assembly)
{
    var types = assembly.GetTypes().Where
    (t => t.IsSubclassOf(typeof(BaseUnderwritingClass)));
    return types;
}
```

## 发现方法

无论你如何找到定义业务规则的类型，你都可以遍历这些类型来找到实现业务规则的方法。通常，这将是类中定义的每个方法，但你可以设置一些安全检查，以确保不会运行非预期的代码。例如，假设你想确保只获取在此继承级别定义的方法，而不是从基类继承的方法，如清单 7-7 所示。

### 清单 7-7. 查找此继承级别的公共方法

```csharp
private IEnumerable GetBusinessRules (Type rule)
{
    var rules = rule.GetMethods(BindingFlags.DeclaredOnly
    | BindingFlags.Instance
    | BindingFlags.Public);
    return rules;
}
```

这段代码将过滤掉像 `ToString`、`GetHashCode` 等从 `System.Object` 自动继承的方法，但可能仍然包含一些并非实际业务规则的方法。作为进一步的限制，你可以过滤到只包含那些符合预期签名的方法。在第六章 6 生成的 `UnderwritingRules` 示例中，你感兴趣的是那些返回布尔值并接受 `ILoanCodes` 参数的方法。清单 7-8 展示了如何实现这样的过滤器。

### 清单 7-8. 根据返回类型和参数过滤方法

```csharp
private IEnumerable GetFilteredBusinessRules(Type rule)
{
    var rules = rule.GetMethods(BindingFlags.DeclaredOnly
    | BindingFlags.Instance
    | BindingFlags.Public).Where(m=>m.ReturnType == typeof(bool)
    && m.GetParameters().Count() == 1
    && m.GetParameters().All(p=>p.ParameterType == typeof (ILoanCodes)));
    return rules;
}
```

## 调用方法

一旦确定了实现业务规则的方法，就可以开始调用它们了。调用这些方法需要两样东西。最重要的是，你需要一个实现了 `ILoanCodes` 接口的对象实例，其中填充了贷款的详细信息。其次，你需要一个定义了规则的类型实例。

> **提示**
> 你需要包含方法的类型实例，仅仅是因为你没有将这些方法定义为 `static`。如果你将这些方法定义为 `static`，则可以跳过这一要求。

`ILoanCodes` 对象通常来自用户界面或其他来源，但由于它是一个只暴露少量读写属性的简单对象，因此也很容易模拟。出于这些目的，我们将使用一些硬编码值来模拟这个对象，就像在单元测试中做的那样。清单 7-9 展示了一个表示 `ILoanCodes` 的简单对象。

在评估规则时，我们并不真正关心数据来自哪里。初始化 `ILoanCodes` 对象的过程如清单 7-10 所示。

### 清单 7-9. 实现 `ILoanCodes` 接口

```csharp
public class StaticLoanCodes : ILoanCodes
{
    public int Code1 { get; set; }
    public int Code2 { get; set; }
    public int Code3 { get; set; }
    public int Code4 { get; set; }
    public int Code5 { get; set; }
    public int Code6 { get; set; }
    public int Code7 { get; set; }
    public decimal Code8 { get; set; }
    public decimal Code9 { get; set; }
    public decimal Code10 { get; set; }
}
```

### 清单 7-10. 初始化 `StaticLoanCodes`

```csharp
private ILoanCodes InitializeLoanCodes()
{
    return new StaticLoanCodes
    {
        Code1 = 1,  // 文档类型
        Code2 = 5,  // 银行对账单月数
        Code3 = 7,  // 贷款用途
        Code4 = 10, // 房产类型
        Code5 = 18, // 评估类型
        Code6 = 20, // 可比案例
        Code7 = 23, // 位置
        Code8 = 44.87M, // 债务收入比
        Code9 = 89.46M, // 贷款价值比
        Code10 = 668  // 信用评分
    };
}
```

使用 `Activator` 对象创建定义规则的类型实例非常简单，如清单 7-11 所示。这段代码将调用指定类型的默认构造函数。

> **警告**
> 如果没有默认构造函数（即无参构造函数），将会出现错误。如果激活器找不到默认构造函数，可能会抛出 `MissingMethodException`。如果构造函数抛出任何异常，你可能会收到包装了这些异常的 `TargetInvokationExpression`。

### 清单 7-11. 创建规则实例

```csharp
private static object CreateBusinessRule(Type rule)
{
    return Activator.CreateInstance(rule);
}
```

> **提示**
> 如果实现规则的方法被定义为 `static`，则可以跳过此步骤。对于 `static` 方法，你可以传入 `null` 而不是对象实例。

有了这些准备，你就可以开始运行每条业务规则了，如清单 7-12 所示。

### 清单 7-12. 运行核保规则

```csharp
private static IEnumerable RunRules(Type rule)
{
    var instance = CreateBusinessRule(rule);
    var codes = InitializeLoanCodes();
    var methods = GetFilteredBusinessRules(rule);
    var results = new List();
    foreach (var method in methods)
    {
        results.Add(new RuleResult
        {
            Result = (bool)method.Invoke(instance, new[] { codes }),
            RuleName = method.Name
        });
    }
    return results;
}
```

> **警告**
> 为了不分散对主要内容的注意力，这里省略了大量逻辑。在实际使用前，你需要添加适当的错误处理。

在这个示例中，你每条规则运行一次，并跟踪哪些规则通过、哪些失败。根据你的需求，你可能希望在单条规则失败时立即停止处理。你可能还想跟踪比方法名称更多的信息来报告结果，但这展示了运行规则的基本机制。

## 解读结果

现在你可以运行规则并跟踪每条规则的结果，接下来就可以解读结果了。这将根据你的业务需求而定。在最简单的情况下，你可能只想向用户显示一条消息，告知所有规则都通过了，或者列出未通过的规则。这种解读方式如清单 7-13 所示。

```
private static void EvaluateUnderwritingRules(Assembly assembly)
{
    var rules = GetFullUnderwritingRules(assembly);
    foreach (var rule in rules)
    {
        Console.Write(rule.FullName);
        var results = RunRules(rule);
        if (results.Any(r => r.Result == false))
        {
            Console.WriteLine(" 以下规则失败：");
            foreach (var result in results.Where(r => r.Result == false))
            {
                Console.WriteLine("\t" + result.RuleName);
            }
        }
        else
            Console.WriteLine(" 所有规则通过！");
    }
}
```

*清单 7-13. 业务规则的简单评估*

基于用于初始化 `StaticLoanCodes` 的数据以及你一直在使用的示例规则，`EvaluateUnderwritingRules` 产生以下输出：

```
UnderwritingRules 以下规则失败：
AppraisalRequirements
LTVGuideline
```

> `注意`
>
> 清单 7-12 和 7-13 中显示的代码可以处理任意数量的规则，无论是我们在此定义的三个示例规则的小集合，还是你在实际场景中可能拥有的数千条规则。只需确保添加适当的错误处理和日志记录逻辑即可。

根据你的业务需求，你可能希望在找到一条通过或失败的规则时立即停止处理。你可以定义更高级别的分组，并确定如果所有关联规则都通过，则该分组有效。这些规则与分组规则相结合，为你定义许多不同场景的业务逻辑提供了极大的灵活性。

## 总结

反射常常因难以理解或导致性能问题而名声不佳。本章讨论了一些有助于最大限度减少性能问题的指导原则，并详细介绍了如何让这种魔法发挥作用。

你探索了加载程序集的各种方法。

你了解了如何发现已加载程序集中的类型，并探索了各种筛选出你感兴趣类型的方法。找到相关类型后，你学习了如何发现这些类型中的所有方法。

你还学习了筛选这些方法的各种方法，然后执行你感兴趣的方法。

最后，你学习了两种不同的方法来解读运行这些方法的结果。

掌握了这些知识，你就可以将这些技术应用于解决业务应用程序中的问题了。
```