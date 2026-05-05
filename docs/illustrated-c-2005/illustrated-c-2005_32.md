# `foreach`语句的工作原理

`foreach`语句的工作方式如下：

- 它从数组的第一个元素开始，并将该值赋给*迭代变量*。
- 然后执行语句体。在语句体中，可以将迭代变量用作数组元素的只读别名。
- 执行完语句体后，`foreach`语句选择数组中的下一个元素并重复该过程。

通过这种方式，它循环遍历数组，允许逐个访问每个元素。

例如，以下代码演示了如何对包含四个整数的一维数组使用`foreach`语句：

- `WriteLine`语句（即`foreach`语句的语句体）针对数组的每个元素执行一次。
- 第一次循环时，迭代变量`item`的值为数组的第一个元素。后续每次循环，它都将具有数组中下一个元素的值。

```csharp
int[] arr1 = {10, 11, 12, 13};

// 迭代变量声明
// ↓
// 迭代变量使用
foreach( int item in arr1 )
// ↓
    Console.WriteLine("Item Value: {0}", item);
```

#### 迭代变量是只读的

由于迭代变量的值是只读的，显然不能更改它。但这对于值类型数组和引用类型数组有不同的影响。

对于值类型数组，这意味着不能更改数组中的数据。例如，在以下代码中，尝试更改迭代变量中的数据会导致编译时错误：

```csharp
int[] arr1 = {10, 11, 12, 13};

foreach( int item in arr1 )
    item++; // 错误：不允许更改变量值
```

对于引用类型数组，仍然不能更改迭代变量，但迭代变量只保存对数据的引用，而不是数据本身。因此，*可以*通过迭代变量更改数据。

以下代码创建一个包含四个`MyClass`对象的数组并对其进行初始化。在第一个`foreach`语句中，每个对象中的数据都被更改。在第二个`foreach`语句中，从对象中读取更改后的数据。

```csharp
class MyClass
{
    public int MyField = 0;
}

class Program
{
    static void Main()
    {
        MyClass[] mcArray = new MyClass[4]; // 创建数组
        for (int i = 0; i < 4; i++)
        {
            mcArray[i] = new MyClass(); // 创建类对象
            mcArray[i].MyField = i;     // 设置字段
        }

        foreach (MyClass item in mcArray)
            item.MyField += 10; // 更改数据

        foreach (MyClass item in mcArray)
            Console.WriteLine("{0}", item.MyField); // 读取更改后的数据
    }
}
```

该代码产生以下输出：

```text
10
11
12
13
```

## 多维数组中的`foreach`语句

在多维数组中，元素按照最右边索引递增最快的顺序进行处理。当索引从 0 增加到*长度*-1 时，左边的下一个索引递增，右边的索引重置为 0。

### 矩形数组示例

以下示例演示了对矩形数组使用`foreach`语句：

```csharp
class Sample
{
    static void Main()
    {
        int nTotal = 0;
        int[,] arr1 = { {10, 11}, {12, 13} };

        foreach( int element in arr1 )
        {
            nTotal += element;
            Console.WriteLine("Element: {0}, Current Total: {1}", element, nTotal);
        }
    }
}
```

输出如下：

```text
Element: 10, Current Total: 10
Element: 11, Current Total: 21
Element: 12, Current Total: 33
Element: 13, Current Total: 46
```

### 锯齿数组示例

由于锯齿数组是数组的数组，必须为锯齿数组中的每个维度分别使用`foreach`语句。`foreach`语句必须正确嵌套，以确保正确处理每个嵌套数组。


例如，在下面的代码中，第一个 `foreach` 语句循环访问顶层数组 `arr1`，以选择要处理的下一个子数组。内部的 `foreach` 语句则处理该子数组的元素。

```
static void Main()
{
    int nTotal = 0;
    int[][] arr1 = new int[2][];
    arr1[0] = new int[] { 10, 11 };
    arr1[1] = new int[] { 12, 13, 14 };

    foreach (int[] array in arr1) // 处理顶层
    {
        Console.WriteLine("Starting new array");
        foreach (int item in array) // 处理第二层
        {
            nTotal += item;
            Console.WriteLine(" Item: {0}, Current Total: {1}", item, nTotal);
        }
    }
}
```

输出结果如下：

```
Starting new array
Item: 10, Current Total: 10
Item: 11, Current Total: 21
Starting new array
Item: 12, Current Total: 33
Item: 13, Current Total: 46
Item: 14, Current Total: 60
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 14 章：数组

### 数组协变性

在某些条件下，即使对象不是数组基类型，也可以将其赋给数组元素。这一特性称为*协变性*。协变性在以下情况下可用：

- 数组是引用类型数组。
- 在要赋值的对象与数组基类型之间存在隐式或显式转换。

由于派生类与其基类之间总是存在隐式转换，因此始终可以将派生类的对象赋给声明为基类类型的数组。

例如，下面的代码声明了两个类 `A` 和 `B`，其中类 `B` 派生自类 `A`。最后一行展示了协变性：将 `B` 类型的对象赋给 `A` 类型的数组元素。该代码的内存布局如图 14-15 所示。

```
class A { ... } // 基类
class B : A { ... } // 派生类

class Program {
    static void Main() {
        // 两个 A[] 类型的数组
        A[] AArray1 = new A[3];
        A[] AArray2 = new A[3];

        // 正常情况——将 A 类型的对象赋给 A 类型的数组
        AArray1[0] = new A();
        AArray1[1] = new A();
        AArray1[2] = new A();

        // 协变——将 B 类型的对象赋给 A 类型的数组
        AArray2[0] = new B();
        AArray2[1] = new B();
        AArray2[2] = new B();
    }
}
```

**图 14-15.** *展示协变性的数组*

> **注意：** 值类型数组不具有协变性。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 有用的继承数组成员

前面提到过，C# 数组派生自 `System.Array` 类。从该基类中，它们继承了许多有用的属性和方法。表 14-1 列出了其中一些最常用的成员。

| 成员 | 类型 | 生命周期 | 含义 |
|------|------|----------|------|
| `Rank` | 属性 | 实例 | 获取数组的维度数 |
| `Length` | 属性 | 实例 | 获取数组所有维度中元素的总数 |
| `GetLength` | 方法 | 实例 | 返回数组特定维度的长度 |
| `Clear` | 方法 | 静态 | 将一系列元素设置为 0 或 null |
| `Sort` | 方法 | 静态 | 对一维数组中的元素进行排序 |
| `BinarySearch` | 方法 | 静态 | 使用二分搜索在一维数组中搜索值 |
| `Clone` | 方法 | 实例 | 执行数组的浅表复制——对于值类型数组和引用类型数组，都只复制元素本身 |
| `IndexOf` | 方法 | 静态 | 返回一维数组中某个值首次出现的索引 |
| `Reverse` | 方法 | 静态 | 反转一维数组中某段范围内元素的顺序 |
| `GetUpperBound` | 方法 | 实例 | 获取指定维度的上限 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

例如，下面的代码使用了其中一些属性和方法：

```
public static void PrintArray(int[] a)
{
    foreach (int x in a)
        Console.Write("{0} ", x);
    Console.WriteLine("");
}

static void Main()
{
```

```csharp
int[] arr = new int[] { 15, 20, 5, 25, 10 }; PrintArray(arr); Array.Sort(arr); PrintArray(arr); Array.Reverse(arr); PrintArray(arr); Console.WriteLine("Rank = {0}, Length = {1}", arr.Rank, arr.Length); Console.WriteLine("GetLength(0) = {0}", arr.GetLength(0)); Console.WriteLine("GetType() = {0}", arr.GetType());

}
```

