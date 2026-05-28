# 第 3 章

## 显示模式列表

列出显示模式并不像列出适配器那样直接。首先，你必须检查适配器返回的每种模式是否受设备支持，然后你必须组合各种属性来构成每个列表项，这些属性将唯一标识每种显示模式，如下所示：
- **宽度，高度：** 屏幕的宽度和高度。如果创建全屏设备，这些属性将定义屏幕的分辨率；在窗口模式下，仅当当前显示器是这些分辨率之一时，`Direct3D` 才能成功创建设备。
- **格式：** 显示模式的格式，如“理解显示模式”一节所述。
- **刷新率：** 显示器刷新率，单位为 MHz，如果为默认值则为 0。通常你无需关心此值，但设备可能支持具有不同刷新率的相同分辨率，因此最好将其列在列表框中，否则可能会出现重复条目。

由于 `Format` 属性返回 `Format` 枚举的一个成员，你可以简单地使用所有类默认提供的 `ToString()` 方法来显示枚举值。现在，你可以按如下方式完成显示模式列表框：

```vb
Private Sub ListDisplayModes(adapter As Integer, _
    renderer As DeviceType, adapterFormat As Format)
    DisplayModesListBox.Items.Clear()
    Dim DispMode As DisplayMode
    For Each DispMode In Manager.Adapters(adapter).SupportedDisplayModes
        ' 检查显示模式是否受设备支持
        If Manager.CheckDeviceType(adapter, renderer, dispMode.Format, _
            DispMode.Format, False) Then
            ' 用宽度、高度、模式名称和刷新率填充显示模式列表
            DisplayModesListBox.Items.Add((DispMode.Width.ToString + "x" _
                + DispMode.Height.ToString + " ( " + _
                DispMode.Format.ToString() + " - " + _
                DispMode.RefreshRate.ToString + "Khz)"))
        End If
    Next DispMode
End Sub
```

现在运行你的程序，你可以看到前三个列表框已填充了信息，如图 3-22 所示。

![Image 55](img/index-196_1.jpg)

*Managed DirectX 第一步：Direct3D 基础与 DirectX vs. GDI+*

*图 3-22. 已填充的适配器、渲染设备和显示模式列表框*

最后一个列表框（用于列出设备能力）如果要精确控制列出内容，填充起来会更棘手。列出设备能力最简单的方法是直接调用 `DevCaps` 变量的 `ToString()` 函数。然而，你希望学习如何以自定义方式访问不同的能力。由于 `GetDeviceCaps` 函数返回一个包含数十个标志的复杂结构，这些标志组织在许多不同的枚举中，你必须创建函数来为每个属性返回可读的字符串。你将使用 SDK 帮助中提供的描述来创建函数，这些函数将列出本示例中最重要的标志，但有些标志将被忽略。如果你想创建一个全面的列表，只需按照此处说明的步骤操作即可。

你创建的第一个函数检查 `Caps` 结构中的一些简单标志，并将相应的字符串添加到设备能力列表框中。

```vb
Public Shared Sub ListGeneralCaps(DevCaps As Caps, ListCaps As ListBox)
    ListCaps.Items.Add(" ----- 通用能力 ------------------------")
    If DevCaps.MaxActiveLights = -1 Then
        ListCaps.Items.Add("最大活动光源数：无限制")
    Else
        ListCaps.Items.Add(("最大活动光源数：" + _
            DevCaps.MaxActiveLights.ToString))
    End If
    If DevCaps.MaxPointSize = 1 Then
        ListCaps.Items.Add("设备不支持点大小控制")
    Else
        ListCaps.Items.Add(("最大点图元大小：" + _
            DevCaps.MaxPointSize.ToString))
    End If
    listCaps.Items.Add(("每次 DrawPrimitives 调用中的最大图元数：" + _
```