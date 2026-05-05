# 程序集缓存与部署

接下来，你将在为应用程序启用程序集缓存前后查看打包好的 `XAP` 文件。你还将探索使用程序集缓存时发生的源代码变更。让我们开始吧！

1. 在 Visual Studio 2010 中，创建一个名为 `AssemblyCaching` 的新 Silverlight 应用程序，并允许 Visual Studio 创建一个 Web 应用程序项目来托管你的应用程序。

2. 在 `MainPage.xaml` 中，确保光标位于根 `Grid` 内，然后从工具箱中双击 `DataGrid`。请注意，对于 `DataGrid`，你必须像第 5 章所述那样引用 Silverlight 软件开发工具包（SDK）。添加 `DataGrid` 后，在设计视图中右键单击它，然后选择 **重置布局** ➤ **全部**。之后，你的 XAML 应如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <sdk:DataGrid AutoGenerateColumns="False" Name="dataGrid1" />
</Grid>
```

3. 通过从主菜单中选择 **生成** ➤ **生成解决方案** 来生成应用程序。

4. 使用 Visual Studio 中的解决方案资源管理器，展开宿主 Web 应用程序目录中的 `ClientBin` 目录。你应该能在其中找到 `AssemblyCaching.xap` 文件，如图 16-2 所示。

***图 16-2.** 定位应用程序的 XAP 文件*

5. 在 Visual Studio 的解决方案资源管理器中，将此文件的名称更改为 `AssemblyCaching.xap.zip` 以查看其内容。重命名文件后，双击文件名在 Windows 资源管理器中打开压缩文件。你将看到如图 16-1 所示的内容。你会看到 `*.xap` 文件中包含许多程序集。检查完文件后，将其重命名回 `AssemblyCaching.xap`。

6. 在 Visual Studio 中，右键单击解决方案资源管理器中的 Silverlight 应用程序，然后选择 **属性**。在属性对话框中，你将看到 **通过使用应用程序库缓存减小 XAP 大小** 选项。选择此选项，如图 16-3 所示，然后保存更改。

***图 16-3.** 启用程序集缓存*

7. 重新生成应用程序，然后导航回 `ClientBin` 目录。删除上一步中的 `AssemblyCaching.zip` 文件，然后再次将 `AssemblyCaching.xap` 文件重命名为 `*.zip` 文件，并在 Windows 资源管理器中打开它。你会看到包中包含的程序集明显减少，如图 16-4 所示。

***图 16-4.** 启用程序集缓存后的 XAP 文件*

8. 如果随后刷新解决方案资源管理器并检查 `ClientBin` 文件夹，你会看到添加了许多新的 `.zip` 文件，如图 16-5 所示。这些 `.zip` 文件包含从 `*.xap` 文件中移除的程序集。当你的 Silverlight 应用程序需要特定程序集时，它将通过 `ClientBin` 中的 `.zip` 文件下载该程序集。

***图 16-5.** 启用程序集缓存后的 ClientBin 文件夹*

## 为自定义程序集启用程序集缓存支持

默认情况下，自定义程序集不支持程序集缓存。要快速了解这一点，请从 Silverlight 工具包中添加一个控件，然后在启用程序集缓存的情况下进行生成。你会注意到工具包程序集并未从 `*.xap` 中移除。要为自定义控件添加程序集缓存支持，必须完成以下几个步骤：

- 首先，你必须使用公钥令牌为程序集赋值。这通过使用 `sn.exe` 实用工具完成。
- 接下来，你需要为程序集创建一个外部部件清单。这是一个扩展名为 `<程序集名称>.extmap.xml` 的 XML 文件。此清单包含程序集缓存所需的信息，以便在 Silverlight 应用程序请求程序集时知道从哪里检索它。

完成上述步骤后，你的自定义程序集就可以利用程序集缓存了。

## 全屏固定

全屏支持在 Silverlight 中已经存在相当长一段时间了，但如果你和我一样使用多台显示器，可能曾遇到过这样的情况：将某个内容设为全屏后，又将焦点切换到系统上的另一个应用程序。如果你确实尝试过，可能会注意到原本全屏显示的 Silverlight 应用程序不再处于全屏状态。

Silverlight 包含一项名为 *全屏固定* 的功能，开发者可以选择让应用程序即使在失去焦点时也保持全屏状态。如果开发者为其应用程序启用了此功能，当用户选择全屏时，应用程序会弹出一个同意对话框，询问是否允许保持全屏状态，如图 16-6 所示。假设用户单击 **是**，应用程序将保持全屏状态，直到用户在应用程序获得焦点时按下 Esc 键，或者应用程序自行退出全屏模式。

***图 16-6.** 全屏模式的同意对话框*

作为开发者，要为应用程序启用全屏固定，只需在应用程序中添加一行代码，如下面的代码清单所示。请注意，属性 `FullScreenOptions` 被设置为 `StaysFullScreenWhenUnFocused`。仅此而已！

```csharp
public partial class MainPage : UserControl
{
    public MainPage()
    {
        InitializeComponent();
        App.Current.Host.Content.FullScreenOptions =
            System.Windows.Interop.FullScreenOptions.StaysFullScreenWhenUnfocused;
    }

    private void Button_Click(object sender, RoutedEventArgs e)
    {
        App.Current.Host.Content.IsFullScreen =
            !App.Current.Host.Content.IsFullScreen;
    }
}
```

## 浏览器外支持

Silverlight 的另一项功能是能够在浏览器之外运行 Silverlight 应用程序。该功能允许用户右键单击 Silverlight 应用程序，将其本地安装到自己的机器上，并在不打开浏览器的情况下执行它。浏览器外支持与在浏览器内运行 Silverlight 一样安全可靠，因为浏览器外运行的应用程序仍然在沙箱内运行。

对于开发者来说，在浏览器外运行应用程序有许多好处。最明显的一点是，同一个 `XAP` 既可以在浏览器内运行，也可以在浏览器外运行。这意味着你现在可以开发一个在任何浏览器、任何平台，甚至在任何平台的浏览器外都具有相同用户体验的应用程序。此外，浏览器外功能支持应用程序的自动更新，这意味着即使用户安装了 Silverlight 应用程序用于浏览器外执行，更新仍然会自动发送给用户。开发者还可以访问一个 API，该 API 允许他们确定应用程序何时在浏览器外运行，并随心所欲地修改应用程序的行为。

要为你的 Silverlight 应用程序启用浏览器外支持，第一步是查看 Silverlight 应用程序的属性，然后选中 **启用浏览器外运行应用程序** 复选框，如图 16-7 所示。请注意，如果你已启用程序集缓存，则必须禁用它才能启用浏览器外功能。



**图 16-7.** 为应用程序启用浏览器外运行功能

选中 `Enable Running Application Out Of The Browser`（启用浏览器外运行应用程序）复选框后，Visual Studio 还会将调试启动操作更改为 `Out-Of-Browser Application`（浏览器外应用程序）。如果没有自动更改，你需要手动执行此步骤：点击项目设置中的 `Debug`（调试）选项卡，然后在 `Start Action`（启动操作）区域选中 `Out-Of-Browser Application`（浏览器外应用程序）单选按钮，如图 16-8 所示。现在，当你运行应用程序时，你会看到它会在浏览器外的独立窗口中启动。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00120.jpeg)

**图 16-8.** 将 `Start Action`（启动操作）设置为 `Out-Of-Browser Application`（浏览器外应用程序）

如果你想查看最终用户从 Web 本地安装应用程序时看到的效果，请将 `Start Action`（启动操作）改回 `Dynamically Generate A Test Page`（动态生成测试页）。然后运行你的应用程序。当应用程序在 Web 浏览器中显示时，右键单击并选择 `Install OutOfBrowser Application Onto This Computer`（将此浏览器外应用程序安装到本机）。系统将显示默认的 `Install Application`（安装应用程序）对话框，如图 16-9 所示。用户可以选择在 `Start menu`（开始菜单）、`Desktop`（桌面）或两者上创建快捷方式。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00312.jpeg)

**图 16-9.** 默认的 `Install Application`（安装应用程序）对话框

安装完成后，应用程序将在浏览器外重新启动。此时，用户可以通过安装时选择的快捷方式随时重新打开应用程序。

## 浏览器外 API

如前所述，在 Silverlight 中，在浏览器外运行的应用程序与在浏览器中运行的应用程序运行的是完全相同的 XAP。这对开发人员来说非常棒，因为你知道用户在这两种情况下都会获得相同的体验。但是，如果你想改变这种体验呢？如果用户正在浏览器外运行应用程序，你想改变应用程序中某些元素的行为，该怎么办？在 Silverlight 中，你可以使用许多 API 方法、属性和事件来根据应用程序的状态对其进行自定义。其中一个属性是 `IsRunningOutOfBrowser` 属性。如果应用程序在浏览器外运行，此属性返回 `true`；如果在浏览器内运行，则返回 `false`。你可以轻松添加代码来检查此属性并相应执行：

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    if (Application.Current.IsRunningOutOfBrowser)
    {
        OOBStatus.Text = "Application Running Out of Browser!";
    }
    else
    {
        OOBStatus.Text = "Application Running In Browser";
    }
}
```

通过添加此代码，你可以在浏览器内（如图 16-10 所示）和浏览器外（如图 16-11 所示）运行应用程序，以查看应用程序根据其状态表现出的不同行为。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00084.jpeg)

**图 16-10.** 在浏览器内运行的应用程序

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00308.jpeg)

**图 16-11.** 在浏览器外运行的应用程序

## 删除已安装的应用程序

你可能想知道如何卸载本地安装的 Silverlight 应用程序。使用 Silverlight，你可以通过 Windows 中的 `Add/Remove programs`（添加/删除程序）卸载应用程序，如图 16-12 所示。就是这么简单！

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00155.jpeg)

**图 16-12.** 从 `Add/Remove programs`（添加/删除程序）中删除 Silverlight 应用程序

除了使用 `Add/Remove programs`（添加/删除程序）之外，你还可以从应用程序内部卸载它。通过这种方式卸载只需一个非常简单的步骤。打开应用程序，右键单击它，然后选择 `Remove This Application`（删除此应用程序），如图 16-13 所示。就是这么简单！

[www.it-ebooks.info](http://www.it-ebooks.info/)



