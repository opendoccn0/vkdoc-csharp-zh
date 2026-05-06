# Windows 文件头

Windows 文件头确立了程序集可以被 Windows 系列操作系统加载和操作的事实。此头部数据还标识了将由 Windows 托管的应用程序类型（基于控制台、基于 GUI 或 `*.dll` 代码库）。如果你使用 `dumpbin.exe` 实用程序（通过 Windows 命令提示符）打开一个 .NET 程序集，并指定 `/headers` 标志，如下所示：

```
dumpbin /headers CarLibrary.dll
```

你可以查看程序集的 Windows 头部信息。以下是本章稍后你将构建的 `CarLibrary.dll` 程序集的（部分）Windows 头部信息（如果你想立即自己运行 `dumpbin.exe`，你可以用本书中编写的任何 `*.dll` 或 `*.exe` 的名称替换 `CarLibrary.dll`）：

```
Dump of file CarLibrary.dll

PE signature found
File Type: DLL

FILE HEADER VALUES
            14C machine (x86)
              3 number of sections
        4B37DCD8 time date stamp Sun Dec 27 16:16:56 2011
              0 file pointer to symbol table
              0 number of symbols
              E0 size of optional header
            2102 characteristics
                 Executable
                 32 bit word machine
                 DLL
```



