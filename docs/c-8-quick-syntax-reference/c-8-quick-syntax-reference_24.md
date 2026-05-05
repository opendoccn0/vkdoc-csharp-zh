# 结构体

C# 中的 `struct` 关键字用于创建值类型。`struct` 与类相似，都表示一个主要包含字段和方法成员的结构。然而，`struct` 是值类型，而类是引用类型。因此，`struct` 变量直接存储 `struct` 的数据，而类变量仅存储对内存中分配的对象的引用。

## 结构体变量

`struct` 与类共享大部分相同的语法。例如，下面的 `struct` 名为 `Point`，包含两个公共字段。

```
struct Point
{
    public int x, y;
}
```

给定这个 `struct` 定义，可以使用熟悉的 `new` 运算符初始化 `Point` 类型的变量。

```
Point p = new Point();
```

以这种方式创建 `struct` 变量时，将调用默认构造函数，该函数将字段设置为其默认值。与类不同，`struct` 也可以在不使用 `new` 运算符的情况下实例化。此时字段将保持未赋值状态。然而，类似于尝试使用局部未初始化变量，编译器将不允许在字段初始化之前读取它们。

```
Point q;
int y = q.x; // 编译时错误
```

## 结构体构造函数

`struct` 可以包含与类相同的成员，但不能包含析构函数或无参数构造函数。无参数构造函数是自动提供的，且不能由用户定义。不过，`struct` 可以声明带参数的构造函数。编译器随后会强制要求在构造函数中为所有 `struct` 字段赋值，以避免与未赋值变量相关的问题。

```
struct Point
{
    public int x, y;
    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```

给定此定义，以下语句都将创建一个字段初始化为零的 `Point`。

```
Point p1 = new Point();
Point p2 = new Point(0, 0);
```

## 结构体字段初始化器

`struct` 中的字段不能赋予初始值，除非它们被声明为 `const` 或 `static`。

```
struct Point
{
    public int x = 1, y = 1; // 编译时错误
    public static int myStatic = 5; // 允许
    public const int myConst = 10; // 允许
}
```

## 结构体继承

`struct` 不能继承自另一个 `struct` 或类，也不能作为基类。这也意味着 `struct` 成员不能声明为 `protected`、`private protected` 或 `protected internal`，并且 `struct` 方法不能标记为 `virtual`。`struct` 隐式继承自 `System.ValueType`，而 `System.ValueType` 又继承自 `System.Object`。虽然 `struct` 不支持用户定义的继承，但它们可以像类一样实现接口。

## 结构体使用指南

`struct` 类型通常用于表示封装小型相关变量组的轻量级类。使用 `struct` 而非类的主要原因是获得值类型语义。例如，简单类型实际上都是 `struct` 类型。对于这些类型，赋值复制值而非引用更为自然。

`struct` 在性能方面也可能很有用。在内存方面，`struct` 比类更高效。它不仅比类占用更少的内存，而且不需要像引用类型对象那样为其分配内存。此外，类需要两个内存空间（一个用于变量，一个用于对象），而 `struct` 只需要一个。这对于处理大量数据结构的程序来说可能产生显著差异。请记住，使用 `struct` 进行赋值和按值传递参数通常比引用类型更昂贵，因为此类操作需要复制整个 `struct`。

