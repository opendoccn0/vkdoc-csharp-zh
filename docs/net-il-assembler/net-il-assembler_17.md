# 第 2 章

![图片](img/frontdot.jpg)

## 增强代码

在本章中，你将继续调整这个简单示例；也许你可以让它变得更好。本章将讨论“更好”的两个方面：第一，减少代码大小；第二，保护代码免受意外问题的影响。让我们从代码大小开始。

### 压缩代码

前一章提供的示例代码已经非常紧凑。如果你不信，可以做一个简单的实验：用你最喜欢的高级 Microsoft .NET 语言编写一个类似的应用程序，将其编译成可执行文件（并确保它能运行！），然后反汇编该可执行文件，并将结果与第 1 章提供的示例进行比较。现在，让我们尝试让代码更加紧凑。

首先，鉴于你现在已经了解了字段映射和作为占位符的值类型，你不再需要继续使用这项技术。如果 `sscanf` 接受 `string` 作为第一个参数，它同样可以接受 `string` 作为第二个参数。其次，你可以在 `IL` 指令集中使用某些“快捷方式”（本章稍后将讨论）。



我们来看一个稍作修改的简单示例（源文件 `Simple1.il`），如示例 2-1 所示。我用注释 `CHANGE!` 标出了感兴趣的部分。

***示例 2-1***. 经修改的 OddOrEven 示例应用程序

```
//----------- Program header
.assembly extern mscorlib { auto}
.assembly OddOrEven { }
.module OddOrEven.exe
//----------- Class declaration
.namespace Odd.or {
  .class public auto ansi Even
          extends[mscorlib]System.Object {
//----------- Field declaration
    .field public static int32val
//----------- Method declaration
    .method public static void check( ) cil managed{
      .entrypoint
      .locals init(int32Retval)
    AskForNumber:
      ldstr"Enter a number"
      call void[mscorlib]System.Console::WriteLine(string)
      call string[mscorlib]System.Console::ReadLine()
      ldstr"%d"// CHANGE!
      ldsflda int32Odd.or.Even::val
      call vararg int32sscanf(string, string,..., int32*)// CHANGE!
      stloc.0// CHANGE!
      ldloc.0// CHANGE!
      brfalse.s Error// CHANGE!
      ldsfld int32Odd.or.Even::val
      ldc.i4.1// CHANGE!
      and
      brfalse.s ItsEven// CHANGE!
      ldstr"odd!"
      br.s PrintAndReturn// CHANGE!
    ItsEven:
      ldstr"even!"
      br.s PrintAndReturn// CHANGE!
    Error:
      ldstr"How rude!"
    PrintAndReturn:
      call void[mscorlib]System.Console::WriteLine(string)
      ldloc.0// CHANGE!
      brtrue.s AskForNumber// CHANGE!
      ret
    }// End of method
  }// End of class
}// End of namespace
//----------- Calling unmanaged code
.method public static pinvokeimpl("msvcrt.dll" cdecl)
    vararg int32sscanf(string, string) cil managed preservesig{ }
```

程序头、类声明、字段声明和方法头看起来都一样。第一个修改出现在方法体中，原来加载全局字段 `Format` 地址的操作被替换为加载元数据字符串常量 `ldstr "%d"`。如前所述，你可以放弃定义和使用 ANSI 字符串常量作为调用 `sscanf` 的第二个参数，转而使用元数据字符串常量（内部以 Unicode 表示），并依靠 `P/Invoke` 提供的封送处理机制来完成必要的转换工作。

由于不再使用 ANSI 字符串常量，全局字段 `Format`、用作该字段类型的占位符值类型以及该字段映射到的数据声明都被省略了。你肯定已经注意到，在 `ILAsm` 中不需要显式声明元数据字符串常量；源代码中只要出现这样的常量，`ILAsm` 编译器就会自动发出这个元数据项。

由于改变了 `sscanf` 调用第二个参数的性质，你需要修改 `sscanf P/Invoke` 存根的签名，以便提供必要的封送处理。因此，你会看到 `sscanf` 的签名在方法声明和调用点都发生了变化。

另一组修改源于将局部变量加载/存储指令 `ldloc Retval` 和 `stloc Retval` 分别替换为指令 `ldloc.0` 和 `stloc.0`。

IL 为加载/存储列表中的前四个局部变量（编号 0 到 3）定义了特殊的操作码。这样做的好处是：规范形式的指令（`ldloc Retval`）编译为双字节操作码（FE 0C，即 `ldloc`）后跟一个两字节无符号短整型来索引局部变量（此处为 0），而 `ldloc.n` 指令编译为单字节操作码，不带参数。

你可能还会注意到，`check` 方法中的所有分支指令（`br`、`brfalse` 和 `brtrue`）都被替换为这些指令的短格式（`br.s`、`brfalse.s` 和 `brtrue.s`）。指令的标准（长）格式编译为操作码后跟一个 4 字节参数（对于分支指令，是相对于当前位置的偏移量），而短格式编译为操作码后跟一个 1 字节参数。这限制了分支的范围：从 IL 流的当前点向后最多 128 字节，向前最多 127 字节。但在本例中，由于方法很小，可以放心地切换到短格式。

对于所有类型的 IL 指令，都定义了带整型或无符号整型参数的短格式。因此，即使你声明了超过四个局部变量，只要局部变量的索引不超过 255，使用 `ldloc.s` 和 `stloc.s` 代替 `ldloc` 和 `stloc` 仍然可以节省几个字节。

生成 IL 代码的高级语言编译器会自动估算范围，并在每种特定情况下选择使用指令的长格式还是短格式。当然，`ILAsm` 编译器不会做这类事情。如果你指定了长指令或短指令，编译器就会按字面意思接受——你是老大，你应该更清楚。但如果你指定了短分支指令，却将目标标签放在范围之外，`ILAsm` 编译器会报错。

有一次，我的一位同事向我抱怨说 IL 汇编器显然无法编译 `ILDASM` 生成的代码。反汇编器和汇编器本应完全协同工作，所以我对此感到相当惊讶。一番简短调查后发现了一个残酷的事实。为了研究一种特殊的自动测试程序生成方法，我的同事正在编译用 Visual C# 和 Visual Basic 编写的初始程序，将生成的可执行文件反汇编，插入测试专用的 `ILAsm` 片段，然后将修改后的代码重新汇编成新的可执行文件。Visual C# 和 Visual Basic 编译器生成的初始可执行文件中的方法都很小，所以编译器发出的是短分支指令，这些指令在反汇编中自然原样显示。每次同事的自动工具在短分支指令及其目标标签之间插入了足够多的额外 `ILAsm` 代码后，该分支指令就（打个比方说）与它的目标标签挥手告别了。

示例中还需要注意一处修改：指令 `ldc.i4 1` 被替换为 `ldc.i4.1`。这里逻辑与 `ldloc Retval` 替换为 `ldloc.0` 相同；换句话说，这是为了去掉 4 字节整型参数的快捷操作码。`ldc.i4.n` 的快捷方式适用于 n 从 0 到 8，而 (–1) 可以使用操作码 `ldc.i4.m1` 加载。`ldc.i4` 指令的短格式 `ldc.i4.s` 适用于字节范围内的整数（–128 到 127）。

现在，从 Apress 网站复制源文件 `Simple1.il`，使用控制台命令 `ilasm simple1` 将其编译为可执行文件（`Simple1.exe`），并确保它的运行方式与 `Simple.exe` 完全相同。然后使用控制台命令 `ildasm simple.exe /bytes` 和 `ildasm simple1.exe /bytes` 并排反汇编这两个可执行文件。（`/bytes` 选项会使反汇编器显示构成 IL 流的实际字节值。）在两个 `ILDASM` 实例的树形视图中找到 `check` 方法，双击打开反汇编窗口，在其中比较同一方法的两种实现，看看代码压缩是否有效。

### 保护代码



到目前为止，我一直很有信心，从托管代码调用非托管函数 `sscanf` 时不会发生什么坏事，所以我就直接让你调用它。但谁知道非托管代码的阴影深处潜藏着怎样可怕的危险呢？我不知道。因此，我们应当采取措施，确保应用程序有序地运行。为此，我们使用异常处理机制，这对 C++ 和 Visual C# 程序员来说都是很熟悉的。

请看 示例 2-2 中对示例代码（源文件 `Simple2.il`）所作的微小改动。和之前一样，我用注释 `CHANGE!` 标记了修改之处。

***示例 2-2***．再次修改后的 Simple2.il

```
//----------- Program header
.assembly extern mscorlib { auto }
.assembly OddOrEven { }
.module OddOrEven.exe
//----------- Class Declaration
.namespace Odd.or{
  .class public auto ansi Even
            extends[mscorlib]System.Object {
//------------ Field declaration
    .field public static int32val
//------------ Method declaration
    .method public static void check( ) cil managed{
      .entrypoint
      .locals init(int32Retval)
    AskForNumber:
      ldstr"Enter a number"
      call void[mscorlib]System.Console::WriteLine(string)
      .try{// CHANGE!
        // Guarded block begins
        call string[mscorlib]System.Console::ReadLine()
        // pop // CHANGE!
        // ldnull // CHANGE!
        ldstr"%d"
        ldsflda int32Odd.or.Even::val
        call vararg int32sscanf(string, string,..., int32*)
        stloc.0
        leave.s DidntBlowUp// CHANGE!
        // Guarded block ends
      } // CHANGE!
      // CHANGE block begins! --->
      catch[mscorlib]System.Exception
      { // Exception handler begins
        pop
        ldstr"KABOOM!"
        call void[mscorlib]System.Console::WriteLine(string)
        leave.s Return
      } // Exception handler ends
    DidntBlowUp:
      // <--- CHANGE block ends!
      ldloc.0
      brfalse.s Error
      ldsfld int32Odd.or.Even::val
      ldc.i4.1
      and
      brfalse.s ItsEven
      ldstr"odd!"
      br.s PrintAndReturn
    ItsEven:
      ldstr"even!"
      br.s PrintAndReturn
    Error:
      ldstr"How rude!"
    PrintAndReturn:
      call void[mscorlib]System.Console::WriteLine(string)
      ldloc.0
      brtrue.s AskForNumber
    Return:// CHANGE!
      ret
    }// End of method
  }// End of class
}// End of namespace
//----------- Calling unmanaged code
.method public static pinvokeimpl("msvcrt.dll" cdecl)
      vararg int32sscanf(string, string) cil managed preservesig{ }
```

这些改动是什么？其中一项改动是将代码的“危险”部分放入所谓的 `try` 块（或受保护块）的范围内，这会提示运行时监视执行这段代码时抛出的异常。当发生任何不正常的事情（如内存访问冲突或引用未定义的类或方法）时，就会抛出异常。

```
.try{
  // Guarded block begins
  call string[mscorlib]System.Console::ReadLine()
  ldstr"%d"
  ldsflda int32Odd.or.Even::val
  call vararg int32sscanf(string, string,..., int32*)
  stloc.0
  leave.s DidntBlowUp
  // Guarded block ends
}
```

请注意，`try` 块以指令 `leave.s DidntBlowUp` 结束。该指令（`leave.s` 是 `leave` 的短格式）将计算流程切换到标记为 `DidntBlowUp` 的位置。你不能在此处使用分支指令，因为根据即时编译器严格执行的公共语言运行时异常处理机制规则，离开 `try` 块的唯一合法方式是通过 `leave` 指令。

这个限制是由 `leave` 指令执行的一个重要功能引起的：在切换计算流程之前，它会展开堆栈（移除当前堆栈上的所有项），如果这些项是对对象实例的引用，则会将其释放。这就是为什么你需要在使用 `leave` 指令之前将 `sscanf` 函数返回的值存储在局部变量 `Retval` 中；如果你试图稍后再做，这个值就会丢失。

`catch [mscorlib]System.Exception` 表示你打算拦截在受保护段内抛出的任何异常并处理该异常。

```
{
    ...
    leave.s DidntBlowUp
    // Guarded block ends
}
catch[mscorlib]System.Exception
{
  // Exception handler begins
    pop
    ...
}
```

因为你拦截的是 *任何* 异常，所以你指定了一个基托管异常类型（`[mscorlib]System.Exception`），所有托管异常类型都派生自该类型。从技术上讲，你可以称 `[mscorlib]System.Exception` 为“所有异常之母”，但恰当的术语就不那么口语化了：“所有异常的继承根”。

在 `catch` 子句中提及另一种更具体的异常类型（本例中是 `[mscorlib]System.NullReferenceException`）将表示你只准备处理这种特定类型的异常，而其他类型的异常应在其他地方处理。如果你希望为不同类型的异常设置不同的处理程序（这样更不容易出错，并且被认为是一种更好的编程风格），这种方法会很方便，这也是该机制被称为 *结构化* 异常处理的原因。

紧接在 `catch` 子句之后的是异常处理程序作用域（处理程序块）。

```
catch[mscorlib]System.Exception
{ // Exception handler begins
  pop
  ldstr"KABOOM!"
  call void[mscorlib]System.Console::WriteLine(string)
  leave.s Return
} // Exception handler ends
```

当异常被拦截并进入处理程序块时，堆栈上唯一存在的东西总是对被拦截异常的引用——一个异常类型的实例。在实现这个处理程序时，你不想费心分析捕获到的异常，所以你可以直接用指令 `pop` 将其丢弃。在这个简单的应用程序中，只需要知道发生了异常，而不必查看细节，这就足够了。

然后，你将字符串常量 `"KABOOM!"` 加载到堆栈上，使用控制台输出方法 `[mscorlib]System.Console::WriteLine(string)` 打印该字符串，并使用指令 `leave.s` 切换到标签 `Return`。“只能通过 `leave` 离开”的规则同样适用于处理程序块和 `try` 块。你不能简单地加载字符串 `"KABOOM!"` 到堆栈上然后离开到 `PrintAndReturn`；`leave.s` 指令会从堆栈中移除该字符串，导致没有任何东西可以调用 `WriteLine`。

那么，既然你要保护对非托管函数 `sscanf` 的调用，为什么要把前面的三条指令也包含在 `try` 块中呢？为什么不只在 `.try` 的作用域中包含对 `sscanf` 的调用？

```
ldstr"Enter a number"
call void[mscorlib]System.Console::WriteLine(string)
.try{
    // Guarded block begins
    call string[mscorlib]System.Console::ReadLine()
    ldstr"%d"
    ldsflda int32Odd.or.Even::val
    call vararg int32sscanf(string, string,..., int32*)
    stloc.0
    leave.s DidntBlowUp
    // Guarded block ends
}
```


### 小结

现在你已经知道如何编写更紧凑的 IL 代码，以及如何使用托管异常处理来保护它免于崩溃。托管异常处理在 .NET 编程中非常重要，因为 .NET Framework 类库中的托管方法（甚至单独的 IL 指令）通常会引发异常，而不是返回错误代码。

在下一章中，我将向你展示如何让 IL 编程变得不那么乏味。

## 第 3 章

![image](img/frontdot.jpg)

### 让编码更轻松

我不清楚你怎么样，但对我来说，一遍又一遍无休止地输入同样代码的乐趣远低于平均水平。让我们看看 ILAsm 2.0 或更高版本如何让这项工作不再那么繁琐。汇编器语法中有三个有用的扩展可以利用：别名、编译控制指令，以及当前类及其父类的特殊关键字。

### 别名

根据异常处理规则，受保护段（`try` 块）只能在方法栈为空时开始。在调用 `sscanf` 之前，最近的这样一个时机是在调用 `[mscorlib]System.Console::WriteLine(string)` 之后，该调用从栈中取走了字符串 `"输入一个数字"` 并且没有放回任何内容。由于紧接在调用 `sscanf` 之前的三条指令正在将调用参数压入栈，因此你必须在执行这些指令中的任何一条之前就开启受保护段。

也许你会对这个看似相当严格的限制感到困惑。为什么不能像在 C++ 中那样，在任意位置开始和结束一个 `try` 块呢？事实上，你可以用和 C++ 中相同的方式来做，但也好不到哪去。

高级语言编译器的工作方式是：高级语言中的每个完整语句都被编译为一条指令序列，该序列以栈空开始并以栈空结束。在 C++ 中，`try` 块看起来像这样：

```
try {
    Retval = sscanf(System.Console::ReadLine(),
                    "%d", &val);
}
```

高级语言编译器的这一特性非常普遍，以至于所有高级语言反编译器都使用指令序列中的这些栈空点来识别完整语句的开始和结束。

剩下的最后一项任务是测试保护机制。将 Apress 网站上的源文件 `Simple2.il` 复制到你的工作目录中，使用控制台命令 `ilasm simple2` 将其编译成可执行文件 `Simple2.exe`。测试它以确保它运行的结果与之前的示例完全相同。

现在让我们模拟非托管代码中的一场可怕灾难。将源文件 `Simple2.il` 加载到任意文本编辑器中，取消 `try` 块中指令 `pop` 和 `ldnull` 的注释，如下所示：

```
.try{
    // Guarded block begins
    call string[mscorlib]System.Console::ReadLine()
    pop
    ldnull
    ldstr"%d"
    ldsflda int32Odd.or.Even::val
    call vararg int32sscanf(string, string,..., int32*)
    stloc.0
    leave.s DidntBlowUp
    // Guarded block ends
}
```

指令 `pop` 从栈中移除 `ReadLine` 返回的字符串，而 `ldnull` 则加载一个空引用作为替代。该空引用被封送到非托管的 `sscanf` 作为一个空指针。`sscanf` 并未准备好接收它，会尝试解引用该空指针。平台操作系统将引发非托管异常 `Memory Access Violation`，该异常被公共语言运行时拦截并转换为托管异常 `System.NullReferenceException`，后者又被 `.try-catch` 保护机制捕获。然后应用程序将正常终止。

重新编译 `Simple2.il`，并尝试运行生成的可执行文件。你只会看到控制台上显示“KABOOM!”，不会出现更糟糕的结果。

然后你可以修改 `Simple.il` 或 `Simple1.il` 中的源代码，在调用 `System.Console::ReadLine` 之后添加同样的两条指令 `pop` 和 `ldnull`。重新编译源文件，看看在没有结构化异常处理保护的情况下它是如何运行的。


在上一章展示的示例 `Simple2.il` 中，控制台输入/输出的方法被调用了四次（一次输入，三次输出）。每次你都必须键入 `[mscorlib]System.Console::WriteLine` 或 `[mscorlib]System.Console::ReadLine`。在 ILAsm 1.0 和 1.1 中你没有选择，但在 ILAsm 2.0 或更高版本中，你可以使用*别名*，为方法、类等赋予新的短名称。

清单 3-1 展示了上一章中使用了别名的简单示例（源文件 `Simple3.il`）。另外，顺便提一下，我们趁此机会去掉不必要的默认声明。

清单 3-1. 使用别名的 Simple3.il

```
//----------- Program header
.assembly extern mscorlib{ auto}
.assembly OddOrEven { }
.module OddOrEven.exe
//----------- Aliasing
.typedef[mscorlib]System.Console as TTY
.typedef method void TTY::WriteLine(string) as PrintLine
//----------- Class Declaration
.class public Odd.Or.Even {
//------------ Field declaration
  .field public static int32val
//------------ Method declaration
  .method public static void check( ) {
    .entrypoint
    .locals init(int32Retval)
  AskForNumber:
    ldstr"Enter a number"
    call PrintLine
    .try{
      // Guarded block begins
      call string TTY::ReadLine()
      //pop
      //ldnull
      ldstr"%d"
      ldsflda int32Odd.Or.Even::val
      call vararg int32sscanf(string, string,..., int32*)
      stloc.0
      leave.s DidntBlowUp
      // Guarded block ends
    }
    catch[mscorlib]System.Exception
    {// Exception handler begins
      pop
      ldstr"KABOOM!"
      call PrintLine
      leave.s Return
    }// Exception handler ends
  DidntBlowUp:
    ldloc.0
    brfalse.s Error
    ldsfld int32Odd.Or.Even::val
    ldc.i4.1
    and
    brfalse.s ItsEven
    ldstr"odd!"
    br.s PrintAndReturn
  ItsEven:
    ldstr"even!"
    br.s PrintAndReturn
  Error:
    ldstr"How rude!"
  PrintAndReturn:
    call PrintLine
    ldloc.0
    brtrue.s AskForNumber
  Return:
    ret
  }// End of method
}// End of class
//------------ Calling unmanaged code
.method public static pinvokeimpl("msvcrt.dll" cdecl)
      vararg int32sscanf(string, string) preservesig{ }
```

紧接在程序头之后，我定义了类 `[mscorlib]System.Console` 及其方法 `WriteLine(string)` 的别名：

```
//----------- Aliasing
.typedef[mscorlib]System.Console as TTY
.typedef method void TTY::WriteLine(string) as PrintLine
```

ILASM 中的别名通过 `.typedef` 关键字引入；这与 C 语言中的 `typedef` 关键字类似。（注意，这与第 1 章中提到的 `TypeDef` 无关，后者是元数据表中描述类或值类型的条目。）可以为类、方法、字段或自定义特性定义别名。（自定义特性将在第 16 章中介绍。）一旦定义了别名，就可以在任何地方使用它来代替被别名的项。你可能已经注意到，第二个别名指令使用了第一个别名指令定义的别名。

当为方法定义别名时，其定义以关键字 `method` 开头，并包含被别名方法的完整名称和签名。为字段定义别名时采用相同的方式，但此时关键字当然是 `field`。为自定义特性定义别名暂时不需要你操心（因为我还没解释什么是自定义特性），所以我建议等到第 16 章再讨论。

别名是在模块范围内定义的，这意味着一旦定义了一个别名，就可以在该模块的任何地方使用它。这也意味着一旦定义了一个别名，就不能在该模块内重新定义它。这与 C++ 中由 `typedef` 指令提供的别名不同，后者可以限定在类或方法的范围内。

别名在使用之前必须在词法上先定义。

别名名称在模块内必须是唯一的；你不能将两个不同的东西都命名为，比如 `Foo`。另一方面，你可以多次为同一个项（类、方法、字段或自定义特性）定义别名。以下写法完全合法：

```
.typedef[mscorlib]System.Console as TTY
.typedef[mscorlib]System.Console as CON
...
    call void TTY::WriteLine(string)
...
    call void CON::WriteLine(string)
```

别名的一个有趣特性是它们能在往返过程（汇编和反汇编）中保留下来。如果你编译 `Simple3.il`，然后反汇编生成的文件 `Simple3.exe`，你会看到别名 `TTY` 和 `PrintLine` 依然存在并被使用。这是因为 ILAsm 编译器将所有别名存储在生成模块的元数据中，而反汇编器会查找并使用这些别名。

你可能还注意到我们去掉了 `.namespace` 指令，并直接使用类的全名声明了类 `Odd.Or.Even`。这是 ILAsm 2.0 或更高版本的另一个特性，在我看来它让程序员的工作更轻松，因为这样类的定义和引用就统一了。此外，使用 `.namespace` 指令会带来一些有趣的问题，比如：“如果我在命名空间 X.Y 内定义了一个全局方法 Z，我应该将这个方法称为 `X.Y::Z` 吗？”（答案是不，你直接称它为 Z；命名空间仅用于类。）

当然，这并不意味着 ILAsm 2.0+ 不理解 `.namespace` 指令。ILAsm 2.0+ 完全向后兼容，这意味着它可以编译之前版本能编译的源代码。

### 编译控制指令

那些用 C/C++ 编程过的读者（我猜想这占了本书读者的大多数）可能对诸如 `#include`、`#define`、`#ifdef` 等有用的预处理器指令怀有怀旧之情。各位朋友，高兴吧，因为 ILAsm 2.0+ 支持其中一些指令。不，它不支持所有指令；那太多了。

清单 3-2 展示了该示例的一些轻微修改（源文件 `Simple4.il`）。

清单 3-2. Simple4.il

```
// #defineUSE_MAPPED_FIELD
// #defineBLOW_UP
//----------- Program header
.assembly extern mscorlib{ auto}
.assembly OddOrEven { }
.module OddOrEven.exe
//----------- Aliasing
.typedef[mscorlib]System.Console as TTY
.typedef method void TTY::WriteLine(string) as PrintLine
//----------- Class Declaration
.class public Odd.Or.Even {
//------------ Field declaration
  .field public static int32val
//------------ Method declaration
  .method public static void check( ) {
    .entrypoint
    .locals init(int32Retval)
  AskForNumber:
    ldstr"Enter a number"
    call PrintLine
    .try{
      // Guarded block begins
      call string TTY::ReadLine()
#ifdef BLOW_UP
      pop
      ldnull
#endif
```


```il
#ifdef USE_MAPPED_FIELD
      ldsflda valuetype CharArray8 Format
      ldsflda int32 Odd.Or.Even::val
      call vararg int32 sscanf(string, int8*,..., int32*)
#else
      ldstr "%d"
      ldsflda int32 Odd.Or.Even::val
      call vararg int32 sscanf(string, string,..., int32*)
#endif
      stloc.0
      leave.s DidntBlowUp
      // Guarded block ends
    }
    catch [mscorlib]System.Exception
    { // Exception handler begins
      pop
      ldstr "KABOOM!"
      call PrintLine
      leave.s Return
    } // Exception handler ends
  DidntBlowUp:
    ldloc.0
    brfalse.s Error
    ldsfld int32 Odd.Or.Even::val
    ldc.i4.1
    and
    brfalse.s ItsEven
    ldstr "odd!"
    br.s PrintAndReturn
  ItsEven:
    ldstr "even!"
    br.s PrintAndReturn
  Error:
    ldstr "How rude!"
  PrintAndReturn:
    call PrintLine
    ldloc.0
    brtrue.s AskForNumber
  Return:
    ret
  } // End of method
} // End of class
#ifdef USE_MAPPED_FIELD
//----------- Global items
.field public static valuetype CharArray8 Format at FormatData
//----------- Data declaration
.data FormatData = bytearray(25 64 00 00 00 00 00 00)
//----------- Value type as placeholder
.class public explicit value CharArray8 { .size8  }
//----------- Calling unmanaged code
.method public static pinvokeimpl("msvcrt.dll" cdecl)
    vararg int32 sscanf(string, int8*) preservesig { }
#else
//------------ Calling unmanaged code
.method public static pinvokeimpl("msvcrt.dll" cdecl)
      vararg int32 sscanf(string, string) preservesig { }
#endif
```

此示例展示了如何使用条件编译指令 `#ifdef`、`#else` 和 `#endif`。你只需取消注释 `#define USE_MAPPED_FIELD` 指令，即可切换回将格式字符串作为字节数组传递给 `sscanf`（如第 1 章中的示例 `Simple.il` 所示）。如果你取消注释 `#define BLOW_UP` 指令，你将能够模拟非托管代码中的可怕灾难（如第 2 章中的示例 `Simple2.il` 所示）。

ILAsm 2.0+ 编译器支持的编译控制指令包括：

*   `#include "MyHeaderFile.il"`：实际上将文件 `MyHeaderFile.il` 的内容插入到当前位置。我说“实际上”是因为 ILAsm 2.0+ 的编译控制指令并不是真正的预处理指令，因此不会像 C/C++ 编译那样生成中间预处理文件。相反，ILAsm 编译器遇到 `#include` 指令时，会暂停解析当前源文件并切换到被包含的文件。处理完被包含的文件后，编译器恢复对当前文件的解析。注意，被包含文件的名称必须放在双引号中。不支持 `#include <MyHeaderFile.il>` 的形式。编译器会在当前目录和包含路径中查找被包含的文件，包含路径可以通过命令行选项 `/INC=<include_path>` 或环境变量 `ILASM_INCLUDE` 指定。或者，你可以在 `#include` 指令本身中指定被包含文件的路径。在这种情况下，即使指定了包含路径，编译器也不会去搜索。如果找不到被包含的文件，编译器将中止编译。
*   `#define SYM1`：定义名为 `SYM1` 的编译控制符号。只能在源代码中定义编译控制符号；没有命令行选项来设置这些符号（是的，我知道这是一个遗漏）。
*   `#define SYM2 "SomeText"`：定义名为 `SYM2` 的替换符号，其内容为 `"SomeText"`。内容必须始终放在引号内。编译器会将源代码中出现的每一处 `SYM2` 替换为 `SomeText`。替换符号的内容可以是任意内容，但不能是语法单元（如数字、名称或关键字）的一部分，只能是完整的语法单元或这些单元的组合。例如，你可以这样写：

```il
    #define MyFld " int32 Odd.Or.Even::val"
    ...
    ldsflda MyFld
```

*   `#undef SYM1`：取消定义名为 `SYM1` 的编译控制符号或替换符号。在此指令之后的词法范围内，你不能在代码中使用 `SYM1`。但你可以通过另一条 `#define` 指令重新定义 `SYM1`，并在其后再次使用它。
*   `#ifdef SYM`：如果定义了符号 `SYM`，则编译后续代码。
*   `#ifndef SYM`：如果未定义符号 `SYM`，则编译后续代码。
*   `#else`：我想我不需要解释这个。
*   `#endif`：结束 `#ifdef`/`#ifndef` 或 `#ifdef`/`#ifndef`-`#else` 代码块。你可以像在 C/C++ 中一样嵌套条件编译块。

### 引用当前类及其相关类

在类 `Odd.Or.Even` 的成员方法 `check` 中，你必须将此类本身的成员字段写成 `Odd.Or.Even::val`，这难道不显得愚蠢吗？

ILAsm 2.0+ 提供了三个特殊关键字来引用当前类、当前类的父类，以及如果当前类是嵌套类时的外层类（详见第 7 章）。

关键字 `.this` 表示当前类（不是类的当前实例，不像 C++ 或 C# 中的 `this` 关键字）。在类作用域之外使用时，此关键字会导致编译错误。在示例代码中，你可以使用

```il
ldsflda int32 .this::val
```

来代替

```il
ldsflda int32 Odd.Or.Even::val
```

关键字 `.base` 表示当前类的父类。此关键字也只能在类作用域内使用，并且该类必须有一个父类（显式或隐式的 `extends` 子句）。在示例中我没有使用对 `Odd.Or.Even` 类父类的引用，但此类引用通常在代码中很多。例如，`Odd.Or.Even` 类没有构造函数，因为它只有静态成员，所以不需要实例化它。但大多数类都有构造函数，并且类构造函数的第一步必须调用父类的构造函数。即使你不需要在类构造期间做任何特殊操作，如果你打算实例化该类，你仍然需要一个默认构造函数。下面的示例定义了一个默认构造函数，在 IL 编程中非常有用：

```il
#define DEFLT_CTOR
   " .method public specialname void .ctor()
      { ldarg.0; call instance void .base:: .ctor(); ret;}"
```

（你注意到分号了吗？ILAsm 2.0+ 允许使用分号来提高源代码的可读性，例如当你希望将多个指令放在同一行时。分号不是必需的，除了美化作用外没有任何功能。）

在定义了 `DEFLT_CTOR` 符号之后，你可以在每次需要声明某个类的默认构造函数时使用它，如下所示：

```il
.class public A.B.C extends X.Y.Z
{
  DEFLT_CTOR
  ...
}
.class public D.E extends [mscorlib]System.Object
{
  DEFLT_CTOR
  ...
}
```

你能使用别名（`.typedef` 指令）来定义 `DEFLT_CTOR` 吗？不能，因为 `DEFLT_CTOR` 的定义包含 `.base`，而 `.base` 仅在类作用域内定义，并且在不同的类作用域中表示不同的类。这是 `.typedef` 和 `#define` 指令之间的主要区别：前者为某个元数据项（类、方法、字段、自定义属性）提供替代名称，而后者只是提供“一段命名的文本”以插入源代码中，并根据上下文进行解释。

关键字 `.nester` 表示嵌套类的外层类。**嵌套类** 是在另一个类的作用域内定义的类（详见第 7 章）。此关键字只能在嵌套类的作用域内使用。

### 总结

请不要忘记，本章讨论的功能仅在 ILAsm 2.0+ 中受支持。


