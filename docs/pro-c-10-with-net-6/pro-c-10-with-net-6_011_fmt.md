# 第 4 章 ■ 核心 C#编程结构，第 2 部分

为了加深对栈和堆分配的理解，你需要探索.NET Core 值类型与.NET Core 引用类型之间的区别。

## 理解值类型和引用类型

> **注意**：以下关于值类型和引用类型的讨论假设你具备面向对象编程的背景。如果不是这样，你可能希望跳到本章的“理解 C#可空类型”部分，并在阅读完第[5](https://doi.org/10.1007/978-1-4842-7869-7_5)章和第[6](https://doi.org/10.1007/978-1-4842-7869-7_6)章后再返回本节。

与数组、字符串或枚举不同，C#结构体在.NET Core 库中没有同名的表示（例如，没有`System.Structure`类），而是隐式派生自`System.ValueType`。`System.ValueType`的作用是确保派生类型（例如，任何结构体）分配在*栈*上，而不是垃圾回收的*堆*上。简单来说，分配在栈上的数据可以快速创建和销毁，因为其生命周期由定义的作用域决定。另一方面，堆分配的数据由.NET Core 垃圾回收器监控，其生命周期由多种因素决定，这些将在第[9](https://doi.org/10.1007/978-1-4842-7869-7_9)章中讨论。

从功能上讲，`System.ValueType`的唯一目的是重写`System.Object`定义的虚方法，以使用基于值的语义而非基于引用的语义。你可能知道，重写是更改基类中定义的虚（或可能抽象）方法实现的过程。`ValueType`的基类是`System.Object`。实际上，`System.ValueType`定义的实例方法与`System.Object`的实例方法相同。

```csharp
// Structures and enumerations implicitly extend System.ValueType.
public abstract class ValueType : object
{
    public virtual bool Equals(object obj);
    public virtual int GetHashCode();
    public Type GetType();
    public virtual string ToString();
}
```

鉴于值类型使用基于值的语义，结构体（包括所有数值数据类型[`int`、`float`]，以及任何枚举或结构体）的生命周期是可预测的。当一个结构体变量超出定义的作用域时，它会立即从内存中移除。

```csharp
// Local structures are popped off
// the stack when a method returns.
static void LocalValueTypes()
{
    // Recall! "int" is really a System.Int32 structure.
    int i = 0;
    // Recall! Point is a structure type.
    Point p = new Point();
} // "i" and "p" popped off the stack here!
```