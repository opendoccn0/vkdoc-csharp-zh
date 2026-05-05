# Silverlight 中的打印

Silverlight 社区最常要求的功能之一就是客户端打印支持。Silverlight 5 包含一个新的打印 API，允许开发者从 Silverlight 应用程序中启用客户端打印。在本章中，我们将探讨这个新的打印 API，并通过一些练习来实际体验打印功能。

## 打印 API

控制 Silverlight 应用程序打印的主要类是 `PrintDocument` 类。让我们来看看 `PrintDocument` 类及其成员。

### PrintDocument 事件

打开打印对话框并执行打印的操作由 `Print` 方法启动。该方法按以下顺序触发三个事件：当打印对话框成功显示且用户点击“打印”时，会触发 `BeginPrint` 事件。打印过程开始后，每打印一页就会触发一次 `PrintPage` 事件。当打印过程完成或用户取消打印作业时，会触发 `EndPrint` 事件。如果打印过程中出现错误，可以检查 `EndPrintEventArgs` 的 `Error` 属性。

### 确定打印内容

当 `PrintPage` 事件触发时，打印内容由 `PrintPageEventArgs.PageVisual` 属性决定。你可以将 `PageVisual` 属性设置为 XAML 内容中包含的 `UIElement`，也可以动态构建自己的 XAML 内容并将其设置为 `PageVisual`。让我们通过两个练习来分别了解这两种选项。

## 动手实践：实现简单打印

在本示例中，你将创建一个简单的 Silverlight 应用程序，其中包含一个显示联系人的 `DataGrid`，并添加打印功能。

1. 在 Visual Studio 2010 中创建一个新的 Silverlight 应用程序。将其命名为 `SimplePrinting`，并允许 Visual Studio 创建一个名为 `SimplePrinting.Web` 的 ASP.NET Web 应用程序。

2. 项目创建完成后，你应该会看到 `MainPage.xaml` 文件。将 `LayoutRoot` 项更改为 `StackPanel`，并添加一个 `TextBlock`，设置其 `Text` 属性

[www.it-ebooks.info](http://www.it-ebooks.info/)



将 `property` 属性设置为 `"Contacts"`，并将 `FontWeight` 属性设置为 `Bold`。接下来，添加一个名为 `ContactGrid` 的 `DataGrid`。请注意，对于 `DataGrid`，您必须引用 Silverlight SDK，如第 5 章所述。在 `DataGrid` 下方，添加一个包含两个按钮的嵌套水平 `StackPanel`。第一个按钮的内容应为 `"Print As-Is"`，第二个按钮的内容应为 `"Print Formatted"`：

```xml
<StackPanel x:Name="LayoutRoot" Background="White">
    <TextBlock Text="Contacts" FontWeight="Bold" />
    <sdk:DataGrid Name="ContactGrid" />
    <StackPanel Orientation="Horizontal">
        <Button Content="Print As-Is" />
        <Button Content="Print Formatted" />
    </StackPanel>
</StackPanel>
```

3. 接下来，您将添加一些样式来改善应用程序的外观。您将添加三个隐式样式（如第 12 章所述）：

```xml
<UserControl x:Class="SimplePrinting.MainPage"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <UserControl.Resources>
        <Style TargetType="Button">
            <Setter Property="Margin" Value="5" />
        </Style>
        <Style TargetType="sdk:DataGrid">
            <Setter Property="Margin" Value="5" />
        </Style>
        <Style TargetType="TextBlock">
            <Setter Property="Margin" Value="5" />
            <Setter Property="FontSize" Value="18" />
        </Style>
    </UserControl.Resources>
    <StackPanel x:Name="LayoutRoot" Background="White">
        <TextBlock Text="Contacts" FontWeight="Bold" />
        <sdk:DataGrid Name="ContactGrid" />
        <StackPanel Orientation="Horizontal">
            <Button Content="Print As-Is" />
            <Button Content="Print Formatted" />
        </StackPanel>
    </StackPanel>
</UserControl>
```

4. 此时，应用程序应如图 15-1 所示。

![图 15-1](img/00289.jpeg)
![图 15-1](img/00230.jpeg)
![图 15-1](img/00136.jpeg)
![图 15-1](img/00090.jpeg)
![图 15-1](img/00030.jpeg)
![图 15-1](img/00113.png)
![图 15-1](img/00017.png)
![图 15-1](img/00227.png)

**图 15-1.** SimplePrinting 应用程序

5. 接下来，您需要为每个按钮的 `Click` 事件连接事件处理程序。首先，在 XAML 中设置 `Click` 事件。您将委托命名为 `PrintAsIs` 和 `PrintFormatted`：

```xml
<StackPanel x:Name="LayoutRoot" Background="White">
    <TextBlock Text="Contacts" FontWeight="Bold" />
    <sdk:DataGrid Name="ContactGrid" />
    <StackPanel Orientation="Horizontal">
        <Button Content="Print As-Is" Click="PrintAsIs" />
        <Button Content="Print Formatted" Click="PrintFormatted" />
    </StackPanel>
</StackPanel>
```

6. 接下来，确保代码隐藏中存在这两个事件处理程序：

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void Button_Click(object sender, RoutedEventArgs e)
    {
    }

    private void PrintAsIs(object sender, RoutedEventArgs e)
    {
    }

    private void PrintFormatted(object sender, RoutedEventArgs e)
    {
    }
}
```

7. 现在，您需要定义将绑定到 `ContactGrid` 的数据。首先，在 `MainPage` 类下方创建一个名为 `Contact` 的简单类，该类包含四个简单的字符串属性：`Name`、`Address`、`CityStateZip` 和 `Phone`：

```csharp
public class Contact
{
    public string Name { get; set; }
    public string Address { get; set; }
    public string CityStateZip { get; set; }
    public string Phone { get; set; }
}
```

8. 定义 `Contact` 类后，您需要将实际数据添加到 `DataGrid`。您将在 `Loaded` 事件中执行此操作，因此首先需要创建一个委托来处理该事件。然后，您可以添加数据：

```csharp
public partial class MainPage : UserControl
{
    List<Contact> Contacts;

    public MainPage()
    {
        InitializeComponent();
        this.Loaded += new RoutedEventHandler(MainPage_Loaded);
    }

    void MainPage_Loaded(object sender, RoutedEventArgs e)
    {
        Contacts = new List<Contact>();
        Contacts.Add(new Contact() {
            Name = "John Doe",
            Address = "123 Driveway Road",
            CityStateZip = "SomeCity, OH 12345",
            Phone = "(123) 456-7890"
        });
        Contacts.Add(new Contact()
        {
            Name = "Jane Doe",
            Address = "456 Windy Road",
            CityStateZip = "Cityville, FL 34566",
            Phone = "(111) 222-3333"
        });
    }
}
```


```csharp
ContactGrid.ItemsSource = Contacts;
}

private void Button_Click(object sender, RoutedEventArgs e)
{
}

private void PrintAsIs(object sender, RoutedEventArgs e)
{
}

private void PrintFormatted(object sender, RoutedEventArgs e)
{
}
}

public class Contact
{
    public string Name { get; set; }
    public string Address { get; set; }
    public string CityStateZip { get; set; }
    public string Phone { get; set; }
}
```

9. 现在测试应用程序，确保数据绑定正确。

按 `F5` 调试应用程序；它应如图 15-2 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 15-2](img/00309.jpeg)

![图 15-2](img/00255.png)

![图 15-2](img/00174.png)

![图 15-2](img/00079.png)

**第 15 章  SILVERLIGHT 中的打印**

***图 15-2.** 绑定数据后的 SimplePrinting 应用程序*

10. 现在需要向应用程序添加打印逻辑。在此示例中，只需通过将 `PageVisual` 设置为 `LayoutRoot` 来打印屏幕上显示的内容。首先，在 `PrintAsIs` 委托中创建 `PrintDocument` 对象的实例。`PrintDocument` 对象属于 `System.Windows.Printing` 命名空间，因此需要在 `MainPage.xaml.cs` 文件顶部添加 `using System.Windows.Printing` 语句，如图 15-3 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 15-3](img/00304.png)

![图 15-3](img/00161.jpeg)

![图 15-3](img/00141.jpeg)

![图 15-3](img/00059.jpeg)

![图 15-3](img/00249.jpeg)

![图 15-3](img/00169.jpeg)

![图 15-3](img/00089.png)

**第 15 章  SILVERLIGHT 中的打印**

***图 15-3.** 引用 System.Windows.Printing 命名空间*

11. 接下来，将连接 `PrintPage` 事件。可以通过定义单独的委托来实现，也可以使用 lambda 表达式内联定义委托逻辑。在此示例中，将使用后者：

```csharp
private void PrintAsIs(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.PrintPage += (s, args) =>
    {
    };
}
```

12. 连接 `PrintPage` 事件后，调用 `Print()` 方法，该方法本质上会调用 `PrintPage` 逻辑。`Print()` 方法要求传递文档名称，因此将 `"As Is"` 作为打印文档的名称传入：

```csharp
private void PrintAsIs(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.PrintPage += (s, args) =>
    {
    };
    doc.Print("As Is");
}
```

13. 现在只需向 `PrintPage` lambda 表达式添加逻辑。由于只是打印屏幕上看到的内容，因此只需将 `PageVisual` 属性设置为 `LayoutRoot`，即可告诉 Silverlight 打印应用程序中包含的所有 XAML 内容。`PageVisual` 属性属于 `PrintPageEventArgs` 类，并会传入 `PrintPage` 事件委托：

```csharp
private void PrintAsIs(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.PrintPage += (s, args) =>
    {
        args.PageVisual = LayoutRoot;
    };
    doc.Print("As Is");
}
```

14. 现在按 `F5` 测试应用程序。当应用程序显示时，单击 **Print As-Is** 按钮，将显示如图 15-4 所示的打印对话框。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 15-4](img/00306.png)

**第 15 章  SILVERLIGHT 中的打印**

***图 15-4.** SimplePrinting 应用程序的打印对话框*

15. 选择所需的打印机，然后单击 **Print**。如果一切顺利，打印的内容应与图 15-5 中屏幕上显示的内容一致。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 15-5](img/00209.jpeg)

![图 15-5](img/00215.jpeg)

![图 15-5](img/00121.png)

![图 15-5](img/00053.png)

**第 15 章  SILVERLIGHT 中的打印**

***图 15-5.** SimplePrinting 应用程序的打印输出*

## 打印自定义内容

按屏幕显示的方式打印应用程序内容并不总是理想的选择。不过幸运的是，你可以打印自定义内容。由于必须设置 `PageVisual` 属性才能进行打印，因此只需将其设置为你想要的任何内容即可，包括动态创建的内容。

### 动手实践：实现自定义打印


1.  你将接着上一节创建的 `SimplePrinting` 项目继续操作。在 `PrintFormatted` 委托中，添加一个新的 `PrintDocument` 类实例，挂接 `PrintPage` 事件，并调用 `Print` 方法：

```csharp
private void PrintFormatted(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.PrintPage += (s, args) =>
    {
    };
    doc.Print("Formatted Print");
}
```

2.  现在，在 `PrintPage` 事件逻辑中，你需要挂接 `PageVisual` 属性。在之前的示例中，你只是将其设置为 `LayoutRoot` 元素，但在此例中，你想要自定义打印内容。为此，你将动态创建内容并设置给 `PageVisual` 属性。你将在运行时创建一个 `StackPanel`，并为 `Contacts` 集合中的每个 `Contact` 向该 `StackPanel` 添加内容。

3.  添加一个名为 `customPrintPanel` 的 `StackPanel` 实例，然后添加一个 `foreach` 语句，用于遍历 `Contacts` 集合中的每个 `Contact`。接着，在 `foreach` 内部，创建另一个 `StackPanel` 来包含 `Contact` 信息。现在，为联系人面板添加一个值为 25 的 `Margin`，以防止内容过于靠近打印页面的左边缘，同时避免所有联系人堆叠在一起。接下来，插入将联系人面板添加到 `customPrintPanel` 的逻辑。最后，在 `foreach` 外部，将 `PageVisual` 设置为 `customPrintPanel`：

```csharp
private void PrintFormatted(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
    doc.PrintPage += (s, args) =>
    {
        StackPanel customPrintPanel = new StackPanel();
        foreach (Contact c in Contacts)
        {
            StackPanel contactPanel = new StackPanel();
            contactPanel.Margin = new Thickness(25);
            customPrintPanel.Children.Add(contactPanel);
        }
        args.PageVisual = customPrintPanel;
    };
    doc.Print("Formatted Print");
}
```

4.  接下来，你需要将联系人信息添加到联系人面板中。在此示例中，你只需为每个联系人属性添加一个 `TextBlock`，以显示纯文本值：

```csharp
private void PrintFormatted(object sender, RoutedEventArgs e)
{
    PrintDocument doc = new PrintDocument();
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

5.  现在按 `F5` 测试应用程序。当应用程序显示时，点击 **Print Formatted** 按钮；当你看到 **Print** 对话框时，选择你的打印机并点击 **Print**。如果一切顺利，打印输出应如图 15-6 所示。

**图 15-6.** 自定义打印内容

## 其他打印自定义

有时你可能需要对打印过程进行更多控制。例如，当你想向用户提供状态通知，以指示打印过程何时进行、何时完成以及是否成功时。在本章前面，我们讨论了两个事件：`BeginPrint` 和 `EndPrint`。你可以使用这些事件来创建在打印过程前后运行的代码。

### 动手试一试：处理 BeginPrint 和 EndPrint 事件



