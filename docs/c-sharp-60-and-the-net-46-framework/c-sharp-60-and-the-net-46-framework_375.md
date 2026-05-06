# 改进当前示例的一个方法是提供一个让用户停止处理图像数据的方式，通过第二个（恰当地命名为）`Cancel`按钮。幸运的是，`Parallel.For()`和`Parallel.ForEach()`方法都支持通过使用**取消令牌**（cancellation tokens）来取消操作。当你在`Parallel`上调用方法时，你可以传入一个`ParallelOptions`对象，该对象又包含一个`CancellationTokenSource`对象。

首先，在你的`Form`派生类中定义以下新的私有成员变量，类型为`CancellationTokenSource`，命名为`cancelToken`：

```csharp
public partial class MainForm : Form
{
  // 新的 Form 级别变量。
  private CancellationTokenSource cancelToken =
    new CancellationTokenSource();
...
}
```

现在，假设你在设计器中添加了一个新的`Button`（命名为`btnCancel`），处理其`Click`事件并实现处理程序如下：

```csharp
private void btnCancel_Click(object sender, EventArgs e)
{
  // 这将用于通知所有工作线程停止！
  cancelToken.Cancel();
}
```

现在，真正的修改需要在`ProcessFiles()`方法中进行。考虑最终实现：

```csharp
private void ProcessFiles()
{
  // 使用 ParallelOptions 实例来存储 CancellationToken。
  ParallelOptions parOpts = new ParallelOptions();
  parOpts.CancellationToken = cancelToken.Token;
  parOpts.MaxDegreeOfParallelism = System.Environment.ProcessorCount;

  // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
  string[] files = Directory.GetFiles
    (@"C:\Users\Public\Pictures\Sample Pictures", "*.jpg",
        SearchOption.AllDirectories);
  string newDir = @"C:\ModifiedPictures";
  Directory.CreateDirectory(newDir);

  try
  {
    // 以并行方式处理图像数据！
    Parallel.ForEach(files, parOpts, currentFile =>
    {
      parOpts.CancellationToken.ThrowIfCancellationRequested();

      string filename = Path.GetFileName(currentFile);
      using (Bitmap bitmap = new Bitmap(currentFile))
      {
        bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
        bitmap.Save(Path.Combine(newDir, filename));
        this.Invoke((Action)delegate
          {
            this.Text = string.Format("Processing {0} on thread {1}", filename,
              Thread.CurrentThread.ManagedThreadId);
          }
        );
      }
    }
    );
    this.Invoke((Action)delegate
    {
      this.Text = "Done!";
    });
  }
  catch (OperationCanceledException ex)
  {
    this.Invoke((Action)delegate
    {
      this.Text = ex.Message;
    });
  }
}
```

注意，你通过配置一个`ParallelOptions`对象开始该方法，将`CancellationToken`属性设置为使用`CancellationTokenSource`令牌。还要注意，当你调用`Parallel.ForEach()`方法时，你将`ParallelOptions`对象作为第二个参数传入。

在循环逻辑的范围内，你在令牌上调用`ThrowIfCancellationRequested()`，这将确保如果用户单击`Cancel`按钮，所有线程都会停止，并且你会通过运行时异常得到通知。当你捕获到`OperationCanceledException`错误时，你会将主窗口的文本设置为错误消息。

![Image](img/image01664.jpeg) **源代码** `DataParallelismWithForEach`项目包含在`Chapter 19`子目录中。

