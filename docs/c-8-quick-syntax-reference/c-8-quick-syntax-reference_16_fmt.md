# 16. 索引器

*索引器*允许将对象视为数组。它们的声明方式与属性相同，区别在于使用 `this` 关键字代替名称，并且其访问器接受参数。在以下示例中，索引器对应一个名为 `data` 的对象数组，因此索引器的类型设置为 `object`。

```
class MyArray
{
    object[] data = new object[10];
    public object this[int i]
    {
        get { return data[i]; }
        set { data[i] = value; }
    }
}
```

`get` 访问器从对象数组中返回指定元素，`set` 访问器将值插入到指定元素中。有了索引器，就可以创建此类的实例并将其用作数组，以获取和设置元素。

```
static void Main()
{
    MyArray a = new MyArray();
    a[5] = "Hello World";
    object o = a[5]; // Hello World
}
```

## 索引器参数

索引器的参数列表与方法类似，区别在于它必须至少有一个参数，并且不允许使用 `ref` 或 `out` 修饰符。例如，如果存在一个二维数组，则可以将列索引和行索引作为单独的参数传递。

```
class MyArray
{
    object[,] data = new object[10, 10];
    public object this[int i, int j]
    {
        get { return data[i, j]; }
        set { data[i, j] = value; }
    }
}
```

索引参数不必是整数类型。也可以将对象作为索引参数传递。然后可以使用 `get` 访问器返回传递对象所在的索引位置。

```
class MyArray
{
    object[] data = new object[10];
    public int this[object o]
    {
        get { return System.Array.IndexOf(data, o); }
    }
}
```

## 索引器重载

这两种功能都可以通过重载索引器来提供。参数的类型和数量将决定调用哪个索引器。

```
class MyArray
{
    object[] data = new object[10];
    public int this[object o]
    {
        get { return System.Array.IndexOf(data, o); }
    }
    public object this[int i]
    {
        get { return data[i]; }
        set { data[i] = value; }
    }
}
```

请记住，在实际程序中，应在访问器中包含范围检查，以避免因尝试超出数组长度而引发的异常。

```
public object this[int i]
{
    get {
        return (i >= 0 && i < data.Length) ? data[i] : null;
    }
    set {
        if (i >= 0 && i < data.Length)
            data[i] = value;
    }
}
```

## 范围和索引

C# 8.0 引入了两个用于切片集合（如数组）的新运算符。范围运算符（`x..y`）指定元素范围的起始和结束索引。此类操作的结果可以直接在循环中使用，或存储在 `System.Range` 类型中。

```
int[] b = { 1, 2, 3, 4, 5 };
foreach (int n in b[1..3]) {
    System.Console.Write(n); // "23"
}
System.Range range = 0..3; // 第 1 到第 3 个
foreach (int n in b[range]) {
    System.Console.Write(n); // "123"
}
```

C# 8.0 中引入的第二个运算符称为脱字符运算符（`^`）。它用作前缀，从数组末尾开始计数索引。可以使用 `System.Index` 类型存储索引。

```
string s = "welcome";
System.Index first = 0;
System.Index last = ^1;
System.Console.Write($"{s[first]}, {s[last]}"); // "w, e"
```

这两个运算符可以在同一个表达式中组合使用，如下例所示。请注意，可以省略范围运算符的起始点或结束点，以包含所有剩余元素。

```
string s = "welcome";
System.Console.Write(s[^4..]); // "come"
```