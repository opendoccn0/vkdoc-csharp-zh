# 显示每个实例的类型
Console.WriteLine("scopeTest instance is {0}", scopeTest)
Console.WriteLine("scopeTest2 instance is {0}", scopeTest2)
```

**图 7–6.** 显示实例，展示了作用域控制的效果

### 构造函数作为魔术方法

IronPython 通过使用所谓的*魔术方法*来支持构造函数。魔术方法因其仅通过被调用就能自动提供对象功能的能力而得名，它们扮演着多种角色；有些与对象的创建有关，有些与迭代有关，有些与比较有关，等等。涵盖 IronPython 中所有的魔术方法超出了本章的范围，但我们将在必要时介绍重要的方法。

![Image 100](img/index-215_1.jpg)

第 7 章 ■ 通过 IronPython 编写脚本

对于许多开发者来说，第一个（当然也是关键的）例子是类构造函数。在 C# 中，类的构造函数通常是类名，根据类的需求提供零个或多个参数。在 IronPython 中，构造函数是魔术方法，因此采用`__init__(self)`的形式。

所有 IronPython 的魔术方法都以两个下划线（`_`）字符作为前缀和后缀。请注意，构造函数是一个方法，需要传递`self`（我们接下来将讨论这个要求）。清单 7–6 演示了使用`__init__`魔术方法创建构造函数，图 7–7 显示了该代码的输出。

**清单 7–6.** 为 IronPython 类创建构造函数

```
class Test:
    def __init__(self):
        print "Test class instanced."
    def Method(self):
        print "Method called."

instance = Test()
instance.Method()
```

**图 7–7.** 使用构造函数，这是一个魔术方法

### `self`

在迄今为止的示例中，每个方法签名至少需要一个变量作为参数：`self`。

在 IronPython 中，所有方法都必须在其签名中将`self`作为第一个参数。如果你定义了一个没有提供`self`变量的方法，IronPython 将抛出一个错误，指示该方法不接受参数，但提供了 1 个参数（`self`在方法调用中被隐式传递）。

![Image 101](img/index-216_1.jpg)

第 7 章 ■ 通过 IronPython 编写脚本

清单 7–7 展示了一个不接受`self`的方法示例，图 7–8 演示了在这种情况下解释器将返回的错误。

**清单 7–7.** 尝试创建一个不接受`self`的方法

```
class Test:
    def Method():
        return "This method was called successfully."

instance = Test()
instance.Method()
```

**注意** 在 IronPython 中，`self`类似于 C# 中的关键字`this`。区别在于，在 IronPython 中定义`self`变量是一个要求，而在 C# 中`this`是隐式的。

**图 7–8.** 如果不接受`self`，代码将无法执行，因为方法签名与预期不匹配。

尽管`self`预期出现在方法签名的第一位，但它当然不必是唯一提供的参数；清单 7–8 演示了方法签名中`self`之后用逗号分隔的参数列表，图 7–9 演示了参数的成功传递以及`self`变量的隐式性质。

![Image 102](img/index-217_1.jpg)

第 7 章 ■ 通过 IronPython 编写脚本

**清单 7–8.** `self`预期是第一个参数，但不一定是唯一参数

```
class Test:
    def Method(self, input):
        print "You entered", input

instance = Test()
instance.Method("some text.")
```

**图 7–9.** 方法签名的工作方式与 C# 相同，但有一个保留的变量位置。

`self`变量在访问特定类中的属性和方法时也很重要。例如，如果我们修改`Method()`部分以调用一个名为`DoWork()`的新方法，我们必须使用`self`变量来成功引用它。清单 7–9 使用`self`变量来调用`Test`类的`DoWork()`方法（结果如图 7–10 所示）。

**清单 7–9.** 我们可以通过依赖`self`来访问`DoWork()`

```
class Test:
```



## 排版后的内容

```python
def Method(self):
    self.DoWork()

def DoWork(self):
    print "Method() called DoWork()."

instance = Test()
instance.Method()
```

![Image 103](img/index-218_1.jpg)

## 第 7 章 ■ 通过 IronPython 进行脚本编程

**图 7–10.** 使用 `self` 访问类中的成员

最后，尽管在 IronPython 开发者中，使用 `self` 是预期且常见的约定，但你并非必须使用这个词；它是一个持有实例引用的变量，其名称本身并无特殊含义。因此，如果需要，你可以将其改为其他名称。

`代码清单 7–10` 展示了使用 `foo` 代替 `self` 来实现相同效果的方法，代价是打破了约定（结果如图 7–11 所示）。

**代码清单 7–10.** 虽然不推荐，但你可以使用不同于 `self` 的变量名

```python
class Test:
    def Method(foo, input):
        foo.DoWork(input)

    def DoWork(bar, input):
        print "You entered", input

instance = Test()
instance.Method("some text.")
```

![Image 104](img/index-219_1.jpg)

**图 7–11.** `self` 作为变量名没有特殊含义，如果需要可以更改。

> **警告** 如果你将 `self` 改为其他名称，IronPython 显然不会报错，但除非你有充分的理由，否则这样做可能得不偿失，会损失代码的清晰度和约定俗成的规范。

## 异常处理

IronPython 支持 `try/catch` 方式的异常处理，这对 .NET 开发者来说非常熟悉。IronPython 使用 `except` 代替 `catch` 关键字。`try/except` 块用于帮助管理应用程序运行时可能出现的错误。

如果我们在 IronPython 中尝试除以 0，会得到一个 `ZeroDivisionError` 异常，告知我们发生了严重错误，程序会立即停止执行。将此操作包装在 `try/except` 块中并不能阻止错误发生，但它提供了一种在不中止应用程序其余部分的情况下做出响应的机会，如 `代码清单 7–11` 所示。你可以在图 7–12 中看到结果。

**代码清单 7–11.** 将敏感操作包装在 `try/except` 块中

```python
class Test:
    def CauseError(self):
        try:
            print 0 / 0
        except:
            print "Exception caught."
```

![Image 105](img/index-220_1.jpg)

```python
instance = Test()
instance.CauseError()
```

**图 7–12.** `try/except` 块允许对错误条件做出响应，而无需终止执行。

`代码清单 7–11` 中的 `except` 块虽然功能可用，但过于宽泛；它会捕获 `try` 块中代码抛出的任何异常。这种方法的局限性在于，我们无法根据实际抛出的异常类型提供上下文相关的逻辑分支。例如，如果抛出了 `ZeroDivisionError` 异常，我们可能希望向用户发送与其他异常不同的响应。

与传统的 .NET 语言一样，IronPython 允许过滤异常，优先匹配到最具体的异常类型。因此，合理的做法是组织 `except` 块，将最可能（且最具体）的异常放在前面，然后逐步过渡到最通用的异常。

在 `代码清单 7–12` 中，`ZeroDivisionError` 异常出现在最前面；如果我们将其放在通用的 `except` 块之后，它将永远不会被触发。运行此代码的结果如图 7–13 所示。

**代码清单 7–12.** 使用 `Except` 块处理特定异常

```python
class Test:
    def CauseError(self):
        try:
            print 0 / 0
        except ZeroDivisionError:
            print "Unable to divide a number by zero."
        except:
            print "General exception caught."
```

![Image 106](img/index-221_1.jpg)

```python
instance = Test()
instance.CauseError()
```

**图 7–13.** 由于捕获了更具体的异常，通用的 `except` 块永远不会被触发。

IronPython 还支持 `finally` 块，无论触发何种异常，它都会执行，如 `代码清单 7–13` 所示。这是释放资源和关闭连接的合适位置（除此之外还有其他用途），因为你可以保证该块内的代码一定会运行。运行此代码的结果如图 7–14 所示。

> **注意** 我特别提到这两个操作，是因为从历史上看，如果管理不当，它们会导致应用程序崩溃。

**代码清单 7–13.** 使用 `Except` 块处理特定异常

```python
class Test:
    def CauseError(self):
        try:
            print 0 / 0
        except ZeroDivisionError:
            print "Unable to divide a number by zero."
        except:
            print "General exception caught."
        finally:
            print "Executed regardless of exceptions."

instance = Test()
instance.CauseError()
```

![Image 107](img/index-222_1.jpg)

**图 7–14.** 无论是否抛出异常，`finally` 块中的代码都会执行。

## 条件逻辑、迭代器和集合

在 IronPython 中，如果自定义对象提供了一个名为 `__iter__(self)` 的魔法方法，允许返回元素集合中的增量项，则该对象支持迭代。许多内置类型已经提供了此功能；`代码清单 7–14` 中的代码展示了一组字符串对象，按存储顺序迭代显示（结果如图 7–15 所示）。

> **提示** .NET Framework 提供了一个接口 `IEnumerable`，可以实现该接口来为自定义对象提供迭代功能。

**代码清单 7–14.** 迭代字符串对象的元组

```python
class Test:
    def IterateElements(self):
        elements = ("hydrogen", "helium", "lithium", "beryllium", "boron")
        for element in elements:
            print element

instance = Test()
instance.IterateElements()
```

![Image 108](img/index-223_1.jpg)

> **提示** `elements` 变量实际上包含一个元组；在 IronPython 中，元组是不可变对象。它们的行为类似于列表，列表的形式是 `variableName = [element, ..., element]`。相比之下，列表是可变的。语言中的具体例子是字符串和字典；字符串是字符的元组，因此是不可变的，而字典是可变的。

**图 7–15.** 迭代元素元组

该语言还支持 `if/then/else` 结构形式的条件逻辑（尽管 IronPython 的形式是 `if *conditions*: ... else:`），如 `代码清单 7–15` 所示。运行代码的结果如图 7–16 所示。

**代码清单 7–15.** 迭代字符串对象元组并条件检查特定元素

```python
class Test:
    def IterateElements(self):
        elements = ("hydrogen", "helium", "lithium", "beryllium", "boron")
        for element in elements:
            if element == "lithium":
                print "Found lithium during iteration."
            else:
                print "Element", element, "is not a match for lithium."

instance = Test()
instance.IterateElements()
```

![Image 109](img/index-224_1.jpg)

**图 7–16.** 对特定字符串进行条件检查

## 访问器和修改器

在旧版本的 IronPython 中，属性（访问器和修改器）是通过传统的 Python 方式实现的，这需要重写两个魔法方法：`__getattr__` 和 `__setattr__`。这种方法存在技术问题，包括（但不限于）性能和实现简便性。幸运的是，随着语言的发展，属性也得到了改进，产生了一种更自然的语法，C# 开发者应该会感到有些熟悉（尽管略显冗长）。



IronPython 要求我们为属性定义一些信息。具体来说，我们必须同时定义访问器和修改器方法，并执行一个属性的赋值操作，该属性根据需要映射这些方法。例如，考虑清单 7-16 中的类；`getName(self)` 和 `setName(self, name)` 分别是访问器和修改器。它们各自操作一个名为 `name` 的变量，该变量在第 6 行被声明为一个属性；正是在这一点上，这些方法被正确地映射到了该变量上。结果如图 7-17 所示。

![Image 110](img/index-225_1.jpg)

**清单 7-16.** 为测试类定义一组属性

```
class Test:
    def getName(self):
        return self.__name

    def setName(self, name):
        self.__name = name

    name = property(getName, setName)

instance = Test()
instance.name = "Alan"  # 修改器；调用 setName() 方法
print instance.name     # 访问器；调用 getName() 方法
```

**图 7-17.** 在 IronPython 类中使用属性

## 程序集编译

虽然我们不会重点讨论向第三方分发代码，但随着你进一步使用 IronPython，这仍可能成为现实。在许多情况下，将源代码直接分发给外部世界既不是一个好主意，也不被你的组织允许。

IronPython 支持编译为动态链接库（DLL）或可执行文件。

> **注意** 创建的 DLL 和 EXE 是 .NET 程序集，而非原生代码。

### 将 IronPython 代码编译为 DLL

将 IronPython 代码直接作为基于文本的脚本文件分发绝非必需；IronPython 解释器提供了一种将源代码编译为 DLL 的方法。此功能通过 `clr.CompileModules()` 方法暴露；使用它，我们可以指定要包含的文件以及所需的输出文件。

为了便于组织，让我们创建一个文件夹来存储脚本。我们将这个位置创建在 CMS 之外，很大程度上是为了确保核心项目与将要应用于其上的可扩展性元素之间实现物理分离。对于这些示例，我假设你在 C 盘根目录下有一个名为 `IronPython` 的文件夹。有了位置后，将清单 7-17 中的代码添加到该文件夹内一个名为 `test.py` 的文件中。我们不会在 CMS 中编译任何 IronPython 代码；相反，我们只是看看如何从解释器内部进行编译。

**清单 7-17.** 一个将被编译为 DLL 的简单 IronPython 文件

```
from System import *

def Test(self):
    Console.WriteLine("This is compiled IronPython code")
```

现在打开一个 IronPython 解释器实例。你首先需要发出 `import clr` 命令才能使用 `CompileModules()` 方法。该方法接受所需的输出文件，后跟参数，指示在生成程序集时要包含哪些文件。要生成一个名为 `test.dll` 的文件，我们需要向解释器发出以下命令（参见图 7-18 了解解释器会话示例）：

```
clr.CompileModules("C:\\IronPython\\test.dll", "C:\\IronPython\\test.py")
```

> **提示** 为了演示目的，我使用了每个相关对象的完全限定路径。如果你计划在这方面进行任何实际工作，请修改你的环境路径以节省时间。

![Image 111](img/index-227_1.jpg)

![Image 112](img/index-227_2.jpg)

**图 7-18.** 将 IronPython 代码编译为 DLL

至此，我们有了一个以 DLL 形式存在的完整 .NET 程序集。如果你有兴趣探索为实现此目的而生成的 IL，请在 `test.dll` 文件上运行 `ILDASM`，并探索各个节点，如图 7-19 所示。值得注意的是，实现 IronPython 应用程序预期功能所需的 IL 代码量相当大。

**图 7-19.** 使用 ILDASM 探索由编译 IronPython 代码生成的 IL

### 将 IronPython 代码编译为可执行文件

如果需要，你可以将 IronPython 代码编译为 Windows 可执行文件。我们不会在这个主题上花费太多时间，因为这不是我们在 CMS 中会用到的东西，但可能是你将来想要探索的内容。

![Image 113](img/index-228_1.jpg)

假设我们有一个名为 `test.py` 的文件，它定义了 Windows 应用程序的必要结构（包括入口点等），我们可以使用位于 IronPython 安装目录下 `Tools/Scripts` 文件夹中的 `pyc.py` 脚本将其编译为可执行文件，如图 7-20 所示。`pyc.py` 脚本接受编译中涉及的文件，并允许你定义入口点和目标类型。

**图 7-20.** 编译 IronPython 可执行文件稍微复杂一些。

## 在 CMS 中构建脚本功能

IronPython 作为 CMS 的脚本语言是一个极好的选择。除了是流行（且稳定）的 Python 语言的 .NET 实现之外，它还拥有清晰、简洁的特性和风格，非常适合快速开发任务。像 IronRuby 这样的语言作为替代方案存在，但 IronPython 可以说是其中最成熟的。

虽然我们已经介绍了如何将 IronPython 代码编译为程序集，但 CMS 中所需的功能是，我们希望能够对单个内容片段或在可嵌入级别进行有限的脚本编写。这可能涉及保存到文件系统的 IronPython 脚本文件（这将是系统管理员和开发人员执行的任务），或者通过最终用户创建的内联脚本来完成（我们将为他们提供有限的 API 和对 `Page` 对象本身的访问权限）。

### API 考量

正如我们稍后将看到的，CMS 为 IronPython 脚本编写功能敞开了大门。对于开发人员来说，这很棒；如果需要，我们可以访问 `Page` 对象，并且可以像在 C# 中一样以相同的灵活性和控制度执行操作。

硬币的另一面是，由于这种开放的特性，滥用和出现问题的可能性呈指数级增长，特别是如果允许非开发人员访问的话。如果一个 IronPython 脚本可以访问 `Page` 对象，那么该脚本能做的事情就没有上限了。

通过限制 IronPython 脚本的作用域，这个问题可以得到一定程度的缓解，如清单 7-18 所示。如果我们建立某种静态类或扩大作用域，脚本可能会影响多个页面或产生其他意想不到的后果。即使作用域有限，通过提供对 `Page` 对象的访问，仍然存在滥用的可能性。

与任何面向公众的 API 一样，由于我们将系统的内部结构暴露给潜在的未知方，因此需要权衡利弊并考虑安全性。就本章的讨论而言，我们将对 IronPython 脚本持乐观态度。这有两个原因：首先，如果我们不预先强制执行许多约束，代码会更清晰、更集中。知道我们可能需要约束，在这一点上就足够了。其次，剩余代码的目的是展示在 CMS 中使用 IronPython 作为脚本语言所能实现的强大功能和能力。

请记住，你可能希望在自己的实现中进一步锁定事物。现在的主要重点是学习如何应用该语言来实现我们所需的功能。



为了实现这一目标，我们需要能够在`C#`中动态执行`IronPython`代码，这直接取决于在应用程序中托管`IronPython`引擎的能力。该引擎通过`ScriptEngine`类暴露，并与`ScriptScope`对象直接配对，后者定义了可能需要在代码中来回传递的变量的作用域。

`清单 7-18`中的代码是`CMS`中`Scripting`类的实现。它位于`Business`库中名为`Scripting`的文件夹内。构造函数设置了引擎和变量作用域的实例，并提供了执行内联脚本以及已持久化脚本的方法。

**`清单 7-18`** 一个用于处理`IronPython`脚本执行的`Scripting`类

```csharp
using System;
using System.Configuration;
using Microsoft.Scripting;
using Microsoft.Scripting.Hosting;
using IronPython.Hosting;

namespace Business.Scripting
{
    public class Scripting
    {
        private ScriptEngine _engine;
        private ScriptScope _scope;

        /// <summary>
        /// 构造函数；自动创建 ScriptEngine 和 ScriptScope 的实例
        /// </summary>
        public Scripting()
        {
            _engine = Python.CreateEngine();
            _scope = _engine.CreateScope();
        }

        /// <summary>
        /// 从 web.config 指定的位置执行 IronPython 脚本。
        /// </summary>
        /// <param name="fileName">脚本文件的名称。</param>
        /// <param name="className">要实例化的类。</param>
        /// <param name="methodName">要执行的方法。</param>
        /// <param name="parameters">方法成功执行所需的任何参数。</param>
        /// <returns>动态类型；由脚本返回的信息（如果有）决定。</returns>
        public dynamic ExecuteFile(string fileName, string className, string methodName,
            [ParamDictionary] params dynamic[] parameters)
        {
            try
            {
                _engine.ExecuteFile(ConfigurationManager.AppSettings["ScriptsFolder"] + @"\"
                    + fileName, _scope);
                var classObj = _scope.GetVariable(className);
                var classInstance = _engine.Operations.Call(classObj);
                var classMethod = _engine.Operations.GetMember(classInstance, methodName);
                dynamic results;
                if (parameters != null)
                {
                    results = _engine.Operations.Call(classMethod, parameters);
                }
                else
                {
                    results = _engine.Operations.Call(classMethod);
                }
                return results;
            }
            catch
            {
                return null;
            }
        }

        /// <summary>
        /// 执行任意长度的 IronPython 脚本。
        /// </summary>
        /// <param name="script">IronPython 代码本身。</param>
        /// <returns>动态类型；由脚本返回的信息（如果有）决定。</returns>
        public dynamic Execute(string script)
        {
            try
            {
                return _engine.Execute(script, _scope);
            }
            catch
            {
                return null;
            }
        }
    }
}
```

`Execute()`方法接受一个字符串对象形式的脚本，并在不接受任何额外参数的情况下执行它。这意味着该脚本是一个自包含的`IronPython`代码单元；例如，你可以包含一个执行特定计算并将结果返回给调用类的脚本。相比之下，`ExecuteFile()`方法则从文件系统运行脚本。

这里有一些值得注意的有趣之处。首先，每个脚本执行方法的返回类型都是`dynamic`，正如我们讨论过的，这是`.NET 4`中的新特性。请记住，`dynamic`类型实际上是一个占位符，代表一个将在运行时解析的静态类型。以这种方式使用它的好处是，它提供了极其健壮且简洁的代码。你也可以选择基于泛型来构建这个类，例如`Scripting<string> script = new Scripting<string>()`。总的来说，尽管这种方法功能上可行，但与使用新的`dynamic`类型相比，它需要编写更多代码，而回报却更少。



# 排版后的文本

处理内联脚本的代码与处理特定文件的代码截然不同。在`ExecuteFile()`方法中，我们关注作用域、类名、方法和参数。`ScriptScope`将在页面的生命周期内有效，然后过期；如果该类被定义为静态的，我们对作用域内数据的更改将影响当前浏览该站点的每个其他用户。将作用域限制在页面的生命周期内，可以在脚本之间强制执行一些逻辑隔离。

同样值得注意的是，此类中期望在 CMS 的`web.config`文件中有一个设置，用于定义基于文件系统的脚本的位置；该属性应命名为`ScriptsFolder`。当我们想要直接从驱动器上的文件夹打开脚本并通过`ExecuteFile()`方法运行它时，这一点就变得相关了。

### 处理层之间的脚本文件

由于 CMS 中的多个层需要基于 IronPython 脚本执行任务，因此在`CommonLibrary`项目中创建一个名为`ScriptedFile`的实体是有意义的，该实体将定义进入所述脚本的必要属性，如清单 7-19 所示。请注意，构造函数接受一个动态参数数组；我们很快就会看到传入对当前 ASP.NET `Page`对象的引用的效果。

***清单 7-19.** CommonLibrary 项目中的一个实体，将引用特定的脚本文件*

```
using System;

namespace CommonLibrary.Entities
{
    public class ScriptedFile
    {
        public string fileName { get; set; }
        public string className { get; set; }
        public string methodName { get; set; }
        public dynamic[] parameters { get; private set; }

        public ScriptedFile(dynamic[] parameters)
        {
            this.parameters = parameters;
        }
    }
}
```

### 为 CMS 页面调用脚本

清单 7-20 中的代码相当长，代表了`content.aspx.cs`的代码；回想一下，所有公共 CMS 页面都是通过此页面传递的。与加载和操作脚本相关的新部分已被突出显示；关于添加了什么（以及为什么）的讨论将在代码本身之后进行。请注意，`content.aspx.cs`页面中任何不需要为处理 IronPython 脚本而修改的方法都已从清单 7-20 中排除。

***清单 7-20.** CommonLibrary 项目中的一个实体，将引用特定的脚本文件*

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Data.SqlClient;
using System.Linq;
using System.Web;
using System.Web.Security;
using System.Web.UI;
using System.Web.UI.HtmlControls;
using System.Web.UI.WebControls;
using System.Web.UI.WebControls.WebParts;
using System.Xml.Linq;
using CommonLibrary.Entities;
using Business;
using Business.Scripting;

public partial class content : System.Web.UI.Page
{
    private Scripting _scriptEngine;
    private string _script;
    private List<ScriptedFile> _scriptFiles;

    protected void Page_Load(object sender, EventArgs e)
    {
        // 初始化 IronPython 脚本和文件列表
        _script = String.Empty;
        _scriptFiles = new List<ScriptedFile>();

        if (Request.QueryString["id"] != null)
        {
            Guid id = new Guid(Request.QueryString["id"]);
            form1.Action = HttpContext.Current.Request.RawUrl.ToString().ToLower();
            LoadTemplate(id);
            LoadContent(id);
            ExecuteScripts();

            // 根据可用的插件修改页面
            var business = new Business.Plugins();
            var embeddables = business.ExecuteEmbeddablePlugins(this);
            foreach (var embed in embeddables)
            {
                this.Controls.Add(embed);
            }
        }
        else
        {
            return;
        }
    }

    /// <summary>
    /// 加载页面的模板。
    /// </summary>
    /// <param name="id">页面的 ID</param>
    private void LoadTemplate(Guid id)
    {
        List<TemplateRow> template = Business.Templates.LoadTemplate(id);
        foreach (var t in template)
        {
            LoadBuckets(t.bucketControl, t.embeddableControl);
            foreach (var script in t.scriptFiles)
            {
                _scriptFiles.Add(script);
            }
        }
    }
}
```



/// 加载页面的内容。
/// </summary>
/// <param name="id">页面的 ID</param>
private void LoadContent(Guid id)
{
    List<ContentRow> content = Business.Content.LoadContent(id);
    foreach (var c in content)
    {
        LoadBuckets(c.bucketControl, c.embeddableControl);
        foreach (var script in c.scriptFiles)
        {
            _scriptFiles.Add(script);
        }
    }
}

/// <summary>
/// 加载一个 IronPython 解释器，并为此内容执行 IP 脚本。
/// </summary>
private void ExecuteScripts()
{
    _scriptEngine = new Scripting();
    dynamic[] parameters = new dynamic[1];
    parameters[0] = Page;
    // 遍历所有附加到此页面的 .py 脚本
    foreach (var script in _scriptFiles)
    {
        _scriptEngine.ExecuteFile(script.fileName, script.className, script.methodName, script.parameters);
    }
    // 执行任何内联脚本
    _scriptEngine.Execute(_script);
}

大多数更改应该相当直接。我们定义了变量来保存内联脚本信息，以及一个脚本文件列表及其需要调用的相关信息。请注意，`ExecuteScripts()` 方法被自动配置为将当前 `Page` 对象的引用传递到系统内的任何脚本中。这是一个非常有意义的设计选择；通过将对 `Page` 对象的引用传递给脚本，脚本现在可以完全控制最终页面，并能够对其进行重大修改。

### 一个简单的脚本示例

清单 7-21 展示了 IronPython 脚本体验可以多么简单（却又有效）；我们实际上已经掌握了控制权，可以像在 C# 中传统操作那样对页面进行操作。清单 7-21 使用 `FindControl()` 方法识别页面上的特定存储桶。回顾第 2 章，每个存储桶都包含一个名为 `embeddables` 的 `PlaceHolder` 控件，该控件用于容纳页面可能需要的特定可嵌入子控件。脚本识别出存储桶中的这个 `PlaceHolder`，并将一个特定的用户控件加载到其中。

**清单 7-21.** 使用页面引用将控件加载到最终层次结构中

```
class Test:
    def Method(self, page):
        header = page.FindControl("header").FindControl("embeddables")
        header.Controls.Add(page.LoadControl("~/core/embeddables/tags.ascx"))
        subnav = page.FindControl("subnav").FindControl("embeddables")
        subnav.Controls.Add(page.LoadControl("~/core/embeddables/article.ascx"))
```

为了测试目的，我们可以在 `content.aspx.cs` 页面中修改 `ExecuteScripts()` 方法，使用一组硬编码的值。假设清单 7-21 中的代码存在于 CMS 的 `web.config` 文件中定义的 `\Plugins\Scripts` 文件夹中，那么清单 7-22 中的修改将在正常的页面生命周期中自动执行它。

**清单 7-22.** 为测试目的硬编码脚本

```
/// <summary>
/// 加载一个 IronPython 解释器，并为此内容执行 IP 脚本。
/// </summary>
private void ExecuteScripts()
{
    _scriptEngine = new Scripting();
    dynamic[] parameters = new dynamic[1];
    parameters[0] = Page;
    _scriptFiles.Add(new ScriptedFile(parameters) { className = "Test", fileName = "test.py", methodName = "Method"});
    // 遍历所有附加到此页面的 .py 脚本
    foreach (var script in _scriptFiles)
    {
        _scriptEngine.ExecuteFile(script.fileName, script.className, script.methodName, script.parameters);
    }
    // 执行任何内联脚本
    _scriptEngine.Execute(_script);
}
```

最后，我们可以在图 7-21 中看到脚本操作的结果。该脚本已按预期在每个存储桶中有效地加倍了控件数量。

![Image 114](img/index-236_1.jpg)

**图 7-21.** IronPython 脚本已修改页面控件层次结构。

## 总结

从 IronPython 语言和语法概述开始，我们涵盖了开发人员经常使用的一些关键领域和特性。虽然对整个语言进行详尽讨论超出了单个章节的范围，但所涵盖的细节足以开始以有意义且有用的方式在 CMS 中进行脚本编写。我们讨论并实现了对 `content.aspx.cs` 页面的修改，以便在将页面交付给用户时加载并执行脚本，最后我们通过构建一个简单的脚本结束了本章，该脚本将用户控件加载到特定页面中的特定位置。

# 第 8 章

## 性能调优、配置和调试

*“当真相是你有一个复杂的系统，并且有时需要一段时间才能让所有组件和平共处时，很容易抱怨‘bug’。”*
——道格·瓦格斯

尽管 .NET 4 使开发复杂系统变得更加简单，但事实仍然是 CMS 可能是一个非常消耗资源的实体。发现性能问题最糟糕的地方是在生产环境中，当 Web 服务器停止响应时。在本章中，我们将探讨一些确保用户从系统获得最佳体验的方法，探索如何建立基准性能指标以查看新代码随时间推移的影响，并了解 Visual Studio 2010 的新调试功能，这些功能可以使追踪问题变得更容易、更快速。

## CMS 对性能的定义

性能调优是一组看似简单实则深奥且微妙的任务。对于 CMS，我们关注两个关键因素：延迟和吞吐量。这些因素构成了性能的全貌，关系到用户如何看待我们的系统，以及确定支持他们的基础设施需求。

### 延迟

对于最终用户来说，延迟*就是*性能；它是完成一个操作所需的时间。用 CMS 的术语来说，延迟是系统加载页面并将其交付给最终用户所需的时间。

> **提示** 著名的 Web 可用性顾问雅各布·尼尔森发现，要让用户认为某个操作是“即时”发生的，用户操作与系统响应之间的时间必须为 1/10 秒或更短。

从财务角度看，亚马逊发现页面加载时间每增加 1/10 秒，销售额就会下降 1%。您可以在尼尔森的博客 http://www.useit.com/alertbox/timeframes.html 和微软的实验平台 http://exp-platform.com/Documents/IEEEComputer2007OnlineExperiments.pdf 上阅读更多关于这些发现的内容。

不幸的是，这个时间可能受到许多我们无法控制的因素的影响，例如用户相对于服务器的地理位置、客户端的网络性能等。这样看来，延迟不仅可以被认为是完成单个任务所需的时间，也可以被认为是完成构成更大任务的子任务所需的时间。

我们可以通过确保高效编码、正确释放资源以及在系统多个层级运行设计良好的缓存系统来合理缓解这些问题。

### 吞吐量

CMS 性能的另一半是吞吐量，即系统在给定时间单位内可以成功完成的操作数量。

例如，大量用户请求一个编码不佳、会泄漏资源的页面，会迅速拖慢服务器，降低服务器每秒能够成功交付的页面数量。随着吞吐量下降，延迟增加，页面到达客户端所需的时间越来越长，直到网站最终完全崩溃。

## 建立基准



# 建立基准的目的

为网站性能建立一套基准指标的目的是评估性能随时间的变化（无论好坏）；这种比较被称为*基准测试*。因此，保持基准在一段时间内的一致性和不变性至关重要。

> **注意** 在哪些情况下需要重新建立基准？例如，网站不再运行于单台机器上，而是通过负载均衡器分布在五台机器上（或反之）。可能添加了反向代理，或者网络连接进行了升级或降级。由于某些基本条件发生了变化，需要重新建立基准，才能使基准测试指标具有意义。

### 组件基准与系统基准

在测量延迟方面，我们注意到可以从任务或其更小的子任务角度进行区分。用 CMS 的术语来说，这意味着我们可以在系统（或页面）级别、可嵌入组件级别以及介于两者之间的许多层级上建立基准。

考虑到创建 CMS 页面所涉及的控制项可能变化多端，本章将主要侧重于建立系统基准，同时指出测试更独立组件的机会。

# Web 容量分析工具

微软提供了一款名为 `WCAT` 的出色免费工具，它是“Web 容量分析工具”的缩写。该应用程序旨在提供多种配置选项，可用于模拟从轻度到极端的各种流量条件，并提供有用（且清晰）的指标，供开发者用来跟踪系统性能随时间的变化。

### 安装 WCAT

`WCAT` 可从微软下载中心获取，它是 Internet 信息服务 6.0 资源工具包的一部分。尽管名称如此，它们同样适用于 IIS7。这些工具可在 `http://www.microsoft.com/downloads/details.aspx?FamilyID=56FC92EE-A71A-4C73-B628–ADE629C89499&displaylang=en` 找到。

> **警告** Cassini（Visual Studio 自带的内部 Web 服务器）不足以作为此类工作的测试平台；请在 IIS 中为 CMS 设置一个站点，并使用专用的 .NET 4 应用程序池。

## WCAT 概念

从逻辑和物理上讲，`WCAT` 分为一个**控制器**和一个或多个*客户端*。控制器负责与客户端通信，指示它们可以开始发起请求，并处理有关被测网站性能的数据，以向用户提供有用的指标。

`WCAT` 客户端抽象了连接的概念，允许创建大量可与服务器通信的虚拟客户端。例如，如果创建了两个 `WCAT` 实例，每个实例配置为 50 个用户，那么服务器将处理 100 个并发连接。通过这种方式，`WCAT` 将客户端概念分为两部分：“物理客户端”是实际的 `WCAT` 客户端实例，而“虚拟客户端”则由物理客户端创建。这种方法允许在需要时对网站施加显著的负载。

> **警告** 在本章中，我假设你在同一台机器上运行 CMS 和 `WCAT`。

使用至少两台机器是可能的（也是更可取的），因为该过程相当耗费资源，但假设每个人都有各种可用的高性能机器也不现实。概念和方法都是相同的，但要使数字真正符合实际，要知道跨机器分布是更好的解决方案。

![图片 115](img/index-240_1.jpg)

### 配置

`WCAT` 设置的一半在于特定测试所使用的配置文件中。该文件是一个纯文本文件，每行包含一个设置；它用于定义与控制器及其行为相关的设置。

为 CMS 创建配置文件非常简单。安装 IIS 6.0 资源工具包后，在**开始** > **所有程序**下将出现客户端和控制器的条目。单击 **WCAT 控制器**，将打开一个包含 `WCAT` 环境设置的命令窗口，如图 8-1 所示。

***图 8-1.** WCAT 控制器命令提示符*

> **注意** 如果你使用的是 32 位版本的 Windows，路径将是 `\Program Files\` 而不是 `\Program Files (x86)\`。

尽管你可以将配置文件保存在任何位置，但这里我们将其放在与 `WCAT` 控制器可执行文件相同的文件夹中。使用你喜欢的文本编辑器，创建一个名为 `cms_baseline.cfg` 的文件，内容如清单 8-1 所示。

***清单 8-1.** CMS 的示例 WCAT 配置*

```
Warmuptime 10s
Duration 60s
CooldownTime 20s
NumClientMachines 2
NumClientThreads 30
```

清单 8-1 中与时间相关的参数均以秒为单位指定，但如有需要，你也可以使用分钟和小时。对于任何 `WCAT` 测试，都可以包含预热期、测试持续时间和冷却期。

> **警告** 与多线程和并行性的注意事项类似，性能测试非常主观，且特定于测试条件。你可能只需要 5 秒就能在本地主机上充分启动 CMS，而另一台机器可能需要 15 秒。我提供的值在我的机器上有效，并留有一定的误差范围，但建立基准可能需要针对你的特定环境进行独特设置。

预热期为服务器提供了完全初始化应用程序的机会。在预热期间，`WCAT` 将添加虚拟客户端，直到达到最大值（`NumClientMachines × NumClientThreads`）。大多数 .NET 开发者都熟悉应用程序加载时即时编译器带来的初始延迟；这个预热期有助于补偿这一点。根据经验，10 秒在我测试过的应用程序上似乎效果良好。

测试持续时间顾名思义；在此期间，服务器将根据我们下一步将创建的场景文件，被大量请求所冲击。

冷却期允许长时间运行的请求完成执行，有助于确保提供的指标尽可能准确。我通常分配大约 20 秒，即使在服务器条件紧张的情况下，这通常也足以让所有请求终止。

### 场景

`WCAT` 设置的另一半在于特定测试所使用的场景文件中。该文件也是一个纯文本文件，每行包含一个设置；它用于定义与 `WCAT` 客户端行为相关的设置。此类设置的示例包括被请求的页面或资源、用于发起请求的 HTTP 动词等。

![图片 116](img/index-242_1.jpg)

通过 IIS 资源打开一个 `WCAT` 客户端命令提示符。你应该会看到如图 8-2 所示的屏幕。

***图 8-2.** WCAT 客户端命令提示符*

与配置文件类似，我们将场景文件放在与 `WCAT` 控制器可执行文件相同的文件夹中。使用你喜欢的文本编辑器，创建一个名为 `cms_baseline_scenario.cfg` 的文件，内容如清单 8-2 所示。

***清单 8-2.** CMS 的示例 WCAT 场景*

```
SET Server = "localhost"
SET Port = 80
SET Verb = "GET"
Set KeepAlive = true
NEW TRANSACTION
classId = 1
Weight = 100
NEW REQUEST HTTP
URL = "/"
```



# 性能调优、配置与调试

此文件中的设置应当相当直观；我们将使用 `GET` 动词向 `localhost` 的 80 端口发起请求，并在整个测试过程中复用相同的 TCP 连接（称为*持久连接*）。此事务是该测试的唯一事务，占用了 100% 的测试时间。我们将请求位于 `http://localhost/` 的 CMS 主页。

![图 117](img/index-243_1.jpg)

> **提示** 通常，现代浏览器支持持久 HTTP 连接，因为创建新连接的成本很高；然而，它们会在给定不活动时间后自动超时以释放资源。如果大量客户端在不支持持久连接的情况下到达，请随意关闭 `KeepAlive` 参数以查看性能影响。

## 对 CMS 运行 WCAT 测试

创建配置和场景文件后，我们可以运行测试，查看 CMS 的基准性能。在 WCAT 控制器窗口中，键入以下命令：`wcctl -a localhost -c cms_baseline.cfg -s cms_baseline_scenario.cfg`

这将启动 WCAT 控制器，如图 8-3 所示。请注意，控制器正在等待 2 个物理客户端（每个客户端有 30 个虚拟客户端）在测试开始前建立通信。

***图 8-3.** WCAT 控制器正在等待客户端通信。*

如果您尚未打开两个独立的 WCAT 客户端命令提示符，则需要打开它们。准备好后，在每个提示符中键入以下命令以启动客户端：`wcclient localhost`

> **注意** 测试将在预期数量的客户端成功连接后才会开始。

客户端应通知您它正在等待控制器的指令，如图 8-4 所示。

![图 118](img/index-244_1.jpg)

![图 119](img/index-244_2.jpg)

***图 8-4.** WCAT 客户端已连接并等待指令继续。*

## 解读性能结果

测试完成后，您应在客户端和控制器中看到与各自相关的统计通知。聚合结果出现在控制器中，如图 8-5 所示。

> **注意** 我测试的页面是专门创建的，包含中等数量的数据库连接的可嵌入控件；它近似于典型企业主页的结构。

***图 8-5.** WCAT 测试结果*

基于这些结果，有好消息也有坏消息。好消息是，在 60 秒内的 885 个总请求中，所有请求都返回了 `200 OK` 响应，表明没有服务器错误或其他问题。坏消息是，服务器每秒仅处理 18 个请求，数据传输速率约为每秒 90 KB，这总体而言非常低。

## 使用缓存提升 CMS 性能

有整本书专门讨论如何提升 Web 应用程序（即使是静态不变的应用程序）的性能。潜在的调整涵盖了应用程序的各个方面，从 JavaScript 在页面上的放置顺序到图像在服务器上的存储方式。

并非所有调整都难以实施或耗时；仅缓存一项就能对 CMS 性能产生巨大影响。

### HTTP.sys 与 OutputCache

提升性能的最简单方法之一是应用有效的缓存策略。过早实施缓存通常会掩盖严重的性能问题，但即使是最好的代码，最终也会达到性能极限，因为在给定系统中，任务 X、Y 和 Z 需要特定的完成时间。

缓存不常更改的页面可以通过简单地消除这些步骤的执行并返回先前请求生成的结果，来显著改善服务器健康状况和用户体验。我们可以在 IIS 的两个层面处理和配置这一点：`HTTP.sys` 和 .NET `OutputCache`。

> **注意** 使用诸如 `Memcached` 之类的分布式系统来存储 CMS 数据与此类缓存不同，因为 `Memcached` 用于加速请求中信息的检索，而该请求本身并未被缓存。

`HTTP.sys` 和 `OutputCache` 构成了一个更高级别的缓存，分别存在于操作系统和服务器层面。

`HTTP.sys` 驱动程序在 IIS 6.0 中引入，是一个**内核模式**设备驱动程序，用于侦听网络上的 HTTP 请求并处理 IIS 与客户端之间的通信；IIS 6.0 和 IIS 7.0 都依赖此驱动程序来处理 HTTP 请求。将内核模式缓存与 .NET 的 `OutputCache`（在*用户模式*下运行）相结合，可以使站点更好地应对流量高峰和持续的高负载。内核模式与用户模式操作的具体区别将在本章后面讨论。

> **提示** 无需深入讨论执行模式的底层细节，在用户模式下维护缓存意味着什么？用户模式缓存直接驻留在与应用程序关联的工作进程中，因此速度极快。通常最好将用户模式缓存和内核模式缓存结合起来，因为内核模式本身无法支持需要用户模式功能的特性，例如 .NET 身份验证。在启用内核模式缓存但特性不受支持的情况下，内容将在不被缓存的情况下提供。

![图 120](img/index-246_1.png)

IIS 7.0 提供了一个 `OutputCache` 选项，可以在其中配置用户模式和内核模式缓存。图 8-6 显示了此窗口。

***图 8-6.** 启用用户模式缓存和内核模式缓存*

> **警告** 通常，盲目地缓存图 8-6 中配置的所有内容并不是一个好主意；例如，将资源用于缓存每隔几周才被查看一次的页面意义不大。IIS 7.0 允许您在非常精细的级别上自定义特定类型资源的缓存方式，但出于本讨论的目的，我想展示两个极端情况（不缓存任何内容与缓存所有内容）。

## 基准测试 CMS 性能

我们之前为 CMS 建立了一组基准性能指标，未应用任何特定的性能调整；CMS 能够以大约每秒 90 KB 的数据速率提供大约每秒 18 个请求。

![图 121](img/index-247_1.jpg)

现在，我们已经应用了一项旨在提升系统性能的更改，可以重新运行本章前面相同的测试，并比较结果，以了解效果是积极的、消极的还是中性的。

图 8-7 显示了在 CMS 上后续运行的结果。

***图 8-7.** 缓存显著提升了 CMS 性能。*

通过一个小的 IIS 调整，对 `localhost` 的请求增加到大约每秒 1170 个，数据传输速率约为每秒 5811 KB。从性能角度来看，CMS 在同一时间段内处理的请求和数据量是之前的 65 倍（总共成功交付了 58,246 个页面）。

诚然，并非每个页面都可以在更改之前被缓存；搜索页面、用户评论列表和其他类型的内容必须能够定期更新。考虑到这一点，那些无法缓存的页面将因为缓存了不常更改的页面而拥有显著更多的可用资源。

## 配置注意事项



# 性能调优、配置与调试

除了大规模性能问题外，在将 CMS 部署到生产（甚至测试）环境时，还可能出现一些与配置相关的额外考量。

让我们探讨其中几个问题，它们为何可能成为关注点，以及如何快速解决。

### 为生产环境启用发布模式

当 .NET 应用程序以调试模式运行时，编译器会在程序集中插入额外的指令，以支持指令断点。与不插入任何额外指令（因此不会在 Visual Studio IDE 中触发任何类型的断点）的发布模式相比，调试编译会导致最终文件体积更大，性能也有所降低。

`清单 8-3` 展示了编译器为 `Business.Scripting` 类的 `Execute()` 方法生成的 IL 代码；请注意 IL 指令 `nop`，它表示“无操作”。当遇到 `nop` 指令时，执行会暂停，地址会更新为指向返回地址，以便程序继续执行。此操作为调试器提供了一个可靠的暂停执行位置，并且会在作用域块的开闭、调用方法、访问属性以及类似事件之前发生。

**清单 8-3.** 编译器已插入 `nop` 指令作为占位符

```
.method public hidebysig instance object
Execute(string script) cil managed
{
.param [0]
.custom instance void [System.Core]System.Runtime.CompilerServices.DynamicAttribute::.ctor()
= ( 01 00 00 00 )
// Code size 32 (0x20)
.maxstack 3
.locals init ([0] object CS$1$0000)
IL_0000: nop
.try
{
IL_0001: nop
IL_0002: ldarg.0
IL_0003: ldfld class [Microsoft.Scripting]Microsoft.Scripting.Hosting.ScriptEngine Business.Scripting.Scripting::_engine
IL_0008: ldarg.1
IL_0009: ldarg.0
IL_000a: ldfld class [Microsoft.Scripting]Microsoft.Scripting.Hosting.ScriptScope Business.Scripting.Scripting::_scope
IL_000f: callvirt instance object
[Microsoft.Scripting]Microsoft.Scripting.Hosting.ScriptEngine::Execute(string, class [Microsoft.Scripting]Microsoft.Scripting.Hosting.ScriptScope)
IL_0014: stloc.0
IL_0015: leave.s IL_001d
} // end .try
catch [mscorlib]System.Object
{
IL_0017: pop
IL_0018: nop
IL_0019: ldnull
IL_001a: stloc.0
IL_001b: leave.s IL_001d
} // end handler
IL_001d: nop
IL_001e: ldloc.0
IL_001f: ret
} // end of method Scripting::Execute
```

通常，在将应用程序部署到生产环境之前，需要确保将编译模式切换为发布模式。令人惊讶的是，我遇到过许多生产应用程序仍设置为以调试模式运行。在最终程序集中包含调试指令，即使在低流量情况下也会对性能造成明显影响；当流量真正开始涌入时，在 `nop` 指令上浪费循环当然无济于事。

> **注意** 编译器除了简单地排除 `nop` 指令外，还会进行额外的优化；关键在于理解为调试生成的 IL 与发布输出是不同的。

### 移除 Server、X-Powered-By 和 X-AspNet-Version 标头

默认情况下，IIS 会向下游客户端发送的 HTTP 响应中附加各种额外信息。这包括与服务器相关的信息、正在运行的 .NET 版本等。

`图 8-8` 显示了来自 CMS 主页的示例响应。

**图 8-8.** HTTP 响应包含可能对黑客有吸引力的额外信息。

> **注意** `图 8-8`（以及本节）中的信息是通过 Mozilla Firefox 的 Firebug 扩展获取的；该扩展可在 `http://getfirebug.com/` 免费获取。如果您更喜欢其他浏览器（或者完全在浏览器之外操作），可以使用外部 Web 调试工具，例如 Fiddler，可在 `http://www.fiddler2.com/fiddler2/` 获取。

虽然移除这些信息不会对应用程序性能产生巨大影响，但它确实有助于将服务器的具体信息与可能试图利用特定软件配置弱点的窥探者隔离开来。从长远来看，性能会有微小的提升，因为每个响应包含的信息更少；这些信息也不会直接使最终用户受益或对其产生影响。

> **提示** 在下一章中，我们将创建一个友好 URL 系统，其中不包含文件扩展名或其他特定于系统的内容。尽管诸如隐藏的 `VIEWSTATE` 字段等信息仍可能表明站点运行在 IIS / .NET 上，但每一点安全（或模糊化）措施都有帮助。

移除 `X-Powered-By` 标头非常简单；它位于 IIS 7.0 的 HTTP 响应标头部分，如 `图 8-9` 所示。只需右键单击它并选择“移除”。

**图 8-9.** 从 HTTP 响应中移除 `X-Powered-By` 标头

移除 `X-AspNet-Version` 标头也非常简单；将 `清单 8-4` 中的声明添加到 CMS 的 `web.config` 文件的 `<system.web>` 部分即可。

**清单 8-4.** 通过应用程序的 `web.config` 文件移除 `X-AspNet-Version` 标头

```
<httpRuntime enableVersionHeader="false" />
```

剩下的唯一任务是移除 `Server` 标头，不幸的是，这需要使用 HTTP 模块。CMS 包含一个名为 `ObscureHeader` 的模块；其代码如 `清单 8-5` 所示。

**清单 8-5.** 通过 `HttpModule` 移除 `Server` 标头

```
using System;
using System.Web;

namespace ObscureHeader
{
    /// <summary>
    /// 从 HTTP 响应中移除 "Server" 标头。
    /// 如果 CMS 应用程序池以集成模式运行，这将为所有请求执行。
    /// </summary>
    public class RemoveServer : IHttpModule
    {
        public void Init(HttpApplication context)
        {
            context.PreSendRequestHeaders += RemoveServerFromHeaders;
        }

        private void RemoveServerFromHeaders(object sender, EventArgs e)
        {
            // 从当前响应中剥离 "Server" 标头
            HttpContext.Current.Response.Headers.Remove("Server");
        }

        public void Dispose()
        {
            // 无需代码
        }
    }
}
```

一旦在 `web.config` 文件的 `<system.webServer>` 的 `<modules>` 部分注册，如 `清单 8-6` 所示，此模块将从 HTTP 响应中移除最后一个标头。

**清单 8-6.** 为 CMS 注册 `HttpModule`

```
<system.webServer>
    <modules runAllManagedModulesForAllRequests="true">
        <add name="RemoveServer" type="ObscureHeader.RemoveServer" />
    </modules>
    ...
</system.webServer>
```

如果现在浏览该应用程序，我们应该会看到明显更简洁的 HTTP 标头，不会向客户端显示太多关于应用程序环境的标识信息。`图 8-10` 显示了此输出。

**图 8-10.** 最终清理后的 HTTP 响应标头

## 调试概念

调试器是开发者武器库中的强大武器。它们允许对应用程序进行动态分析，这在一定程度上指的是能够控制应用程序的执行。它们还支持检查和修改内存、创建断点以暂停应用程序并检查当前状态等。调试器构成了合法开发的支柱，同时也促进了软件缺陷和漏洞的发现与利用。



### 调试器分类与 .NET 调试

有多种方式可以将调试器划分为不同类别：其中两种有用的分类方式是*白盒*调试器与*黑盒*调试器，以及*用户模式*调试器与*内核模式*调试器。我们将逐一探讨每种分类及其定义，然后研究 .NET 通常如何处理调试问题。

### 白盒调试器与黑盒调试器

*白盒调试器*（例如 Visual Studio 2010 内置的调试器）能够访问应用程序本身的源代码，作为开发人员，我们在此层面上了解应用程序的实现。因此，调试器对代码本身及其运行环境拥有高度信息（对于 .NET Framework 而言，还包括元数据）。白盒调试器在集成开发环境中很常见，并且通常相当复杂，因为它们与 IDE 深度集成；例如，Visual Studio 2010 的调试器实际上允许你与另一台机器上的开发者共享断点，从而使其他开发者无需在你的机器前或共享屏幕即可重现错误条件。

> **提示** 这种共享断点的能力是 Visual Studio 2010 一个非常有用的新功能，本章后续的“协作调试”部分将对此进行介绍。

相比之下，*黑盒调试器*附加到正在运行的进程上，但无法获取应用程序的实际源代码。这在调试第三方代码或尝试逆向工程或利用某款软件时通常是常见情况。黑盒调试器仍然提供了我们迄今为止讨论过的许多功能，但调试工作通常需要更多的试验和时间，因为我们无法深入了解应用程序的实现。

在日常开发中，我们通常主要依赖白盒调试器，但需要注意的是，本章中使用的工具也可以以黑盒方式对非我们自行实现的代码进行操作。

### 用户模式与内核模式

调试器类型的一个重要细分是它运行在用户模式还是内核模式。

例如，假设我们启动一个 ASP.NET 工作进程，并将一个调试器实例附加到该进程上。调试器和工作进程都运行在*用户模式*下，这是一种相当受保护的模式；应用程序无法直接访问硬件和内存。在此模式下执行的代码必须使用操作系统 API 提供的钩子来访问资源。

*内核模式*是一种更低层次的操作和调试模式；这是设备驱动程序以及其他需要机器级访问 CPU 和内存的软件通常运行的领域（尽管并非强制要求）。在内核模式下执行的代码被赋予最高级别的隐式信任，能够直接执行 CPU 指令，并引用系统中的任何内存地址。虽然在用户模式下运行的代码中未处理的异常通常会导致应用程序崩溃，但内核模式级别的未处理异常会触发系统本身的崩溃。

> **提示** 本章前面关于 `HTTP.sys` 的讨论指出，最好将用户模式缓存和内核模式缓存结合起来，因为用户模式提供了更高级别的功能，而内核模式则提供低级别的系统访问。

x86 架构将这些模式映射到一系列*环*。内核模式是*环 0*，而用户模式是*环 3*。这是一种保护和隔离概念，用于限制对低级资源和数据的访问级别；在这种情况下，环 0 是最低且最不受限制的级别，而环 3 是最高级别，对硬件的“裸机”控制最少。除非你经常编写或调试此类软件，否则你可能不会（如果有的话）花太多时间在这个级别上。

> **提示** 你可以在 Intel 架构软件开发人员手册中找到更多关于 x86 架构与执行模式相关的信息，网址为 `http://download.intel.com/design/PentiumII/manuals/24319202.pdf`。第 4.5 节“特权级别”详细介绍了环层级结构（包括其余环的用途）。

使用 Visual Studio 2010 进行调试并不要求你深入了解保护环等概念才能高效工作，但理解调试器和系统架构的一些底层细节将有助于在出现问题时澄清发生了什么。

### 通过 IntelliTrace 进行历史调试

通常，通过断点进行调试在某种程度上是一种单向操作。我的意思是，我们可以访问当前存在的应用程序状态，并检查在触发断点时不同变量包含的值。到目前为止，一直缺乏一种便捷的方式来展开应用程序的执行过程，并查看导致我们到达断点条件的步骤（在其任意时刻的状态下）。

一种解决方案是编写可能很快变得过于冗长的日志记录代码，跟踪并记录内存位置中包含的信息。执行程序后，你可以筛选这些记录，希望能找到你需要的信息。这不是一种非常高效的时间利用方式，而且它还假设必要的数据能够被正确捕获。或者，你也可以在应用程序早期设置一个断点，然后单步执行到潜在的问题点，沿途记录可能相关的信息。

我相信你还能想到其他根据应用程序性质而优劣各异的方法，但可以肯定地说，对于任何非琐碎的应用程序，这些选项都相当繁琐；如果存在更好的方法，那么利用它是有意义的。Visual Studio 2010 引入了 IntelliTrace 历史调试功能，字面意义上允许我们向后单步执行，并将状态回滚到之前的某个点。

例如，假设在查看一个 CMS 页面时，你注意到某个可嵌入控件丢失了。问题可能存在于多个地方：也许该内容的数据库记录不正确。也可能是该控件抛出了异常而未被加载。拥有设置断点并向后追溯的能力非常强大，使开发者能够比以往更快地定位问题。

由于额外的调试指令会严重影响性能，因此完整功能在 IDE 中默认是禁用的；要访问它们，请转到 `工具` > `选项` > `IntelliTrace`，然后点击“IntelliTrace 事件和调用信息”单选按钮（图 8-11 显示了此设置）。请注意，IDE 已说明跟踪此类信息可能会降低性能；在开发后续应用程序时请牢记这一点，因为你可能会认为某些东西的性能比它在发布环境中的实际表现要差。

一旦应用此设置，设置一个断点并启动应用程序。当命中断点时，你会注意到当前代码行左侧的红色圆圈旁边出现了额外的选项，用于在应用程序中导航，如图 8-12 所示。

![Image 125](img/index-255_1.jpg)

![Image 126](img/index-255_2.jpg)

**图 8-11.** 在 IDE 中启用 IntelliTrace

**图 8-12.** 断点现在在代码左侧具有调试导航操作。

![Image 127](img/index-256_1.jpg)



点击双向上箭头将使应用程序执行回退到 `IntelliTrace` 能够捕获到的最后一个有效事件，如图 8–13 所示。当前行会以比常规断点更浅的栗色高亮显示。

**图 8–13.** 在应用程序执行中向后回退

如果你选择 **调试** > **IntelliTrace** > **IntelliTrace 调用**，将打开一个窗口，显示应用程序迄今为止所进行的每一次调用。该窗口如图 8–14 所示。其中记录了关键的 `IntelliTrace` 调用，在这些调用内部还包含了与该调用及其作用域相关的其他操作。

点击此窗口中的任意调用即可展开它；应用程序状态将自动恢复到执行历史中的那个时间点。图 8–15 显示了本次调试会话期间的 `Page_Load()` 方法。

![Image 128](img/index-257_1.jpg)

![Image 129](img/index-257_2.jpg)

**图 8–14.** `IntelliTrace` 调用视图允许在应用程序执行历史中进行导航。

**图 8–15.** 探索本次会话期间执行的 `Page_Load()` 方法

这就是 Visual Studio 2010 中 `IntelliTrace` 调试的核心功能。拥有回退应用程序的能力对开发者来说是一个巨大的福音；我相信很多人都能感同身受那些只有在特定条件下（比如月亮恰好处于某个位置时）才会出现的难以追踪的 Bug 的恐怖故事。借助记录的 `IntelliTrace` 信息，你可以精确定位问题偏离轨道的具体时刻，从而不仅更有可能识别出原因，而且与传统方法相比，所需时间也大大缩短。

> **注意** 该 CMS 的上一版本曾出现过一种令人头疼的情况，而 `IntelliTrace` 调试本可以带来巨大帮助。当某些条件发生时，CMS 会“丢失”用于在友好 URL 和站点树之间映射内容的站点 ID；由于该对象被认为已更新，此更改会立即存储到 `Memcached` 中并被忠实地检索出来，导致用户每次请求该页面时都会抛出异常。定位问题需要跨越多个库，设置一系列条件断点，试图找出问题发生的确切时刻。如果能够从某些已知点回退，本可以节省大量时间，最终发现这只是一个间歇性出现的简单 Bug。

### 协作调试

微软发现大多数开发团队执行的调试流程存在改进空间：调试通常是一项非常独立的工作——仅由单个用户在单台机器上调试单个进程。Visual Studio 2010 中引入的协作调试旨在缓解这一问题。

#### 导入和导出断点

协作调试在 Visual Studio 2010 中主要通过断点共享来实现，并且操作极其简单。首先，在某一行设置一个断点；在图 8–16 的示例中，我们在为 `content.aspx.cs` 页面创建新的 `ScriptedFile` 对象列表的那一行设置了断点。为了便于讨论，我们假设这里存在某个可以演示和重现的 Bug。

设置好断点后，右键单击该行，然后选择 **断点** > **导出**，如图 8–16 所示。这将允许你保存断点信息，以便在其他环境中导入。

![Image 130](img/index-259_1.jpg)

**图 8–16.** 导出断点

实际的断点文件只是一个 XML 文件，用于定义代码文件和断点的具体位置。清单 8–7 显示了我们在 `ScriptedFile` 列表赋值行上设置的断点的 XML；我已高亮显示了该条件的特定信息。



### **清单 8–7.** 典型断点 XML 文件的内容

```xml
<?xml version="1.0" encoding="utf-8"?>
<BreakpointCollection>
  <Breakpoints>
    <Breakpoint>
      <Version>15</Version>
      <IsEnabled>1</IsEnabled>
      <IsVisible>1</IsVisible>
      <IsEmulated>0</IsEmulated>
      <IsCondition>0</IsCondition>
      <ConditionType>WhenTrue</ConditionType>
      <LocationType>SourceLocation</LocationType>
      <TextPosition>
        <Version>4</Version>
        <FileName>.\Web\content.aspx.cs</FileName>
        <startLine>28</startLine>
        <StartColumn>8</StartColumn>
        <EndLine>28</EndLine>
        <EndColumn>48</EndColumn>
        <MarkerId>0</MarkerId>
        <IsLineBased>0</IsLineBased>
        <IsDocumentPathNotFound>0</IsDocumentPathNotFound>
        <ShouldUpdateTextSpan>1</ShouldUpdateTextSpan>
        <Checksum>
          <Version>1</Version>
          <Algorithm>00000000-0000-0000-0000-000000000000</Algorithm>
          <ByteCount>0</ByteCount>
          <Bytes />
        </Checksum>
      </TextPosition>
      <NamedLocationText>content.Page_Load(object sender, EventArgs e)</NamedLocationText>
      <NamedLocationLine>4</NamedLocationLine>
      <NamedLocationColumn>0</NamedLocationColumn>
      <HitCountType>NoHitCount</HitCountType>
      <HitCountTarget>1</HitCountTarget>
      <Language>3f5162f8–07c6-11d3-9053-00c04fa302a1</Language>
      <IsMapped>0</IsMapped>
      <BreakpointType>PendingBreakpoint</BreakpointType>
      <AddressLocation>
        <Version>0</Version>
        <MarkerId>0</MarkerId>
        <FunctionLine>0</FunctionLine>
        <FunctionColumn>0</FunctionColumn>
        <Language>00000000-0000-0000-0000-000000000000</Language>
      </AddressLocation>
      <DataCount>4</DataCount>
      <IsTracepointActive>0</IsTracepointActive>
      <IsBreakWhenHit>1</IsBreakWhenHit>
      <IsRunMacroWhenHit>0</IsRunMacroWhenHit>
      <UseChecksum>1</UseChecksum>
      <Labels />
      <RequestRemapped>0</RequestRemapped>
      <parentIndex>-1</parentIndex>
    </Breakpoint>
  </Breakpoints>
</BreakpointCollection>
```

在独立环境中，开发者只需打开“断点”窗口并将该文件导入 IDE 即可。图 8–17 演示了这一点；导入选项是左上角带有箭头的红色圆圈（左起第六个）。

> **提示** 你也可以通过按 `Ctrl+Alt+B` 来打开“断点”窗口。

![Image 131](img/index-261_1.png)

**图 8–17.** 导入断点会自动将其设置在环境中。

结合我们接下来要介绍的 DataTip 固定与批注功能，这使得开发者能够设置断点、标记可能出问题的代码区域，然后将这些信息发送给另一位开发者，由其直接导入到另一个环境中。

#### DataTip 固定与批注

有时在调试（或代码审查）过程中，我们会遇到一些变量名、赋值或条件，它们无法清晰地传达其意图。开发者依赖注释来帮助解释棘手的代码段，或阐明特定操作集背后的业务逻辑。这当然是一种可行的方法，但如果注释成为开发者之间沟通和对话的唯一方式，代码很快就会变得杂乱无章。

Visual Studio 2010 引入了将 DataTip 固定到代码窗口并对其进行批注的概念。请看图 8–18；这里我们在某一行设置了一个断点，但由于某种原因，我们不清楚该行发生了什么。如果将鼠标悬停在 `_scriptFiles` 变量上，我们熟悉的 DataTip 就会出现，但其右侧会有一个图钉图标。如果点击该图钉，DataTip 就会附着在代码窗口上，以便进行检查和批注，如图所示。

![Image 132](img/index-262_1.jpg)

**图 8–18.** 将变量固定到代码窗口以进行批注

当 DataTip 被固定到窗口后，鼠标悬停在提示上时，其右侧会出现一个小控制框。该框底部有一个“展开以查看注释”



## 排版后的内容

`option`。点击此选项会在提示下方打开一个用于保存注释的小文本框，如图 8-19 所示。

![Image 133](img/index-263_1.jpg)

**图 8-19.** 使用注释或问题对 DataTip 进行注释

DataTip 注释也可以像断点一样导出。选择 **调试** > **导出 DataTips** 将提示保存为 XML 文件。清单 8-8 显示了一个示例 DataTip 文件；为了清晰起见，我再次高亮显示了一些信息。

**清单 8-8.** 导出的 DataTip XML 文件

```
<SOAP-ENV:Envelope
xmlns:SOAP-
ENC="http://schemas.xmlsoap.org/soap/encoding/" xmlns:SOAP-
ENV="http://schemas.xmlsoap.org/soap/envelope/"
SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
<SOAP-ENV:Body>
<a1:PersistableTipCollection id="ref-1"
xmlns:a1="http://schemas.microsoft.com/clr/nsassem/Microsoft.VisualStudio.Debugger.DebuggerToo
lWindows.DataTips.PinnableTips.Persistence/VsDebugPresentationPackage%2C%20Version%3D10.0.0.0%
2C%20Culture%3Dneutral%2C%20PublicKeyToken%3Db03f5f7f11d50a3a">
<Tips href="#ref-3"/>
</a1:PersistableTipCollection>
<SOAP-ENC:Array id="ref-3" SOAP-ENC:arrayType="xsd:anyType[1]">
<item href="#ref-4"/>
</SOAP-ENC:Array>
<a3:PinnedTip id="ref-4"
xmlns:a3="http://schemas.microsoft.com/clr/nsassem/Microsoft.VisualStudio.Debugger.DebuggerToo
lWindows.DataTips.PinnableTips.UI/VsDebugPresentationPackage%2C%20Version%3D10.0.0.0%2C%20Cult
ure%3Dneutral%2C%20PublicKeyToken%3Db03f5f7f11d50a3a">
<unopenedState href="#ref-5"/>
<innerTip href="#ref-6"/>
</a3:PinnedTip>
<a1:UnopenedTipData id="ref-5"
xmlns:a1="http://schemas.microsoft.com/clr/nsassem/Microsoft.VisualStudio.Debugger.DebuggerToo
lWindows.DataTips.PinnableTips.Persistence/VsDebugPresentationPackage%2C%20Version%3D10.0.0.0%
2C%20Culture%3Dneutral%2C%20PublicKeyToken%3Db03f5f7f11d50a3a">
<PinnedPosition>782</PinnedPosition>
<Length>0</Length>
<XOffset>361</XOffset>
<RelativeFileName id="ref-7">Web\content.aspx.cs</RelativeFileName>
<AbsoluteFileName id="ref-
8">C:\Work\cms_2010\trunk\ContentManagement\Web\content.aspx.cs</AbsoluteFileName>
</a1:UnopenedTipData>
<a3:Tip id="ref-6"
xmlns:a3="http://schemas.microsoft.com/clr/nsassem/Microsoft.VisualStudio.Debugger.DebuggerToo
lWindows.DataTips.PinnableTips.UI/VsDebugPresentationPackage%2C%20Version%3D10.0.0.0%2C%20Cult
ure%3Dneutral%2C%20PublicKeyToken%3Db03f5f7f11d50a3a">
<identity.Moniker id="ref-
9">C:\Work\cms_2010\trunk\ContentManagement\Web\content.aspx.cs</identity.Moniker>
<identity.Position>790</identity.Position>
<watchItemCount>1</watchItemCount>
<watchItem0 id="ref-10">_scriptFiles</watchItem0>
<comments id="ref-11">What&#39;s this for?</comments>
<showingComments>true</showingComments>
<uniqueIdentity id="ref-12">{a160d366-698f-41af-9e4e-f7cd50027a23}</uniqueIdentity>
</a3:Tip>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

> **注意** 固定的 DataTip 仅在调试应用程序时可见。不调试时它们会消失，并反映变量自上次（如果有）修改以来的值。

## 总结

系统的性能对用户行为以及潜在的收入有着非常实际的影响，具体取决于该系统的应用。因此，拥有可靠的数据以及针对棘手情况的应对计划，对于系统的成功至关重要。我们介绍了性能的关键术语及其与 CMS 的关系，探讨了 WCAT 和基线指标的建立，清理了发送给客户端的 HTTP 响应，并研究了 Visual Studio 2010 改进调试体验的方式，以便在问题发生时更容易识别和解决。进入最后一章，我们将超越指标，进入搜索引擎优化的领域。

---

## 第 9 章

# 搜索引擎优化与可访问性

> “只有当其他人都先爱上你时，谷歌才会爱你。”
> —Wendy Piersall

在本章中，我们将探讨搜索引擎优化背后的概念，以及它们如何应用于内容管理系统。我们将涉及一些可用性概念，这些概念将使你的网站对残障用户更易访问。我们还将讨论如何帮助用户访问那些令人难忘、友好且易于分享的 URL；这个概念对搜索引擎和人类用户同样有用。虽然我们将首先讨论 SEO 的更广泛概念，但我们将把大部分时间用于开发一个处理更友好 URL 的系统，因为这需要更多具体的编码来实现。

> **注意** 搜索引擎生态系统很复杂，并且有整个 cottage industry 围绕帮助人们提高网站排名而建立；有些是合法的，有些则是最糟糕的纯蛇油。本章的目的不是执行 SEO 分析的任务，因为每个网站和组织的需求都是独特且不同的。目的是介绍一些关键概念，将 SEO 置于开发人员的关注点中，并展示如何使 CMS 比原本更用户友好。

## 搜索引擎优化简介

进行搜索引擎优化是为了通过提高特定网站在给定搜索引擎中的排名，来增加该网站的可见性和流量。用通俗的话说，你希望人们经常访问你辛苦建立的网站，而这种期望成功的一个组成部分是，搜索引擎不仅需要将你评为高质量，还要与用户正在调查的主题高度相关。

在高层面上，搜索引擎执行了过去由系统管理员手动处理的任务。随着 20 世纪 90 年代初新网络服务器的出现，公共列表会更新以反映新的网络存在，并帮助那些早期采用者相互找到。不难想象这种跟踪方式变得不可能，尤其是考虑到互联网的历史以及它爆炸式增长成为今天这个庞大生态系统的速度。搜索引擎在 90 年代中期开始出现，对页面进行索引并帮助识别 Web 上存在的内容。这有点过于简化了历史；搜索引擎现在由复杂的算法支持，这些算法决定内容的相关性（或排名），将一段内容与许多其他内容进行权衡，以帮助用户根据其搜索条件找到最合适的信息。

考虑到这一点，搜索引擎是如何做出这些决定的呢？是什么让页面 A 从页面 B、C 和 D 的群体中脱颖而出？过去，搜索引擎严重依赖 HTML `<meta>` 标签（例如 `description` 和 `keyword` 值）来决定页面上有什么内容以及它是否与给定搜索相关；这后来演变为对页面内*关键词密度*的分析。这些被证明是有严重缺陷的实现，因为每个因素都可以被任何有权访问页面标记的人轻易操纵。我可以轻松地将“汽车贷款”这个词隐藏在关于向慈善机构捐款的页面标记中；我的页面可能与汽车贷款完全无关，但搜索这些关键词的用户理论上更有可能到达我的页面。

> **注意** 关键词密度指的是特定单词或短语在一段内容中出现的次数。

### 科学还是黑暗艺术？

取决于你站在哪一边，搜索引擎优化可能是其中之一。



# 搜索引擎优化与可访问性

实际上，两者兼而有之。这种模糊性部分源于不存在单一的搜索引擎（尽管谷歌和雅虎在现阶段几乎已成为互联网搜索的代名词，而必应也正在取得进展），并且用于页面排序和排名的具体算法本质上都是各家公司的商业机密。由于缺乏标准，很难精确预测各个搜索引擎的期望；这也是为什么在谷歌中搜索某个词条，返回的结果可能与雅虎、必应等截然不同的原因。

然而，有趣之处不止于此。在搜索引擎巨头中，允许用户创建能唯一标识其在特定网站内身份的账户是相当普遍的做法；当用户搜索和浏览内容时，搜索引擎能够更好地提供个性化结果。

你不仅要应对特定搜索引擎的算法，还必须考虑特定用户的个人搜索历史和需求，以及这如何影响他们的具体搜索结果。这一切可能看起来相当令人生畏；著名的 SEO 顾问兼演讲者布鲁斯·克莱在 1998 年曾宣称，由于个性化用户搜索结果，“排名已死”。

## 通用指南

SEO 似乎是一个不断变化的目标。搜索引擎制造商频繁更改其算法，原因包括保持与时俱进，以及降低恶意方操纵系统并以非预期方式影响结果的能力。尽管确切的算法和流程是专有的，但 SEO（就我们的目的而言）可以归结为几个关键点：

-   清晰、干净的标记更易于解析和解释。
-   存在时间较长的网站会获得更高程度的信任。
-   尽管标题和元标签如今的重要性有所降低，但它们之间的关联性仍被认为是有帮助的。
-   JavaScript 应增强网站功能，但网站不应依赖它来实现功能。
-   为图片提供`alt`文本，以帮助残障用户。
-   选择允许色觉缺陷用户舒适导航和阅读的配色方案。
-   提供包含相关关键词的用户友好型 URL。
-   适当地处理重定向（永久性与临时性）。

并非所有这些都能通过良好的编码实践来影响，但能够影响的部分做起来相当容易。

本质上，搜索引擎只是在寻找那些采用最佳实践而非笨拙技巧和欺骗手段的、干净且组织良好的网站。

关于`alt`文本和配色方案的要点被列在 SEO 之下，但它们所服务的用途更准确地描述为可用性。然而，这与 SEO 有直接关联，因为搜索引擎非常重视从其他网络存在指向你网站的外部链接数量，以及从搜索引擎结果点击进入你网站的用户数量。一个对广大受众可用且提供优质内容的网站，与那些不可访问的网站相比，将获得更有利的排名。

> **注意：** 谷歌在`http://www.google.com/webmasters/docs/search-engine-optimization-starter-guide.pdf`提供了一份关于其认为对开发者最有帮助的 SEO 主题和技巧的优秀入门指南。

## 建立清晰的标记

如果说浏览器有一件事做得非常好，那就是能够胜任且充分地渲染当今互联网上大量的*标签汤*。标签汤指的是由于草率的网页设计而产生的混乱的 HTML 代码；浏览器可能会遇到格式错误的标签、嵌套不正确的标签以及未转义的字符。不幸的是，尽管浏览器*可以*渲染这个语义贫乏的页面“蛇窝”，但搜索引擎对此类做法并不那么友好。

例如，清单 9-1 中的标记是不正确的；标签嵌套不当。在语义有效的 HTML 中，标签可以被视为一个栈（一种“后进先出”的数据结构）：当你通过打开标签将它们推入栈时，必须按相反的顺序将它们弹出。

**清单 9-1.** *语义不正确的 HTML*

```html
<p>

<div>

<strong><em>This</strong></em> is some markup. It's fun!

</p>

</div>
```

![图 134](img/index-268_1.png)

这是一个标签汤的绝佳示例。尽管对此应用 CSS 样式属性可能会产生一些有趣的显示特性，但浏览器*会*忠实地渲染它。记住标签可以被视为一个栈，让我们适当地清理标记（参见清单 9-2）。

**清单 9-2.** *语义有效的 HTML*

```html
<div>

<p>

<strong><em>This</em></strong> is some markup. It&apos;s fun!

</p>

</div>
```

注意清单 9-2 中的操作顺序；`<div>`被打开，然后是`<p>`，接着是`<strong>`，最后是`<em>`。然后它们按相反顺序关闭；首先是`<em>`，然后是`<strong>`，接着是`<p>`，最后是`<div>`。我们还使用`&apos;`值转义了撇号，浏览器会将其解释为撇号并相应插入。转义字符的动机很简单，即某些字符元素对于安全或编码目的是敏感的；对它们进行编码可以确保页面的行为一致、安全且符合预期。

存在多种标准，它们强制执行不同级别的结构和语义要求，同时也有验证器可以检查页面的标记，并根据所测试的标准识别问题。万维网联盟（W3C）是这些标准的制定机构，并为 HTML 和 CSS 提供了一个非常有用的验证器，可在`http://validator.w3.org`获取。

## .NET 4 方式的 HTML 元数据

尽管页面标题和元数据过去在搜索引擎优化方面备受重视，但近年来由于滥用而失宠。一种过于常见的做法是，用与内容不一定相关的关键词填充这些字段，试图从不相关的搜索中为特定内容带来流量。

它们在搜索引擎结果页面（SERP）中仍然占有一席之地。例如，使用谷歌搜索单词*Target*。在结果中，`Target.com`的网站应该是第一个可用的链接。注意图 9-1 中显示的此链接信息。

**图 9-1.** *Target 公司网站的 SERP 信息*

如果你查看`http://www.target.com`页面的源代码，你应该会在顶部附近看到清单 9-3 中的信息。注意使用`<title>`标签来设置链接标题，以及使用`<meta name="description">`标签来创建链接标题正下方的文本；`<meta name="keywords">`标签定义了网站提供的潜在兴趣领域，但在 SERP 中并未直接显示使用。

**清单 9-3.** *`http://www.target.com`的标题和元数据信息*

```html
<title>Target.com – Furniture, Patio Furniture, Baby, Swimwear, Toys and more</title>
<meta name="description" content="Shop Target online for Furniture, Patio Furniture, Gardening Tools, Swimwear, Electronics, Toys, Men's and Women's Clothing, Video Games, and Bedding.
Expect More. Pay less." />
```



<meta name="keywords" content="庭院家具, 家具, 园艺工具, 泳装, 婴儿用品, 电子产品, 玩具, 床上用品, 鞋类, 家居装饰, 体育用品, 在线购物" />

在 .NET 的早期版本中，你必须手动创建元标签，这意味着你需要相应地构建标记，并在将其呈现给客户端之前插入到 `Page` 对象中。微软现在以 `Page.MetaKeywords()` 和 `Page.MetaDescription()` 方法的形式提供了执行此任务的便捷方法。清单 9–4 演示了如何在 .NET 4 中将元标签添加到 Target 主页。

***清单 9–4.** 设置页面关键词和描述*

```
protected void Page_Load(object sender, EventArgs e)
{
    Page.MetaDescription = "在 Target 在线购买家具、庭院家具、园艺工具、泳装、电子产品、玩具、男女服装、视频游戏和床上用品。期待更多，花费更少。";
    Page.MetaKeywords = "庭院家具, 家具, 园艺工具, 泳装, 婴儿用品, 电子产品, 玩具, 床上用品, 鞋类, 家居装饰, 体育用品, 在线购物";
}
```

## 优雅的 JavaScript 降级

搜索引擎过去在处理重度使用 JavaScript 的页面时非常困难；在某种程度上，这种情况仍然存在。鼓励开发者在页面的非关键部分使用 JavaScript 来增强体验，而不是创造体验。

查看清单 9–5；在其中，我们选择为网站创建严重依赖 JavaScript 实现功能的导航。

> **注意** JavaScript 在导航中的典型应用通常是辅助下拉动画和类似功能；完整演示这一点需要额外的 CSS 和 JavaScript，这会使讨论变得杂乱。

话虽如此，我可以证明我确实在生产站点中见过这种做法，因此也许值得演示一下，哪怕只是作为一个令人遗憾的警示故事。

![图片 135](img/index-270_1.jpg)

***清单 9–5.** 基于 JavaScript 的导航*

```
<ul id="navigation">
    <li><a href="#" onclick="window.location='http://mysite.com/home';">首页</a></li>
    <li><a href="#" onclick="window.location='http://mysite.com/services';">服务</a></li>
    <!-- 其他页面… -->
</ul>
```

在清单 9–5 中，JavaScript *创造了*体验；没有它，用户根本无法以任何方式浏览网站。如果未启用 JavaScript（或在其选择的浏览器中不可用）的用户无法浏览网站，那么可以安全地假设搜索引擎也无法做到，你的努力成果将大打折扣。

快速了解搜索引擎将如何浏览你的页面的一种方法是，通过基于文本的浏览器（如 Lynx）运行它。这还有一个额外的好处，即向你展示页面在残障用户眼中的样子；基于文本的浏览器的输出与屏幕阅读器以及搜索引擎高度可比。在 `http://cgi.w3.org/cgi-bin/html2txt` 有一个免费服务，可以将给定页面转换为其基于文本的等效页面。图 9–2 显示了 Best Buy 主页的文本浏览器输出。

***图 9–2.** Best Buy 主页的文本渲染*

## 为图片提供 alt 文本

这一点更多是可用性问题而非搜索引擎问题，但验证器会将其标记为重要（事实也确实如此）。网页上的图片应具备 `alt` 文本属性，原因有二：

- 首先，如果图片加载失败，文本将出现在其位置。
- 其次，使用基于文本浏览器的用户按定义将看不到页面上的任何图片（而是看到 `alt` 文本，如果存在的话）。

此外，虽然重点在于残障用户的可用性，但搜索引擎*确实*会查看 `alt` 文本以帮助识别特定图片中包含的内容。

清单 9–6 显示了一个带有 `alt` 属性的图片标记。如果由于某种原因浏览器无法检索图片资源，或者用户使用的是基于文本的浏览器，则单词“登录错误”将出现在图片的位置；根据图片及其与内容的关系，这对于你网站的用户来说可能是一个绝对关键的步骤。

***清单 9–6.** 为图片提供 alt 文本*

```
<div id="loginFailed">
    <img src="error.png" alt="登录错误" />
    <p>无法验证您的登录凭据。请重试。</p>
</div>
```

> **注意** Google 网站管理员博客在 `http://googlewebmastercentral.blogspot.com/2007/12/using-alt-attributes-smartly.html` 提供了一个关于 `alt` 文本、提供 `alt` 关键词以及进一步可用性问题的视频。

## 配色方案敏感性

开发一种能够适应用户可能存在的各种色觉缺陷的有效配色方案，是一个需要逐个站点解决的独特挑战。验证器有时会标记颜色问题（例如在样式表中为前景和背景都使用浅灰色），但一般来说，最好依赖专门用于识别和帮助确定颜色问题的工具。

> **提示** Adobe 有一个名为 Kuler 的出色在线配色方案生成工具；可从 `http://kuler.adobe.com/` 免费获取。已有大量社区提交的配色方案，并且生成自己的配色方案非常简单。在设计网站的颜色内容时，将 Kuler 方案的输出与接下来描述的 Color Contrast Comparison 工具的结果结合起来是一个绝佳的主意。

一个用于确定一组颜色可用性的工具是 Joseph Dolson 的 Color Contrast Comparison 网站，网址为 `http://www.joedolson.com/color-contrast-compare.php`。你可以输入两个十六进制颜色代码，该网站将根据 Web 内容无障碍指南（WCAG）标准对其进行评估，并给出通过/失败的返回值。

在图 9–3 中，我使用该工具评估了两种相当接近的红色调之间的对比度。该网站指出它们未通过 WCAG 可用性测试，因为两种颜色之间的对比度不足以实现轻松可读性。我选择了两种红色变体 `#FF0000` 和 `#FF6666`，因为它们（或某些类似组合）在所谓的 Web 2.0 对话框中非常频繁地出现，特别是以确认、警告和错误框的形式出现。注意到颜色选择在网站可用性中可能扮演重要角色，这一点需要反复强调，并且常常被忽视。

***图 9–3.** Joseph Dolson 的颜色对比度评估器*

## 友好的 URL

动态网站通常不擅长的一件事是以符合用户期望的方式实现 URL。作为开发者，很容易从 GUID 或其他系统细节的角度思考（例如“主页位于 `contentID 18003214`”）；这对于理解底层代码的人来说具有明显的上下文和目的。但对于搜索引擎（和用户）来说，这是毫无意义的。在设计一个面向（或可能面向）普通公众的系统时，明智的做法是隐藏这些对用户毫无价值的低级系统实现细节。拥有像 `/about-us/` 这样的 URL 更有意义且更舒适。

除了使用上的好处，搜索引擎本身多年来也在进化。搜索引擎过去对动态 URL（例如由 CMS 提供的 URL）有意见。例如，对于搜索引擎来说，以下 URL 都是唯一且不同的：

- `/content.aspx?id=5730299`
- `/content.aspx?page=about-us`
- `/content/about-us/`
- `/about-us/`



## 排版后的内容

出于各种原因，将`/about-us/`设为期望（且被索引）的位置是合理的，这样用户如有必要可以从其他路径到达，但会被立即引导至**规范链接**。搜索引擎应仅索引规范链接，确保大多数用户通过你偏好的路径到达。

**提示** 规范链接由谷歌创建，用于向搜索引擎指示某个页面希望将哪个 URL 索引为真实位置。这对搜索引擎而言是一个提示，而非指令；根据我的经验，谷歌似乎始终如一地尊重它，其他主要搜索引擎也已采纳并在其搜索结果中予以尊重。你可以在`http://googlewebmastercentral.blogspot.com/2009/02/specify-your-canonical.html`找到更多信息。

### 友好 URL 的数据需求

IIS7 现在有一个可选的 URL 重写附加组件，用于将一个 URL 映射到另一个 URL。它需要的维护量超出了我们对 CMS 潜在增长的实际预期；内容很容易迅速膨胀，没有人愿意手动维护这种列表。因此，我们将设计一个自定义解决方案，将 URL 从丑陋的、系统可用的形式映射到用户和搜索引擎更偏好的形式；我们的解决方案将解析使用理想化 URL 发往应用程序的传入 HTTP 请求，并在后台向客户端提供由`content.aspx`页面渲染的标记。

## 第 9 章 搜索引擎优化与可访问性

### 为什么不使用`Microsoft.Web.Administration`类？

你可以使用`Microsoft.Web.Administration`类修改 URL 重写模块配置，但这目前不支持任何形式的数据库存储；所有重写映射都存储在站点本身的磁盘配置文件中。写入配置文件（在添加、删除或更新 URL 时必须执行）会导致应用程序重启，这在生产环境中是不可取的。

此外，该场景还存在托管方面的考虑；位于负载均衡器后面的站点必须使用共享配置方法，或者将更改逐台应用到每台服务器。无论哪种方式，应用程序重启都会同时影响环境中的每台服务器，导致你的站点实际上对用户而言处于“宕机”状态。

我曾参与过一个系统，它支持超过 100 个不同的站点，每个站点包含超过 10 万个页面，所有站点都位于 3 台 Windows Server 机器上的负载均衡器后面；在这种场景下写入配置文件对性能非常不利，而相比之下数据库访问成本更低。对于较小的系统或不频繁添加或更新 URL 的系统，`Microsoft.Web.Administration`类提供了一种无需投入大量时间手动开发代码即可实现相同结果的绝佳方式。

友好 URL 的数据需求比驱动它们的实际代码简单得多，因此我们将从这里开始。一个友好 URL 要正常运行，到底需要什么？

- 特定页面的内容 ID；这应该是唯一的（每个 ID 只允许一个条目）
- 友好 URL

我们现在应该决定一个重要的设计考虑：是否要支持友好 URL 的别名？所谓别名，是指`/aboutus/`和`/about/`指向并自动将用户重定向到规范链接`/about-us/`。虽然我们现在可能不需要这个功能，但我们也设计一个别名系统。别名需要以下内容：

- 特定页面的内容 ID；不唯一（每个 ID 允许多个条目）
- 别名 URL

现在我们可以开始设计支持这些系统的表。让我们从名为`FriendlyURLs`的表开始。创建该表的 T-SQL 定义在代码清单 9-7 中。

***代码清单 9-7.** 创建 FriendlyURLs 表的 T-SQL*

```
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
```



```sql
CREATE TABLE [dbo].FriendlyURLs COLLATE SQL_Latin1_General_CP1_CI_AS NOT NULL,
)
```

![Image 137](img/index-275_1.png)
![Image 138](img/index-275_2.png)

# 第 9 章 ■ 搜索引擎优化与可访问性

```sql
CONSTRAINT [PK_FriendlyURLs] PRIMARY KEY CLUSTERED
(
    [contentID] ASC
)
WITH (
    PAD_INDEX = OFF,
    IGNORE_DUP_KEY = OFF
) ON [PRIMARY]
) ON [PRIMARY]
```

和之前一样，我们可以向表中添加一些示例数据，以便在开发支持这些 URL 的代码时使用。图 9-4 展示了这些示例数据。

***图 9-4.** 为我们创建的主页内容设置的友好 URL*

接下来，我们将创建 `AliasURLs` 表，以便在需要时提供访问此内容的替代方式。清单 9-8 定义了创建此表的 T-SQL 语句。

***清单 9-8.** 创建 FriendlyURLs 表的 T-SQL 语句*

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].AliasURLs COLLATE SQL_Latin1_General_CP1_CI_AS NOT NULL
) ON [PRIMARY]
```

请注意，我们没有应用任何主键约束；我们确实打算允许多个 URL 来访问特定内容。只能有一个主 URL，但可以有多个别名。让我们创建一些别名，稍后使用，如图 9-5 所示。

***图 9-5.** 多个将用户导向主 URL 的别名*

# 第 9 章 ■ 搜索引擎优化与可访问性

### 友好 URL 的存储过程

我们需要创建几个存储过程，以便在检索内容数据时获取所需信息。首先，创建 `GetContentIDByPrimaryURL` 存储过程，它将根据给定的友好 URL 返回内容 ID（如清单 9-9 所示）。

***清单 9-9.** 创建 GetContentIDByPrimaryURL 存储过程的 T-SQL 语句*

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE [dbo].[GetContentIDByPrimaryURL]
    @url nvarchar(200)
AS
BEGIN
    SELECT contentID FROM FriendlyURLs WHERE url=@url
END
```

接下来，我们需要一个存储过程，当通过别名访问 CMS 时，能够确定正确的主 URL。`GetPrimaryURLByAlias` 如清单 9-10 所示。

***清单 9-10.** 创建 GetPrimaryURLByAlias 存储过程的 T-SQL 语句*

```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE [dbo].[GetPrimaryURLByAlias]
    @aliasURL nvarchar(200)
AS
BEGIN
    SELECT url FROM FriendlyURLs WHERE contentID =
        (SELECT contentID FROM AliasURLs WHERE url = @aliasURL)
END
GO
```

之前，在提供测试数据时，我们提到内容 ID 为 1 的主 URL（或者如果你更喜欢用 Google 的说法，规范 URL）是 `/homepage-test/`。让我们使用别名 `/home/` 运行 `GetPrimaryURLByAlias` 存储过程，确保得到正确的结果，如图 9-6 所示。

![Image 139](img/index-277_1.png)

# 第 9 章 ■ 搜索引擎优化与可访问性

***图 9-6.** 存储过程的预期输出是主 URL。*

如果用户通过某个别名（例如 `/home/`）访问我们的网站，CMS 将首先检查别名数据。如果找到合适的别名，将返回该 URL，并且 CMS 会将用户重定向到该新页面。如果未找到别名，则会检查主 URL 表以查找匹配的 URL。如果在主表中未找到匹配项，则 CMS 应返回友好的“页面未找到”提示。

### 利用页面生命周期

为了处理无扩展名 URL 之类的问题，我们必须深入了解 .NET 中典型页面的生命周期。虽然我不会在此处分解每个事件，但我会重点介绍我们需要关注的一个事件：`Application_BeginRequest`。

你可以在应用程序根目录的 `Global.asax` 文件中处理页面事件。右键单击 Web 项目，然后选择“添加新项”。选择“全局应用程序类”，并将其添加到项目中。添加后，你会看到已经为你提供了多种方法。删除脚本标签之间的所有内容，并添加 `Application_BeginRequest` 方法，如清单 9-11 所示。



### **清单 9–11.** 添加了 `Application_BeginRequest` 的简洁 Global.asax 文件

```csharp
<%@ Application Language="C#" %>

<script runat="server">

void Application_BeginRequest(object sender, EventArgs e)
{

}

</script>
```

当用户从你的应用程序请求页面时，会触发此事件。我们将利用此事件作为切入点，中断请求的正常处理流程，并以我们自己的方式处理事务。我们可以先进行一个简单的实验，看看这种方法到底有多有效。修改 `Global.asax` 文件，使其内容如清单 9–12 所示。

![图 140](img/index-278_1.jpg)

### **清单 9–12.** 捕获请求并将其传递到预定 URL

```csharp
<%@ Application Language="C#" %>

<script runat="server">

void Application_BeginRequest(object sender, EventArgs e)
{
    HttpContext.Current.RewritePath("content.aspx?id=1", false);
}

</script>
```

再次运行应用程序；尝试导航到 `/Web/not-a-real-page`，你应该会看到如图 9–7 所示的输出。

> **提示** 你会注意到，我们之前创建的样式表不再应用于页面。这是因为我们中断了页面的正常处理流程，所有请求都按照我们的指令被路由到了 `content.aspx`。我们稍后会修复这个问题；目前只需注意，在此阶段出现这种情况是正常且意料之中的。

**图 9–7.** `Application_BeginRequest` 方法正在将我们的页面路由到特定位置。

我希望你现在已经清楚，对于这些页面的 URL 处理，你拥有了近乎绝对的控制权。基本上，只要 Web 服务器能够处理请求并将其发送到你的应用程序，任何输入都可以被处理。

#### 请求排除

现在，我们可以立即从管道中排除某些类型的请求，这将使我们能够恢复样式表。我们将首先在 `Global.asax` 文件中编写代码，并根据需要充实其他库。

此时，我们可以在 `Application_BeginRequest` 方法中列出一份媒体文件清单，并将它们从请求管道中排除，但这并非一个简洁的解决方案。更好的方法是实例化我们的 `Business` 库，让它来处理这类任务，如清单 9–13 所示。

### **清单 9–13.** 设置代码以排除某些请求

```csharp
<%@ Application Language="C#" %>

<script runat="server">

void Application_BeginRequest(object sender, EventArgs e)
{
    var request = HttpContext.Current.Request.RawUrl.ToString().ToLower();

    // 所有被排除的类型都应触发重写管道的退出
    if (Business.Rewrite.IsExcludedRequest(request)) return;

    HttpContext.Current.RewritePath("content.aspx?id=1", false);
}

</script>
```

那么，问题来了，我们想要排除哪些类型的请求？根据经验，以下是 CMS 中最常见请求的列表：

- `.css`
- `.js`
- `.png`
- `.gif`
- `.bmp`
- `.jpg` / `.jpeg`
- `.mov`
- `.ashx`
- `.asmx`

打开 `Business` 项目，创建一个名为 `Rewrite` 的新类文件。此类将作为后续请求管道的总管理器。清单 9–14 展示了 `Rewrite` 类的代码。

### **清单 9–14.** 排除特定类型请求的代码

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Business
{
    public static class Rewrite
    {
        /// <summary>
        /// 根据排除类型列表检查传入的请求
        /// </summary>
        /// <param name="request">传入的请求</param>
        /// <returns>如果当前请求应被排除，则返回 true</returns>
        public static bool IsExcludedRequest(string request)
        {
            if (request.Contains(".css") ||
                request.Contains(".js") ||
                request.Contains(".png") ||
                request.Contains(".gif") ||
                request.Contains(".bmp") ||
                request.Contains(".jpg") ||
                request.Contains(".jpeg") ||
                request.Contains(".mov") ||
                request.Contains(".ashx") ||
                request.Contains(".asmx"))
            {
                return true;
            }
            return false;
        }
    }
}
```



重新运行应用程序，结果显示我们的代码成功识别出`.css`文件请求由.NET 管道处理，并被我们自己的重写管道拦截（见图 9-8）。

![Image 141](img/index-281_1.jpg)

**图 9-8.** CMS 页面再次应用了正确的样式表。

> **注意** 如果浏览到`/Web/`，你会看到一个目录列表；`content.aspx`文件永远不会被命中。Visual Studio 服务器中的默认页面是`Default.aspx`。通过 IIS 运行时，可以通过将`content.aspx`添加为默认内容页面来解决此问题。

#### 检索友好 URL

我们已经确定了 CMS 在逐个请求基础上需要忽略的内容；现在我们可以将注意力转向基于友好 URL 检索内容。

尽管 CMS 会首先检查别名 URL，但我们将先构建主 URL 功能，如清单 9-15 所示。（先检查主 URL 是多余的；如果别名是正确匹配，代码将不得不检查主 URL、别名，然后在重定向后再次检查主 URL。）

**清单 9-15.** 检查主 URL 以匹配请求

```aspnet
<%@ Application Language="C#" %>

<script runat="server">

void Application_BeginRequest(object sender, EventArgs e)
{
    var request = HttpContext.Current.Request.RawUrl.ToString().ToLower();
    int? contentID = null;

    // 所有排除的类型应发出信号退出重写管道
    if (Business.Rewrite.IsExcludedRequest(request)) return;

    // 尝试通过检查主 URL 获取内容 ID
    contentID = Business.Rewrite.GetIDByPrimaryURL(request);

    if (contentID != null) HttpContext.Current.RewritePath("content.aspx?id=" + contentID, false);
}
</script>
```

我们有一个可为空的内容 ID，以防在检查数据库后找不到合适的值。

`Business`库的`Rewrite`类需要一个`GetIDByPrimaryURL`方法，该方法应返回内容 ID 的整数值（如果未找到值则返回`null`）。如果`contentID`值不为`null`，我们将执行路径重写到正确的 ID，并为该特定值检索内容。

让我们用期望的结果修改`Business`中的`Rewrite`类，如清单 9-16 所示。

**清单 9-16.** `Rewrite`类向下调用数据层以获取必要信息

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Business
{
    public static class Rewrite
    {
        /// <summary>
        /// 检查传入请求是否属于排除类型列表
        /// </summary>
        /// <param name="request">传入请求</param>
        /// <returns>如果当前请求应被排除，则返回 true</returns>
        public static bool IsExcludedRequest(string request)
        {
            if (request.Contains(".css") ||
                request.Contains(".js") ||
                request.Contains(".png") ||
                request.Contains(".gif") ||
                request.Contains(".bmp") ||
                request.Contains(".jpg") ||
                request.Contains(".jpeg") ||
                request.Contains(".mov") ||
                request.Contains(".ashx") ||
                request.Contains(".asmx"))
            {
                return true;
            }
            return false;
        }

        /// <summary>
        /// 尝试为传入的友好 URL 获取内容 ID
        /// </summary>
        /// <param name="request">传入请求</param>
        /// <returns>如果可用，返回内容 ID 的可为空整数</returns>
        public int? GetIDByPrimaryUrl(string request)
        {
            return Data.Rewrite.GetIDByPrimaryUrl(request);
        }
    }
}
```

由于我们已经完成了编写用于检索主 URL 的存储过程的基础工作，编写必要的数据访问代码就相当简单了。将`Rewrite`类添加到`Data`项目中，内容来自清单 9-17。

**清单 9-17.** 用于检索主 URL 的数据访问代码

```csharp
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Data
{
    public static class Rewrite
    {
        /// <summary>
```



/// 返回特定请求的内容 ID
/// <param name="request">传入的请求</param>
/// <returns>如果存在内容，则返回可为空的内容 ID</returns>
public static int? GetIDByPrimaryUrl(string request)
{
    int? contentID = null;
    using (var conn = Factory.GetConnection())
    {
        var comm = Factory.GetCommand("GetContentIDByPrimaryURL");
        comm.CommandType = CommandType.StoredProcedure;
        comm.Parameters.AddWithValue("@url", request);
        try
        {
            conn.Open();
            var reader = comm.ExecuteReader();
            if (reader.Read())
            {
                contentID = reader.GetInt32(0);
            }
            conn.Close();
        }
        finally
        {
            conn.Close();
        }
    }
    return contentID;
}

# 第 9 章 ■ 搜索引擎优化与无障碍访问

既然我们在讨论清理 URL 的话题，那么用户其实没有理由看到我们目前显示的 URL 中的 `/Web/` 段。要移除它，请点击 Web 项目，然后在解决方案资源管理器下方的“属性”选项卡中，将“虚拟路径”属性从 `/Web` 改为仅保留 `/`。图 9-9 展示了这一属性设置。

***图 9-9.** 虚拟路径属性已更改为单个斜杠。*

由于我们更改了项目的虚拟路径属性，还需要对 `Global.asax` 文件做一处小调整，以确保 `content.aspx` 文件位于预期的路径下，如清单 9-18 所示。

***清单 9–18.** 对 content.aspx 路径的微小调整*

```
<%@ Application Language="C#" %>
<script runat="server">
void Application_BeginRequest(object sender, EventArgs e)
{
    var request = HttpContext.Current.Request.RawUrl.ToString().ToLower();
    int? contentID = null;
    // 所有排除的类型应发出信号，退出重写管道
    if (Business.Rewrite.IsExcludedRequest(request)) return;
    // 尝试通过主 URL 查找内容 ID
    contentID = Business.Rewrite.GetIDByPrimaryUrl(request);
    if (contentID != null) HttpContext.Current.RewritePath("/content.aspx?id=" + contentID, false);
}
</script>
```

现在你可以再次运行应用程序；尝试浏览一个未在 `FriendlyURLs` 表中定义的 URL。你应该会看到一个醒目的 404 错误，提示无法加载该特定页面，如图 9-10 所示。我们将在本章末尾提供一个更友好的 404 页面。

***图 9–10.** 浏览未知 URL 会显示一个非常不友好的 404 页面。*

现在尝试浏览 `/homepage-test/`；你应该会发现内容 ID 1 能够正常加载，并且所有存储桶、可嵌入内容和样式表信息都能正常工作，如图 9-11 所示。

***图 9–11.** 浏览 /homepage-test/ URL 会显示内容 ID 1，且不会暴露实现细节。*

# 检索别名 URL 与 Response.RedirectPermanent()

现在我们已具备支持主 URL 的必要功能，可以将注意力转向别名 URL。我们已经创建了根据传入的别名 URL 返回主 URL 的存储过程，因此让我们直接进入 `Global.asax` 中的代码设计，如清单 9-19 所示。

***清单 9–19.** 处理别名 URL 及其重定向*

```
<%@ Application Language="C#" %>
<script runat="server">
void Application_BeginRequest(object sender, EventArgs e)
{
    var request = HttpContext.Current.Request.RawUrl.ToString().ToLower();
    int? contentID = null;
    string foundPrimaryViaAlias = String.Empty;
    // 所有排除的类型应发出信号，退出重写管道
    if (Business.Rewrite.IsExcludedRequest(request)) return;
    // 尝试通过别名查找主 URL
    foundPrimaryViaAlias = Business.Rewrite.GetPrimaryUrlByAlias(request);
    // 如果找到了主 URL，说明这是别名，则重定向到主 URL
    if (!String.IsNullOrEmpty(foundPrimaryViaAlias))
    {
```



## 排版后的内容

```csharp
Response.RedirectPermanent(foundPrimaryViaAlias);
}

// 尝试通过检查主 URL 来获取内容 ID
contentID = Business.Rewrite.GetIDByPrimaryUrl(request);
if (contentID != null) HttpContext.Current.RewritePath("/content.aspx?id=" + contentID, false);
}
</script>
```

> **注意** `Response.RedirectPermanent` 是 .NET 4.0 版本新增的功能。大多数开发者熟悉旧版的 `Response.Redirect`，它会向新内容发出临时重定向（302）。虽然功能上可行，但在某些情况下，从搜索引擎的角度来看并不准确。例如，我们的别名是到达内容的一种可用方法，但它并非内容的永久地址；302 重定向会表明该别名只是临时指向父内容。而 `RedirectPermanent` 方法支持 301 重定向（“永久移动”），这能为搜索引擎提供更准确的信息。对于最终用户而言，在使用网站时体验上并无差异。

# 第 9 章 ■ 搜索引擎优化与可访问性

这段代码调用了 `Business` 库中的 `Rewrite` 类，并尝试获取一个主 URL 作为结果。如果成功获取，则说明该类已找到别名，因此应将请求永久重定向到该主 URL。让我们对 `Business` 库中的 `Rewrite` 类进行一些修改以支持这段代码，如清单 9–20 所示。

**清单 9–20.** 数据层的业务层透传

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Business
{
    public static class Rewrite
    {
        /// <summary>
        /// 检查传入请求是否属于排除类型列表
        /// </summary>
        /// <param name="request">传入的请求</param>
        /// <returns>如果当前请求应被排除，则返回 true</returns>
        public static bool IsExcludedRequest(string request)
        {
            if (request.Contains(".css") ||
                request.Contains(".js") ||
                request.Contains(".png") ||
                request.Contains(".gif") ||
                request.Contains(".bmp") ||
                request.Contains(".jpg") ||
                request.Contains(".jpeg") ||
                request.Contains(".mov") ||
                request.Contains(".ashx") ||
                request.Contains(".asmx"))
            {
                return true;
            }
            return false;
        }

        /// <summary>
        /// 尝试为传入的友好 URL 获取内容 ID
        /// </summary>
        /// <param name="request">传入的请求</param>
        /// <returns>如果可用，返回可空的内容 ID 整数</returns>
        public static int? GetIDByPrimaryUrl(string request)
        {
            return Data.Rewrite.GetIDByPrimaryUrl(request);
        }

        /// <summary>
        /// 尝试根据传入的别名获取主 URL
        /// </summary>
        /// <param name="request">传入的请求</param>
        /// <returns>如果可用，返回主 URL 字符串</returns>
        public static string GetPrimaryUrlByAlias(string request)
        {
            return Data.Rewrite.GetPrimaryUrlByAlias(request);
        }
    }
}
```

非常简单。现在我们只需要在 `Data` 层添加代码，调用存储过程并在找到主 URL 时返回它。打开 `Rewrite` 类，进行清单 9–21 所示的修改。

**清单 9–21.** 数据层中修改后的 Rewrite 类，用于返回主 URL

```csharp
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Data
{
    public static class Rewrite
    {
        /// <summary>
        /// 为特定请求返回内容 ID
        /// </summary>
        /// <param name="request">传入的请求</param>
        /// <returns>如果可用，返回可空的内容 ID</returns>
        public static int? GetIDByPrimaryUrl(string request)
        {
            int? contentID = null;
            using (var conn = Factory.GetConnection())
            {
                var comm = Factory.GetCommand("GetContentIDByPrimaryURL");
                comm.CommandType = CommandType.StoredProcedure;
                comm.Parameters.AddWithValue("@url", request);
                try
                {
                    conn.Open();
                    var reader = comm.ExecuteReader();
                    if (reader.Read())
                    {
                        contentID = reader.GetInt32(0);
                    }
                    conn.Close();
                }
                finally
                {
```



# 第 9 章 ■ 搜索引擎优化与无障碍访问

`conn.Close();`

```
}

}

return contentID;

}
```

```
/// <summary>
/// 尝试根据传入的别名获取主 URL
/// </summary>
/// <param name="request">传入的请求</param>
/// <returns>主 URL 字符串（如果可用）</returns>
public static string GetPrimaryUrlByAlias(string request)
{
    string primaryURL = String.Empty;
    using (var conn = Factory.GetConnection())
    {
        var comm = Factory.GetCommand("GetPrimaryURLByAlias");
        comm.CommandType = CommandType.StoredProcedure;
        comm.Parameters.AddWithValue("@aliasUrl", request);
        try
        {
            conn.Open();
            var reader = comm.ExecuteReader();
            if (reader.Read())
            {
                primaryURL = reader.GetString(0);
            }
            conn.Close();
        }
        finally
        {
            conn.Close();
        }
    }
    return primaryURL;
}
```

```
}

}
```

现在运行应用程序，并浏览到 `/home/`。您应该会立即被重定向到主 URL，即 `/homepage-test/`，如图 9-12 所示。请随意尝试其他别名，确保一切运行正常。

![图 145](img/index-291_1.jpg)

第 9 章 ■ 搜索引擎优化与无障碍访问

**图 9-12.** 浏览到别名 URL `/home/` 会重定向到主 URL `/homepage-test/`。

## 本章小结

至此，关于如何实现内容管理系统以及本书本身的讨论就结束了。在本章中，我们探讨了一些关键的 SEO 概念，并回顾了执行 SEO 时应遵循的一些准则。然后，我们了解了这些概念和准则如何在 CMS 的整体上下文中应用。我们实现了一个自定义系统，用于在非友好 URL 和友好 URL 之间进行映射，并利用了 .NET 4 的新 `RedirectPermament` 方法来提高搜索引擎对网站内内容理解的准确性。

构建一个既可扩展又高性能的 CMS 本身就是一项复杂的任务，但 .NET 4.0 背后拥有大量技术，可以使这个过程更容易，甚至可以说是令人愉悦的。因此，我再次建议您从 Apress 网站获取一份源代码副本，因为它包含了许多无法全部收录到本书中的额外代码和示例。

我希望这个 CMS 能为您未来的项目提供一个良好的起点；也许我们会在 .NET 5.0 中再次相遇。

# 索引

■ ■ ■

## 特殊字符与数字

- 概述, 139
- AJAX UpdatePanels, ASP.NET, 16
- 别名 URL, 检索, 279–283
- `$()` 工厂方法, jQuery, 136–137
- `alt` 属性, 263
- `$.ajax()` 方法, 140, 141, 145
- 为图片提供替代文本, 263
- `$.append()` 方法, 145
- 阿姆达尔定律, 55
- 500 内部服务器错误, 148
- & 符号 (`&`), 141
- AND 运算, 41

## A

- 无障碍访问. *参见* 搜索引擎优化 (SEO)
- 访问器, 216
- Action 委托, 56
- ActiveX 对象, 140
- `.ashx` 文件, 142, 143
- `Add()` 方法, 172, 181
- 添加新项目选项, 26
- `AsParallel()` 方法, 11, 60–61, 65
- 添加新网站选项, 26
- `AddReference()` 方法, 202
- 管理编辑器, 154
- 管理首页, 156
- 管理对象, 106
- `AggregateCatalog` 目录, 110, 112
- Ajax. *参见* jQuery
  - 与缓存, 140–141
  - 通过 jQuery
    - 异步错误, 147–149
    - 异步处理程序, 150
    - 避免 GET 请求的缓存, 141–142
    - 缓存与 Ajax, 140–141
    - DOM 修改, 150–153
    - 使用其进行轻量级内容交付, 142–147
- `App.config` 文件, 111
- 应用程序框架, 创建, 25
- 应用程序层, 在 CMS 中, 32–33
- `Application_BeginRequest()` 方法, 35, 269
- `AssemblyCatalog` 目录, 110, 112
- ASP.NET AJAX UpdatePanel, 24
- ASP.NET MVC, 16–17
- 程序集编译
  - 将 IronPython 代码编译为 DLL, 218–219
  - 将 IronPython 代码编译为可执行文件, 219–220
  - 概述, 217
- 异步错误, 通过 jQuery 的 Ajax, 147–149
- 异步处理程序, 150
- 自动窗口, 20
- Axum 项目, 12

## B

- `bar` 变量, 50
- 基类库 (BCL), 11
- 基准测试 CMS 性能, 238–239
- `/bin/Debug` 文件夹, 110
- 黑盒调试器, 与白盒调试器对比, 244–245
- 面包屑导航, 130

## C

- 目录, 112–113
- CIL (公共中间语言), 3
- `class` 属性, 158, 159



# 索引

- `creating`，203–206
- `Breakpoints` 窗口，252
- `PageAssembler`，125–128
- `buckets`，CMS 页面组件，37–38
- `clear markups`，建立，259–260
- `Business` 库，121，221
- `CLI`（公共语言基础结构），3
- `business logic` 层，31，32
- `Client` 类，183
- `Business.Plugins` 类，34
- `client libraries`
  - `Business.Scripting` 类，240
  - 获取，167–168
  - 直接使用，171–172
- `C`
  - `Client.cs` 文件，173
  - `C#` 可选参数，3–5
  - `.ClientID` 属性，78
  - `C#` 的 `dynamic` 关键字，5–9
  - `ClientIDMode` 属性，78
- `Cache hit`，14，166
- `\clientlib\lib` 文件夹，167
- `cache` 参数，141，142，147
- `CLR`（公共语言运行时），3，198
- `cached output`，146
- `clr` 模块，202
- `cached page`，147
- `clr.CompileModules()` 方法，218
- `cache-friendly site trees`
  - `CMS`（内容管理系统）
    - 定义节点，186
    - 应用程序架构
    - 定义树，187–188
    - `CMS` 应用程序层，32–33
    - 查找节点，188–190
    - 数据传输对象（DTO），33–34
    - 插入节点，190–191
    - `HttpModule`，35–37
    - 概述，185
    - 概述，30–31
    - 序列化/反序列化树
    - 脚本化的优势，197–198
    - `Memcached` 存储，191–192
    - 将脚本功能构建到
    - 可视化，186
    - 为 `CMS` 页面调用脚本，224–226
- `CacheItem` 类，174，178，181
- 处理层间的脚本文件，223
- `CacheItem` 对象，174
- 概述，220–222
- `CacheItem.cs` 文件，173
- 简单脚本示例，226–228
- `caches`，从其中删除对象，178
- 为……调用脚本，224–226
- `caching`。*另请参阅* 分布式缓存
  - `CMS` 页面的组件
  - 和 `Ajax`，140–141
  - buckets，37–38
  - 基准测试 `CMS` 性能，238–239
  - 可嵌入对象，39–40
  - 使用 `Velocity` 项目进行分布式，13–16
  - `Embeddable Permissions` 类，41–42
  - `HTTP.sys` 和 `OutputCache`，237–238
  - 内容
  - 概述，237
  - 按需组装，44–45
- `Calculate` 方法，104
- `Content` 表，43
- 为 `CMS` 页面调用脚本，224–226
- `ContentVersion` 表，44
- 可嵌入对象和版本，46
- `canonical link`，265
- 创建应用程序框架，25
- `Cassini` Web 服务器，Visual Studio，231
- 功能需求，24–25
- `INDEX`
  - 概述，24–28
- `CompileModules()` 方法，218
- 插件
  - 显示可嵌入对象，124–125
  - `IEmbeddable` 接口，121
  - `IEmbeddable` 接口，121
  - 概述，120
- `ComposeParts` 类，112
- `PageAssembler` 类，125–128
- `CompositionContainer` 类，112
- 作为可嵌入对象的服务器控件，122–123
- `conditional logic`，214–215
- `configuration`
  - `CMS` 管理，使用 `jQuery` 改进
  - 创建可折叠面板，156–157
  - 为生产环境启用发布模式，239–240
  - 显示 `JavaScript` 禁用消息，241
  - `Memcached` 应用程序的配置，194
  - 移除 `Server`、`X-Powered-By` 和 `X-AspNet-Version` 标头，241–243
  - 使用 `jQuery` 展开，158–159
  - 概述，154–155
- `constructors`，作为魔术方法，206–207
- `CMS` 并行化机会
  - 容器，112–113
  - 创建数据挖掘可嵌入对象，61–65
- `Content bucket`，38
- 扩展数据挖掘任务，66–70
- `content delivery`，通过 `jQuery` 实现 `Ajax`，142–147
- `cms_baseline_scenario.cfg` 文件，234
- `Content Management System`。*参见* `CMS`
- `cms_baseline.cfg` 文件，233
- `Content` 表，43
- `CMSFile` 类，7
- `content tags`，96–102
- `CMSFile` 对象，8
- `content.ascx bucket`，127
- `CMSParent` 解决方案，26
- `content.aspx` 文件，273，277
- `code`
  - 编译为 `DLL`，218–219
  - `content.aspx` 页面，124，125
  - 编译为可执行文件，219–220
  - `content.aspx.cs` 文件，88
  - 协作调试
  - `content.aspx.cs` 页面，224，226，250
  - `DataTip` 固定和注释，253–256
  - 导入和导出断点，250–252
  - `ContentHandler.ashx` 文件，150
  - `ContentHandler.ashx` 处理程序，151
- `contentID` 字段，78
- `ContentID` GUID，123
- `collapse` 属性，158，159
- `ContentID` 属性，46
- `collapse` 样式，156
- `ContentVersion ID` 字段，45，46
- `collapseWrapper` 属性，159
- `ContentVersion` 表，43，44
- `collapseWrapper` 类，156
- `contracts`，插件，107
- `collapsible panels`，使用 `Ajax` 通过以下方式创建
  - 控件名称，更改，76–79
  - `jQuery`，156–157
- `controller`，`WCAT`，231，232，233，234，235
- `collections`，214–215
- 控件，作为可嵌入对象的服务器，122–123
- `Color Contrast Comparison` 工具，263
- `Cringely`，Robert X.，1
- `color schemes`，263–264
- `.css` 文件请求，272
- `CssClass` 属性，75
- `Common Intermediate Language`（CIL），3
- `Common Language Infrastructure`（CLI），3



# 索引

## C

`CustomerID` 属性，178
`CustomerName` 属性，178
`CustomFileType` 类，7
`CustomFileType` 对象，9
`CustomObject` 类，180
`CustomObject` 类型，179
公共语言运行时 (CLR)，3，198
`CommonLibrary` 类库，26
`CommonLibrary` 项目，33，41，82，223
社区技术预览版 3，16
复杂对象类型，178–180
配置，194

## D

从缓存中删除对象，178
`Data` 类库，26
内部机制与监控，183–185
数据定义语言 (DDL)，128，129
概述，166
数据挖掘任务，扩展，66–70
协议注意事项，181
`data` 参数，141
测试库，176
`Data` 项目，85
直接使用客户端库，171–172
友好 URL 的数据要求，265–267
编写库，173–174
数据存储层，31
概述，165
数据传输对象 (DTO)，33–34
分布式环境，14
数据库连接方法重载，3
`<div>` 元素，129，145
DataTip 固定与注释，253–256
`<div>` 标签，40
DDL（数据定义语言），128，129
除零异常，148
死锁，48–50
DLL（动态链接库）
调试
将代码编译为，218–219
协作式
将 IronPython 代码编译为，218–219
DataTip 固定与注释，253–
DLR（动态语言运行时）
CMS 插件
导入和导出断点，
显示可嵌入内容，124–125
250–253
`IEmbeddable` 接口，121
历史记录，19–20，246–250
概述，120
使用脚本，197–198
`PageAssembler` 类，125–128
用户模式与内核模式，245
将服务器控件作为可嵌入内容，122–
白盒调试器与黑盒调试器，244–245
`Delete()` 方法，178
可嵌入内容中的异常，129
反序列化树，用于 Memcached 存储，
可嵌入内容
191–192
面包屑导航，130
设计模式，78
导航 CMS 树，131–133
Microsoft DevLabs 网站，12
和 MEF
`DirectoryCatalog` 目录，110，112
动态关键字的好处，119–120
`DisplayFileInformation` 方法，9
目录和容器，112–113
分布式缓存
动态关键字，118–119
构建缓存友好的站点树
通过 MEF 公开库，106
定义节点，186
实现插件，107–108
定义树，187–188
概述，103–105
查找节点，188–190
简单插件契约，107
插入节点，190–191
支持多个部件，113–116
概述，185
从用法到实现，106
序列化/反序列化树，用于
使用插件，108–111
Memcached 存储，191–192
缺失的 DLL，128–129
可视化，186
文档对象模型 (DOM)，23，137，138，
Memcached 应用程序
139，147，148，150–153
获取客户端库，167–168
`document.write()` 函数，150
将 IronPython 代码编译为，219–220
DOM（文档对象模型）。*参见* 文档
可执行文件，217
对象模型 (DOM)
`Execute()` 方法，223，240
`dom.aspx` 页面，150，152，153
`ExecuteFile()` 方法，223
`DoWork()` 方法，209
`ExecuteScripts()` 方法，226
DTO（数据传输对象），33–34
利用页面生命周期，269–271
鸭子类型，8，120
`Export` 属性，108，123
动态数组，223
导出断点，250–253
动态关键字，7，9，118–120
托管扩展性框架 (MEF) 的导出，13
动态语言运行时。*参见* DLR
可扩展应用程序标记语言 (XAML)，18
动态语言支持，10
可扩展标记语言 (XML)，8
动态链接库 (DLL)
动态对象，8
将代码编译为，218–219
将 IronPython 代码编译为，218–219

## F

F# 语言，10
Fiddler Web 调试工具，241
`FileTypeOne` 类，9
`FileTypeTwo` 类，9
`elements` 变量，215
`FillExistingTagIDs` 方法，85，90，91
`finally` 块，213
Embeddable Permissions 类，CMS 页面
`FindControl()` 方法，226
组件，41–42
`FindPages()` 方法，190
可嵌入内容
Firebug 扩展，Mozilla Firefox，241
面包屑导航，130
`[Flags]` 属性，41
CMS 页面组件，39–40
`fNumType` 变量，203
显示，124–125
`foo` 变量，50
异常处理，129
`FooBar()` 方法，118，119
导航 CMS 树，131–133
Footer 存储桶，38
将服务器控件作为，122–123
`For` 循环，11
和版本，46
`ForEach` 循环，11
`EmbeddablePermissions` 类，41
`Form_Load` 方法，88
`Entities` 文件夹，82



# 索引

## A

`frameworks`，创建，25

`enum flags`，34，41

友好 URL

错误处理，149

数据需求，265–267

`error`参数，148，149

利用页面生命周期，269–271

`Esposito, Dino`，33

请求排除，271–272

`evictions`属性，185

检索，273–278

`except`块，212

检索别名 URL 和

异常处理，211–213

`Response.RedirectPermanent()`，279–

请求排除，271–272

可执行文件

用于的存储过程，268–269

将代码编译为，219–220

函数式语言支持，10

## G

`Garrett, Jesse James`，139

`ID`属性，145

`Gates, Bill`，135

`IDbConnection`接口，4

泛型处理器，142，143

`IDE`（集成开发环境），

`Get()`方法，172，174

2，18，19，21，27

`GET`请求方法，通过 jQuery 的 Ajax，141–142

`IEmbeddable`接口，33，34，35，39，40，46，62，

`GET`动词，139，141，145，234

121，123

`get_hits`值，185

`IEnumerable`接口，214

`get_misses`值，185

`IEnumerable<T>`接口，60

`GetConnection()`类，3

`IHttpModule`接口，36

`GetContentIDByPrimaryURL`过程，268

`IIS 6.0 Resource Kit Tools`，232

`GetIDByPrimaryURL`方法，274

`ILDASM`（中间语言反汇编器），182

`GetLinks`方法，132

图像，提供替代文本，263

`GetPreviousParent`方法，132

隐式迭代，138，145，159

`GetPrimaryURLByAlias`存储过程，268

`import clr`命令，218

`Global Application`类，269

`import`命令，202

`global.asax`文件，35，36，88，269，271

`import`关键字，202

全局唯一标识符（`GUID`），43，44

导入断点，250–253

优雅降级，23，157

`ImportMany`属性，122

`GridViews`，16

`IN`语句，87

`GUID`（全局唯一标识符），43，44

`INSERT INTO`语句，91

会话内缓存，165

## H

安装

`<h1>`元素，137，138

`IronPython`语言，199

`<h2>`元素，138，157

Web 容量分析工具（`WCAT`），231

`<h3>`元素，158，159

集成开发环境（`IDE`），

`<h4>`元素，137

2，18，19，21，27

处理器代码，143

`IntelliSense`，21

`HandlerTest.aspx`页面，144

`IntelliTrace`，246–250

`Hanselman, Scott`，6

`Interfaces`文件夹，33

`hash`（`#`）符号，200

接口，`IEmbeddable`，121

`Header`桶，38

中间语言反汇编器

历史调试，19–20，246–250

（`ILDASM`），182

命中率，14

`Internet Information Services 6.0 Resource Kit`

`Hoekman, Robert`，161

`Tools`，231

`HTML`（超文本标记语言），16，17

`IParallelEnumerable<T>`接口，11，59，60

`HTTP`（超文本传输协议），16，17

`IPlugin`接口，107，108

`HTTP`响应头，242，243，244

`IPlugin`对象，115

`HttpModule`，35–37，243

`IronPython`语言

`HTTP.sys`驱动程序，237–238，245

访问器和修改器，216

超文本标记语言（`HTML`），16，17

将代码编译为`DLL`，218–219

超文本传输协议（`HTTP`），16，17

将代码编译为可执行文件，219–220

## I

条件逻辑、迭代器和集合，

支持，22–23

214–215

`jQuery()`方法，140

构造函数作为魔术方法，206–207

`jQuery.ajax()`方法，140

创建类和控制作用域，

`.js`文件，23

203–206

`JSON`（JavaScript 对象表示法），139

异常处理，211–213

安装，199

## K

概述，198

`KeepAlive`参数，235

`self`变量，207–210

内核模式，vs.用户模式，245

类型系统，200–202

内核模式缓存，237

`IronRuby`语言，10

内核模式设备驱动程序，237

`isDirty`标志，162，163

`Kernighan, Brian`，20

`isLive`字段，44

`Key`属性，174

迭代器，167，214–215

`keydown()`方法，162，163

`IUser`接口，106，119，120

关键字，`dynamic`，118–120

## L

## J

延迟，229–230

`JavaScript`

库

降级，261–262

客户端

禁用消息，显示，160

获取，167–168

`JavaScript`类，22

直接使用，171–172

`JavaScript IntelliSense`，21

通过托管扩展性框架（`MEF`）暴露，

`JavaScript Object Notation`（`JSON`），139

106

`JavaScript/jQuery`代码，164

测试，176

`jQuery`

编写，173–174

`$()`工厂，136–137

`LinkButton`，79，80，81，88

通过 Ajax

`List<Nodes>`对象，188

异步错误，147–149

`LoadBuckets()`方法，127

避免在`GET`请求上缓存，141–

`LockBar()`类，49

`LockFoo()`类，49

缓存和 Ajax，140–141

`LuaInterface`，21

`DOM`修改，150–153



# 索引

## A

- 轻量级内容交付，第 142 页起
- 概述，第 139 页

## M

- 隐式迭代，第 138–139 页
- Mackey, Alex，第 61 页
- 使用以下方法改进 CMS 管理：
- 魔术方法，构造函数作为，第 206–207 页
- 创建可折叠面板，第 156–157 页
- 托管扩展性框架 (MEF)
- 显示 JavaScript 禁用消息，
- CMS 插件
- 显示可嵌入内容，第 124–125 页
- 使用 jQuery 扩展，第 158–159 页
- `IEmbeddable` 接口，第 121 页
- 概述，第 154–155 页
- 概述，第 120 页
- 概述，第 135 页
- `PageAssembler` 类，第 125–128 页
- 防错装置（故障安全），第 161–164 页
- 作为可嵌入内容的服务器控件，第 122 页起
- `MemcachedLib` 库，第 173 页
- `MemcachedTest` 应用程序，第 171 页
- 和 DLR
- 元标签，第 261 页
- 动态关键字的好处，第 119–120 页
- `MetaContent` 类，第 82、89、93、94、97、100 页
- 目录和容器，第 112–113 页
- 动态关键字，第 118–119 页
- `MetaContent.cs` 文件，第 85 页
- 元数据，HTML，第 260–261 页
- 通过 MEF 公开库，第 106 页
- Microsoft DevLabs 网站，第 12 页
- 实现插件，第 107–108 页
- Microsoft Silverlight，第 18 页
- 概述，第 103–105 页
- MIME 类型，第 144 页
- 简单的插件契约，第 107 页
- Model 方面，第 17 页
- 支持多个部件，第 113–116 页
- 模型-视图-控制器 (MVC)，第 16–17 页
- 从用法到实现，第 106 页
- 模型-视图-展示器 (MVP)，第 17 页
- 使用插件，第 108–111 页
- `ModifyTagList` 方法，第 73 页
- 可嵌入内容
- 监控 Memcached 应用程序，第 183–185 页
- 面包屑导航，第 130 页
- `_moz-border-radius` 属性，第 157 页
- 其中的异常，第 129 页
- `_moz-box-shadow` 属性，第 157 页
- 导航 CMS 树，第 131–133 页
- MSDN C# 编程指南，第 41 页
- 缺失的 DLL，第 128–129 页
- 与并行化的多线程差异，第 48 页
- 概述，第 13 页
- 标记，第 146、147、156、259–260 页
- 变异器，第 216 页
- MEF（托管扩展性框架）。*参见* 托管扩展性框架 (MEF)
- MVC（模型-视图-控制器），第 16–17 页
- MVP（模型-视图-展示器），第 17 页
- MEF 插件架构，第 198 页
- `MEFPluginTest` 控制台应用程序，第 111 页
- `MEFTestLib` 库，第 107 页
- `MEFTestLibraries` 文件夹，第 112 页
- Memcached 应用程序
- 获取客户端库，第 167–168 页
- 复杂对象类型，第 178–180 页
- 配置，第 194 页
- 从缓存中删除对象，第 178 页
- 内部机制与监控，第 183–185 页
- 概述，第 166 页
- 协议注意事项，第 181 页
- 序列化/反序列化树以进行存储，第 191–192 页
- 测试库，第 176 页
- 直接使用客户端库，第 171–172 页
- 编写库，第 173–174 页
- `Memcached` 类，第 16 页
- `MemcachedClient` 库，第 171、181、183 页
- `\memcacheddotnet\trunk\clientlib\src` 文件夹，概述，第 2 页
- .NET 动态语言运行时，第 198 页
- .NET OutputCache，第 237 页
- `NewScope` 类，第 206 页
- `next()` 方法，第 156、158、229 页
- Nielsen, Jakob，第 230 页
- `Node` 对象，第 186、187 页
- 节点
- 查找，第 188–190 页
- 插入，第 190–191 页
- 概述，第 186–187 页
- noncached 属性，第 145 页
- noncached 元素，第 148 页
- noncached ID，第 150、152 页
- noncached 输出，第 146 页
- nop 指令，第 240、241 页
- NOT 运算，第 41 页
- n 层架构，第 30、31 页

## O

- `Object` 类型，第 203 页
- 对象
- 从缓存中删除，第 178 页
- 类型，第 178–180 页
- `ObscureHeader` HTTP 模块，第 242 页
- 单层架构，第 30 页
- 可选参数，第 4、5 页
- OR 运算，第 41 页
- `其他项目类型` 选项，第 25 页
- 输出字符串，第 132 页
- `OutputCache`，第 144、237–238 页
- OutputCaching，.NET，第 142、144、147 页

## P

- 并行处理
- 概述，第 10 页
- `并行语言集成查询 (PLINQ)`，第 11 页
- `任务并行库 (TPL)`，第 11–12 页
- `Parallel.For()` 方法，第 12、59 页
- `Parallel.ForEach()` 方法，第 59 页
- 并行化
- CMS 并行化机会
- 创建数据挖掘可嵌入内容，第 62 页起
- 扩展数据挖掘任务，第 66–70 页
- 概述，第 61 页
- 与多线程的差异，第 48 页
- 良好的并行化候选，第 47 页
- .NET 4.0 并行化概念
- `Parallel.For()` 和 `Parallel.ForEach()` 方法，第 59 页
- `任务并行库`，第 56–57 页
- 任务并行与数据并行，第 56 页
- `Task.Wait()` 方法，第 57–58 页
- 概述，第 47–48 页
- `并行 LINQ (PLINQ)`，第 59–61 页
- 陷阱
- 阿姆达尔定律，第 55 页
- 死锁，第 48–50 页
- 竞态条件，第 51–54 页
- 线程饥饿，第 54–55 页
- 标记
- 更改控件名称，第 76–79 页
- 在客户端，第 73–75 页
- 内容标签，第 96–102 页
- 最终确定标签存储，第 89–96 页



# 充实标签嵌入功能，75–76

■ P

处理标签输入，79–82

`Page` 对象，221

概述，70–72

`Page_Load()` 方法，248, 249

业务层中的标签处理，82–88

`PageAssembler` 类，125–128

`param` 标签，8

`Page.MetaDescription()` 方法，261

参数，C# 可选参数和命名参数，3–5

`Page.MetaKeywords()` 方法，261

`PartialPageCaching`，142

页面，利用生命周期，269–271

部件，支持多个，113–116

`并行语言集成查询 (PLINQ)`，

性能调优

11, 59–61

缓存

并行处理

基准测试 CMS 性能，238–

`Axum` 项目，12

■ 索引

`HTTP.sys` 和 `OutputCache`，237–238

`发布到在线站点` 按钮，163

CMS 对性能的定义，229–230

`pyc.py` 脚本，220

建立基线，230

`Web 容量分析工具 (WCAT)`

■ R

概念，231

竞态条件，51–54

配置，232–233

`RDBMS`（关系数据库管理系统）

安装，231

系统），165

解释性能结果，236–

`简易信息聚合 (RSS)`，25

`RedirectPermanent` 方法，279

对 CMS 运行 WCAT 测试，235

关系数据库管理系统

场景，233–234

(`RDBMS`)，165

`Permissions` 文件夹，41

移除服务器，`X-Powered-By` 和 `X-

Permissions` 属性，41

AspNet-Version` 标头，241–243

持久连接，HTTP，234, 235

`Render()` 方法，64, 123, 132

物理客户端，WCAT，231, 235

`RenderBeginTag()` 方法，123

`PlaceHolder` 控件，75, 124, 226

`RenderContents()` 方法，123

`PLINQ`（`并行语言集成查询`），

`RenderEndTag()` 方法，123

11, 59–61

请求排除，271–272

插件契约，107

请求管道，148

`PluginManager` 类，108, 110

`Request.QueryString` 集合，80

插件

必需参数，4

内容管理系统 (CMS)

`Resig, John`，22, 135

显示可嵌入内容，124–125

`Response` 对象，144

`IEmbeddable` 接口，121

`Response.ContentType` 参数，144

概述，120

`Response.RedirectPermanent()` 方法，

`PageAssembler` 类，125–128

检索，279–283

作为可嵌入内容的服务器控件，122–

检索

实现，107–108

别名 URL 和

`Response.RedirectPermanent()`，279–

使用，108–111

友好 URL，273–278

防错机制（故障安全化），161–164

环，245

`POST` 消息，141

`RSS`（`简易信息聚合`），25

`POST` 动词，141

■ S

表示层，31

`Salary` 属性，178

`Primary navigation` 存储桶，38

`SamplePlugin` 库，113

`PrintMessage()` 方法，204

`SamplePlugin.dll` 文件，110

过程，用于友好 URL 的存储过程，268–269

`Save()` 方法，174, 182

`Program` 类，176

`Save my Tags` 按钮，87

`Program.cs` 文件，110, 174, 176, 179

`Save my Tags` 链接，91

`Programming Guide`，MSDN C#，41

`Save Revision` 按钮，163

`Properties` 窗口，78

方案，颜色，263–264

协议，`Memcached` 应用程序的，181

使用脚本进行原型设计，198

作用域，控制，203–206

■ 索引

`ScopeTest` 类，203, 206

请求排除，271–272

脚本文件，在层之间处理，223

检索，273–278

`ScriptedFile` 列表赋值行，251

检索别名 URL 和

`ScriptedFile` 对象，250

`Response.RedirectPermanent()`，279–

`ScriptEngine` 类，221

`_scriptFiles` 变量，253

用于的存储过程，268–269

脚本

HTML 元数据和 .NET 4.0，260–261

程序集编译

JavaScript 降级，261–262

将 IronPython 代码编译为 DLL，

概述，257–258

218–219

为图像提供替代文本，263

将 IronPython 代码编译为

搜索引擎结果页面 (`SERPs`)，260

可执行文件，219–220

`Search()` 方法，190

概述，217

`Secondary navigation` 存储桶，38

在 CMS 中构建功能

`从 Visual C# 中选择类库` 选项，26

为 CMS 页面调用脚本，224–226

`self` 参数，207

在层之间处理脚本文件，223

`self` 变量，207–210

概述，220–222

`SEO`（搜索引擎优化）。*参见* 搜索

简单脚本示例，226–228

引擎优化 (`SEO`)

CMS 的优势，197–198

`Serializable` 属性，180, 187

IronPython 语言

序列化/反序列化树，用于 `Memcached`

访问器和修改器，216

存储，191–192

将代码编译为 DLL，218–219

`SERPs`（搜索引擎结果页面），260

将代码编译为可执行文件，219–

服务器控件，作为可嵌入内容，122–123

`Server` 标头，移除，241–243



```markdown
