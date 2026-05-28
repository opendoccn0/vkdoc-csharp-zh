# 十六、索引器

`索引器`允许一个对象被当作一个数组。它们以与属性相同的方式声明，只是使用了关键字`this`而不是名称，并且它们的访问器接受参数。在下面的例子中，索引器对应于一个名为`data`的对象数组，因此索引器的类型被设置为`object`:

```cs
class Array
{
  object[] data = new object[10];
  public object this[int index]
  {
    get { return data[index]; }
    set { data[index] = value; }
  }
}
```

`get`访问器从对象数组中返回指定的元素，而`set`访问器将值插入到指定的元素中。有了索引器，就可以创建该类的一个实例，并将其用作数组来获取和设置元素。

```cs
static void Main()
{
  Array a = new Array();
  a[5] = "Hello World";
  object o = a[5]; // Hello World
}
```

## 索引器参数

索引器的参数列表类似于方法的参数列表，只是它必须至少有一个参数，并且不允许使用`ref`或`out`修饰符。例如，如果有一个二维数组，列和行索引可以作为单独的参数传递。

```cs
class Array
{
  object[,] data = new object[10, 10];
  public object this[int i, int j]
  {
    get { return data[i, j]; }
    set { data[i, j] = value; }
  }
}
```

`index`参数不必是整数类型。对象也可以像索引参数一样被传递。然后可以使用`get`访问器返回传递的对象所在的索引位置。

```cs
class Array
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

```cs
class Array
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

请记住，在真正的程序中，范围检查应该包含在访问器中，以避免因试图超出数组长度而导致的异常。

```cs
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

## 范围和指数

C# 8 引入了两个新的操作符来对集合(比如数组)进行切片。范围运算符(`x..y`)指定元素范围的开始和结束索引。这种操作的结果可以直接用于循环或存储在`System.Range`类型中。

```cs
int[] b = { 1, 2, 3, 4, 5 };
foreach (int n in b[1..3]) {
  System.Console.Write(n); // "23"
}

System.Range range = 0..3; // 1st to 3rd
foreach (int n in b[range]) {
  System.Console.Write(n); // "123"
}
```

在 C# 8 中引入的第二个操作符被命名为 hat 操作符(`^`)。它用作前缀，从数组末尾开始计算索引。可以使用该系统存储索引。`System.Index`类型。

```cs
string s = "welcome";
System.Index first = 0;
System.Index last = ^1;
System.Console.WriteLine($"{s[first]}, {s[last]}"); // "w, e"
```

这两个运算符可以在同一个表达式中组合使用，如下例所示。请注意，范围运算符的起点或终点都可以省略，以包含所有剩余的元素。

```cs
string s = "welcome";
System.Console.WriteLine(s[^4..]); // "come"
```