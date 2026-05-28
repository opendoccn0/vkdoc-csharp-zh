# 字符串类型详解

如第 4 章中详细解释的那样，`引用类型`是在垃圾回收托管堆上分配的对象。默认情况下，当对引用类型执行相等性测试时（通过 C# 的`==`和`!=`运算符），如果引用指向内存中的同一个对象，将返回`true`。然而，尽管`string`数据类型确实是一种引用类型，但相等运算符已被重新定义为比较`string`对象的`值`，而不是它们所引用的内存中的对象。

```csharp
static void StringEquality()
{
  Console.WriteLine("=> String equality:");
  string s1 = "Hello!";
  string s2 = "Yo!";
  Console.WriteLine("s1 = {0}", s1);
  Console.WriteLine("s2 = {0}", s2);
  Console.WriteLine();

  // Test these strings for equality.
  Console.WriteLine("s1 == s2: {0}", s1 == s2);
  Console.WriteLine("s1 == Hello!: {0}", s1 == "Hello!");
  Console.WriteLine("s1 == HELLO!: {0}", s1 == "HELLO!");
  Console.WriteLine("s1 == hello!: {0}", s1 == "hello!");
  Console.WriteLine("s1.Equals(s2): {0}", s1.Equals(s2));
  Console.WriteLine("Yo.Equals(s2): {0}", "Yo!".Equals(s2));
  Console.WriteLine();
}
```

C# 相等运算符对`string`对象执行区分大小写、逐字符的相等性测试。因此，`"Hello!"`不等于`"HELLO!"`，也不等于`"hello!"`。此外，请记住`string`和`System.String`之间的联系，您可以使用`String`的`Equals()`方法以及内置的相等运算符来测试相等性。最后，由于每个字符串字面量（如`"Yo"`）都是一个有效的`System.String`实例，您可以从固定字符序列中访问字符串相关的功能。

## 字符串是不可变的

`System.String`的一个有趣特性是，在您为`string`对象分配初始值后，字符数据`无法更改`。乍一看，这似乎完全是谎言，因为您总是将字符串重新分配给新值，并且`System.String`类型定义了许多似乎以某种方式修改字符数据的方法（例如大写和小写）。然而，如果您更仔细地观察幕后发生的事情，您会注意到`string`类型的方法实际上是在返回一个修改格式后的新`string`对象。

```csharp
static void StringsAreImmutable()
{
  // Set initial string value.
  string s1 = "This is my string.";
  Console.WriteLine("s1 = {0}", s1);

  // Uppercase s1?
  string upperString = s1.ToUpper();
  Console.WriteLine("upperString = {0}", upperString);

  // Nope! s1 is in the same format!
  Console.WriteLine("s1 = {0}", s1);
}
```

如果您检查下面的相关输出，可以验证原始`string`对象（`s1`）在调用`ToUpper()`时并未被大写。相反，您会得到一个修改格式后的`副本`。

```
s1 = This is my string.
upperString = THIS IS MY STRING.
s1 = This is my string.
```

当您使用 C# 赋值运算符时，同样的不可变性法则也适用。为了说明这一点，实现以下`StringsAreImmutable2()`方法：

```csharp
static void StringsAreImmutable2()
{
  string s2 = "My other string";
  s2 = "New string value";
}
```

现在，编译您的应用程序并将程序集加载到`ildasm.exe`中（参见第 1 章）。以下输出显示了如果您为`StringsAreImmutable2()`方法生成 CIL 代码时会发现的内容：

```
.method private hidebysig static void StringsAreImmutable2() cil managed
{
  // Code size 14 (0xe)
  .maxstack 1
  .locals init ([0] string s2)
  IL_0000:  nop
  IL_0001:  ldstr       "My other string"
  IL_0006:  stloc.0
  IL_0007:  ldstr       "New string value"
  IL_000c:  stloc.0
  IL_000d:  ret
} // end of method Program::StringAreImmutable2
```

尽管您尚未检查 CIL 的低级细节，但请注意对`ldstr`（加载字符串）操作码的多次调用。简单来说，CIL 的`ldstr`操作码在托管堆上加载一个新的`string`对象。之前包含值`"My other string"`的`string`对象最终将被垃圾回收。

那么，您究竟应该从这一见解中得出什么结论？简而言之，如果滥用`string`类，尤其是在执行字符串连接或处理大量文本数据时，它可能效率低下并导致代码臃肿。如果您需要表示基本的字符数据，例如美国社会安全号码、名字或姓氏，或应用程序中使用的简单文本片段，`string`类是最佳选择。

然而，如果您正在构建一个大量使用频繁变化的文本数据的应用程序（例如文字处理程序），那么使用`string`对象来表示文字处理数据将是一个坏主意，因为您很可能会（并且通常是间接地）最终创建不必要的字符串数据副本。那么，程序员该怎么办？很高兴您问到这个问题。

## `System.Text.StringBuilder`类型

鉴于`string`类型在滥用时可能效率低下，.NET 基类库提供了`System.Text`命名空间。在这个（相对较小的）命名空间中，有一个名为`StringBuilder`的类。与`System.String`类一样，`StringBuilder`定义了允许您替换或格式化段的方法，例如。当您想在 C# 代码文件中使用此类型时，第一步是确保在代码文件中导入以下命名空间（对于新的 Visual Studio 项目，这应该已经完成）：

```csharp
// StringBuilder lives here!
using System.Text;
```

`StringBuilder`的独特之处在于，当您调用此类型的成员时，您直接修改对象的内部字符数据（使其更高效），而不是获取修改格式后的数据副本。当您创建`StringBuilder`的实例时，您可以通过众多`构造函数`之一提供对象的初始启动值。如果您不熟悉构造函数，只需理解构造函数允许您在应用`new`关键字时创建一个具有初始状态的对象。考虑以下`StringBuilder`的用法：

```csharp
static void FunWithStringBuilder()
{
  Console.WriteLine("=> Using the StringBuilder:");
  StringBuilder sb = new StringBuilder("**** Fantastic Games ****");
  sb.Append("\n");
  sb.AppendLine("Half Life");
  sb.AppendLine("Morrowind");
  sb.AppendLine("Deus Ex" + "2");
  sb.AppendLine("System Shock");
  Console.WriteLine(sb.ToString());
  sb.Replace("2", " Invisible War");
  Console.WriteLine(sb.ToString());
  Console.WriteLine("sb has {0} chars.", sb.Length);
  Console.WriteLine();
}
```

在这里，我构造了一个初始值为`"**** Fantastic Games ****"`的`StringBuilder`。如您所见，我向内部缓冲区追加内容，并且可以随意替换或删除字符。默认情况下，`StringBuilder`最初只能容纳 16 个或更少字符的字符串（但必要时会自动扩展）；然而，这个默认起始值可以通过额外的构造函数参数来更改。

```
// Make a StringBuilder with an initial size of 256.
StringBuilder sb = new StringBuilder("**** Fantastic Games ****", 256);
```

如果您追加的字符超过指定的限制，`StringBuilder`对象会将其数据复制到一个新实例中，并将缓冲区按指定限制增长。

## 字符串插值