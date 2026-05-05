# 在修改后的示例中，加粗的代码实例化了`DataType`，然后通过使用约束，我们得以使用定义值的对象初始化器。

**460**

## 第 17 章 ■ C# 拾遗补缺

### 使用类约束

类约束的主要目的是指示 .NET 泛型类型是值类型还是引用类型。以下是一个仅管理引用类型的类型示例：

```
class AssumeReferenceType<DataType> where DataType : class {
    DataType _value;
    public AssumeReferenceType(DataType value) {
    }
}
```

如果你尝试使用 `int` 来声明 `AssumeReferenceType`，代码将无法编译。

以下示例展示了无法编译的代码：
```
AssumeReferenceType<IExample> cls = new AssumeReferenceType<IExample>(null);
```

使用类约束的原因是为了强制执行一种编码标准，即该类型仅支持引用类型。

### 可为空类型

在 .NET 中，null 表示“无值”，我们理解这代表什么，对吧？例如，以下代码展示了如何使用 null：

```
Object value = null;
if( value == null) {
    Console.WriteLine( "没错，是 null");
}
```

这个例子显而易见，且没什么实际用途。如果我们尝试调用 `Object.ToString()` 方法，将会生成异常。因此，代码创建了一个变量 `value`，它不引用任何内容，本身也是空。这之所以能行得通，是因为该示例使用了 .NET 引用类型。让我们看看当我们将 null 值赋给值类型时会发生什么。

```
int value = 0;
if( value == 0) {
    Console.WriteLine( "没错，是 null？");
}
```

这次，`value` 的类型不是 `Object`，而是 `int`。并且 `value` 被赋值为 `0` 来表示空值。一个敏锐的观察者可能会抱怨：“嘿，等等——0 不等于 null。”然而，在 C++ 和 C 编程语言中，null 和 0 具有相同的上下文含义。

.NET 2.0，特别是 C#，引入了一种名为*可为空类型*的新编程结构，它解决了判断值类型是否已被赋值的问题。当你的程序与关系数据库交互时，可为空结构尤其有用。在这种情况下，无法指示某个整数值未被赋值，因为声明值类型意味着声明一个栈变量，而它会有默认值。

C# 中的可为空类型用于定义具有空状态的变量。在值类型示例中，整数值被赋值为 `0`，但赋值为 null 会更合适。然而，值类型不能被赋值为 null；它们必须被赋予某个有效值。

为了进一步说明值类型的限制，以下示例使用了结构体声明：

```
struct ExampleStructure {
    int value;
}
ExampleStructure ex = null;
```

结构体 `ExampleStructure` 使用 `struct` 关键字定义，这意味着 `ExampleStructure` 是一个值类型。下一行将变量 `ex` 赋值为 null，这将导致编译错误。不可能将 null 值赋给结构体类型，因为它是值类型。这种无法赋值 null 的情况很奇怪，因为结构体在许多方面与引用类型行为相似。实例化结构体的默认值并不总是正确的答案，因为数据成员可能没有默认值。

可为空类型使得值类型（例如结构体）能够像引用类型一样行为。在 C# 中，你可以在类型声明后添加问号（`?`）来定义可为空类型。

```
ExampleStructure? ex = null;
```

通过使用可为空类型，我们可以将 null 值赋给值类型。为了实现这一点，C# 编译器会将 C# 语法转换为使用一个名为 `Nullable` 的标准 .NET 库类。除了使用可为空类型表示法，你也可以直接使用 `System.Nullable<>` 类型。

```
System.Nullable<ExampleStructure> ex = null;
```

让我们再看一个不使用可为空类型的例子。



