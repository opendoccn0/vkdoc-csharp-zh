# 第 23 章 - 其他主题

## 使用文档注释的示例

当你添加第三个斜杠时，IntelliSense 会立即将注释扩展为以下代码，无需你进行任何操作。然后你可以在标签之间的文档注释行上输入任何你想要的内容。

```
/// <summary> ← 自动插入
/// ← 自动插入
/// </summary> ← 自动插入
class MyClass
{ ...
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 6](img/index-564_1.png)

以下代码展示了一个类声明的开头部分，其中包含文档注释。

```csharp
/// <summary>
/// 这是 MyClass 类，它使用以下算法完成了以下出色的功能……除此之外，它还完成了这些额外的出色功能。
/// </summary>
class MyClass
{
    /// <summary>
    /// Field1 用于保存……的值。
    /// </summary>
    public int Field1 = 10;

    /// <summary>
    /// MyMethod 只是一个测试方法，用于演示 XML 注释的工作方式。它不执行任何实际处理。
    /// </summary>
    /// <param name="In1"></param>
    /// <param name="str1"></param>
    /// <returns></returns>
    public int MyMethod(int In1, string str1)
    {
        return 0;
    }
}
```

当这段简单的代码输出到 XML 文件并通过文档生成器运行时，它可以生成精美且可能非常实用的代码文档。图 23-6 展示了使用一个现成的文档生成器处理这段代码后输出的一个小示例。几乎不费力气就生成了这份详尽的文档。

**图 23-6.** *文档生成器的输出*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 使用其他 XML 标签

在前面的示例中，你看到了 Visual Studio 提供的几个 XML 标签，包括 `<summary>`、`<param>` 和 `<returns>`。C# 还识别许多其他标签。表 23-3 列出了其中一些最重要的标签。

**表 23-3.** *文档代码 XML 标签*

| 标签 | 含义 |
| --- | --- |
| `<code>` | 将包含的内容格式化为类似代码的字体。 |
| `<example>` | 将包含的内容标记为示例。 |
| `<param>` | 标记方法或构造函数的参数，并允许提供说明。 |
| `<remarks>` | 描述类型声明。 |
| `<returns>` | 描述返回值。 |
| `<seealso>` | 在输出文档中创建 *请参阅* 条目。 |
| `<summary>` | 描述类型或类型成员。 |
| `<value>` | 描述属性。 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 嵌套类型

类型通常直接声明在命名空间内部。不过，你也可以在类或结构体的声明内部声明类型。

- 在其他类型声明内部声明的类型称为*嵌套类型*。与所有类型声明一样，嵌套类型是该类型实例的模板。
- 嵌套类型的声明方式类似于*外部类型*的成员。
  - 嵌套类型可以是任意类型。
  - 外部类型可以是类或结构体。

例如，以下代码展示了类 `MyClass`，其中包含一个名为 `MyCounter` 的嵌套类。

```csharp
class MyClass   // 外部类
{
    class MyCounter   // 嵌套类
    {
        ...
    }
    ...
}
```

如果某个类型仅打算用作外部类型的辅助工具，将其声明为嵌套类型通常是合理的。

不要被 *嵌套* 一词所迷惑。嵌套指的是*声明*的位置——而不是任何*实例*的位置。尽管嵌套类型的声明位于外部类型的声明内部，但嵌套类型的对象不一定被封装在外部类型的对象中。嵌套类型的对象（如果有创建的话）位于它们如果没有声明在其他类型内部时本应位于的位置。

例如，图 23-7 展示了 `MyClass` 和 `MyCounter` 类型的对象，如前面代码所示。图中还显示了 `MyClass` 中一个名为 `Counter` 的字段，它是对嵌套类对象的引用，该对象位于堆中的其他位置。

**图 23-7.** *嵌套指的是声明的位置，而不是对象的位置。*

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 嵌套类的示例

以下代码将类 `MyClass` 和 `MyCounter` 充实为一个完整的程序。`MyCounter` 实现了一个整数计数器，从 0 开始，可以使用 `++` 运算符递增。当调用 `MyClass` 的构造函数时，它会创建嵌套类的一个实例，并将引用赋值给字段。图 23-8 展示了代码中对象的结构。

```csharp
class MyClass
{
    class MyCounter   // 嵌套类
    {
        private int _Count = 0;

        public int Count   // 只读属性
        {
            get { return _Count; }
        }

        public static MyCounter operator++( MyCounter current )
        {
            current._Count++;
            return current;
        }
    }

    private MyCounter counter;            // 嵌套类的字段
    public MyClass() { counter = new MyCounter(); }   // 构造函数
    public int Incr() { return (counter++).Count; }   // 递增方法
    public int GetValue() { return counter.Count; }   // 获取计数器值
}

class Program
{
    static void Main()
    {
        MyClass mc = new MyClass();   // 创建对象
        mc.Incr(); mc.Incr(); mc.Incr();   // 递增
        mc.Incr(); mc.Incr(); mc.Incr();   // 递增
        Console.WriteLine("Total: {0}", mc.GetValue());   // 输出其值
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

这段代码产生以下输出：

```
Total: 6
```

**图 23-8.** *嵌套类及其外部类的对象*

### 可见性与嵌套类型

在第 7 章中，你了解到类以及一般类型可以具有 `public` 或 `internal` 的访问级别。然而，嵌套类型有所不同，因为它们具有*成员可访问性*而不是*类型可访问性*。因此，以下陈述成立：

- 在类内部声明的嵌套类型可以具有五种类成员可访问性级别中的任意一种：`public`、`protected`、`private`、`internal` 或 `protected internal`。
- 在结构体内部声明的嵌套类型可以具有三种结构体成员可访问性级别中的一种：`public`、`internal` 或 `private`。

在这两种情况下，嵌套类型的默认访问级别是 `private`，这意味着它在外部类型之外是不可见的。

外部类成员与嵌套类成员之间的关系不太直接，如图 23-9 所示。嵌套类型可以完全访问外部类型的成员，无论其声明的可访问性如何，包括 `private` 和 `protected` 成员。

然而，这种关系并不对称。虽然外部类型的成员总是可以看到嵌套类型的声明并创建其变量和实例，但它们不能完全访问嵌套类型的成员。相反，它们的访问仅限于嵌套类成员声明的可访问性——就好像嵌套类型是一个独立的类型一样。也就是说，它们可以访问 `public` 和 `internal` 成员，但不能访问嵌套类型的 `private` 或 `protected` 成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**图 23-9.** *嵌套类型成员与外部类型成员之间的可访问性*

你可以将这种关系总结如下：

- 嵌套类型的成员总是拥有对外部类型成员的完全访问权限。
- 外部类型的成员
  - 总是能够访问嵌套类型本身


## 第 23 章：其他主题

嵌套类型的成员仅具有已声明的访问权限。嵌套类型的可见性也会影响基类成员的继承。如果外部类是派生类，则嵌套类型可以隐藏同名的基类成员。

在嵌套类的声明中使用 `new` 修饰符可以显式实现隐藏。

嵌套类型内的 `this` 引用指向嵌套类型的对象，而非外部类型的对象。如果嵌套类型的对象需要访问外部类型，则必须持有对外部类型的引用。可以让外部对象将其 `this` 引用作为参数传递给嵌套类型的构造函数，如下代码所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

```csharp
class SomeClass          // 外部类
{
    int Field1 = 15;     // 外部类的字段
    int Field2 = 20;     // 外部类的字段
    MyNested mn = null;  // 对嵌套类的引用

    public void PrintMyMembers()
    {
        mn.PrintOuterMembers();   // 调用嵌套类中的方法。
    }

    public SomeClass()    // 构造函数
    {
        mn = new MyNested(this); // 创建嵌套类的实例。
    }

    class MyNested        // 嵌套类声明
    {
        SomeClass sc = null;     // 对外部类的引用

        public MyNested(SomeClass SC)   // 嵌套类的构造函数
        {
            sc = SC;    // 存储对外部类的引用。
        }

        public void PrintOuterMembers()
        {
            Console.WriteLine("Field1: {0}", sc.Field1);   // 外部类的字段。
            Console.WriteLine("Field2: {0}", sc.Field2);   // 外部类的字段。
        }
    }   // 嵌套类结束
}

class Program
{
    static void Main()
    {
        SomeClass MySC = new SomeClass();
        MySC.PrintMyMembers();
    }
}
```

将对外部类的引用传入。

此代码生成以下输出：

```
Field1: 15
Field2: 20
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

