# 关键字

↓

`struct` `StructName`

{

`MemberDeclarations`

}

例如，下面的代码声明了一个名为 `Point` 的结构体。它有两个公共字段 `X` 和 `Y`。在 `Main` 方法中，声明了三个结构体类型 `Point` 的变量，并对其赋值和打印输出。

```csharp
struct Point
{
    public int X;
    public int Y;
}

class Program
{
    static void Main()
    {
        Point First, Second, Third;
        First.X = 10; First.Y = 10;
        Second.X = 20; Second.Y = 20;
        Third.X = First.X + Second.X;
        Third.Y = First.Y + Second.Y;
        Console.WriteLine("First: {0}, {1}", First.X, First.Y);
        Console.WriteLine("Second: {0}, {1}", Second.X, Second.Y);
        Console.WriteLine("Third: {0}, {1}", Third.X, Third.Y);
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 – 结构体

### 结构体是值类型

与所有值类型一样，结构体类型的变量包含其自身的数据。因此：

- 结构体类型的变量不能为 `null`。
- 两个结构体不能引用同一对象。

例如，下面的代码声明了一个类 `CSimple`、一个结构体 `Simple`，以及各自的一个变量。**图 12-1** 展示了它们在内存中的布局。

```csharp
class CSimple
{
    public int x;
    public int y;
}

struct Simple
{
    public int x;
    public int y;
}

class Program
{
    static void Main()
    {
        CSimple cs = new CSimple();
        Simple ss = new Simple();
        ...
```

**图 12-1.** *类与结构体的内存布局对比*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 结构体赋值

将一个结构体赋值给另一个结构体，会将值从一个拷贝到另一个。这与类变量的拷贝完全不同——类变量仅拷贝引用。

**图 12-2** 展示了类变量赋值与结构体变量赋值的区别。注意，在类赋值后，`cs2` 指向堆中与 `cs1` 相同的对象。而在结构体赋值后，`ss2` 成员的值与 `ss1` 相同。

```csharp
class CSimple
{
    public int x;
    public int y;
}

struct Simple
{
    public int x;
    public int y;
}

class Program
{
    static void Main()
    {
        CSimple cs1 = new CSimple(), cs2 = null;   // 类实例
        Simple ss1 = new Simple(), ss2 = new Simple(); // 结构体实例
        cs1.x = ss1.x = 5;   // 将 5 赋给 ss1.x 和 cs1.x
        cs1.y = ss1.y = 10;  // 将 10 赋给 ss1.y 和 cs1.y
        cs2 = cs1;           // 类实例赋值
        ss2 = ss1;           // 结构体实例赋值
```

**图 12-2.** *类变量与结构体变量的赋值对比*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 构造函数和终结器

结构体可以有实例构造函数和静态构造函数，但不允许有终结器。

#### 实例构造函数

语言为每个结构体隐式提供了一个无参构造函数。该构造函数将结构体的每个成员设置为该类型的默认值：值类型成员设为默认值，引用类型成员设为 `null`。

每个结构体都存在这个预定义的无参构造函数——你无法删除或重新定义它。但你可以创建额外的有参构造函数。注意这与类不同：对于类，只有在没有声明任何其他构造函数时，编译器才会提供隐式无参构造函数。

要调用构造函数（包括隐式无参构造函数），请使用 `new` 运算符。注意，尽管内存并非从堆中分配，但仍需使用 `new` 运算符。

例如，下面的代码声明了一个简单的结构体，其构造函数接受两个 `int` 参数。`Main` 方法创建了两个结构体实例：一个使用隐式无参构造函数，另一个使用声明的双参数构造函数。

```csharp
struct Simple
{
    public int x;
    public int y;

    public Simple(int a, int b)   // 有参构造函数
    {
        x = a;
        y = b;
    }
}

class Program
{
    static void Main()
```


