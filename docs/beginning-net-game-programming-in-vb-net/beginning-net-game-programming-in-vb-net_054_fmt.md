# 第 3 章

选择第一个列表项，以触发选择变更事件。在设备列表的 `"selected item changed"` 事件中：重新加载显示模式列表。重新加载设备功能列表。

由于你将在整个窗体中使用 `Device` 对象，因此可以在窗体级别创建该变量。

```vb
Dim device as Device
```

在 `Load` 事件中，你可以调用 `ListAdapters()` 函数：

```vb
Sub FrmDirectX_Load(Sender As Object, E As System.EventArgs) Handles MyBase.Load
    ' 填充适配器列表
    ListAdapters()
End Sub
```

```vb
Public Sub ListAdapters()
    ' 将每个适配器添加到 LstAdapters 列表框中
    Dim Info As AdapterInformation
    For Each info In Manager.Adapters
        AdaptersListBox.Items.Add(Info.Information.Description)
    Next Info
    ' 选择第一个可用索引，以触发变更事件
    AdaptersListBox.SelectedIndex = 0
End Sub
```

```vb
Sub FrmDirectX_Closing(Sender As Object, E As CancelEventArgs) _
    Handles MyBase.Closing
    If Not (Device Is Nothing) Then
        Device.Dispose()
    End If
    Device = Nothing
End Sub
```

如果你现在运行代码，你会看到第一个列表已填充了适配器的描述信息。设备列表（必须为每个选中的适配器填充）通常包含一到两个成员：始终存在的参考光栅化器，以及仅在 3D 板卡支持时才存在的硬件抽象层 (HAL) 光栅化器。要检查硬件加速是否存在，你可以使用之前展示的函数查询设备能力，如果没有错误，则可以将 HAL 添加到列表中。

*Managed DirectX 第一步：Direct3D 基础与 DirectX vs. GDI+*

用于填充设备列表的函数以及调用它的代码（在处理适配器列表选中项变更的事件中）如下代码示例所示：

```vb
Private Sub AdaptersListBox_SelectedIndexChanged _
    (Sender As Object, E As EventArgs) Handles AdaptersListBox.SelectedIndexChanged
    ' 每次选择新适配器时更新设备列表
    ListDevices(AdaptersListBox.SelectedIndex)
End Sub
```

```vb
Public Sub ListDevices(ByVal adapter As Integer)
    Dim MachineDeviceCaps As Caps
    ' 将每个支持的设备添加到 DevicesListBox 列表框中
    DevicesListBox.Items.Clear()
    ' 参考光栅化器始终受支持
    DevicesListBox.Items.Add("参考光栅化器 (REF)")
    ' 如果获取 HAL 能力时没有错误，则说明安装了硬件加速板卡
    Try
        MachineDeviceCaps = Manager.GetDeviceCaps(Adapter, DeviceType.Hardware)
        DevicesListBox.Items.Add("硬件加速 (HAL)")
    Catch
    End Try
    ' 选择第一个可用索引，以触发变更事件
    DevicesListBox.SelectedIndex = 0
End Sub
```

显示模式取决于所选的适配器和设备，因此你可以创建一个函数（`ListDisplayModes`），该函数接收这些信息作为参数，并在设备列表框的选择变更事件中调用它。

```vb
Private Sub DevicesListBox_SelectedIndexChanged _
    (Sender As Object, E As EventArgs) Handles DevicesListBox.SelectedIndexChanged
    ' DevicesListBox 中的第一个条目是参考光栅化器
    Dim DeviceType As DeviceType = _
        IIf(DevicesListBox.SelectedIndex = 0, _
            DeviceType.Reference, DeviceType.Hardware)
    ListDisplayModes(AdaptersListBox.SelectedIndex, DeviceType, Format.X8R8G8B8)
    ListDisplayModes(AdaptersListBox.SelectedIndex, DeviceType, Format.X1R5G5B5)
    ListDisplayModes(AdaptersListBox.SelectedIndex, DeviceType, Format.R5G6B5)
    ListDeviceCaps(AdaptersListBox.SelectedIndex, DeviceType)
End Sub
```