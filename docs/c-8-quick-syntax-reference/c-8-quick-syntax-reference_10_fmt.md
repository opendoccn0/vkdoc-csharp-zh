# 9. 方法

`方法`是可重用的代码块，仅在调用时执行。

## 定义方法

可以在类内部通过键入 `void` 后跟方法名、一对圆括号和一个代码块来创建方法。`void` 关键字表示该方法不会返回值。方法的命名约定与类相同——使用描述性名称，每个单词的首字母大写。

```
class MyApp
{
    void MyPrint()
    {
        System.Console.WriteLine("Hello World");
    }
}
```

C# 中的所有方法都必须属于一个类，并且它们是唯一可以执行语句的地方。C# 没有全局函数，即定义在类外部的方法。

## 调用方法

前面定义的方法将打印出一条文本消息。要调用它，必须首先使用 `new` 关键字创建 `MyApp` 类的一个实例。然后在实例名称后使用点运算符来访问其成员，其中包括 `MyPrint` 方法。

```
class MyApp
{
    static void Main()
    {
        MyApp m = new MyApp();
        m.MyPrint(); // Hello World
    }
    void MyPrint()
    {
        System.Console.WriteLine("Hello World");
    }
}
```

## 方法参数

方法名后面的圆括号用于向方法传递参数。为此，必须首先在方法定义中以逗号分隔的声明列表形式指定相应的参数。

```
void MyPrint(string s1, string s2)
{
    System.Console.WriteLine(s1 + s2);
}
```

一个方法可以定义为接受任意数量的参数，并且它们可以具有任何数据类型。只需确保调用方法时使用相同的类型和参数数量即可。

```
static void Main()
{
    MyApp m = new MyApp();
    m.MyPrint("Hello", " World"); // "Hello World"
}
```

准确地说，`形参`出现在方法定义中，而`实参`出现在方法调用中。然而，这两个术语有时可以互换使用。

## Params 关键字

要接受特定类型的可变数量参数，可以将带有 `params` 修饰符的数组作为列表中的最后一个参数添加。传递给方法的任何该指定类型的额外参数将自动存储在该数组中。

```
void MyPrint(params string[] s)
{
    foreach (string x in s)
        System.Console.WriteLine(x);
}
```

## 方法重载

只要参数的类型或数量不同，就可以声明多个同名的方法。这称为`方法重载`，例如，可以在 `System.Console.Write` 方法的实现中看到这一点，该方法有 18 个方法定义。这是一个强大的功能，允许一个方法处理各种参数，而程序员无需意识到使用了不同的方法。

```
void MyPrint(string s)
{
    System.Console.WriteLine(s);
}
void MyPrint(int i)
{
    System.Console.WriteLine(i);
}
```

## 可选参数

从 C# 4.0 开始，可以通过在方法声明中为参数提供默认值来将参数声明为可选的。调用方法时，可以省略这些可选参数以使用默认值。

```
class MyApp
{
    void MySum(int i, int j = 0, int k = 0)
    {
        System.Console.WriteLine(1*i + 2*j + 3*k);
    }
    static void Main()
    {
        new MyApp().MySum(1, 2); // 5
    }
}
```

## 命名参数

C# 4.0 还引入了`命名参数`，它允许使用对应参数的名称来传递参数。此功能通过允许参数按任意顺序传递（而非依赖其在参数列表中的位置）来补充可选参数。因此，可以指定任意可选参数，而无需为其之前的所有可选参数指定值。

```
static void Main()
{
    new MyApp().MySum(1, k: 2); // 7
}
```

可选参数和必需参数都可以命名，但命名参数必须放在未命名参数之后。此顺序限制在 C# 7.2 中有所放宽，允许命名参数后跟位置参数，前提是命名参数位于正确的位置。

```
static void Main()
{
    new MyApp().MySum(i: 2, 1); // 4
}
```

命名参数通过标识每个参数所代表的内容，有助于提高代码可读性。

## 返回语句

方法可以返回值。此时，`void` 关键字将被替换为方法将返回的数据类型，并且 `return` 关键字将被添加到方法体中，并带有一个指定返回类型的参数。

```
string GetPrint()
{
    return "Hello";
}
```

`Return` 是一个跳转语句，它会导致方法退出并将返回值返回到调用该方法的位置。例如，`GetPrint` 方法可以作为参数传递给 `Write` 方法，因为该方法会计算出一个字符串。

```
static void Main()
{
    MyApp m = new MyApp();
    System.Console.Write(m.GetPrint()); // "Hello World"
}
```

`return` 语句也可以在 `void` 方法中使用，以便在到达结束块之前退出。

```
void MyMethod()
{
    return;
}
```

## 值类型和引用类型

C# 中有两种数据类型：`值类型`和`引用类型`。值类型的变量直接包含其数据，而引用类型的变量则持有对其数据的引用。C# 中的引用类型包括类、接口、数组和委托类型。值类型包括简单类型，以及 `struct`、`enum` 和可为空值类型。引用类型变量通常使用 `new` 关键字创建，尽管这并非总是必要，例如在字符串对象的情况下。

引用类型的变量通常被称为`对象`，尽管严格来说，对象是变量所引用的数据。对于引用类型，多个变量可以引用同一个对象，因此通过一个变量执行的操作将影响引用同一对象的任何其他变量。相比之下，对于值类型，每个变量将存储自己的值，对一个变量的操作不会影响另一个变量。

## 按值传递

当传递值类型的参数时，仅传递变量的本地副本。这意味着如果副本被更改，它不会影响原始变量。

```
void Set(int i) { i = 10; }
static void Main()
{
    MyApp m = new MyApp();
    int x = 0; // 值类型
    m.Set(x); // 传递 x 的值
    System.Console.Write(x); // 0
}
```

## 按引用传递

对于引用数据类型，C# 使用真正的按引用传递。这意味着当传递引用类型时，不仅可能更改其状态，还可以替换整个对象，并且更改会传播回原始对象。

```
void Set(int[] i) { i = new int[] { 10 }; }
static void Main()
{
    MyApp m = new MyApp();
    int[] y = { 0 }; // 引用类型
    m.Set(y); // 传递对象引用
    System.Console.Write(y[0]); // 10
}
```

## Ref 关键字

通过在调用方和方法声明中使用 `ref` 关键字，可以按引用传递值类型的变量。这将导致变量按引用传入，因此更改它会更新原始值。

```
void Set(ref int i) { i = 10; }
static void Main()
{
    MyApp m = new MyApp();
    int x = 0; // 值类型
    m.Set(ref x); // 传递对值类型的引用
    System.Console.Write(x); // 10
}
```

从 C# 7.0 开始，值类型可以按引用返回。此时，`ref` 关键字被添加到返回类型和返回值之前。请记住，返回的变量的生命周期必须超出方法的作用域，因此它不能是方法内部的局部变量。

```
class MyClass
{
    public int myField = 5;
    public ref int GetField()
    {
        return ref myField;
    }
}
```

调用方可以决定是按值（作为副本）还是按引用（作为别名）检索返回的变量。请注意，当按引用检索时，`ref` 关键字在方法调用之前和变量声明之前都要使用。

```
class MyApp
{
    static void Main()
    {
        MyClass m = new MyClass();
        ref int myAlias = ref m.GetField(); // 引用
        int myCopy = m.GetField(); // 值副本
        myAlias = 10;
        System.Console.WriteLine(m.myField); // "10"
    }
}
```

## Out 关键字

有时您可能希望按引用传递一个未赋值的变量，并在方法中为其赋值。但是，使用未赋值的局部变量会导致编译时错误。对于这种情况，可以使用 `out` 关键字。它的功能与 `ref` 相同，不同之处在于编译器允许使用未赋值的变量，并且会确保该变量在方法中被赋值。

```
void Set(out int i) { i = 10; }
static void Main()
{
MyApp m = new MyApp();
int x; // 值类型
m.Set(out x); // 传递对未设置值类型的引用
System.Console.Write(x); // 10
}
```

从 C# 7.0 开始，可以在方法调用的参数列表中声明 `out` 变量。此功能允许将前面的示例简化为以下形式。

```
static void Main()
{
MyApp m = new MyApp();
m.Set(out int x);
System.Console.Write(x); // 10
}
```

## 局部方法

从 C# 7.0 开始，可以在另一个方法内部定义方法。当某个方法仅被另一个方法调用时，这对于限制方法的作用域非常有用。为了说明，这里使用一个嵌套方法来执行倒计时。请注意，此嵌套方法会调用自身，因此被称为`递归方法`。

```
class MyClass
{
void CountDown()
{
int x = 10;
Recursion(x);
System.Console.WriteLine("Done");
void Recursion(int i)
{
if (i <= 0) return;
System.Console.WriteLine(i);
System.Threading.Thread.Sleep(1000); // 等待 1 秒
Recursion(i - 1);
}
}
static void Main()
{
new MyClass().CountDown();
}
}
```