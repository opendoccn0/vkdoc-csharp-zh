# 代码沙盒与异常处理

## 注意事项

**注意**：沙盒化代码的经验法则是，将所有可能产生异常的代码操作与可能被破坏的现有状态分离。在执行完操作后，可以将对象集成到全局状态中。对于必须操作现有状态的情况，请使用`finally`处理程序，以便在必要时可以重新创建之前的现有状态。

## 过滤异常

在本章的所有示例中，`catch`语句都使用了`Exception`类型：`catch (Exception) { ;}`。`Exception`将捕获所有异常。

在图 5-3 中，IDE 捕获了一个异常，引用了`NullReferenceException`，这是一种特定的异常类型。当你在`catch`块中使用它时，只会捕获空引用异常。

通过特化异常，你可以过滤想要捕获的异常。例如，`NotSupportedException`只会捕获`NotSupportedException`异常的实例。示例如下：

```csharp
try {
    throw new NotSupportedException("There is no code");
}
catch(NotSupportedException ex) {
    ;
}
```

如果`try`块中的代码抛出了`Exception`的实例，`catch`块将不会触发，因为`catch`块正在寻找特定的异常类型。

异常类型可以组合使用以提供特定的过滤能力。特定的异常类型应该是`try`块之后的第一个异常，如下例所示：

```csharp
try {
    // ...
}
catch(NotSupportedException ex) {
    ;
}
catch(Exception ex) {
    ;
}
```

通过组合多个异常过滤器，你不需要判断抛出的是哪种异常。例如，如果没有`catch`块的过滤能力来捕获`NotSupportedException`异常类型，你需要编写如下代码：

```csharp
try {
    throw new NotSupportedException("There is no code");
}
catch(Exception ex) {
    if (ex is NotSupportedException) {
        // ...
    }
    else {
        throw ex;
    }
}
```

表 5-1 列出了`System`命名空间中常见的异常类型，你可以抛出这些异常，或者它们可能被抛出。还有更多的异常类型，你甚至可以通过继承`Exception`类来生成自己的异常。异常类型之所以如此命名，是因为标识符`Exception`被附加到异常的描述标识符上。

**表 5-1.** *常见异常类型*

| 异常类型 | 描述 |
|---------|------|
| `Exception` | 普通的异常；所有异常的通用容器。当遇到此类异常时，请查看`Message`属性以获取详细信息。如果抛出此类型的异常，务必向异常构造函数提供一个易于理解的字符串。 |
| `ArgumentException` | 当调用方法且其中一个参数无效时抛出。通常可以在`Message`属性中找到参数的问题。如果抛出此异常，是因为参数的内容错误。 |
| `ArgumentNullException` | 当调用方法且其中一个参数为`null`值时抛出。这可能是因为你向方法传递了`null`值，或者其中一个参数具有`null`值。 |
| `ArgumentOutOfRangeException` | 当调用方法且其中一个参数不在预期范围内时抛出。虽然此异常听起来与`ArgumentException`类似，但它更专门化，用于判断参数是否在可接受的范围内。请查阅方法的文档或方法实现以了解可接受的范围。如果抛出此异常，请在错误消息中注明有效范围。 |
| `ArithmeticException` | 当产生数学错误时抛出。 |
| `DivideByZeroException` | 当尝试除以零时抛出。 |
| `FormatException` | 当参数格式不正确时抛出。例如，如果方法期望数字使用句点格式化，而你使用了逗号，则会生成异常。 |
| `IndexOutOfRangeException` | 当尝试引用超出数组限制的数组索引时抛出。如果尚未分配数组就尝试引用元素，或者尝试引用数组的负索引，都会抛出此异常。 |
| `InsufficientMemoryException` | 当没有足够的内存可用时抛出。虽然此异常不常发生，但如果你尝试分配一个指定了 5 万亿个元素的数组（由于数组大小变量分配不当），可能会生成此异常。 |
| `InvalidCastException` | 当尝试将一种类型转换为另一种不支持的类型的时抛出。此异常在使用继承并尝试转换时非常常见。 |
| `NotImplementedException` | 当使用没有实现的方法或属性时抛出。通常，你无法一次性实现所有代码。对于尚未实现的属性或方法，不要留下空的属性或方法实现。相反，应抛出异常。这样你就会知道是否忘记实现某些内容。 |
| `NotSupportedException` | 当尝试使用接口实例和无法工作的方法时抛出。例如，如果你打开一个读写缓冲区到只读 CD-ROM，在写入 CD-ROM 时会得到此异常。如果尝试从接口实例读取，则不会抛出异常。 |
| `NullReferenceException` | 当尝试调用尚未分配有效类型实例的变量的方法或属性时抛出。 |
| `OutOfMemoryException` | 类似于`InsufficientMemoryException`。 |
| `OverflowException` | 当尝试执行不支持的数值运算时抛出，例如使用 32 位整数将 20 亿加到 20 亿。 |
| `SystemException` | 由操作系统抛出。不要尝试从此类派生。 |

## 编写异常安全代码

现在你已经了解了如何实现异常处理程序，我们将探讨一种更好的异常处理方法：避免生成异常。在本节中，我们将重点讨论如何使代码更安全，减少生成异常的可能性。

### 编写防御性代码

开发人员经常遇到诸如`NullReferenceException`之类的异常，因为他们没有确保代码中的状态是有效的。如果状态无效，就会发生异常。事实上，在本章前面的一个示例中就有这样的情况，你可能已经注意到了。以下是存在一个愚蠢的小异常可能性的代码：

```csharp
void TestCallingExample() {
    CallingExample cls = null;
    try {
        cls = new CallingExample();
        cls.Method();
    }
    catch (Exception) { ;}
    Console.WriteLine("Depth is (" + cls.GetDepth() + ")");
}
```

问题出现在加粗的行中，该行假设`cls`始终引用`CallingExample`的有效实例。我们不能做出这种假设。如果在实例化`CallingExample`时发生异常，`cls`仍将为`null`，并且`catch`块将捕获实例化异常，防止程序崩溃。然而，紧接着使用`cls.GetDepth()`会使我们的保护失效，因为`cls`为`null`，将生成`NullReferenceException`。以下是更好的编写方式：

```csharp
void TestCallingExample() {
    CallingExample cls = null;
    try {
        cls = new CallingExample();
        cls.Method();
    }
    catch (Exception) { ;}
    if (cls != null) {
        Console.WriteLine("Depth is (" + cls.GetDepth() + ")");
    }
}
```



