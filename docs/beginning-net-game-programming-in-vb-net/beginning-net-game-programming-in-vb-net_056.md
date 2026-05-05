# 第 3 章

`DevCaps.MaxPrimitiveCount.ToString()`

`ListCaps.Items.Add("最大同时绑定的纹理数：" + DevCaps.MaxSimultaneousTextures.ToString())`

`ListCaps.Items.Add("最大纹理宽高比：" + DevCaps.MaxTextureAspectRatio.ToString())`

`ListCaps.Items.Add("最大纹理尺寸：" + DevCaps.MaxTextureWidth.ToString() + "x" + DevCaps.MaxTextureHeight.ToString())`

`ListCaps.Items.Add("最大矩阵混合数：" + DevCaps.MaxVertexBlendMatrices.ToString())`

`ListCaps.Items.Add("最大顶点着色器寄存器数：" + DevCaps.MaxVertexShaderConst.ToString())`

`End Sub`

为了帮助你理解特定的设备功能，可以创建许多具有相同基本结构的其他函数：一系列简单的`if`命令，每个命令测试组合标志成员中的特定标志。以下代码展示了这样一个函数的示例，它列出了构成`DriverCaps`中`Caps`成员的标志：

```
Public Shared Sub ListDriverCaps(DriverCaps As DriverCaps, ListCaps As ListBox)
    ListCaps.Items.Add(" ----- 驱动程序功能 ------------------------")
    If DriverCaps.SupportsDynamicTextures Then
        ListCaps.Items.Add("该驱动程序支持动态纹理")
    End If
    If DriverCaps.CanCalibrateGamma Then
        ListCaps.Items.Add("该驱动程序可以自动校准伽马斜坡")
    End If
    If DriverCaps.SupportsFullscreenGamma Then
        ListCaps.Items.Add("该驱动程序支持在全屏模式下动态调整伽马斜坡")
    End If
End Sub
```

此类函数中的每个`if`语句都测试组合标志内的特定布尔值。在此示例中，`DriverCaps`是一个包含多个组合标志的结构，每个标志都是一个与特定驱动程序功能关联的布尔值。

你可以创建类似的函数来列出`TextureCaps`、`RasterCaps`、`DeviceCaps`和`TextureCaps`成员的标志。由于它们具有相同的结构，并且它们添加到列表框中的信息基本上可以在 SDK 帮助文档中找到，因此我们在此不再赘述；有兴趣的读者可以在可下载的源代码中找到它们。

现在你可以创建一个特殊函数，用于检索当前设备的`Caps`结构，并调用前面创建的函数：

```
Private Sub ListDeviceCaps(adapter As Integer, DeviceType As DeviceType)
    DeviceCapsListBox.Items.Clear()
    Dim MachineCaps As Caps
    Try
        MachineCaps = Manager.GetDeviceCaps(adapter, DeviceType)
        DirectXLists.ListGeneralCaps(MachineCaps, DeviceCapsListBox)
        DirectXLists.ListDevCaps(MachineCaps.DeviceCaps, DeviceCapsListBox)
        DirectXLists.ListDriverCaps(MachineCaps.DriverCaps, DeviceCapsListBox)
        DirectXLists.ListRasterCaps(MachineCaps.RasterCaps, DeviceCapsListBox)
        DirectXLists.ListTextureCaps(MachineCaps.TextureCaps, DeviceCapsListBox)
    Catch
        DeviceCapsListBox.Items.Add(" ----- 读取设备功能时出错 -----")
    End Try
End Sub
```

你必须在`Devices`列表框的`SelectedItemChanged`事件处理程序中包含对此函数的调用，以便在列表中选择新设备时更新列表。图 3-23 展示了本章示例的最终主窗口。

*图 3-23. 最终主窗口*

