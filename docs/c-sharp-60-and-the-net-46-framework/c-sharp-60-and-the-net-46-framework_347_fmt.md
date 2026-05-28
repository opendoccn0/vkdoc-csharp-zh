# 重写 `System.Object.Finalize()`

在极少数情况下，如果你确实构建了一个使用非托管资源的 C# 类，你显然希望确保底层内存以可预测的方式释放。假设你创建了一个名为 `SimpleFinalize` 的新 C# 控制台应用程序项目，并插入了一个名为 `MyResourceWrapper` 的类，该类使用了一个非托管资源（无论它是什么），并且你想要重写 `Finalize()`。在 C# 中这样做的一个奇怪之处在于，你不能使用预期的 `override` 关键字来实现。

```
class MyResourceWrapper
{
  // 编译时错误！
  protected override void Finalize(){ }
}
```

相反，当你想要配置自定义的 C# 类类型以重写 `Finalize()` 方法时，你可以使用（类似 C++ 的）析构函数语法来达到相同的效果。这种重写虚方法的替代形式的原因是，当 C# 编译器处理终结器语法时，它会自动在隐式重写的 `Finalize()` 方法中添加大量必要的基础结构（稍后会展示）。

C# 终结器看起来类似于构造函数，因为它们与其定义所在的类同名。此外，终结器以波浪号（`~`）为前缀。与构造函数不同，终结器从不使用访问修饰符（它们是隐式 `protected` 的），从不接受参数，并且不能被重载（每个类只能有一个终结器）。

## 自定义终结器示例

以下是为 `MyResourceWrapper` 自定义的终结器，它将在被调用时发出系统蜂鸣声。显然，这个例子仅用于教学目的。一个真实的终结器除了释放任何非托管资源外，不会做其他任何事情，并且*不会*与其他托管对象交互，即使是当前对象引用的对象也不行，因为你不能假设在垃圾回收器调用你的 `Finalize()` 方法时它们仍然存活。

```
// 通过终结器语法重写 System.Object.Finalize()。
class MyResourceWrapper
{
  ~MyResourceWrapper()
  {
    // 在此处清理非托管资源。

    // 销毁时发出蜂鸣声（仅用于测试目的！）
    Console.Beep();
  }
}
```

## 检查编译器生成的 IL 代码

如果你使用 `ildasm.exe` 检查这个 C# 析构函数，你会看到编译器插入了一些必要的错误检查代码。首先，你的 `Finalize()` 方法范围内的代码语句被放置在一个 `try` 块内（参见第 7 章）。相关的 `finally` 块确保无论 `try` 范围内遇到任何异常，你的基类的 `Finalize()` 方法都将始终执行。

```
.method family hidebysig virtual instance void
  Finalize() cil managed
{
  // 代码大小       13 (0xd)
  .maxstack  1
  .try
  {
    IL_0000:  ldc.i4 0x4e20
    IL_0005:  ldc.i4 0x3e8
    IL_000a:  call
    void [mscorlib]System.Console::Beep(int32, int32)
    IL_000f:  nop
    IL_0010:  nop
    IL_0011:  leave.s IL_001b
  }  // 结束 .try
  finally
  {
    IL_0013:  ldarg.0
    IL_0014:
      call instance void [mscorlib]System.Object::Finalize()
    IL_0019:  nop
    IL_001a:  endfinally
  } // 结束处理程序
  IL_001b:  nop
  IL_001c:  ret
} // 结束 MyResourceWrapper::Finalize 方法
```

## 测试终结器

如果你随后测试 `MyResourceWrapper` 类型，你会发现当应用程序终止时会发出系统蜂鸣声，因为 CLR 会在 `AppDomain` 关闭时自动调用终结器。

```
static void Main(string[] args)
{
  Console.WriteLine("***** 终结器趣谈 *****\n");
  Console.WriteLine("按回车键关闭此应用程序");
  Console.WriteLine("并强制 GC 为此 AppDomain 中创建的可终结对象调用 Finalize()");
  Console.ReadLine();
  MyResourceWrapper rw = new MyResourceWrapper();
}
```

![图片](img/image01664.jpeg) **源代码** `SimpleFinalize` 项目包含在`第 13 章`子目录中。