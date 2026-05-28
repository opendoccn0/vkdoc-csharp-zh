# 10. 类

类是用于创建对象的模板。类由成员组成，其中最主要的两个成员是字段和方法。字段是保存对象状态的变量，而方法则定义了对象能执行的操作。

```
class MyRectangle
{
int x, y;
int GetArea() { return x * y; }
}
```

## 对象创建

要从定义类的外部使用类的实例成员，必须首先创建该类的一个对象。这通过使用 `new` 关键字来完成，它会在系统内存中创建一个新对象。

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

对象也被称为实例。该对象将包含自己的一组字段，这些字段保存的值与该类其他实例的值不同。

## 访问对象成员

除了创建对象之外，需要在类定义中将那些希望可访问的成员声明为 `public`。

```
class MyRectangle
{
// 使成员对类的实例可访问
public int x, y;
public int GetArea() { return x * y; }
}
```

成员访问运算符（`.`）用于对象名称之后，以引用其可访问的成员。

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

类可以拥有构造函数。这是一种用于实例化（构造）对象的特殊方法。它总是与类同名，并且没有返回类型，因为它隐式地返回该类的一个新实例。为了能从另一个类访问，需要使用 `public` 访问修饰符进行声明。

```
public MyRectangle() { x = 10; y = 5; }
```

当创建该类的新实例时，构造函数方法会被调用，在此示例中，它会将字段设置为指定的初始值。

```
static void Main()
{
MyRectangle r = new MyRectangle(); // 调用构造函数
}
```

构造函数可以像任何其他方法一样拥有参数列表。如下例所示，这可用于使字段的初始值依赖于创建对象时传递的参数。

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

## This 关键字

在构造函数以及属于该对象的其他方法内部，可以使用一个名为 `this` 的特殊关键字。此关键字是对当前类实例的引用。例如，假设构造函数的参数与相应字段同名。那么，即使字段被参数遮蔽，仍然可以通过使用 `this` 关键字来访问这些字段。

```
class MyRectangle
{
public int x, y;
public MyRectangle(int x, int y)
{
this.x = x; // 将字段 x 设置为参数 x 的值
this.y = y;
}
}
```

## 构造函数重载

为了支持不同的参数列表，可以对构造函数进行重载。在下一个示例中，如果类在实例化时没有任何参数，字段将被赋予默认值。如果有一个参数，两个字段都将被设置为该指定值；如果有两个参数，每个字段将被赋予各自的值。尝试使用错误数量的参数或错误的数据类型创建对象将导致编译时错误，这与任何其他方法一样。

```
class MyRectangle
{
public int x, y;
public MyRectangle() { x = 10; y = 5; }
public MyRectangle(int a) { x = a; y = a; }
public MyRectangle(int a, int b) { x = a; y = b; }
}
```

## 构造函数链

`this` 关键字也可以用于从一个构造函数调用另一个构造函数。这被称为构造函数链，可以实现更高的代码复用。请注意，该关键字以方法调用的形式出现在构造函数体之前、冒号之后。

```
class MyRectangle
{
public int x, y;
public MyRectangle() : this(10,5) {}
public MyRectangle(int a) : this(a,a) {}
public MyRectangle(int a, int b) { x = a; y = b; }
}
```

## 字段初始值

如果类中有需要赋予初始值的字段（如前面的示例所示），可以在声明字段的同时直接进行初始化。这可以使代码更简洁一些。初始值将在对象创建时、构造函数被调用之前被赋值。

```
class MyRectangle
{
public int x = 10, y = 20;
}
```

这种类型的赋值称为字段初始值设定项。这样的赋值不能引用另一个实例字段。

## 默认构造函数

即使没有定义任何构造函数，也可以创建类。这是因为编译器会自动为这样的类添加一个默认的无参数构造函数。默认构造函数会实例化对象，并将每个字段设置为其默认值。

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

## 对象初始值设定项

从 C# 3.0 开始，在创建对象时，可以在实例化语句中初始化对象的公共字段。此时需要添加一个代码块，其中包含一个以逗号分隔的字段赋值列表。这个对象初始值设定项块将在构造函数被调用之后进行处理。

```
class MyRectangle
{
public int x, y;
}
class MyClass
{
static void Main()
{
// 使用对象初始值设定项
MyRectangle r = new MyRectangle() { x = 10, y = 5 };
}
}
```

如果构造函数没有参数，可以省略括号。

```
MyRectangle r = new MyRectangle { x = 10, y = 5 };
```

## 分部类

通过使用 `partial` 类型修饰符，可以将一个类定义拆分到多个独立的源文件中。这些分部类将由编译器合并成最终的类。分部类的所有部分都必须包含 `partial` 关键字，并共享相同的访问级别。

```
// File1.cs
public partial class MyPartialClass {}
// File2.cs
public partial class MyPartialClass {}
```

将类拆分到多个源文件的主要用途是当类的某部分由自动生成时。例如，Visual Studio 的图形用户界面构建器使用此功能将自动生成的代码与用户定义的代码分离。分部类还可以让多个程序员更容易地同时处理同一个类。

## 垃圾回收器

.NET Framework 有一个垃圾回收器，它会定期释放不再可访问的对象所占用的内存。这使程序员从通常繁琐且容易出错的手动内存管理任务中解放出来。当对象不再有任何引用时，它就有资格被销毁。例如，当局部对象变量超出作用域时就会发生这种情况。请记住，在 C# 中不能显式释放对象。

```
static void Main()
{
if (true) {
string s = "";
}
// 字符串对象 s 在此处变得不可访问，并将被销毁
}
```

## 析构函数

除了构造函数，类也可以有析构函数。析构函数用于释放对象分配的任何非托管资源。它在对象被销毁前自动调用，且不能被显式调用。析构函数的名称与类名相同，但前面有一个波浪号（`~`）。一个类只能有一个析构函数，且它不接受任何参数，也不返回任何值。

```
class MyComponent
{
public System.ComponentModel.Component comp;
public MyComponent()
{
comp = new System.ComponentModel.Component();
}
// 析构函数
~MyComponent()
{
comp.Dispose();
}
}
```

通常，.NET Framework 垃圾回收器会自动管理对象内存的分配和释放。但是，当类使用非托管资源（如文件、网络连接和用户界面组件）时，应在不再需要这些资源时使用析构函数来释放它们。

## Null 关键字

`null` 关键字用于表示空引用，即不引用任何对象的引用。它只能赋值给引用类型的变量，而不能赋值给值类型变量。

```
string s = null;
```

尝试访问引用 `null` 的对象的成员将导致异常，因为没有有效的实例可供解引用。

```
int length = s.Length; // 错误：NullReferenceException
```

为了安全地访问可能为 null 的对象的实例成员，应首先检查空引用。例如，可以使用等于运算符（`==`）进行此检查。

```csharp
class MyApp
{
    public string s; // 默认为 null
    static void Main()
    {
        MyApp o = new MyApp();
        if (o.s == null) { o.s = ""; } // 创建一个有效对象（空字符串）
        int length = o.s.Length; // 0
    }
}
```

另一种选择是使用三元运算符，在遇到 null 字符串时分配一个合适的值。

```csharp
string s = null;
int length = (s != null) ? s.Length : 0; // 0
```

## 可为空类型

通过在其基础类型后附加问号（`?`），可以使值类型在其正常值范围之外还能持有 `null` 值。这称为可为空类型，它允许简单类型以及其他 `struct` 类型表示一个未定义的值。例如，`bool?` 是一个可为空类型，可以持有值 `true`、`false` 和 `null`。

```csharp
bool? b = null; // 可为空的 bool 类型
```

## Null 合并运算符

null 合并运算符（`??`）在其左操作数不为 `null` 时返回该操作数，否则返回右操作数。此条件运算符提供了一种将可为空类型赋值给不可为空类型的简便语法。

```csharp
int? i = null;
int j = i ?? 0; // 0
```

不应将可为空类型的变量显式强制转换为不可为空类型。如果该变量的值为 `null`，这样做将导致运行时错误。

```csharp
int? i = null;
int j = (int)i; // 错误：可为空对象必须有一个值
```

## Null 条件运算符

在 C# 6.0 中，引入了 null 条件运算符（`?.`）。此运算符提供了一种在访问对象成员时执行 null 检查的简洁方式。它的工作方式类似于常规成员访问运算符（`.`），区别在于如果遇到空引用，则返回 null 值，而不会引发异常。

```csharp
string s = null;
int? length = s?.Length; // null
```

将此运算符与 null 合并运算符结合使用，可以在出现空引用时分配默认值。

```csharp
string s = null;
int length = s?.Length ?? 0; // 0
```

null 条件运算符的另一个用途是与数组一起使用。问号可以放在数组的方括号之前，如果数组未初始化，则表达式将计算为 `null`。请注意，这不会检查引用的数组索引是否越界。

```csharp
string[] s = null;
string s3 = s?[3]; // null
```

## 默认值

引用类型的默认值是 `null`。对于简单数据类型，默认值如下：数值类型为 `0`，char 类型为零的 Unicode 字符（`\0000`），`bool` 类型为 `false`。编译器会自动为字段分配默认值。但是，显式指定字段的默认值被认为是良好的编程习惯，因为它使代码更易于理解。对于局部变量，编译器不会设置默认值。相反，编译器会强制程序员为使用的任何局部变量赋值，以避免与使用未赋值变量相关的问题。

```csharp
class MyClass
{
    int x; // 字段被分配默认值 0
    void test()
    {
        int x; // 如果使用局部变量，则必须为其赋值
    }
}
```