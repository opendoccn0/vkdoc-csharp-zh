# 测试链表

## 概述与测试需求

`BaseLinkedList` 是一个核心类，具有实用目的。这使得该类有资格在内核或定义程序集中声明。由于 `BaseLinkedList` 是一个核心类，你需要一个更详尽的测试框架来防止问题。在本节中，我们将完成一个测试，演示你应该测试什么以及如何测试一个核心类。

`BaseLinkedList` 被声明为 `abstract`，需要一个实现。该实现的目的是为我们提供足够的信息，了解对象的状态和上下文。在这种情况下，我们想要定义一个对象，测试 `BaseLinkedList` 类的每个部分。以下是一个示例实现，放置在 `TestLightingSystem` 项目中。记得添加对 `LibLightingSystem` 的引用（右键单击 `TestLightingSystem` 中的引用，然后选择添加引用 ➤ 项目 ➤ `LibLightingSystem`）：

```csharp
using LibLightingSystem;

namespace TestLightingSystem
{
    class LinkedItem : BaseLinkedList {
        private string _identifier;

        public LinkedItem(string identifier) {
            _identifier = identifier;
        }

        public string Identifier {
            get {
                return _identifier;
            }
        }

        public override string ToString() {
            string buffer;
            buffer = "this(" + _identifier + ")";
            if (Next != null) {
                buffer += " next(" + ((LinkedItem)Next).Identifier + ")";
            }
            else {
                buffer += " next(null)";
            }
            if (Prev != null) {
                buffer += " prev(" + ((LinkedItem)Prev).Identifier + ")";
            }
            else {
                buffer += " prev(null)";
            }
            return buffer;
        }
    }
}
```

`LinkedItem` 类有一个数据成员声明 `_identifier`，用于标识实例。测试代码将调用 `Insert()` 和 `Remove()` 方法，然后生成链表的可视化表示。可视化表示用于理解如果出现问题可能是什么原因。我们不会针对可视化表示编写测试，因为那会使测试过于复杂。

为了生成对象的可视化表示，重写了 `ToString()` 方法。默认情况下，所有对象都有一个 `ToString()` 实现，除了标识对象引用外，它什么也不做。为了让 `ToString()` 做有用的事情，我们需要重写它。在示例中，`ToString()` 将生成一个缓冲区，其中包含 `BaseLinkedList` 标识符以及下一个和上一个对象的标识符。这三条信息告诉我们链表的结构。

## 测试代码与执行

下一步是在 `TestLightingSystem` 的 `Program.cs` 中编写一个测试，以验证 `Insert()` 方法是否正常工作。以下是测试代码：

```csharp
namespace TestLightingSystem
{
    class Program
    {
        static void Main(string[] args)
        {
            TestInsert();
        }

        public static void TestInsert() {
            Console.WriteLine("**************");
            Console.WriteLine("TestInsert: Start");

            LinkedItem item1 = new LinkedItem("item1");
            LinkedItem item2 = new LinkedItem("item2");
            LinkedItem item3 = new LinkedItem("item3");

            string toString = item1.ToString();
            Console.WriteLine(toString);
            if(item1.Next != null || item1.Prev != null) {
                throw new Exception(
                    "TestInsert: Empty structure is incorrect");
            }

            item1.Insert(item2);
            toString = item1.ToString();
            Console.WriteLine(toString);
            if(!(item1.Next == item2 && item1.Prev == null)) {
                throw new Exception(
                    "TestInsert: Item 1->Item2 structure is incorrect");
            }

            toString = item2.ToString();
            Console.WriteLine(toString);
            if(!(item2.Next == null && item2.Prev == item1)) {
                throw new Exception(
                    "TestInsert: Item 2->Item1 structure is incorrect");
            }

            item2.Insert(item3);
            toString = item2.ToString();
            Console.WriteLine(toString);
            if(!(item2.Prev == item1 && item2.Next == item3)) {
                throw new Exception(
                    "TestInsert: Item2->Item1, Item3 structure is incorrect");
            }

            toString = item3.ToString();
            Console.WriteLine(toString);
            if(!(item3.Prev == item2 && item3.Next == null)) {
                throw new Exception(
                    "TestInsert: Item3->Item2, structure is incorrect");
            }

            toString = item1.ToString();
            Console.WriteLine(toString);
            toString = item2.ToString();
            Console.WriteLine(toString);
            toString = item3.ToString();
            Console.WriteLine(toString);

            Console.WriteLine("TestInsert: End");
        }
    }
}
```

测试会生成如下漂亮的输出：

```
```
**************
TestInsert: Start
this(item1) next(null) prev(null)
this(item1) next(item2) prev(null)
this(item2) next(null) prev(item1)
this(item2) next(item3) prev(item1)
this(item3) next(null) prev(item2)
this(item1) next(item2) prev(null)
this(item2) next(item3) prev(item1)
this(item3) next(null) prev(item2)
TestInsert: End
```

漂亮的输出并不是对正确操作的验证。相反，详尽的输出使得事后调试更容易，以理解失败的原因。

在 `TestInsert()` 方法中，创建了一个场景，其中实例化了三个 `LinkedItem` 实例：`item1`、`item2` 和 `item3`。最初，这三个项没有链接，但我们使用 `Insert()` 方法将它们链接成一个结构，如图 8-4 所示。

**图 8-4.** *可测试的双向链表结构*

但要达到图 8-4 中的结构，需要一些中间步骤，并且在 `TestInsert()` 方法的实现中，这些中间步骤都经过了测试。每个步骤中，每个项的 `Next` 和 `Prev` 属性都会被测试其正确值。如果某些值不匹配，则会抛出异常以指示结构不正确。如果抛出异常，可视化结构的生成就变得重要了。（顺便提一下，在开发 `Insert()` 和 `Remove()` 算法时，可视化结构和测试代码帮助我找到了一个错误。）

`TestInsert()` 方法是一个上下文详尽测试的示例。可下载的源代码中包含其他几个详尽测试的示例。

## 调试与测试工具

考虑使用调试器来找出测试失败的原因是有道理的。然而，有了作为广泛测试框架一部分并生成大量输出的适当测试，对调试器的需求就减少了。在相信测试驱动开发（TDD）环境的人（包括我）中，关于调试器的价值存在一个问题。根据维基百科的测试驱动开发条目（http://en.wikipedia.org/Test-driven_development），“使用纯 TDD 进行新（‘绿地’）项目的程序员报告说，他们很少觉得需要调用调试器。与版本控制系统结合使用时，当测试意外失败时，将代码回滚到通过所有测试的最后一个版本几乎总是比调试更高效。”

调试器对于发现问题很有用，但对于理解问题的本质没有帮助。

好的测试可以验证场景。场景越多，测试就越多，代码的测试覆盖率就越高。如果某个特定场景失败，你就知道有问题。如果一切正常，直到你做了一个微小的更改导致测试失败，你就知道有问题。测试脚本是路标，告诉你什么在正常工作，什么可能不工作。通过使用调试器，你通常是在测试大块代码，并且需要费力地找到错误。调试器有其用途，但当你在许多场景中编写良好的测试时，你很少需要使用它。

说到编写测试，正如我在第 6 章中提到的，我可以引入一个测试框架，比如 `NUnit`（http://www.nunit.org）或 `Microsoft Visual Studio Team System`（http://msdn2.microsoft.com/）。
```