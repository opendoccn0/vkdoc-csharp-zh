# 你将沿用本章一直在操作的示例，并添加对 `BeginPrint` 和 `EndPrint` 事件的处理，以便向用户显示打印过程的状态信息。

1. 让我们继续使用之前创建的 `SimplePrinting` 项目。首先，打开 `MainPage.xaml` 的 XAML 文件。

2. 在包含按钮的面板下方的 `LayoutRoot` `StackPanel` 中添加一个新的 `TextBlock`。将其 `Foreground` 颜色设置为 `Red`，`FontWeight` 设置为 `Bold`。将此 `TextBlock` 命名为 `PrintStatus`：

```xml
<StackPanel x:Name="LayoutRoot" Background="White">
    <TextBlock Text="Contacts" FontWeight="Bold" />
    <sdk:DataGrid Name="ContactGrid" />
    <StackPanel Orientation="Horizontal">
        <Button Content="Print As-Is" Click="PrintAsIs" />
        <Button Content="Print Formatted" Click="PrintFormatted" />
    </StackPanel>
    <TextBlock Foreground="Red" FontWeight="Bold" Text="" Name="PrintStatus" />
</StackPanel>
```

3. 切换到 `MainPage.xaml.cs` 文件。你将在“打印格式化”功能中添加代码，因此编码工作将在 `PrintFormatted` 事件（即你添加到按钮的点击事件）中进行。在 `PrintDocument` 实例化代码下方，添加两个 lambda 表达式来处理 `BeginPrint` 和 `EndPrint` 事件：

```csharp
private void PrintFormatted(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.BeginPrint += (s, args) =>
    {
    };
    doc.EndPrint += (s, args) =>
    {
    };
    doc.PrintPage += (s, args) =>
    {
        StackPanel customPrintPanel = new StackPanel();
        foreach (Contact c in Contacts)
        {
            StackPanel contactPanel = new StackPanel();
            contactPanel.Margin = new Thickness(25);
            TextBlock name = new TextBlock();
            name.Text = c.Name;
            contactPanel.Children.Add(name);
            TextBlock address = new TextBlock();
            address.Text = c.Address;
            contactPanel.Children.Add(address);
            TextBlock city = new TextBlock();
            city.Text = c.CityStateZip;
            contactPanel.Children.Add(city);
            TextBlock phone = new TextBlock();
            phone.Text = c.Phone;
            contactPanel.Children.Add(phone);
            customPrintPanel.Children.Add(contactPanel);
        }
        args.PageVisual = customPrintPanel;
    };
    doc.Print("Formatted Print");
}
```

4. 接下来，你需要为这两个 lambda 表达式添加代码。在 `BeginPrint` 事件中，将你添加的 `PrintStatus` `TextBlock` 的 `Text` 属性更改为 `"Printing"`，以便用户能看到打印过程已开始。在 `EndPrint` 事件中，将字符串 `"Printing Finished!"` 追加到 `PrintStatus` `TextBlock` 的末尾。这将告知用户打印过程已完成。

```csharp
private void PrintFormatted(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.BeginPrint += (s, args) =>
    {
        PrintStatus.Text = "Printing...";
    };
    doc.EndPrint += (s, args) =>
    {
        PrintStatus.Text += "Printing Finished!";
    };
    // ...
}
```

5. 现在按 `F5` 测试应用程序。当应用程序打开时，点击 **Print Formatted** 按钮。当打印对话框打开时，选择你的打印机并点击 **Print**。你将看到状态文本显示，如图 15-7 所示。

**图 15-7.** 处理额外的打印事件

## 总结

在本章中，你了解了 Silverlight 打印 API。你看到了如何轻松打印屏幕上显示的内容，以及如何打印自定义内容。如你所见，新的打印 API 让你能够为 Silverlight 应用程序添加丰富的打印功能。在下一章中，我们将探讨 Silverlight 应用程序的部署。

