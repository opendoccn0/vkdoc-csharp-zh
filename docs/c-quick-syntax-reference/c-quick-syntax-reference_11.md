# 9. 方法

## 摘要

方法是一个可重用的代码块，仅在调用时执行。

## 定义方法

可以在类内部通过输入 `void` 后跟方法名、一对圆括号和一个代码块来创建方法。`void` 关键字意味着该方法不会返回值。方法的命名约定与类相同——使用描述性名称，每个单词的首字母大写。

```
class MyApp
{
  void MyPrint()
  {
    System.Console.Write("Hello World");
  }
}
```

C# 中的所有方法都必须属于一个类，并且它们是唯一可以执行语句的地方。C# 没有全局函数，即定义在类外部的方法。

## 调用方法

上面的方法将打印出一条文本消息。要调用它，必须首先使用 `new` 关键字创建 `MyApp` 类的一个实例。然后在实例名称后使用点运算符来访问其成员，其中包括 `MyPrint` 方法。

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
    System.Console.Write("Hello World");
  }
}
```



### 方法参数

方法名后的圆括号用于向方法传递参数。为此，首先需要在方法定义中以逗号分隔的变量声明列表形式指定相应的参数。

```
void MyPrint(string s1, string s2)
{
  System.Console.Write(s1 + s2);
}
```

一个方法可以定义为接受任意数量的参数，并且这些参数可以是任意数据类型。只需确保调用方法时使用相同类型和数量的参数即可。

```
static void Main()
{
  MyApp m = new MyApp();
  m.MyPrint("Hello", " World"); // Hello World
}
```

准确来说，参数出现在方法定义中，而实参出现在方法调用中。不过，这两个术语有时会混用。

## Params 关键字

若要接受特定类型的可变数量参数，可以在参数列表末尾添加一个带有 `params` 修饰符的数组。传递给方法的该类型的任何额外参数都会自动存储在该数组中。

```
void MyPrint(params string[] s)
{
  foreach (string x in s)
    System.Console.Write(x);
}
```

## 方法重载

只要参数的类型或数量不同，就可以声明多个同名方法。这称为方法重载，例如在 `System.Console.Write` 方法的实现中就可以看到这一点，该方法有 18 个方法定义。这是一个强大的功能，允许一个方法处理各种参数，而程序员无需意识到使用了不同的方法。

```
void MyPrint(string s)
{
  System.Console.Write(s);
}
```

```
void MyPrint(int i)
{
  System.Console.Write(i);
}
```

## 可选参数

从 C# 4.0 开始，可以通过在方法声明中为参数提供默认值来将其声明为可选参数。调用方法时，可以省略这些可选参数以使用默认值。

```
class MyApp
{
  void MySum(int i, int j = 0, int k = 0)
  {
    System.Console.Write(1*i + 2*j + 3*k);
  }

  static void Main()
  {
    new MyApp().MySum(1, 2); // 5
  }
}
```

## 命名参数

C# 4.0 还引入了命名参数，允许使用对应参数的名称来传递参数。此功能补充了可选参数，使得可以按任意顺序传递参数，而不必依赖它们在参数列表中的位置。因此，可以指定任何可选参数，而无需指定其之前所有可选参数的值。可选参数和必需参数都可以命名，但命名参数必须放在未命名参数之后。

```
static void Main()
{
  new MyApp().MySum(1, k: 2); // 7
}
```

## Return 语句

方法可以返回值。此时，`void` 关键字将被替换为方法将要返回的数据类型，并且 `return` 关键字将被添加到方法体中，并带有一个指定返回类型的参数。

```
string GetPrint()
{
  return "Hello";
}
```

`Return` 是一个跳转语句，它会导致方法退出并将值返回到调用该方法的位置。例如，上面的 `GetPrint` 方法可以作为参数传递给 `Write` 方法，因为该方法求值结果为字符串。

```
static void Main()
{
  MyApp m = new MyApp();
  System.Console.Write( m.GetPrint() ); // Hello World
}
```

return 语句也可以在 void 方法中使用，以便在到达结束块之前退出。

```
void MyMethod()
{
  return;
}
```

## 值类型和引用类型

C# 中有两种数据类型：值类型和引用类型。值类型的变量直接包含其数据，而引用类型的变量则持有对其数据的引用。C# 中的引用类型包括：类、接口、数组和委托类型。值类型包括简单类型，以及结构、枚举和可为空类型。引用类型变量通常使用 `new` 关键字创建，尽管这并非总是必要，例如字符串对象的情况。

引用类型的变量通常被称为对象，尽管严格来说，对象是变量所引用的数据。对于引用类型，多个变量可以引用同一个对象，因此通过一个变量执行的操作将影响引用同一对象的任何其他变量。相比之下，对于值类型，每个变量将存储自己的值，对一个变量的操作不会影响另一个变量。

## 按值传递

当传递值类型的参数时，只传递变量的一个本地副本，因此如果修改该副本，不会影响原始变量。

```
void Set(int i) { i = 10; }
```

```
static void Main()
{
  MyApp m = new MyApp();
  int x = 0;               // 值类型
  m.Set(x);                // 传递 x 的值
  System.Console.Write(x); // 0
}
```

## 按引用传递

对于引用数据类型，C# 使用真正的按引用传递。这意味着当传递引用类型时，不仅可以更改其状态，还可以替换整个对象，并且更改会传播回原始对象。

```
void Set(int[] i) { i = new int[] { 10 }; }
```

```
static void Main()
{
  MyApp m = new MyApp();
  int[] y = { 0 };            // 引用类型
  m.Set(y);                   // 传递对象引用
  System.Console.Write(y[0]); // 10
}
```

### Ref 关键字

通过在调用方和方法声明中使用 `ref` 关键字，可以按引用传递值类型的变量。这将导致变量按引用传入，因此更改它会更新原始值。

```
void Set(ref int i) { i = 10; }
```

```
static void Main()
{
  MyApp m = new MyApp();
  int x = 0;               // 值类型
  m.Set(ref x);            // 传递对值类型的引用
  System.Console.Write(x); // 10
}
```

### Out 关键字

有时你可能希望按引用传递一个未赋值的变量，并在方法中为其赋值。但是，使用未赋值的局部变量会导致编译时错误。针对这种情况，可以使用 `out` 关键字。它的功能与 `ref` 相同，不同之处在于编译器允许使用未赋值的变量，并且会强制你在方法中实际设置该变量。

```
void Set(out int i) { i = 10; }
```

```
static void Main()
{
  MyApp m = new MyApp();
  int x;                   // 值类型
  m.Set(out x);            // 传递对未设置值类型的引用
  System.Console.Write(x); // 10
}
```

