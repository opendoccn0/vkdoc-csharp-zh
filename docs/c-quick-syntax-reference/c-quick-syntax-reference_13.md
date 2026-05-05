# 11. 继承

摘要

继承允许一个类获取另一个类的成员。在下面的示例中，类 `Square` 继承自 `Rectangle`，通过冒号指定。`Rectangle` 成为 `Square` 的基类，而 `Square` 则成为 `Rectangle` 的派生类。除了自身的成员外，`Square` 还获得了 `Rectangle` 中所有可访问的成员，但构造函数和析构函数除外。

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

C# 中的类只能继承自一个基类。如果未指定基类，该类将隐式继承自 `System.Object`。因此，它是所有其他类的根类。

```
class Rectangle : System.Object {}
```

C# 拥有统一的类型系统，所有数据类型都直接或间接继承自 `Object`。这不仅适用于类，也适用于其他数据类型，例如数组和简单类型。例如，`int` 关键字只是 `System.Int32` 结构类型的别名。同样，`object` 是 `System.Object` 类的别名。

```
System.Object o = new object();
```

由于所有类型都继承自 `Object`，因此它们共享一组通用的方法。其中一个方法是 `ToString`，它返回当前对象的字符串表示形式。

```
System.Console.Write( o.ToString() ); // System.Object
```

## 向下转换和向上转换

从概念上讲，派生类是基类的特化。这意味着 `Square` 既是 `Rectangle` 的一种，也是 `Object` 的一种，因此可以在任何需要 `Rectangle` 或 `Object` 的地方使用。如果创建了 `Square` 的实例，它可以向上转换为 `Rectangle`，因为派生类包含了基类中的所有内容。

```
Square s = new Square();
Rectangle r = s;
```

该对象现在被视为 `Rectangle`，因此只能访问 `Rectangle` 的成员。当该对象向下转换回 `Square` 时，`Square` 类特有的所有内容仍将保留。这是因为 `Rectangle` 只是包含了 `Square`，并没有以任何方式改变 `Square` 对象。

```
Square s2 = (Square)r;
```

向下转换必须显式进行，因为不允许将实际的 `Rectangle` 向下转换为 `Square`。

```
Rectangle r2 = new Rectangle();
Square s3 = (Square)r2; // 错误
```

### Is 关键字

有两个运算符可用于避免在转换对象时出现异常。首先是 `is` 运算符，如果左侧对象可以转换为右侧类型而不会引发异常，则返回 true。

```
Rectangle q = new Square();
if (q is Square) { Square o = q; } // 条件为真
```

### As 关键字

第二个用于避免对象转换异常的运算符是 `as` 运算符。该运算符提供了编写显式转换的另一种方式，区别在于如果转换失败，引用将被设置为 null。

```
Rectangle r = new Rectangle();
Square o = r as Square; // 无效转换，返回 null
```

## 装箱

C# 的统一类型系统允许将值类型的变量隐式转换为 `Object` 类的引用类型。此操作称为装箱，一旦值被复制到对象中，它就被视为引用类型。

```
int myInt = 5;
object myObj = myInt; // 装箱
```

## 拆箱

与装箱相反的是拆箱。这将装箱后的值转换回其值类型的变量。拆箱操作必须显式进行，因为如果对象未拆箱为正确的类型，将发生运行时错误。

```
myInt = (int)myObj; // 拆箱
```

