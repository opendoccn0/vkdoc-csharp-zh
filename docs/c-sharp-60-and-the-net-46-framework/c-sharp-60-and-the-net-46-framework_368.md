# 可选标头值

- 10B 魔数 # (PE32)
- 8.00 链接器版本
- E00 代码大小
- 600 已初始化数据大小
- 0 未初始化数据大小
- 2CDE 入口点 (00402CDE)
- 2000 代码基址
- 4000 数据基址
- 400000 映像基址 (00400000 到 00407FFF)
- 2000 节对齐
- 200 文件对齐
- 4.00 操作系统版本
- 0.00 映像版本
- 4.00 子系统版本
- 0 Win32 版本
- 8000 映像大小
- 200 标头大小
- 0 校验和
- 3 子系统 (Windows CUI)

...

现在请记住，绝大多数 .NET 程序员永远无需关心嵌入在 .NET 程序集中的标头数据格式。除非你恰好正在构建一个新的 .NET 语言编译器（此时你*会*关心这些信息），否则你完全可以对这些标头数据的底层细节一无所知，并乐在其中。不过，请务必了解，当 Windows 将二进制映像加载到内存时，这些信息会在底层被使用。

## CLR 文件标头

CLR 标头是一块数据，所有 .NET 程序集都必须支持（并且在 C# 编译器的帮助下确实支持）它，才能被 CLR 托管。简而言之，此标头定义了许多标志，使运行时能够理解托管文件的布局。例如，存在一些标志用于标识文件中元数据和资源的位置、程序集所针对的运行时版本、（可选的）公钥值等等。如果你像这样向 `dumpbin.exe` 提供 `/clrheader` 标志：

```
dumpbin /clrheader CarLibrary.dll
```

你将看到给定 .NET 程序集的内部 CLR 标头信息，如下所示：

```
Dump of file CarLibrary.dll

File Type: DLL

clr Header:

48 cb
            2.05 runtime version
            2164 [     A74] RVA [size] of MetaData Directory
               1 flags
                   IL Only
               0 entry point token
               0 [       0] RVA [size] of Resources Directory
               0 [       0] RVA [size] of StrongNameSignature Directory
               0 [       0] RVA [size] of CodeManagerTable Directory
               0 [       0] RVA [size] of VTableFixups Directory
               0 [       0] RVA [size] of ExportAddressTableJumps Directory
               0 [       0] RVA [size] of ManagedNativeHeader Directory
  Summary
        2000 .reloc
        2000 .rsrc
        2000 .text
```

再次强调，作为 .NET 开发者，你无需关心程序集 CLR 标头信息的繁琐细节。只需理解每个 .NET 程序集都包含这些数据，并且当映像数据加载到内存时，.NET 运行时会在幕后使用这些数据。现在，请将注意力转向一些在日常编程任务中更有用的信息。

