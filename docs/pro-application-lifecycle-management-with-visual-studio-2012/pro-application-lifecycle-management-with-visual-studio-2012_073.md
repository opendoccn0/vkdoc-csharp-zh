# 单元测试

单元测试是以批处理方式运行、用于测试其他代码的程序。每个测试通常向一个类发送固定消息，并验证其返回预期结果。在实际操作中，这意味着你需要编写程序来测试应用程序中所有类的公共接口。这并非需求测试或验收测试，而是确保你编写的方法能够按预期工作。

## 什么是测试驱动开发？

测试驱动开发（TDD）是极限编程（XP）的核心实践之一。即使我们不采用 XP，仍可将此实践作为帮助开发者编写更优质代码的方法。在 TDD 中，你需要在编写代码之前先编写测试。当所有测试通过时，你就知道代码运行正确；而在添加新功能时，这些测试会持续验证你是否破坏了原有功能。

与传统"设计模块→编码→测试"的流程相反，TDD 将流程反转，先进行测试。换句话说，在出现失败的测试之前，你不会编写任何一行生产代码。

通过这种方式工作，你实际上是在运用"意图编码"（Coding by Intention）流程。实践意图编码时，你采用自上而下而非自下而上的方式编写代码。你不需要思考"我需要一个包含这些方法的类"，而是直接编写你期望在类实际存在之前就应存在的代码。

在传统软件开发中，测试被认为是对已有代码正确性的验证。然而，当你采用 TDD 时，测试被用于在编写类之前定义其行为。

![image](img/sq.jpg) **注意** 采用 TDD 时，我们需要频繁运行测试，以持续获取关于所写代码的反馈。任何破坏假设（即测试）的代码变更都应被立即察觉。在 Visual Studio 2012 中，我们可以配置环境在生成后自动运行单元测试，这样一旦编译代码，就会同时运行所有测试并获取结果反馈。

## 单元测试原则

优秀的单元测试应遵循以下基本规则：

* 必须能在无需用户交互的情况下运行。使用断言自动验证测试结果。
* 必须可重复。使用初始化和清理方法来准备和清理测试环境。
* 必须快速。使用模拟对象来消除测试期间的外部依赖。

我们将在本章中深入探讨这些规则。

## 使用模拟对象

编写单元测试时面临的最大挑战之一，是确保每个测试只测试一个功能点。常见的情况是，你正在测试的方法会调用其他对象来完成工作。如果为此方法编写测试，最终测试的不仅是该方法中的代码，还包括其他类中的代码，这就产生了问题。因此，我们使用模拟对象来确保只测试我们意图测试的代码。模拟对象模拟真实类，并帮助验证关于该类使用方式的预期。

要实现这一点，我们需要依赖以下两种模式之一（详见后续说明）：

* 关注点分离
* 控制反转

这两种模式都依赖于类之间的松耦合关系。为了实现松耦合，在使用模拟对象时，我们需要采用基于接口的编程方式。

使用模拟对象的关键优势在于，我们能从被模拟对象获得确定性的行为，从而专注于实现当前测试的代码，而非被模拟的层级。

### 关注点分离（对象工厂）

对象工厂的核心在于将行为定义与实现分离。这意味着定义通用接口，这些接口代表了与所有实现者之间的契约。

一旦实现了行为与实现的分离，我们就可以创建工厂实现，为同一接口提供多种实现。该模式的典型示例包括：

* *COM*：我们有一个名为`CoCreateInstance`的抽象类工厂，它由注册表中的元数据驱动。这意味着我们只需知道程序标识符（即 ProgID），其余信息都是动态的，因为我们只是请求一个已知接口（`IUnknown`）。
* *ADO*：当数据库实现发生变化时，编程模型保持不变。这是因为我们首先对数据库可能执行的操作进行了抽象定义，然后创建数据源来指定要连接的数据库（再次涉及元数据），最后在连接时只需提供元数据的标识符即可。

### 控制反转（依赖注入）

依赖注入旨在创建基于插件的实现，这进而催生了装配器（即基于可插拔部件组装对象实例的组件）的创建。

实现依赖注入的方式有很多种，其中两种常见方法是：

* *构造函数注入*：采用此方法，你需要公开一个构造函数，该函数接收提供可插拔实现的接口。这样，在实例化此类对象时，就可以提供不同的实现。
* *Setter 注入*：原理与构造函数注入相同。两者的区别在于，我们可以先创建对象，然后在创建后注入所需的实现。这是一种更强大的方法，因为它意味着我们可以在代码执行过程中动态改变对象的行为。

本章稍后我们将探讨如何将依赖注入应用于单元测试。

## Visual Studio 单元测试

在理论准备就绪后，我们来看看如何在应用程序中实现单元测试。`MSTest`是 Visual Studio 内置的测试框架，可用于单元测试。`MSTest`也能驱动其他类型的测试，我们将在第 22 章中探讨。在 Visual Studio 2012 中，单元测试框架已演进为支持其他单元测试，现在被称为 Visual Studio 测试（`vstest`）。

### 单元测试的组成要素

单元测试本质上就是添加了特定测试上下文的代码。要将代码声明为单元测试代码，我们需要引用`Microsoft.VisualStudio.QualityTools.UnitTestFramework.dll`，该程序集将单元测试框架导入项目。接下来，我们可以使用以下特性来注解代码：

* `TestClass`：指示给定的类包含测试方法。
* `TestMethod`：将方法标记为测试方法。

因此，一个核心的 Visual Studio 单元测试声明如下：

```
[TestClass]
public class ExpenseReportTest
{
   [TestMethod]
   public void CreateNewExpenseReportGiven2LunchesExpectPendingApproval()
   {
   }
}
```

### 测试调用顺序

我们通常需要在测试运行前设置初始状态，或在测试完成后清理状态。表 16-1 中列出的测试特性可以应用于方法，以控制测试的调用顺序。

表 16-1. 用于控制测试序列的测试特性



| 测试特性 | 含义 |
| --- | --- |
| `AssemblyInitialize` | 应在给定测试程序集中的第一个测试之前运行的方法。程序集初始化方法的方法签名必须为 `[AssemblyInitialize] public static void Init(TestContext context)` |
| `AssemblyCleanup` | 应在给定测试程序集中的最后一个测试之后运行的方法。该方法必须声明为不带参数的 `static void`：`[AssemblyCleanup] public static void Cleanup()` |
| `ClassInitialize` | 应在测试类中的第一个测试之前运行的方法。 |
| `ClassCleanup` | 应在测试类中的最后一个测试之后运行的方法。 |
| `TestInitialize` | 应在每个测试方法之前运行的方法。 |
| `TestCleanup` | 应在每个测试方法之后运行的方法。 |

## 断言

单元测试不仅仅涉及运行被测方法——我们还需要验证被测功能的行为是否符合预期。因此，测试框架包含了许多测试特性（参见表 16-2），我们可以用它们来检查各种类型的预期结果。

表 16-2.  单元测试断言辅助类

| 断言 | 用法 |
| --- | --- |
| `Assert` | 核心断言辅助类，包含多种用于验证真/假条件的方法。以下代码是使用 `Assert` 类的基本示例：`[TestMethod] public void CreateNewExpenseReportGivenProjectExpenseExpectPendingApproval() { // . . . Assert.AreEqual(expected, actual); }` 我们可以使用 `Assert.Inconclusive` 来指示某个测试方法尚未实现：`[TestMethod] public void ChangeExpenseReportGivenRejectedExpectFail() { // . . . Assert.Inconclusive("Test not implemented yet!"); }` |
| `CollectionAssert` | `CollectionAssert` 可用于比较集合以及验证集合的特性。 |
| `StringAssert` | `StringAssert` 用于在我们的测试中比较字符串。 |
| `ExpectedException` | `ExpectedException` 特性可用于指示某个测试预期会抛出异常，否则测试应失败。如果正在更新的费用报告已被其他人更改，并且代码抛出了应用程序特定的 `ExpenseReportValidationException`，则以下示例应失败：`[TestMethod, ExpectedException(typeof(ExpenseReportValidationException))] public void ChangeExpenseReportGivenConcurrentUpdateExpectValidationException() { // . . . Assert.Fail("Test should raise an exception!"); }` |

## 创建单元测试

为了将上述内容置于上下文中，让我们看看在 Visual Studio 2012 中创建良好单元测试的过程。

1.  *以您选择的语言创建单元测试项目。* 一个好的惯例是为您编写单元测试的每个项目创建一个单元测试项目。使用与被测试项目相同的命名空间加上 `.UnitTest` 后缀来命名单元测试。
2.  *向项目添加一个新的单元测试类。* 根据被测试的类来命名单元测试。避免在类名中包含“Test”，因为按照步骤 1 的操作，它已经被 `UnitTest` 限定了范围。
3.  *向测试类添加一个 `TestMethod`。* 使用“功能-给定-预期”格式命名测试方法，以便在测试列表中具有良好的可读性。从测试名称中了解测试失败的原因，远比阅读（或更糟的是，调试）测试代码要好得多。例如：

```
ApproveExpenseReportGivenInvalidProjectExpenseExpectRejected
```

这个方法无需阅读代码就告诉我们，这是一个针对“批准费用报告”故事的测试，它测试了当批准一个带有无效项目代码的费用报告时会发生什么，并预期该费用报告会被拒绝。

4.  *添加断言以验证测试结果。* 尝试在单元测试中只测试一件事，再次强调，目的是明确测试的意图。如果可以创建测试来测试多个数据集，我们可以使用数据绑定将测试与数据源连接起来。这仍然符合规则，因为测试只测试一件事，只是条件不同。

图 16-1 展示了一个完整的 Visual Studio 单元测试。

![9781430243441_Fig16-01.jpg](img/9781430243441_Fig16-01.jpg)

图 16-1.  一个完整的单元测试

## 测试运行的上下文

我们可能需要控制测试运行方式的各个方面。为了支持这一点，框架中有一个上下文类 `TestContext`，它允许我们配置测试环境以影响测试的行为方式。

`TestContext` 包含静态信息，可以在测试运行时从中读取，包括以下特性：

*   *Owner*。指定负责测试的人员。
*   *DeploymentItem*。指定测试的依赖项，该依赖项在测试运行前部署。有关更多详细信息，请参见本章后面的“管理测试依赖项”一节。
*   *Description*。记录测试的目的。
*   *Ignore*。标记不应运行的测试。
*   *Priority*。定义测试的优先级，可以对其进行筛选以运行具有特定相关性的测试。
*   *WorkItem*。指定与测试关联的工作项。

我们还可以在测试中使用 `TestContext` 来访问测试执行环境。

*   *AddResultFile*。将文件添加到测试结果中。
*   *StartTimer, EndTimer*。不能与单元测试一起使用，这些方法仅用于在负载测试运行中创建事务。使用 `System.Diagnostics.StopWatch` 和 `TestContext.WriteLine` 可以达到相同的结果。
*   *CurrentTestOutcome*。允许我们访问测试的结果。
*   *DataConnection*。获取测试的当前数据连接。
*   *DataRow*。允许我们访问数据驱动测试的当前数据行。请参见本章后面的“数据驱动自动化测试”一节。
*   *DeploymentDirectory*。存储为测试运行部署的文件，通常是 `TestRunDirectory` 的子目录。
*   *FullyQualifiedTestClassName*。获取运行当前测试的类的完整名称。
*   *Properties*。允许我们访问测试属性。
*   *ResultsDirectory*。获取包含测试结果和测试运行结果目录的顶级目录，通常是 `TestRunDirectory` 的子目录。
*   *TestName*。获取测试的名称。
*   *TestResultsDirectory*。获取测试结果文件的目录。
*   *TestRunDirectory*。获取包含部署文件和结果文件的测试运行的顶级目录。
*   *TestRunResultsDirectory*。获取测试运行结果文件的顶级目录，通常是 `ResultsDirectory` 的子目录。
*   *WriteLine*。将消息写入测试结果。

要在单元测试中访问 `TestContext`，我们需要声明一个名为 `TestContext` 的属性，该属性包装一个 `TestContext` 实例：

```
private TestContext testContextInstance;

public TestContext TestContext
{
    get { return testContextInstance; }
    set { testContextInstance = value; }
}
```

测试框架会自动为我们设置该属性。然后，我们可以在测试代码中使用该属性与 `TestContext` 进行交互。此示例写入测试输出：

```
TestContext.WriteLine("Expense Report updated to: {0}.", updatedExpenseReport.ToString());
```

结果将写入测试运行的输出，如图 16-2 所示。

![9781430243441_Fig16-02.jpg](img/9781430243441_Fig16-02.jpg)

图 16-2.  使用 `TestContext` 写入测试结果输出

## 测试资源管理器



在 Visual Studio 2012 中，单元测试通过新的“测试资源管理器”窗口进行管理。只要测试框架为 Visual Studio 框架提供了测试适配器，测试资源管理器就可以运行来自任何测试框架的测试。

## 运行测试

当我们生成解决方案及其测试项目时，单元测试会显示在测试资源管理器中（参见图 16-3）。如果测试资源管理器不可见，我们可以通过`Test→Windows→Test Explorer`菜单打开它。

测试按四个类别分组：失败的测试、跳过的测试、通过的测试和未运行的测试。我们可以通过测试资源管理器中的菜单运行测试，也可以选择列表中的一个或多个测试来运行。我们还可以以相同的方式从测试启动调试会话。

测试资源管理器显示上次运行的状态，并且仅显示已运行的测试的状态。窗口顶部的颜色条会显示上次测试运行的颜色，并以一种很好的方式直接反馈测试状态。

![9781430243441_Fig16-03.jpg](img/9781430243441_Fig16-03.jpg)

图 16-3. 测试资源管理器

本着真正的测试驱动精神，我们还可以选择在 Visual Studio 中生成后运行所有测试。我们可以通过单击测试资源管理器中的“生成后运行测试”按钮，或通过`Test→Test Settings→Run Tests After Build`菜单（参见图 16-4）来配置此行为。

![9781430243441_Fig16-04.jpg](img/9781430243441_Fig16-04.jpg)

图 16-4. 配置生成后运行测试

测试状态以颜色显示在单元测试旁边，同时显示每个测试的调用时间。我们还可以选择一个测试并查看测试运行的详细信息（包括失败测试的错误），如图 16-5 所示。

![9781430243441_Fig16-05.jpg](img/9781430243441_Fig16-05.jpg)

图 16-5. 单元测试结果详细信息

如果测试运行的输出可用，则会显示一个“输出”链接，该链接会将我们带到测试运行的输出视图（参见图 16-6）。

![9781430243441_Fig16-06.jpg](img/9781430243441_Fig16-06.jpg)

图 16-6. 单元测试结果输出

## 使用代码覆盖率

*代码覆盖率*是一个概念，其中组件被植入日志记录点。当组件被执行时（通常通过自动化测试），执行路径会被记录下来。然后，这些日志用于创建关于组件使用情况的统计信息。

100% 的代码覆盖率并不意味着质量是完美的，但一个低数字告诉我们测试不足。代码覆盖率在 85% 左右是一个值得追求的良好目标。

![image](img/sq.jpg) **注意** 代码覆盖率需要 Visual Studio 2012 Premium 或 Ultimate。

### 向项目添加代码覆盖率

在 Visual Studio 2012 中，单元测试可以为所有程序集创建代码覆盖率数据，而无需任何显式配置。默认情况下，在单元测试运行期间加载的所有解决方案二进制文件都会被分析。

我们可以自定义代码覆盖率在项目中的工作方式，通常是通过排除某些程序集并包含其他程序集。在 Visual Studio 2012 中执行此操作的方式与 Visual Studio 2010 不同。Visual Studio 2012 支持不同的单元测试框架，而`.testsettings`文件只能处理 MSTest 测试。

### 使用 Runsettings 配置代码覆盖率

Visual Studio 2012 通过向解决方案添加一个`.runsettings` XML 文件，并使用`Test→Test Settings→Select Test Settings File`将其设置为默认设置，来自定义代码覆盖率的收集方式。

目前，`.runsettings`文件没有设计器，因此需要在 Visual Studio 中作为 XML 进行编辑。以下是一个可用于配置代码覆盖率的`.runsettings`文件片段。有关如何创建`.runsettings`文件的完整描述，请参见 [`blogs.msdn.com/b/sudhakan/archive/2012/05/11/customizing-code-coverage-in-visual-studio-11.aspx:`](http://blogs.msdn.com/b/sudhakan/archive/2012/05/11/customizing-code-coverage-in-visual-studio-11.aspx:)

```
<?xml version = "1.0" encoding = "utf-8"?>
<RunSettings>
. . .
    <Configuration>
    <CodeCoverage>
    <ModulePaths>
    <Include>
    <ModulePath > .*\\UnitTestProject1\.dll</ModulePath>
    </Include>
    <Exclude>
    <ModulePath > .*CPPUnitTestFramework.*</ModulePath>
    </Exclude>
    </ModulePaths>
    <UseVerifiableInstrumentation > True</UseVerifiableInstrumentation>
    <AllowLowIntegrityProcesses > True</AllowLowIntegrityProcesses>
    <CollectFromChildProcesses > True</CollectFromChildProcesses>
    <CollectAspDotNet > False</CollectAspDotNet>
. . .
</RunSettings>
```

### 使用 Testsettings 配置代码覆盖率

如果我们在 Visual Studio 2010 和 2012 之间共享项目，并使用 MSTest 作为测试框架，我们仍然可以在`testsettings`文件中使用代码覆盖率配置。图 16-7 显示了如何从测试设置文件的“数据和诊断”部分配置代码覆盖率。

![9781430243441_Fig16-07.jpg](img/9781430243441_Fig16-07.jpg)

图 16-7. 在`testsettings`配置中启用代码覆盖率

然后，我们可以从“代码覆盖率”对话框中选择“配置”，并选择要分析代码覆盖率的程序集（参见图 16-8）。

![9781430243441_Fig16-08.jpg](img/9781430243441_Fig16-08.jpg)

图 16-8. 为选定的程序集配置代码覆盖率

## 分析代码覆盖率结果

无论我们如何收集代码覆盖率数据，我们都可以使用 Visual Studio 中的“代码覆盖率结果”窗口分析结果（参见图 16-9）。结果视图显示了我们分析的程序集，我们可以深入到命名空间、类和方法。

![9781430243441_Fig16-09.jpg](img/9781430243441_Fig16-09.jpg)

图 16-9. Visual Studio 2012 中的代码覆盖率结果

覆盖率数据默认以“已测量块的百分比”显示。如果您更喜欢“已覆盖行的百分比”，可以通过向结果视图添加额外的列来显示（参见图 16-10）。

![9781430243441_Fig16-10.jpg](img/9781430243441_Fig16-10.jpg)

图 16-10. 代码覆盖率配置

最后，如果我们想了解为什么某段代码具有特定的覆盖率数字，最好的方法是内联显示覆盖率数据。 “显示代码覆盖率着色”按钮启用着色，因此当我们单击一个代码项时，覆盖率信息会以不同深浅的蓝色和红色显示（参见图 16-11）。这在很多方面都是很好的反馈；它向我们展示了我们遗漏了哪些路径进行测试，这可能是缺少测试以及未使用代码的结果。

![9781430243441_Fig16-11.jpg](img/9781430243441_Fig16-11.jpg)

图 16-11. 源代码中显示的代码覆盖率结果

## 为生成定义配置代码覆盖率

如果您对自动化测试与编写的代码量的比率感兴趣，那么代码覆盖率是一个需要随时间跟踪的重要指标。定期测量代码覆盖率的一个好方法是将自动化测试和代码覆盖率包含在我们的自动化生成过程中。



我们将在第 26 章中进一步探讨构建以及如何配置自动构建，如果您迫不及待，可以立即跳转到该章节。

## 数据驱动的自动化测试

Visual Studio 单元测试包含数据驱动测试的概念。请不要将其与数据库测试混淆；相反，数据驱动测试用于将外部资源中的参数化值映射到单元测试（也称为数据池）。数据驱动测试有多种用途；最常见的用途是为需要大量测试组合的函数使用数据池。

`MSTest` 支持多种数据源，例如 CSV 文件、XML 文件、Excel 文件和数据库表，我们将在本章后面部分介绍这些内容。

某些测试可以使用不同的数据集多次运行。我们无需实现大量不同的测试组合，而是可以将测试绑定到数据源，然后从单元测试中访问当前数据行。

我们通过向测试方法添加 `DataSource` 属性来将单元测试与数据源连接起来。`DataSource` 属性允许我们指定以下参数：

- **`ProviderName`**。要使用的数据源的提供程序。有关提供程序名称的示例，请参见表 16-3。

表 16-3. 数据驱动测试的数据源

| 数据源 | 数据源属性 |
| --- | --- |
| CSV | `DataSource("Microsoft.VisualStudio.TestTools.DataSource.CSV", "\|DataDirectory\|\\data.csv", "data#csv", DataAccessMethod.Sequential)` |
| Excel | `DataSource("System.Data.Odbc", "Dsn = Excel Files;Driver = {Microsoft Excel Driver (*.xls)};dbq = \|DataDirectory\|\\Data.xls;defaultdir = .;driverid = 790;maxbuffersize =2048;pagetimeout = 5;readonly = true", "Sheet1$", DataAccessMethod.Sequential)` |
| 测试用例 | `DataSource("Microsoft.VisualStudio.TestTools.DataSource.TestCase", "http://tfs:8080/tfs/DefaultCollection;Agile", "30", DataAccessMethod.Sequential)` 注意：此数据源会与 TFS 产生强依赖关系，可能不适用于纯单元测试。但对于其他自动化测试来说，它是一个不错的选择，因为它允许我们通过测试用例参数编辑测试数据。 |
| XML | `DataSource("Microsoft.VisualStudio.TestTools.DataSource.XML", "\|DataDirectory\|\\data.xml", "Iterations", DataAccessMethod.Sequential)` |
| SQL Express | `DataSource("System.Data.SqlClient", "Data Source = .\\sqlexpress;Initial Catalog = tempdb;Integrated Security = True", "Data", DataAccessMethod.Sequential)` |

- **`ConnectionString`**。数据源（数据库、数据文件等）的连接字符串。
- **`TableName`**。数据源中数据表的名称。
- **`DataAccessMethod`**。指定如何从数据池中提取测试数据。可以是 `Sequential` 或 `Random`。

要访问数据行，我们使用 `TestContext` 类。对于 `DataSource` 中的每组数据，测试框架会调用我们一次，因此从存储中访问数据时，我们只需考虑当前行。图 16-12 中的代码示例展示了一个完整的数据驱动单元测试示例。对数据源的依赖应使用 `DeploymentItem` 属性来处理，这样只要在运行测试时部署了依赖项，单元测试就可以在任何地方运行。请参阅下一节中的“管理测试依赖项”。

![9781430243441_Fig16-12.jpg](img/9781430243441_Fig16-12.jpg)

图 16-12.  数据驱动单元测试示例

## 使用外部文件

理论上，单元测试不应有外部依赖。然而，在某些情况下，使用外部文件作为测试输入可能非常有效；一种场景是捕获系统中处理的实际消息，并在测试中重放这些消息。在这种情况下，文件可以替代在测试实现中设置测试场景的需求。

如果在测试中使用外部文件，最好将它们作为嵌入资源部署到测试程序集中，以简化部署，从而使测试可以在任何地方自动运行。

如果使用外部文件来设置测试上下文，务必考虑版本控制。当测试数据被捕获到文件中时，它们代表了系统中数据交换方式的快照。如果数据的结构发生变化，测试数据将失效。有时变化非常细微，例如两个字符串元素交换顺序。如果使用了大量文件，可能难以追踪这些错误的根源，并且维护这些更改也可能非常耗时。

## 管理测试依赖项

如果测试依赖于非构建过程产生的文件，我们可以指示框架在运行测试时复制这些依赖项。默认情况下，测试程序集及其依赖程序集会被创建到测试的部署文件夹中。

如果我们在 Visual Studio 中运行测试，会在解决方案文件夹下直接创建一个名为 `TestResults` 的文件夹。`TestResult` 文件夹包含每次测试运行的子文件夹。在测试运行文件夹中，会创建两个额外的文件夹：

- **`Out`**：Out 文件夹是实际的部署文件夹，测试运行前，测试所需的所有文件都会被复制到此文件夹。
- **`In`**：某些测试结果文件（例如作为测试运行一部分生成的代码覆盖率文件）会被复制到 In 文件夹。

将文件部署到测试的一种方法是使用 `.testsettings` 文件。向解决方案添加一个 `.testsettings` 文件并打开设计器。切换到“部署”选项卡，并根据测试需要添加文件和文件夹（参见图 16-13）。

![9781430243441_Fig16-13.jpg](img/9781430243441_Fig16-13.jpg)

图 16-13.  使用 `.testsettings` 文件添加部署项

我们还可以在测试方法级别使用 `DeploymentItem` 属性来定义在测试运行前应复制哪些文件：

```
[TestMethod, DeploymentItem("ExpenseReportsPendingApproval.csv")]
public void ApproveExpenseReportDataDriven()
{

// ...
}
```

## 使用其他测试框架

Visual Studio 单元测试框架的一个新颖且有趣的特性是，现在可以在 Visual Studio 的原生工具中混合使用不同的单元测试框架。我们甚至可以在同一个单元测试项目中使用多个测试框架！

单元测试框架需要实现一个 Visual Studio 单元测试适配器，才能对测试工具可见。如果您有兴趣编写自己的适配器，可以在此处找到示例实现：[`blogs.msdn.com/b/bhuvaneshwari/archive/2012/03/13/authoring-a-new-visual-studio-test-adapter.aspx`](http://blogs.msdn.com/b/bhuvaneshwari/archive/2012/03/13/authoring-a-new-visual-studio-test-adapter.aspx)。

在 Visual Studio 内部，通过使用扩展管理器（工具→扩展和更新）来添加更多第三方框架是最简单的方法。选择“联机”类别和“Visual Studio 库”，然后搜索“Testing”（参见图 16-14），您将找到许多实现，例如 nUnit 和 xUnit 适配器。

![9781430243441_Fig16-14.jpg](img/9781430243441_Fig16-14.jpg)

图 16-14.  使用扩展管理器将第三方单元测试框架添加到 Visual Studio

## 实现模拟对象



我们可以像编写其他代码一样实现一个模拟实现，并将其作为单元测试代码库的一部分；然而，模拟代码大多数时候只是模仿它所替换的接口，并包含非常简单的代码。例如，一个获取操作的模拟实现只需要实现方法签名，就能作为真实对象的替代品。如果我们希望控制模拟实现的返回值，可以添加一个后备列表字段，该字段可以从单元测试中控制，并准备适合测试目的的数据。以下代码足以实现一个简单的 `ListCustomers` 方法的模拟实现：

```
public List < Customer > Customers = new List < Customer > ();
public List < Customer > ListCustomers()
{
   return this.Customers;
}
```

我们有几种常见的选择来为单元测试创建假对象：

- **手工制作的模拟对象**：这是前面描述的最简单的方法。需要注意的是，我们必须实现要模拟的完整接口，而不仅仅是我们要测试的操作。这当然很耗时，并且会导致更多需要维护的代码。
- **模拟框架**：有许多优秀的框架可以通过动态替换我们想要替换的类型来帮助我们创建假对象。两个流行的开源框架是 `moq` ([`code.google.com/p/moq`](http://code.google.com/p/moq)) 和 `Rhino Mocks` ([`hibernatingrhinos.com/open-source/rhino-mocks`](http://hibernatingrhinos.com/open-source/rhino-mocks))，它们都提供动态模拟和流畅的 API。
- **Visual Studio Fakes**：Visual Studio 2012 支持创建存根来模拟接口或抽象类。

### 总结

在本章中，我们探讨了将单元测试作为一种开发实践。无论你是否选择遵循测试驱动的方法，单元测试都应该是任何测试自动化工作的基础。

我们仍然可以从基于单元测试框架编写测试中获益良多，这些测试并非严格的单元测试，而是在 UI 之下或针对系统中的 API 测试代码。

关于敏捷测试的讨论，以及如何使用单元测试框架实现不同类型的自动化测试，请参见第 20 章。

