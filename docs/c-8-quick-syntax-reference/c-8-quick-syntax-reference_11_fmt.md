# 10. 类

`类`是用于创建对象的模板。它们由成员组成，其中最主要的两个是字段和方法。`字段`是保存对象状态的变量，而`方法`则定义了对象可以做什么。

```
class MyRectangle
{
int x, y;
int GetArea() { return x * y; }
}
```

## 对象创建

要从定义类的外部使用类的实例成员，必须首先创建该类的对象。这是通过使用 `new` 关键字完成的，它将在系统内存中创建一个新对象。

```
class MyClass
{
static void Main()
{
// 创建一个 MyRectangle 的对象
MyRectangle r = new MyRectangle();
}
}
```

对象也称为`实例`。该对象将包含自己的一组字段，这些字段保存的值与该类其他实例的值不同。

## 访问对象成员

除了创建对象之外，需要可访问的类成员必须在类定义中声明为 `public`。

```
class MyRectangle
{
// 使成员对类的实例可访问
public int x, y;
public int GetArea() { return x * y; }
}
```

成员访问运算符 (`.`) 用于对象名称之后，以引用其可访问的成员。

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

类可以拥有一个`构造函数`。这是一种用于实例化（构造）对象的特殊方法。它总是与类同名，并且没有返回类型，因为它隐式地返回该类的一个新实例。为了能够从其他类访问，需要使用 `public` 访问修饰符进行声明。

```
public MyRectangle() { x = 10; y = 5; }
```

当创建类的新实例时，会调用构造函数方法，在示例中，该方法将字段设置为指定的初始值。

```
static void Main()
{
MyRectangle r = new MyRectangle(); // 调用构造函数
}
```

构造函数可以像任何其他方法一样拥有参数列表。如下例所示，这可用于使字段的初始值取决于创建对象时传递的参数。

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

## this 关键字

在构造函数以及属于该对象的其他方法内部，可以使用一个名为 `this` 的特殊关键字。此关键字是对当前类实例的引用。例如，假设构造函数的参数与相应字段同名。那么，即使字段被参数遮蔽，仍然可以通过使用 `this` 关键字来访问它们。

```
class MyRectangle
{
public int x, y;
public MyRectangle(int x, int y)
{
this.x = x; // 将字段 x 设置为参数 x
this.y = y;
}
}
```

## 构造函数重载

为了支持不同的参数列表，构造函数可以被重载。在下一个示例中，如果类在没有任何参数的情况下被实例化，字段将被赋予默认值。使用一个参数时，两个字段都将被设置为指定的值；使用两个参数时，每个字段将被分配一个单独的值。尝试使用错误数量的参数或错误的数据类型创建对象将导致编译时错误，这与任何其他方法一样。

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

`this` 关键字也可以用于从一个构造函数调用另一个构造函数。这被称为构造函数链，允许实现更高的代码复用。请注意，该关键字在构造函数体之前、冒号之后以方法调用的形式出现。

```
class MyRectangle
{
public int x, y;
public MyRectangle() : this(10, 5) {}
public MyRectangle(int a) : this(a, a) {}
public MyRectangle(int a, int b) { x = a; y = b; }
}
```

## 初始字段值

如果类中有需要被赋予初始值的字段（如前面的示例所示），则可以在声明字段的同时直接进行初始化。这可以使代码更简洁一些。初始值将在创建对象时、构造函数被调用之前被赋值。

```
class MyRectangle
{
public int x = 10, y = 20;
}
```

这种类型的赋值称为`字段初始值设定项`。这样的赋值不能引用另一个实例字段。

## 默认构造函数

即使没有定义任何构造函数，也可以创建一个类。这是因为编译器会自动为这样的类添加一个默认的无参数构造函数。默认构造函数将实例化对象并将每个字段设置为其默认值。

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

从 C# 3.0 开始，在创建对象时，可以在实例化语句中初始化对象的公共字段。然后添加一个代码块，其中包含一个逗号分隔的字段赋值列表。这个对象初始值设定项块将在构造函数被调用之后进行处理。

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

如果构造函数没有参数，则可以省略括号。

```
MyRectangle r = new MyRectangle { x = 10, y = 5 };
```

## 分部类

通过使用 `partial` 类型修饰符，可以将一个类定义拆分到多个独立的源文件中。这些分部类将由编译器合并成最终的类。分部类的所有部分都必须包含 `partial` 关键字并共享相同的访问级别。

```
// File1.cs
public partial class MyPartialClass {}
// File2.cs
public partial class MyPartialClass {}
```

将类拆分到多个源文件主要适用于类的某部分是由自动生成的情况。例如，Visual Studio 的图形用户界面构建器使用此功能将自动生成的代码与用户定义的代码分开。分部类还可以使多个程序员更容易地同时处理同一个类。

## 垃圾回收器

.NET Framework 有一个垃圾回收器，它会定期释放不再可访问的对象所使用的内存。这使程序员从通常繁琐且容易出错的手动内存管理任务中解放出来。当一个对象不再有任何引用时，它就有资格被销毁。例如，当局部对象变量超出作用域时就会发生这种情况。请记住，在 C# 中不能显式地释放对象。

```
static void Main()
{
if (true) {
string s = "";
}
// 字符串对象 s 在此处变得不可访问
// 并将会被销毁
}
```

## 析构函数

除了构造函数之外，类还可以拥有一个析构函数。析构函数用于释放对象分配的任何非托管资源。它在对象被销毁之前自动调用，并且不能被显式调用。析构函数的名称与类名相同，但前面有一个波浪号（`~`）。一个类只能有一个析构函数，并且它不接受任何参数，也不返回任何值。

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

通常，.NET Framework 垃圾回收器会自动管理对象内存的分配和释放。但是，当一个类使用非托管资源（例如文件、网络连接和用户界面组件）时，应该使用析构函数在不再需要这些资源时释放它们。

## null 关键字

`null` 关键字用于表示空引用，即不引用任何对象的引用。它只能分配给引用类型的变量，而不能分配给值类型的变量。

```
string s = null;
```

尝试访问引用 null 的对象的成员将导致异常，因为没有有效的实例可供解引用。

```
int length = s.Length; // 错误：NullReferenceException
```

为了安全地访问可能为 `null` 的对象的实例成员，应首先检查空引用。例如，可以使用等于运算符（`==`）进行此检查。

```
class MyApp
{
    public string s; // 默认为 null
    static void Main()
    {
        MyApp o = new MyApp();
        if (o.s == null) {
            o.s = ""; // 创建一个有效的对象（空字符串）
        }
        int length = o.s.Length; // 0
    }
}
```

另一种选择是使用三元运算符，在遇到空字符串时分配一个合适的值。

```
string s = null;
int length = (s != null) ? s.Length : 0; // 0
```

## 可为空值类型

通过在值类型的底层类型后附加问号（`?`），可以使其除了正常取值范围外，还能持有 `null` 值。这被称为*可为空类型*，它允许简单类型以及其他 `struct` 类型表示未定义的值。例如，`bool?` 是一个可为空类型，可以持有 `true`、`false` 和 `null` 值。

```
bool? b = null; // 可为空布尔类型
```

## 可为空引用类型

在面向对象编程语言中，最常见的错误之一是对设置为 `null` 的变量进行解引用，这会导致空引用异常。为了帮助避免此问题，C# 8.0 引入了可为空引用类型和不可为空引用类型之间的区别。与可为空值类型类似，通过在类型后附加问号（`?`）来创建可为空引用类型。只有这样的引用类型才能被赋值为 `null`。

```
string? s1 = null; // 可为空引用类型
string s2 = ""; // 不可为空引用类型
```

此语言功能需要显式启用，因为启用后现有的引用类型将变为不可为空引用类型。要为整个项目启用它，请在解决方案资源管理器中右键单击项目项，然后从上下文菜单中选择“编辑项目文件”以打开 `.csproj` 项目文件。在此文件中，向 `PropertyGroup` 元素添加一个 `Nullable` 元素，并将其值设置为 `enable`，如下所示。

```
...
<Nullable>enable</Nullable>
...
```

或者，可以通过将 `#nullable enable` 指令添加到单个文件来仅为该文件启用此功能。启用后，任何对不可为空引用类型的 `null` 赋值都将触发编译警告。

```
#nullable enable
string a = null; // 警告
```

不可为空引用类型在解引用之前不需要进行空检查。

```
string b = ""; // 不可为空引用类型
int i = s.Length; // 无警告
```

在可能为 `null` 的上下文中尝试解引用可为空引用将导致编译器警告。需要进行空检查才能消除警告。

```
string? c = null;
//...
int j = c.Length; // 警告
if (c != null)
    int k = c.Length; // 无警告
```

可以使用 C# 8.0 中引入的空包容运算符（`!`）覆盖此行为。在编译器无法确定变量非空的情况下，当你确定可为空变量未设置为 `null` 时，可以使用此后缀运算符来抑制警告。

```
string? d = "Hello";
//...
int a = d.Length; // 潜在警告
int b = d!.Length; // 警告已抑制
```

## 空合并运算符

空合并运算符（`??`）在其左操作数不为 `null` 时返回该操作数，否则返回右操作数。此条件运算符为将可为空类型赋值给不可为空类型提供了一种简单的语法。

```
int? i = null;
int j = i ?? 0; // 0
```

不应将可为空类型的变量显式强制转换为不可为空类型。如果变量的值为 `null`，这样做将导致运行时错误。

```
int? i = null;
int j = (int)i; // 错误
```

C# 8.0 引入了空合并赋值运算符（`??=`），它将空合并运算符与赋值操作结合在一起。如果左侧操作数的计算结果为 `null`，则该运算符将右侧的值赋给左侧的操作数。

```
int? i = null;
i ??= 3; // 如果 i==null，则赋值 i=3
// 等同于 i = i ?? 3;
```

## 空条件运算符

在 C# 6.0 中，引入了空条件运算符（`?.`）。此运算符提供了一种在访问对象成员时执行空检查的简洁方法。它的工作方式类似于常规成员访问运算符（`.`），不同之处在于，如果遇到空引用，则返回 `null` 值而不是引发异常。

```
string s = null;
int? length = s?.Length; // null
```

将此运算符与空合并运算符结合使用，可以在出现空引用时分配默认值。

```
string s = null;
int length = s?.Length ?? 0; // 0
```

空条件运算符的另一个用途是与数组一起使用。问号可以放在数组的方括号之前，如果数组未初始化，则表达式将计算为 `null`。请注意，这不会检查引用的数组索引是否越界。

```
string[] s = null;
string s3 = s?[3]; // null
```

## 默认值

引用类型的默认值是 `null`。对于简单数据类型，默认值如下：数值类型变为 `0`，`char` 类型为零的 Unicode 字符（`\0000`），`bool` 为 `false`。编译器会自动为字段分配默认值。但是，显式指定字段的默认值被认为是良好的编程习惯，因为它使代码更易于理解。对于局部变量，编译器不会设置默认值。相反，编译器强制程序员为使用的任何局部变量赋值，以避免与使用未赋值变量相关的问题。

```
class MyClass
{
    int x; // 字段被分配默认值 0
    void test()
    {
        int x; // 如果使用，局部变量必须被赋值
    }
}
```

## 类型推断

从 C# 3.0 开始，可以使用 `var` 声明局部变量，让编译器根据其赋值自动确定变量的类型。请记住，`var` 不是动态类型，因此稍后更改赋值不会改变编译器推断出的基础类型。以下两个声明是等效的。

```
class MyClass {}
var o = new MyClass(); // 隐式类型
MyClass o = new MyClass(); // 显式类型
```

何时使用 `var` 取决于个人偏好。当变量的类型从赋值中显而易见时，使用 `var` 可能更可取，以缩短声明并可以说提高可读性。如果不确定变量的类型，可以将鼠标光标悬停在 IDE 中的变量上以显示其类型。请记住，`var` 只能在局部变量同时声明和初始化时使用。

## 匿名类型

匿名类型是一种没有显式定义类而创建的类型。它们提供了一种简洁的方式来形成仅在局部范围内需要、因此不应在其他地方可见的临时对象。使用 `new` 运算符后跟对象初始值设定项块来创建匿名类型。

```
var v = new { first = 1, second = true };
System.Console.WriteLine(v.first); // "1"
```

属性类型由编译器根据分配的值自动确定。它们是只读的，因此在初始赋值后无法更改其值。请注意，需要使用 `var` 进行类型推断来持有匿名类型的引用。