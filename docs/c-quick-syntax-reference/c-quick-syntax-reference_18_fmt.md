# 16. 索引器

**摘要**

索引器允许将对象视为数组。它们的声明方式与属性相同，区别在于使用 `this` 关键字代替名称，并且其访问器接受参数。在下面的示例中，索引器对应一个名为 `data` 的对象数组，因此索引器的类型被设置为 `object`。

```csharp
class MyArray
{
    object[] data = new object[10];
    public object this[int i]
    {
        get
        {
            return data[i];
        }
        set
        {
            data[i] = value;
        }
    }
}
```

`get` 访问器返回对象数组中的指定元素，`set` 访问器将值插入到指定元素中。有了索引器，就可以创建该类的实例并将其用作数组，既可以获取元素，也可以设置元素。

```csharp
static void Main()
{
    MyArray a = new MyArray();
    a[5] = "Hello World";
    object o = a[5]; // Hello World
}
```

## 索引器参数

索引器的参数列表与方法类似，区别在于它必须至少有一个参数，并且不允许使用 `ref` 或 `out` 修饰符。例如，如果存在一个二维数组，可以将列索引和行索引作为单独的参数传递。

```csharp
class MyArray
{
    object[,] data = new object[10,10];
    public object this[int i, int j]
    {
        get { return data[i,j]; }
        set { data[i,j] = value; }
    }
}
```

索引参数不必是整数类型。对象同样可以作为索引参数传递。然后可以使用 `get` 访问器返回所传递对象所在的索引位置。

```csharp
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

这两种功能都可以通过重载索引器来实现。参数的类型和数量将决定调用哪个索引器。

```csharp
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

请记住，在实际程序中，访问器中应包含范围检查，以避免因尝试访问超出数组长度的元素而引发的异常。

```csharp
public object this[int i]
{
    get
    {
        return (i >= 0 && i < data.Length) ? data[i] : null;
    }
    set
    {
        if (i >= 0 && i < data.Length)
            data[i] = value;
    }
}
```