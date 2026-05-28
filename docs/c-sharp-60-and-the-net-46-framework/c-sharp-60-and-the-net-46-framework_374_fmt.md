# 应用程序 GUI 与并行任务处理

应用程序的 GUI 由一个多行`TextBox`和一个`Button`（命名为`btnProcessImages`）组成。文本区域的目的是允许你在后台执行工作时输入数据，从而说明并行任务的非阻塞特性。该`Button`的`Click`事件最终将使用 TPL（任务并行库），但目前，请编写以下阻塞代码。

![Image](img/image01664.jpeg) **注意** 你应该更新传入以下`Directory.GetFiles()`方法调用的字符串，使其指向你计算机上包含一些图像文件的路径（例如个人家庭照片文件夹）。为了方便起见，我在`Solution`目录中包含了一些示例图像（随 Windows 操作系统提供）。

```csharp
public partial class MainForm : Form
{
  public MainForm()
  {
    InitializeComponent();
  }

  private void btnProcessImages_Click(object sender, EventArgs e)
  {
    ProcessFiles();
  }

  private void ProcessFiles()
  {
    // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
    string[] files = Directory.GetFiles
      (@"C:\TestPictures", "*.jpg",
      SearchOption.AllDirectories);
    string newDir = @"C:\ModifiedPictures";
    Directory.CreateDirectory(newDir);

    // 以阻塞方式处理图像数据。
    foreach (string currentFile in files)
    {
      string filename = Path.GetFileName(currentFile);

      using (Bitmap bitmap = new Bitmap(currentFile))
      {
        bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
        bitmap.Save(Path.Combine(newDir, filename));

        // 打印处理当前图像的线程 ID。
        this.Text = string.Format("Processing {0} on thread {1}", filename,
          Thread.CurrentThread.ManagedThreadId);
      }
    }
  }
}
```

请注意，`ProcessFiles()`方法将旋转指定目录下的每个`*.jpg`文件，该目录当前包含 37 个文件（再次提醒，请确保根据需要更新传入`Directory.GetFiles()`的路径）。目前，所有工作都在可执行文件的主线程上执行。因此，如果单击该按钮，程序将看起来像挂起一样。此外，窗口的标题也会报告同一个主线程正在处理文件，因为我们只有一个执行线程。

为了在尽可能多的 CPU 上处理文件，你可以重写当前的`foreach`循环以使用`Parallel.ForEach()`。回想一下，这个方法已被重载多次；然而，在最简单的形式中，你必须指定包含要处理项的`IEnumerable<T>`兼容对象（即`files`字符串数组）和一个指向执行工作的方法的`Action<T>`委托。

以下是相关的更新，使用 C# lambda 运算符代替字面`Action<T>`委托对象。请注意，你目前正在*注释掉*显示执行当前图像文件的线程 ID 的代码行。请参阅下一节以了解原因。

```csharp
// 以并行方式处理图像数据！
Parallel.ForEach(files, currentFile =>
  {
    string filename = Path.GetFileName(currentFile);

    using (Bitmap bitmap = new Bitmap(currentFile))
    {
      bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
      bitmap.Save(Path.Combine(newDir, filename));

      // 这行代码现在有问题！请参阅下一节。
      // this.Text = string.Format("Processing {0} on thread {1}", filename,
      // Thread.CurrentThread.ManagedThreadId);
    }
  }
);
```

## 在辅助线程上访问 UI 元素

你会注意到我已经注释掉了之前更新主窗口标题以显示当前执行线程 ID 的代码行。如前所述，GUI 控件与其创建线程具有“线程关联性”。如果辅助线程尝试访问它们未直接创建的控件，在调试软件时你必然会遇到运行时错误。另一方面，如果你*运行*应用程序（通过 Ctrl+F5），你可能根本不会发现原始代码有任何问题。

![Image](img/image01664.jpeg) **注意** 让我重申一下前面的观点：当你调试（F5）多线程应用程序时，Visual Studio 通常能够捕获辅助线程“触碰”主线程上创建的控件时出现的错误。然而，通常当你运行（Ctrl+F5）应用程序时，应用程序可能看起来运行正常（或者可能立即出错）。在你采取预防措施（接下来将讨论）之前，你的应用程序有可能在这种情况下引发运行时错误。

你可以使用的一种允许这些辅助线程以线程安全方式访问控件的方法是另一种以委托为中心的技术，特别是*匿名委托*。Windows Forms API 的`Control`父类定义了一个名为`Invoke()`的方法，该方法接受一个`System.Delegate`作为输入。当你在涉及辅助线程的编码上下文中时，可以调用此方法，以提供一种线程安全的方式来更新给定控件的 UI。现在，虽然你可以直接编写所有必需的委托代码，但大多数开发人员使用匿名委托作为简单的替代方案。以下是先前注释掉的代码语句的相关更新内容：

```csharp
using (Bitmap bitmap = new Bitmap(currentFile))
{
  bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
  bitmap.Save(Path.Combine(newDir, filename));

  // 哎呀！这行代码不再起作用了！
  //this.Text = string.Format("Processing {0} on thread {1}", filename,
  //  Thread.CurrentThread.ManagedThreadId);

  // 在 Form 对象上调用 Invoke，以允许辅助线程以线程安全方式访问控件。
  this.Invoke((Action)delegate
    {
      this.Text = string.Format("Processing {0} on thread {1}", filename,
                  Thread.CurrentThread.ManagedThreadId);
    }
  );
}
```

![Image](img/image01664.jpeg) **注意** `this.Invoke()`方法是 Windows Forms API 特有的。当你构建 WPF 应用程序时，出于相同目的，你会编写`this.Dispatcher.Invoke()`。

现在，如果你运行程序，TPL 将确实将工作负载分发到线程池中的多个线程，使用尽可能多的 CPU。但是，你将看不到窗口标题显示每个唯一线程的名称，并且在所有图像处理完成之前，如果你在文本框中输入，也看不到任何内容！原因是主 UI 线程仍然被阻塞，等待所有其他线程完成它们的工作。

## Task 类

`Task`类允许你轻松地在辅助线程上调用方法，并且可以作为使用异步委托的简单替代方案。更新你的`Button`控件的`Click`处理程序如下：

```csharp
private void btnProcessImages_Click(object sender, EventArgs e)
{
  // 启动一个新的“任务”来处理文件。
  Task.Factory.StartNew(() =>
  {
    ProcessFiles();
  });
}
```

# Task的Factory属性

`Task`的`Factory`属性返回一个`TaskFactory`对象。当你调用其`StartNew()`方法时，你传入一个`Action<T>`委托（这里，用一个合适的 lambda 表达式隐藏起来），该委托指向要以异步方式调用的方法。通过这个小小的更新，你现在会发现窗口标题将显示线程池中的哪个线程正在处理给定的文件，更好的是，文本区域能够接收输入，因为 UI 线程不再被阻塞。

## 处理取消请求