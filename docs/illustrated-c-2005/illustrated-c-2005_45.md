# 特性（Attributes）

`[AttributeUsage(AttributeTarget.Method | AttributeTarget.Constructor)]`

`public sealed class MyAttributeAttribute : System.Attribute { ...`

**表 21-4. 枚举 AttributeTarget 的成员**

- All
- Assembly
- Class
- Constructor
- Delegate
- Enum
- Event
- Field
- GenericParameter
- Interface
- Method
- Module
- Parameter
- Property
- ReturnValue
- Struct

当将 `AttributeUsage` 应用于特性声明时，其构造函数至少会包含一个必需的参数，用于指定要存储在 `ValidOn` 中的目标类型。你还可以通过命名参数选择性设置 `Inherited` 和 `AllowMultiple` 属性。如果未设置，它们将采用默认值，如表 21-3 所示。

例如，下面的代码块对 `MyAttribute` 做了以下规定：

- `MyAttribute` 只能应用于类。
- `MyAttribute` 不会被派生类继承。
- 不能在同一目标上多次应用 `MyAttribute`。

```csharp
[AttributeUsage(AttributeTarget.Class, // 必需的位置参数
    Inherited = false, // 可选的命名参数
    AllowMultiple = false)] // 可选的命名参数
public sealed class MyAttributeAttribute : System.Attribute
{ ...
```

## 建议的自定义特性用法

在编写自定义特性时，有一些强烈建議遵循的做法，包括：

- 特性类应该表示目标构造的某种状态。
- 如果特性*需要*某些字段，应包含带有位置参数的构造函数来收集这些数据，并根据需要通过命名参数初始化可选字段。
- 除了属性之外，不要实现公共方法或其他函数成员。
- 为了更高的安全性，请将特性类声明为 `sealed`。
- 在特性声明上使用 `AttributeUsage` 特性，以显式指定特性目标集合。

以下代码展示了这些准则。

```csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class MyAttributeAttribute : System.Attribute
{
    private string _Description;
    private string _VersionNumber;
    private string _ReviewerID;

    public string Description
    {
        get { return _Description; }
        set { _Description = value; }
    }

    public string VersionNumber
    {
        get { return _VersionNumber; }
        set { _VersionNumber = value; }
    }

    public string ReviewerID
    {
        get { return _ReviewerID; }
        set { _ReviewerID = value; }
    }

    public MyAttributeAttribute(string desc, string ver)
    {
        Description = desc;
        VersionNumber = ver;
    }
}
```

## 访问特性

现在你已经知道如何创建自定义特性，还需要了解如何访问它们所包含的元数据。例如，你可能想要判断某个特定特性是否应用于某个特定类，或者获取应用于某个类的特性列表。.NET 类库定义了一个名为 `Type` 的类，它提供了多个可用于访问这些信息的方法。

要使用这些方法，你可以先创建要查询的类的实例，然后调用该实例的 `GetType` 方法，该方法会返回一个 `Type` 类型的对象。每个类都有 `GetType` 方法，因为 `GetType` 是 `object` 类型的一个成员，而 `object` 是所有类的基类。

### 使用 IsDefined 方法

你可以使用 `Type` 对象的 `IsDefined` 方法来判断某个特定特性是否应用于某个特定的类。调用该方法时，它会返回一个 `bool` 值，指示某个特性是否定义在特定的程序构造上。

例如，下面的代码声明了一个应用了特性的类 `MyClass`，并且通过访问程序自身声明和应用的一个特性，充当了该特性的使用者。代码顶部是特性 `MyAttribute` 和应用了它的类 `MyClass` 的声明。代码执行以下操作：

- 首先，`Main` 创建了该类的一个对象。然后，通过从基类 `object` 继承的 `GetType` 方法，获取对 `Type` 对象的引用。
- 有了对 `Type` 对象的引用后，就可以调用 `IsDefined` 方法来判断特性 `MyAttribute` 是否应用于该类。
  - 第一个参数接受所检查*特性*的 `Type` 对象。
  - 第二个参数是 `bool` 类型，指定是否要搜索 `MyClass` 的继承树来查找该特性。

```csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class MyAttributeAttribute : System.Attribute
{ ... }

[MyAttribute("Check it out", "2.4")]
class MyClass { }

class Program {
    static void Main() {
        MyClass mc = new MyClass(); // 创建类的实例
        Type t = mc.GetType(); // 从实例获取 Type 对象
        bool ItIsDefined = // 检查 Type 中是否存在该特性
            t.IsDefined(typeof(MyAttributeAttribute), false);
        Console.WriteLine("MyAttribute is applied to type {0}", t.Name);
    }
}
```

### 使用 GetCustomAttributes 方法

`GetCustomAttributes` 方法返回一个数组，其中包含应用于某个构造的所有特性。

- 实际返回的是一个对象数组，你需要将其强制转换为正确的特性类型。
- 布尔参数指定是否搜索继承树以查找该特性。

`object[] AttArr = t.GetCustomAttributes(false);`

- 当调用 `GetCustomAttributes` 方法时，会创建与目标关联的每个特性的一个实例。

下面的代码使用了与前一个示例相同的特性和类声明。但在这里，它不仅仅判断特性是否应用于类，而是检索应用于该类的特性数组并进行遍历，打印出它们的成员值。

```csharp
static void Main()
{
    MyClass mc = new MyClass();
    Type t = mc.GetType();
    object[] AttArr = t.GetCustomAttributes(false);
    foreach (Attribute a in AttArr)
    {
        MyAttributeAttribute attr = a as MyAttributeAttribute;
        if (null != attr)
        {
            Console.WriteLine("Description : {0}", attr.Description);
            Console.WriteLine("Version Number : {0}", attr.VersionNumber);
            Console.WriteLine("Reviewer ID : {0}", attr.ReviewerID);
        }
    }
}
```

## 使用保留特性

.NET 保留了几个专门供编译器处理的特性。你已经见过了 `AttributeUsage`，但还有另外两个你应该了解——`Obsolete` 和 `Conditional` 特性。

### Obsolete 特性

你在本章的第一个示例中已经看到了 `Obsolete` 特性。它允许你将某个程序构造标记为已过时，并在代码编译时显示一条有用的警告消息。

`Obsolete` 的构造函数还有另一个重载，它接受一个 `bool` 类型的第二个参数。该参数指定应将对目标的使用标记为错误还是警告。下面的代码将其标记为错误。

```csharp
// 标记为错误
[Obsolete("Use method SuperPrintOut", true)] // 将特性应用于方法
static void PrintOut(string str)
{ ...
```

### Conditional 特性

`Conditional` 特性允许你选择包含或排除特定方法的所有调用。要使用 `Conditional` 特性，请将其应用于方法声明，并将一个编译符号作为参数传递。
```

根据您提供的对话历史，您要求将“给定英文文本翻译成中文”，但实际给出的待翻译文本内容已经是中文。这可能是由于复制错误或历史记录显示问题。

请您提供原始的英文文本，我将严格按照注意事项（保留粗体、斜体、代码、链接格式等）和示例，为您提供准确的中文翻译。

如果您希望我基于当前已有的中文内容进行审校或优化，也请明确说明。

# 第 22 章：预处理器指令

- 预处理器指令必须位于与 C#代码分开的行上。
- 与 C#语句不同，预处理器指令不以分号结尾。
- 每个包含预处理器指令的行必须以`#`字符开头。
  - `#` 符号和指令之间可以有空格。
  - `#` 之前可以有空格。
- 允许行尾注释。
- 预处理器指令行中*不允许*使用分隔注释。

以下示例说明了这些规则。

```
#define PremiumVersion   // 正确（无分号）
```

```
  #define BudgetVersion   // 正确（#前有空格）
