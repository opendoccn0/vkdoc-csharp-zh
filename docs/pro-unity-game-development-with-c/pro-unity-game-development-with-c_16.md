# 第 3 章：事件处理

**89**

**注意** 我们将开发的 `NotificationsManager` 将大致基于著名的第三方类 `NotificationsCenter`，该资源可从 Unity 社区网站免费获取，网址为 [`wiki.unity3d.com/index.php?title=CSharpNotificationCenter`](http://wiki.unity3d.com/index.php?title=CSharpNotificationCenter)。

然而，尽管 `NotificationsManager` 将基于 `NotificationsCenter`，但它会采用略有不同的方法，并实现额外的功能。同样值得一提的是，你*无需*熟悉 `NotificationsCenter` 即可在此实现 `NotificationsManager`。我们将从头开始探索 `NotificationsManager` 的创建过程。

这种事件处理系统有两个显著且独特的优势：

- **它是集中式的。** 任何时候内存中应仅存在一个 `NotificationsManager` 实例，该实例全权负责对象间的事件处理。其专属职责是将所有事件通知广播给所有合适的对象。因此，通过集中化——以这种方式将事件处理工作负载分配给单个类——我们实现了两个重要好处。首先，我们简化了调试过程，因为如果事件处理出现问题，我们立即知道应从代码的何处开始排查错误：具体就在 `NotificationsManager` 类内部。其次，我们简化了所有其他类和对象，因为既然有了 `NotificationsManager` 为我们处理事件，它们就无需再关心事件处理了。

- **它是抽象且可复用的。** `NotificationsManager` 以通用且抽象的方式将事件和事件处理的概念提炼到单个类中，不对其他类提出任何具体要求或约束。简而言之，它不规定其他类应如何实现——它们的实现与 `NotificationsManager` 是分离且独立的。这意味着 `NotificationsManager` *不仅* 能专门用于 CMOD 中的事件处理，还能更广泛地应用于几乎任何类型的游戏。理论上，我们可以将 `NotificationsManager.cs` 导入任何其他 Unity 项目，并直接使用它来管理事件，而无需修改任何代码。这本身就为我们节省了大量工作和时间！

## 开始使用 `NotificationsManager`

现在，让我们在 Unity 中将 `NotificationsManager` 计划付诸实践。要创建此类，我们首先需要创建一个新的 C# 源文件。我将在此说明如何操作，以防你需要复习，但对于本书后续章节中创建的其他类，我将假定你已经知道如何操作。要创建新的 C# 源文件，请右键单击项目面板中的 `Scripts` 文件夹，然后从上下文菜单中选择 **Create** ➤ **C# Script**（如图 3-3 所示）。或者，你也可以从应用程序菜单中选择 **Assets** ➤ **Create** ➤ **C# Script**。请务必将文件命名为 `NotificationsManager.cs`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-95_1.jpg)

**90**

