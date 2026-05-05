# 排版后的文本

在底层，代码将类 `<>c__DisplayClass2` 的方法赋值给数组 `animals`。因此，当每个方法实现操作 `animal` 时，它们看到的都是同一个变量或数据成员。

那么，为什么一个版本的匿名方法能保持状态，而另一个却不能呢？

答案与匿名方法的实现方式有关。每当声明一个匿名方法时，都会在方法上下文中创建并实例化一个类。因此，如果你在方法上下文中使用了多个匿名方法，它们都会共享同一个已实例化的类。当你调用一个创建匿名方法的方法时，每次调用该方法都会创建一个类实例。因此，方法 `Builder.BuildWhatAmI()` 会实例化一个匿名方法类，并将其返回给调用者。令人困惑的地方在于，匿名方法实际上是一个类的实例化，尽管并没有使用 `new` 关键字。

> **注意** 除了引入 .NET 泛型之外，.NET 虚拟机并没有发生太大变化。

然而，C# 编程已经发生了相当大的变化。C# 编程语言中的许多变化简化了程序员常用的技术。因此，生成的代码的行为将类似于如果没有这些较新的语言特性，你需要自己编写的代码。

## 在未知类型的情况下赋值状态

当你使用 .NET 泛型类型时，最常见的问题之一是需要处理正确的类型。在实现 `IWorksheet` 接口时，必须实现接口 `IWorksheetSerialize` 中定义的 `AssignCellState()` 方法。

问题在于，该函数传入的参数是一种类型，却要赋值给 `CellState`，而 `CellState` 是另一种未定义的 .NET 泛型类型。以下是 `AssignCellState()` 方法的实现：

```csharp
public void AssignCellState(int row, int col, object value) {
    CellState[row, col] = (BaseType)value;
}
```

这段代码看起来非常简单无害，但实际上隐藏了许多潜在问题。

这里，参数 `value` 的类型是 `object`。然后，为了将值转换为 `BaseType` 类型（因为这是 `CellState` 定义的类型），我们使用了类型转换。在大多数情况下，如果 `value` 是正确类型，这段代码就能正常工作。

考虑以下代码，它会引发异常：

```csharp
IWorksheet<double> worksheet = new Worksheet<double>();
worksheet.Dimension(10, 10);
string buffer = "hello world";
worksheet.AssignCellState(1, 2, buffer);
```

我们将 `worksheet` 变量声明为 `double` 类型。当调用 `AssignCellState()` 方法时，单元格 (1, 2) 被赋值为 `string` 类型。调用 `AssignCellState()` 本身不是问题，但在其实现中，赋值会失败。我们不能随意地将 `string` 赋值给 `double`。

当然，这引出了一个问题：“为什么要有 `object` 类型的函数？”有时你确实无法避免，需要编写一个通用的对象方法。以下是调用该方法的正确方式：

```csharp
IWorksheet<double> worksheet = new Worksheet<double>();
worksheet.Dimension(10, 10);
string buffer = "hello world";
worksheet.AssignCellState(1, 2, Double.Parse(buffer));
```

加粗的代码显示，字符串 `buffer` 通过 `Double.Parse()` 方法进行解析——将字符串缓冲区转换为 `double` 值。当然，如果字符串缓冲区表示的是一个数字，转换就会失败。但那是另一个问题了。

解决这个问题的另一种方法是完全避免使用 `object`，并将该方法声明为 .NET 泛型方法。.NET 泛型方法的优点在于，你可以在类型安全的方式下执行操作，而无需强制用户显式实现解析例程。

考虑以下修改后的 `AssignCellState()` 的 .NET 泛型方法声明：

```csharp
public void AssignCellState<ValueType>(int row, int col, ValueType value) {
    if (typeof(BaseType).IsAssignableFrom(typeof(ValueType))) {
        CellState[row, col] = (BaseType)(object)value;
    }
    else if (value is string &&
             typeof(double).IsAssignableFrom(typeof(BaseType))) {
        CellState[row, col] =
            (BaseType)(object)double.Parse((string)(object)value);
    }
    else {
        throw new InvalidCastException("Could not perform conversion");
    }
}
```

要赋值的单元格状态是一个 .NET 泛型参数，定义为 `ValueType`。我们只能猜测 `ValueType` 是什么；它实际上是在调用 `AssignCellState<>()` 方法时确定的。例如，假设进行了以下方法调用：

```csharp
string buffer = "hello world";
worksheet.AssignCellState(1, 2, buffer);
```

`ValueType` 的类型将是 `string`，即使我们没有显式地将其指定为 `string`。使用 .NET 泛型方法，类型可以被隐式推断。以下是 `AssignCellState<>()` 的显式用法：

```csharp
string buffer = "hello world";
worksheet.AssignCellState<string>(1, 2, buffer);
```

因为 `AssignCellState<>()` 识别出 `ValueType` 是 `string`，它会首先检查 `ValueType` 是否可以赋值给 `BaseType`。

```csharp
if (typeof(BaseType).IsAssignableFrom(typeof(ValueType))) {
```

这段代码相当巧妙，因为它使用了所谓的*反射*来确定一个类型是否可以赋值给另一个类型。本质上，代码是在询问通过类型转换将 `value` 赋值给 `CellState` 是否可行。你可以尝试不使用 `if` 语句来执行此操作，但那样会冒不必要的异常风险。如果允许赋值，则通过两步转换来完成赋值。

```csharp
CellState[row, col] = (BaseType)(object)value;
```

这里，我们首先将类型转换为 `object`，然后再转换为 `BaseType`，而 `BaseType` 恰好是电子表格声明的类型。必须添加对 `object` 的转换；否则，C# 编译器会报错，指出转换不可行。

但假设类型不能直接赋值。比方说，`value` 引用了一个包含数字的字符串。那么，使用反射，你可以验证 `ValueType` 和 `BaseType` 是什么，并自行执行转换。

```csharp
else if (value is string && typeof(double).IsAssignableFrom(typeof(BaseType)))
```

`if` 语句的第一部分询问 `value` 是否为 `string` 类型。第二部分询问 `double` 是否可以赋值给 `BaseType`。如果两者都成立，则意味着输入是字符串，并且电子表格类型是 `double`。因此，要转换，你只需要调用 `Double.Parse()`。

自动转换功能并不会节省代码量；它集中了代码并使其通用化。通常，调用者无需担心最常见的转换——它们会自动发生。当然，这假设你已经实现了最常见的转换。对于那些无法执行的转换，会抛出转换异常——就像原始的基于 `object` 的 `AssignCellState()` 会抛出异常一样。

总的来说，带有 .NET 泛型参数的 `AssignCellState<>()` 允许我们干净地将值赋值给电子表格，并提供了一种干净且可维护的方法来执行转换。这种方法支持我们最初的需求：安全地混合类型。

## 重写 `ToString()` 功能

调试像电子表格这样的数据结构是一项相当复杂的任务，因为数据量很大。`Worksheet<>` 类实现了 `ToString()` 方法并生成一个字符串。可以使用 `Console.WriteLine()` 等方法检索并显示该字符串。作为一条规则，你应该始终实现 `ToString()`，还有另一个原因：Visual Studio IDE 会使用它。

假设我们创建了以下使用 `IWorksheet<>` 实例的代码：

```csharp
IWorksheetBase sheet = SpreadsheetManager.CreateEmptyWorksheet<double>("");
sheet.Dimension(10, 10);
sheet.AssignCellState(0, 0, "10.0");
```



