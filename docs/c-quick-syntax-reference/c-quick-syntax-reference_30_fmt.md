# 泛型

## 摘要

泛型指的是使用类型参数，它提供了一种设计可与不同数据类型一起运行的代码模板的方法。具体来说，可以创建泛型方法、类、接口、委托和事件。

## 泛型方法

在下面的示例中，有一个交换两个整数参数的方法。

```
static void Swap(ref int a, ref int b)
{
  int temp = a;
  a = b;
  b = temp;
}
```

为了将其变成一个可以处理任何数据类型的泛型方法，首先需要在方法名称后面添加一个类型参数，并用尖括号括起来。类型参数的命名约定是，它们应以大写字母 `T` 开头，然后描述参数的每个单词的首字母大写。然而，在这种情况下，描述性名称不会增加太多价值，通常只需用大写字母 `T` 来命名参数。

```
static void Swap<T>(ref int a, ref int b)
{
  int temp = a;
  a = b;
  b = temp;
}
```

现在，类型参数可以在方法内部像任何其他类型一样使用，因此完成泛型方法需要做的第二件事是将要泛化的数据类型替换为类型参数。

```
static void Swap<T>(ref T a, ref T b)
{
  T temp = a;
  a = b;
  b = temp;
}
```

## 调用泛型方法

泛型方法现已完成。要调用它，需要在方法参数之前的尖括号中指定所需的类型参数。

```
int a = 0, b = 1;
Swap<int>(ref a, ref b);
```

在这种情况下，泛型方法也可以像普通方法一样被调用，而无需指定类型参数。这是因为编译器可以自动确定类型，因为泛型方法的参数使用了类型参数。但是，如果不是这种情况，或者要使用与编译器选择的类型参数不同的另一个类型参数，则需要显式指定类型参数。

```
Swap(ref a, ref b);
```

每当在运行时首次调用泛型时，都会实例化该泛型的一个特化版本，其中类型参数的每次出现都会被替换为指定的类型参数。被调用的是这个生成的方法，而不是泛型方法本身。使用相同的类型参数再次调用泛型方法将重用这个已实例化的方法。

```
Swap<int>(ref a, ref b); // 创建并调用 Swap<int>
Swap<int>(ref a, ref b); // 调用 Swap<int>
```

当使用新类型调用泛型方法时，将实例化另一个特化方法。

```
long c = 0, d = 1;
Swap<long>(ref c, ref d); // 创建并调用 Swap<long>
```

## 泛型类型参数

可以通过在尖括号之间添加更多类型参数来定义接受多个类型参数的泛型。泛型方法也可以根据它们定义的类型参数数量进行重载。

```
static void Dummy<T, U>() {}
static void Dummy<T>() {}
```

## 默认值

使用泛型时，可能出现的一个问题是如何为类型参数分配默认值，因为该值取决于类型。解决方案是使用 `default` 关键字，后跟用括号括起来的类型参数。无论使用哪种类型参数，此表达式都将返回默认值。

```
static void Reset<T>(ref T a)
{
  a = default(T);
}
```

## 泛型类

泛型类允许类成员使用类型参数。它们的定义方式与泛型方法相同，即在类名后添加一个类型参数。

```
class Point<T>
{
  public T x, y;
}
```

要实例化泛型类的对象，使用标准表示法，但需要在两个类名之后指定类型参数。请注意，与泛型方法不同，泛型类必须始终显式指定类型参数才能实例化。

```
Point<short> p = new Point<short>();
```

### 泛型类继承

泛型类的继承机制略有不同。首先，泛型类可以继承自非泛型类（也称为具体类）。其次，它可以继承自另一个已指定类型参数的泛型类，即所谓的封闭构造基类。最后，它可以继承自一个开放构造基类，即类型参数未指定的泛型类。

```
class BaseConcrete  {}
class BaseGeneric<T>{}
class Gen1<T> : BaseConcrete    {} // 具体类
class Gen2<T> : BaseGeneric<int>{} // 封闭构造
class Gen3<T> : BaseGeneric<T>  {} // 开放构造
```

继承自开放构造基类的泛型类必须定义基类的所有类型参数，即使派生类本身不需要这些参数。这是因为在实例化子类时，只有子类的类型参数可以被传递。

```
class BaseMultiple<T, U, V> {}
class Gen4<T, U> : BaseMultiple<T, U, int> {}
```

这也意味着非泛型类只能继承自封闭构造基类，而不能继承自开放构造基类，因为非泛型类在实例化时无法指定任何类型参数。

```
class Con1 : BaseGeneric<int> {} // 正确
class Con2 : BaseGeneric<T> {}   // 错误
```

## 泛型接口

使用类型参数声明的接口即为泛型接口。泛型接口与常规接口具有相同的两个目的：要么用于公开将被其他类使用的类成员，要么用于强制类实现特定功能。实现泛型接口时，必须指定类型参数。泛型接口可以由泛型类和非泛型类共同实现。

```
// 泛型功能接口
interface IGenericCollection<T>
{
  void store(T t);
}

// 实现泛型接口的非泛型类
class Box : IGenericCollection<int>
{
  public int myBox;
  public void store(int i) { myBox = i; }
}

// 实现泛型接口的泛型类
class GenericBox<T> : IGenericCollection<T>
{
  public T myBox;
  public void store(T t) { myBox = t; }
}
```

## 泛型委托

可以使用类型参数定义委托。例如，下面的泛型委托使用其类型参数来指定可引用方法的参数。通过此委托类型，可以创建委托对象，该对象可以引用任何接受单个参数（无论其类型如何）的 void 方法。

```
class MyClass
{
  public delegate void MyDelegate<T>(T arg);
  public void Print(string s)
  {
    System.Console.Write(s);
  }
  static void Main()
  {
    MyDelegate<string> d = Print;
  }
}
```

## 泛型事件

泛型委托可用于定义泛型事件。例如，与其使用事件发送者为 `Object` 类型的典型设计模式，不如使用类型参数来指定发送者的实际类型。这将使参数成为强类型，从而允许编译器强制对该参数使用正确的类型。

```
delegate void MyDelegate<T, U>(T sender, U eventArgs);
event MyDelegate<MyClass, System.EventArgs> myEvent;
```

## 泛型与 Object

通常，应避免使用 `Object` 类型作为通用容器。.NET 类库中存在 `ArrayList` 等 `Object` 容器的原因，是因为泛型直到 C# 2.0 才被引入。与 `Object` 类型相比，泛型不仅能在编译时确保类型安全，还能消除将值类型装箱和拆箱到 `Object` 容器中带来的性能开销。

```
// Object 容器类
class MyBox { public object o; }

// 泛型容器类
class MyBox<T> { public T o; }

class MyClass
{
  static void Main()
  {
    // .NET Object 容器
    System.Collections.ArrayList a;
    // .NET 泛型容器（推荐）
    System.Collections.Generic.List<int> b;
  }
}
```

## 约束

在定义泛型类或方法时，可以对实例化该类或方法时可能使用的类型参数种类应用编译时强制限制。这些限制称为约束，并使用 `where` 关键字指定。总共有六种约束。

首先，可以使用 `struct` 关键字将类型参数限制为值类型。

```
class C<T> where T : struct {} // 值类型
```

其次，可以使用 `class` 关键字将类型参数限制为引用类型。

```
class D<T> where T : class {}  // 引用类型
```

第三，约束可以是类名。这将把类型限制为该类或其派生类之一。

# C# 泛型约束

```csharp
class B {}
class E<T> where T : B {}      // 是基类或派生自基类
```

第四，可以将类型限制为是另一个类型参数或派生自该类型参数。

```csharp
class F<T, U> where T : U {}   // 是 U 或派生自 U
```

第五种约束是指定一个接口。这将把类型参数限制为仅实现指定接口或本身就是接口类型的那些类型。

```csharp
interface I {}
class G<T> where T : I {}      // 是接口或实现接口
```

最后，可以将类型参数限制为仅具有公共无参构造函数的那些类型。

```csharp
class H<T> where T : new() {}  // 无参构造函数
```

## 多重约束

可以通过在逗号分隔的列表中指定多个约束来应用于一个类型参数。此外，要约束多个类型参数，可以添加额外的 `where` 子句。请注意，如果使用了 `class` 或 `struct` 约束，它必须出现在列表的第一位。此外，如果使用了无参构造函数约束，它必须是列表中的最后一个。

```csharp
class J<T, U>
  where T : class, I
  where U : I, new() {}
```

## 为何使用约束

除了将泛型方法或类的使用限制为仅特定参数类型之外，应用约束的另一个原因是增加约束类型所支持的允许操作和方法调用的数量。未约束的类型可能只能使用 `System.Object` 方法。然而，通过应用基类约束，该基类的可访问成员也变得可用。

```csharp
class Person
{
  public string name;
}

class PersonNameBox<T> where T : Person
{
  public string box;
  public void StorePersonName(T a)
  {
    box = a.name;
  }
}
```

下面的另一个示例使用了无参构造函数约束。此约束允许实例化类型参数的新对象。

```csharp
class MyClass<T> where T : new() {}
```

请注意，如果一个类对其类型参数有约束，并且该类的子类有一个受基类约束的类型参数，则该约束也必须应用于子类的类型参数。

```csharp
class MyChild<T> : MyClass<T>
  where T : MyClass<T>, new() {}
```