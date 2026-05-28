# 属性

C# 中的属性提供了一种通过称为访问器的特殊方法进行读写来保护字段的能力。它们通常声明为 `public`，数据类型与要保护的字段相同，后跟属性名称以及定义 `get` 和 `set` 访问器的代码块。

```
class Time
{
    private int seconds;
    public int sec
    {
        get { return seconds; }
        set { seconds = value; }
    }
}
```

请注意，上下文关键字 `value` 对应于分配给属性的值。属性作为方法实现，但使用时却像字段一样。

```
static void Main()
{
    Time t = new Time();
    t.sec = 5;
    int s = t.sec; // 5
}
```

## 属性的优势

由于前面定义的属性中没有特殊逻辑，因此它在功能上与公共字段相同。但是，作为一般规则，在实际编程中永远不应使用公共字段，因为属性具有许多优点。

首先，属性允许开发人员更改属性的内部实现，而不会破坏任何使用它的程序。这对于可能被其他开发人员使用的已发布类尤其重要。例如，在 `Time` 类中，字段的数据类型可能需要从 `int` 更改为 `byte`。使用属性，可以在后台处理此转换。然而，对于公共字段，更改已发布类的基础数据类型很可能会破坏任何使用该类的程序。

```
class Time
{
    private byte seconds;
    public int sec
    {
        get
        {
            return (int)seconds;
        }
        set
        {
            seconds = (byte)value;
        }
    }
}
```

属性的第二个优点是，它们允许在允许更改之前验证数据。例如，可以通过以下方式防止为 `seconds` 字段分配负值。

```
class Time
{
    private int seconds;
    get { return seconds; }
    set
    {
        if (value > 0)
            seconds = value;
        else
            seconds = 0;
    }
}
```

属性不必对应于实际字段。它们也可以自行计算其值。数据甚至可能来自类外部，例如数据库。也没有任何东西阻止程序员在访问器中执行其他操作，例如维护更新计数器。

```
public int hour
{
    get
    {
        return seconds / 3600;
    }
    set
    {
        seconds = value * 3600;
        count++;
    }
}
private int count = 0;
```

## 只读和只写属性

可以省略其中一个访问器。没有 `set` 访问器，属性变为只读；而省略 `get` 访问器，则属性变为只写。

```
// 只读属性
private int sec
{
    public get { return seconds; }
}
// 只写属性
private int sec
{
    public set { seconds = value; }
}
```

## 属性访问级别

可以限制访问器的访问级别。例如，为了防止从类外部修改属性，可以将 `set` 访问器设为私有。

```
private set { seconds = value; }
```

属性本身的访问级别也可以更改，以限制两个访问器。默认情况下，访问器是公共的，而属性本身是私有的。

```
private int sec { get; set; }
```

## 自动实现的属性

`get` 和 `set` 访问器直接对应于字段的这种属性非常常见。因此，有一种简写方式来编写此类属性，即省略访问器代码块和私有字段。此语法在 C# 3.0 中引入，称为自动实现的属性。

```
class Time
{
    public int sec { get; set; }
}
```

C# 6 为自动属性增加了两个额外功能。首先，可以在声明时设置初始值。其次，可以通过省略 `set` 访问器使自动属性变为只读。这样的属性只能在构造函数中设置，或者作为声明的一部分设置，如下所示。

```
class Time
{
    // 带初始化器的只读自动属性
    public System.DateTime Created { get; } = System.DateTime.Now;
}
```