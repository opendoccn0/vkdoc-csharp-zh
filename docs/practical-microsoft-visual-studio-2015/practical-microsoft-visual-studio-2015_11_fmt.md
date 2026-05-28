# 8. 测试

在每个生产产品的行业中，都存在某种程度的验证，以确保产品达到一定的质量标准。在某些行业，这种检查并非针对每件产品，而是对批次产品进行抽样（例如，食品行业从一批产品中抽取一件，测试其各项质量指标是否在预期范围内）。其他行业可能使用夹具或模板来确保或验证质量。但很少有行业在产品交付客户前完全不进行任何检查。

软件也不例外。软件开发人员产出的代码应以类似方式验证。尽管我们有时更关注编码或软件设计方面，但确保最终产品没有缺陷是软件开发人员和设计师的重要责任。让我们看看一些能帮助我们在 Visual Studio 2015 中更有效完成此任务的原则和实践。

本章重点介绍如何验证或测试软件，以确保其按预期运行且无不良副作用。大部分内容将描述 Visual Studio 中使用 `MS Test` 进行自动化测试的功能。

## 测试

"测试"一词含义广泛，可能指通过用户界面测试系统，也可能指通过代码或 API 测试系统。本章仅关注通过代码或 API 进行的自动化测试。测试有多种类型，通常只有少数几种适用于自动化测试。大多数情况下，自动化测试也被称为单元测试，因此我将通常用单元测试指代自动化测试，部分原因是测试框架使用了该术语。

### 单元测试

单元测试是可用于验证应用程序代码的测试类型之一。单元测试是对最小代码单元——方法——进行测试的行为。有许多单元测试框架支持单元测试，但它们本质上只是自动化测试框架。它们不限制测试的深度，只要求在测试过程中调用被测系统的零个或多个方法。代码覆盖率工具可与单元测试框架结合使用，以监控和跟踪测试的深度。因此，自动化测试的类型可以是单元测试、集成测试、功能测试、用户验收测试等。还有其他框架支持这些其他类型的测试（例如测试与用户界面交互的能力）。

### 单元测试模式

### 测试替身

测试替身就是用来替代其他对象或扮演其他对象角色的东西。

术语“mock”常被用作测试替身的同义词。Mock 是使用测试替身来隔离测试代码这一行为的通用术语。Mock 是一种替代其他对象并以特定方式行动（它模拟其他对象）的东西，这样交互就发生在 mock 与被测试的代码之间，从而实现隔离。已知的副作用来自 mock，因此未知因素被限制在被测试的系统中，并可以在隔离状态下进行断言。然后，mock 被用来验证被测试系统是否以预期的方式使用了它。

例如，清单 8-1 展示了一个 CSV 解析器类。这个类使用了清单 8-2 中详述的 `IFileSystem` 接口。清单 8-3 展示了 `IFileSystem` 的一个示例实现，名为 `LocalFileSystem`。

```
public class CsvParser
{
    IFileSystem fileSystem;
    public CsvParser(IFileSystem fileSystem)
    {
        this.fileSystem = fileSystem;
    }
    public IEnumerable> Parse(string filename)
    {
        var stream = fileSystem.OpenFile(filename);
        using (var reader = new StreamReader(stream, Encoding.Unicode))
        {
            string line;
            do
            {
                line = reader.ReadLine();
                if (line != null) yield return line.Split(',');
            } while (line != null);
        }
    }
}
清单 8-1.
一个 CSV 解析器类
```

```
public interface IFileSystem
{
    Stream OpenFile(string name);
}
清单 8-2.
一个 IFileSystem 接口
```

```
public class LocalFileSystem : IFileSystem
{
    private string root = ".";
    public Stream OpenFile(string name)
    {
        return File.OpenWrite(Path.Combine(root, name));
    }
}
清单 8-3.
一个 IFileSystem 实现
```

我们可以创建一个 mock 的 `IFileSystem` 实现（`MockFileSystem`，详见清单 8-5），并将其与 `CsvParser` 一起使用，以验证 `IFileSystem` 对象是如何被使用的。例如，如果我们想验证 `CsvParser` 在解析时是否正确打开了文件，清单 8-4 展示了一个我们可以编写来进行断言的示例测试。

```
[TestMethod]
public void ParsingCsvOpensFile()
{
    var  mockFileSystem = new MockFileSystem("1,2,3\n4,5,6");
    var sut = new CsvParser(mockFileSystem);
    var data = sut.Parse("test");
    var lineCount = data.Count();
    Assert.IsTrue(mockFileSystem.VerifyFileOpened());
}
清单 8-4.
断言一个 Mock 文件系统
```

```
public class MockFileSystem : IFileSystem
{
    private bool openFileCalled;
    public Stream Stream { get; private set; }
    public MockFileSystem(string fileData)
    {
        Stream = new MemoryStream(Encoding.Unicode.GetBytes(fileData));
    }
    public MockFileSystem(Stream stream)
    {
        Stream = stream;
    }
    public Stream OpenFile(string name)
    {
        openFileCalled = true;
        return Stream;
    }
    public bool VerifyFileOpened()
    {
        return openFileCalled;
    }
}
清单 8-5.
一个 IFileSystem Mock
```

`桩（Stub）` 是一种为被测试系统提供输入的测试替身。被测试系统会调用它（调用方法、调用属性 getter 或 setter 等），而桩会以非常特定、预定的方式做出响应，这样唯一的未知因素就是被测试系统如何与桩进行交互。在隔离状态下测试系统，并且只使用以预定方式响应的桩，可以确保测试只隔离被测试系统，以断言其按预期运行。

`间谍（Spy）` 是一种观察被测试系统输出的测试替身。当你想要验证被测试系统与依赖对象的交互时，通常会使用间谍。类似于清单 8-4，我们可以创建一个测试来验证 `CsvParser`。但是，我们不验证 `IFileSystem.FileOpen` 是否被调用，而是验证 `Stream.Read` 是否被调用。一个实现此目的的测试可能类似于清单 8-6。

```
[TestMethod]
public void ParsingCsvReadsFile()
{
    var spyStream = new SpyStream(Encoding.Unicode.GetBytes("1,2,3\n4,5,6"));
    var mockFileSystem = new MockFileSystem(spyStream);
    var sut = new CsvParser(mockFileSystem);
    var data = sut.Parse("test");
    var lineCount = data.Count();
    Assert.IsTrue(spyStream.ReadCalled);
}
清单 8-6.
验证 Stream.Read 被调用
```

你会注意到，我们现在向 `MockFileSystem` 注入了一种新类型的流，叫做 `SpyStream`。这个类的行为类似于 `Stream`，但允许我们监视被测试系统传递给它的输入。`SpyStream` 的实现见清单 8-7。

```
public class SpyStream : Stream
{
    private byte[] streamData;
    public SpyStream(byte[] streamData)
    {
        this.streamData = streamData;
    }
    public bool FlushCalled { get; private set; }
    public long Offset { get; private set; }
    public bool SeekCalled { get; private set; }
    public override void Flush()
    {
        FlushCalled = true;
    }
    public bool SetLengthCalled { get; set; }
    public bool ReadCalled { get; private set; }
    public override long Seek(long offset, SeekOrigin origin)
    {
        SeekCalled = true;
        switch (origin)
        {
            case SeekOrigin.Begin:
                Offset = Math.Min(streamData.Length, offset);
                break;
            case SeekOrigin.Current:
                Offset = Math.Min(streamData.Length,
                    Offset + offset);
                break;
            case SeekOrigin.End:
                Offset = Math.Min(streamData.Length,
                    Offset - offset);
                break;
            default:
                throw new ArgumentOutOfRangeException(nameof(origin), origin, null);
        }
        return Offset;
    }
    public override void SetLength(long value)
    {
        SetLengthCalled = true;
        if (value  int.MaxValue)
            throw new ArgumentOutOfRangeException(nameof(value));
        Array.Resize(ref streamData, (int) value);
    }
    public override int Read(byte[] buffer, int offset, int count)
    {
        ReadCalled = true;
        int bytesToCopy = (int) Math.Min(count,
            streamData.Length - Offset);
        Array.Copy(streamData, Offset, buffer, offset, bytesToCopy);
        Offset += bytesToCopy;
        return bytesToCopy;
    }
    public override void Write(byte[] buffer, int offset, int count)
    {
        var bytesToCopy = Math.Min(count, buffer.Length - offset);
        if(Offset + bytesToCopy > streamData.Length)
            Array.Resize(ref streamData, (int) (Offset + bytesToCopy));
        Array.Copy(buffer, offset, streamData, Offset, bytesToCopy);
    }
    public override bool CanRead => true;
    public override bool CanSeek => true;
    public override bool CanWrite => true;
    public override long Length => streamData.Length;
    public override long Position
    {
        get
        {
            return Offset;
        }
        set
        {
            Offset = value;
            if (Offset > streamData.Length)
            {
                Array.Resize(ref streamData, (int)Offset);
            }
        }
    }
}
```
清单 8-7. `SpyStream` 实现

**哑元（Dummy）** 是一种用作值的测试替身，这个值要么提供给被测试系统，要么是被测试系统所需的其他东西。使用哑元值仅仅是因为需要一个值；哑元本身不会被验证。`null` 常被用作哑元值（例如哑元参数）。哑元有时是一种桩（参见关于伪对象的章节），因为被测试系统可能需要对其执行操作，但它被当作哑元使用，因为桩的输入不会被验证。

**伪对象（Fake）** 与桩几乎相同，区别在于它没有被赋予任何预定状态（除了默认的实例状态）。被测试系统与伪对象的交互方式与桩相同，并且假设与伪对象的交互是一致的，那么它会给被测试系统带来一致的输入。伪对象类似于哑元，在某些上下文中，它被视为一种哑元。

## 安排-执行-断言

组织单元测试有多种方式。其中最常用的方法之一被称为"安排-执行-断言"。这是一种帮助记忆测试组织方式的技巧：测试方法开头部分用于安排被测系统（`SUT`），中间部分用于调用被测试代码（对其执行操作），最后部分用于断言证明测试通过的条件。换句话说，"安排所有必要的先决条件和输入，对被测对象或方法执行操作，断言预期结果已发生"。单元测试代码中的每个部分（或"段落"）之间用空行分隔。

### 安排

安排部分是测试的准备工作。安排测试通常涉及创建需要被操作或与操作对象配合使用的任何对象。这种安排/执行/断言的组织技巧实际上让每个测试方法成为完整的测试，类本身除了作为测试方法的容器（类似命名空间）外，几乎不需要包含其他内容。

### 执行

执行部分是对被测系统实际执行操作的部分。这可能少至一行代码，也可能包含多行代码。通常，我们希望每个测试专注于一个断言（即验证一件事），因此对被测系统执行操作的代码量应尽量精简。如果你发现执行部分包含大量代码，这可能是一个代码坏味道，或许需要进行重构。

### 断言

正如执行部分所述，通常我们希望每个测试只断言一件事。这样做是为了获得关于哪些功能失效的细粒度反馈（同时意味着单个测试运行更快，修复涉及的影响代码更少等）。此外，当只断言一件事时，测试命名也更容易。如果你断言`MethodX`不会抛出异常，那么将其命名为`MethodXDoesNotThrow`就很简单。

将安排-执行-断言整合在一起，你可以在代码清单 8-8 中看到具体形式。

```
[TestMethod]
public void CalculatingAgeOfMajorityOnBirthdayWorksCorrectly()
{
    var dateCalculator = new DateCalculator();
    var policyCalculator = new PolicyCalculator(dateCalculator);
    var isAgeOfMajority = policyCalculator.IsAgeOfMajority(
        DateTime.Now.Subtract(TimeSpan.FromDays(365 * 25)),
        new RegionInfo("US"), "MS")
    Assert.IsTrue(isAgeOfMajority);
}
```
代码清单 8-8. 安排-执行-断言测试

#### 优势

安排-执行-断言技巧简单明了。它易于理解，且与测试相关的所有内容都集中在一处。它还清晰地将被测内容与设置和验证代码区分开来。

#### 劣势

# 安排-执行-断言技巧的缺点

安排-执行-断言技巧的缺点在于它忽略了单元测试框架的强大功能。每个测试都独立存在于一个测试方法中，忽略了测试类或测试夹具的测试流程。例如，MS Test 提供了`TestInitialize`特性，用于标记在每个`TestMethod`之前调用的方法，以"初始化"类实例的状态。还有`ClassInitialize`特性，在运行第一个测试之前调用，用于初始化类实例的状态。由于安排部分属于每个测试方法，`TestInitialize`和`ClassInitialize`被完全忽略。所有安排工作都应在测试方法内完成，因此无需使用静态字段或实例字段。

由于每个方法都是独立的测试，测试类很容易变得杂乱无章。由于高度独立性，没有任何机制（例如编译器语法检查）能保证测试方法在类中保持内聚性。这可能导致类内容混乱、命名不当（甚至出现`TestClass1`这样的名称），因为缺乏内聚性的类很难简洁地命名。测试类命名不当，就难以对测试进行分组，从而使测试结果的可读性降低。

缺乏内聚性的类没有理由保持短小，因此另一个缺点是测试类可能变得非常庞大。

## 给定-当-然后

另一种来自行为驱动开发（BDD）的组织技巧称为"给定-当-然后"。这种技巧基于一种可读性强的描述先决条件和验收标准的方法。其格式类似于用户故事，即用人类可读的形式描述：给定一个先决条件，当执行某个操作时，然后某个后置条件成立。例如：

> 给定账户处于透支状态，当客户请求取款时，然后确保账户被扣款。

这种风格与用户故事类似，应由业务相关方收集或完全由他们编写。这就是为什么它采用英文散文形式。它有效地描述了验收标准。

每个语句可能包含多个部分，用"和"连接，例如：给定账户处于透支状态，且卡片有效……

### 给定

"给定"描述了测试的初始上下文。对于任意数量的测试，可能有多个测试共享特定的初始上下文。"给定"实际上与"安排-执行-断言"中的"安排"相同。

我发现使用测试来包含上下文非常有用。许多测试可能具有相同的"给定"上下文，因此将所有（或部分）适用于该"给定"上下文的测试分组，有助于组织测试类。这也有助于命名（命名是软件开发三大难题之一）。例如，在前面的"给定-当-然后"示例中，我们可以将测试类命名为`AccountInCredit`（我倾向于不加"给定"前缀，因为所有类都会包含它，显得多余）。"给定"上下文可能包含多个部分，在这种情况下，我们可以为每个独特的上下文创建不同的类。

### 当

"当"描述了在给定上下文中发生的操作。这可以与"安排-执行-断言"中的"执行"相关联。这实际上就是测试方法中将要发生的事情（不包括断言）。我发现"当"语句对于命名测试方法很有用。因此，在前面的示例中，我们可以将测试方法命名为`CustomerRequestsCash`。通常"当"语句不包含多个部分，因为我们希望专注于单一操作，即正在执行的动作。

### 然后

"然后"描述了预期结果。"然后"可以像"给定"一样，包含多个由"和"连接的部分。在这些情况下，我倾向于编写多个测试，并将每个"和"语句包含在测试名称中。因此，如果我有这样的"然后"语句："……然后确保账户被扣款，且确保现金被发放"，我会在`AccountInCredit`类中编写两个测试方法：`CustomerRequestsCashAccountDebited`和`CustomerRequestsCashDispensed`。这样每个测试方法只有一个断言，而不是多个，从而更容易追踪可能需要修复的问题。

#### 优势

我发现这种设计和组织测试的方法具有若干优势。最重要的优势在于它基于业务干系人的验收标准。你获得的验收标准越多，应用程序在用户眼中的质量就越高。我还发现，`given`、`when`、`then` 为测试的命名和分组提供了极大的便利。我曾参与过许多项目，其中测试命名充其量只能算混乱。这种方法无需太多思考（除了获取 `given`、`when`、`then` 的故事）就能为测试和测试类增加清晰的结构。

这项技术还将共享的上下文和状态从方法中提取出来，放入类中。这能更好地利用测试框架，并使该上下文可共享。如果你将某个 `given` 上下文拆分到多个类中，该上下文甚至可以放在基类中。因此，它提供了更面向对象的测试。

对于更偏技术、与开发者相关的测试，开发者可以轻松地代入干系人的角色，并了解任何操作的上下文和验收标准。他们应该能够轻松地为较低级别的测试编写 `given`、`when`、`then`。

`given`、`when`、`then` 专注于功能验收标准，因此有助于编写验证功能的单元测试。

#### 劣势

如果你无法接触到业务干系人，那么除了底层代码之外，可能很难获取 `given`、`when`、`then` 的故事。这可能导致开发者尝试自行编造。（我不太赞成开发者扮演干系人的角色，因为这存在利益冲突的嫌疑；他们或多或少会带有偏见。）因此，如果你无法接触到业务干系人，那么使用 `given`、`when`、`then` 进行测试类和方法的命名同样可能存在问题。

取决于你的观点，这些测试非常侧重于功能，而非基于交互。如果你希望验证交互，`given`、`when`、`then` 可能不是一个好的选择。

### 记录、回放

还有第三种组织测试方法的方式。它不太常见，并且依赖于（或由）一部分模拟框架驱动。我在这里提到它，只是因为你可能会在实际项目中遇到它（特别是如果你使用 Rhino Mocks）。我越来越少看到它，因为大多数模拟框架都以某种方式支持 `arrange`、`act`、`assert`。

`record`、`replay` 的理念是，模拟框架“记录”对模拟对象的使用，并通过“回放”记录的操作来进行验证。

#### 优势

这种风格或模型实际上源于使用了模拟对象这一事实。回想一下，模拟对象是一种执行验证的测试替身。因此，`record`、`replay` 模型在这种范式中可能更有意义，因为模拟对象的“记录”（即被操作的对象）与安排或操作是不同的（也许 `record`、`replay` 源于 `arrange`、`act`、`assert` 的模糊性问题）。话虽如此，模拟对象的使用及其对操作的“记录”很容易被视为 `arrange`、`act`、`assert` 模型中 `arrange` 和/或 `act` 的一部分。

#### 劣势

该模型是模拟对象特有的，因此可能偏离其他可能没有或不需要模拟对象的测试风格。

通常，模拟框架倾向于支持 `arrange`、`act`、`assert` 风格，因此 `record`、`replay` 并非强加给开发者。值得注意的是，在某些模拟框架中，单元测试末尾可能会使用“verify”而非“assert”。

我还发现，这种测试方法组织风格旨在验证交互，而非副作用或最终状态。就个人而言，我发现断言最终状态或副作用更有价值，如果你倾向于采用这种方式进行测试，那么 `record`、`replay` 风格可能显得不自然。

### 测试命名

我认为测试命名是单元/自动化测试中最容易被忽视的部分之一。部分原因源于我们选择组织测试的风格，也许部分原因来自 Visual Studio 创建的默认类/方法名称。代码清单 8-9 是添加测试项目时 Visual Studio 生成的默认测试方法。无论原因如何，开发者使用不清晰的名称对自己并无益处。

```
namespace UnitTestProject1
{
    [TestClass]
    public class UnitTest1
    {
        [TestMethod]
        public void TestMethod1()
        {
        }
    }
}
```

代码清单 8-9. Visual Studio 生成的默认测试类

当我们执行代码清单 8-1 中的测试并查看测试资源管理器（见图 8-1）时，我们可以看到我们看不到任何关于类名的信息，只能看到测试名称。想象一下，如果我们只是增加方法名称上的数字；想象一下我们从测试资源管理器中能获得多少信息？

![A396032_1_En_8_Fig1_HTML.jpg](img/A396032_1_En_8_Fig1_HTML.jpg)

图 8-1. 测试资源管理器显示来自代码清单 8-1 的测试

不幸的是，测试资源管理器提供的使结果更清晰的选项很少。默认情况下，你可以按结果（通过、跳过、失败和未运行）对测试方法名称进行分组。你可以将其更改为按类、持续时间、特性（类别）或项目进行分组。所有其他分组都包含测试的状态（通过、失败、跳过和未运行）。因此，我发现按结果分组是最没用的分组，因为它重复了信息并忽略了其他重要信息。我个人更喜欢按类分组，因为我可以在结果中从类名获得额外的元数据，同时仍然保留通过/失败/跳过/未运行的信息。例如，假设我们有命名不佳的测试方法（例如，跨类重复的名称），并且我们接受测试资源管理器中的默认分组。我们最终可能会得到如图 8-2 所示的显示。

![A396032_1_En_8_Fig2_HTML.jpg](img/A396032_1_En_8_Fig2_HTML.jpg)

图 8-2. 接受测试资源管理器中的默认分组

暂时忽略名称的完全无用性，只看一个事实：尽管有两个通过的测试和两个跳过的测试，但在每个分组内，似乎同一个测试被列出了两次。如果我们按类对这些相同的结果进行分组，如图 8-3 所示，我们可以更清晰地了解结果。

![A396032_1_En_8_Fig3_HTML.jpg](img/A396032_1_En_8_Fig3_HTML.jpg)

图 8-3. 在测试资源管理器中按类对结果进行分组

我们仍然可以看到哪些是通过、跳过、失败和未运行的，但现在更清楚的是，实际上有四个测试，而不是两个。当你添加更清晰的类名和测试名称时，你可以获得结果的结构化视图。

如你所见，尽管测试名称相同，但你可以看到每个测试方法属于哪个测试类，从而更容易查看当前状态。

尽管任何连贯的测试类都可以被很好地命名，但每种组织技术都提供了一些独特的命名能力。我们现在将更深入地探讨这些。

## 安排、操作、断言

实际上，没有什么可以用来分析 `act`/`arrange`/`assert` 测试类是否或是否保持了良好的命名。每个方法完全独立，方法之间没有任何共享内容。由于方法之间缺乏内聚性，度量指标非常低甚至为零，因此无法用于衡量测试类是否保持了内聚性。

这种内聚性的缺乏意味着很难对测试类进行命名。在某些情况下，它们最终被命名为 `TestClass1` 等。通过采用不同的方式来组织测试和测试类，可以使命名更加清晰。

### 给定、当、那么

采用“给定、当、那么”的组织技巧时，给定的前置条件会成为类的状态，而非方法的状态。内聚性指标随后可作为衡量测试类命名是否恰当的标准。如果内聚性较低（即测试方法未能一致地使用共享状态），则类很可能命名不当。如果内聚性较高，则所有测试方法都在操作相同的类状态，因此只要类名清晰，这些方法必然紧密相关。

## 模拟

如前所述，单元测试是对单个单元的测试。测试多个单元的测试实际上是在测试多个单元的集成。尽管编写完美的测试很难，尤其是在测试存在设计问题的代码时，但模拟能帮助我们尽可能使测试接近单元测试。

有许多模拟框架（或隔离框架）可以承担创建测试替身的大部分繁重工作。这些框架允许在测试运行时动态构建测试替身，从而无需编写和维护完整的测试替身类。

### Microsoft Fakes

Visual Studio 2015（企业版）中内置的一个隔离框架就是 `Microsoft Fakes`。

我发现 `Microsoft Fakes` 中使用的术语有些令人困惑，并且与社区其他部分明显不同。例如，该框架名为 `Microsoft Fakes`，但目前仅通过存根和填充来支持隔离。

虽然不完全明确，但我认为术语“fake”的使用方式与“测试替身”类似。

在 `Microsoft Fakes` 中，存根实际上确实是一个存根（尽管其行为取决于如何使用，如前所述）。通常，存根与应用程序代码（即你编写的代码）一起使用。建议遵循普遍接受的松散耦合设计，而不是简单地使用填充来隔离测试那些原本无法模拟的类型（例如，紧耦合设计）。

`Microsoft Fakes` 的工作方式是，你必须为给定的被引用程序集添加一个 `Microsoft Fakes` 程序集。例如，如果我要编写一个测试来验证某个项目中的类型，并模拟同一程序集中的另一个类型（例如 `ConsoleApplication1`），我会展开测试项目的引用，右键点击 `ConsoleApplication1` 程序集，然后点击“添加 Fakes 程序集”（此功能仅适用于旗舰版），如图 8-4 所示。

![A396032_1_En_8_Fig4_HTML.jpg](img/A396032_1_En_8_Fig4_HTML.jpg)

图 8-4. 添加 Fakes 程序集功能

一旦添加了此 fakes 程序集，测试代码就可以使用一些新功能。在存根的上下文中，在原始程序集（即执行了添加 fakes 程序集操作的程序集）的命名空间内，将会出现一个 `Fakes` 命名空间。在前面的例子中，我们现在可以访问 `ConsoleApplication1.Fakes` 命名空间。这个新的命名空间将包含新生成的存根类型，这些类型是原始程序集中类型的存根。

假设我们在 `ConsoleApplication1` 项目中有一个 `IDateCalculated` 接口，它定义了 `ConsoleApplication1` 中另一个名为 `PolicyCalculate`（用于计算策略）的类型所使用的各种日期计算。我们可以使用 `Microsoft Fakes` 存根来模拟 `PolicyCalculator`，而不是手动创建一个类来实现。`Microsoft Fakes` 的工作方式是在 `Fakes` 命名空间内为原始程序集中的所有类型创建存根，并在名称前加上 `Stub` 前缀。因此，对于 `IDateCalculator`，我们现在在 `Fakes` 命名空间中会有一个名为 `StubIDateCalculator` 的类型。`IDateCalculator` 有一个方法 `AgeInYears`，用于计算两个日期之间的年数（年龄）。清单 8-10 展示了 `IDateCalculator`。

```
public interface IDateCalculator
{
    int AgeInYears(DateTime dateOfBirth);
}
```

清单 8-10. `IDateCalculator` 接口

为完整起见，`IDateCalculator` 的一个实现可能如清单 8-11 所示。

```
public class DateCalculator : IDateCalculator
{
    public int AgeInYears(DateTime dateOfBirth)
    {
        DateTime today = DateTime.Today;
        int age = today.Year - dateOfBirth.Year;
        if (dateOfBirth > today.AddYears(-age))
            age--;
        return age;
    }
}
```

清单 8-11. 一个 `IDateCalculator` 实现

#### Microsoft Fakes 中的存根和填充码

这些存根的使用方式是直接实例化，然后将必要的行为注入存根，或者使用默认行为（如假对象或哑对象）。每种存根类型实际上都是接口的一个实现，并包含一系列允许将行为注入存根的 `Func` 和 `Action` 委托。这些委托字段的命名遵循 `方法名参数类型` 的格式。因此，我们的 `AgeInYears` 属性的委托将被命名为 `AgeInYearsDateTime`。要存根化 `AgeInYears` 使其始终返回一个一致的值（例如 `44`），我们可以将 `AgeInYearsDateTime` 设置为一个始终返回 `44` 的委托。这一点，连同对 `PolicyCalculator.IsAgeOfMajority` 的完整测试，可以在代码清单 8-12 中看到。

```
[TestMethod]
public void CalculatingAgeOfMajorityOnBirthdayWorksCorrectly()
{
    IDateCalculator dateCalculator =
        new ConsoleApplication1.Fakes.StubIDateCalculator
        {
            AgeInYearsDateTime = _ => 44
        };
    var policyCalculator = new PolicyCalculator(dateCalculator);
    Assert.IsTrue(policyCalculator.IsAgeOfMajority(
        new DateTime(1968, 11, 05), new RegionInfo("US"), "MS"));
}
```

代码清单 8-12. `AgeInYears` 属性的存根

填充码是 `Microsoft Fakes` 引入的一种新型测试替身。填充码本质上是一个存根，但它是一个生成的对象，可以将调用重定向到通常无法模拟的类型。这种调用重定向发生在运行时。与我们为自身类型添加存根能力的方式相同，我们也可以通过添加 Fakes 程序集来为第三方类型添加填充码。例如，如果要测试一个使用 `System.DateTime` 的类型，可以展开测试项目的引用，右键单击 `System`，然后点击“添加 Fakes 程序集”，如图 8-5 所示。

![A396032_1_En_8_Fig5_HTML.jpg](img/A396032_1_En_8_Fig5_HTML.jpg)

图 8-5. 填充码是 Microsoft Fakes 引入的一种新型测试替身

与存根类似，为第三方程序集添加 Fakes 程序集会在该原始程序集的命名空间中引入一个 `Fakes` 命名空间。在我们的 `System.DateTime` 示例中，我们现在可以访问 `System.Fakes` 命名空间。该命名空间中的填充码遵循与存根类似的命名格式，只是前缀为 `Shim`。因此，对于 `System.DateTime`，现在将有一个完全限定的类型 `System.Fakes.ShimDateTime`，我们可以在测试中使用它。填充码的工作方式与存根非常相似，其实例包含多个委托字段，我们可以通过这些字段注入行为，但填充码是单例的，因此我们无法实例化新的填充码。

你可能会质疑，如果要在多个测试中使用相同类型的填充码，这该如何工作。如果它们是单例的，那么在一个测试中注入的行为会不会泄漏到另一个测试中？Fakes 通过创建上下文来保存行为，从而处理这个问题。当每个上下文被释放时，与该填充码关联的行为也会丢失，从而防止行为在测试之间泄漏。该上下文通过 `ShimsContext.Create()` 创建，并且是可释放的，在释放时（即 `using` 块结束时）会被“释放”。代码清单 8-13 展示了这样一个上下文的创建过程，将 1968 年 11 月 11 日作为 `DateTime.Today` 返回的值注入，以及对 `DateCalculator.AgeInYears` 的测试。填充码工作的底层本质（通过有效地将调用从一个地方重定向到另一个地方）可能就是填充码不作为实例而仅作为单例运行的原因。

```csharp
[TestMethod]
public void CalculatingAgeOnBirthdayWorksCorrectly()
{
    using (ShimsContext.Create())
    {
        System.Fakes.ShimDateTime.TodayGet =
            () => new DateTime(2012, 11, 05);
        var calculator = new DateCalculator();
        var age = calculator.AgeInYears(new DateTime(1968, 11, 05));
        Assert.AreEqual(44, age);
    }
}
```
代码清单 8-13. 填充码上下文示例

还有其他几种测试类型可以帮助我们专注于有效地对代码进行单元测试。现在让我们来看看这些测试。

## Moq

典型的模拟框架，如 Moq，允许进行相当无痛的记录-回放白盒测试。Moq 通过验证记录的操作中某个方法是否被调用来实现这一点。代码清单 8-14 展示了一个测试，该测试验证我们的 `CsvParser.Parse` 方法最终调用了 `Stream.Read`。

```csharp
[TestMethod]
public void ParsingCsvInvokesStreamRead()
{
    var mockStream = new Mock<Stream>();                ❶
    mockStream
        .SetupGet(m => m.CanRead)
        .Returns(true);
    var mockFileSystem = new MockFileSystem(mockStream.Object);    ❷
    var sut = new CsvParser(mockFileSystem);
    var data = sut.Parse("test");
    var lineCount = data.Count();
    mockStream.Verify(m => m.Read(It.IsAny<byte[]>(),        ❸
        It.IsAny<int>(), It.IsAny<int>()));
}
```
代码清单 8-14. 使用 Moq 进行记录-回放

在❶处，我们构造并设置我们的模拟对象。`SetupGet(m=>m.CanRead)` 表示我们要设置 `Stream.CanRead` 的响应方式。在这种情况下，我们将其设置为始终返回 `true`（即 `Stream` 是可读的）。

在❷处，我们将模拟的 `Stream` 对象实例传递给 `MockFileSystem` 构造函数，并对 `CsvParser` 执行测试。

在❸处，我们要求模拟对象验证 `Read` 是否被调用，其中 `buffer` 参数为任意类型的 `byte[]`，`count` 和 `offset` 参数为任意整数值。

我们并非必须使用第三方框架来执行这种白盒测试。正如我们之前在间谍对象中看到的，我们使用一种特殊的测试替身——间谍——来监视替身的使用方式。代码清单 8-15 展示了使用间谍执行白盒测试的代码。

```csharp
[TestMethod]
public void ParsingCsvReadsFile()
{
    var spyStream = new SpyStream(Encoding.Unicode.GetBytes("1,2,3\n4,5,6"));
    var mockFileSystem = new MockFileSystem(spyStream);
    var sut = new CsvParser(mockFileSystem);
    var data = sut.Parse("test");
    var lineCount = data.Count();
    Assert.IsTrue(spyStream.ReadCalled);
}
```
代码清单 8-15. 使用间谍进行白盒测试

当然，这要求我们创建一个间谍类型来记录要监视的操作。从技术上讲，你也可以使用 Microsoft Fakes 和存根来实现这一点。你只需创建一个 `Stream` 的存根，该存根会跟踪 `Read` 是否被调用（当然，还要执行 `Read` 的其他职责）。代码清单 8-16 是一个利用 Microsoft Fakes 执行白盒测试的示例。

```csharp
[TestMethod]
public void ParsingCsvInvokesStreamReadViaShim()
{
    bool readWasCalled = false;                        ❶
    int position = 0;
    var stream = new System.IO.Fakes.StubStream
    {
        CanReadGet = () => true,
        ReadByteArrayInt32Int32 = (buffer, offset, count) =>
        {
            readWasCalled = true;
            var bytes = Encoding.Unicode.GetBytes("1,2,3\n4,5,6");
            var bytesToCopy = Math.Min(count, bytes.Length) - position;
            Array.Copy(bytes, 0, buffer, offset, bytesToCopy);
            position += bytesToCopy;
            return bytesToCopy;
        }
    };
    var fileSystem = new ConsoleApplication1.Fakes.StubIFileSystem    ❷
    {
        OpenFileString = name => stream
    };
    var sut = new CsvParser(fileSystem);
    var data = sut.Parse("test");
    var lineCount = data.Count();
    Assert.IsTrue(readWasCalled);                        ❸
}
```
代码清单 8-16. 使用 Microsoft Fakes 进行白盒测试

在❶处，我们开始设置 `Stream` 存根。它需要模拟 `Stream.Read`，因此我们需要跟踪流中的位置，并且由于我们要进行白盒测试，所以需要知道 `Read` 是否被调用。

在❷处，我们创建一个 `IFileSystem` 存根，当调用 `OpenFile` 时，它只返回存根 `Stream`。

直到❸处，我们一直在对被测系统进行操作。在对被测系统进行操作之后，我们只需验证 `readWasCalled` 变量是否被设置为 `true`，这表明 `CsvParser.Parse` 调用了 `Stream.Read`。

虽然这种类型的测试可以使用 Microsoft Fakes 完成，但我发现使用其他模拟框架（如 Moq）来做这件事要容易得多，也更简洁。

### 白盒测试

我们讨论了模拟、录制与回放，以及它们如何有效地测试交互而非副作用或功能。这实际上就是白盒测试的本质。

白盒测试是指了解被测对象（即“盒子”）的内部工作原理，并基于此知识进行测试。可以使用模拟来验证某些方法是否被调用或属性是否被访问。

单元测试中的白盒测试可以验证代码是否按预期执行。

### 黑盒测试

黑盒测试是更典型的单元测试类型。黑盒测试仅通过公共或已发布的接口来测试“盒子”。它不关心任何无法从接口推断出的内部实现细节（好的抽象不应泄露太多实现细节）。

在单元测试的语境下，这实际上归结为测试系统的功能。

# 单元测试技术概览

如前所述，这种功能性测试基本上就是设置前置条件、执行测试并验证输出（或状态变化）。请参阅“安排-执行-断言”和“给定-当-则”相关章节。

## 模糊测试

模糊测试是使用无效或意外数据来测试接口。有时模糊测试会提到随机数据，但这在单元测试中难以复现。测试的随机性通常源于对基于已发布或已知接口的无效或意外数据缺乏了解。例如，如果我们有一个名为 `DoSomething(int value)` 的方法，仅凭接口我们无法知道像 314569 这样的值会导致问题。我们可以通过传入 0、-1、2147483647 或 2147483648 来进行边界或差一错误测试，因为这些值正是 `int` 类型的边界值及其相邻值。数据的随机性有助于我们发现这些非边界的无效/意外数据。但是，作为单元测试，我们无法对其进行安排和具体断言。也就是说，它不具备确定性。

我提到模糊测试，是因为它是对负面测试的一种尝试。

## 确定性测试

编写测试的一个非常重要的方面是它们必须具有确定性。确定性意味着没有随机性。涉及随机性的测试每次执行结果都不同，这使得它们无法被验证或断言。确保测试没有这种随机性至关重要。我们已经展示了一些模拟或填充非确定性输入的方法。

在使测试具有确定性时，另一个需要注意的方面是共享状态。我们已经详细说明，状态可以在测试类内部的所有测试之间共享。务必小心地将状态重置为每个测试的正确前置条件。如果做不到这一点，添加一个测试可能会导致测试执行顺序改变，并且一个未经修改的测试可能会因为新的副作用而开始失败，而你可能并不知道你的测试依赖于这些副作用。

## 负面测试

最简单的单元测试是验证一个单元能正常工作。但这并不总是实际情况，也肯定不总是被测系统文档所描述的情况。方法会抛出异常、存在缺陷等。负面测试确保方法在给定错误或意外前置条件时，能以特定方式（具有确定性）运行。

我认为回归测试是一种负面测试，因为你实际上是在测试以确保某个缺陷不会再次出现。

确保缺陷被修复的一种技术是首先编写一个会失败的测试（可能只有在充分了解缺陷细节后才能编写），当缺陷被修复时，该测试将通过。将这种类型的负面测试保留在单元测试中，以确保没有发生回归（即回到较差的软件状态）是很有用的。

我认为负面黑盒测试是单元测试中应执行的最低限度的负面测试。至少应该测试已知的已发布接口（黑盒），这包括已知的失败情况（或异常）。

参数验证对于方法来说是典型的；应该编写负面测试，例如，验证契约是否存在并被维护。清单 8-17 是一个负面测试的示例，它验证无效参数会导致异常。

```
[TestMethod, ExpectedException(typeof(ArgumentNullException))]
public void CreatingCsvParserWithNullStreamThrows()
{
    var sut = new CsvParser(null);
}
```
清单 8-17. 一个负面测试

你可能注意到，使用 `ExpectedExceptionAttribute` 时，测试的验证（或断言）部分被移到了测试主体之外，以至于如果我们想遵循“安排-执行-断言”模式，就没有断言部分了。我们可以将执行与安排分开，如清单 8-18 所示，但我认为仅仅为了分离安排和执行（尤其是在没有断言部分的情况下）而这样做价值不大。

```
[TestMethod, ExpectedException(typeof(ArgumentNullException))]
public void CreatingCsvParserWithNullStreamThrows()
{
    CsvParser sut;
    sut = new CsvParser(null);
}
```
清单 8-18. 安排与断言的分离

在某种程度上，这常常促使我使用其他测试框架。例如，`NUnit` 认识到了这种对“安排-执行-断言”模式的违背，并提供了 `Assert.Throws` 作为替代方案。清单 8-19 展示了使用 `NUnit` 的相同测试示例。

```
[Test]
public void CreatingCsvParserWithNullStreamThrows()
{
    CsvParser sut;
    NUnit.Framework.Assert.Throws(() => {
        sut = new CsvParser(null);
    });
}
```
清单 8-19. NUnit 单元测试

敏锐的读者当然会注意到，虽然这确实将对异常的检查放在了测试主体内部，但在阅读代码时，它更像是“安排-断言-执行”而非“安排-执行-断言”。

## 边界测试

另一种功能性黑盒测试是边界测试。顾名思义，边界测试是一种测试输入值极值的方法。这些极值通常是最小值、最大值以及与最小值/最大值相差 1 的值。有时已知的错误值也会包含在边界测试中。

这种类型的测试之所以重要，有几个原因。俗话说：

> 软件中有三个难题：命名和差一错误。

边界测试试图尽早发现差一错误。但边界测试的另一个重要部分是验证接口设计或契约。例如，假设我创建了一个名为 `CreateArray` 的方法，它接受一个 `int` 类型的数组元素数量。如果每个元素是 30 字节，而 `int` 的最大值是 `2147483647`，那么这个接口或契约所描述的是它将允许创建一个 60 GB 的内存块。在本书撰写时，这并非常见的硬件配置，除非硬盘上有大量可用空间，否则执行 `CreateArray(int.MaxValue)` 很可能不会成功。

测试最大值（也许再加一个值）的单元测试对于验证接口是否健全非常有用。如果我们知道超过某个特定值的值几乎肯定会失败，我们可以修改接口（请参阅参数对象部分）或引入一些额外的参数检查来避免问题。

## 验收测试

正如我们在“给定-当-则”中所说，测试的另一个重点是验收测试。更详细地说，验收测试验证系统的需求（规格说明或契约）是否得到满足。

在规格说明或契约中被认为可接受的内容可能不总是功能性的质量属性（非功能性需求也可能包含在内）。验收测试通常涉及验证那些质量属性，如性能、健壮性、可靠性等。

## 松散耦合设计

从你阅读关于模拟（或使用模拟的经验）中可能已经了解到，为了在希望自动测试的代码上使用模拟，你需要非常彻底的松散耦合。为了在测试中将一个对象替换为另一个充当替身、间谍、桩、或模拟的对象，该对象必须已经与我们想要模拟的对象松散耦合。这种松散耦合的程度通常表现为：被测系统既不与对象的构造函数耦合，也不与所集成的类型耦合。通常，被测系统仅与接口耦合，而测试系统可以将该接口的任何实现注入其中。正是这种松散耦合设计提供了高度的模拟能力，从而让我们能够以手术般的精确度测试代码。请参阅依赖注入和 SOLID 相关章节。

## 测试驱动开发

执行单元测试的一种方式是先编写代码，然后编写一系列测试来验证它。正如我们在替身、桩、模拟、间谍等细节中所看到的，隔离代码以对其执行单元测试有时可能很困难。模拟接口的能力，甚至注入可能并非模拟的依赖项的能力，都可能使编写单元测试变得复杂。

测试驱动开发（TDD）建议，对于新代码，应首先编写单元测试。编写完成后，应创建/添加代码以使测试能够编译但失败。然后应更新代码以使测试通过。TDD 的一个细节是，只需完成通过测试所需的最少工作。

这样做有几个好处。其中最重要的是，在你设计出不支持依赖注入的东西之前，你几乎肯定会编写一个注入依赖项的测试。因此，你最终从一开始就编写了大多数松散耦合的类，而不是为了支持依赖注入而修改设计。这在一定程度上是语义上的，但无论出于何种原因，避免修改代码几乎总能带来更稳定、更可靠的代码。

我们可以以 `CsvParser` 为例。假设我们知道需要一个 `CsvParser` 类来解析 CSV 数据，并且可能有一个 `Parse` 方法来解析文件，我们可以先编写一个如清单 8-20 所示的正面单元测试，来帮助设计 `CsvParser` 类。

```
[TestMethod]
public void ParsingCsvSucceeds()
{
    var sut = new CsvParser();
    var data = sut.Parse("filename.csv");
    Assert.IsTrue(
        data.SequenceEqual(
            new List<string[]> {new []{"1", "2", "3"},
                                new []{"1", "2", "3"}}));
}
```
清单 8-20. 正面 CsvParser 测试

如果我们先编写了这个测试，我们很快就会意识到需要对一个名为 `filename.csv` 的文件进行处理。在单元测试的上下文中，这会产生问题。我们如何将该文件放到测试可以访问的位置？如果另一个测试对 `filename.csv` 做了某些操作怎么办？看到这一点，我们可能会很快决定寻找另一种将数据传入解析器类的方法，例如通过流。我们可能不得不重写测试，使其更接近清单 8-21。

```
[TestMethod]
public void ParsingCsvSucceeds()
{
    var stream = new MemoryStream(Encoding.Unicode.GetBytes("1,2,3\n4,5,6"));
    var sut = new CsvParser(stream);
    var data = sut.Parse(stream);
    Assert.IsTrue(
        data.SequenceEqual(
            new List> {new []{"1", "2", "3"},
                       new []{"1", "2", "3"}}));
}
清单 8-21. 依赖抽象进行解析
```

我们现在实际上为`CsvParser`提出了一个不同的设计，这个设计更易于维护（更多的东西可以使用它，比如那些无法创建文件或尚未拥有所有数据的东西）。我们没有修改任何代码；你只是提出了一个更好的设计，因此我们没有破坏任何东西的风险。

## 集成测试

虽然单元测试试图专注于隔离测试单元（方法），但我们实际处理的是自动化测试。自动化测试框架也提供了强大的能力来执行自动化集成测试。

集成测试是一种黑盒功能测试形式，它断言组件之间的交互能够正常运行。

这种类型的测试也属于隔离测试，因为它应该测试系统的一个隔离部分。自动化端到端测试（也可被视为集成测试）本身并没有问题，只是它们通常以不同的方式执行。

例如，如果我们有一个与用户交互以收集数据并将其存储到数据库中的 GUI 应用程序，我们可能会有单元测试，使用模拟或桩仓库对象来验证使用数据库数据的代码是否按预期工作（例如，以不同方式读取数据库以验证数据库中数据的代码）。但我们也可能有自动化集成测试，来验证仓库对象在与数据库实例交互时是否按预期工作。这些测试仍然是隔离的，因为它们只测试仓库以及与数据库的交互（或者测试使用仓库的代码、仓库本身以及与数据库的交互），但不测试用户界面。

这种测试的执行方式与单元测试相同，即编写包含测试方法的测试类，这些方法执行某种风格的测试（`安排-执行-断言`、`给定-当-那么`等），但假设存在某种基础设施来执行集成测试。不同之处在于我们如何区分集成测试和单元测试（甚至区分某些类型的单元测试与其他类型的单元测试）。

通常，对于自动化测试，我们希望定期执行这些测试以确保一切正常（并且我们没有破坏任何东西或导致回归）。这可能意味着在提交/签入时执行测试，或者在每日构建时执行，甚至在保存文件时执行（持续测试）。集成测试通常很耗时，可能会显著增加提交/签入或执行每日构建所需的时间。这通常通过分类测试并配置自动化测试执行以忽略这些集成测试来解决。Visual Studio 测试框架提供了一种简单的方法来将测试分类为集成测试。这是通过`TestCategoryAttribute`实现的。虽然`TestCategoryAttribute`没有定义特定的测试类别，但你可以通过文本名称对测试进行分类。例如，如果我们想编写一个实际上是集成测试的测试，我们可以将`TestCategory("integration")`添加为测试的一个属性，如清单 8-21 所示。

```
[TestMethod, TestCategory("integration")]
public void TestIntegrationWithDatabase()
{
    //...
}
清单 8-21. 将 TestCategory("integration") 添加为测试的属性
```

然后可以配置自动化测试执行，以忽略分类为`"integration"`的测试。

你可以在测试资源管理器中按这些类别进行分组，但奇怪的是，它们在那里被称为“特征”。

集成测试也可以放在另一个专门用于集成测试的项目中，并且在这些场景中简单地不执行。

## 总结

正如你所见，测试是软件开发中一项多样且复杂的任务。它是生产软件的重要组成部分，执行某种程度的质量控制，以确保（或保证）正在开发的软件按预期工作。

我们可以使用测试框架以多种方式执行这种验证，从单元测试到集成测试。这些测试可以在不同时间自动运行，为我们提供关于系统质量的快速反馈。这使我们能够快速失败，并希望在我们对所做的事情记忆犹新时，告知我们问题所在。

至此，《Visual Studio 2015 实战》就结束了。我希望你觉得它和我写作时一样有用！