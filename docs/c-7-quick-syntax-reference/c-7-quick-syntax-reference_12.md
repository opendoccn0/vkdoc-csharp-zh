# 继承

继承允许一个类获取另一个类的成员。在以下示例中，`Square` 类通过冒号指定继承自 `Rectangle`。`Rectangle` 成为 `Square` 的基类，而 `Square` 成为 `Rectangle` 的派生类。除了自己的成员外，`Square` 还获得了 `Rectangle` 中所有可访问的成员，但构造函数或析构函数除外。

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

C# 中的类只能继承自一个基类。如果未指定基类，则该类将隐式继承自 `System.Object`。因此，这是所有其他类的根类。

```
class Rectangle : System.Object {}
```

C# 拥有统一的类型系统，所有数据类型都直接或间接继承自 `Object`。这不仅适用于类，也适用于其他数据类型，例如数组和简单类型。例如，`int` 关键字只是 `System.Int32` 结构类型的别名。同样，`object` 是 `System.Object` 类的别名。

```
System.Object o = new object();
```

因为所有类型都继承自 `Object`，所以它们共享一组通用的方法。其中一个方法是 `ToString`，它返回当前对象的字符串表示形式。该方法通常返回类型的名称，这对于调试目的很有用。

```
System.Console.WriteLine( o.ToString() ); // "System.Object"
```



## 向下转换与向上转换

从概念上讲，派生类是其基类的一种特化。这意味着 `Square` 既是 `Rectangle` 的一种，也是 `Object` 的一种，因此它可以在任何需要 `Rectangle` 或 `Object` 的地方使用。如果创建了一个 `Square` 实例，它可以向上转换为 `Rectangle`，因为派生类包含了基类中的所有内容。

```
Square s = new Square();
Rectangle r = s; // 向上转换
```

该对象现在被视为一个 `Rectangle`，因此只能访问 `Rectangle` 的成员。当该对象向下转换回 `Square` 时，所有 `Square` 类特有的内容仍将保留。这是因为 `Rectangle` 只是包含了 `Square`；它并没有以任何方式改变 `Square` 对象。

```
Square s2 = (Square)r; // 向下转换
```

向下转换必须显式进行，因为将一个实际的 `Rectangle` 向下转换为 `Square` 是不允许的。

```
Rectangle r2 = new Rectangle();
Square s3 = (Square)r2; // 错误
```

## `is` 和 `as` 关键字

有两个运算符可用于在转换对象时避免异常：`is` 和 `as`。首先，如果左侧对象可以转换为右侧类型而不会引发异常，则 `is` 运算符返回 `true`。

```
Rectangle q = new Square();
if (q is Square) { Square o = q; } // 条件为真
```

用于避免对象转换异常的第二个运算符是 `as` 运算符。该运算符提供了编写显式转换的另一种方式，区别在于如果转换失败，引用将被设置为 `null`。

```
Rectangle r = new Rectangle();
Square o = r as Square; // 无效转换，返回 null
```

使用 `as` 运算符时，无法区分 `null` 值和错误类型。此外，此运算符仅适用于引用类型变量。模式匹配提供了一种克服这些限制的方法。

## 模式匹配

C# 7.0 引入了模式匹配，它扩展了 `is` 运算符的用途，既可以测试变量的类型，也可以在验证后将其分配给该类型的新变量。这提供了一种在类型之间安全转换变量的新方法，并且还通过以下更便捷的语法在很大程度上取代了 `as` 运算符的使用。

```
Rectangle q = new Square();
if (q is Square mySquare) { /* 在此处使用 mySquare */ }
```

当在 `if` 语句中引入像 `mySquare` 这样的模式变量时，它也会在封闭块的作用域内可用。因此，即使在 `if` 语句结束后，该变量也可以使用。其他条件或循环语句则不是这种情况。

```
object obj = "Hello";
if (!(obj is string text)) { return; } // 如果 obj 不是字符串则退出
System.Console.WriteLine(text); // "Hello"
```

扩展后的 `is` 表达式不仅适用于引用类型，也适用于值类型。除了类型之外，任何常量也可以使用，如下例所示。

```
class MyApp
{
void Test(object o)
{
if (o is 5) System.Console.WriteLine("5");
else if (o is int i) System.Console.WriteLine("int:" + i);
else if (o is null) System.Console.WriteLine("null");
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

模式匹配不仅适用于 `if` 语句，也适用于 `switch` 语句，但语法略有不同。要匹配的类型和要分配的任何变量放在 `case` 关键字之后。前面的示例方法可以重写如下。

```
void Test(object o)
{
switch(o)
{
case 5: System.Console.WriteLine("5"); break;
case int i: System.Console.WriteLine("int:" + i); break;
case null: System.Console.WriteLine("null"); break;
}
}
```

请注意，在执行模式匹配时，`case` 表达式的顺序很重要。第一个匹配数字 `5` 的 case 必须出现在更通用的 `int` case 之前才能被匹配。

## 装箱

C# 的统一类型系统允许将值类型的变量隐式转换为 `Object` 类的引用类型。此操作称为装箱，一旦值被复制到对象中，它就被视为引用类型。

```
int myInt = 5;
object myObj = myInt; // 装箱
```

## 拆箱

与装箱相反的是拆箱。这将装箱后的值转换回其值类型的变量。拆箱操作必须是显式的。如果对象没有拆箱为正确的类型，将会发生运行时错误。

```
myInt = (int)myObj; // 拆箱
```

