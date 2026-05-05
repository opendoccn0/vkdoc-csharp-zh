# 第 13 章 ■ 多线程全面解析

使用 `Join()` 本身并无额外益处。然而，当调用线程执行多个线程时，调用者希望在所有线程执行完毕后才继续执行。因此，在多线程场景下，你需要对每个线程都调用 `Join()`。

`Join()` 的另一种变体是带超时参数的版本。假设启动了一个线程，在最坏情况下你预估处理时间为 5 分钟。若超过处理时间，逻辑上应强制退出该线程。以下是实现该逻辑的代码：

```
if(!thread.Join(300000)) {
    thread.Abort();
}
```

在该示例中，调用 `Join()` 会使执行线程等待 300,000 毫秒（5 分钟）后再继续。如果发生超时，将返回 `false`，代码通过 `Abort()` 方法强制退出线程。

## 创建带状态的线程

在上述线程示例中，线程并未管理任何状态。在大多数情况下，你的线程会引用某些状态。在匿名方法和 Lambda 表达式的上下文中使用状态会带来挑战。（关于 Lambda 表达式如何管理状态的详细信息，请参阅第 11 章。）

### 实现 ThreadStart 委托

运行带状态线程的一种方法是定义一个实现 `ThreadStart` 委托类型的类型。以下示例定义了一个类，其中包含一个将由线程调用的方法。这里使用的技术是将经典的 .NET 1.*x* 类型委托传递给 `Thread` 类型。

```
class ThreadedTask {
    string _whatToSay;

    public ThreadedTask(string whatosay) {
        _whatToSay = whatosay;
    }

    public void MethodToRun() {
        Console.WriteLine("我在喋喋不休（" + _whatToSay + "）");
    }
}
```

要使用该方法，线程代码需修改如下：

```
ThreadedTask task = new ThreadedTask("你好");
Thread thread = new Thread(new ThreadStart(task.MethodToRun));
thread.Start();
```

在该示例中，`ThreadedTask` 类型以带状态的方式实例化，然后 `Thread` 通过带状态的 `task.MethodToRun()` 方法实例化。当线程启动时，数据成员 `_whatToSay` 将具有关联的状态。这段代码逻辑清晰，没有意外之处。

但如果你像下面这样两次使用带状态的方法呢？

```
ThreadedTask task = new ThreadedTask("你好");
Thread thread1 = new Thread(new ThreadStart(task.MethodToRun));
Thread thread2 = new Thread(new ThreadStart(task.MethodToRun));
thread1.Start();
thread2.Start();
```

这里有两个 `Thread` 实例，但只有一个 `task` 实例。这将导致两个线程执行相同的操作，更糟糕的是，两个线程共享同一个状态。共享状态本身并非错误，但需要特殊处理以确保状态的一致性。

你需要实例化一个单独的 `ThreadedTask` 并将其与一个单独的 `Thread` 实例关联，如下所示：

```
ThreadedTask task1 = new ThreadedTask("你好");
ThreadedTask task2 = new ThreadedTask("再见");
Thread thread1 = new Thread(new ThreadStart(task1.MethodToRun));
Thread thread2 = new Thread(new ThreadStart(task2.MethodToRun));
thread1.Start();
thread2.Start();
```

如果你正在运行一个带状态的方法，你需要将一个任务实例与一个线程实例关联起来。必须将单个任务实例与单个线程实例关联，这意味着你不能使用引用状态的内联匿名方法。相反，你需要使用第 11 章“在电子表格中使用 Lambda 表达式”一节中演示的解决方案。

### 使用线程参数

假设你想使用内联匿名方法或 Lambda 表达式，并且需要一个带状态的线程。你可以通过使用线程参数来实现这一点。线程参数类似于方法参数，不同之处在于数据被传递给实例化的线程，并且可以视为线程的构造函数。以下是使用线程参数的示例：

```
Thread thread = new Thread(
```


```csharp
(buffer) => { Console.WriteLine("You said (" + buffer.ToString() + ")"); }); thread.Start("my text");
```

现在，lambda 表达式有了一个参数。该参数是状态，你可以像操作其他变量一样操作它。当然，你不应将同一个变量实例传递给多个线程。这样做会导致并发问题，进而破坏状态的一致性。

使用线程参数有两个限制：你只能发送一个参数，并且该参数必须是对象。

**注意** 只允许使用单个线程参数虽然不便，但尚可接受。但要求该参数必须是对象这一点令人费解，因为 .NET 泛型已经存在。尽管如此，我们仍需遵守使用线程参数时的这两个限制。

## 线程间同步

当你有两个线程且它们共享状态（例如一个变量）时，就可能出现并发情况。如果两个线程都将数据视为只读，那么两个独立线程之间共享状态就不是问题。在多核多处理器机器上（如图 13-3 所示），如果一个核心上的线程读取了对象的状态，而另一个核心上的线程修改了该对象的状态，会发生什么？读取线程读取到的是什么？状态是否一致？很可能不一致，这就是为什么你需要同步对状态的访问。

让我们考虑一个简单的 .NET 集合类示例。以下源代码在调用线程中执行，实例化一个列表集合，然后向集合中添加两个数字：

```csharp
List<int> elements = new List<int>();
elements.Add(10);
elements.Add(20);
```

下一步，我们定义一个遍历 `elements` 集合的线程的源代码。

```csharp
Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        foreach (int item in elements) {
            Console.WriteLine("Item (" + item + ")");
            Thread.Sleep(1000);
        }
    });
```

该线程遍历数据，两个 `Thread.Sleep()` 调用让线程休眠 1000 毫秒，即 1 秒。通过让线程休眠，我们可以人为构造一种情况：在集合被遍历的同时，另一个线程向集合中添加元素。

向集合中添加元素的线程定义如下：

```csharp
Thread thread2 = new Thread(
    () => {
        Thread.Sleep(1500);
        elements.Add(30);
    });
```

两个线程按如下方式启动：

```csharp
thread1.Start();
thread2.Start();
```

运行这段多线程代码会引发异常，但不会立即发生。首先，调用线程创建并启动 `thread1` 和 `thread2`。`thread1` 休眠 1 秒，`thread2` 休眠 1.5 秒。`thread1` 唤醒后，遍历集合中的一个元素，然后再次休眠 1 秒。但在 `thread1` 再次唤醒之前，`thread2` 唤醒并向集合中添加了一个元素。当 `thread1` 再次唤醒并尝试遍历集合中的另一个元素时，就会引发异常，如图 13-4 所示。

![图 62](img/index-374_1.png)

**图 13-4.** *在 Visual C# Express 中，向集合添加元素后抛出的异常*

抛出 `InvalidOperationException` 表示在遍历集合时不能向集合中添加元素。集合类认为同时修改和遍历集合是一个坏主意。我同意集合类的观点，因为这样做可能导致不可预测的结果。

源代码中的问题在于如何在多线程上下文中使用集合类。在示例中，当集合被遍历时，元素被添加到了集合中。

一种解决方案是获取集合的快照，然后遍历该快照，从而释放主集合以供添加元素。一种常用的方法是使用 `System.Collections.ObjectModel.ReadOnlyCollection` 类型，如下例所示：

...



```csharp
using System.Collections.ObjectModel;

...

List<int> elements = new List<int>();

elements.Add(10);

elements.Add(20);

Thread thread1 =
new Thread(
() => {
Thread.Sleep(1000);
foreach (int item in new ReadOnlyCollection<int>(elements)) {
Console.WriteLine("Item (" + item + ")"); Thread.Sleep(1000);
}
});
```

第 13 章 ■ 多线程全面解析

**363**

```csharp
Thread thread2 =
new Thread(
() => {
Thread.Sleep(1500);
elements.Add(30);
});

thread1.Start();
thread2.Start();
```

改动之处在于加粗的代码，它实例化了 `System.Collections.ReadOnlyCollection` 类型，并将 `elements` 列表传递给它。`ReadOnlyCollection` 为泛型只读集合提供了基类。`foreach` 迭代器随后迭代一个基于原始集合的只读集合。然而，运行这段代码仍会引发相同的异常。这表明 `ReadOnlyCollection` 并非创建快照，而是对集合进行了屏蔽。这种屏蔽禁止向集合添加元素，但由于另一个线程走捷径直接修改了原始集合，因此只读集合也随之被修改。

假设将集合转换为只读集合的做法奏效了，那也解决不了任何问题！只读集合意味着第二个线程会引发异常，因为你无法向只读集合添加元素。关键在于，在编写共享变量的多线程代码时，并没有简单的解决方案，因为你试图解决的是如何让多个厨师在同一个厨房里高效工作的问题。

我们正在尝试解决经典的读者/写者问题，其中一些线程只关心读取数据，而另一些线程只关心修改数据。同步读者和写者的一种方法是使用排他锁，这样一次只允许一个线程进行读取或写入。

## 使用排他锁

在 .NET 中使用排他锁时，你实际上是在说：“只有一个线程可以执行这段代码。”如果两个线程想要执行某段特定代码，其中一个会被授予访问权限，而另一个线程则等待，直到被授予权限的线程退出该代码块。理解排他锁授予的是对代码的访问权限，而非数据，这一点很重要，但代码可以访问数据。并且由于只有一个线程在访问代码，这也就意味着只有一个线程可以访问数据。

以下是使用排他锁的代码示例：

```csharp
List<int> elements = new List<int>();

elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
() => {
Thread.Sleep(1000);
lock (elements) {
foreach (int item in elements) {
Console.WriteLine("Item (" + item + ")"); Thread.Sleep(1000);
}
}
});

Thread thread2 = new Thread(
() => {
Thread.Sleep(1500);
lock (elements) {
elements.Add(30);
}
});

thread1.Start();
thread2.Start();
```

加粗的行使用了 `lock` 关键字，它代表一个具有排他访问权限的代码块。每个实例中，线程只能被授予访问单个代码块的权限。如果你查看代码块内的代码，会发现集合在两个位置被访问。通过使用排他锁参数（即单个线程只能访问单个代码块），我们使得一个线程可以向集合写入数据，另一个线程可以从集合读取数据。

`lock` 语句有一个参数，该参数是一个用于锁定的引用。在两个线程中，这个引用都是 `elements`。这个公共引用同步了对代码的访问。在任何给定时刻，`lock` 块内的代码只会被一个线程执行。因此，`lock` 语句实现了一个理想特性——只有一个线程在访问读取或写入集合的代码。程序的执行流程如下：

1. 两个线程都等待。
2. 1 秒后，由于没有其他线程持有锁，thread1 获取了锁。
3. Thread1 执行其代码。



**4.** 当 `thread1` 执行完同步代码后，其他任何代码都无法获取与 `elements` 变量关联的锁。

**5.** 当 `thread2` 在休眠 1.5 秒后醒来时，它会尝试获取该锁，但由于 `thread1` 仍持有该锁，因此无法获取。于是第二个线程必须等待。

**6.** 又过了 1.5 秒后，`thread1` 在退出同步代码时释放了锁，从而允许第二个线程向集合中添加一个元素。这一次，没有抛出异常。

用于锁定所引用的对象不必是代码块内操作的那个引用。该引用仅仅是一个引用：一个任意的引用。你可以使用不同的对象实例，甚至可以实例化一个名为 `syncRoot` 的对象，如下所示：

```csharp
object _syncRoot = new Object();
...
lock(_syncRoot) {
    ...
}
```

在读取或写入对象时，你需要使用排他锁。不要以为只有在修改数据时才需要排他锁，因为读取者可能正在读取一个正在被修改的状态。正如集合示例所展示的，在读取集合的同时修改它会导致不一致并引发异常。以下代码在读取集合时没有加锁，结果导致抛出异常：

```csharp
List<int> elements = new List<int>();
elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        foreach (int item in elements) {
            Console.WriteLine("Item (" + item + ")");
            Thread.Sleep(1000);
        }
    });

Thread thread2 = new Thread(
    () => {
        Thread.Sleep(1500);
        lock (elements) {
            elements.Add(30);
        }
    });

thread1.Start();
thread2.Start();
```

回到那个能正常运行的代码，看起来一切似乎都没问题。从代码执行的角度来看，实际上也确实没问题。但从执行效率的角度来看，一切并不理想，因为对集合的读取导致写入者不必要地等待。

这个集合示例再次说明了编写多线程代码的难度。你希望能够向集合中添加元素，而不必等待其他线程遍历该集合。你希望既高效，又在逻辑上正确。

## 通过克隆实现同步

提高锁效率的一种方法是克隆对象，这样你读取的本地副本就不会加锁并阻碍其他线程。上述双线程示例可以重写如下：

```csharp
List<int> elements = new List<int>();
elements.Add(10);
elements.Add(20);

Thread thread1 = new Thread(
    () => {
        Thread.Sleep(1000);
        int[] items;
        lock (elements) {
            items = elements.ToArray();
        }
        foreach (int item in items) {
            Console.WriteLine("Item (" + item + ")");
            Thread.Sleep(1000);
        }
    });

Thread thread2 = new Thread(
    () => {
        Thread.Sleep(1500);
        lock (elements) {
            elements.Add(30);
        }
    });

thread1.Start();
thread2.Start();
```

代码仍然使用了锁，但仅在必要的地方使用。当遍历集合时，锁被应用于将集合复制到数组（`ToArray()`）的操作上。而对于数组本身的遍历，则没有加锁。当向集合写入时，则会有锁。

那么，对集合进行快照怎么会更高效呢？毕竟拍摄快照本身也需要时间。答案是：快照方法可能并非绝对更高效，但它能更有效地利用时间片。

想象一下一个加载文本的文字处理器。当 Microsoft Word 加载文本时，它会立即显示第一页，让你可以马上开始编辑。在后台，你会看到其他页面正在加载并准备编辑。使用快照方法，你也能获得同样的效果。当你需要处理多核 CPU 时，快照方法会变得更加有效和高效。



