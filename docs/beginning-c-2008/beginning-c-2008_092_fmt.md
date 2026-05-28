# 流实现中的位置与长度

`Position` 和 `Length` 在不同实现中表现各异，这似乎违背了将意图与实现分离的约定，也似乎打破了组件软件范式——因为作为开发者，你确实需要了解流的实现方式。不过，这个规则并未被打破，只是暂时搁置，因为有时你别无选择。文件流和控制台流共享许多特性，但长度属性并不在其中。程序员可以强制控制台流返回某个值，但这并不正确。更明智的做法（也是 .NET 实现者所选择的）是生成异常。

二进制流格式化程序可能更加挑剔。回顾图 10-8，你会注意到带有版本标识符的类型信息是如何存储在流中的。想象这样一个场景：你创建了一个程序集来保存某些对象。然后，在程序经历了 `x` 年和 `n` 个版本之后，你尝试加载该文件。

你无法加载，因为该类型的版本已不存在。因此，二进制格式化程序不实例化不存在的类型版本是合理的；如果它强行实例化，可能会导致序列化失败。

## 调整序列化

在处理序列化时，你可能会遇到需要额外处理的特定文本或二进制格式。此外，你可能还有一些希望从序列化中排除的对象。

## 执行自定义序列化

有时，文件格式的数量似乎多如海滩上的沙粒。

仅举两个例子，文本格式的特化形式包括 XML 和 JSON（JavaScript 对象表示法，用于 Web 浏览器中的 JavaScript）。在大多数情况下，默认序列化就能正常工作。然而，你可能需要调整特定的序列化。

许多序列化技术允许对特定对象进行自定义序列化。默认序列化意味着某种封送处理。例如，它可能意味着一个整数将以另一种表示形式被封送为整数。但有时，你可能希望在不同的流中使用不同的表示形式。在这种情况下，你需要自己实现数据成员的封送处理。在大多数序列化平台上，这意味着要实现特定的接口。

以下是一个为 .NET 二进制流执行自定义序列化的示例：

```
[Serializable]
class MyObject : ISerializable {
    int value;

    public MyObject() { }

    public MyObject(SerializationInfo info, StreamingContext context) {
        size = int.Parse(info.GetValue("value", typeof(string)));
    }

    public void GetObjectData(SerializationInfo info,
        StreamingContext context) {
        info.AddValue("value", value.ToString());
    }
}
```

在示例中，我们实现了接口 `System.Runtime.Serialization.ISerializable`。

因此，当 `BinaryFormatter` 进行序列化或反序列化时，`MyObject` `BinaryFormatter` 不会直接操作二进制流。相反，它会将操作委托给 `MyObject`。在许多序列化平台上，都有显式的方法、属性或标志来指示 `MyObject` 是正在写入流还是从流中读取。在二进制序列化的情况下，当对象写入流时，会调用 `GetObjectData()` 方法；当对象从流中读取时，会调用构造函数 `MyObject()`。

序列化涉及两个方向，开发者必须同时实现这两个方向——并且实现方式要一致。在示例中，调用了 `AddValue()` 方法，表明数据成员以字符串形式写入，并且值数据成员必须以字符串形式读取。

> **注意** 序列化面临的最大挑战之一是，每个序列化平台似乎都有自己的处理方式。有时，会存在通用的方法和属性，但有时则毫无共通之处。因此，没有通用的序列化方法。不过，应尽可能避免执行自定义序列化。大多数序列化平台都足够智能，知道如何处理每个数据成员。最好的方法是让平台自行处理。

## 将数据成员声明为不可序列化

在 `Ticket` 类型的示例中，所有数据成员都被序列化了。但是，假设你想要序列化的对象包含一个网络连接。当对象被序列化时，网络连接也会被序列化，这并不合适。（序列化网络连接是不合适的，因为该对象是瞬态的，仅适用于对象实例的上下文。）

要将对象标记为不可序列化，我们通常使用属性，如下例所示：

```
[Serializable]
class MyObject2 {
    [NonSerialized]
    private int _networkIdentifier;
}
```

在此示例中，`_networkIdentifier` 将不会被写入或读取自数据流。

## 分离数据对象与操作对象

序列化问题的另一个解决方案是开发一些数据对象，其唯一作用就是用于序列化和数据引用。当我们使用二进制序列化时，这种方法很有用，因为我们可以更有效地管理版本问题。

以下是这种架构如何实现的示例：

```
[Serializable]
class MyObject2 {
}

class Doer {
    private MyObject2 _object;
    private int _networkIdentifier;
}
```

类 `Doer` 没有序列化属性，因此不会被序列化，但它引用了 `MyObject2`。网络标识符数据成员已从 `MyObject2` 移至 `Doer`。结果是 `MyObject2` 不包含任何瞬态内容，并且需要程序员进行的交互最少。

> **注意** 为简单起见，我首选的序列化方法是通过使用数据成员引用来分离数据对象与操作对象。这种方法不像其他编程技术那样面向对象，但在处理多种数据流类型时，它是创建一致且可维护数据流的最简单且问题最少的方式。

## 完善自定义类型

编写自定义类型时，应始终实现这两个方法：`Equals()` 和 `GetHashCode()`。.NET 库 API 使用这两个方法来比较和操作列表或集合中的实例。在本章的示例中，字符串类型列表恰好能正常工作。但是，如果 `TextProcessor` 使用了 `Ticket` 类型，那么用于查找重复日期的列表的 `Equals()` 方法将无法正常工作。`Equals()` 和 `GetHashCode()` 的默认实现并不正确。这不是 .NET API 的错。相反，这是认识到 .NET 无法总是知道对象的结构以及什么使类型唯一。

### 实现 `GetHashCode()`

`Object.GetHashCode`的 MSDN 文档对`GetHashCode()`方法的定义如下（http://msdn2.microsoft.com/en-us/library/system.object.gethashcode(vs.71).aspx）：*此方法可由派生类重写。值类必须重写此方法，以提供适合该类的哈希函数，并确保哈希表中具有更好的分布。可能用作哈希表中键的类也必须重写此方法，因为用作哈希表中键的对象需要通过此方法生成自己的哈希码。但是，如果用作键的对象没有提供`GetHashCode()`的有用实现，你可以在构造`Hashtable`时，提供一个基于`System.Collections.IHashCodeProvider`接口的不同哈希码提供程序。*

那么，这段摘录实际上意味着什么？`GetHashCode()`的目的是通过使用唯一的哈希码，在同类类型的集合中唯一地（大多数情况下）标识该类型。

想象一下创建一个同类型实例的表。当你创建一个集合并向其中存储多个实例时，就会发生这种情况。通过`GetHashCode()`方法，你通常可以将每个实例彼此区分开来。我说“通常”是因为`GetHashCode()`是一种近似方法。要验证一个对象实例是否等于另一个，我们需要实现`Equals()`方法。

实现哈希码最好委托给一个辅助类来完成繁重的工作。

Joshua Bloch 所著的《Effective Java Programming Language Guide》（Prentice-Hall, 2001）一书概述了一种稳健的技术。基本上，你在一个变量中存储一个常量非零值，例如 17。然后，对于类型的每个数据成员，执行数学运算以创建连续相乘和相加的`int`值，其中该运算特定于该类型，定义如下：

- `Bool`：如果为`true`，返回 0；否则返回 1。

- `Byte`、`char`、`short`或`int`：返回该类型的值。

- `Long`：返回`(int)(f ^ (f >>> 32))`。

- `Float`：返回该值的`Convert.ToInt32`。

- `Object`：返回调用`object.GetHashCode()`生成的值。

- `Array`：遍历并单独处理每个元素。

这些规则在一个名为`HashCodeAutomater`的类中实现。以下源代码是简化形式的实现：

# HashCodeAutomater

`HashCodeAutomater`类的完整实现如下：

```csharp
public class HashCodeAutomater{

    private readonly int _constant;

    private int _runningTotal;

    public HashCodeAutomater() {
        _constant = 37;
        _runningTotal = 17;
    }

    public HashCodeAutomater AppendSuper(int superHashCode) {
        _runningTotal = _runningTotal * _runningTotal +
        superHashCode;
        return this;
    }

    public HashCodeAutomater Append(Object obj) {
        if (obj == null) {
            _runningTotal = _runningTotal * _constant;
        } else {
            if (obj.GetType().IsArray == false) {
                _runningTotal = _runningTotal * _runningTotal +
                obj.GetHashCode();
            } else {
                if (obj is long[]) {
                    Append((long[]) obj);
                }
                // Other tests have been removed for clarity purposes
                else {
                    // Not an array of primitives
                    Append((Object[]) obj);
                }
            }
        }
        return this;
    }

    public HashCodeAutomater Append(long value) {
        _runningTotal = _runningTotal * _constant +
        ((int) (value ^ (value >> 32)));
        return this;
    }

    public HashCodeAutomater Append(long[] array) {
        if (array == null) {
            _runningTotal = _runningTotal * _constant;
        }
        else {
            for (int i = 0; i < array.Length; i++) {
                Append(array[i]);
            }
        }
        return this;
    }

    public HashCodeAutomater Append(Object[] array) {
        if (array == null) {
            _runningTotal = _runningTotal * _constant;
        }
        else {
            for (int i = 0; i < array.Length; i++) {
                Append(array[i]);
            }
        }
        return this;
    }

    public int toHashCode() {
        return _runningTotal;
    }
}
```

`Append()`方法的不同实现属于单一数据类型`long`的单一分组。例如，一个`Append()`方法接受一个`long`和一个`long`数组。`HashCodeAutomater`的完整实现将包含针对`short`和`short`数组的`Append()`方法，以及针对所有其他数据类型的方法。不存在针对`string`类型的特定分组实现，因为它被视为一个拥有自己哈希码计算实现的对象。

注意在`Append()`方法的实现中，如何执行计算然后将其添加到数据成员`_runningTotal`中。返回值是一个`this`引用，以便这些方法可以链式调用，这允许客户端使用`HashCodeAutomater`类。

以下`GetHashCode()`实现演示了这种用法：

```csharp
class HashcodeExample {

    public int value;

    public string buffer;

    public HashcodeExample(int val, string buf) {
        value = val;
        buffer = buf;
    }

    public override int GetHashCode() {
        return new HashCodeAutomater()
            .Append(value)
            .Append(buffer).toHashCode();
    }
}
```

`HashcodeExample`的实现有两个数据成员：`value`和`buffer`。这两个数据成员构成了类的状态。我们不需要在计算类实例的哈希码值时使用所有数据成员。例如，如果`HashcodeExample`有一个引用数据库连接的数据成员，那么在计算哈希码时不应使用它，因为数据库连接是用于获取状态的类型，并不影响状态——它只是达到目的的一种手段。

## 实现`Equals()`

在实现`GetHashCode()`方法之后，我们可以像这样实现`Equals()`方法：

```csharp
public override bool Equals(object obj) {
    if (obj is HashCodeExample) {
        return obj.GetHashCode() == this.GetHashCode();
    }
    else {
        return false;
    }
}
```

因为`GetHashCode()`的规则是，具有相同哈希码值的两个对象实例必须返回相同的值，所以使用`GetHashCode()`来实现`Equals()`是合理的。

然而，起初看起来不错的主意结果却是个坏主意，如下所示：

```csharp
String s1 = "Hello";
String s2 = "World";

int x1 = 17 * 17 + s1.GetHashCode();
int x2 = 17 * 17 + s2.GetHashCode();

HashCodeExample h1 = new HashCodeExample (x2 * 37, s1);
HashCodeExample h2 = new HashCodeExample (x1 * 37, s2);

Hashtable ht = new Hashtable();
ht.Add(h1, null);
ht.Add(h2, null);
```

这段代码表明，两个状态完全不同的对象产生了相同的哈希码值，并生成了一个异常——因为`Equals()`实现不正确。在`Hashtable`的实现中，当添加的对象与另一个已存在的对象发生冲突时，我们会执行相等性测试。如果相等性测试返回`true`，则会生成异常，因为`Hashtable`不允许我们添加与另一个对象状态相同的对象。

解决方案不是修复`GetHashCode()`方法，而是修改`Equals()`方法：

```csharp
public override bool Equals(object obj) {
    if (obj is HashCodeExampleWorking) {
        if (obj.GetHashCode() != this.GetHashCode())
            return false;
        // todo
        // 1. comparing element by element
        // hard work, not universal
        HashCodeExampleWorking toTest = obj as HashCodeExampleWorking;
        if (toTest.val == this.val) {
            if( toTest.buf == this.buf) {
                return true;
            }
        }
        // or
        // 2. comparing with reflection
        // or
        // 3. comparing the results of ToString()
        // what if not overridden or should this standard practice
        // like GetHashCode and Equals
    }
    return false;
}
```