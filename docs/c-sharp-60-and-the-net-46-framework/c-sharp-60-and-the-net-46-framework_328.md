# 关于目标类名的说明

请注意，在调用 `Target` 属性时，目标类（`SimpleMath`）的名称当前*并未*显示。原因在于你的 `BinaryOp` 委托指向的是一个*静态方法*，因此没有可供引用的对象！不过，如果你将 `Add()` 和 `Subtract()` 方法改为非静态（只需删除 `static` 关键字），就可以创建 `SimpleMath` 类的实例，并通过对象引用来指定要调用的方法。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Simple Delegate Example *****\n");

  // .NET 委托也可以指向实例方法。
  SimpleMath m = new SimpleMath();
  BinaryOp b = new BinaryOp(m.Add);

  // 显示此对象的相关信息。
  DisplayDelegateInfo(b);

  Console.WriteLine("10 + 10 is {0}", b(10, 10));
  Console.ReadLine();
}
```

在这种情况下，你将看到如下输出：

```
***** Simple Delegate Example *****

Method Name: Int32 Add(Int32, Int32)
Type Name: SimpleDelegate.SimpleMath
10 + 10 is 20
```

![Image](img/image01664.jpeg) **注意** `SimpleDelegate` 项目位于 `Chapter 10` 子目录中。

