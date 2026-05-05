# 第 12 章 ■ 硬件仿真

**357**

此外，你可以在 `HKEY_LOCAL_MACHINE` 下注册仿真器（见图 12-12）。对于通过安装程序安装的仿真器来说，这是一个合适的位置，例如，针对开发板的专用仿真器，如飞思卡尔 i.MXS 开发套件的仿真器（见第 2 章）。无论你在何处注册仿真器，都可以使用 GUID 和友好名称作为子项；它们必须唯一。

**图 12-12.** *由安装程序注册的仿真器*

现在你已经了解了仿真器的信息写入注册表的哪个位置，接下来看看可以写入哪些信息：

- `Path`：仿真器可执行文件的目录和文件名。
- `Name`：仿真器的友好名称，该名称会出现在 .NET Micro Framework 应用程序的仿真器选择列表中。
- `Config`：附加仿真器配置文件的文件路径。当从 Visual Studio 启动仿真器时，值 `c:\myconfig.emulatorconfig` 会作为 `/Config:c:\myconfig.emulatorconfig` 添加到命令行。此处只能指定一个文件。
- `AdditionalCommandLineOptions`：通过此值，你可以添加更多命令行参数，例如 `/verbose`。

在生成任务期间，会注册 `Path` 和 `Name` 值，但不会指明配置文件的路径。因此，默认情况下，仿真器会在其目录中查找文件 `<仿真器名称>.emulatorconfig`。当使用 Visual Studio 编译仿真器时，生成任务会覆盖你在注册表子项中手动所做的所有修改。

为了让生成任务自动将额外的命令行参数或额外的配置文件写入注册表，你需要扩展 .NET Micro Framework SDK 的全局生成文件 `C:\Program Files\MSBuild\Microsoft\.NET Micro Framework\v2.0\Emulator.targets`，添加清单 12-26 中加粗的两行。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book 第 358 页 2008 年 3 月 25 日星期二 下午 3:47

**358**

