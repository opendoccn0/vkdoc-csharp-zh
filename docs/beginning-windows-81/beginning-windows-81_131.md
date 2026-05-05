# 附加功能

这些附加功能是某些操作系统所必需的，包括能够在主桌面和打开的虚拟机之间自由移动鼠标光标，而无需先从虚拟机窗口中解锁。它们还为某些操作系统提供网络和 USB 支持。

从 `Action` 菜单中，点击 `Insert Integration Service Setup Disk`。这将加载一个包含增强虚拟机功能软件的 ISO 文件。

## 使用虚拟硬盘

你还可以在 Windows 中使用虚拟硬盘（VHD），既可作为文件容器，也可作为操作系统的启动驱动器。你可以在 Hyper-V 中创建 VHD，也可以从 Windows 8.1 的磁盘管理控制台（通过使用 `Win+X` 键盘快捷键打开）中创建。

VHD 本身用途有限，因为计算机重启后需要手动将其重新附加到 Windows 8.1。只有在从 VHD 启动时，它们才变得有用。假设你有一台笔记本电脑，需要在公司内为不同角色（例如销售、会计或管理）重新配置用途。与其使用一个难以维护的复杂多启动系统，不如创建一系列 VHD，并在需要为笔记本电脑分配不同部门角色时，将正确的 VHD 复制到笔记本电脑上。

### 在 Windows 8.1 中创建 VHD

从磁盘管理控制台（按 `Win+X` 打开选项）创建 VHD。从 `Action` 菜单中，点击 `Create VHD`（参见图 14-25）。

![9781430263586_Fig14-25.jpg](img/9781430263586_Fig14-25.jpg)

图 14-25. 创建 VHD

一个对话框允许你指定 VHD 的大小和 VHD 存储的硬盘位置（参见图 14-26）。

![9781430263586_Fig14-26.jpg](img/9781430263586_Fig14-26.jpg)

图 14-26. 选择 VHD 选项

当你选择 VHD 的位置时，还需要指定其名称。然而，大小选项很有趣，因为你可以指定固定大小，或者让 VHD 在你需要更多空间时动态扩展。请注意，在指定 VHD 大小时，大小下拉列表提供了兆字节（MB）、千兆字节（GB）和太字节（TB）。不要意外选错；它们之间差异很大。

创建 VHD 后，你可以在磁盘管理控制台中通过从 `Actions` 菜单中选择 `Attach VHD` 将其附加到 Windows 8.1。

### 从 VHD 启动 Windows

创建 VHD 并不能让你在其中安装操作系统或从中启动。为此，你需要从原始的 Windows 8.1 安装介质启动计算机。选择安装语言后，执行以下步骤：

1. 在安装界面按 `Shift+F10` 打开命令窗口。
2. 输入 `diskpart` 并按 Enter。
3. 要使用现有的 VHD，输入 `Select vdisk file=C:\Path1\Path2\disk.vhd`，将路径和磁盘名称替换为 VHD 在磁盘上的位置及其名称。
4. 要创建新的 VHD，输入 `Create vdisk file=C:\Path1\Path2\disk.vhd maximum=20000 type=dynamic`，同样将路径和磁盘名称替换为你希望创建 VHD 的位置及其名称（路径文件夹必须已存在）。同时，替换兆字节数，并创建固定或动态磁盘。
5. 如果你刚刚创建了 VHD，输入 `Select vdisk file=C:zPath1\Path2\disk.vhd` 并按 Enter 以附加该 VHD。
6. 输入 `attach vdisk` 并按 Enter。
7. 输入 `exit` 并按 Enter。
8. 再次输入 `exit` 并按 Enter。
9. 点击 `Install` ![image](img/arrow.jpg) `Custom: Install Windows Only (Advanced)`。
10. 在硬盘窗格中找到你希望安装 Windows 的新附加 VHD。如果你的计算机只有一块硬盘，这将是磁盘 1。你可以通过其大小来识别。准备好在 VHD 上安装 Windows 时，点击 `Next`。

你可以将 Windows 7 企业版和旗舰版、Windows 8.1 专业版和企业版以及 Windows Server 2008 和 2012 安装到 VHD 中。

![image](img/sq.jpg) **注意** 你安装到虚拟机中的每个操作系统和软件包都需要有自己的许可证，并且如果该产品需要，还需要自己的产品密钥。某些版本的 Windows 未获得在虚拟机内使用的许可。你可以在 `http://www.microsoft.com/About/Legal/EN/US/IntellectualProperty/UseTerms` 找到有关你特定 Windows 副本和其他 Microsoft 软件许可的更多信息。

现在你需要将 VHD 添加到 Windows 启动菜单：

1. 按 `Win+X` 打开管理菜单。
2. 点击 `Command Prompt (Admin)`。
3. 在命令窗口中输入 `bcdedit /v`。按 Enter。
4. 找到你安装的 VHD，并记下其全局唯一标识符（GUID）代码。它是操作系统标识符部分中一长串数字和字母（参见图 14-27）。

![9781430263586_Fig14-27.jpg](img/9781430263586_Fig14-27.jpg)

图 14-27. 定位已安装操作系统的 GUID

5. 输入 `bcdedit /set {GUID} description "OS Name,"`，将 `GUID` 字母替换为操作系统的实际 GUID，并为操作系统指定其正确名称。按 Enter。
6. 可选地，你可能希望此 VHD 成为默认加载的操作系统。通过输入 `bcdedit / default {GUID}` 进行设置。按 Enter。

现在，你可以像启动正常安装的 Windows 副本一样，从虚拟机启动计算机。事实上，你甚至不会注意到任何区别。大多数启动到虚拟机的人并不知道他们使用的不是安装在计算机硬盘上的操作系统。

![image](img/sq.jpg) **注意** 在配备 UEFI 的主板上，Windows 8.1 的安全启动功能可能会阻止某些 VHD 启动。你应该检查 UEFI 固件设置，看看此功能是否可以在你的计算机上关闭。

## 总结

Windows 8.1 中的虚拟化选项功能强大，但请记住，它们仅在专业版和企业版中可用。

我已经向你展示了如何——只要你的 PC 中有两个网络适配器——将虚拟机与互联网隔离，同时仍允许其访问你的 PC。这实际上只有在你通过 Wi-Fi 连接到互联网并且*没有*将物理网线插入计算机时才能实现。这样做有助于保护较旧的 Windows XP 安装免受病毒和其他恶意软件感染。

