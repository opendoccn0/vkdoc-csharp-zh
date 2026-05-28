# 继承

继承允许一个类获取另一个类的成员。在以下示例中，类 `Square` 继承自 `Rectangle`，通过冒号指定。`Rectangle` 成为 `Square` 的基类，而 `Square` 又成为 `Rectangle` 的派生类。除了自己的成员之外，`Square` 还获得了 `Rectangle` 中所有可访问的成员，但任何构造函数或析构函数除外。

```
// 基类（父类）
class Rectangle
{
    public int x = 10, y = 10;
    public int GetArea() { return x * y; }
}
// 派生类（子类）
class Square : Rectangle {}
```

## Object 类

在 C# 中，一个类只能继承自一个基类。如果未指定基类，该类将隐式继承自 `System.Object`。因此，它是所有其他类的根类。

```
class Rectangle : System.Object {}
```

C# 拥有统一的类型系统，所有数据类型都直接或间接继承自 `Object`。这不仅适用于类，也适用于其他数据类型，例如数组和简单类型。例如，`int` 关键字只是 `System.Int32` 结构类型的别名。同样，`object` 是 `System.Object` 类的别名。

```
System.Object o = new object();
```

由于所有类型都继承自 `Object`，因此它们共享一组通用的方法。其中一个方法是 `ToString`，它返回当前对象的字符串表示形式。该方法通常返回类型的名称，这对于调试目的非常有用。

```
System.Console.WriteLine( o.ToString() ); // "System.Object"
```

### 向下转换和向上转换

从概念上讲，派生类是其基类的特化。这意味着 `Square` 既是 `Rectangle` 的一种，也是 `Object` 的一种，因此它可以在任何需要 `Rectangle` 或 `Object` 的地方使用。如果创建了 `Square` 的实例，它可以向上转换为 `Rectangle`，因为派生类包含了基类中的所有内容。

```
Square s = new Square();
Rectangle r = s; // 向上转换
```

该对象现在被视为 `Rectangle`，因此只能访问 `Rectangle` 的成员。当该对象向下转换回 `Square` 时，`Square` 类特有的所有内容仍将保留。这是因为 `Rectangle` 只是包含了 `Square`；它并没有以任何方式改变 `Square` 对象。

```
Square s2 = (Square)r; // 向下转换
```

向下转换必须显式进行，因为不允许将实际的 `Rectangle` 向下转换为 `Square`。

```
Rectangle r2 = new Rectangle();
Square s3 = (Square)r2; // 错误
```

### 装箱

C# 的统一类型系统允许将值类型的变量隐式转换为 `Object` 类的引用类型。此操作称为装箱，一旦值被复制到对象中，它就被视为引用类型。

```
int myInt = 5;
object myObj = myInt; // 装箱
```

### 拆箱

与装箱相反的操作是拆箱。这将已装箱的值转换回其值类型的变量。拆箱操作必须显式进行。如果对象未拆箱为正确的类型，将发生运行时错误。

```
myInt = (int)myObj; // 拆箱
```

### Is 和 As 关键字

有两个运算符可用于在转换对象时避免异常：`is` 和 `as`。首先，如果左侧对象可以转换为右侧类型而不会引发异常，则 `is` 运算符返回 `true`。

```
Rectangle q = new Square();
if (q is Square) { Square o = q; } // 条件为真
```

用于避免对象转换异常的第二个运算符是 `as` 运算符。此运算符提供了编写显式转换的另一种方式，区别在于如果转换失败，引用将被设置为 `null`。

```
Rectangle r = new Rectangle();
Square o = r as Square; // 无效转换，返回 null
```

使用 `as` 运算符时，无法区分 `null` 值和错误类型。此外，此运算符仅适用于引用类型变量。模式匹配提供了一种克服这些限制的方法。

### 模式匹配

C# 7.0 引入了模式匹配，它扩展了 `is` 运算符的用途，既可以测试变量的类型，又可以在验证后将其分配给该类型的新变量。这提供了一种在类型之间安全转换变量的新方法，并且还通过以下更便捷的语法在很大程度上取代了 `as` 运算符的使用。

```
Rectangle q = new Square();
if (q is Square mySquare) { /* 在此处使用 mySquare */ }
```

当在 `if` 语句中引入像 `mySquare` 这样的模式变量时，它也会在封闭块的作用域内可用。因此，即使在 `if` 语句结束后，该变量也可以使用。对于其他条件或循环语句，情况并非如此。

```
object obj = "Hello";
if (!(obj is string text)) {
return; } // 如果 obj 不是字符串则退出
}
System.Console.WriteLine(text); // "Hello"
```

扩展后的 `is` 表达式不仅适用于引用类型，也适用于值类型。除了类型之外，任何常量也可以使用，如下例所示。

```
class MyApp
{
void Test(object o)
{
if (o is 5)
System.Console.WriteLine("5");
else if (o is int i)
System.Console.WriteLine("int:" + i);
else if (o is null)
System.Console.WriteLine("null");
}
static void Main()
{
MyApp c = new MyApp();
c.Test(5); // "5"
c.Test(1); // "int:1"
c.Test(null); // "null"
}
}
```

模式匹配不仅适用于 `if` 语句，也适用于 `switch` 语句，但语法略有不同。要匹配的类型和要分配的任何变量都放在 `case` 关键字之后。前面的示例方法可以重写如下。

```
void Test(object o)
{
switch(o)
{
case 5:
System.Console.WriteLine("5"); break;
case int i:
System.Console.WriteLine("int:" + i); break;
case null:
System.Console.WriteLine("null"); break;
}
}
```

请注意，在执行模式匹配时，`case` 表达式的顺序很重要。第一个匹配数字 `5` 的 case 必须出现在更通用的 `int` case 之前，才能被匹配。

## 重定义成员

派生类中的成员可以重定义其基类中的成员。这可以对所有类型的继承成员进行，但最常用于为实例方法提供新的实现。要为方法提供新的实现，需要在子类中使用与基类中相同的签名来重定义该方法。签名包括方法的名称、参数和返回类型。

```
class Rectangle
{
public int x = 1, y = 10;
public int GetArea() { return x * y; }
}
class Square : Rectangle
{
public int GetArea() { return 2 * x; }
}
```

### 隐藏成员

必须指定该方法是打算隐藏还是重写继承的方法。默认情况下，新方法会隐藏它，但编译器会发出警告，要求显式指定该行为。

要消除警告，需要使用 `new` 修饰符。这指定了意图是隐藏继承的方法并用新的实现替换它。

```
class Square : Rectangle
{
public new int GetArea() { return 2 * x; }
}
```

### 重写成员

在可以重写方法之前，必须先将 `virtual` 修饰符添加到基类的方法中。此修饰符允许在派生类中重写该方法。

```
class Rectangle
{
public int x = 1, y = 10;
public virtual int GetArea() { return x * y; }
}
```

然后可以使用 `override` 修饰符来更改继承方法的实现。

```
class Square : Rectangle
{
public override int GetArea() { return 2 * x; }
}
```

### 隐藏与重写

# override 和 new 关键字

`override` 和 `new` 之间的区别在 `Square` 向上转换为 `Rectangle` 时体现出来。如果使用 `new` 修饰符重定义方法，则允许访问在 `Rectangle` 中定义的先前隐藏的方法。另一方面，如果使用 `override` 修饰符重定义方法，则向上转换仍将调用在 `Square` 中定义的版本。简而言之，`new` 修饰符在类层次结构中向下重定义方法，而 `override` 修饰符在层次结构中向上和向下都重定义方法。

## Sealed 关键字

若要阻止一个被重写的方法在继承自派生类的类中被进一步重写，可以将该方法声明为 `sealed`，以抵消 `virtual` 修饰符的作用。

```
class MyClass
{
    public sealed override int NonOverridable() {}
}
```

类也可以被声明为 `sealed`，以防止任何类继承它。

```
sealed class NonInheritable {}
```

## Base 关键字

有一种方法可以访问父类的方法，即使它已被重新定义。这可以通过使用 `base` 关键字来引用基类实例来实现。无论方法是隐藏还是重写，都可以通过使用此关键字来访问它。

```
class Triangle : Rectangle
{
    public override GetArea() { return base.GetArea()/2; }
}
```

`base` 关键字也可以用于从派生类构造函数中调用基类构造函数。此时，该关键字在构造函数体之前作为方法调用使用，并以冒号为前缀。

```
class Rectangle
{
    public int x = 1, y = 10;
    public Rectangle(int a, int b) { x = a; y = b; }
}
class Square : Rectangle
{
    public Square(int a) : base(a,a) {}
}
```

当派生类构造函数没有显式调用基类构造函数时，编译器会自动插入一个对无参数基类构造函数的调用，以确保基类被正确构造。

```
class Square : Rectangle
{
    public Square(int a) {} // 隐式添加了 : base()
}
```

请注意，如果基类定义了一个非无参数的构造函数，编译器将不会创建默认的无参数构造函数。因此，在派生类中定义一个构造函数，而没有显式调用已定义的基类构造函数，将导致编译时错误。

```
class Base { public Base(int a) {} }
class Derived : Base {} // 编译时错误
```