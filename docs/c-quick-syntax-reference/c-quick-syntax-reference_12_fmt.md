# 类

类是用于创建对象的模板。它们由成员组成，其中最主要的两个是字段和方法。字段是保存对象状态的变量，而方法则定义了对象可以做什么。

```
class MyRectangle
{
  int x, y;
  int GetArea() { return x * y; }
}
```

## 对象创建

要从定义类的外部使用类的成员，必须首先创建该类的一个对象。这通过使用 `new` 关键字来完成，它将在系统内存中创建一个新对象。

```
class MyClass
{
  static void Main()
  {
    // 创建一个 MyRectangle 对象
    MyRectangle r = new MyRectangle();
  }
}
```

对象也称为实例。该对象将包含自己的一组字段，这些字段可以保存与该类其他实例不同的值。

### 访问对象成员

除了创建对象之外，类中需要被访问的成员必须在类定义中声明为 `public`。

```
class MyRectangle
{
  // 使成员对类的实例可访问
  public int x, y;
  public int GetArea() { return x * y; }
}
```

在对象名称后使用点运算符来引用其可访问的成员。

```
static void Main()
{
  MyRectangle r = new MyRectangle();
  r.x = 10;
  r.y = 5;
  int a = r.GetArea(); // 50
}
```

## 构造函数

类可以拥有一个构造函数。这是一种用于实例化（构造）对象的特殊方法。它总是与类同名，并且没有返回类型，因为它隐式地返回该类的一个新实例。为了能从其他类访问，它需要使用 `public` 访问修饰符进行声明。

```
public MyRectangle() { x = 10; y = 5; }
```

当创建类的新实例时，会调用构造函数方法，在上面的示例中，它将字段设置为指定的初始值。

```
static void Main()
{
  MyRectangle r = new MyRectangle();
}
```

构造函数可以像任何其他方法一样拥有参数列表。如下所示，这可用于使字段的初始值依赖于创建对象时传递的参数。

```
class MyRectangle
{
  public int x, y;
  public MyRectangle(int width, int height)
  {
    x = width; y = height;
  }
  static void Main()
  {
    MyRectangle r = new MyRectangle(20, 15);
  }
}
```

### This 关键字

在构造函数以及属于该对象的其他方法内部，可以使用一个名为 `this` 的特殊关键字。此关键字是对当前类实例的引用。例如，假设构造函数的参数与相应字段同名。那么，即使字段被参数遮蔽，仍然可以通过使用 `this` 关键字来访问它们。

```
class MyRectangle
{
  int x, y;
  public MyRectangle(int x, int y)
  {
    this.x = x; // 将字段 x 设置为参数 x
    this.y = y;
  }
}
```

## 构造函数重载

为了支持不同的参数列表，可以对构造函数进行重载。在下面的示例中，如果类在实例化时没有任何参数，字段将被赋予默认值。如果有一个参数，两个字段都将被设置为该指定值；如果有两个参数，每个字段将被赋予一个单独的值。尝试使用错误数量的参数或错误的数据类型创建对象将导致编译时错误，这与任何其他方法一样。

```
public MyRectangle()
{
  x = 10; y = 5;
}
public MyRectangle(int a)
{
  x = a; y = a;
}
public MyRectangle(int a, int b)
{
  x = a; y = b;
}
```

## 构造函数链

`this` 关键字也可以用于从一个构造函数调用另一个构造函数。这被称为构造函数链，它允许实现更高的代码复用。请注意，该关键字在构造函数体之前、冒号之后以方法调用的形式出现。

```
public MyRectangle()             : this(10,5) {}
public MyRectangle(int a)        : this(a,a)  {}
public MyRectangle(int a, int b) { x = a; y = b; }
```

## 初始字段值

如果类中有需要被赋予初始值的字段（例如上面第一个构造函数的情况），则可以在声明字段的同时直接进行初始化。这可以使代码更简洁一些。初始值将在对象创建时、构造函数被调用之前被赋值。

```
class MyRectangle
{
  int x = 10, y = 20;
}
```

这种类型的赋值称为字段初始化器。这样的赋值不能引用另一个实例字段。

## 默认构造函数

即使没有定义构造函数，也可以创建一个类。这是因为编译器会自动为这样的类添加一个默认的无参数构造函数。默认构造函数将实例化对象并将每个字段设置为其默认值。

```
class MyRectangle {}
class MyApp
{
  static void Main()
  {
    // 调用默认构造函数
    MyRectangle r = new MyRectangle();
  }
}
```

## 对象初始化器

从 C# 3.0 开始，在创建对象时，可以在实例化语句中初始化对象的公共字段。然后添加一个代码块，其中包含一个逗号分隔的字段赋值列表。对象初始化器块将在构造函数被调用之后进行处理。

```
class MyRectangle
{
  public int x, y;
}
class MyClass
{
  static void Main()
  {
    // 对象初始化器
    MyRectangle r = new MyRectangle() { x = 10, y = 5 };
  }
}
```

如果构造函数没有参数，则可以省略括号。

```
MyRectangle r = new MyRectangle { x = 10, y = 5 };
```

## 分部类

通过使用 `partial` 类型修饰符，可以将一个类定义拆分到多个源文件中。这些分部类将由编译器合并成最终的类。分部类的所有部分都必须包含 `partial` 关键字并共享相同的访问级别。

```
// File1.cs
public partial class MyPartialClass {}
// File2.cs
public partial class MyPartialClass {}
```

将类拆分到多个源文件主要适用于类的部分代码是自动生成的情况。例如，Visual Studio 的图形用户界面构建器使用此功能将自动生成的代码与手动编写的代码分开。分部类还可以使多个程序员更容易同时处理同一个类。

## 垃圾回收器

.NET Framework 有一个垃圾回收器，它会定期释放那些不再可访问的对象所占用的内存。这使程序员从通常繁琐且容易出错的手动内存管理任务中解放出来。当一个对象不再有任何引用时，它就符合被销毁的条件。例如，当局部对象变量超出作用域时就会发生这种情况。在 C# 中，不能显式地释放对象。

## 析构函数

除了构造函数之外，类还可以拥有一个析构函数。析构函数用于释放对象分配的任何非托管资源。它在对象被销毁之前自动调用，并且不能被显式调用。析构函数的名称与类名相同，但前面有一个波浪号（`∼`）。一个类只能有一个析构函数，它不接受任何参数，也不返回任何值。

```
class MyComponent
{
  public System.ComponentModel.Component comp;
  public MyComponent()
  {
    comp = new System.ComponentModel.Component();
  }
  // 析构函数
  ∼MyComponent()
  {
    comp.Dispose();
  }
}
```

通常，.NET Framework 垃圾回收器会自动管理对象内存的分配和释放。但是，当类使用非托管资源（例如文件、网络连接和用户界面组件）时，应该使用析构函数在不再需要这些资源时释放它们。

### Null 关键字

`null` 关键字用于表示空引用，即不引用任何对象的引用。它只能分配给引用类型的变量，而不能分配给值类型的变量。可以使用等于运算符（`==`）来测试对象是否为空。

```
String s = null;
if (s == null) s = new String();
```

## 可为空类型

通过在其基础类型后附加一个问号（`?`），可以使值类型除了其正常取值范围外，还能持有 `null` 值。这被称为可为空类型，它允许简单类型以及其他结构类型表示一个未定义的值。例如，`bool?` 是一个可为空类型，它可以持有值 `true`、`false` 和 `null`。

```
bool? b = null;
```

## 空合并运算符

空合并运算符（`??`）会在左操作数不为 `null` 时返回该操作数，否则返回右操作数。这个条件运算符提供了一种简洁的语法，用于将可为 `null` 的类型赋值给不可为 `null` 的类型。

```
int? i = null;
int j = i ?? 0; // 0
```

不应将可为 `null` 类型的变量显式强制转换为不可为 `null` 的类型。如果该变量的值为 `null`，这样做将导致运行时错误。

```
int j = (int)i; // 运行时错误
```

## 默认值

引用类型的默认值是 `null`。对于简单数据类型，默认值如下：数值类型为 `0`，`char` 类型为零的 Unicode 字符（`\0000`），`bool` 类型为 `false`。编译器会自动为字段分配默认值。然而，显式指定字段的默认值被认为是良好的编程习惯，因为这能使代码更易于理解。对于局部变量，编译器不会设置默认值。相反，编译器会强制程序员为所有使用的局部变量赋值，以避免与使用未赋值变量相关的问题。

```csharp
class MyApp
{
  int x;   // 字段被分配默认值 0
  int dummy()
  {
    int x; // 如果使用局部变量，则必须为其赋值
  }
}
```