# 第 4 章

![图片](img/frontdot.jpg)

## 托管可执行文件的结构

第 1 章介绍了托管可执行文件（称为`托管模块`），它在公共语言运行时的环境中执行。在本章中，我将展示此类文件的通用结构。托管模块的文件格式是标准 Microsoft Windows 可移植可执行文件和通用对象文件格式（PE/COFF）的扩展。因此，从形式上讲，任何托管模块都是一个标准的 PE/COFF 文件，并带有标识其为托管可执行文件的附加特性。

托管模块的文件格式符合 Windows PE/COFF 标准，操作系统将其视为可执行文件。而扩展的、特定于公共语言运行时的信息使得运行时能够在操作系统调用模块后立即接管其执行。图 4-1 展示了托管 PE/COFF 文件的结构。

![9781430267614_Fig04-01.jpg](img/9781430267614_Fig04-01.jpg)

图 4-1. 托管可执行文件的通用结构

由于 ILAsm 只生成 PE 文件，本章将重点讨论托管 PE 文件——即可执行文件，也称为`映像文件`（因为它们可被视为“内存映像”）——而非纯 COFF 目标文件。（实际上，当前托管编译器中只有 Microsoft Visual C++ 会生成目标文件作为生成 PE 文件的中间步骤。）

对托管 PE 文件结构的分析会用到以下常见定义：

- `文件指针`：项目在文件本身中的位置，即在加载器处理之前的位置。此位置是文件在磁盘上存储时的偏移量。

- `相对虚拟地址（RVA）`：项目加载到内存后的地址，减去映像文件的基址——换句话说，就是项目在加载到内存中的映像文件内的偏移量。项目的 RVA 通常与其在磁盘文件中的位置（文件指针）不同。

- `虚拟地址（VA）`：与 RVA 类似，但不减去映像文件的基址。之所以称为“虚拟”，是因为操作系统为每个进程创建独立的虚拟地址空间，与物理内存无关。在绝大多数情况下，虚拟地址可直接视为地址。虚拟地址不如 RVA 可预测，因为如果与已加载的映像文件存在冲突（即`基址冲突`），加载器可能不会将映像加载到其首选位置。

- `节`：PE/COFF 文件中代码或数据的基本单元。除了代码节和数据节，映像文件还可以包含多个具有特殊用途的节，例如`.tls`（线程局部存储）或`.reloc`（重定位）。一个节中的所有原始数据必须连续加载。

在本章（乃至整本书）中，我将使用`托管编译器`一词来表示针对公共语言运行时并生成托管 PE 文件的编译器。该术语并不暗示编译器本身是托管应用程序。

### PE/COFF 头

图 4-2 展示了 PE 文件中特定于操作系统的头的结构。这些头包括 MS-DOS 头和存根、PE 签名、COFF 头、PE 头以及节头。以下各节将讨论所有这些组件以及 PE 头中的数据目录表。

![9781430267614_Fig04-02.jpg](img/9781430267614_Fig04-02.jpg)

图 4-2. 操作系统特定头的内存布局

#### MS-DOS 头/存根与 PE 签名

MS-DOS 头和存根仅存在于映像文件中。它们位于映像文件的开头，代表一个可在 MS-DOS 下运行的有效应用程序。（是不是很有趣？）当映像文件在 MS-DOS 中运行时，默认存根会打印“This program cannot be run in DOS mode”消息。这可能是操作系统特定头中最无趣的部分；唯一相关的事实是：MS-DOS 头在偏移量`0x3C`（60）处包含指向 PE 签名的文件指针，这使得操作系统能够正确执行映像文件。

PE 签名通常（但不一定）紧随 MS-DOS 存根之后，它是一个 4 字节的项，用于标识文件为 PE 格式的映像文件。签名包含字符`P`和`E`，后跟两个空字节。

#### COFF 头

标准 COFF 头紧接在 PE 签名之后。COFF 头提供了 PE/COFF 文件最通用的特征，适用于目标文件和可执行文件。表 4-1 描述了 COFF 头的结构及其字段含义。

表 4-1. COFF 头的格式

![Table4-1.jpg](img/Table4-1.jpg)

标准 COFF 头的结构在`Winnt.h`中定义如下：

```c
typedef struct _IMAGE_FILE_HEADER {
    WORD    Machine;
    WORD    NumberOfSections;
    DWORD   TimeDateStamp;
    DWORD   PointerToSymbolTable;
    DWORD   NumberOfSymbols;
    WORD    SizeOfOptionalHeader;
    WORD    Characteristics;
} IMAGE_FILE_HEADER, *PIMAGE_FILE_HEADER;
```

`Machine`类型也在`Winnt.h`中定义，如表 4-2 所列。每种类型都命名为`IMAGE_FILE_MACHINE_XXX`，为避免重复，我将简写为`_XXX`。

表 4-2. Machine 字段的值

| 常量（`IMAGE_FILE_MACHINE...`） | 值 | 描述 |
| --- | --- | --- |
| `_UNKNOWN` | `0` | 假定内容适用于任何机器类型——仅限非托管 PE 文件。 |
| `_I386` | `0x014c` | Intel 386 或更高版本。对于托管 PE 文件，内容适用于任何机器类型。 |
| `_R3000` | `0x0162` | MIPS 小端——最低有效字节在前。`0x0160` 大端——最高有效字节在前。 |
| `_R4000` | `0x0166` | MIPS 小端。 |
| `_R10000` | `0x0168` | MIPS 小端。 |
| `_WCEMIPSV2` | `0x0169` | 运行 Microsoft Windows CE 2 的 MIPS 小端。 |
| `_ALPHA` | `0x0184` | Alpha AXP。 |
| `_SH3` | `0x01a2` | SH3 小端。 |
| `_SH3DSP` | `0x01a3` | SH3DSP 小端。 |
| `_SH3E` | `0x01a4` | SH3E 小端。 |
| `_SH4` | `0x01a6` | SH4 小端。 |
| `_ARM` | `0x01c0` | ARM 小端。 |
| `_THUMB` | `0x01c2` | 带有 Thumb 解压器的 ARM 处理器。 |
| `_AM33` | `0x01d3` | AM33 处理器。 |
| `_POWERPC` | `0x01F0` | IBM PowerPC 小端。 |
| `_POWERPCFP` | `0x01F1` | 带有浮点单元（FPU）的 IBM PowerPC 小端。 |
| `_IA 64` | `0x0200` | Intel IA64（安腾）。 |
| `_MIPS16` | `0x0266` | MIPS。 |
| `_ALPHA64` | `0x0284` | ALPHA AXP64。 |
| `_AXP64` | `0x0284` | ALPHA AXP64。 |
| `_MIPSFPU` | `0x0366` | 带 FPU 的 MIPS。 |
| `_MIPSFPU16` | `0x0466` | 带 FPU 的 MIPS16。 |
| `_TRICORE` | `0x0520` | Infineon。 |
| `_AMD64` | `0x8664` | AMD X64 和 Intel E64T 架构。 |
| `_M32R` | `0x9041` | M32R 小端。 |

COFF 头部的`Characteristics`字段包含指示 PE/COFF 文件属性的标志。这些标志在`Winnt.h`中定义，如表 4-3 所示。请注意，该表提到了纯 IL 托管 PE 文件；`纯 IL`表示映像文件不包含任何嵌入的本机代码。所有标志名称均以`IMAGE_FILE`开头，为清晰起见，我省略此前缀。

表 4-3. 特征字段值

| 标志 (`IMAGE_FILE…`) | 值 | 描述 |
| --- | --- | --- |
| `_RELOCS_STRIPPED` | 0x0001 | 映像文件专用。此标志表示文件不包含基址重定位，且必须加载到其首选基址。若基址发生冲突，操作系统加载器会报错。对于托管 PE 文件，不应设置此标志。 |
| `_EXECUTABLE_IMAGE` | 0x0002 | 标志指示该文件是映像文件（EXE 或 DLL）。对于托管 PE 文件应设置此标志。若未设置，通常表示链接器错误。 |
| `_LINE_NUMS_STRIPPED` | 0x0004 | COFF 行号已被移除。对于托管 PE 文件应设置此标志，因为它们不使用嵌入 PE 文件本身的调试信息。调试信息保存在随附的程序数据库 (PDB) 文件中。 |

## Characteristics 标志位

| `_LOCAL_SYMS_STRIPPED` | `0x0008` | 本地符号的 COFF 符号表条目已被移除。对于托管 PE 文件应设置此标志，原因同上。 |
| `_AGGRESIVE_WS_TRIM` | `0x0010` | 主动修剪工作集。对于纯 IL 托管 PE 文件不应设置此标志。 |
| `_LARGE_ADDRESS_AWARE` | `0x0020` | 应用程序可处理超过 2GB 范围的地址。对于 1.0 和 1.1 版本的纯 IL 托管 PE 文件不应设置此标志，但 v2.0+ 文件可以设置。 |
| `_BYTES_REVERSED_LO` | `0x0080` | 小端序。对于纯 IL 托管 PE 文件不应设置此标志。 |
| `_32BIT_MACHINE` | `0x0100` | 基于 32 位架构的计算机。当前版本的代码生成器在生成托管 PE 文件时通常设置此标志。但 2.0 及更高版本可以生成 64 位专用映像，这些映像不设置此标志。 |
| `_DEBUG_STRIPPED` | `0x0200` | 调试信息已从映像文件中移除。 |
| `_REMOVABLE_RUN_FROM_SWAP` | `0x0400` | 若映像文件位于可移动介质上，则复制到交换文件并从中运行。对于纯 IL 托管 PE 文件不应设置此标志。 |
| `_NET_RUN_FROM_SWAP` | `0x0800` | 若映像文件位于网络上，则复制到交换文件并从中运行。对于纯 IL 托管 PE 文件不应设置此标志。 |
| `_SYSTEM` | `0x1000` | 映像文件是系统文件（例如设备驱动程序）。对于纯 IL 托管 PE 文件不应设置此标志。 |
| `_DLL` | `0x2000` | 映像文件是 DLL 而非 EXE，不能直接运行。 |
| `_UP_SYSTEM_ONLY` | `0x4000` | 映像文件应仅在单处理器计算机上运行。对于纯 IL 托管 PE 文件不应设置此标志。 |
| `_BYTES_REVERSED_HI` | `0x8000` | 大端序。对于纯 IL 托管 PE 文件不应设置此标志。 |

现有 PE 文件生成器（包括 VC++ 链接器以及所有其他 Microsoft 托管编译器，包括 `ILAsm`）为 EXE 映像文件生成的典型 `Characteristics` 值为 `0x010E (IMAGE_FILE_EXECUTABLE_IMAGE | IMAGE_FILE_LINE_NUMS_STRIPPED | IMAGE_FILE_LOCAL_SYMS_STRIPPED | IMAGE_FILE_32BIT_MACHINE)`。

对于 DLL 映像文件，该值为 `0x210E (IMAGE_FILE_EXECUTABLE_IMAGE | IMAGE_FILE_LINE_NUMS_STRIPPED | IMAGE_FILE_LOCAL_SYMS_STRIPPED | IMAGE_FILE_32BIT_MACHINE | IMAGE_FILE_DLL)`。

在公共语言运行时 2.0 版中，若映像针对 64 位目标平台生成，则 `Characteristics` 值可能不包含 `IMAGE_FILE_32BIT_MACHINE` 标志。

在 CLR 4.0 或更高版本中，`Characteristics` 值通常为 `0x0022`（EXE 映像）或 `0x2022`（DLL 映像）。

### PE 头

PE 头紧随 COFF 头之后，为操作系统加载器提供信息。虽然此头被称为*可选头*，但“可选”仅指对象文件通常不包含它。对于 PE 文件，此头是必需的。

PE 头的大小不固定，取决于头中定义的数据目录数量，并由 COFF 头的 `SizeOfOptionalHeader` 字段指定。PE 头的结构在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_OPTIONAL_HEADER {
    // Standard fields
    WORD    Magic;
    BYTE    MajorLinkerVersion;
    BYTE    MinorLinkerVersion;
    DWORD   SizeOfCode;
    DWORD   SizeOfInitializedData;
    DWORD   SizeOfUninitializedData;
    DWORD   AddressOfEntryPoint;
    DWORD   BaseOfCode;
    DWORD   BaseOfData;
    // NT additional fields
    DWORD   ImageBase;
    DWORD   SectionAlignment;
    DWORD   FileAlignment;
    WORD    MajorOperatingSystemVersion;
    WORD    MinorOperatingSystemVersion;
    WORD    MajorImageVersion;
    WORD    MinorImageVersion;
    WORD    MajorSubsystemVersion;
    WORD    MinorSubsystemVersion;
    DWORD   Win32VersionValue;
    DWORD   SizeOfImage;
    DWORD   SizeOfHeaders;
    DWORD   CheckSum;
    WORD    Subsystem;
    WORD    DllCharacteristics;
    DWORD   SizeOfStackReserve;
    DWORD   SizeOfStackCommit;
    DWORD   SizeOfHeapReserve;
    DWORD   SizeOfHeapCommit;
    DWORD   LoaderFlags;
    DWORD   NumberOfRvaAndSizes;
    IMAGE_DATA_DIRECTORY
       DataDirectory[IMAGE_NUMBEROF_DIRECTORY_ENTRIES];
} IMAGE_OPTIONAL_HEADER32, *PIMAGE_OPTIONAL_HEADER32;
```

表 4-4 描述了 PE 头的字段。

![Table4-4a.jpg](img/Table4-4a.jpg) ![Table4-4b.jpg](img/Table4-4b.jpg) ![Table4-4c.jpg](img/Table4-4c.jpg) ![Table4-4d.jpg](img/Table4-4d.jpg)

## 数据目录表

数据目录表在 32 位 PE 头中起始于偏移量 96，在 64 位 PE 头中起始于偏移量 112。数据目录表中的每个条目包含该特定目录条目所描述的表或字符串的 RVA 和大小；操作系统使用这些信息。数据目录表条目是一个 8 字节结构，在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_DATA_DIRECTORY {
    DWORD   VirtualAddress;
    DWORD   Size;
} IMAGE_DATA_DIRECTORY, *PIMAGE_DATA_DIRECTORY;
```

第一个字段名为 `VirtualAddress`，但实际上不是虚拟地址，而是 RVA。该表中给出的 RVA 不一定指向某个节的开始，包含特定表的节也不一定有特定名称。第二个字段是以字节为单位的大小。

数据目录表中定义了十六个标准数据目录：

- **[0]** 导出表地址与大小：`Export Directory` 表包含四个其他表的信息，这些表保存了描述 PE 文件非托管导出项的数据。在托管编译器中，只有 VC++ 链接器和 `ILAsm` 能够将托管 PE 文件导出的托管方法以非托管导出的形式暴露出来，供非托管调用者使用。详见第 18 章。

- **[1]** 导入表地址与大小：该表包含 PE 文件所使用的非托管导入项的数据。在托管编译器中，只有 VC++ 链接器会大量使用此表，导入嵌入在当前托管 PE 文件中的非托管本机代码所使用的非托管外部函数。其他编译器（包括 IL 汇编器）不会将非托管本机代码嵌入到托管 PE 文件中，因此这些编译器生成的文件中的 `Import` 表只包含一个条目，即 CLR 入口函数的条目。

- **[2]** 资源表地址与大小：该表包含嵌入在 PE 文件中的非托管资源；托管资源不属于此数据。

- **[3]** 异常表地址与大小：该表仅包含非托管异常的信息。

- **[4]** 证书表地址与大小：地址条目指向一个属性证书表（用于文件身份验证），这些证书不会作为映像文件的一部分加载到内存中。因此，该条目的第一个字段是文件指针而非 `RVA`。表中的每个条目包含一个指向相应属性证书的 4 字节文件指针，以及该证书的 4 字节大小。

## 数据目录项

- **[5]** 基址重定位表地址与大小：本章后面会详细讨论基址重定位；请参见“重定位节”。

- **[6]** 调试数据地址与大小：托管 PE 文件不携带嵌入的调试数据；调试数据被输出到 PDB 文件中，因此此数据目录要么全为零，要么指向一个类型为 2（`IMAGE_DEBUG_TYPE_CODEVIEW`）的 30 字节调试目录条目，该条目又指向一个 CodeView 风格的头，其中包含 PDB 文件的路径。IL 汇编器以及 C# 和 VB .NET 编译器会将这些数据输出到 `.text` 节。

- **[7]** 体系结构数据地址与大小：特定于体系结构的数据。对于 `I386`、`IA64` 或 `AMD64` 体系结构，此数据目录未使用（全置为零）。

- **[8]** 全局指针：将要存储到全局指针寄存器中的值的 `RVA`。大小必须设为 0。如果目标体系结构（例如 `I386` 或 `AMD64`）不使用全局指针的概念，则此数据目录全置为零。

- **[9]** TLS 表地址与大小：在托管编译器中，只有 VC++ 链接器和 IL 汇编器能够生成使用线程本地存储数据的代码。

- **[10]** 加载配置表地址与大小：特定于 Windows NT 系列操作系统（例如 `GlobalFlag` 值）的数据。

- **[11]** 绑定导入表地址与大小：该表是一个绑定导入描述符数组，每个描述符描述一个在映像创建时与该映像绑定在一起的 DLL。描述符还带有绑定的时间戳，如果绑定是最新的，操作系统加载器会将这些绑定用作 API 导入的“快捷方式”。否则，加载器会忽略这些绑定，并通过 `Import` 表解析导入的 API。

- **[12]** 导入地址表地址与大小：`Import Address` 表（IAT）被 `Import Directory` 表（数据目录 1）引用。

- **[13]** 延迟导入描述符地址与大小：包含一个由 32 字节 `ImgDelayDescr` 结构组成的数组，每个结构描述一个延迟加载导入。延迟加载导入是指那些被描述为隐式导入但实际上按显式导入（通过调用 `LoadLibrary` API）方式加载的 DLL。延迟加载 DLL 的加载是按需执行的——即在首次调用该 DLL 时执行。这与隐式导入不同，隐式导入会在导入的可执行文件初始化时被急切加载。

- **[14]** 公共语言运行时头地址与大小：CLR 头结构的详细描述见本章后面（请参见“公共语言运行时头”）。

- **[15]** 保留：全置为零。

### 节头

节头表必须紧跟在 PE 头之后。由于文件头中没有一个字段直接指向节表，该表的位置是通过计算文件头总大小再加 1 得到的。

COFF 头的 `NumberOfSections` 字段定义了节头表中条目的数量。节头在表中的索引从 1 开始，节的顺序由链接器定义。各节按照节头表定义的顺序连续排列，起始 RVA 按 PE 头的 `SectionAlignment` 字段值对齐（这一点你已经知道）。

节头是定义在 `Winnt.h` 中的一个 40 字节结构，如下所示：

```
typedef struct _IMAGE_SECTION_HEADER {
    BYTE    Name[8];
    union {
            DWORD   PhysicalAddress;
            DWORD   VirtualSize;
    } Misc;
    DWORD   VirtualAddress;
    DWORD   SizeOfRawData;
    DWORD   PointerToRawData;
    DWORD   PointerToRelocations;
    DWORD   PointerToLinenumbers;
    WORD    NumberOfRelocations;
    WORD    NumberOfLinenumbers;
    DWORD   Characteristics;
} IMAGE_SECTION_HEADER, *PIMAGE_SECTION_HEADER;
```

`IMAGE_SECTION_HEADER` 结构中的字段含义如下：

*   `Name` *(8 字节 ASCII 字符串)*：表示节的名称。节名以点开头（例如 `.reloc`）。如果节名长度正好为 8 个字符，则省略空终止符。如果节名少于 8 个字符，则 `Name` 数组用空字符填充。映像文件中的节名不能超过 8 个字符。但在目标文件中，节名可以更长（想象一个啰嗦的文件生成器产生了一个名为 `.myownsectionnobodyelsecouldevergrok` 的节）。此时，节名被放入字符串表中，而该字段的第一个字节为斜杠字符（`/`），后面跟着一个 ASCII 字符串，表示该节名在字符串表中的相应偏移量的十进制表示。

*   `PhysicalAddress` / `VirtualSize` *(4 字节无符号整数)*：在映像文件中，该字段保存此节中代码或数据的实际（未对齐）字节大小。

*   `VirtualAddress` *(4 字节无符号整数)*：尽管名字如此，该字段保存的是节起始位置的 RVA。

*   `SizeOfRawData` *(4 字节无符号整数)*：在映像文件中，该字段保存磁盘上已初始化数据的字节大小，向上取整为 PE 头中 `FileAlignment` 值的倍数。如果 `SizeOfRawData` 小于 `VirtualSize`，则在内存中布局时，节的剩余部分用空字节填充。

*   `PointerToRawData` *(4 字节无符号整数)*：该字段保存指向节第一页的文件指针。在映像文件中，该值应为 PE 头中 `FileAlignment` 值的倍数。

*   `PointerToRelocations` *(4 字节无符号整数)*：这是一个指向节重定位项起始位置的文件指针。在映像文件中，该字段不使用，应设置为 0。

*   `PointerToLinenumbers` *(4 字节无符号整数)*：该字段保存指向节行号项起始位置的文件指针。在托管 PE 文件中，COFF 行号被去除，该字段必须设置为 0。

*   `NumberOfRelocations` *(2 字节无符号整数)*：在托管映像文件中，该字段应设置为 0。

*   `NumberOfLinenumbers` *(2 字节无符号整数)*：在托管映像文件中，该字段应设置为 0。

*   `Characteristics` *(4 字节无符号整数)*：该字段指定映像文件的特征，包含一组二进制标志，详见表 4-5。

节 `Characteristics` 标志定义在 `Winnt.h` 中。其中一些标志是保留的，另一些仅适用于目标文件。表 4-5 列出了对 PE 文件有效的标志。所有标志的名称都以 `IMAGE_SCN` 开头，像往常一样我会省略它；换句话说，`IMAGE_SCN_SCALE_INDEX` 将写作 `_SCALE_INDEX`。

表 4-5. PE 文件中的节特征标志

| 标志 (`IMAGE_SCN`…) | 值 | 描述 |
| --- | --- | --- |
| `_SCALE_INDEX` | `0x00000001` | TLS 描述符表索引已缩放。 |
| `_CNT_CODE` | `0x00000020` | 节包含可执行代码。在 IL 汇编器生成的 PE 文件中，只有 `.text` 节带有此标志。 |
| `_CNT_INITIALIZED_DATA` | `0x00000040` | 节包含已初始化数据。 |
| `_CNT_UNINITIALIZED_DATA` | `0x00000080` | 节包含未初始化数据。 |
| `_LNK_INFO` | `0x00000200` | 节包含注释或其他类型的辅助信息。 |
| `_NO_DEFER_SPEC_EXC` | `0x00004000` | 重置此节在转换旁路缓冲区（TLB）条目中的推测异常处理位。 |
| `_LNK_NRELOC_OVFL` | `0x01000000` | 节包含扩展重定位。 |
| `_MEM_DISCARDABLE` | `0x02000000` | 节可根据需要丢弃。 |
| `_MEM_NOT_CACHED` | `0x04000000` | 节不可缓存。 |
| `_MEM_NOT_PAGED` | `0x08000000` | 节不可分页。 |
| `_MEM_SHARED` | `0x10000000` | 节可在内存中共享。 |
| `_MEM_EXECUTE` | `0x20000000` | 节可作为代码执行。在 IL 汇编器生成的 PE 文件中，只有 `.text` 节带有此标志。 |
| `_MEM_READ` | `0x40000000` | 节可读。 |
| `_MEM_WRITE` | `0x80000000` | 节可写。在 IL 汇编器生成的 PE 文件中，只有 `.sdata` 和 `.tls` 节带有此标志。 |

以下标志不允许出现在托管文件的节中：`IMAGE_SCN_SCALE_INDEX`、`IMAGE_SCN_NO_DEFER_SPEC_EXC`、`IMAGE_SCN_LNK_NRELOC_OVFL` 和 `IMAGE_SCN_MEM_SHARED`。

IL 汇编器在 PE 文件中生成以下节：

*   `.text`：只读节，包含公共语言运行时头、元数据、IL 代码、托管异常处理信息和托管资源。
*   `.sdata`：读写节，包含数据。
*   `.reloc`：只读节，包含重定位信息。
*   `.rsrc`：只读节，包含非托管资源。
*   `.tls`：读写节，包含线程局部存储数据。

## 公共语言运行时头

PE 头的第 15 个目录项包含映像文件中运行时头的 RVA 和大小。运行时头包含了所有运行时特定的数据项及其他信息，应位于映像文件的只读节中。IL 汇编器将公共语言运行时头放在 `.text` 节中。

### 头结构

公共语言运行时头定义在 `CorHdr.h` 中（该头文件作为 Microsoft .NET Framework SDK 的一部分分发），如下所示：

```c
typedef struct IMAGE_COR20_HEADER
{
    ULONG                   cb;
    USHORT                  MajorRuntimeVersion;
    USHORT                  MinorRuntimeVersion;
    // 符号表和启动信息
    IMAGE_DATA_DIRECTORY    MetaData;
    ULONG                   Flags;
    union {
        DWORD               EntryPointToken;
        DWORD               EntryPointRVA;
    };

// 绑定信息
    IMAGE_DATA_DIRECTORY    Resources;
    IMAGE_DATA_DIRECTORY    StrongNameSignature;

// 常规修复与绑定信息
    IMAGE_DATA_DIRECTORY    CodeManagerTable;
    IMAGE_DATA_DIRECTORY    VTableFixups;
    IMAGE_DATA_DIRECTORY    ExportAddressTableJumps;

    IMAGE_DATA_DIRECTORY    ManagedNativeHeader;
} IMAGE_COR20_HEADER;
```

表 4-6 对该头的字段进行了详细说明。

表 4-6. 公共语言运行时头字段

## `Flags` 字段

公共语言运行时标头的 `Flags` 字段包含以下位标志的组合：

*   `COMIMAGE_FLAGS_ILONLY (0x00000001)`：映像文件仅包含 IL 代码，除了启动存根（仅执行间接跳转到 CLR 入口点）外，没有嵌入的本机非托管代码。支持公共语言运行时的操作系统（如 Windows XP 及更高版本）会忽略启动存根并自动调用 CLR，因此实际上该文件可视为纯 IL。但是，在 Windows XP 及更高版本下运行时，设置此标志可能导致某些问题。如果设置了此标志，Windows XP 及更高版本的操作系统加载器不仅会忽略启动存根，还会忽略 `.reloc` 节，而此节此时包含针对 CLR 入口点的单个重定位（或在 IA64 特定映像中包含一对重定位）。然而，`.reloc` 节可能包含 `.tls` 节起始和结束的重定位，以及所谓的“数据上的数据”（即指向其他数据常量的数据常量）的重定位。现有的托管编译器中，只有 VC++ 和 IL 汇编器能够生成这些项。v7.0 和 v7.1 的 VC++（对应 CLR 1.0 和 1.1 版本）从不设置此标志，因为其生成的映像文件从来不是纯 IL。在 v2.0 中这种情况发生了变化，目前只有 VC++ 和 IL 汇编器能够生成可能需要在 `.reloc` 节中添加额外重定位的纯 IL 映像文件。为解决此问题，如果发出了基于 TLS 的数据或数据上的数据，IL 汇编器会清除此标志；如果目标平台是 32 位，则改为设置 `COMIMAGE_FLAGS_32BITREQUIRED` 标志。
*   `COMIMAGE_FLAGS_32BITREQUIRED (0x00000002)`：映像文件只能加载到 32 位进程中。当 PE 文件中嵌入本机非托管代码，或者 `.reloc` 节包含额外重定位时，单独设置此标志；当可执行文件不包含额外重定位，但在某些方面特定于 32 位（例如调用了特定于 32 位的非托管 API，或使用 4 字节整数存储指针）时，则与 `_ILONLY` 组合设置。
*   `COMIMAGE_FLAGS_IL_LIBRARY (0x00000004)`：此标志已过时，不应设置。设置它（IL 汇编器允许通过 `.corflags` 指令这样做）将导致模块无法加载。
*   `COMIMAGE_FLAGS_STRONGNAMESIGNED (0x00000008)`：映像文件使用`强名称签名`保护。`强名称签名`包括公钥和签名哈希，与程序集名称、版本号和区域设置信息共同构成程序集标识的一部分。当对映像文件应用强名称签名过程时设置此标志。包括 ILAsm 在内的任何编译器都不能显式设置此标志。
*   `COMIMAGE_FLAGS_NATIVE_ENTRYPOINT (0x00000010)`：可执行文件的入口点是一个非托管方法。CLR 标头的 `EntryPointToken`/`EntryPointRVA` 字段包含此本机方法的 RVA。此标志在 CLR 2.0 版本中引入。
*   `COMIMAGE_FLAGS_TRACKDEBUGDATA (0x00010000)`：CLR 加载器和 JIT 编译器需要跟踪方法的相关调试信息。此标志未使用。
*   `COMIMAGE_FLAGS_32BITPREFERRED (0x00002000)`：映像文件可以加载到任何进程中，但优先加载到 32 位进程中。此标志只能与 `COMIMAGE_FLAGS_32BITREQUIRED` 标志一起设置。设置后，这两个标志表示映像是平台中立的，但在可能的情况下优先以 32 位加载。此标志在 CLR v4.0 中引入。

## `EntryPointToken` 字段

公共语言运行时标头的 `EntryPointToken` 字段包含一个方法定义（`MethodDef`）或文件引用（`File`）的标记（元数据标识符）。`MethodDef` 标记将模块（托管 PE 文件）中定义的方法标识为入口点方法。`File` 标记仅用于一种情况：在多模块程序集的主模块的运行时标头中，入口点方法定义在此程序集的另一个模块（由文件引用标识）中。此时，文件引用所标识的模块必须在其运行时标头的 `EntryPointToken` 字段中包含相应的 `MethodDef` 标记。

在可运行的 `executable`（EXE 文件）中必须指定 `EntryPointToken`。例如，如果源代码未定义入口点，IL 汇编器甚至不会尝试生成 EXE 文件。CLR 加载器对入口点方法的签名施加了限制：该方法必须返回有符号或无符号的 4 字节整数或者 `void`，并且最多只有一个类型为 `string` 或 `string[]`（字符串向量）的参数。

对于不可运行的 `executable`（DLL 文件），情况则有所不同。纯 IL 的 DLL 不需要定义入口点方法，其运行时标头中的 `EntryPointToken` 字段应设置为 0。

混合代码 DLL——包含 IL 和嵌入的非托管代码的 DLL——由 VC++ 编译器和链接器生成，在 DLL 被调用时必须立即运行非托管本机函数 `DllMain`，以便执行 DLL 的非托管本机组件的必要初始化。此非托管函数的签名必须如下：

```c
int DllMain(HINSTANCE, DWORD, void *);
```

为了对托管代码和运行时可见，函数 `DllMain` 必须声明为嵌入本机方法的平台调用（本地 `P/Invoke`，在圈内也称为 IJW——It Just Works）。有关托管和非托管代码互操作的详细信息，请参见第 18 章。

从 2.0 版本开始，可以在不使用本地平台调用的情况下指定非托管入口点方法。在这种情况下，通过设置 `COMIMAGE_FLAGS_NATIVE_ENTRYPOINT` 标志来指示，字段 `EntryPointRVA`（`EntryPointToken` 的别名）包含本机入口点方法的 RVA。

公共语言运行时标头的 `EntryPointToken`/`EntryPointRVA` 字段所引用的方法与 PE 标头的 `AddressOfEntryPoint` 字段指向的函数无关。`AddressOfEntryPoint` 始终指向运行时调用存根，该存根对运行时不可见，不在元数据中反映，因此不能有标记。

## `VTableFixups` 字段

# CLR 标头的 `VTableFixups` 字段

CLR 标头的 `VTableFixups` 字段是一个数据目录，包含映像文件虚表修正表的 `RVA` 和大小。托管和非托管方法使用不同的数据格式，因此当非托管代码必须调用托管方法时，公共语言运行时会为其创建一个封送处理 thunk，执行数据转换，并将该 thunk 的地址放入相应的地址表中。如果托管方法从当前托管 PE 文件中嵌入的非托管代码调用，则 thunk 地址进入文件的虚表。如果托管方法作为非托管方法导出，并在托管 PE 文件外部被使用，则相应虚表项的地址也必须进入导出地址表。在加载时（以及在磁盘映像文件中），该虚表的项包含相应的方法标记。

这些虚表修正项包含了运行时创建 thunk 所需的初始化信息。虚表修正项在 `CorHdr.h` 中定义如下：

```c
typedef struct _IMAGE_COR_VTABLEFIXUP {
    ULONG       RVA;
    USHORT      Count;
    USHORT      Type;
} IMAGE_COR_VTABLEFIXUP;
```

在此定义中，`RVA` 指向包含方法 token 的虚函数表槽位的位置。`Count` 指定该槽位中的条目数量，例如，当同一方法存在多个相互覆盖的实现时，该值可以为 1 或更大。`Type` 是以下标志的组合，用于向运行时提供关于该槽位及其处理方式的信息：

*   `COR_VTABLE_32BIT (0x01)`：每个条目宽度为 32 位。
*   `COR_VTABLE_64BIT (0x02)`：每个条目宽度为 64 位。
*   `COR_VTABLE_FROM_UNMANAGED (0x04)`：公共语言运行时创建的 thunk 必须在托管代码和非托管代码之间提供数据封送处理。
*   `COR_VTABLE_FROM_UNMANAGED_RETAIN_APPDOMAIN (0x08)`：公共语言运行时创建的 thunk 必须在托管代码和非托管代码之间提供数据封送处理。应选择当前应用程序域来调度调用。
*   `COR_VTABLE_CALL_MOST_DERIVED (0x10)`：此标志当前未使用。

显然，前两个标志是互斥的。虚函数表的各个槽位必须紧挨着排列——也就是说，虚函数表必须是连续的内存区域。

虚函数表位于读/写节中，因为它在映像被加载到内存后需要被修正。相比之下，非托管映像中的虚函数表位于只读节中。

在现有的托管编译器中，只有 VC++ 和 IL 汇编器能够定义虚函数表及其修正项。

## StrongNameSignature 字段

公共语言运行时头的 `StrongNameSignature` 字段包含强名称哈希的 `RVA` 和大小，运行时使用该哈希来验证映像文件的真实性。映像文件创建后，使用其生产者提供的私钥加密密钥进行哈希计算，得到的哈希二进制块被写入映像文件内预先分配的空间。

如果之后映像文件中的任何一个字节被修改，真实性检查将失败，该映像文件将无法加载。强名称签名在往返处理过程中无法保留；如果使用 IL 反汇编器对强名称模块进行反汇编，然后再重新汇编，该模块必须再次使用强名称签名。

IL 汇编器将强名称签名放置在映像文件的 `.text` 节中。

## 重定位节

映像文件的 `.reloc` 节包含 `Fixup` 表，该表保存了映像文件中所有修正项的条目。`.reloc` 节的 `RVA` 和大小由 PE 头的基址重定位表目录定义。`Fixup` 表由多个修正块组成，每个块保存一个 4KB 页面的修正项。块按 4 字节对齐。

每个修正项描述映像文件内某个特定地址的位置，以及 OS 加载器在将映像文件加载到内存时应如何修改该地址。

每个修正块以两个 4 字节无符号整数开始：包含待修正地址的页面的 `RVA`，以及该块的大小。紧接着是该页面的修正项条目。每个条目宽为 16 位，其中高 4 位包含所需重定位的类型，其余 12 位包含待重定位地址在页面内的偏移量。

为了重定位一个地址，OS 加载器计算首选基址（PE 头的 `ImageBase` 字段）与映像文件实际加载到的基址之间的差值（`delta`）。然后根据重定位类型将该 `delta` 应用于地址。如果映像文件加载在其首选地址上，则无需应用任何修正。

`Winnt.h` 中定义了以下重定位类型：

*   `IMAGE_REL_BASED_ABSOLUTE (0)`：此类型在映像文件中没有意义，跳过该修正项。
*   `IMAGE_REL_BASED_HIGH (1)`：将 `delta` 的高 16 位加到偏移量处的 16 位字段上。此处的 16 位字段是被重定位的 32 位地址的高半部分。
*   `IMAGE_REL_BASED_LOW (2)`：将 `delta` 的低 16 位加到偏移量处的 16 位字段上。此处的 16 位字段是被重定位的 32 位地址的低半部分。
*   `IMAGE_REL_BASED_HIGHLOW (3)`：将 `delta` 加到偏移量处的 32 位地址上。此类型的重定位等同于 `IMAGE_REL_BASED_LOW` 和 `IMAGE_REL_BASED_HIGH` 组合，是 32 位地址重定位的首选类型。
*   `IMAGE_REL_BASED_HIGHADJ (4)`：将 `delta` 的高 16 位加到偏移量处的 16 位字段上。此处的 16 位字段是被重定位的 32 位地址的高部分。地址的低 16 位存储在此重定位项后面的 16 位字中。此类型的修正项占用两个槽位。
*   `IMAGE_REL_BASED_MIPS_JMPADDR (5)`：修正项应用于 MIPS `jump` 指令。
*   `IMAGE_REL_BASED_SECTION (6)`：保留。
*   `IMAGE_REL_BASED_REL32 (7)`：保留。
*   `IMAGE_REL_BASED_MIPS_JMPADDR16 (9)`：修正项应用于 MIPS16 `jump` 函数。
*   `IMAGE_REL_BASED_IA64_IMM64 (9)`：此类型与 `IMAGE_REL_BASED_MIPS_JMPADDR16` 相同。
*   `IMAGE_REL_BASED_DIR64 (10)`：将 `delta` 加到偏移量处的 64 位字段上。
*   `IMAGE_REL_BASED_HIGH3ADJ (11)`：修正项将 `delta` 的高 16 位加到偏移量处的 16 位字段上。该 16 位字段是 48 位地址的高三分之一部分。地址的低 32 位存储在此重定位项后面的 32 位双字中。此类型的修正项占用三个槽位。

在 32 位可执行文件中，现有托管编译器发出的唯一修正类型是 `IMAGE_REL_BASED_HIGHLOW`。在 64 位可执行文件中，则是 `IMAGE_REL_BASED_DIR64`。

通常情况下，32 位纯 IL PE 文件在 `.reloc` 节中只包含一个修正项。这是为了公共语言运行时启动存根（纯 IL 映像文件中唯一的本机代码段）。此修正项用于映像文件的 IAT（导入地址表），其中包含单个条目：CLR 入口点。

64 位纯 IL PE 文件在 X64 架构上包含一个修正项，在 Itanium 架构上包含两个修正项（还需要为全局指针增加一个修正项）。

Windows XP 或更高版本作为识别公共语言运行时的操作系统，既不需要运行时启动存根也不需要 IAT 来调用运行时。因此，如果公共语言运行时头标志指示映像文件仅为 IL（`COMIMAGE_FLAGS_ILONLY`），操作系统将完全忽略 `.reloc` 节。

这一优化对某些由 IL 汇编器生成的映像文件开了一个恶劣的玩笑：IL 汇编器生成纯 IL 映像文件，但如果任何数据位于线程本地存储中，或者定义了“数据上的数据”，则需要执行重定位。为了使这些重定位在 Windows XP 下加载映像文件时得到执行，IL 汇编器被迫采取欺骗手段，将公共语言运行时头标志设置为好像映像文件包含嵌入的本机代码一样（对于 32 位目标平台设置为 `COMIMAGE_FLAGS_32BITREQUIRED`，对于 64 位目标平台则不设置任何标志）。

其他编译器没有这些问题。生成纯 IL 映像文件的编译器（例如 Visual C# 和 Visual Basic .NET）不定义基于 TLS 的数据或“数据上的数据”。

由于 VC++ 编译器和链接器可以生成混合代码映像文件，这些映像文件的 `.reloc` 节可以包含任意数量的重定位。但混合代码映像文件从不携带仅 IL 的公共语言运行时头标志，因此它们的重定位总是会被执行。

## `.text` 节

PE 文件的 `.text` 节是只读节。在托管 PE 文件中，它包含元数据表、IL 代码、`Import` 表、公共语言运行时标头，以及 CLR 的非托管启动存根。在 IL 汇编器生成的映像文件中，此节还包含托管资源、强名称签名哈希、调试数据和非托管导出存根。

图 4-3 总结了 IL 汇编器生成的映像文件中 `.text` 节的一般结构。

![9781430267614_Fig04-03.jpg](img/9781430267614_Fig04-03.jpg)

图 4-3. IL 汇编器生成的 `.text` 节结构

IL 汇编器按特定顺序将数据发送到 `.text` 节。当 IL 汇编器启动并初始化 PE 文件生成器时，会在 `.text` 节中为 `Import Address` 表（其中只有一个条目，用于 CLR 的入口点）以及本章前面描述的 CLR 标头分配空间。

当 IL 汇编器解析源代码并在内存中构建元数据和 IL 结构时，`.text` 节暂时不会有数据写入；直到解析完成并且 IL 汇编器准备好发出 PE 文件时，才会向其中写入数据。

然后，如果 IL 汇编器收到指令（通过在 `.assembly` 指令中指定公钥；详见第 6 章），它会在 `.text` 节中为强名称签名分配足够的空间。强名称签名是使用程序集发布者的私钥加密的主模块哈希值。签名本身会在之后作为生成主模块的最后一步写入已分配的空间中。

接下来是方法体的处理，包括方法头、IL 代码和托管异常处理表（详见第 10 章）。

方法体写入之后，如果你要求生成包含调试数据的 PDB 文件，IL 汇编器会写入调试目录项和包含 PDB 文件路径的 CodeView 风格头。

然后，此时已完全定义的元数据会被写入 `.text` 节，随后是托管资源（如果有）。下一章详细描述元数据的格式，本章后面的“资源”一节讨论托管资源。

元数据和托管资源之后，会为那些作为非托管导出暴露的托管方法写入非托管导出存根。第 18 章描述了将托管方法导出给非托管客户端的内容。

下一个写入 `.text` 节的项（如果存在）是本章前面讲过的 v-table 修正表（`VTFixup` 表）。

最后一个写入 `.text` 节的项是 CLR 的非托管启动存根，其 RVA 被赋值给 PE 标头的 `AddressOfEntryPoint` 字段。

### 数据节

IL 汇编器生成的映像文件中的数据节（`.sdata`）是读/写节。它包含数据常量、前一节“V-Table”中描述的 v-table、非托管导出表，以及线程局部存储目录结构。声明为线程特定的数据位于另一个节 `.tls` 中。

#### 数据常量

*数据常量*这个术语可能有点误导。由于位于读/写节中，数据常量确实可以被覆盖，因此从技术上讲很难称之为*常量*。然而，该术语指的是数据的用途而非数据的本质。数据常量表示静态字段的映射，通常包含用于初始化被映射字段的数据。（第 1 章描述了这种字段映射的特殊性。）

字段映射是一种方便的方式，可以用 ANSI 字符串、二进制大对象或结构体来初始化任意静态字段。另一种初始化静态字段的方法——就公共语言运行时而言更正统的方式——是通过在类构造函数中显式执行代码来实现，如第 9 章所述。但这种替代方式要繁琐得多，因此托管编译器求助于字段映射进行初始化也是情有可原的。VC++ 编译器映射所有全局字段，无论它们是否会被初始化。

将静态字段映射到数据有其注意事项。映射到数据节的字段，一方面脱离了运行时控制机制（如类型控制和垃圾回收）的作用范围，另一方面却完全暴露给不受限制的访问和修改。这导致加载器会阻止某些字段类型被映射；被映射字段的类型不能包含对对象、向量、数组或任何非公共子结构的引用。如果使用类构造函数进行静态字段初始化，则不会出现此类问题。从哲学上讲，这很自然：纵观人类历史，偏离正统的做法，无论多么诱人，总会带来一些令人不快的复杂情况。

### V-Table

纯托管模块中的 v-table 用于将托管方法暴露给非托管代码使用，它由多个条目组成，每个条目包含一个或多个槽位。v-table 的条目和槽位由前面“VTableFixups 字段”一节中讨论的 v-table 修正来定义。每个修正指定每个条目中的槽位数量及宽度（4 或 8 字节）。v-table 中的每个槽位包含对应方法的元数据标记，在执行时会被替换为方法本身的地址或提供非托管入口点的封送 thunk 的地址。由于这些修正是在执行时进行的，托管 PE 文件的 v-table 必须位于读/写节中。IL 汇编器将 v-table 放入 `.sdata` 节，这与位于 `.text` 节的 `VTFixup` 表不同。

非托管映像文件的 v-table 在链接时完全定义，只需要操作系统加载器执行基址重定位修正。由于在执行时不会对 v-table 进行任何更改（例如在托管映像中将方法标记替换为地址），非托管映像文件将其 v-table 放在只读节中。

#### 非托管导出表

非托管映像文件中的非托管导出表占据一个名为 `.edata` 的单独节。在 IL 汇编器生成的映像文件中，非托管导出表与其引用的 v-table 一起位于 `.sdata` 节。

非托管导出表包含有关非托管映像文件可以通过动态链接访问的方法的信息。非托管导出表并非单个表，而是由五个连续的表组成：`Export Directory` 表、`Export Address` 表、`Name Pointer` 表、`Ordinal` 表和 `Export Name` 表。图 4-4 显示了模块 `YDD.DLL` 的导出表之间的关系，该模块导出函数 `Yabba`、`Dabba` 和 `Doo`。

![9781430267614_Fig04-04.jpg](img/9781430267614_Fig04-04.jpg)

图 4-4. 非托管导出表的结构

非托管导出信息以 `Export Directory` 表开始，该表描述了其余导出信息。它只有一个元素，包含其他导出表的位置和大小。`Export Directory` 表唯一行的结构在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_EXPORT_DIRECTORY {
    DWORD   Characteristics;
    DWORD   TimeDateStamp;
    WORD    MajorVersion;
    WORD    MinorVersion;
    DWORD   Name;
    DWORD   Base;
    DWORD   NumberOfFunctions;
    DWORD   NumberOfNames;
    DWORD   AddressOfFunctions;
    DWORD   AddressOfNames;
    DWORD   AddressOfNameOrdinals;
} IMAGE_EXPORT_DIRECTORY, *PIMAGE_EXPORT_DIRECTORY;
```

简而言之，`IMAGE_EXPORT_DIRECTORY` 的字段含义如下：

*   `Characteristics`：保留。此字段应设置为 0。

*   `TimeDateStamp`：导出数据生成的时间与日期。

*   `MajorVersion`：主版本号。此字段与 `MinorVersion` 字段仅供信息参考；IL 汇编器不会设置它们。

*   `MinorVersion`：次版本号。

*   `Name`：包含导出模块名称的 ASCII 字符串的 RVA。

*   `Base`：序号基数（通常为 1）。这是映像文件中导出的起始序号。

*   `NumberOfFunctions`：`导出地址`表中的条目数。

*   `NumberOfNames`：`导出名称`表中的条目数。

*   `AddressOfFunctions`：`导出地址`表的 RVA。

*   `AddressOfNames`：`导出名称`表的 RVA。

*   `AddressOfNameOrdinals`：`名称指针`表的 RVA。

`导出地址`表包含导出入口点的 RVA。某个入口点的导出序号定义为其在 `导出地址` 表中的零基索引加上序号基数（即 `IMAGE_EXPORT_DIRECTORY` 结构的 `Base` 字段的值）。

在托管文件中，`导出地址` 表包含的不是导出入口点（方法）本身的 RVA，而是提供对这些入口点访问权限的非托管导出存根的 RVA。（参见本章前面的“文本节”。）导出存根又包含对相应 v-table 槽位的引用。

`导出地址` 表中的 RVA 可以是 *转发器 RVA*，用于标识重新导出的入口点——即此模块从另一模块导入并将其作为自己的入口点导出的条目。在这种情况下，RVA 指向包含导入名称的 ASCII 字符串。导入名称可以是 DLL 名称与导入条目的名称（`SomeDLL.someFunc`），也可以是 DLL 名称与此 DLL 中导入条目的序号（`SomeDLL.#12`）。

IL 汇编器不允许重新导出，因此由此编译器生成的映像文件的 `导出地址` 表中的条目始终表示非托管导出存根的 RVA。

`导出名称` 表包含以零结尾的 ASCII 字符串，表示模块导出的方法的导出名称。严格来说，`导出名称` 表不是一个表，而是一个由零结尾字符串组成的序列。`导出名称` 表中的导出名称按字母顺序排序，以便按名称对入口点进行二分查找。导出名称可能与模块中声明的方法名称不同。如果某个导出方法仅按序号导出，则它可能根本没有导出名称。此时，其序号不会包含在 `序号` 表中。IL 汇编器不允许未命名导出。

`名称指针` 表包含来自 `导出名称` 表的导出名称的 RVA。

`序号` 表包含指向 `导出地址` 表的 2 字节索引。`名称指针` 表和 `序号` 表形成两个并行的数组，并作为一个中间查找表运行，重新排列条目使其按名称的字典顺序排列。当需要通过名称标识某个条目时，会在 `名称指针` 表中进行二分查找；如果找到目标条目与 `名称指针` 表中地址 N 处的名称匹配，则从 `序号` 表的第 N 个元素中获取该条目的序号。通过此序号，从 `导出地址` 表中检索条目的地址。

第 18 章详细介绍了非托管导出信息以及将托管方法公开为非托管导出的细节。

## 线程局部存储

ILAsm 和 VC++ 允许你定义属于线程局部存储的数据常量，并将静态字段映射到这些数据常量。TLS 是一种特殊的存储类，其中的数据对象不是栈变量，但对每个单独的线程而言仍然是局部的。因此，每个线程可以为此类变量维护不同的值。

TLS 数据在 TLS 目录中描述，IL 汇编器将其放在 `.sdata` 节中。32 位映像文件的 TLS 目录结构在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_TLS_DIRECTORY32 {
    ULONG   StartAddressOfRawData;
    ULONG   EndAddressOfRawData;
    ULONG   AddressOfIndex;
    ULONG   AddressOfCallBacks;
    ULONG   SizeOfZeroFill;
    ULONG   Characteristics;
} IMAGE_TLS_DIRECTORY32;
```

64 位映像（`IMAGE_TLS_DIRECTORY64`）的 TLS 目录结构类似，只是前四个字段是 8 字节无符号整数（`ULONGLONG`）而非 4 字节无符号整数（`ULONG`）。此结构的字段含义如下：

*   `StartAddressOfRawData`：TLS 数据常量的起始虚拟地址（不是 RVA）。TLS 数据常量加上未初始化的 TLS 数据共同构成 `TLS 模板`。操作系统每次创建线程时都会复制一份 TLS 模板，从而为每个线程提供其“私有的”数据常量和字段映射。

*   `EndAddressOfRawData`：TLS 数据常量的结束 VA。剩余的 TLS 数据（如果有）将填充为零。IL 汇编器不允许未初始化的 TLS 数据，假定 TLS 数据常量代表整个 TLS 模板，因此没有剩余部分需要零填充。

*   `AddressOfIndex`：4 字节 TLS 索引的 VA，位于普通数据节中。IL 汇编器将 TLS 索引放在 `.sdata` 节中，紧跟在 TLS 目录结构和回调函数指针数组终止符之后。

*   `AddressOfCallBacks`：以 null 结尾的 TLS 回调函数指针数组的 VA。该数组以 null 结尾，因此此字段永远不会为 null；如果未指定回调函数，则指向一个全零的指针。IL 汇编器不支持 TLS 回调函数，因此 TLS 回调函数指针的整个数组仅包含一个 null 终止符。该 null 终止符紧跟在 `.sdata` 节中的 TLS 目录结构之后。

*   `SizeOfZeroFill`：TLS 模板中未初始化部分的大小，在复制 TLS 模板时填充为零。IL 汇编器将此字段设置为 0。

*   `Characteristics`：保留。此字段应设置为 0。

`StartAddressOfRawData`、`EndAddressOfRawData`、`AddressOfIndex` 和 `AddressOfCallBacks` 字段保存的是 VA 而非 RVA，因此你需要在 `.reloc` 节中为它们定义基址重定位。

TLS 目录结构的 RVA 和大小存储在 PE 头部的第 10 个数据目录（TLS）中。构成 TLS 模板的 TLS 数据常量位于映像文件的 `.tls` 节中。

## 资源

你可以在托管 PE 文件中嵌入两种不同类型的资源：特定于平台的非托管资源和特定于 CLR 的托管资源。这两种资源毫无共同之处，它们位于托管映像文件的不同节中，并由不同的 API 集访问。

### 非托管资源

非托管资源位于映像文件的 `.rsrc` 节中。嵌入的非托管资源的起始 RVA 和大小在 PE 头部的 `Resource` 数据目录中表示。

非托管资源按类型、名称和语言进行索引，并按此顺序以二进制方式排序。一组 `Resource` 目录表表示了这种索引方式：每个目录表后跟一个目录项数组，其中包含对应层级（类型、名称或语言层级）的整数引用编号（ID）或名称，以及下一级目录表或数据描述（树的叶节点）的地址。由于使用了三种索引特征，最多分析三个目录表即可访问到任何数据描述。

当访问到数据描述时，其类型、名称和语言已由搜索算法到达该数据描述所经过的路径确定。

`.rsrc` 节具有以下结构：

*   资源目录表与目录项：如前所述。

*   资源目录字符串：表示目录项所寻址的字符串数据的 Unicode（UTF-16）字符串。这些字符串按 2 字节对齐。每个字符串前有一个 2 字节无符号整数，表示字符串的长度（以 2 字节字符为单位）。

*   资源数据描述：由目录项寻址的一组记录，包含实际资源数据的大小和位置。

*   资源数据：原始的未分隔资源数据，由单个资源数据组成，其地址和大小由数据描述记录定义。

`Resource` 目录表结构在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_RESOURCE_DIRECTORY {
    DWORD   Characteristics;
    DWORD   TimeDateStamp;
    WORD    MajorVersion;
    WORD    MinorVersion;
    WORD    NumberOfNamedEntries;
    WORD    NumberOfIdEntries;
} IMAGE_RESOURCE_DIRECTORY, *PIMAGE_RESOURCE_DIRECTORY;
```

根据前文关于非托管资源结构和 `Resource` 目录表的讨论，这些字段的作用应当显而易见。`Characteristics` 字段可能是个例外，该字段是保留字段，应设为 0。

名称项（使用字符串标识类型、名称或语言）紧接在 `Resource` 目录表之后。之后存储的是 ID 项。

`Resource` 目录项（名称项或 ID 项）是一个 8 字节的结构，由两个 4 字节无符号整数组成，在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_RESOURCE_DIRECTORY_ENTRY {
    union {
        struct {
            DWORD NameOffset:31;
            DWORD NameIsString:1;
        };
        DWORD   Name;
        WORD    Id;
    };
    union {
        DWORD   OffsetToData;
        struct {
            DWORD   OffsetToDirectory:31;
            DWORD   DataIsDirectory:1;
        };
    };
} IMAGE_RESOURCE_DIRECTORY_ENTRY,
   *PIMAGE_RESOURCE_DIRECTORY_ENTRY;
```

如果第一个 4 字节分量的最高位被设置，则该条目是名称项，其余 31 位表示名称字符串的偏移量；否则该条目是 ID 项，其低 16 位保存 ID 值。

如果第二个 4 字节分量的最高位被设置，则偏移量由其余 31 位表示的项是一个下一级的 `Resource` 目录表；否则它是一个 `Resource` 数据描述。

`Resource` 数据描述是一个 16 字节的结构，在 `Winnt.h` 中定义如下：

```c
typedef struct _IMAGE_RESOURCE_DATA_ENTRY {
    DWORD   OffsetToData;
    DWORD   Size;
    DWORD   CodePage;
    DWORD   Reserved;
} IMAGE_RESOURCE_DATA_ENTRY,
   *PIMAGE_RESOURCE_DATA_ENTRY;
```

字段 `OffsetToData` 和 `Size` 描述了构成单个资源的各个资源数据块。`OffsetToData` 是相对于资源目录起始位置的偏移量。`CodePage` 是用于解码资源数据中码点值的代码页 ID，通常为 Unicode 代码页。最后，`Reserved` 字段是保留字段，必须设为 0。

### 托管资源

托管资源是特定于 CLR 的资源，它们存储在映像文件的 `.mresource` 节中。托管资源的起始 RVA 和大小在 PE 头部的 `ComDescriptor` 数据目录（也称为 CLR 头部）中指定。CLR 头部本身包含一个指向托管资源表的指针。

托管资源表是一个简单的数组，包含映像中每个托管资源的条目。每个条目包含资源的名称（作为 UTF-8 字符串）和资源数据的偏移量。资源名称遵循特定的命名约定，通常包括命名空间和类型名。

要访问托管资源，可以使用 `System.Reflection.Assembly` 类的 `GetManifestResourceStream` 方法，该方法接受资源名称并返回一个 `Stream` 对象。

# IL 汇编器与反汇编器

`IL 汇编器` 会创建 `.rsrc` 节，并在命令行选项中指定了相应的 `.res` 文件时，将来自该文件的非托管资源嵌入其中。汇编器每个模块只能嵌入一个非托管资源文件。

当 `IL 反汇编器` 分析一个托管 PE 文件并发现 `.rsrc` 节时，它会从该节中读取数据及其结构，并生成包含 PE 文件中所有嵌入的非托管资源的 `.res` 文件。

## 托管资源

`CLR 头` 中的 `Resources` 字段包含托管资源在 PE 文件中嵌入的 RVA 和大小。该字段与 `PE 头` 中的 `Resource` 目录无关，后者指定的是平台相关的非托管资源的 RVA 和大小。

在 `IL 汇编器` 创建的 PE 文件中，非托管资源位于映像文件的 `.rsrc` 节，而托管资源则位于 `.text` 节，与元数据、IL 代码等放在一起。托管资源连续存储在 `.text` 节中。元数据携带 `ManifestResource` 记录，每个托管资源对应一条，包含托管资源的名称以及资源起始位置相对于 `CLR 头` 中 `Resources` 字段指定的起始 RVA 的偏移量。在此偏移处，一个 4 字节无符号整数指示资源的字节长度。紧跟着的是资源本身。

当 `IL 反汇编器` 处理一个托管映像文件并发现内嵌的托管资源时，它会将每个资源写入一个单独的文件，文件名根据资源名称命名。

当 `IL 汇编器` 创建 PE 文件时，它会根据资源名称从源文件中读入所有定义为内嵌的托管资源，并将其写入 `.text` 节，每个资源前面都带有其指定长度。

作为练习，我建议你用 `IL 反汇编器` 打开任意一个托管可执行文件（例如某个简单的示例），然后选择 `View/Headers` 菜单项。你将看到所有头及其字段的“实时”信息。

## 总结

在讨论了托管映像文件的结构以及 `IL 汇编器` 生成这些文件的方式之后，我将总结 `IL 汇编器` 创建托管 PE 文件所采取的步骤。PE 文件的创建分为四个阶段。

### 阶段 1：初始化

1. 初始化内部缓冲区。

2. 在内存中创建一个空的 `PE 文件` 模板，包括 `MS-DOS 头` 和存根、`PE 签名`、`COFF 头` 以及 `PE 头`。

3. 在 `.text` 节中分配 `导入地址表` 和 `CLR 头`。

### 阶段 2：源代码解析

1. 在内部缓冲区中收集元数据。

2. 在内部缓冲区中收集方法体（IL 代码和托管异常处理表）。

3. 将数据常量发送到 `.sdata` 和 `.tls` 节。

### 阶段 3：映像生成