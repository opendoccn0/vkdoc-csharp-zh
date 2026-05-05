# 第 17 章

![image](img/frontdot.jpg)

## 安全属性

作为一个大规模分布式操作的平台，Microsoft .NET Framework 必须具备完善的安全机制。众所周知，分布式平台，尤其是那些暴露在互联网上的平台，是各种恶作剧和恶意破坏的首选目标，有时这些行为会极具破坏性。

.NET Framework 的安全系统包含两大组件：安全策略和嵌入式安全要求。安全策略是 .NET Framework 安装的一部分，反映了系统管理员和系统用户对于托管应用程序能做什么、不能做什么的意见。策略的制定可能部分取决于应用程序的一般来源（例如，应用程序是位于机器的本地驱动器上、来自封闭的内部网，还是来自互联网）、软件发布者（例如，系统管理员对 Microsoft 或 IBM 发布的应用程序与对 `Tailspintoys.com` 发布的应用程序是否有不同看法）、指定应用程序来源的 URL、特定应用程序等。尽管这些安全策略及其定义非常重要，但它们超出了本书的范畴，因此，很遗憾，我将放弃对这一主题的详细讨论。

嵌入式安全要求嵌入在应用程序本身中。实际上，嵌入式安全要求告诉公共语言运行时应用程序执行所需的权限。运行时根据应用程序执行所依据的策略检查应用程序的安全要求，并决定是允许执行还是禁止执行。

嵌入式安全要求分为两种：强制性安全（imperative security）和声明性安全（declarative security）。强制性安全是应用程序代码的一部分，而声明性安全是应用程序元数据的一部分。强制性安全显式描述执行安全检查所需的操作——例如，调用一个方法来要求写入文件的权限。声明性安全是一组分配给特定元数据项（整个程序集、某个类或某个方法）的安全属性。每个属性都描述了相应项为了被加载和执行所需的权限。

本章重点讨论声明性安全，因为它是元数据的重要组成部分，并且你需要了解它在 ILAsm 中是如何定义的。此外，我感觉强制性安全甚至安全策略的许多方面都可以通过对声明性安全的分析推导出来。

关于安全的所有方面（至少适用于 CLR 1.0 和 1.1 版本的那些，以及大部分适用于 2.0 版本的）都已经在 Brian A. LaMacchia、Sebastian Lange、Matthew Lyons、Rudi Martin 和 Kevin T. Price 所著的优秀书籍 *《.NET Framework 安全》*（Pearson, 2002）中得到了详尽的分析。这本书是由创建 .NET 安全的团队编写的，我很乐意推荐你去阅读它。

## 声明性安全

与强制性安全相比，声明性安全有两个主要优势：

- 作为元数据的一部分，声明性安全可以在无需详尽分析应用程序 IL 代码的情况下被识别和评估。
- 声明性安全可以独立于功能代码进行开发和修改。因此，可以实现分工：开发人员 X（功能专家）编写应用程序，而开发人员 Y（安全专家）调整安全属性。

声明性安全的一个缺点是它的定位比较粗略。声明性安全可以应用于整个类，但不能应用于类的某一部分，也不能应用于特定的实例。声明性安全可以应用于整个方法，但不能精确指定何时以及在什么情况下可能需要特殊权限。相比之下，强制性安全允许方法更灵活地行事：“我能这样做吗？不能？好吧，那我就换种方式。让我看看。我能那样做吗？”

### 声明性操作

声明性安全属性具有三个特征：目标（target，即该属性所附加到的元数据项）、权限（permission，即目标所关心的权限的描述）和操作（action，即目标关心这些权限的具体方式）。

九种声明性安全操作面向不同的目标，并在应用程序执行的不同阶段生效。最早的执行阶段是程序集的主模块的初始加载及其清单的分析。面向程序集的三种声明性操作在此阶段生效：

- `Request Minimum`：此操作指定该权限是程序集执行的最低要求。如果未指定最低权限，程序集将根据现有安全策略被授予所有权限。然而，这些权限可能会被应用程序中其他已运行的部分通过 `Deny` 或 `Permit Only` 操作所削减。
- `Request Optional`：此操作指定该权限拥有它是有益的，但对于程序集执行并非至关重要。
- `Request Refuse`：此操作指定即使安全策略愿意授予该权限，也不应授予。此操作可用于确保程序集不具备其不需要的权限，从而为程序集本身可能存在的缺陷以及可能试图胁迫程序集做不该做的事的恶意代码提供防护。

以上三种操作在 .NET v4.0 中已被视为过时，并且在 4.0 及更高版本中不起作用。

应用程序执行的下一个阶段是加载其类及其成员。在此阶段只有一种面向类和方法的声明性操作起作用：

- `Inheritance Demand`：对于类，此操作指定从此类派生的所有类必须具有的权限。对于方法，此操作指定重写此方法的所有方法必须具有的权限。显然，此操作仅影响虚方法。

在类及其成员加载完成后，被调用方法的 IL 代码会进行 JIT 编译。在此阶段生效的是面向类和方法的声明性操作：

- `Link Demand`：此操作指定此方法的所有调用方必须具有的权限——或者，如果目标是类，则指定此类的任何方法必须具有的权限。例如，如果你有一个格式化系统驱动器的方法，你会希望确保该方法无法被某些没有权限的恶意代码成功调用。此操作仅局限于直接调用方。如果方法 `A` 链接要求权限 `P`，而调用 `A` 的方法 `B` 具有此权限，但调用 `B` 的方法 `C` 不具有，调用仍然会成功。

> **关于原始列表项的说明：** 最初关于 `Parent`、`Type`、`Value` 等条目的项目符号点似乎属于前一章节（很可能是第 16 章或更早），在此已被省略，因为它们不属于第 17 章。如果需要那些项目符号点，请予以说明。
```


### 安全权限

应用程序执行的最后一个阶段是运行时，即 JIT 编译后的代码实际执行之时。在此阶段生效并作用于类和方法的声明性操作如下：

*   `Demand`：此操作类似于 `Link Demand`，但它要求调用链中的所有调用方均拥有指定的权限。
*   `Assert`：此操作指定当前方法必须拥有的权限。即使调用堆栈中更高层调用此方法的方法没有指定权限，安全检查也会成功。此操作显然会削弱声明性安全模型，应谨慎使用。除非代码拥有访问权限 `SecurityPermission`（将在下一节讨论），否则不能应用此操作。
*   `Deny`：此操作指定在调用方法期间，调用堆栈下游的所有被调用方必须禁用的权限。如果某个被调用方原本就没有指定权限，则此操作对其无效。此操作在 .NET v4.0 中已标记为过时，应用它会引发 `NotSupportedException` 异常。
*   `Permit Only`：此操作指定调用堆栈下游的所有被调用方*不得*禁用的权限，并假定其余所有权限都必须禁用。该操作看似过于严厉（剥夺了被调用方除一项权限之外的所有权限），但不要忘记目标可能具有多个安全特性。通过使用一系列 `Permit Only` 操作，您可以创建一组保留给被调用方的权限，同时暂时撤销所有其他权限。为澄清这一点，请看以下示例。如果被调用方法具有安全特性 `Deny P` 和 `Deny Q`，则它调用的所有方法（以及这些方法调用的方法，依此类推）的权限 `P` 和 `Q` 都将被暂停。如果被调用方法具有安全特性 `Permit Only P` 和 `Permit Only Q`，则所有被调用方除 `P` 和 `Q` 之外的所有权限都将被暂停。

现在，我们来看看这些 `P` 和 `Q` 代表什么。

### 安全权限

安全权限定义了代码请求（或要求、拒绝等）执行某类活动的权利。同样的权限也用于安全策略定义，指定什么样的应用程序有权执行这些活动，以及在什么情况下执行。

.NET 框架类库中的特殊类表示这些权限。每个权限类都附带一个权限特性类，其实例构造函数用作安全自定义特性的类型。将安全自定义特性应用于元数据项会导致实例化针对关联元数据项的安全对象。

从某种意义上说，用附带特性类来描述权限更为容易，因为权限类的实例构造函数具有不同的签名，而安全特性类的实例构造函数始终只有一个参数——安全操作代码。相应权限类的实例构造函数的所有参数都由该特性的属性（通过名称/值对设置）表示。

权限分为三组。第一组包括与访问某些资源相关的权限。第二组包括与代码的身份特征（包括其来源）相关的权限。第三组表示自定义权限，由 .NET 框架的用户为其特定目的而发明。这似乎是 .NET 框架的一个通用原则：如果您在框架内找不到满意的解决方案，它至少为您提供了构建自己更好方案的手段。

大多数权限类都属于 `System.Security.Permissions` 命名空间，位于 `Mscorlib.dll` 程序集中，因此在后续章节中，只有当程序集和命名空间不同时，我才会明确指定。

#### 访问权限

访问权限控制对各种资源的访问权。该组包括以下九种权限：

*   `[System.DirectoryServices]System.DirectoryServices.DirectoryServicesPermission`：此权限定义了访问 Active Directory 的权限。特性类有两个属性：
    *   `Path`（类型 `string`）指示为其指定权限的路径。
    *   `PermissionAccess`（类型 `int32`）指定访问类型：值为 0 表示无访问权限，值为 2 表示浏览访问权限，值为 6 表示写入访问权限。

*   `[System]System.Net.DnsPermission`：此权限定义了使用域名系统（DNS）的权限。特性类没有属性，因为没有需要指定的细节：要么可以使用 DNS，要么不能。

*   `EnvironmentPermission`：此权限定义了访问环境变量的权限。特性类有三个属性，均为 `string` 类型，用于指定受影响的环境变量名称：
    *   `All` 指定可以以任何方式访问的环境变量名称。
    *   `Read` 指定可以读取的环境变量名称。
    *   `Write` 指定可以写入的环境变量名称。

*   `FileDialogPermission`：此权限定义了访问通过标准“打开”或“另存为”对话框所选文件的权限。特性类有两个属性，均为 `bool` 类型，其中 `true` 表示授予访问权限，`false` 表示拒绝访问：
    *   `Open` 授予或拒绝读取文件的权限。
    *   `Save` 授予或拒绝写入文件的权限。

*   `FileIOPermission`：此权限定义了访问指定目录或单个文件的权限。特性类有五个属性，均为 `string` 类型，包含路径或文件规范（带完整路径）。如果指定了路径，则该权限会传播到以该路径为根的整个目录子树。特性类属性如下：
    *   `All` 表示对指定路径或文件的完全访问权限。
    *   `Read` 表示对指定路径或文件的读取访问权限。
    *   `Write` 表示写入访问权限，包括覆盖文件和新创建文件。
    *   `Append` 表示追加访问权限——即可以追加到现有文件但不能覆盖，并且可以创建新文件。
    *   `PathDiscovery` 表示浏览访问权限——例如，查询当前目录、从文件对话框中获取文件名等。


*   `IsolatedStorageFilePermission`：此权限定义访问独立存储的权利。简而言之，独立存储是为用户应用程序专门分配的一块存储空间，它独立于本地文件系统的结构，提供了一种“沙盒”环境，让应用程序在其中运行而不影响文件系统的其他部分。独立存储内的数据分区由应用程序或组件代码的身份定义。因此，无需通过文件路径的奇技淫巧来确保不同应用程序的数据存储不会重叠。该特性类有两个属性：
    *   `UsageAllowed`（基于 `int32` 的枚举 `IsolatedStorageContainment`）指示独立存储的类型。`UsageAllowed` 属性可赋以下 `int32` 值：`None` (`0x00`)、`DomainIsolationByUser` (`0x10`)、`ApplicationIsolationByUser` (2.0+ 版) (`0x15`)、`AssemblyIsolationByUser` (`0x20`)、`DomainIsolationByMachine` (2.0+ 版) (`0x30`)、`AssemblyIsolationByMachine` (2.0+ 版) (`0x40`)、`ApplicationIsolationByMachine` (2.0+ 版) (`0x45`)、`DomainIsolationByRoamingUser` (`0x50`)、`AssemblyIsolationByRoamingUser` (`0x60`)、`ApplicationIsolationByRoamingUser` (2.0+ 版) (`0x65`)、`AdministerIsolatedStorageByUser` (`0x70`) 以及 `UnrestrictedIsolatedStorage` (`0xF0`)。
    *   `UserQuota`（类型 `int64`）表示为单个用户可分配的独立存储的最大字节数。

*   `ReflectionPermission`：此权限定义通过反射方法调用非公共类成员，以及使用 `Reflection.Emit` 的方法在运行时创建动态程序集的权利。该特性类有四个属性：
    *   `MemberAccess`（类型 `bool`）：授予或拒绝通过反射方法访问非公共成员的权利。
    *   `TypeInformation`（类型 `bool`）：授予或拒绝调用反射方法获取类信息（包括非公共成员信息）的权利。
    *   `ReflectionEmit`（类型 `bool`）：授予或拒绝调用 `Reflection.Emit` 方法的权利。
    *   `Flags`（基于 `int32` 的枚举 `ReflectionPermissionFlag`）将上述三个属性汇总，使用二进制标志的 OR 组合：`0x01` 表示 `TypeInformation`，`0x02` 表示 `MemberAccess`，`0x04` 表示 `ReflectionEmit`。

*   `RegistryPermission`：此权限定义操作注册表项和值的权利。此权限与 `FileIOPermission` 完全类似，区别在于它指定对注册表（而非文件系统）的访问权限。该特性类有四个属性，均为 `string` 类型，包含注册表路径：
    *   `Create` 授予在注册表子树中（从属性指定的节点开始）创建项和值的权利。
    *   `Read` 授予读取该子树中项和值的权利。
    *   `Write` 授予更改该子树中现有项和值的权利。
    *   `All` 授予该子树中上述三项全部权利。

*   `SecurityPermission`：此权限定义一组 13 项基本权利，用于修改公共语言运行时安全子系统本身的行为。该特性类有 13 个 `bool` 类型的属性（每项权利对应一个），外加一个 `Flags` 属性（基于 `int32` 的枚举 `SecurityPermissionFlag`），表示与这些布尔属性对应的二进制标志的 OR 组合：
    *   `Assertion` 定义重写任何已授予权限的安全检查的权利。对应的二进制标志为 `0x0001`。
    *   `UnmanagedCode` 定义调用本机非托管代码的权利，例如通过 `P/Invoke` 或 COM 互操作（标志 `0x0002`）。如果授予此权利，则每次调用非托管代码时都会执行断言，这会显著影响性能。为避免此问题，可以使用自定义特性 `System.Security.SuppressUnmanagedCodeSecurityAttribute`。该特性的存在会抑制调用非托管代码时的重复安全检查。
    *   `SkipVerification` 定义在 JIT 编译时跳过 IL 验证过程运行代码的权利（标志 `0x0004`）。*这是一项极其危险的权利。* 为避免招致麻烦，此权利仅应授予已知安全且来自可信来源的代码。
    *   `Execution` 定义运行代码的权利（标志 `0x0008`）。此权利几乎授予所有代码，与 `SkipVerification` 相反。管理员或用户安全策略可以针对已知或怀疑提供恶意代码的特定应用程序或特定来源撤销此权利。
    *   `ControlThread` 定义执行线程控制操作的权利，例如挂起线程、中断线程、停止线程、更改线程优先级等（标志 `0x0010`）。
    *   `ControlEvidence` 定义域主机向加载到其创建的域中的应用程序提供证据的权利（标志 `0x0020`）。相关证据通常包括所加载程序集的来源和强名称签名信息。如果域主机没有此权利，它将提供自己的证据。从 .NET v4.0 开始，在主机和应用程序之间传递的证据对象类型必须派生自 `[mscorlib]System.Security.Policy.EvidenceBase`。
    *   `ControlPolicy` 定义访问和修改安全策略（包括用户特定和计算机范围的策略）的权利（标志 `0x0040`）。*这是另一项极其危险的权利，授予时必须格外谨慎。*
    *   `SerializationFormatter` 定义执行序列化格式化操作、检索和更改可序列化类型中任何非瞬态成员的特征的权利，无论这些成员的可访问性如何（标志 `0x0080`）。此权限类似于 `ReflectionPermission`，两者都对可访问性规则持无视态度，允许你随意访问和调用私有类成员。
    *   `ControlDomainPolicy` 定义域主机指定域范围安全策略的权利（标志 `0x0100`）。
    *   `ControlPrincipal` 定义为给定线程替换 `Principal` 对象（携带用户身份特征）的权利，例如为了实现基于角色的安全性（标志 `0x0200`）。在基于角色的安全模型中，安全操作取决于“代码运行者”的身份（`Principal` 对象）以及代码运行者所扮演的角色。
    *   `ControlAppDomain` 定义创建和操作应用程序域的权利（标志 `0x0400`）。
    *   `RemotingConfiguration` 定义配置远程处理类型和通道的权利（标志 `0x0800`）。
    *   `Infrastructure` 定义将代码插入公共语言运行时基础结构的权利，例如添加远程处理上下文接收器、 envoy 接收器和动态接收器（标志 `0x1000`）。
    *   `Flags` 是上述 13 项权利的汇总二进制表示。有效掩码为 `0x1FFF`。


#### 标识权限

前一节讨论的访问权限描述了要访问的资源以及要执行的操作。相比之下，标识权限描述了正在访问这些资源并执行这些操作的代理（agent）的身份。举个简单的例子：假设你创建了一个非常糟糕的方法或组件，以至于你只希望由你所在公司编写的组件能够访问它，因为你无法相信其他人能驾驭这个“野兽”。

良好的实践是使用标识权限来**扩展**而非**限制**授予特定来源代码的权利。基于代码标识来限制权利是一种糟糕的保护技术，因为代码的标识信息很容易被隐藏。例如，你特别不喜欢的某个软件发行商可能干脆不对其恶意软件进行签名，你就永远无法知道这段特定代码需要格外小心。或者，你很想屏蔽的那个令人讨厌的窥探性营销网站可能开始通过另一台 Web 服务器运行，或者伪造其 IP 地址。

五种标识权限都属于 `System.Security.Permissions` 命名空间，并在 `Mscorlib.dll` 程序集中定义：

*   `ZoneIdentityPermission`：此权限标识调用代码来源的区域（zone）。区域由 `IInternetSecurityManager` 和相关接口的 API 根据 URL 定义并映射得到。区域之间不重叠，任何特定的 URL 只能属于一个区域。该特性类有一个属性 `Zone`（基于 `int32` 的枚举 `[mscorlib]System.Security.SecurityZone`）。枚举值如下：
    *   `MyComputer`（`0x0`）表示应用程序从本地驱动器运行。
    *   `Intranet`（`0x1`）表示应用程序从封闭的内部网运行。
    *   `Trusted`（`0x2`）表示应用程序从受信任的服务器运行。
    *   `Internet`（`0x3`）表示应用程序来源于 Internet。
    *   `Untrusted`（`0x4`）表示应用程序来源可疑，需要高安全级别。
    *   `NoZone`（`0xFFFFFFFF`）表示没有可用的区域信息。

*   `StrongNameIdentityPermission`：此权限通过程序集的强名称属性（即程序集名称、程序集版本和公钥加密密钥）来标识程序集。程序集的公钥加密密钥必须与权限中指定的密钥完全匹配。

*   然而，程序集名称可能仅与权限中指定的名称部分匹配，因为权限的程序集名称规范中可以使用通配符（`*`）。程序集名称通常是用点分隔的名称，例如 `System.DirectoryServices`，名称中任何右侧的部分都可以替换为通配符。因此，`System.DirectoryServices` 仅指代这个特定的程序集，`System.*` 指代任何名称以 `System.` 开头的程序集（包括程序集 `System`），而 `*` 指代任何程序集。例如，如果权限包含 Microsoft 的私钥加密密钥，并且程序集名称指定为 `System.DirectoryServices`，那么该权限标识的是 .NET Framework 中的 `System.DirectoryServices` 程序集。如果包含的程序集名称是 `System.*`，则权限将其标识为任何名称以 `System.` 开头的 Microsoft 程序集。如果程序集名称仅指定为 `*`，则权限将其标识为 Microsoft 生成并签名的任何程序集。将名称的左侧部分替换为通配符是非法的（例如 `*.DirectoryServices`）。
*   程序集版本包含四个部分：主版本、次版本、内部版本号和修订号。可以省略第四部分，或者省略第三和第四部分，但除非完全不指定版本，否则必须指定前两个部分。该特性类有三个属性，均为 `string` 类型：
    *   `Name` 是程序集的名称，右侧部分可能包含通配符。
    *   `PublicKey` 是公钥加密密钥的编码后十六进制表示。
    *   `Version` 是版本的文字表示形式，例如 `1.12.123.1` 或 `1.12`。

*   `PublisherIdentityPermission`：此权限基于 X509v3 证书定义的公钥指定软件发行商的标识。该证书由受信任的证书颁发机构颁发，并包含用于验证发行商公钥加密密钥的加密信息。发行商的名称被忽略。关联的特性类有三个属性，均为 `string` 类型。只能设置其中一个属性，因为它们代表了获取证书的不同方式：
    *   `X509Certificate` 包含编码形式的显式 X509v3 证书。
    *   `CertFile` 包含包含证书的文件名。
    *   `SignedFile` 包含使用此证书进行强名称签名的文件名，以便可以从文件的强名称签名中获取证书。

*   `SiteIdentityPermission`：此权限标识代码来源的网站。该特性类有一个属性 `Site`，类型为 `string`，包含网站 URL 的一部分，去掉了开头的协议说明和末尾的文件名，例如 URL `http://www.microsoft.com/ms.htm` 中的 `www.microsoft.com`。协议假定为 HTTP、HTTPS 或 FTP。网站规范中允许使用通配符（`*`），此时通配符位于规范的左侧部分。例如，`*.microsoft.com` 将涵盖 `www.microsoft.com`、`msdn.microsoft.com`、`windows.microsoft.com` 等。

*   `UrlIdentityPermission`：此权限标识代码来源网站的完整 URL。该特性类有一个属性 `Url`，类型为 `string`，包含完整的 URL 说明，包括协议说明和文件说明，例如 `http://oursite.microsoft.com/apps/foo/zzz.html`。允许使用通配符，此时通配符位于规范的右侧部分，例如 `http://oursite.microsoft.com/apps/foo/*`。



#### 自定义权限

自定义权限与 .NET Framework 类库中已定义的权限类似，用于描述对各种资源的访问权限。一旦定义，自定义权限就可以像任何“标准”权限一样使用。通常，当需要描述对某些现有权限未涵盖的新资源（例如新的输入或输出设备）的访问权限时，就会引入自定义权限。

![image](img/sq.jpg) **提示** 尝试将现有权限重新定义为自定义权限是一种不好的做法。虽然可以这样做，但针对同一资源拥有多个权限只会给系统管理员带来麻烦，他们必须同时关注所有通往该资源的替代“入口”。实际建议是：别让系统管理员比现在更头疼了，否则你可能要付出代价。

要定义自定义权限，需要执行以下步骤：

1. 定义新的权限类。
2. 根据权限语义定义权限类的构造函数和方法。
3. 定义实现 `[mscorlib]System.Security.IPermission` 接口的方法：`Copy`、`Intersect`、`Union`、`IsSubsetOf` 和 `Demand`。
4. 如果原则上可以授予对资源的完全访问权限，则定义实现 `[mscorlib]System.Security.IUnrestrictedPermission` 接口的 `IsUnrestricted` 方法。
5. 定义实现 `[mscorlib]System.Security.ISecurityEncodable` 接口的方法，这些方法提供权限的 XML 编码和解码：`FromXml` 和 `ToXml`。
6. 如果需要，定义实现 `[mscorlib]System.Runtime.Serialization.ISerializable` 接口的 `GetObjectData` 方法。
7. 定义配套的特性类。
8. 添加对声明式安全的支持。
9. 在公开关联资源的任何位置，添加强制执行该权限的机制。
10. 修改安全策略以纳入新的自定义权限。

毋庸置疑，上述列表旨在劝退你定义自定义权限……

定义自定义权限的最佳方式是，选择一个语义与你期望最接近的标准权限，并以它作为示例。从 `[mscorlib]System.Security.CodeAccessPermission` 派生自定义权限类，以及从 `[mscorlib]System.Security.Permissions.CodeAccessSecurityAttribute` 派生配套的特性类，始终是个好主意。

定义自定义权限时的一个主要设计问题是资源访问描述的粒度。换句话说，描述受保护资源的详细程度是多少才合适？例如，如果你设计 `RegistryPermission`，你的粒度选择范围可以从一个 1 位指示（是否授予对注册表的完全访问权限），到对特定注册表节点的特定访问类型的详细描述。

通常，有四个基本原则可以指导你确定权限粒度：

* 总括布尔型：授予或拒绝对资源的访问。
* 总括枚举型：授予对资源的某种指定（枚举）形式的访问。
* 列表布尔型：授予或拒绝对权限声明中列出的资源组件的访问。
* 列表枚举型：授予对权限中列出的资源组件的某种指定形式的访问。

尽管在访问形式枚举和资源组件列表的详细程度上可能还会出现其他问题，但我认为这四个基本原则是站得住脚的。欢迎你提出第五个原则来让我汗颜。

自定义权限类必须实现 `ISecurityEncodable` 接口及其方法 `ToXml` 和 `FromXml`，以便以 XML 形式对权限进行编码，并从 XML 文本中还原权限对象。

XML 编码的最外层标签是 `Permission`：

```
<Permission  class="MyPermission,  MyOtherAssembly.dll"   version="1">
      ...
</Permission>
```

为了支持公共语言运行时内置的声明式安全机制，自定义权限类必须附带特性类。特性类必须具有与权限类构造函数的参数相对应的属性。特性类还必须至少实现 `CreatePermission` 方法的一种变体。必须将自定义特性 `System.AttributeUsageAttribute` 分配给该特性类，定义其可能的目标、继承性和多重性，如第 16 章所述。

强制执行新创建的自定义权限是容易的部分；处理新资源的项必须从自定义权限创建安全对象以及安全操作（例如 `Demand`、`Assert` 等）。最简单的方法是将安全自定义特性分配给相应的项。

创建自定义权限的最后一步是更新安全策略以包含该权限。这可以通过编写自定义权限的 XML 描述符并调用代码访问安全策略工具 `Caspol.exe` 来完成：

```
caspol  –addset  cust_perm.xml  cust_perm_name
```

然后，再次使用 `Caspol.exe` 实用程序，必须添加一个新的代码组，或更改现有的代码组，以指定将被授予自定义权限的代码标识。操作 `Caspol.exe` 实用程序相当复杂，远远超出了本书的范围；有关信息，你可以参考 .NET Framework SDK 中包含的关于 `Caspol.exe` 和安全管理的文档。

### 权限集

单个权限对象（权限类的实例）可以组合成权限集。权限集是 `[mscorlib]System.Security.PermissionSet` 类或从其派生的 `[mscorlib]System.Security.NamedPermissionSet` 类的实例。可以构造一个权限集，例如，将与某个资源或某个元数据项（程序集、类或方法）相关的所有权限组合在一起。

`PermissionSet` 类在其组成权限类之后，通过其方法 `Copy`、`Intersect`、`Union`、`IsSubsetOf` 和 `Demand` 实现 `IPermission` 接口。

声明式安全在元数据中由未命名的权限集表示，并按安全操作分组。每个这样的权限集都归属于一个元数据项（程序集、类或方法）。

### v4.0 中声明式安全的变化

.NET v4.0 中对声明式安全机制进行了相当大的修订，显著简化了整体情况。

首先，不再支持计算机范围内的安全策略（还记得我之前提到的 `caspol.exe` 实用程序吗？），这意味着 .NET 不再强制执行它们。作为替代，系统管理员应使用操作系统级别的安全解决方案，例如 Windows 软件限制策略 (SRP) 和 AppLocker，它们更易于使用，并且同时适用于托管代码和非托管代码。

操作 `RequestMinimum`、`RequestOptional` 和 `RequestRefuse` 被视为过时并被忽略。`RequestMinimum` 无法在应用程序范围之外有效使用；它不能在库程序集上使用，因为程序集中的不同类型和成员通常具有不同的安全要求；当在可执行程序集上使用时，该操作在安全检查失败时会引发 `FileLoadException`，且不包含任何有用的可操作信息。`RequestOptional` 操作过于神秘，其使用常常导致令人惊讶的结果。


## 声明性安全元数据

声明性安全元数据位于元数据表 `DeclSecurity` 中。该表中的一条记录包含以下三个条目：

*   `Action`（2 字节无符号整数）：安全操作代码。
*   `Parent`（类型为 `HasDeclSecurity` 的编码标记）：指向 `Assembly`、`TypeDef` 或 `Method` 元数据表的索引，表示与该 `DeclSecurity` 记录相关联的元数据项。
*   `PermissionSet`（`#Blob` 流中的偏移量）：与特定安全操作和特定元数据项关联的权限集的编码表示。

针对本章“声明性操作”一节中列出的安全操作以及特殊用途的安全操作，定义了以下安全操作代码及其对应的 ILAsm 关键字：

*   `Request`：代码 `0x0001`。ILAsm 关键字 `request`。
*   `Demand`：代码 `0x0002`。ILAsm 关键字 `demand`。
*   `Assert`：代码 `0x0003`。ILAsm 关键字 `assert`。
*   `Deny`：代码 `0x0004`。ILAsm 关键字 `deny`。
*   `Permit Only`：代码 `0x0005`。ILAsm 关键字 `permitonly`。
*   `Link Demand`：代码 `0x0006`。ILAsm 关键字 `linkcheck`。
*   `Inheritance Demand`：代码 `0x0007`。ILAsm 关键字 `inheritcheck`。
*   `Request Minimum`：代码 `0x0008`。ILAsm 关键字 `reqmin`。
*   `Request Optional`：代码 `0x0009`。ILAsm 关键字 `reqopt`。
*   `Request Refuse`：代码 `0x000A`。ILAsm 关键字 `reqrefuse`。
*   `Pre-JIT Grant`（预 JIT 编译时由 `Ngen.exe` 实用程序设置的持久授权）：代码 `0x000B`。ILAsm 关键字 `prejitgrant`。
*   `Pre-JIT Deny`（预 JIT 编译时设置的持久拒绝）：代码 `0x000C`。ILAsm 关键字 `prejitdeny`。
*   `Non-CAS Demand`：代码 `0x000D`。ILAsm 关键字 `noncasdemand`。此操作类似于 `Demand`，但构成权限集的权限类不得派生自 `System.Security.Permissions.CodeAccessPermission`。
*   `Non-CAS Link Demand`：代码 `0x000E`。ILAsm 关键字 `noncaslinkdemand`。此操作类似于 `Link Demand`，但具有与 `Non-CAS Demand` 相同的限制。
*   `Non-CAS Inheritance Demand`：代码 `0x000F`。ILAsm 关键字 `noncasinheritance`。此操作类似于 `Inheritance Demand`，但具有与 `Non-CAS Demand` 相同的限制。

### 权限集 Blob 编码

`DeclSecurity` 记录的 `PermissionSet` 条目中索引的 blob 包含权限集对象的编码表示。在公共语言运行时的 1.0 和 1.1 版本中，该 blob 仅包含权限集的 Unicode 编码的 XML 描述。

在 CLR 2.0 版中，引入了更节省空间的新二进制编码。blob 以字节 `0x2E`（字符 `.`）开头，后跟集合中权限的压缩计数，再后跟编码后的权限。XML 文本不能以点开头，因此系统通过第一个字节来识别编码类型（XML 或二进制）。

权限编码以反射表示法中完全限定类名的压缩长度开头，后跟采用 UTF-8 编码且不带空终止符的名称本身。

之后是权限 blob 的压缩大小，后跟要设置的属性的压缩计数（可为 0），再后跟属性编码（如果有）。与通常允许通过名称/值对初始化字段和属性的常规自定义属性不同，安全属性仅允许设置属性。

属性编码遵循与自定义属性中属性名称/值对编码相同的模式：以字节 `SERIALIZATION_TYPE_PROPERTY`（`0x54`）开头，后跟属性类型，再后跟属性名称的压缩长度和名称本身，最后是编码后的值。

总结如下：

*   权限集 blob 编码：

    ```
    . // 点字符
    <compressed_uint> // 集合中的权限数量
    { <permission> } // 一组权限编码
    ```

*   权限 blob 编码：

    ```
    <compressed_uint> // 类名的长度（后跟）
    <class_name>      // 反射表示法中的完全限定类名
    <compressed_uint> // 初始化 blob 的大小
    <compressed_uint> // 属性数量，可为 0
    [ { <property> } ] // 属性集合，数量为 0 时不存在
    ```

*   权限属性编码：

    ```
    SERIALIZATION_TYPE_PROPERTY // 1 字节，0x54
    <type_of_the_property>      // 属性签名
    <compressed_uint>           // 属性名称的长度（后跟）
    <property_name>
    <encoded_value>
    ```

## 安全属性声明

ILAsm 语法提供两种形式的安全属性声明：单独的权限和权限集。你可以使用更方便的形式；IL 汇编器会自动将单独的权限合并为权限集。安全属性的所属者是其作用域包含该安全属性声明的项。权限声明的语法为：

```
.permission  <sec_action>  <class_ref>  [(<name_value_pairs>)]
```

其中 `<sec_action>` 是上一节列出的安全操作关键字之一，`<class_ref>` 是指向与权限类关联的属性类的类引用，可选的 `<name_value_pairs>` 定义了属性类的属性值，如下所示：

```
<name_value_pairs>  ::=  <nv_pair>[,<nv_pair>*]
<nv_pair>  ::=  <prop_name>  =  <prop_value>
```

`<prop_name>` 是属性类的属性名称，以带引号的字符串指定。`<prop_value>` 的形式取决于属性的类型：

```
<prop_value>  ::=  true  |  false  // 布尔属性
      |  <int32>  |  int32(<int32>)  // 整数属性
      |  <class_ref>  (<int32>)  // 枚举属性，
                                 // <class_ref> 指定枚举器
      |  <class_ref>(<int_type>  :  <int32>)  //  <int_type>::=int8
                                              //  | int16 | int32
      |  <quoted_string>  // 字符串属性
```

例如：

```
.method  private  void  WriteToSystemDrive(string  Str2BWritten ) {
      .permission  demand
      [mscorlib]System.Security.Permissions.FileIOPermissionAttribute
            = ("Write"="C:\\")
    ... }
```

IL 汇编器在发出 `DeclSecurity` 元数据之前，会将单独的 `.permission` 声明合并为权限集。但是，也可以使用以下语法显式声明权限集：

```
.permissionset  <sec_action>  =  (  <hexbytes>  )
```

其中 `<hexbytes>` 是表示 `PermissionSet` blob 的字节数组。该字节数组通常相当长；一个“实际”的例子会占用几页篇幅。要查看此类示例，只需反汇编任何 .NET Framework 程序集（例如 `Mscorlib.dll` 或 `System.dll`）即可。

2.0 版中引入的新形式权限集 blob 编码在 ILAsm 中表示如下：

```
.permissionset <sec_action> = {<class_ref> [ = {<prop_value> [<prop_value>...]}]...}
```

例如：

```
.permissionset reqmin=
    {[mscorlib]System.Security.Permissions.
```


# `SecurityPermissionAttribute = { property bool'SkipVerification' = bool(true)}}`

IL 反汇编器始终使用 `.permissionset` 指令来反映 `DeclSecurity` 元数据记录。

### 元数据有效性规则摘要

`DeclSecurity` 元数据表中的一条记录包含三个条目：`Action`（安全操作代码）；`Parent`（安全记录所附加到的元数据项）；以及 `PermissionSet`（包含权限集的 XML 描述符的 Blob）。`DeclSecurity` 元数据记录的有效性规则如下：

*   [运行时] `Action` 条目必须包含范围在 `0x1` 至 `0xF` 内的有效安全操作代码。
*   `Parent` 条目必须包含对 `Assembly`、`TypeDef` 或 `Method` 表的有效引用。
*   如果 `Parent` 条目引用 `TypeDef` 记录，则该记录不得定义接口。
*   如果 `Parent` 条目引用 `TypeDef` 或 `Method` 记录，则 `Parent` 条目中引用的元数据项必须设置其相应的 `HasSecurity` 标志（对于 `TypeDef` 记录为 `0x00040000`，对于 `Method` 记录为 `0x4000`）。
*   [运行时] `PermissionSet` 条目必须包含 `#Blob` 堆中的有效偏移量。此偏移量处的 Blob 必须包含权限集的合法 XML 表示形式（Unicode 编码），或根据前述方案编码的权限集二进制表示形式。

# 第 18 章

![image](img/frontdot.jpg)

## 托管代码与非托管代码互操作

毫无疑问，我们需要提供托管代码与非托管代码之间的无缝互操作，我不打算浪费时间讨论这个显而易见的观点。

根据非托管代码的种类和角色，托管代码与非托管代码可以在多种场景下进行互操作。首先，参与互操作的非托管代码可以是“传统”代码（以一组函数的形式公开），也可以是经典的 COM 代码（以一组 COM 接口的形式公开）。其次，非托管代码可以扮演服务器的角色（由托管代码发起交互），也可以扮演客户端的角色（由非托管代码发起交互）。第三，非托管代码可以位于单独的可执行文件中，也可以嵌入到托管模块中。嵌入选项仅适用于“传统”非托管服务器，并且其使用受限于 Microsoft Visual C++ 编译器实现的具体细节。

这三种二分法导致了互操作场景的分类，如图 18-1 所示。

![9781430267614_Fig18-01.jpg](img/9781430267614_Fig18-01.jpg)

图 18-1. 互操作场景分类

这里共有六种基本场景：非托管代码扮演的角色为

*   一个外部（独立可执行文件）COM 服务器，通过公共语言运行时的 COM 互操作子系统以及运行时可调用包装器（`RCW`）实现。
*   一个外部 COM 客户端，通过同一子系统和 COM 可调用包装器（`CCW`）实现。
*   一个外部“传统”服务器，通过运行时的平台调用（`P/Invoke`）子系统实现。
*   一个嵌入式“传统”服务器，通过 `P/Invoke` 的一种特殊情况（称为 `IJW（“it just works”）`或本地 `P/Invoke`）实现。
*   一个外部“传统”客户端，通过托管方法的非托管导出（反向 `P/Invoke`）实现。
*   一个嵌入式“传统”客户端，通过 `IJW`（反向本地 `P/Invoke`）实现。在这种情况下，托管模块包含嵌入的非托管本机代码，并且模块的入口点是非托管的，因此非托管代码从一开始就“主动发起”，随后调用托管方法。

### Thunk 与包装器

托管代码与非托管代码之间的互操作要求公共语言运行时构建特殊的接口元素，以提供目标识别和必要的数据转换（即封送处理）。这些运行时生成的接口元素在与“传统”非托管代码互操作时称为 *thunk*（或 *stub*）；在 COM 互操作中，它们称为 *包装器*。

有关 COM 互操作的详细信息（我将在下一节中简要描述），请参阅 Adam Nathan 所著的优秀且详尽的书籍 *《.NET and COM: The Complete Interoperability Guide》*（Sams, 2002）。Adam 曾在 CLR 团队中从事 COM 互操作领域多年。如果你找不到 Adam 的书，可以尝试 Andrew Troelsen 所著的 *《COM and .NET Interoperability》*（Apress, 2002）；这也是一本好书。

#### P/Invoke Thunk

为了构建供托管代码调用非托管代码的客户端 thunk，公共语言运行时需要以下信息：

*   导出非托管方法的模块名称——例如 `Kernel32.dll`
*   该非托管模块导出表中的导出方法名称或序号
*   反映非托管方法调用方式及其参数封送处理细节的二进制标志

所有这些项构成了称为 *实现映射* 的元数据项，将在下一节中讨论。

一般情况下，被引用的非托管模块必须位于路径中的某个位置。但有一种特殊情况，即希望将非托管模块视为托管程序集的一部分并将它们一起部署。此时，非托管模块位于应用程序目录中（不必在路径上）；程序集的主模块必须携带与此非托管模块关联的 `File` 记录。

二进制标志值及其对应的 ILAsm 关键字如下：

*   `nomangle`（`0x0001`）：导出方法的名称必须完全按字面匹配。
*   `ansi`（`0x0002`）：除非另有明确指定，否则 `string` 类型的方法参数必须封送为 ANSI 零终止字符串。
*   `unicode`（`0x0004`）：`string` 类型的方法参数必须封送为 Unicode 字符串。
*   `autochar`（`0x0006`）：`string` 类型的方法参数根据底层平台封送为 ANSI 或 Unicode 字符串。
*   `bestfit:on`（`0x0010`）：允许在转换字符串时进行“最佳拟合”猜测。
*   `bestfit:off`（`0x0020`）：禁止“最佳拟合”猜测。
*   `lasterr`（`0x0040`）：本机方法支持通过 Win32 API `GetLastError` 查询上一个错误。
*   `winapi`（`0x0100`）：本机方法使用底层平台标准的调用约定。
*   `cdecl`（`0x0200`）：本机方法使用 C/C++ 风格的调用约定；调用栈由调用方清理。
*   `stdcall`（`0x0300`）：本机方法使用标准的 Win32 API 调用约定；调用栈由被调用方清理。
*   `thiscall`（`0x0400`）：本机方法使用 C++ 成员方法（非 `vararg`）调用约定。调用栈由被调用方清理，实例指针（`this`）最后压栈。
*   `fastcall`（`0x0500`）：本机方法使用 `fastcall` 调用约定。这与 `stdcall` 非常相似，但前两个参数尽可能通过寄存器传递。
*   `charmaperror:on`（`0x1000`）：当字符串中遇到无法映射的字符时引发异常。
*   `charmaperror:off`（`0x2000`）：当字符串中遇到无法映射的字符时不引发异常。

标志 `ansi`、`unicode` 和 `autochar` 互斥，定义调用约定的标志（`cdecl`、`stdcall`、`thiscall` 和 `fastcall`）也互斥。

导出方法的名称可以替换为非托管模块导出表中该方法的序号。



序号以十进制数字指定，前面加上 `#` 字符，例如 `#10`。如果指定的名称是普通名称而非序号，则会与非托管模块的导出名称表中的条目进行匹配。如果设置了 `nomangle` 标志，则按字面意思匹配名称；否则，情况会变得更有趣。

例如，假设指定的名称是 `Hello`。如果字符串按 ANSI 封送处理，且导出名称表中不包含 `Hello`，则 `P/Invoke` 机制会尝试查找 `HelloA`。如果字符串按 Unicode 封送处理，则 `P/Invoke` 机制会查找 `HelloW`；只有当找不到 `HelloW`（或 `HelloA`）时，`P/Invoke` 才会查找 `Hello`。如果仍然找不到匹配项，它会尝试修饰名称 `Hello@N`，其中 `N` 是方法参数总大小（以字节为单位）的十进制表示形式。例如，如果方法 `Hello` 有两个 4 字节参数（整型或浮点型），则修饰名称为 `Hello@8`。这种函数名称修饰仅适用于 `stdcall` 函数，因此如果调用约定不同且名称以其他方式修饰，则 `P/Invoke` 机制将找不到导出的方法。

可以看到，`P/Invoke` 机制所采用的“名称挖掘”方法针对的是 Windows API 命名约定和 C/C++ 编译器的名称修饰方案。

托管代码将 thunk 视为普通方法，因此它必须像任何方法一样被声明。相应 `Method` 记录中 `pinvokeimpl` 标志的存在，向运行时表明此方法实际上是一个客户端 thunk，而不是真正的托管方法。你已经在第 1 章中见过如下的 `P/Invoke` thunk 声明：

```
.method public static pinvokeimpl("msvcrt.dll" cdecl)
   vararg int32 sscanf(string, int8*) cil managed{ }
```

`pinvokeimpl` 子句括号内的参数表示实现映射数据。未指定字符串封送标志，默认采用 ANSI 封送。方法名称不必指定，因为它与声明的 thunk 名称相同。

如果你希望使用 `sscanf`，但想将其命名为 `Foo`（`sscanf` 这个名字太像爬行动物了！），可以如下声明 thunk：

```
.method public static pinvokeimpl("msvcrt.dll" as "sscanf" cdecl)
   vararg int32 Foo(string, int8*) cil managed{ }
```

非托管方法位于其他地方，thunk 由运行时生成，因此“真正的”`P/Invoke` thunk 的 `Method` 记录将其 `RVA` 条目设置为 0。

#### 实现映射元数据

实现映射元数据位于 `ImplMap` 元数据表中。该表中的每条记录包含四个条目：

*   `MappingFlags`（无符号 2 字节整数）：二进制标志，如前一节所述。有效掩码（可设置的位）为 `0x3777`。
*   `MemberForwarded`（类型为 `MemberForwarded` 的编码标记）：指向 `Method` 表的索引，标识 `P/Invoke` thunk 的 `Method` 记录。该索引必须有效。被索引的方法必须设置了 `pinvokeimpl` 和 `static` 标志。原则上，`MemberForwarded` 类型的标记也可以索引 `Field` 表；但当前版本的公共语言运行时未实现字段的 `P/Invoke` 机制，且 ILAsm 语法不允许在字段定义中指定 `pinvokeimpl(...)`。
*   `ImportName`（`#Strings` 流中的偏移量）：非托管方法在非托管模块导出表中定义的名称。名称不能为空，且 UTF-8 编码长度不得超过 1024 字节。
*   `ImportScope`（`ModuleRef` 表中的 `RID`）：包含非托管模块名称的 `ModuleRef` 记录的索引。必须是有效的 `RID`。

#### IJW Thunk

`IJW` thunk 在结构和功能上与“真正的”`P/Invoke` thunk 类似，但其创建时没有实现映射信息或只有不完整的实现映射。由于目标非托管方法嵌入在同一个 PE 文件中，并且可以通过其 `RVA` 标识，因此不需要关于该非托管方法身份的信息。与 `P/Invoke` thunk 必须具有 `RVA` 值 0 不同，`IJW` thunk 的 `RVA` 值不能为 0。

非托管方法的调用约定由 thunk 签名定义，而不是由实现映射的二进制标志定义。`IJW` thunk 签名通常在其返回类型上带有 `modopt` 或 `modreq` 修饰符——例如 `modopt([mscorlib]System.Runtime.InteropServices.CallConvCdecl)`。字符串封送默认采用 `ansi`。

然而，如果需要为 `IJW` thunk 指定一些实现标志，可以为其分配一个不完整的实现映射。这样的映射包含零个 `ImportName` 条目，并且要么包含零个 `ImportScope` 条目，要么包含指向无名称 `ModuleRef` 的 `ImportScope` 条目。最后一种情况非常奇怪，但在 `IJW` 领域中这就是常态。

为了区分 `IJW` thunk 与 `P/Invoke` thunk，加载器首先查看实现标志；`IJW` thunk 声明应设置 `native` 和 `unmanaged` 标志。如果加载器没有看到这些标志，它会假定这是一个“真正的”`P/Invoke` thunk，并尝试查找其实现映射。如果未找到映射，或找到的映射不完整，加载器才会意识到这实际上是一个 `IJW` thunk，并相应处理。这就是为什么我前面说应该设置 `native` 和 `unmanaged` 标志，而不是说必须设置。即使没有这些标志，加载器最终也能发现真相，但在此之前它会先尝试查找并分析实现映射。

下面是一个典型的 `IJW` thunk 声明示例；这是从 VC++ 生成的混合代码 PE 文件的反汇编中摘录的片段：

```
.method public static pinvokeimpl(/* No map */)
   unsigned int32  _mainCRTStartup() native unmanaged preservesig {
   .entrypoint
   .custom instance void [mscorlib]
      System.Security.SuppressUnmanagedCodeSecurityAttribute:: .ctor()
      = ( 01 00 00 00 )
   // Embedded native code
   // Disassembly of native methods is not supported
   // Managed TargetRVA = 0x106f
 }  // End of global method _mainCRTStartup
```

如你所见，thunk 可以被声明为入口点，并且可以为其分配自定义特性和安全特性。在这些方面，thunk 享有与任何其他方法相同的权限。

另外可以看到，IL 反汇编器和 ILAsm 都无法处理嵌入的本机代码。采用 `IJW` 互操作的混合代码 PE 文件无法进行往返（反汇编后重新汇编）。

#### COM 可调用包装器

经典 COM 对象从标准操作系统堆中分配，并包含内部引用计数器。COM 对象在不再被引用时（即其引用计数器达到 0）必须自行销毁。

托管对象从公共语言运行时内部堆中分配，该堆由垃圾回收子系统（`GC` 堆）控制。托管对象没有内部引用计数器。相反，运行时跟踪所有对象引用，`GC` 会自动销毁未被引用的对象。但只有当对象被托管代码引用时，引用才能被跟踪。因此，允许非托管 COM 客户端直接访问托管对象是一个坏主意。

相反，对于每个托管对象，运行时都会创建一个 COM 可调用包装器（CCW），作为该对象的代理。`CCW` 分配在 `GC` 堆之外，不受 `GC` 机制的影响，因此可以从非托管代码中引用它而不会产生任何不良影响。


#### COM 可调用包装器

除了对托管对象的生存期控制之外，`CCW` 还为方法调用提供数据封送处理，并处理托管异常，将其转换为 COM 标准的 `HRESULT` 返回值。然而，如果某个托管方法被设计为返回 `HRESULT`（以 `unsigned int32` 形式）而不是引发异常，则必须为其设置实现标志 `preservesig`。在这种情况下，方法签名将完全按照定义导出。

在任意给定的应用程序域中，运行时会谨慎维护托管对象与其 `CCW` 之间的一对一关系，不允许创建其他的 `CCW`。这保证了同一对象的所有接口都关联到同一个 `IUnknown`，并且接口查询是一致的。

运行时生成的任何 `CCW` 都会实现用于后期绑定的 `IDispatch`。对于早期绑定（直接通过本机 v-table 完成），运行时必须生成 COM 客户端可以使用的类型信息，即以 COM 类型库的形式提供。Microsoft .NET Framework SDK 包含类型库导出工具 `TlbExp.exe`，该工具可为任意指定的程序集生成配套的 COM 类型库。另一个工具 `RegAsm.exe`（同样包含在 .NET Framework SDK 中）会将程序集公开的类型注册为 COM 类，并生成类型库。

当托管类及其成员向 COM 公开时，它们公开的名称可能与原始名称不同。首先，类型库导出器将所有仅大小写不同的名称视为相同——例如，`Hello`、`hello`、`HELLO` 和 `hElLo` 都将导出为 `Hello`。其次，类仅按名称导出，不包含命名空间部分，除非发生名称冲突。如果存在冲突（例如，某个程序集中定义了类 `A.B.IHello` 和 `C.D.IHello`），则这些类将以其全名导出，并用下划线替换点号：`A_B_IHello`、`C_D_IHello`。

描述每个类的 `CCW` 的其他 COM 参数由 COM 互操作自定义属性定义，参见第 16 章。所有与将托管类作为 COM 服务器公开相关的信息都是通过自定义属性定义的，因此 `ILAsm` 不需要也没有针对互操作这一方面的任何特定语言构造。

#### 运行时可调用包装器

运行时可调用包装器由公共语言运行时创建，作为托管代码要使用的经典 COM 对象的代理。创建 `RCW` 的原因与创建 `CCW` 大致相同：托管对象不了解引用计数，并期望其对应对象位于 `GC heap` 中。`RCW` 从 `GC heap` 中分配，并缓存指向单个 COM 对象的引用计数接口指针。简而言之，从运行时的角度来看，`RCW` 是一个“正常的”托管服务器；而从 COM 的角度来看，`RCW` 是一个“正常的”COM 客户端。因此皆大欢喜。

当实例化一个向 COM 公开的托管对象时（例如通过 `newobj` 指令），会创建一个 `RCW`。绑定到 COM 类有两种方法：早期绑定（需要所谓的 `interop assembly`）和按名称的后期绑定（通过反射方法执行）。

`interop assembly` 是一个托管程序集，它要么通过运行 `TlbImp.exe` 工具（包含在 .NET Framework SDK 中）从 COM 类型库生成，要么在运行时通过调用 `[mscorlib]System.Runtime.InteropServices.TypeLibConverter` 类的方法生成。从托管代码的角度来看，`interop assembly` 只是另一个程序集，其所有类恰好都带有 `import` 标志。该标志是运行时的信号：每当被指示实例化此类时，运行时就会实例化一个 `RCW`。

通过反射进行的后期绑定与 `IDispatch` 的工作方式大致相同，但它与该接口本身无关。

实现 `IDispatch` 的 COM 类也可以进行早期绑定。并且后期绑定不限于导入的类。“普通的”托管类型也可以使用相同的机制进行后期绑定。

实例化一个后期绑定的 COM 对象，需要依次调用 `[mscorlib]System.Type::GetTypeFromProgID` 和 `[mscorlib]System.Activator::CreateInstance` 方法，必要时再调用 `[mscorlib]System.Type::InvokeMember` 方法。例如，如果你想实例化一个位于 COM 库 `Foo.dll` 中的 COM 类 `Bar`，然后调用它的 `Baz` 方法（该方法不接收参数并返回一个整数），可以编写如下代码：

```
... .locals init(class[mscorlib]System.Type Typ,
               object Obj,
               int32 Ret)
// Typ = Type::GetTypeFromProgID("Foo.Bar");
ldstr "Foo.Bar"
call class[mscorlib]System.Type
     [mscorlib]System.Type::GetTypeFromProgID(string)
stloc Typ
// Obj = Activator::CreateInstance(Typ);
ldloc Typ
call instance object[mscorlib]System.Activator::CreateInstance(
     class[mscorlib]System.Type)
stloc Obj
...
// Ret = (int)Typ->InvokeMember("Baz",BindingFlags::InvokeMethod,
//                              NULL,Obj,NULL);
ldloc Typ
ldstr "Baz"
ldc.i4 0x100  //  System.Reflection.BindingFlags::InvokeMethod
ldnull        // Reflection.Binder – don't need it
ldloc Obj
ldnull        // Parameter array – don't need it
call instance object[mscorlib]System.Type::InvokeMember(string,
              valuetype[mscorlib]System.Reflection.BindingFlags,
              class[mscorlib]System.Reflection.Binder,
              object,
              object[])
unbox valuetype[mscorlib]System.Int32
stloc Ret
...
```

`RCW` 将 COM 方法的 `HRESULT` 返回值转换为托管异常。唯一的问题是，`RCW` 仅对失败的 `HRESULT` 值引发异常，因此像 `S_FALSE` 这样的细微返回值会被忽略。处理这种情况的唯一方法是在可能返回 `S_FALSE` 的方法上设置实现标志 `preservesig`，放弃自动将 `HRESULT` 转换为异常的过程。

另一个问题出现在 COM 方法将变长数组作为某个参数，而将数组长度作为另一个参数时。类型库不包含哪个参数是长度的信息，因此运行时无法正确封送该数组。在这种情况下，必须修改方法签名以包含显式的封送信息。

另一个需要手动干预的问题涉及包含重叠引用类型的联合体。这类联合体在非托管世界是完全合法的，但在托管代码中是被禁止的。因此，这些联合体会被转换为值类型，并指定 `.pack` 和 `.size` 参数，但不包含成员字段。

上述手动干预通常涉及反汇编 `interop assembly`、编辑文本并重新汇编。由于 `interop assembly` 不包含嵌入的本机代码，因此可以轻松执行此操作。

### 数据封送

所有 thunk 和包装器都提供托管与非托管数据类型之间的数据转换，这称为 `marshaling`（封送）。封送信息保存在 `FieldMarshal` 元数据表中，该表在第 9 章中介绍。封送信息可以与 `Field` 和 `Param` 元数据记录相关联。

### Blittable 类型

有一类重要的托管数据类型直接对应于非托管类型，不需要在托管和非托管代码边界之间进行数据转换。这些类型称为 `blittable`，包括指针（*不是*引用）、函数指针、有符号和无符号整数类型以及浮点类型。仅包含 `blittable` 元素的格式化值类型（具有顺序布局或显式布局的值类型）也是 `blittable` 的。

#### 输入/输出参数

方法参数标志 `in` 和 `out` 可以被封送处理程序考虑（但不一定必须）。当考虑时，封送处理程序可以通过舍弃单向封送来优化过程。默认情况下，按引用传递的参数（包括对象引用但不包括对象本身）被假定为 `in`/`out` 参数，而按值传递的参数（包括对象本身——尽管托管对象原则上也是引用）被假定为 `in` 参数。此规则的例外是 `[mscorlib]System.Text.StringBuilder` 类（它始终被封送为 `in`/`out`），以及包含可被固定的可复制类型（blittable types）的类和数组——如果显式指定了 `in` 和 `out` 标志，即使按值传递，它们也可以进行双向封送。`StringBuilder` 类用于表示非托管世界中的可变字符串，即可能在非托管方法内被修改的字符串（用 C/C++ 表示法，是 `char*` 而非 `const char*`）；这就是 `StringBuilder` 始终被封送为 `in`/`out` 的原因。

考虑到托管对象不一定会固定在某一位置，并且可能随时因垃圾回收器的工作而被移动，确保非托管调用的参数在调用过程中不会“游走”至关重要。这可以通过以下两种方式实现：

*   在调用期间固定对象（参见第 8 章中的“修饰符”一节），阻止垃圾回收器移动它。这对于在内存中具有固定布局（无论托管还是非托管代码均不变）的格式化、可复制的类实例执行此操作。
*   分配一些不可移动的内存，即 GC 堆之外的内存块。如果参数带有 `in` 标志，则将数据从实参封送到此不可移动内存中。调用方法时，将此内存作为参数传递。如果参数带有 `out` 标志，则在调用完成后，将此内存封送回原始实参。

第 10 章描述了方法参数显式封送定义的 ILAsm 语法。第 8 章讨论了显式封送定义中使用的本机类型。此处不再重复这些信息，而是讨论一些有趣的封送案例。

#### 字符串封送

字符串封送至少在三个地方定义：在 `TypeDef` 的字符串转换标志（`ansi`、`unicode` 或 `autochar`）中；在 `P/Invoke` 实现映射的类似标志中；以及在 `marshal(...)` 子句中——分别针对给定类的所有方法的所有参数、给定方法的所有参数以及具体的一个参数。低层规范覆盖高层规范。

作为方法参数，托管字符串（`System.String` 类的实例）可以封送为以下本机类型：

*   `lpstr`，指向以零结尾的 ANSI 字符串的指针
*   `lpwstr`，指向以零结尾的 Unicode 字符串的指针
*   `lptstr`，指向以零结尾的 ANSI 或 Unicode 字符串的指针（取决于平台）
*   `bstr`，带有前置长度的 Unicode Visual Basic 风格字符串
*   `ansi bstr`，带有前置长度的 ANSI Visual Basic 风格字符串
*   `tbstr`，带有前置长度的 ANSI 或 Unicode Visual Basic 风格字符串（取决于平台）

COM 包装器仅将字符串参数封送为 `lpstr`、`lpwstr` 或 `bstr`。其他非托管字符串类型不与 COM 兼容。

有时，需要将字符串缓冲区传递给非托管方法，以便用某些特定内容填充。在这种情况下，按值传递字符串是无效的，因为被调用方法无法修改字符串内容——即使字符串作为 `in`/`out` 参数传递（在托管世界中，字符串是不可变的：一旦创建了字符串对象，就无法更改）。按引用传递字符串无法将缓冲区初始化为所需长度。解决方案是：不传递 `string`（`System.String` 的实例），而是传递 `System.Text.StringBuilder` 的实例，并将其初始化为所需长度：

```
.typedef[mscorlib]System.Text.StringBuilder as StrB
.method public static pinvokeimpl("user32.dll" stdcall)
   int32 GetWindowText(int32 hndl,
                       class StrB s, // 默认封送：ANSI
                       int32 nMaxLen) { }
.method public static string GetWText(int32 hndl) {
   .locals init(class StrB sb )
   ldc.i4 1024   // 缓冲区大小
   newobj instance void StrB::.ctor(int32)
   stloc.0
   ldarg.0       // 将 hndl 加载到堆栈
   ldloc.0       // 将 StringBuilder 实例加载到堆栈
   ldc.i4 1024   // 再次加载缓冲区大小
   call int32 GetWindowText(int32,
              class StrB,
              int32)
   pop           // 丢弃 GetWindowText 的返回值
   ldloc.0       // 将已填充的 StringBuilder 实例加载到堆栈
   call instance string StrB::ToString()
                 // 结果字符串长度小于 1024
   ret
}
```

值类型的字符串字段被封送为 `lpstr`、`lpwstr`、`lptstr`、`bstr` 或 `fixed sysstring[<`size`>]`（后者是固定长度的 ANSI 或 Unicode 字符数组，具体取决于字段父级 `TypeDef` 的字符串转换标志以及字段的封送规范（如果指定））。

#### 对象封送

本节中的“对象”指的是保存在参数、字段或类型为 `System.Object` 的函数返回值中的引用类型实例。对象（这些引用类型的实例，实际上被强制转换为 `System.Object`）被封送为 `struct`（转换为 COM 风格的变体类型）、`interface`（尽可能转换为 `IDispatch`，否则转换为 `IUnknown`）、`iunknown`（转换为 `IUnknown`）或 `idispatch`（转换为 `IDispatch`）。默认封送方式为 `struct`。

当对象作为 `struct` 封送到 COM 变体时，变体的类型可以通过三种方式识别。首先，被封送的对象可能属于也可能不属于表 18-1（#9781430267614_Ch18.xhtml#Tab1）中列出的精英系统对象组（所有列出的类型均属于 `System` 命名空间）。如果该对象不属于这个“上流社会”，它仍然可能实现 `[mscorlib]System.IConvertible` 接口。


如果是这样，封送拆收器就会调用其 `GetTypeCode()` 方法，该方法返回变体类型。如果对象既不从属于也不实现这些接口，则正式宣告其运气不佳，变体类型将被设置为 `VT_UNKNOWN`。表 18-1。托管对象与 COM 变体之间的双向封送处理

| 被编组的对象类型... | ... COM 变体类型... | 编组到的对象类型 |
| --- | --- | --- |
| 空引用 | `VT_EMPTY` | 空引用 |
| `DBNull` | `VT_NULL` | `DBNull` |
| `Runtime.InteropServices.ErrorWrapper` | `VT_ERROR` | `UInt32` |
| `Reflection.Missing` | `VT_ERROR` with `E_PARAMNOTFOUND` | `UInt32` |
| `Runtime.InteropServices.DispatchWrapper` | `VT_DISPATCH` | `___ComObject` 或空引用（如果变体值为空） |
| `Runtime.InteropServices.UnknownWrapper` | `VT_UNKNOWN` | `___ComObject` 或空引用（如果变体值为空） |
| `Runtime.InteropServices.CurrencyWrapper` | `VT_CY` | `Decimal` |
| `Boolean` | `VT_BOOL` | `Boolean` |
| `Sbyte` | `VT_I1` | `Sbyte` |
| `Byte` | `VT_UI1` | `Byte` |
| `Int16` | `VT_I2` | `Int16` |
| `UInt16` | `VT_UI2` | `UInt16` |
| `Int32` | `VT_I4` | `Int32` |
| `UInt32` | `VT_UI4` | `UInt32` |
| `Int64` | `VT_I8` | `Int64` |
| `UInt64` | `VT_UI8` | `UInt64` |
| `Single` | `VT_R4` | `Single` |
| `Double` | `VT_R8` | `Double` |
| `Decimal` | `VT_DECIMAL` | `Decimal` |
| `DateTime` | `VT_DATE` | `DateTime` |
| `String` | `VT_BSTR` | `String` |
| `IntPtr` | `VT_INT` | `Int32` |
| `UintPtr` | `VT_UINT` | `UInt32` |
| `Array` | `VT_ARRAY` | `Array` |

如果你想知道为什么应该使用 `System.Int16` 和 `System.Boolean` 而不是 `int16` 和 `bool`，我应该提醒你，我们的讨论涉及的是*对象*的转换。

当托管对象通过引用传递给非托管代码时，封送拆收器会创建一个新的变体，并将对象引用的内容复制到这个变体中。非托管代码可以随意修改变体内容，当方法调用完成时，这些更改会被传播回引用的对象。如果在非托管代码中变体的类型发生了改变，那么更改的回传可能导致对象类型的改变，因此调用后你可能会发现自己得到的是不同类型的对象。当非托管代码调用托管方法并通过引用传递变体时，同样的事情也会发生（顺序相反）：在调用过程中变体的类型也可能被改变。

变体可以包含指向其值的指针，而不是值本身。（在这种情况下，变体的类型标志 `VT_BYREF` 会被设置。）这种“引用变体”以值方式传递给托管代码时，会被封送为一个托管对象，封送拆收器会自动解引用变体内容并检索实际的值。尽管它是引用类型，但变体仍以值方式传递，因此对托管代码中对象所做的任何更改都不会传播回原始变体。

如果一个“引用变体”通过引用传递给托管代码，它会被封送为一个对象引用，封送拆收器会解引用变体内容并将值复制到一个新构造的托管对象中。但在这种情况下，只有当更改没有导致变体类型发生变化时，这些更改才会被传播回非托管代码。如果更改确实影响了变体类型，封送拆收器就会抛出 `InvalidCast` 异常。

更多对象封送处理

对象总是通过 COM 包装器作为 COM 接口进行封送处理。每个托管类都可以被视为实现了一个隐式接口，该接口包含类的所有非私有成员。

当从程序集生成类型库时，会为每个可访问的托管类生成一个类接口和一个组件类（coclass）。类接口被标记为该组件类的默认接口。

公共语言运行时为每个公开的托管类实例生成的 CCW（COM 可调用包装器）也会实现该类未显式实现的其他接口。特别地，CCW 会自动实现 `IUnknown` 和 `IDispatch`。

当从类型库生成互操作程序集时，类型库中的组件类会被转换为托管类。这些类的成员集由组件类的默认接口定义。

运行时为 COM 类的特定实例生成的 RCW（运行时可调用包装器）表示该实例，而不是该实例公开的特定接口。因此，RCW 必须实现 COM 对象公开的所有接口。这意味着 COM 对象本身的标识必须由其某个接口来确定，因为 COM 对象不是作为方法参数传递的，而是传递它们的接口。为此，运行时会在传入的接口上查询 `IProvideClassInfo2`。如果该接口不可用，运行时则查询 `IProvideClassInfo`。只要两个接口中有一个可用，运行时就会通过调用 `IProvideClassInfo2::GetGUID()` 或 `IProvideClassInfo::GetClassInfo()` 方法，获取公开该接口的 COM 类的类标识符（CLSID），并利用它从注册表中检索该 COM 类的完整信息。如果这一系列操作失败，运行时会实例化一个通用包装器 `System.ComObject`。

数组封送处理

非托管数组可以是 COM 风格的安全数组（safe array），也可以是固定长度或可变长度的 C 风格数组。这两种数组都会被封送到托管向量（vector），其中数组的非托管元素类型会被封送到向量的相应托管元素类型。例如，`BSTR` 的安全数组会被封送为 `string[]`。

安全数组携带的秩（rank）和边界信息在转换过程中会丢失。如果这些信息对于正确的接口交互至关重要，则再次需要手动干预：必须对从 COM 类型库生成的互操作程序集进行反汇编，手动编辑数组定义，然后重新汇编该程序集。例如，如果一个三维的 `BSTR` 安全数组被封送为 `string[]`，则必须将相应的类型手动编辑为 `string[0...,0...,0...]` 以恢复数组的秩。

C 风格数组可以具有固定长度，也可以由方法的另一个参数指定长度，或者两者结合，总长度为固定（基）长度与长度参数值之和。可以为封送拆收器指定基长度和长度参数的从零开始的序号，以便分配适当大小的向量。第 8 章描述了用于指定数组长度的 ILAsm 语法。例如，

```
// 数组长度固定为 128
.method public static pinvokeimpl("unmanaged.dll" stdcall)
   void Foo(string[] marshal(bstr[128]) StrArray) {}

// 数组长度由 arrLen（参数 #1）指定
.method public static pinvokeimpl("unmanaged.dll" stdcall)
   void Boo(string[] marshal(bstr[+1]) StrArray, int32arrLen) {}

// 基长度为 128，附加长度由 moreLen 指定
.method public static pinvokeimpl("unmanaged.dll" stdcall)
   void Goo(int32moreLen, string[] marshal(bstr[128+0]) StrArray) {}
```

托管向量和数组可以作为安全数组或 C 风格数组封送到非托管代码。作为安全数组封送可以保留托管数组的秩和边界信息。当托管数组作为 C 风格数组封送时，这些信息会丢失。向量的向量（例如 `int32[][]`）无法被封送。

委托封送处理

委托通过 COM 包装器作为接口进行封送，通过 `P/Invoke` 存根（thunk）作为非托管函数指针进行封送。类型库 `Mscorlib.tlb` 定义了 `Delegate` 接口，该接口在 COM 世界中表示委托。



## 该接口公开了 `DynamicInvoke` 方法，允许 COM 代码调用托管的委托方法。将委托封送为非托管函数指针存在一定风险。非托管代码可能会“留待以后使用”而缓存收到的回调指针。这种缓存在非托管侧的引用并不算作对委托的有效引用，因此垃圾回收器可能会在非托管侧尚未完成回调使用之前就销毁该委托。调用方的托管代码必须采取措施确保委托在非托管代码交互完成前不会被回收，例如将委托引用存储在字段或固定的局部变量中。

## 与 Windows 运行时的互操作

Windows 8 操作系统引入了一个新的编程平台：Windows 运行时，简称 WinRT（*不是* Windows RT！）。它是一种针对 TIFKAM（曾用名 Metro 的接口）应用程序的应用程序架构，运行在沙盒环境中，同时支持 x86 和 ARM 处理器架构。就是你从 Windows 应用商店获取的那些应用。Windows Phone 8 操作系统也有自己的 WinRT 实现：Windows Phone 运行时。

WinRT 本身是非托管的、基于 COM 的，其各个组件之间以及应用程序与 WinRT 之间的所有交互都是通过 COM 对象进行的，而不是通过老式的 Win32 API。

由于 WinRT 基于 COM 且面向对象，它借用了 .NET 的一些做法：它使用 .NET 风格的元数据来描述 WinRT 组件或应用程序中的类型及其属性。WinRT 元数据的格式与 .NET 元数据完全相同，且 WinRT 元数据文件的结构与 .NET 程序集完全一致。

非托管组件（包括 WinRT 自身的库）会附带一些 `.winmd` 文件（PE 格式，与 `.exe` 或 `.dll` 文件类似），这些文件携带元数据但不包含代码；元数据中的所有方法都设置了 `runtime` 实现标志。实际上，非托管组件的 `.winmd` 文件等同于上述 `TlbImp` 工具生成的互操作程序集。

托管组件会被编译成单个 `.dll` 或 `.winmd` 文件，同时包含元数据和组件自身的代码。在这方面，这些程序集类似于从外部 COM 库调用 COM 对象的 .NET 程序集。

由于元数据格式相同，CLR 和 WinRT 可以无缝互操作。但格式相同并不意味内容相同。WinRT 和 .NET 具有不同的类型系统（例如，对于 WinRT，签名中的 `ELEMENT_TYPE_OBJECT` 表示接口 `IInspectable` 而不是 `System.Object`，`ELEMENT_TYPE_STRING` 表示 `HSTRING` 句柄而不是 `System.String`），因此 CLR v4.5 引入了一个名为“元数据适配器”的附加组件，用于将 WinRT 类型转换（或称“投影”）为 CLR 类型。

CLR 资深专家 Shawn Farkas 在 MSDN 杂志上发表了一篇非常精彩的文章，描述了 WinRT 与 CLR 之间的类型转换（`http://msdn.microsoft.com/en-us/magazine/jj651569.aspx`），我建议你阅读一下。

不过需要指出的是，虽然 WinRT 基于 COM 并通过相同的 `CCW`/`RCW` 机制与托管代码交互，但 WinRT 类的元数据与“经典”导入的 COM 类的元数据不同，封送处理是自动完成的，无需显式声明。之所以可能，是因为 WinRT 公开的所有类型都是已知的，所以 CLR 知道如何处理它们。（另一方面，“经典”COM 互操作之所以更灵活，恰恰是因为你可以按需定义封送处理方式。）

WinRT 程序集（无论是否包含代码）都在其 `Assembly` 记录上设置了 `windowsruntime` 标志。当引用一个 WinRT 程序集时，对应的 `AssemblyRef` 记录也会携带相同的标志。

需要类型转换的 WinRT 类和接口会携带 `windowsruntime` 标志。只有一部分 WinRT 程序集中的 `TypeDef` 会携带此标志。WinRT 程序集中的 `TypeDef` 均不带有 COM 包装器特有的 `import` 标志特性。

WinRT 程序集的类和方法没有与之关联的显式封送信息。

.NET 元数据与 WinRT 元数据的关键区别在于通用元数据头中的版本字符串（我在第 5 章中讲过，但我不能指望你还记得）。在 .NET 元数据中，该字符串以“v”开头，后跟一个三部分的版本号，例如“v4.0.30319”。在 WinRT 元数据中，版本字符串以“WindowsRuntime”开头，例如“WindowsRuntime 1.2;Native code 1.2”。CLR 正是通过这种方式区分 WinRT 元数据和“普通”.NET 元数据。因此，如果你决定对 `.winmd` 程序集进行往返操作（反编译后再重新编译），不要忘记使用 `IL Assembler` 的 `/MDV` 选项来设置版本字符串；否则你会得到一个带有奇怪扩展名的“普通”.NET 程序集。另外别忘了，这需要使用 v4.5 版本的汇编器和反汇编器。

## 将托管方法作为非托管代码的回调

在 `P/Invoke` 交互中，主动权必须来自托管代码一侧。整个过程从托管模式开始，然后调用非托管函数。然而，交互不能总是单向的；那样过于简单而无法实际使用。

许多非托管方法需要回调函数，托管代码必须能够提供这些函数。因此，有必要找到一种方法将托管方法的指针传递给非托管函数，使非托管函数能够调用托管方法。托管回调方法可能只是另一个非托管方法的 `P/Invoke` 存根，但这并无区别——它依然是一个托管方法。

将托管方法作为回调传递给非托管函数的方法涉及委托的使用。`P/Invoke` 存根将委托封送为非托管函数指针，这使得它们适合此任务。

让我们看一个示例，回顾委托如何用于指定回调。你可以在 Apress 网站上找到这个示例 `Callback.il`。该示例实现了一个简单的程序，使用著名的 C 函数 `qsort`（通过 `P/Invoke` 调用）以升序对 15 个整数值进行排序。它与之前遇到的 `P/Invoke` 调用的不同之处在于，`qsort` 需要一个回调函数来比较排序数组中的两个元素，从而定义排序顺序。

还是让示例自己说话吧：

```
// 我无法将托管方法指针直接传递给非托管函数，
// 连 ldftn 指令也帮不了我。
// 这个委托将作为一个合适的载体。
.class public sealed CompareDelegate
       extends [mscorlib]System.MulticastDelegate {
    .method public specialname
            void  .ctor(object Object,
                                 native uint MethodPtr)
                                 runtime{}
    
    // 注意 Invoke 签名上的 modopt 修饰符——它非常重要。
    // 如果没有它，回调函数的调用约定会被封送为 stdcall（被调用方清理堆栈）。
    // 但 qsort 期望回调函数具有 cdecl 调用约定（调用方清理堆栈）。
    // 如果我们提供 stdcall 调用约定的回调，qsort 会破坏堆栈并导致内存访问冲突。
    // 你可以尝试注释掉 modopt 这一行，看看会发生什么。
    // 另外注意，modopt 修饰符是放在委托的 Invoke 签名上，而不是委托方法的签名上。
    .method public virtual int32
        modopt([mscorlib]System.Runtime.CompilerServices.CallConvCdecl)
            Invoke(void*, void*) runtime{}
    
    // 好吧，我在这里其实不需要异步调用，
    // 但，你知道的，法律虽严，终究是法。
    .method public newslot virtual
            class [mscorlib]System.
```



### 托管方法作为非托管导出

```
IAsyncResult               BeginInvoke(object,                           class[mscorlib]System.AsyncCallback,                           object) runtime{}      .method public newslot virtual            void  EndInvoke(class[mscorlib]System.IAsyncResult)                  runtime{} }   // 本次的主角：qsort 函数。 .method public static pinvokeimpl("msvcrt.dll" ansi cdecl)    void qsort(void*, int32, int32, class CompareDelegate) preservesig{}   // 这是我将作为回调提供给 qsort 的比较方法。 // 还有比比较两个整数更简单的吗？ .method public static int32compInt32(void* arg1, void* arg2) {    // return(*arg1 - *arg2);    ldarg.0    ldind.i4    ldarg.1    ldind.i4    sub    ret }   // 现在，让我们开始吧。 .method public static void Exec() {    .entrypoint    .locals init(class CompareDelegate)      // 打印未排序的值。    ldstr"Before Sorting:\n"    call vararg int32printf(string)    pop    ldsflda valuetype SixtyBytes DataToSort    ldc.i4.s15    call void printInt32(void*, int32)      // 创建委托。    // 空对象引用表示全局方法。    ldnull    ldftn int32compInt32(void*, void*)    newobj instance void       CompareDelegate:: .ctor(object, native uint)    stloc.0      // 调用 qsort。    ldsflda valuetype SixtyBytes DataToSort// 指向数据的指针    ldc.i4.s 15// 要排序的项数    ldc.i4.4    // 单个项的大小    ldloc.0     // 回调函数指针（委托）    call void qsort(void*, int32, int32, class CompareDelegate)      // 打印排序后的值。    ldstr"After Sorting:\n"    call vararg int32printf(string)    pop    ldsflda valuetype SixtyBytes DataToSort    ldc.i4.s15    call void printInt32(void*, int32)      ret }
```

将托管方法公开为非托管导出的方式，为非托管、非 COM 客户端消费托管服务提供了途径。事实上，这项技术向非托管客户端展现了托管世界的全部魅力——包括其安全且类型安全的计算能力，以及丰富的类库。

当然，托管方法本身并非直接导出。相反，由公共语言运行时自动创建的逆向 `P/Invoke` 转换存根（thunk）被导出。这些存根提供了与“传统”`P/Invoke` 存根相同的封送处理功能，但方向相反。

为了将托管方法公开为非托管导出，IL 汇编器会构建一个 v-table（虚表）、一个 v-table 修正（`VTableFixup`）表以及一组非托管导出表，其中包括导出地址表、名称指针表、序号表、导出名称表和导出目录表。第 4 章讨论了所有这些表、它们的结构以及在托管 PE 文件中的位置。现在，让我们看看具体是如何实现的。

`VTableFixup` 表是一个 `VTableFixup` 描述符数组，每个描述符带有一个 v-table 项的 RVA、该项中的槽位数，以及表示每个槽位大小（32 位或 64 位）和该项任何特殊特性的二进制标志。其中一项特殊特性是创建要公开给非托管客户端的封送处理存根。

托管模块的 v-table 和 `VTableFixup` 表有两个用途。其一是提供模块内托管/非托管代码互操作（此用途仅对 VC++ 编译器——唯一能生成混合代码模块的编译器——有意义）。其二是为托管方法的非托管导出提供手段。

PE 文件中 v-table 的每个槽位都带有其所代表的托管方法的令牌。在运行时，相应方法被编译为本机代码后，v-table 修正将被执行，用编译后方法的实际地址替换方法令牌。

ILAsm 中 v-table 修正定义的语法为：

```
vtfixup[<num_slots>] <flags> at<data_label>
```

其中方括号是定义的一部分，并不表示 `<num_slots>` 是可选的。`<num_slots>` 是一个整数常量，表示组合成一个 v-table 项的槽位数，因为它们的标志相同。这种组合除了节省空间外没有其他作用——你可以每个项只发出一个槽位，但那样你就需要发出与槽位数一样多的 v-table 修正。

定义中指定的标志可以是以下列表中的：

*   `int32`：该 v-table 项中的每个槽位宽度为 4 字节（32 位目标平台）。
*   `int64`：该 v-table 项中的每个槽位宽度为 8 字节（64 位目标平台）。`int32` 和 `int64` 标志互斥。
*   `fromunmanaged`：该项将被非托管代码调用，因此运行时必须创建封送处理存根。
*   `callmostderived`：此标志当前未使用。

`.vtfixup` 声明的出现顺序定义了 `VTableFixup` 表中相应 VTableFixup 描述符的顺序。

v-table 项简单地定义为数据项。注意 v-table 必须是连续的——也就是说，v-table 项的数据定义必须彼此紧邻。

例如：

```
...
.vtfixup[1] int32 fromunmanaged at VT_01
...
.vtfixup[1] int32 at VT_02
...
.data VT_01 = int32(0x0600001A)
.data VT_02 = int32(0x0600001B)
...
```

表示方法令牌的实际数据由 IL 汇编器自动生成并放置在指定的 v-table 槽位中。为此，需要指明哪个 v-table 槽位代表哪个方法。ILAsm 提供了 `.vtentry` 指令用于此目的，其语法为：

```
.vtentry<entry_number> : <slot_number>
```

其中 `<entry_number>` 和 `<slot_number>` 是从 1 开始的整数常量。`.vtentry` 指令放在相应方法的作用域内，如下代码所示：

```
...
.vtfixup[1] int32 fromunmanaged at VT_01
...
.method public static void Foo() {
    .vtentry 1:1  // 项 1，槽位 1
    ...
}
...
.data VT_01 = int32(0)  // 该槽位将被自动填充。
...
```

#### 导出表组

导出表组（在托管和非托管模块中）由五个表组成：

*   **导出地址表**（EAT），包含导出非托管函数的 RVA。
*   **导出名称表**（ENT），包含导出函数的名称。
*   **名称指针表**（NPT）和**序号表**（OT），两者共同构成一个查找表，按名称的词典顺序对导出函数进行重排。在特殊情况下，如果非托管模块仅按序号导出其方法，则 ENT、NPT 和 OT 可能缺失。托管模块总是按名称导出其方法。
*   **导出目录表**，包含其他四个表的位置和大小信息。

导出目录表本身的位置和大小信息位于 PE 标头中 16 个数据目录的第一个。图 18-2 展示了导出表组的结构。

![9781430267614_Fig18-02.jpg](img/9781430267614_Fig18-02.jpg)

图 18-2 导出表组的结构

在非托管 PE 文件中，EAT 包含导出非托管方法的 RVA。在托管 PE 文件中，情况更为复杂。EAT 不能包含托管方法的 RVA，因为导出的并非托管方法本身，而是它们在运行时生成的封送处理存根。

寻址尚未创建的存根的唯一方法，是在 v-table 项中为导出的托管方法定义一个槽位，并为该项定义一个带有 `fromunmanaged` 标志的 `VTableFixup` 描述符。


在本文情况下，v-table 槽位（被导出方法的一个 token）的内容在运行时被替换为调度 thunk 的地址。（如果未指定 `fromunmanaged` 标志，则不会创建 thunk，方法 token 会被替换为此方法的地址；但这不属于当前讨论的场景。）

对于每个导出方法，IL 汇编器会创建一个微小的本机桩代码（stub）——是的，你说对了：IL 汇编器*确实*会生成嵌入的本机代码——它包含 x86 指令 `jump indirect`（`0x25FF`），后面跟着为该导出方法分配的 v-table 槽位的 RVA。IL 汇编器 2.0 或更高版本为 X64 或 Itanium 目标生成的本地桩代码，形式上当然有所不同，但功能类似：它们执行间接跳转。EAT 中包含这些微小桩代码的 RVA。

跳转桩代码的生成使得模块严格依赖于特定平台，但当你选择 v-table 槽位的宽度（4 或 8 字节）时，你的模块就已经是平台相关的了。

这些微小的桩代码是必要的，因为一旦操作系统加载 PE 文件，EAT 就必须包含导出方法的固定地址。否则，非托管客户端就无法将其导入地址表（IAT）中的条目与托管模块的 EAT 中的条目对应起来。在文件被加载时，方法或其 thunk 的地址还不存在。但微小的桩代码是存在的，并且有固定的地址。诚然，在那一刻它们无法执行任何有意义的跳转，因为它们所引用的 v-table 槽位中包含的是方法 token 而不是地址。但等到桩代码被调用时，方法和 thunk 已经生成，v-table 槽位也会被修正，方法 token 被替换为 thunk 的地址。图 18-3 展示了这一场景。

![9781430267614_Fig18-03.jpg](img/9781430267614_Fig18-03.jpg)

图 18-3. 从 EAT 间接引用 v-table 条目

非托管导出要求在模块加载时执行重定位修正。当程序在 Microsoft Windows XP 或更高版本操作系统下运行时，这一要求可能会产生类似于 TLS 数据和 data on data 所遇到的问题。如第 4 章所述，如果设置了公共语言运行时头标志 `COMIMAGE_FLAGS_ILONLY`，OS 加载器会忽略 `.reloc` 节，重定位修正不会执行。为避免此问题，只要源代码中指定了 TLS 数据或 data on data，IL 汇编器就会自动将 `COMIMAGE_FLAGS_ILONLY` 标志替换为 `COMIMAGE_FLAGS_32BITREQUIRED`。遗憾的是，汇编器 1.0 和 1.1 版本在源代码中指定了非托管导出时未能自动执行此操作，因此必须使用指令 `.corflags 0x00000002` 显式设置运行时头标志。汇编器 2.0 及更高版本没有此缺陷；它们会自动移除 `ILONLY` 标志，然后，如果目标架构是 x86，则设置 `32BITREQUIRED` 标志。

ILAsm 中将方法声明为非托管导出的语法非常简单。

```
.export [<ordinal> ] as<export_name>
```

`<ordinal>` 是一个整数常量。`<export_name>` 为导出方法提供一个别名。在 ILAsm 1.0 和 1.1 版本中，即使方法以其自身名称导出，也必须指定 `<export_name>`。在 2.0 版本中则不需要。

`.export` 指令与 `.vtentry` 指令一同放在各自方法的作用域内，如下例所示：

```
...
.corflags 0x00000002
...
.vtfixup[1] int32 fromunmanaged at VT_01
...
.method public static void Foo() {
   .vtentry 1:1     // 条目 1，槽位 1
   .export [1] as Bar // 导出 #1，名称="Bar"
   ...
}
...
.data VT_01 = int32(0) // 该槽位将被自动填充。
...
```

前面图 18-2 中描述的小示例的源代码可能如下所示，该代码取自 Apress 网站上的示例文件 `YDD.il`：

```
.assembly extern mscorlib { auto}
.assembly YDD { }
.module YDD.dll
.corflags 0x00000002
.vtfixup[1] int32 fromunmanaged at VT_01 // 第一个 v-table 修复
.vtfixup[1] int32 fromunmanaged at VT_02 // 第二个 v-table 修复
.vtfixup[1] int32 fromunmanaged at VT_03 // 第三个 v-table 修复
.data VT_01 = int32(0)         // 第一个 v-table 条目
.data VT_02 = int32(0)         // 第二个 v-table 条目
.data VT_03 = int32(0)         // 第三个 v-table 条目
.method public static void Yabba() {
   .vtentry 1:1
   .export [1]
   ldstr "Yabba"
   call void [mscorlib]System.Console::WriteLine(string)
   ret
}
.method public static void Dabba() {
   .vtentry 2:1
   .export [2]
   ldstr "Dabba"
   call void [mscorlib]System.Console::WriteLine(string)
   ret
}
.method public static void Doo() {
   .vtentry 3:1
   .export [3]
   ldstr "Doo!"
   call void [mscorlib]System.Console::WriteLine(string)
   ret
}
```

现在你可以将示例编译成一个托管 DLL（记得使用 IL 汇编器的 `/DLL` 命令行选项），然后编写一个简单的非托管程序来调用此 DLL 中的方法。这个非托管程序可以用任何非托管编译器构建——例如，如果你还能找到的话，Microsoft Visual C++ 6——但别忘了，除非安装了 .NET Framework，否则 `YDD.dll` 无法运行。它仍然是一个托管程序集，即使你的非托管程序对此一无所知。

你可能已经注意到，示例中所有的 `.vtfixup` 指令都带有相同的标志。这意味着三个单槽位的 v-table 条目可以合并为一个三槽位的条目：

```
.vtfixup[3] int32 fromunmanaged at VT_01
.data VT_01 = int32(0)[3]
```

然后，`Dabba` 和 `Doo` 方法的 `.vtentry` 指令必须分别改为 `.vtentry 1:2` 和 `.vtentry 1:3`。

关于这个示例，还有几点值得补充说明。第一，最佳实践是在源代码的开头、在任何方法或其他数据常量定义之前，定义所有的 VTableFixup 和 v-table 条目。这样可以确保你不会尝试为方法分配一个不存在的 v-table 槽位，并且 v-table 是连续的。

第二，在示例中，导出序号与 v-table 条目编号相对应。实际上，这种对应关系并非必需。但如果你仅仅为了非托管导出而使用 v-table，保持这种对应关系以便于跟踪你的 v-table 槽位，也不是个坏主意。将同一个 v-table 槽位或同一个导出序号分配给两个不同的方法，对你没有任何好处。

第三，你应该记住，导出序号是相对的。`Export Directory` 表有一个 `Base` 条目，其中包含导出序号的基础值。IL 汇编器会简单地找出整个源代码中 `.export` 指令使用的最小序号，并将这个序号赋给 `Base` 条目。如果你从 5 开始编号导出，并不意味着 EAT 的前四个条目将是未定义的。通常的做法是使用从 1 开始的导出序号。

此时此刻，如果你一直专注，你会问：“等一下！你讲的是面向不同平台的 v2.0+ IL 汇编器，同时你又在建议把平台特定的细节*直接写在源代码里*？！”

但我不确定你是否真的这么问了，所以我自己来提出这个问题。是的，如果你看一下示例 `YDD.il` 的代码，你会发现指令 `.corflags`、`.vtfixup` 和 `.data` 是平台特定的（这里是 x86 特定的），因此，要为例如 X64 平台生成 `YDD.DLL`，你需要修改源代码。这是个坏消息。

好消息是，IL 汇编器 v2.


## 0+ 完全不需要这些指令，只要`v-table`和`VTFixup`表仅用于非托管导出。只需在你希望导出到非托管世界的方法中指定`.export`指令，编译器就会自动生成标志、`v-table`及其修复表，并根据目标平台调整槽位大小：

```
.assembly extern mscorlib { auto}
.assembly YDD { }
.module YDD.dll
.method public static void Yabba() {
   .export[1]
   ldstr"Yabba"
   call void[mscorlib]System.Console::WriteLine(string)
   ret
}
.method public static void Dabba() {
   .export[2]
   ldstr"Dabba"
   call void[mscorlib]System.Console::WriteLine(string)
   ret
}
.method public static void Doo() {
   .export[3]
   ldstr"Doo!"
   call void[mscorlib]System.Console::WriteLine(string)
   ret
}
```

对于嵌入式“传统”非托管客户端（即混合代码模块中的非托管代码主动调用托管方法），托管/非托管代码互操作的方式与之前描述的外部“传统”非托管客户端类似。嵌入式情况更简单，因为不需要涉及导出表（调用代码就嵌入在本模块中），因此也无需生成跳转存根。所以在嵌入式非托管客户端的情况下，所有互操作都通过模块的`v-table`和`VTFixup`表完成，CLR 自动为反向`P/Invoke`（非托管代码调用托管代码）生成封送处理存根。顺便提醒一下，现有版本的 IL 汇编器无法生成混合代码模块。

### 小结

本章基于三个二分法讨论了六种托管/非托管代码互操作的可能场景：COM 互操作与“传统”互操作、非托管代码作为客户端（调用方）与非托管代码作为服务器（被调用方）、外部非托管代码（位于不同模块）与嵌入式非托管代码（位于同一模块）。按三个二分法本应有八种场景，但只有六种，因为 COM 互操作总是涉及外部非托管代码。

COM 互操作需要生成`RCW`（用于在托管世界中表示 COM 对象，COM 作为服务器）和`CCW`（用于向 COM 世界公开托管对象，COM 作为客户端）。`RCW`和`CCW`都由 CLR 在运行时生成，两者都有两个主要目的：跨托管/非托管边界封送参数，以及协调托管端的 GC 引用跟踪与非托管端的 COM 特定引用计数。

以非托管代码作为服务器的“传统”互操作基于平台调用机制（`P/Invoke`），并涉及封送处理存根的生成。这些封送处理存根由 CLR 根据实现映射元数据（`ImplMap`表）和被调用方法的签名在运行时自动生成。

以非托管代码作为客户端的“传统”互操作基于反向`P/Invoke`机制，同样涉及封送处理存根的生成。这种互操作通过模块的`v-table`和`VTFixup`表进行，封送处理存根由 CLR 根据存储在这些表（不属于元数据）中的数据以及被调用方法的签名在运行时自动生成。对于外部“传统”非托管客户端，非托管导出表和非托管跳转存根必须由编译器生成并持久化到托管模块中。

混合代码模块内的“传统”互操作称为`IJW`，目前（迄今为止）特定于 VC++编译器，因为没有其他编译器（到目前为止）能够生成混合代码模块。

## 第 19 章

![图片](img/frontdot.jpg)

### 多语言项目

Microsoft .NET 范式本质上就是多语言的。你可以从一个由其他人生成的程序集中声明的类派生自己的类，无需担心你使用的语言与编写该程序集的语言之间的关系。你可以创建一个多模块程序集，每个模块用不同语言编写。

然而，不容易做到的是用不同语言构建单模块程序集。这意味着一旦你为单模块程序集选择了一种开发语言，就必须接受该语言的所有限制。

`ILAsm`提供了一种解决此问题的方法。`ILAsm`作为一种面向平台且意识形态中立的语言，为高级纯 IL 语言提供了自然的公共基础。因此，`ILAsm`可以用作多语言项目的中间阶段。大多数高级语言编译器实际上并不使用`ILAsm`作为其基础语言，但通过使用 IL 反汇编器可以轻松解决这个问题。

### IL 反汇编器

IL 反汇编工具`ILDASM.EXE`随.NET Framework SDK 一起发布，是从事.NET 程序开发的开发者中最流行的工具之一。几乎所有关于.NET 主题的书籍至少都会提及`ILDASM`并简要描述其功能。

我认为，`ILAsm`至少有一半的强大之处在于 IL 汇编器和反汇编器构成了完美互补的一对，并且 IL 反汇编器的输出可以直接输入给 IL 汇编器。IL 反汇编器和汇编器共同构成了一个用于序列化和反序列化托管 PE 文件的工具集。在反汇编和重新汇编之间，你可以对托管 PE 文件的序列化（文本）表示做些什么，只受限于你的想象力。

`ILDASM`是一个双模式应用程序——也就是说，它既可以作为控制台应用程序运行，也可以作为 GUI 应用程序运行。两个`ILDASM`命令行选项——`/OUT:<file_name>`和`/TEXT`——设置反汇编器的模式。如果指定了`/TEXT`或`/OUT:CON`，`ILDASM`会将反汇编文本输出到启动它的控制台窗口。如果指定了`/OUT:<file_name>`，`ILDASM`会将反汇编文本转储到指定文件中。如果既未指定`/TEXT`也未指定`/OUT`，`ILDASM`将切换到图形模式。

`ILDASM`的图形用户界面相当简洁且功能明确。被反汇编的模块以树形结构表示：模块本身显示为根节点；命名空间和类显示为树节点；成员（方法、字段、事件和属性）显示为树叶。双击树叶会显示一个反汇编窗口，其中包含模块对应项的`ILAsm`源代码文本，如图 19-1 所示。

![9781430267614_Fig19-01.jpg](img/9781430267614_Fig19-01.jpg)

图 19-1. 图形模式下的 IL 反汇编器

树节点`MANIFEST`对应所有模块级信息，包括清单元数据、模块元数据和 v-table 修复表。

每个表示类型的树节点都有提供该类型信息的特殊树叶：一个`class`叶、一个`extends`叶（如果该类型派生自另一类型），以及每个实现接口对应的一个`implements`叶。双击`class`叶会显示一个反汇编窗口，其中包含完整的类信息（类成员的反汇编除外）。双击`extends`叶或`implements`叶，如果当前模块中定义了相应的类或接口，则树视图中的光标会移动到该类或接口。

反汇编器提供了多种查看选项，允许你控制反汇编文本的呈现方式。在图形模式下，这些选项出现在“视图”菜单中，如图 19-2 所示。

![9781430267614_Fig19-02.jpg](img/9781430267614_Fig19-02.jpg)

图 19-2.



反汇编器查看选项 在 ILDASM 图形模式下打开的模块可以转储到文件，但不能转储到控制台窗口。要将模块转储到文件，请选择“File ~TRA Dump”，按图 19-3 所示设置转储选项，然后单击“确定”。在显示的“另存为”对话框中，指定目录和输出文件名。要将完全展开的树视图的文本表示转储到指定文件，请选择“File ~TRA DumpTree”。

![9781430267614_Fig19-03.jpg](img/9781430267614_Fig19-03.jpg)

图 19-3 选择文件转储选项

![image](img/sq.jpg) **注意** 出于此处不讨论的原因，反汇编器 1.0 和 1.1 版本默认并未提供所有可用的查看选项。要访问所有选项，必须使用 `/ADVANCED`（或 `/ADV`，因为 `ILDASM` 选项仅通过前三个字符识别）命令行选项。某些选项仅在高级模式下可用。其中，`/METAINFO` 选项组（提供模块元数据的各种摘要）非常有用。

反汇编器 2.0 版本默认提供所有可用的查看（或转储）选项，不再需要 `/ADV` 命令行选项。

图 19-3 中显示的所有反汇编选项都可以作为 `ILDASM` 的命令行选项使用，但反之则不完全成立。附录 D 包含所有命令行选项的完整列表。以下列表仅重点关注这些选项中最重要的部分：

*   `/UTF8` 和 `/UNICODE` 选项设置输出文件的编码。默认编码为 ANSI。
*   `/TOKENS` 选项在反汇编文本中以注释形式包含十六进制令牌值。
*   `/BYTES` 选项在反汇编文本中以注释形式包含 IL 指令的十六进制表示。
*   `/ITEM=<item_description>` 选项将反汇编限制为指定项：一个类或一个方法。例如，`/ITEM="Foo"` 转储 `Foo` 类及其所有成员；`/ITEM="Foo::Bar"` 转储 `Foo` 类中所有名为 `Bar` 的方法；`/ITEM="Foo::Bar(int32(int32, string))"` 转储方法 `int32 Foo::Bar(int32, string)`。如果在图形模式下调用反汇编器，此选项无效。遗憾的是，在 `ILDASM` 2.0 版本中读取此选项存在问题，要使该选项正常工作，需要省略最后一个右括号：`/ITEM="Foo::Bar(int32(int32, string)"`。此问题在 1.0 和 1.1 版本中不存在。如果你决定使用此选项，我谨对由此造成的不便表示歉意。
*   `/VISIBILITY=<vis>[+<vis>*]` 选项将反汇编限制为具有指定可见性和可访问性标志的项。`<vis>` 子选项是所有可能可见性和可访问性标志的三个字母缩写：

    *   `PUB`: Public（公共）
    *   `PRI`: Private（私有）
    *   `FAM`: Family（家族）
    *   `ASM`: Assembly（程序集）
    *   `FAA`: Family and assembly（家族和程序集）
    *   `FOA`: Family or assembly（家族或程序集）
    *   `PSC`: Private scope（私有作用域）

    例如，`/VIS=PUB+FAM+FOA` 将反汇编输出限制为可从程序集外部访问的那些项。

*   `/NOIL` 选项禁止输出 `ILAsm` 源代码文本。当你感兴趣的不是反汇编，而是文件统计、元数据摘要、头转储等时，可以使用此选项。如果在图形模式下调用反汇编器，此选项无效。
*   `/RAWEH` 选项强制所有结构化异常处理子句以规范（标签）形式在每个方法作用域的末尾转储。
*   `/LINENUM` 选项在反汇编文本中包含 `.language` 和 `.line` 指令，以便重新汇编的代码可以绑定到原始源文件，而不是 `ILAsm` 源文件。（本章后面的“在调试模式下编译”一节详细讨论了这些指令的使用。
) 如果正在反汇编的 PE 文件没有附带包含所有调试信息（包括源文件名和序列点，将源代码行绑定到 IL 中的偏移量）的 PDB 文件，则此选项无效。
*   `/NOBAR` 选项禁止显示反汇编进度的弹出窗口。如果从批处理文件中调用反汇编器作为后台自动运行过程的一部分，此选项很有用。
*   `/METAINFO[=<met_opt>]` 选项转储元数据摘要。`<met_opt>` 子选项指示此摘要的具体内容。

    *   `HEX`: 添加签名的十六进制表示。
    *   `CSV`: 提供字符串堆、blob 堆、`GUID` 堆的大小，以及元数据表的大小及其记录计数。
    *   `MDH`: 提供元数据头详细信息。
    *   `SCH`: 提供元数据头详细信息和架构信息。
    *   `RAW`: 提供元数据头详细信息、架构信息以及元数据表的原始内容。
    *   `HEA`: 提供所有堆的原始转储。
    *   `UNR`: 提供未解析的方法引用和没有实现的方法定义的列表。
    *   `VAL`: 运行元数据验证。

与可见性子选项不同，元数据子选项不能使用加号连接。相反，允许多次出现 `/METAINFO` 选项以设置多个子选项，例如 `ildasm /noil /met=hex /met=mdh MyModule.dll /out:MyModule.txt`。

所有这些选项都通过其前三个字符识别（例如 `/NOBAR` 等同于 `/NOB`），并且不区分大小写（`/NOB` 等同于 `/nob`）。冒号（`:`）和等号（`=`）可以互换；例如，`/vis=pub` 等同于 `/vis:pub`。最后，选项前缀可以是斜杠（`/`）或减号（`–`），因此 `/nob` 等同于 `–nob`。（你看，我是多样性理念的忠实粉丝。）

当 PE 文件被完整反汇编到文件时，托管和非托管资源会自动保存到各自的文件中，以便汇编器在重新汇编期间可以拾取它们并合并到新的 PE 文件中。“完整”意味着没有指定 `/NOIL`、`/ITEM` 或 `/VIS` 选项，因为这些选项会导致部分反汇编，其文本不适合重新汇编。非托管资源保存到与输出文件（在 `/OUT` 选项中指定）同名且扩展名为 `.res` 的文件中。托管资源根据元数据中指定的托管资源名称（如果资源名称不适合用作文件名，则使用别名；详见第 6 章）保存到相应名称的文件中。当使用 `/TEXT` 或 `/OUT:CON` 选项将 PE 文件反汇编到控制台窗口时，不会保存资源文件。

## 往返原则

托管 PE 文件的往返包括两个步骤。第一步是将 PE 文件反汇编为 `ILAsm` 源文件以及托管和非托管资源文件，如下所示：

```
ildasm MyModule.dll /out:MyModule.il
```

往返的第二步是调用 `ILAsm` 编译器，根据反汇编器的输出结果生成一个新的 PE 文件，如下所示：

```
ilasm /dll MyModule.il /out:MyModuleRoundTripped.dll /res:MyModule.res
```

`ILAsm` 编译器的命令行选项在附录 D 中完整列出。这些选项中最重要的包括：

*   `/OUT:<file_name>` 选项指定生成的 PE 文件的名称。默认名称是第一个源文件的名称加上扩展名 `.dll` 或 `.exe`。
*   `/DLL` 选项创建一个动态链接库模块。默认是创建一个可执行（EXE）PE 文件。输出文件的扩展名无关紧要；如果指定 `/OUT:MyModule.



## 创造性的往返

如果生成了 `dll` 但忘记指定 `/DLL`，结果将是一个名为 `MyModule.dll` 的可执行 PE 文件（EXE）。你可以试着把这个 PE 文件卖给巴纳姆，但除此之外也做不了什么。

-   `/RES:<unmanaged_resource_file_name>` 选项指示编译器必须将指定的非托管资源文件合并到 PE 文件中。托管资源在 ILAsm 源代码中指定，由编译器自动获取；而非托管资源没有元数据表示形式，因此必须通过命令行选项显式指定。
-   `/DEBUG` 选项有两个作用：创建 PDB 文件，并将 `[mscorlib]System.Diagnostics.DebuggableAttribute` 自定义特性分配给 `Assembly` 或 `Module` 元数据记录。详见本章后面的“在调试模式下编译”。
-   `/KEY:<private_key_file_name>` 或 `/KEY:@<private_key_source_name>` 选项使 IL 汇编器使用指定的私钥对输出 PE 文件进行强名称签名。如果你正在对已强名称签名的原始模块进行往返，但没有私钥（换句话说，这是别人的程序集），则可以不签名该模块。在这种情况下，你只能将其用作私有程序集。如果决定不签名该模块，则必须删除或注释掉 `.assembly` 作用域中的 `.publickey` 指令。否则，你将生成一个延迟签名的程序集——即必须在编译之后、使用之前的某个时刻进行强名称签名的程序集。（或者，你也可以用自己的私钥签名原始模块，并宣称它从一开始就是你自己的程序集——但只有当你真正享受诉讼的乐趣时才这样做。）

托管 PE 文件中可能存在的一些项无法在往返中保留。例如，任何嵌入的本机代码都会丢失。这条规则的例外是编译期间自动生成的少量本机代码：公共语言运行时启动存根和非托管导出存根。严格来说，即使是这些微小片段也并非真正地往返：它们是重新生成的，而不是从反汇编中重现出来的。

另一个无法在往返中保留的项是“数据中的数据”，即包含另一个数据常量地址的数据常量。幸运的是，由于运行时对非托管指针的操作施加了严格限制，这类数据相当罕见且用处不大。在生成纯 IL 模块的编译器中，只有 ILAsm 编译器能够生成此类数据。

只有当原始 PE 文件附带的 PDB 文件可用时，局部变量名才能保留。局部变量名是调试信息的一部分，而不是元数据。

## 创造性的往返

简单的两步往返（仅涉及反汇编和重新汇编）并不是很有趣，除非你是在测试 IL 汇编器和反汇编器的往返能力。更有创意的方案涉及三个步骤：反汇编、*修改 ILAsm 源代码*，以及重新汇编。

一般来说，在这种创造性的往返中，你只能通过三种方式修改 ILAsm 源代码：

*   你可以以一种高级语言编译器（或工具）不允许的方式，更改由该编译器或工具生成的代码。从第 18 章中，你可能记得需要用“手动干预”来修正由 `Tlbimp.exe` 工具生成的互操作程序集。其他场景也可能需要编辑原始代码。例如，假设你不相信我说的话——公共语言运行时不允许重写 final 虚方法。你用一个 Microsoft Visual Basic 编写的测试程序，却发现编译器不允许你显式重写一个 final 方法。

没有显式重写时，编译器会自动设置重写方法的 `newslot` 标志，于是你的实验就泡汤了。然后你想起 ILAsm 编译器没有这种限制。你反汇编测试应用程序，移除 `newslot` 标志，重新汇编测试应用程序，运行它，结果发现我是对的。再举一个例子：假设你有一个用 C# 编写的优秀程序集，能做很多很棒的事，但你那些守旧的同事坚持认为，为了有用，你的程序集必须向非托管的遗留组件公开其功能。而那些组件实在太古老，甚至不使用 COM。这时你想起 ILAsm 允许你将托管方法导出为非托管入口点，然后……我觉得不需要继续解释了。

*   你可以添加用 ILAsm 编写的项，以扩展应用程序的功能，超越高级语言编译器的能力。例如，你可以为用 C# 编写的应用程序添加全局字段或方法。
*   最后，你可以反汇编多个模块，然后将它们重新汇编成一个模块。

### 使用类增强

当你希望向用高级语言编写的应用程序中添加用 ILAsm 编写的新组件时，ILAsm 特有的类增强技术会很有用。如果需要添加新类型，一个显而易见的解决方案是在单独的 ILAsm 源文件中声明这些类，然后反汇编你的应用程序，再连同这个额外的 `.il` 文件一起重新汇编。如果你需要向应用程序中定义的类型添加新成员，类增强允许你采用相同的方法。换句话说，你无需编辑应用程序的反汇编文本、在类型定义中插入新成员，因为你可以在一个单独的源文件中增强相应的类型定义。

例如，假设你希望在一个模块中定义的类 `X` 里拥有一个线程局部存储（TLS）映射字段，并在类 `Y`（也定义在同一模块中）里拥有一个 `vararg` 方法，但是你所选的高级语言不允许你指定这些项。你可以编写如下的修订文件 `Amend.il`：

```
.class X {
    .field public static int32 tlsField at TLSD001
}
.data tls TLSD001 = int32(1234)
.class Y {
    .method public vararg int64 Sum()
    {
        ...
    }
}
```

然后你可以反汇编原始的（不完整的）模块，并连同修订文件一起重新汇编：

```
ildasm MyApp.exe /out:MyApp.il
ilasm MyApp.il Amend.il
```

最后一行之所以如此简洁，是因为它使用了三个默认值：默认源文件扩展名（`.il`）、默认输出文件类型和扩展名（`.exe`），以及默认输出文件名（与第一个源文件同名）。

## 通过往返进行模块链接

现在假设你不是用 ILAsm 编写修订文件，而是用另一种高级语言编写，将其编译成一个模块，然后再反汇编它。你能做到吗？是的，你可以，这意味着往返可用于将多个模块链接在一起形成一个模块。只要所有模块都是纯 IL，用于编写每个模块的原始语言并不重要。模块必须是纯 IL，原因很简单：任何混合代码模块都会因为 IL 汇编器和反汇编器无法处理嵌入的本机代码而无法完成往返。

很久以前（我相信是在 2001 年）与我共事过的一位微软同事 Brad Abrams 编写了一个名为“Lame Linker”的小工具，它通过往返来执行托管模块链接。你可以在 GotDotNet 网站上查看这个工具：`www.gotdotnet.com/userarea/keywordsrch.aspx?keyword=Lame%20Link`。正如 Brad 所解释的，他称其链接器为“蹩脚”，是因为它没有优秀链接器的许多特性。无论蹩脚与否，这个链接器得到了相当广泛的使用，并被证明是一个有用的工具。



后来，我编写了另一个不那么蹩脚的模块链接器，名为 `ILLINK`，并再次作为示例发布在 GotDotNet 上。你可以在 Apress 网站上找到 `ILLINK` 的源代码。

通过往返过程链接多个模块的基本问题是，你不可避免地会遇到重复声明。当你在 `ILAsm` 中编写修订文件时，你不需要确保这些文件本身能够编译；它们必须与原始模块的反汇编代码一起编译。但是，你链接的每个模块*本身*已经被编译，并且其元数据的很大一部分与其他被链接模块的元数据重叠。

让我们审视一下不同元数据项的重复声明可能带来的影响。

应避免多个 `Assembly` 声明（`.assembly`）。只要程序集名称相同，IL 汇编器会忽略重复的 `Assembly` 声明；但如果后续任一声明指定的名称与第一个声明不同，编译器就会报错。

重复的 `AssemblyRef` 声明（`.assembly extern`）是无害的，IL 汇编器会忽略它们。`Module` 声明（`.module`）、`ModuleRef` 声明（`.module extern`）、`File` 声明（`.file`）和 `ExportedType` 声明（`.class extern`）也是如此。

应避免重复的 `ManifestResource` 声明（`.mresource`）。IL 汇编器不会为每个遇到的声明都发出一个新的 `ManifestResource` 记录，但会将每个 `.mresource` 声明对应的托管资源副本合并到输出 PE 文件中。生成的 PE 文件运行正常，但会变得臃肿。

必须避免重复的成员声明（`.field`、`.method`、`.event`、`.property`），因为它们会导致编译失败。重复成员声明仅在两种情况下发生：一是在一个模块中声明了一个私有类型，在另一个模块中声明了同名的私有类型，导致第二个类型声明被 IL 汇编器解释为第一个类型的修订，并且这两个类型恰好有同名同类型的成员；二是声明了同名同类型的全局字段或方法。这两种情况确实很容易发生：你在命名私有类型或全局字段/方法时通常不会太在意，因为它们只是模块的“内部事务”。但当你将多个模块链接成一个模块时，每个模块中的所有私有类型、全局字段和方法都会最终出现在结果模块中。

同样必须避免模块入口点（`.entrypoint`）的多次声明，因为它们也会导致编译失败。

如果你有多个原始模块使用了映射字段，应注意避免重复的数据声明。`ILDASM` 在反汇编每个原始模块时会自动生成数据标签——常规数据使用 `D_<data_RVA>`，TLS 数据使用 `T_<data_RVA>`——因此这些数据标签几乎一定会重叠。重复的数据标签会导致编译失败。

通过往返过程进行链接时需要注意的风险清单看似无穷无尽，但实际上所有这些限制都是合理的，并且在传统对象文件链接中也能找到类似情况。实际上，传统链接对重复定义更不宽容。而避免（或消除）危险的重复声明并非火箭科学。

我前面提到的那个蹩脚链接器只消除了多个 `Assembly` 声明，此外什么也没做。

`ILLINK` 则更复杂。

它将反汇编文件中的源代码行重新整理到“头部”和“尾部”临时文件中，清单声明和前置类声明（如果有）放入“头部”，类成员声明放入“尾部”，在此过程中消除被链接模块之间的重复声明和交叉引用，调整 v-table 条目索引和导出序号，并修改数据标签。欢迎你使用这个小小的工具（包括注释在内共 524 行 C 代码），甚至扩展它的功能。

无论何时，只要你想从多模块程序集或一组程序集创建单模块程序集，就需要进行模块链接。而且你最初如何获得该多模块程序集或一组程序集并不重要。也许你使用不同语言开发了不同模块；也许你将应用程序拆分为独立开发的子系统；又或许你为了独立开发而拆分应用程序，每个子系统的开发者选择了自己的开发语言。但你不希望将产品作为一组程序集和模块来*部署和维护*——那会很痛苦——所以你就遇到了现在的情况。

### ASMMETA：解决循环依赖

如果你需要用 C# 或 VB .NET（或两者）对一个多程序集项目（比如程序集 A、B 和 C）进行完全重建，并且存在循环依赖：A 引用 B，B 引用 C，C 引用 A，你该怎么办？C# 和 VB .NET 等高级编译器在编译一个程序集时，要求所有被引用的程序集必须存在。那么你该先编译哪个程序集？

请不要告诉我最好避免循环依赖。我完全同意。问题是，如果你已经遇到了，该怎么办？

这时就该 `ASMMETA` 工具登场了。`ASMMETA` 基于 IL 反汇编器，生成带有某些省略的 IL 汇编代码；具体来说，它不输出方法的实际 IL 代码（将方法体替换为单个 `ret` 指令），并且不输出类的私有成员。整个过程如下（见图 19-4）。

![9781430267614_Fig19-04.jpg](img/9781430267614_Fig19-04.jpg)

图 19-4. 使用 `ASMMETA` 工具解决循环依赖

1. 在开始重建之前，对现有的程序集 A、B 和 C 运行 `ASMMETA`，生成 IL 汇编代码文件。或者更好的做法是，取出上次生成程序集 A、B、C 时存放在安全位置的 IL 汇编代码文件。
2. 对 IL 汇编代码文件运行 IL 汇编器，生成虚拟程序集 A'、B' 和 C'。它们之所以是“虚拟”的，是因为这些是不完整的程序集：没有 IL 代码，无法运行。但是，所有与程序集标识、类结构以及可能被其他程序集引用的成员相关的元数据，都存在于这些虚拟程序集中。这使得虚拟程序集在高级编译器看来，与“真实”程序集完全一样。虚拟程序集之所以能够构建，是因为它们使用 IL 汇编器构建——与高级编译器不同，IL 汇编器在编译时不关心被引用的程序集是否存在。原因很简单：`ILAsm` 中的所有引用都是明确且完整的，因此编译器不需要打开并检查被引用的程序集来解决歧义或获取缺失数据。
3. 拥有了外形上与真实程序集完全相同的虚拟程序集后，你可以按任意顺序重建你的程序集 A、B 和 C。构建完成后，你可以对新程序集运行 `ASMMETA` 工具，并将生成的 IL 汇编代码文件存储起来以备将来使用。你还可以比较新旧 IL 汇编代码文件，以发现程序集“外部形态”的任何变化。


## ASMMETA 工具与往返处理

在微软构建 .NET Framework 和 Visual Studio 等大型复杂系统时，`ASMMETA` 工具以及前面描述的整个过程都得到了相当广泛的使用。`ASMMETA` 是一个内部工具，并不随 .NET Framework SDK 一起分发，但我相信你可以编写一个简单的工具来处理 IL 反汇编器的输出，去掉方法体（别忘了在每个方法体的位置插入一条 `ret` 指令！）和私有成员。你甚至可以直接使用 IL 反汇编器的“原始”输出，但去掉方法体有一个重要优势：它能使该工具具备处理混合代码程序集的能力。去掉方法体和私有成员的另一个好处是，没有了它们，通过比较 IL 汇编代码文件，你可以轻松发现程序集外部表现上的变化。

一个（类似“先有鸡还是先有蛋”的）问题仍未解答：最初的 IL 汇编代码文件从何而来？答案有两个。其一，通常你的项目从一开始就不存在循环依赖。循环依赖往往是后来才出现的（由某位进取的同事以“出色的代码精简”之名引入），这意味着存在一个可以成功构建程序集的时段。其二，紧急情况下，你可以手动编写 IL 汇编代码。这虽然繁琐，但你不必用 `ILAsm` 编写方法体，所以任务会稍微轻松一些。

### 高级语言中的 IL 内联

我在公共语言运行时团队的同事 Mike Stall 编写了一个有趣的工具，它允许你将 `ILAsm` 代码插入用 C# 或 VB 等高级语言编写的代码中。例如：

```
using System;
class Program {
    static void Main()
    {
        int x = 3;
        int y = 4;
        int z = 5;
        // 内联 IL: "x=x+y+z"
#if IL
        ldloc x
        ldloc y
        add
        ldloc z
        add
        stloc x
#endif
        Console.WriteLine(x);
    }
}
```

当然，这个例子中的 `ILAsm` 代码很简单，不用这些技巧也能用 C# 写出来。如果你想做某些高级语言不允许的事情，`ILAsm` 代码注入就会变得非常有用。

这个名为 `InlineIL` 的工具的工作原理如下（见图 Figure 19-5）：

1.  使用相应的编译器（C#、VB 等）以调试模式编译高级语言源代码（第 3 步需要 `PDB` 文件！）。编译器会跳过放在 `#if`–`#endif`（或等效对）中的 `ILAsm` 插入代码。生成的模块或程序集包含除 `ILAsm` 插入部分所定义代码之外的所有内容。
2.  对生成的模块或程序集进行反汇编，得到 `ILAsm` 形式的代码。
3.  分析原始源代码，提取 `ILAsm` 插入代码并将其注入反汇编代码中。注入所用的行号信息来自第 1 步生成的 `PDB` 文件。
4.  对修改后的 `ILAsm` 代码进行汇编。生成的模块或程序集包含所有内容，包括 `ILAsm` 插入部分所定义的代码。

![9781430267614_Fig19-05.jpg](img/9781430267614_Fig19-05.jpg)

图 19-5.  使用 `InlineIL` 工具在高级语言中内联 IL

Mike 已将这个精巧的小工具（约 600 行 C# 代码，含注释）发布在他的博客上：`http://blogs.msdn.com/jmstall/archive/2005/02/21/377806.aspx`，供大家查阅和试用。

`InlineIL` 是另一个展示了通过创造性地使用往返处理可以做什么、以及做起来多么容易的例子。

## 调试模式编译

当托管编译器以调试模式编译源代码时，你至少可以预期出现两种情况。第一，生成的模块会在 `Module` 记录上附加自定义特性 `[mscorlib]System.Diagnostics.DebuggableAttribute`；如果是主模块，则附加在 `Assembly` 记录上。

第二，编译器会生成一个 `PDB` 文件，其中包含标识源文件和编译器本身的数据、局部变量名，以及将源代码行和列与代码偏移量绑定的表。当然，编译器在调试模式下还可以执行其他任务——例如，生成不同的 IL 代码。

在继续之前，我需要说几句关于 `DebuggableAttribute` 的话。在公共语言运行时 1.0 和 1.1 版本中，该特性的构造函数有两个布尔参数，第一个指示 JIT 编译器是否应跟踪 `PDB` 文件中定义的序列点，第二个指示是否禁用 JIT 编译器优化。*跟踪序列点*意味着记录生成的本地代码中与序列点所指定 IL 偏移量相对应的偏移量。显然，“false-false”组合等同于完全不发出 `DebuggableAttribute`。

CLR 2.0 版引入了对 JIT 编译器处理代码点行为的更精细控制。要跟踪的序列点可以从 `PDB` 文件中获取，也可以由 JIT 编译器通过启发式规则“动态”推导得出。“合成”（隐式）序列点对应于计算堆栈为空的状态以及 `nop` 指令出现的位置。这些启发式规则对高级语言编译器很有效，因为这些编译器发出的 IL 代码通常使得高级语言中的每个完整语句都以计算堆栈为空开始和结束。使用隐式序列点可以减少从 `PDB` 加载序列点的开销，从而提升 JIT 编译器的性能。

因此，在 2.0 版本中，`DebuggableAttribute` 增加了一个新的构造函数，它接受一个枚举 `[mscorlib]System.Diagnostics.DebuggableAttribute/DebuggingModes` 的值（一个整数值）作为参数。该值是以下标志的按位 OR 组合：标志 `0x100` 表示应禁用 JIT 优化；标志 `0x2` 表示 JIT 编译器应忽略 `PDB` 中定义的序列点，而生成隐式序列点；标志 `0x1` 表示应跟踪序列点（无论其来源）。（还有一个名为 `0x4` 的标志用于启用“编辑并继续”模式，但 `ILAsm` 不处理该模式，也从不设置此标志。）

旧式 `DebuggableAttribute` 构造函数在 2.0 及更高版本中为了向后兼容而保留。表 19-1 展示了旧式构造函数参数、新式构造函数参数与 `ILAsm` 编译器命令行选项之间的对应关系。

表 19-1.  Debuggable 特性构造函数参数与 ILAsm 选项的对应关系

| 旧式构造函数 | 新式构造函数 | ILAsm 编译器选项 |
| --- | --- | --- |
| `(true, true)` | `0x0101` | `/DEBUG` |
| `(true, false)` | `0x0003` | `/DEBUG=OPT` |
| `(true, true)` | `0x0103` | `/DEBUG=IMP` |

因此，`/DEBUG` 表示“禁用优化，跟踪来自 `PDB` 的序列点”，`/DEBUG=OPT` 表示“启用优化，生成隐式序列点并跟踪它们”，而 `/DEBUG=IMP` 表示“禁用优化，生成隐式序列点并跟踪它们”。“跟踪序列点”标志总是被设置，因为不设置它对于调试而言几乎没有意义。

如果你对 `ILAsm` 命令行选项提供的选择不满意，你始终可以显式声明 `DebuggableAttribute`，就像这样：

```
.custom instance void[mscorlib]System.Diagnostics.DebuggableAttribute::
.ctor(
   valuetype[mscorlib]System.Diagnostics.
```


`DebuggableAttribute`/ `DebuggingModes`) = { `int32(263)` }。特性初始化二进制大对象中的数字 263 是可调试模式标志的值，即 `0x00000107`，表示“禁用优化，启用编辑并继续，生成隐式序列点并跟踪它们”。

当模块进行往返编译时，或当高级编译器生成 `ILAsm` 源代码作为中间步骤时，通常希望保留将原始源代码绑定到最终 IL 代码的调试信息，以便在调试器中正确显示（并单步执行）原始源代码，并且错误消息会指示原始源代码中的正确行。`ILAsm` 提供了两个指令来支持这一点：

*   `.language <语言 _GUID>[,<供应商 _GUID>[,<文档 _GUID>]]` 指令定义源语言，并可选择定义编译器供应商和源文档类型。Visual Studio 调试器使用此信息，该调试器以不同方式显示不同语言的源代码。
*   `.line <起始行>[,<结束行>][:<起始列> [,<结束列>]] [<文件名>]` 指令标识原始源文件中“负责”`.line` 指令之后 IL 代码的行和列。

例如，以下 C# 代码

```
using System;

public class arr {
    private static int[,] MakeArray() {
        return (int[,])Array.CreateInstance(typeof(int),
           new int[]{2,3}, new int[]{-1, 0});
    }

    private static void Main() {
        int[,] _aTgt = MakeArray();
        foreach (int i in _aTgt) {
            Console.Write(i + " ");
        }
    }
}
```

在调试模式下编译，使用 `/LINENUM` 选项反汇编为以下 `ILAsm` 代码：

```
...
.class public auto ansi beforefieldinit arr
       extends[mscorlib]System.Object {
    .method private hidebysig static int32[0...,0...]
            MakeArray() cil managed
    {
        // Code size       53 (0x35)
        .maxstack  5
        .locals init([0] int32[0...,0...] CS$00000003$0000000 0,
                 [1] int32[] CS$00000002$00000001,
                 [2] int32[] CS$00000002$00000002)
        .language'{3F5162F8-07C6-11D3-9053- 00C04FA302A1}',
                  '{994B45C4-E6E9-11D2-903F- 00C04FA302A1}',
                  '{5A869D0B-6611-11D3-BD2A- 0000F80849BD}'
        .line6,7:7,44 'C:\\MyDirectory\\arr.cs'
        IL_0000:  ldtoken    [mscorlib]System.Int32
        IL_0005:  callclass[mscorlib]System.Type
                  [mscorlib]System.Type::GetTypeFromHandle(
                    valuetype[mscorlib]System.RuntimeType Handle)
        IL_000a:  ldc.i4.2
        IL_000b:  newarr     [mscorlib]System.Int32
        IL_0010:  stloc.1
        IL_0011:  ldloc.1
        IL_0012:  ldc.i4.0
        IL_0013:  ldc.i4.2
        IL_0014:  stelem.i4
        IL_0015:  ldloc.1
        IL_0016:  ldc.i4.1
        IL_0017:  ldc.i4.3
        IL_0018:  stelem.i4
        IL_0019:  ldloc.1
        IL_001a:  ldc.i4.2
        IL_001b:  newarr     [mscorlib]System.Int32
        IL_0020:  stloc.2
        IL_0021:  ldloc.2
        IL_0022:  ldc.i4.0
        IL_0023:  ldc.i4.m1
        IL_0024:  stelem.i4
        IL_0025:  ldloc.2
        IL_0026:  call class[mscorlib]System.Array
                  [mscorlib]System.Array::CreateInstance(
                            class[mscorlib]System.Type,
                            int32[],
                            int32[])
        IL_002b:  castclass  int32[0...,0...]
        IL_0030:  stloc.0
        IL_0031:  br.s       IL_0033

        .line8,8:4,5
        IL_0033:  ldloc.0
        IL_0034:  ret
    } // End of method arr::MakeArray

    .method private hidebysig static void  Main() cil managed
    {
        .entrypoint
        // Code size       103 (0x67)
        .maxstack  3
        .locals init([0] int32[0...,0...] _aTgt,
                 [1] int32i,
                 [2] int32[0...,0...] CS$00000007$00000000,
                 [3] int32CS$00000264$00000001,
                 [4] int32CS$00000265$00000002,
                 [5] int32CS$00000008$00000003,
                 [6] int32CS$00000009$00000004)
        .line11,11:7,34
        IL_0000:  call       int32[0...,0...] arr::MakeArray()
        IL_0005:  stloc.0
        .line12,12:25,30
        IL_0006:  ldloc.0
        IL_0007:  stloc.2
        IL_0008:  ldloc.2
        IL_0009:  ldc.i4.0
        IL_000a:  callvirt instance int32
                  [mscorlib]System.Array::GetUpperBound(int32)
        IL_000f:  stloc.3
        IL_0010:  ldloc.2
        IL_0011:  ldc.i4.1
        IL_0012:  callvirt   instance int32
                  [mscorlib]System.Array::GetUpperBound(int32)
        IL_0017:  stloc.s    CS$00000265$00000002
        IL_0019:  ldloc.2
        IL_001a:  ldc.i4.0
        IL_001b:  callvirt   instance int32
                  [mscorlib]System.Array::GetLowerBound(int32)
        IL_0020:  stloc.s    CS$00000008$00000003
        IL_0022:  br.s       IL_0061

        IL_0024:  ldloc.2
        IL_0025:  ldc.i4.1
        IL_0026:  callvirt   instance int32
                  [mscorlib]System.Array::GetLowerBound(int32)
        IL_002b:  stloc.s    CS$00000009$00000004
        IL_002d:  br.s       IL_0055

        .line12,12:16,21
        IL_002f:  ldloc.2
        IL_0030:  ldloc.s    CS$00000008$00000003
        IL_0032:  ldloc.s    CS$00000009$00000004
        IL_0034:  call
                  instance int32 int32[0...,0...]::Get(int32, int32)
        IL_0039:  stloc.1
        .line12,12:32,33
        IL_003a:  ldloc.1
        IL_003b:  box        [mscorlib]System.Int32
        IL_0040:  ldstr      " "
        IL_0045:  call       string
              [mscorlib]System.String::Concat(object, object)
        IL_004a:  call void[mscorlib]System.Console::Write (string)
        .line14,14:7,8
        IL_004f:  ldloc.s    CS$00000009$00000004
        IL_0051:  ldc.i4.1
        IL_0052:  add
        IL_0053:  stloc.s    CS$00000009$00000004
        .line12,12:22,24
        IL_0055:  ldloc.s    CS$00000009$00000004
        IL_0057:  ldloc.s    CS$00000265$00000002
        IL_0059:  ble.s      IL_002f

        .line12,12:22,24
        IL_005b:  ldloc.s    CS$00000008$00000003
        IL_005d:  ldc.i4.1
        IL_005e:  add
        IL_005f:  stloc.s    CS$00000008$00000003
        IL_0061:  ldloc.s    CS$00000008$00000003
        IL_0063:  ldloc.3
        IL_0064:  ble.s      IL_0024

        .line15,15:4,5
        IL_0066:  ret
    } // End of method arr::Main

    .method publichidebysig specialname rtspecialname
              instance void  .ctor() cil managed
    {
        // Code size       7 (0x7)
        .maxstack  1
        IL_0000:  ldarg.0
        IL_0001:  call
                  instance void[mscorlib]System.Object:: .ctor()
        IL_0006:  ret
    } // End of method arr::.ctor
} // End of class arr
```

`.language` 指令为之后的所有代码设置 GUID，直到被另一个 `.language` 指令取代。

`.line` 指令有五个参数：起始行、结束行、起始列、结束列和文件名：

```
.line <起始行>, <结束行> : <起始列>, <结束列> '<文件名>'
```

所有起始/结束参数都是基于 1 的整数。除 `<起始行>` 外，所有参数都可以省略；在这种情况下，它们会被以下默认值替代：

*   `<结束行> = <起始行>`
*   `<结束列> = <起始列>`
*   `<起始列> = 1`
*   `<文件名>` = 取自前面的 `.line` 指令

`.line` 指令在 IL 汇编器和反汇编器的第一个版本中存在一个问题：该指令仅指定了已编译为 `.line` 指令之后 `ILAsm` 代码的原始源语句的起始行和列。这对 Microsoft Visual Studio 调试器来说不太友好，因为它希望看到每个原始源语句的行/列区间（起始行和列以及结束行和列）。该问题已在 2.0 版本中得到修正。



简而言之，如果你希望生成的代码与原始源代码绑定，需要执行以下操作：

*   如果你的编译器生成 ILAsm 源代码，必须在适当的位置插入 `.language` 和 `.line` 指令。
*   如果你要对高级语言编译得到的模块进行往返操作，请使用反汇编器选项 `/LINENUM`（或 */*`LIN`）。
*   无论如何，不要忘记使用 ILAsm 编译器的某个 PDB 生成选项：`/DEB`、`/DEB=OPT`、`/DEB=IMP` 或 `/PDB`（最后一个选项会生成 PDB 文件，但不会发出 `DebuggableAttribute`）。

最后，我再向你展示一个有关往返操作的小技巧。Visual Studio 调试器（以及其他流行的调试器，如 WinDbg）只能向你展示代码的两种视图——原始源代码和 JIT 编译后的平台（机器）代码，这并非什么秘密。但托管代码实际上有三种视图——源代码、IL 代码和平台代码——有时人们希望能看到全部三种（我猜纯粹出于好奇）。如果你也是好奇之人，请尝试以下步骤。

1.  在调试模式下编译应用程序，使编译器创建 PDB 文件。
2.  使用选项 `/SOURCE`（`/SOU`）反汇编应用程序；反汇编器会读取你的 PDB 文件，识别出源文件以及与应用程序中 IL 代码对应的行，然后读取源文件，并将原始源代码行作为注释插入到反汇编代码中。当然，PDB 文件和源文件必须存在，选项 `/SOURCE` 才能正常工作；生成的反汇编文本将包含 ILAsm 代码以及原始源代码（作为注释）。
3.  使用选项 `/DEBUG`（`/DEB`）汇编生成的 ILAsm 代码；不要使用 `/DEB=OPT` 或 `/DEB=IMP` 选项，因为这样 PDB 中定义的序列点会被忽略，或者某些 IL 指令可能被优化掉，导致调试器无法单步遍历所有 IL 指令。
4.  在调试器下运行重新汇编后的应用程序；此时仍然只有两种视图（好吧，我们确实没对调试器做什么）——ILAsm 和机器代码——但 ILAsm 代码会包含作为注释的原始源代码。

### 总结

如你所见，创造性地进行往返操作为你提供了无限可能。而且这些可能性的成本很低：你的工具只需在文本分析和编辑层面工作，无需操心生成正确的文件头、元数据结构等。

如果你恰好是实现新托管语言的编译器编写者，不妨问问自己什么更重要：以最简单的方式实现编译器（生成 ILAsm 源代码，剩下的交给汇编器），然后花时间进行微调；还是向世界证明你是“真硬核”，把时间花在摆弄托管文件生成上。正如我在引言中提到的，许多备受尊敬的编译器编写者已经认定自己足够硬核，并选择了第一种方法。

## 附录 A

![image](img/frontdot.jpg)

## ILAsm 语法参考

### 词法标记

```
ID - C style alphanumeric identifier (e.g., Hello_There2)
DOTTEDNAME - Sequence of dot-separated IDs (e.g., System.Object)
QSTRING  - C style quoted string (e.g.,  "hi\n")
SQSTRING - Single-quoted string(e.g.,  'hi')
INT32    - C style 32-bit integer (e.g.,  235,  03423, 0x34FFF)
INT64    - C style 64-bit integer (e.g.,  -2353453636235234,  0x34FFFFFFFFFF)
FLOAT64  - C style floating point number (e.g.,  -0.2323, 354.3423, 3435.34E-5)
INSTR_*  - IL instructions of a particular class (see opcode.def)
HEXBYTE  - 1- or 2-digit hexadecimal number (e.g., A2, F0)
```

ILAsm 关键字以粗体表示（例如 `.class`、`valuetype`、`marshal`）

注释由 `/* */` 成对包围（例如 `/* 这是一个注释 */`）

### 辅助词法标记

```
TYPEDEF_T - Aliased class (TypeDef or TypeRef)
TYPEDEF_M - Aliased method
TYPEDEF_F - Aliased field
TYPEDEF_TS - Aliased type specification (TypeSpec)
TYPEDEF_MR - Aliased field/method reference (MemberRef)
TYPEDEF_CA – Aliased custom attribute
```

### 数据类型非终结符

```
compQstring::= QSTRING | compQstring+ QSTRING
int32::= INT64
int64::= INT64
float64::= FLOAT64 | float32(int32) | float64(int64)
bytes::= /* EMPTY */ | hexbytes
hexbytes::= HEXBYTE | hexbytes HEXBYTE
truefalse::= true | false
mdtoken::= mdtoken(int32)
```

### 标识符非终结符

```
id::= ID | SQSTRING
dottedName::= id | DOTTEDNAME | dottedName.dottedName
slashedName::= dottedName | slashedName/dottedName
```

### 类引用

```
className::= [dottedName] slashedName
           | [mdtoken] slashedName
           | [ * ] slashedName
           | [ .module dottedName] slashedName
           | slashedName
           | mdtoken
           | TYPEDEF_T
           | .this
           | .base
           | .nester
classNameSeq::= /* EMPTY */ | className classNameSeq
```

### 模块级声明

```
PROGRAM ::= decls
decls::= /* EMPTY */ | decls decl
decl::= moduleParamDecl
     | manifestDecl
     | classHead { classDecls }
     | .namespace dottedName { decls } /* obsolete */
     | methodHead { methodDecls }
     | fieldDecl
     | dataDecl
     | extSourceSpec
     | secDecl
     | customAttrDecl
     | languageDecl
     | typedefDecl
     | compControl
```

### 编译控制指令

```
compControl::= #define dottedName
            | #define dottedName QSTRING
            | #undef dottedName
            | #ifdef dottedName
            | #ifndef dottedName
            | #else
            | #endif
            | #include QSTRING
            | ;
```

### 模块参数声明

```
moduleParamDecl::= .subsystem int32
                | .corflags int32
                | .file alignment int32
                | .imagebase int64
                | .stackreserve int64
                | .typelist { classNameSeq }
                | .mscorlib
                | vtableDecl /* deprecated, use vtfixupDecl instead */
                | vtfixupDecl
```

### V-表修正表声明

```
vtfixupDecl::= .vtfixup [int32] vtfixupAttr at id
vtfixupAttr::= /* EMPTY */
            | vtfixupAttr int32
            | vtfixupAttr int64
            | vtfixupAttr fromunmanaged
            | vtfixupAttr callmostderived  /* unused */
            | vtfixupAttr retainappdomain  /* unused */
vtableDecl::= .vtable = (bytes)   /* deprecated, use .vtfixup instead */
```

### 清单声明

```
manifestDecl::= .module
             | .module dottedName
             | .module extern dottedName
             | assemblyHead { assemblyDecls }
             | assemblyRefHead { assemblyRefDecls }
             | fileDecl
             | exptypeHead { exptypeDecls }
             | manifestResHead { manifestResDecls }
             | moduleHead
assemblyHead::= .assembly asmAttr dottedName
asmAttr::= /* EMPTY */
        | asmAttr retargetable
        | asmAttr legacy library /* for backward compatibility only */
        | asmAttr cil
        | asmAttr x86
        | asmAttr ia64
        | asmAttr amd64
        | asmAttr arm /* introduced in v4.5 */
        | asmAttr windowsruntime /* introduced in v4.5 */
assemblyDecls::= /* EMPTY */
              | assemblyDecls assemblyDecl
assemblyDecl::= .hash algorithm int32
             | secDecl
             | asmOrRefDecl
asmOrRefDecl::= .publickey = (bytes)
             | .ver intOrWildcard : intOrWildcard : intOrWildcard : intOrWildcard
             | .locale compQstring
             | .locale = (bytes)
             | customAttrDecl
             | compControl
intOrWildcard::= int32 | *
assemblyRefHead::= .assembly extern asmAttr dottedName
                | .assembly extern asmAttr dottedName as dottedName
assemblyRefDecls::= /* EMPTY */
                 | assemblyRefDecls assemblyRefDecl
assemblyRefDecl::= .hash = (bytes)
                | asmOrRefDecl
                | .
```



```  
publickeytoken= (bytes)                 | auto   fileDecl::= .filefileAttr dottedName fileEntry.hash= (bytes)fileEntry          | .filefileAttr dottedName fileEntry   fileAttr::= /* EMPTY */          |fileAttrnometadata   fileEntry::= /* EMPTY */            | .entrypoint   exptypeHead::= .class externexptAttr dottedName   exptAttr::= /* EMPTY */          |exptAttrprivate          |exptAttrpublic          |exptAttrforwarder          |exptAttrnested public          |exptAttrnested private          |exptAttrnested family          |exptAttrnested assembly          |exptAttrnested famandassem          |exptAttrnested famorassem   exptypeDecls::= /* EMPTY */              |exptypeDecls exptypeDecl   exptypeDecl::= .filedottedName             | .class externslashedName             | .assembly externdottedName             | mdtoken(int32)             | .classint32             |customAttrDecl             |compControl   manifestResHead::= .mresourcemanresAttr dottedName                 | .mresourcemanresAttr dottedNameasdottedName   manresAttr::= /* EMPTY */           |manresAttrpublic           |manresAttrprivate   manifestResDecls::= /* EMPTY */                  |manifestResDecls manifestResDecl   manifestResDecl::= .filedottedNameatint32                 | .assembly externdottedName                 |customAttrDecl                 |compControl  
```

```  
签名中的托管类型  
```

```  
type::= classclassName      | value classclassName      | valuetypeclassName      |type[ ]      |type[bounds]      |type&      |type*      |typepinned      |typemodreq(typeSpec)      |typemodopt(typeSpec)      | methodcallConv type* (sigArgs0)      |type<tyArgs>      | ! !int32      | !int32      | ! !dottedName      | !dottedName      | object      | typedref      | void      | native int      | native unsigned int      | native uint      | native float      |simpleType      | ...type   simpleType::= char           | string           | bool           |intType           | float32           | float64           | TYPEDEF_TS   intType::= int8         | int16         | int32         | int64         | unsigned int8         | unsigned int16         | unsigned int32         | unsigned int64         | uint8         | uint16         | uint32         | uint64   bounds::=bound|bounds,bound   bound::= /* EMPTY */       | ...       |int32       |int32...int32       |int32...   typeSpec::=className          | [dottedName]          | [ .

moduledottedName]          |type  
```

```  
封送签名中的本机类型  
```

```  
nativeType::= /* EMPTY */           | custom(compQstring,compQstring,compQstring,compQstring)           | custom(compQstring,compQstring)           | fixed sysstring[int32]           | fixed array[int32]nativeType           | variant           | currency           | syschar           | void           | bool           |intType           | float32           | float64           | error           |nativeType*           |nativeType[ ]           |nativeType[int32]           |nativeType[int32+int32]           |nativeType[ +int32]           | decimal           | date           | bstr           | lpstr           | lpwstr           | lptstr           | objectref           | iunknown  iidParamIndex           | idispatchiidParamIndex           | struct           | interfaceiidParamIndex           | safearrayvariantType           | safearrayvariantType,compQstring           | int           | unsigned int           | uint           | nested struct           | byvalstr           | ansi bstr           | tbstr           | variant bool           | method           | as any           | lpstruct           | TYPEDEF_TS   iidParamIndex::= /* EMPTY */ | (iidparam=int32)   variantType::= /* EMPTY */             | null             | variant             | currency             | void             | bool             |intType             | float32             | float64             | *             |variantType[ ]             |variantTypevector             |variantType&             | decimal             | date             | bstr             | lpstr             | lpwstr             | iunknown             | idispatch             | safearray             | int             | unsigned int             | uint             | error             | hresult             | carray             | userdefined             | record             | filetime             | blob             | stream             | storage             | streamed_object             | stored_object             | blob_object             | cf             | clsid  
```

```  
方法和字段引用  
```

```  
methodRef::=callConv type typeSpec::methodName tyArgs0(sigArgs0)           |callConv type methodName tyArgs0(sigArgs0)           |mdtoken           | TYPEDEF_M           | TYPEDEF_MR   genMethodRef::= methodcallConv type typeSpec::methodName genArity(sigArgs0)   callConv::= instancecallConv          | explicitcallConv          |callKind          | callconv(int32)   callKind::= /* EMPTY */          | default          | vararg          | unmanaged cdecl          | unmanaged stdcall          | unmanaged thiscall          | unmanaged fastcall   methodName::= .ctor           | .cctor           |dottedName   genArity::= /* EMPTY */          | < [int32] >   tyArgs0::= /* EMPTY */ | <tyArgs>   tyArgs::= /* EMPTY */ |tyArgsNotEmpty   tyArgsNotEmpty:=type|tyArgsNotEmpty,type   sigArgs0::= /* EMPTY */ |sigArgsNotEmpty   sigArgsNotEmpty::=sigArg|sigArgsNotEmpty,sigArg   sigArg::= ...  /* ellipsis */        |paramAttr type marshalClause        |paramAttr type marshalClauseid   fieldRef::=type typeSpec::dottedName           |type dottedName           | TYPEDEF_F           | TYPEDEF_MR           |mdtoken   memberRef::= methodmethodRef           | fieldfieldRef  
```

```  
类声明  
```

```  
classHead::= classHeadBegin extendsClause implClause   classHeadBegin::= .  
```



```
classclassAttr dottedName typarsClause   classAttr::= /* EMPTY */           |classAttrpublic           |classAttrprivate           |classAttrvalue           |classAttrenum           |classAttrinterface           |classAttrsealed           |classAttrabstract           |classAttrauto           |classAttrsequential           |classAttrexplicit           |classAttransi           |classAttrunicode           |classAttrautochar           |classAttrimport           |classAttrserializable           |classAttrnested public           |classAttrnested private           |classAttrnested family           |classAttrnested assembly           |classAttrnested famandassem           |classAttrnested famorassem           |classAttrbeforefieldinit           |classAttrspecialname           |classAttrrtspecialname           |classAttrwindowsruntime/* introduced in v4.5 */           |classAttrflags(int32)   extendsClause::= /* EMPTY */               | extendstypeSpec   implClause::= /* EMPTY */            | implementsimplList   implList::=implList,typeSpec          |typeSpec

    Generic Type Parameters Declaration

typeList::= /* EMPTY */          |typeListNotEmpty   typeListNotEmpty::=typeSpec                  |typeListNotEmpty,typeSpec   typarsClause::= /* EMPTY */              | <typars>   typarAttrib::= + | - | class| valuetype| .ctor   typarAttribs::= /* EMPTY */              |typarAttrib typarAttribs   typars::=typarAttribs tyBound dottedName typarsRest        |typarAttribs dottedName typarsRest   tyBound::= (typeList)   typarsRest::= /* EMPTY */            | ,typars

    Class Body Declarations

classDecls::= /* EMPTY */            |classDecls classDecl   classDecl::=methodHead  methodDecls}           |classHead{classDecls}           |eventHead{eventDecls}           |propHead{propDecls}           |fieldDecl           |dataDecl           |secDecl           |extSourceSpec           |customAttrDecl           | .sizeint32           | .packint32           | .overridetypeSpec::methodNamewith                 callConv type typeSpec::methodName(sigArgs0)           | .overridegenMethodRefwithgenMethodRef           |languageDecl           |compControl           | .param type[int32]           | .param typedottedName

    Field Declaration

fieldDecl::=.fieldrepeatOpt fieldAttr marshalClause type dottedName atOpt initOpt   fieldAttr::= /* EMPTY */           |fieldAttrstatic           |fieldAttrpublic           |fieldAttrprivate           |fieldAttrfamily           |fieldAttrassembly           |fieldAttrfamandassem           |fieldAttrfamorassem           |fieldAttrprivatescope           |fieldAttrinitonly           |fieldAttrrtspecialname           |fieldAttrspecialname           |fieldAttrliteral           |fieldAttrnotserialized           |fieldAttrflags(int32)   marshalClause::= /* EMPTY */               | marshal(nativeType)   atOpt::= /* EMPTY */       | atid   initOpt::= /* EMPTY */         | =fieldInit   repeatOpt::= /* EMPTY */           | [int32]

    Method Declaration

methodHead::=. methodmethAttr callConv paramAttr type marshalClause                   methodName typarsClause(sigArgs0)implAttr{   methAttr::= /* EMPTY */          |methAttrstatic          |methAttrpublic          |methAttrprivate          |methAttrfamily          |methAttrassembly          |methAttrfamandassem          |methAttrfamorassem          |methAttrprivatescope  /* default */          |methAttrfinal          |methAttrvirtual          |methAttrstrict          |methAttrabstract          |methAttrhidebysig          |methAttrnewslot          |methAttrspecialname          |methAttrrtspecialname          |methAttrunmanagedexp  /* unused */          |methAttrreqsecobj          |methAttrflags(int32)          |methAttrpinvokeimpl(compQstringascompQstring pinvAttr)          |methAttrpinvokeimpl(compQstring  pinvAttr)          |methAttrpinvokeimpl(pinvAttr)   pinvAttr::= /* EMPTY */          |pinvAttrnomangle          |pinvAttransi          |pinvAttrunicode          |pinvAttrautochar          |pinvAttrlasterr          |pinvAttrwinapi          |pinvAttrcdecl          |pinvAttrstdcall          |pinvAttrthiscall          |pinvAttrfastcall          |pinvAttrbestfit: on          |pinvAttrbestfit: off          |pinvAttrcharmaperror: on          |pinvAttrcharmaperror: off          |pinvAttrflags(int32)   paramAttr::= /* EMPTY */           |paramAttr[ in]           |paramAttr[ out]           |paramAttr[ opt]           |paramAttr[int32]   implAttr::= /* EMPTY */          |implAttrnative          |implAttrcil      /* default */          |implAttroptil    /* unused */          |implAttrmanaged  /* default */          |implAttrunmanaged          |implAttrforwardref          |implAttrpreservesig          |implAttrruntime          |implAttrinternalcall          |implAttrsynchronized          |implAttrnoinlining          |implAttrflags(int32)

    Method Body Declarations

methodDecls::= /* EMPTY */             |methodDecls methodDecl   methodDecl::= .emitbyteint32            |mehBlock            | .maxstackint32            | .locals(sigArgs0)            | .locals init(sigArgs0)            | .entrypoint            | .zeroinit   /* deprecated, use .locals init*/            |dataDecl            |instr            |id:        /* label */            |secDecl            |extSourceSpec            |languageDecl            |customAttrDecl            |compControl            | .export[int32]            | .export[int32] asid            | .vtentryint32:int32            | .overridetypeSpec::methodName            | .overridegenMethodRef            |scopeBlock            | .param type[int32]            | .param typedottedName            | .param[int32]initOpt   scopeBlock::= {methodDecls}

    External Source Directives

languageDecl::= .language SQSTRING              | .language SQSTRING , SQSTRING              | .language SQSTRING , SQSTRING , SQSTRING   extSourceSpec::=esHead int32SQSTRING               |esHead int32               |esHead int32:int32SQSTRING               |esHead int32:int32               |esHead int32:int32,int32SQSTRING               |esHead int32:int32,int32               |esHead int32,int32:int32SQSTRING               |esHead int32,int32:int32               |esHead int32,int32:int32,int32SQSTRING               |esHead int32,int32:int32,int32               |esHead int32QSTRING   esHead::= .line| #line

    Managed Exception Handling Directives

mehBlock::= tryBlock mehClauses   tryBlock::= .tryscopeBlock          | .tryidtoid          | .tryint32toint32   mehClauses::=mehClause mehClauses            |mehClause   mehClause::= catchtypeSpec handlerBlock           |filterClause handlerBlock           | finallyhandlerBlock           | faulthandlerBlock   filterClause::= filterscopeBlock              | filterid              | filterint32   handlerBlock::=scopeBlock              | handleridtoid              | handlerint32toint32

    IL Instructions

instr::= INSTR_NONE /* nop, add, ldc.i4.1, ldnull, ldarg.
```



```  
0, and so on */       | INSTR_VARint32/* ldarg, ldarga, starg, ldloc, ldloca, stloc*/       | INSTR_VARid       | INSTR_Iint32  /* ldc.i4*/       | INSTR_I8int64/* ldc.i8*/       | INSTR_Rfloat64/* ldc.r4, ldc.r8*/       | INSTR_Rint64       | INSTR_R (bytes)       | INSTR_BRTARGETint32/* br, beq, ble, brtrue, etc. */       | INSTR_BRTARGETid       | INSTR_METHODmethodRef/* call, callvirt, jmp, ldftn, ldvirtftn, newobj*/       | INSTR_FIELDfieldRef  /* ldfld, stfld, ldflda, ldsflda, stfld, stsfld*/       | INSTR_TYPEtypeSpec   /* ldobj, stobj, box, unbox, newarr, etc. */       | INSTR_STRINGcompQstring  /* ldstr*/       | INSTR_STRING ansi(compQstring)       | INSTR_STRING bytearray= (bytes)       | INSTR_SIGcallConv type(sigArgs0) /* calli*/       | INSTR_TOKownerType/* ldtoken*/       | INSTR_SWITCH (labels)   labels::= /* EMPTY */        |id,labels        |int32,labels        |id        |int32  
```

### 事件声明

```  
eventHead::=.eventeventAttr typeSpec dottedName  
            | .eventeventAttr dottedName  
eventAttr::= /* EMPTY */  
           |eventAttrrtspecialname  
           |eventAttrspecialname  
eventDecls::= /* EMPTY */  
           |eventDecls eventDecl  
eventDecl::= .addonmethodRef  
           | .removeonmethodRef  
           | .firemethodRef  
           | .othermethodRef  
           |extSourceSpec  
           |customAttrDecl  
           |languageDecl  
           |compControl  
```

### 属性声明

```  
propHead::=.propertypropAttr callConv type dottedName ( sigArgs0 ) initOpt  
propAttr::= /* EMPTY */  
        |propAttrrtspecialname  
        |propAttrspecialname  
propDecls::= /* EMPTY */  
          |propDecls propDecl  
propDecl::= .setmethodRef  
        | .getmethodRef  
        | .othermethodRef  
        |extSourceSpec  
        |customAttrDecl  
        |languageDecl  
        |compControl  
```

### 常量声明

```  
/*  Default values declaration for fields, properties, parameters  
    and verbal form of Custom Attribute blob description  */  

/*  Field/property/parameter initialization  */  
fieldInit::=fieldSerInit  
          |compQstring  
          | nullref  
fieldSerInit::= float32(float64)  
            | float64(float64)  
            | float32(int32)  
            | float64(int64)  
            | int64(int64)  
            | int32(int32)  
            | int16(int32)  
            | int8(int32)  
            | unsigned int64(int64)  
            | unsigned int32(int32)  
            | unsigned int16(int32)  
            | unsigned int8(int32)  
            | uint64(int64)  
            | uint32(int32)  
            | uint16(int32)  
            | uint8(int32)  
            | char(int32)  
            | bool(truefalse)  
            | bytearray(bytes)  

/*  Values for verbal form of Custom Attribute blob description  */  
serInit::=fieldSerInit  
        | string(nullref)  
        | string( SQSTRING )  
        | type(class SQSTRING ) /* class name specified in Reflection notation */  
        | type(className) /* class name specified in ILAsm notation */  
        | type(nullref)  
        | object(serInit)  
        | float32[int32] (f32seq)  
        | float64[int32] (f64seq)  
        | int64[int32] (i64seq)  
        | int32[int32] (i32seq)  
        | int16[int32] (i16seq)  
        | int8[int32] (i8seq)  
        | uint64[int32] (i64seq)  
        | uint32[int32] (i32seq)  
        | uint16[int32] (i16seq)  
        | uint8[int32] (i8seq)  
        | unsigned int64[int32] (i64seq)  
        | unsigned int32[int32] (i32seq)  
        | unsigned int16[int32] (i16seq)  
        | unsigned int8[int32] (i8seq)  
        | char[int32] (i16seq)  
        | bool[int32] (boolSeq)  
        | string[int32] (sqstringSeq)  
        | type[int32] (classSeq)  
        | object[int32] (objSeq)  

f32seq::= /* EMPTY */  
      |f32seq float64  
      |f32seq int32  
f64seq::= /* EMPTY */  
      |f64seq float64  
      |f64seq int64  
i64seq::= /* EMPTY */ |i64seq int64  
i32seq::= /* EMPTY */ |i32seq int32  
i16seq::= /* EMPTY */ |i16seq int32  
i8seq  ::= /* EMPTY */ |i8seq int32  
boolSeq::= /* EMPTY */ |boolSeq truefalse  
sqstringSeq::= /* EMPTY */  
            |sqstringSeqnullref  
            |sqstringSeqSQSTRING  
classSeq::= /* EMPTY */  
         |classSeqnullref  
         |classSeqclass SQSTRING /* class name specified in Reflection notation */  
         |classSeq className/* class name specified in ILAsm notation */  
objSeq::= /* EMPTY */ |objSeq serInit  
```

### 自定义特性声明

```  
customAttrDecl::= customDescr  
               | customDescrWithOwner  
               | TYPEDEF_CA  
customDescr::= .customcustomType  
            | .customcustomType=compQstring  
            | .customcustomType= {customBlobDescr}  
            | .customcustomType= (bytes)  
customDescrWithOwner::= .custom(ownerType)customType  
                    | .custom(ownerType)customType=compQstring  
                    | .custom(ownerType)customType= {customBlobDescr}  
                    | .custom(ownerType)customType= (bytes)  
customType::=methodRef/* method must be .  
```


### 自定义属性初始化 Blob 的文字描述

`ownerType` ::= `typeSpec` | `memberRef`

`customBlobDescr` ::= `customBlobArgs` `customBlobNVPairs`

`customBlobArgs` ::= /* 空 */  
               | `customBlobArgs` `serInit`  
               | `customBlobArgs` `compControl`

`customBlobNVPairs` ::= /* 空 */  
               | `customBlobNVPairs` `fieldOrProp` `serializType` `dottedName` `=` `serInit`  
               | `customBlobNVPairs` `compControl`

`fieldOrProp` ::= `field` | `property`

`serializType` ::= `simpleType`  
            | `type`  
            | `object`  
            | `enum` `class` `SQSTRING` /* 以反射表示法指定的类 */  
            | `enum` `className` /* 以 ILAsm 表示法指定的类名 */  
            | `serializType` `[ ]`

### 安全声明

`secDecl` ::= `.permission` `secAction` `typeSpec` ( `nameValPairs` )  
       | `.permission` `secAction` `typeSpec` `=` { `customBlobDescr` }  
       | `.permission` `secAction` `typeSpec`  
       | `.permissionset` `secAction` `=` ( `bytes` )  
       | `.permissionset` `secAction` `bytearray` ( `bytes` )  
       | `.permissionset` `secAction` `compQstring`  
       | `.permissionset` `secAction` `=` { `secAttrSetBlob` }

`secAttrSetBlob` ::= /* 空 */  
              | `secAttrBlob`  
              | `secAttrBlob` `,` `secAttrSetBlob`

`secAttrBlob` ::= `typeSpec` `=` { `customBlobNVPairs` }  
           | `class` `SQSTRING` `=` { `customBlobNVPairs` }

`nameValPairs` ::= `nameValPair`  
            | `nameValPair` `,` `nameValPairs`

`nameValPair` ::= `compQstring` `=` `caValue`

`caValue` ::= `true` | `false`  
       | `int32`  
       | `int32` ( `int32` )  
       | `compQstring`  
       | `className` ( `int8` : `int32` )  
       | `className` ( `int16` : `int32` )  
       | `className` ( `int32` : `int32` )  
       | `className` ( `int32` )

`secAction` ::= `request`  
          | `demand`  
          | `assert`  
          | `deny` /* v4.0 或更高版本中不支持 */  
          | `permitonly`  
          | `linkcheck`  
          | `inheritcheck`  
          | `reqmin` /* v4.0 或更高版本中不支持 */  
          | `reqopt` /* v4.0 或更高版本中不支持 */  
          | `reqrefuse` /* v4.0 或更高版本中不支持 */  
          | `prejitgrant`  
          | `prejitdeny`  
          | `noncasdemand`  
          | `noncaslinkdemand`  
          | `noncasinheritance`

### 类型、方法、字段及自定义属性的别名

`typedefDecl` ::= `.typedef` `type` `as` `dottedName`               /* TYPEDEF_TS */  
            | `.typedef` `className` `as` `dottedName`            /* TYPEDEF_T  */  
            | `.typedef` `memberRef` `as` `dottedName`            /* TYPEDEF_M, _F, _MR */  
            | `.typedef` `customDescr` `as` `dottedName`          /* TYPEDEF_CA */  
            | `.typedef` `customDescrWithOwner` `as` `dottedName` /* TYPEDEF_CA */

### 数据声明

`dataDecl` ::= `ddHead` `ddBody`

`ddHead` ::= `.data` `section` `id` `=`  
       | `.data` `section`

`section` ::= /* 空 */  /* 默认为 .sdata 段 */  
       | `tls`  /* .tls 段 */  
       | `cil`  /* .text 段 */

`ddBody` ::= { `ddItemList` }  
       | `ddItem`

`ddItemList` ::= `ddItem` `,` `ddItemList`  
          | `ddItem`

`ddItem` ::= `char` `*` ( `compQstring` )  
       | `&` ( `id` )  /* 数据是指向另一数据的指针 */  
       | `bytearray` ( `bytes` )  
       | `float32` ( `float64` ) `ddItemCount`  
       | `float64` ( `float64` ) `ddItemCount`  
       | `int64` ( `int64` ) `ddItemCount`  
       | `int32` ( `int32` ) `ddItemCount`  
       | `int16` ( `int32` ) `ddItemCount`  
       | `int8` ( `int32` ) `ddItemCount`  
       | `float32` `ddItemCount`  
       | `float64` `ddItemCount`  
       | `int64` `ddItemCount`  
       | `int32` `ddItemCount`  
       | `int16` `ddItemCount`  
       | `int8` `ddItemCount`

`ddItemCount` ::= /* 空 */ /* 默认为 1 */  
            | `[` `int32` `]`

### 附录 B

![image](img/frontdot.jpg)

#### 元数据表参考

**表：条目类型**

| 类型 | 说明 |
| --- | --- |
| `BYTE` | 无符号 1 字节整数 |
| `SHORT` | 有符号 2 字节整数 |
| `USHORT` | 无符号 2 字节整数 |
| `ULONG` | 无符号 4 字节整数 |
| `RID`: `Table` | 指向 `Table` 的记录索引 |
| `STRING` | `#Strings` 流中的偏移量 |
| `GUID` | `#GUID` 流中的偏移量 |
| `BLOB` | `#Blob` 流中的偏移量 |
| `<coded_token_type>` | 编码标记，如 `TypeDefOrRef`（参见附录末尾的“编码标记类型”表） |

**表：Module**；`RID` 类型：`00`；标记类型：`0x00000000`；元数据 (MD) 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Generation` | `USHORT` | 用于编辑并继续 |
| `Name` | `STRING` | 长度不超过 512 字节 |
| `Mvid` | `GUID` | 自动生成 |
| `EncId` | `GUID` | 用于编辑并继续 |
| `EncBaseId` | `GUID` | 用于编辑并继续 |

**表：TypeRef**；`RID` 类型：`01`；标记类型：`0x01000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `ResolutionScope` | `ResolutionScope` | *--* |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `Namespace` | `STRING` | 长度不超过 1023 字节 |

**表：TypeDef**；`RID` 类型：`02`；标记类型：`0x02000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Flags` | `ULONG` | 有效掩码：`0x00177DBF` |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `Namespace` | `STRING` | 长度不超过 1023 字节 |
| `Extends` | `TypeDefOrRef` | 基类型 |
| `FieldList` | `RID`: `Field` | *--* |
| `MethodList` | `RID`: `Method` | -- |

**表：FieldPtr**；`RID` 类型：`03`；标记类型：无；MD 流：`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Field` | `RID`: `Field` | *--* |

**表：Field**；`RID` 类型：`04`；标记类型：`0x04000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Flags` | `USHORT` | 有效掩码：`0xB7F7` |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `Signature` | `BLOB` | 不能为 0 |

**表：MethodPtr**；`RID` 类型：`05`；标记类型：无；MD 流：`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Method` | `RID`: `Method` | -- |

**表：Method**；`RID` 类型：`06`；标记类型：`0x06000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `RVA` | `ULONG` | 必须为 0 或指向只读段 |
| `ImplFlags` | `USHORT` | 有效掩码：`0x10BF` |
| `Flags` | `USHORT` | 有效掩码：`0xFDF7` |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `Signature` | `BLOB` | 不能为 0 |
| `ParamList` | `RID`: `Param` | -- |

**表：ParamPtr**；`RID` 类型：`07`；标记类型：无；MD 流：`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Param` | `RID`: `Param` | -- |

**表：Param**；`RID` 类型：`08`；标记类型：`0x08000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Flags` | `USHORT` | 有效掩码：`0x3013` |
| `Sequence` | `USHORT` | 0 表示返回值 |
| `Name` | `STRING` | -- |

**表：InterfaceImpl**；`RID` 类型：`09`；标记类型：`0x09000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Class` | `RID`: `TypeDef` | 实现接口的类 |
| `Interface` | `TypeDefOrRef` | 被实现的接口 |

**表：MemberRef**；`RID` 类型：`10`；标记类型：`0x0A000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Class` | `MemberRefParent` | 不能是 `TypeDef` |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `Signature` | `BLOB` | 不能为 0 |

**表：Constant**；`RID` 类型：`11`；标记类型：无；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| `Type` | `BYTE` | *--* |
| `Parent` | `HasConstant` | *--* |
| `Value` | `BLOB` | -- |

**表：CustomAttribute**；`RID` 类型：`12`；标记类型：`0x0C000000`；MD 流：`#~`、`#-`

| 条目名称 | 条目类型 | 注释 |
| --- | --- | --- |
| （内容截断） | |

### 表：（未知）

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Parent` | `HasCustomAttribute` | `--` |
| `Type` | `CustomAttributeType` | `--` |
| `Value` | `BLOB` | 可为 `0` |

### 表：FieldMarshal；RID 类型：13；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Parent` | `FieldMarshal` | `--` |
| `NativeType` | `BLOB` | 不能为 `0` |

### 表：DeclSecurity；RID 类型：14；令牌类型：0x0E000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Action` | `SHORT` | `--` |
| `Parent` | `HasDeclSecurity` | `--` |
| `PermissionSet` | `BLOB` | 不能为 `0` |

### 表：ClassLayout；RID 类型：15；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `PackingSize` | `USHORT` | 2 的幂，范围 1 到 128 |
| `ClassSize` | `ULONG` | `--` |
| `Parent` | `RID: TypeDef` | `--` |

### 表：FieldLayout；RID 类型：16；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `OffSet` | `ULONG` | 字节偏移量或序号 |
| `Field` | `RID: Field` | `--` |

### 表：StandAloneSig；RID 类型：17；令牌类型：0x11000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Signature` | `BLOB` | 不能为 `0` |

### 表：EventMap；RID 类型：18；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Parent` | `RID: TypeDef` | `--` |
| `EventList` | `RID: Event` | `--` |

### 表：EventPtr；RID 类型：19；令牌类型：None；MD 流：#-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Event` | `RID: Event` | `--` |

### 表：Event；RID 类型：20；令牌类型：0x14000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `EventFlags` | `USHORT` | `0x0000`、`0x0200` 或 `0x0600` |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `EventType` | `TypeDefOrRef` | `--` |

### 表：PropertyMap；RID 类型：21；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Parent` | `RID: TypeDef` | `--` |
| `PropertyList` | `RID: Property` | `--` |

### 表：PropertyPtr；RID 类型：22；令牌类型：None；MD 流：#-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Property` | `RID: Property` | `--` |

### 表：Property；RID 类型：23；令牌类型：0x17000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `PropFlags` | `USHORT` | 有效掩码：`0x1600` |
| `Name` | `STRING` | 长度不超过 1023 字节 |
| `Type` | `BLOB` | 属性签名 |

### 表：MethodSemantics；RID 类型：24；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Semantic` | `USHORT` | `--` |
| `Method` | `RID: Method` | `--` |
| `Association` | `HasSemantics` | `--` |

### 表：MethodImpl；RID 类型：25；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Class` | `RID: TypeDef` | `--` |
| `MethodBody` | `MethodDefOrRef` | 重写方法 |
| `MethodDeclaration` | `MethodDefOrRef` | 被重写的方法 |

### 表：ModuleRef；RID 类型：26；令牌类型：0x1A000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Name` | `STRING` | 长度不超过 512 字节 |

### 表：TypeSpec；RID 类型：27；令牌类型：0x1B000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Signature` | `BLOB` | 不能为 `0` |

### 表：ENCLog；RID 类型：28；令牌类型：None；MD 流：#-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Token` | `ULONG` | `--` |
| `FuncCode` | `ULONG` | `--` |

### 表：ImplMap；RID 类型：29；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `MappingFlags` | `USHORT` | 有效掩码：`0x0747` |
| `MemberForwarded` | `MemberForwarded` | 仅限方法 |
| `ImportName` | `STRING` | 入口点名称 |
| `ImportScope` | `RID: ModuleRef` | 指向非托管 DLL 的 `ModuleRef` |

### 表：ENCMap；RID 类型：30；令牌类型：None；MD 流：#-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Token` | `ULONG` | `--` |

### 表：FieldRVA；RID 类型：31；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `RVA` | `ULONG` | `--` |
| `Field` | `RID: Field` | `--` |

### 表：Assembly；RID 类型：32；令牌类型：0x20000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `HashAlgId` | `ULONG` | `--` |
| `MajorVersion` | `USHORT` | `--` |
| `MinorVersion` | `USHORT` | `--` |
| `BuildNumber` | `USHORT` | `--` |
| `RevisionNumber` | `USHORT` | `--` |
| `Flags` | `ULONG` | 有效掩码：`0x0000C371` |
| `PublicKey` | `BLOB` | `--` |
| `Name` | `STRING` | 无路径，无扩展名 |
| `Locale` | `STRING` | `--` |

### 表：AssemblyProcessor；RID 类型：33；令牌类型：None；未使用

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Processor` | `ULONG` | `--` |

### 表：AssemblyOS；RID 类型：34；令牌类型：None；未使用

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `OSPlatformID` | `ULONG` | `--` |
| `OSMajorVersion` | `ULONG` | `--` |
| `OSMinorVersion` | `ULONG` | `--` |

### 表：AssemblyRef；RID 类型：35；令牌类型：0x23000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `MajorVersion` | `USHORT` | `--` |
| `MinorVersion` | `USHORT` | `--` |
| `BuildNumber` | `USHORT` | `--` |
| `RevisionNumber` | `USHORT` | `--` |
| `Flags` | `ULONG` | 有效掩码：`0x00000371` |
| `PublicKeyOrToken` | `BLOB` | `--` |
| `Name` | `STRING` | 无路径，无扩展名 |
| `Locale` | `STRING` | `--` |
| `HashValue` | `BLOB` | `--` |

### 表：AssemblyRefProcessor；RID 类型：36；令牌类型：None；未使用

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Processor` | `ULONG` | `--` |
| `AssemblyRef` | `RID: AssemblyRef` | `--` |

### 表：AssemblyRefOS；RID 类型：37；令牌类型：None；未使用

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `OSPlatformId` | `ULONG` | `--` |
| `OSMajorVersion` | `ULONG` | `--` |
| `OSMinorVersion` | `ULONG` | `--` |
| `AssemblyRef` | `RID: AssemblyRef` | `--` |

### 表：File；RID 类型：38；令牌类型：0x26000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Flags` | `ULONG` | `0x00000000` 或 `0x00000001` |
| `Name` | `STRING` | 无路径，仅文件名 |
| `HashValue` | `BLOB` | `--` |

### 表：ExportedType；RID 类型：39；令牌类型：0x27000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Flags` | `ULONG` | 有效掩码：`0x00200007` |
| `TypeDefId` | `ULONG` | 另一模块中的 `TypeDef` 令牌 |
| `TypeName` | `STRING` | 长度不超过 1023 字节 |
| `TypeNamespace` | `STRING` | 长度不超过 1023 字节 |
| `Implementation` | `Implementation` | `File`、`ExportedType`、`AssemblyRef` |

### 表：ManifestResource；RID 类型：40；令牌类型：0x28000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Offset` | `ULONG` | `--` |
| `Flags` | `ULONG` | `0x000001` 或 `0x000002` |
| `Name` | `STRING` | `--` |
| `Implementation` | `Implementation` | `0`、`File`、`AssemblyRef` |

### 表：NestedClass；RID 类型：41；令牌类型：None；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `NestedClass` | `RID: TypeDef` | `--` |
| `EnclosingClass` | `RID: TypeDef` | `--` |

### 表：GenericParam；RID 类型：42；令牌类型：0x2A000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| `Number` | `USHORT` | 序号 |
| `Flags` | `USHORT` | 约束标志 |
| `Owner` | `TypeOrMethodDef` | 泛型类型或方法 |
| `Name` | `STRING` | 可为 `0` |

### 表：MethodSpec；RID 类型：43；令牌类型：0x2B000000；MD 流：#~, #-

| 项名称 | 项类型 | 注释 |
| --- | --- | --- |
| （内容不完整） | | |

# 附录 C

![image](img/frontdot.jpg)

## IL 指令集参考

### 指令参数类型

| **类型** | **描述** |
| --- | --- |
| `int8` | 有符号 1 字节整数 |
| `uint8` | 无符号 1 字节整数 |
| `int32` | 有符号 4 字节整数 |
| `uint32` | 无符号 4 字节整数 |
| `int64` | 有符号 8 字节整数 |
| `float32` | 4 字节浮点数 (IEEE‑754) |
| `float64` | 8 字节浮点数 (IEEE‑754) |
| `<Method>` | `MethodDef` 或 `MemberRef` 标记 |
| `<Field>` | `FieldDef` 或 `MemberRef` 标记 |
| `<Type>` | `TypeDef`、`TypeRef` 或 `TypeSpec` 标记 |
| `<Signature>` | `StandAloneSig` 标记 |
| `<String>` | 用户定义的字符串标记 |

### 计算栈类型

| **类型** | **描述** |
| --- | --- |
| `int32` | 有符号 4 字节整数 |
| `int64` | 有符号 8 字节整数 |
| `Float` | 80 位浮点数 |
| `&` | 托管或非托管指针 |
| `o` | 对象引用 |
| `*` | 未指定类型 |

### IL 指令、其参数及栈操作

![image](img/Table_appC-1a.jpg) ![image](img/Table_appC-1b.jpg) ![image](img/Table_appC-1c.jpg) ![image](img/Table_appC-1d.jpg) ![image](img/Table_appC-1e.jpg) ![image](img/Table_appC-1f.jpg) ![image](img/Table_appC-1g.jpg)

# 附录 D

![image](img/frontdot.jpg)

## IL 汇编器和反汇编器命令行选项

本附录描述了 IL 汇编器（`ilasm.exe`）和 IL 反汇编器（`ildasm.exe`）的命令行选项。

### IL 汇编器

IL 汇编器的命令行结构如下：

```
ilasm[<options>] <sourcefile> [<options>][<sourcefile>]*
```

默认的源文件扩展名为 `.il`。多个源文件按其在命令行中出现的顺序进行解析。选项无需按指定顺序出现，因此选项和源文件名可以混合排列。命令行上指定的所有选项适用于整个源文件集。

所有选项通过选项键后的前三个字符识别，且不区分大小写。选项键可以是正斜杠（`/`）或连字符（`-`）。在指定参数的选项中，等号（`=`）与冒号（`:`）可以互换。因此，例如，以下选项表示法是等效的：

*   `/OUTPUT=MyModule.dll`
*   `-OUTPUT:MyModule.dll`
*   `/out:MyModule.dll`
*   `-Outp:MyModule.dll`

为 IL 汇编器定义了以下命令行选项：

*   `/NOLOGO`：禁止显示徽标和版权声明。
*   `/QUIET`：禁止报告编译进度。
*   `/NOAUTOINHERIT`：禁止类的默认继承（来自 `System.Object`、`System.ValueType` 或 `System.Enum`）。此选项用于测试目的。
*   `/DLL`：编译为动态链接库。
*   `/EXE`：编译为可运行的可执行文件（默认）。
*   `/APPCONTAINER`：编译为应用程序容器（exe 或 dll）。此选项专门针对 Windows 8 及更高版本在 v4.5 中引入。该选项在 PE 头的 `DllCharacteristics` 字段中设置标志 `0x1000`，指示应用程序应在 AppContainer（Windows 运行时提供的“沙盒”）中运行。
*   `/PDB`：创建 PDB 文件，但不启用调试信息跟踪。
*   `/DEBUG`：禁用 JIT 优化，并创建 PDB 文件；在调试器下运行时，使用 PDB 中的序列点。
*   `/DEBUG=IMPL`：禁用 JIT 优化，并创建 PDB 文件；在调试器下运行时，使用隐式（启发式计算出的）序列点，忽略 PDB 中的序列点。
*   `/DEBUG=OPT`：启用 JIT 优化，并创建 PDB 文件；在调试器下运行时，使用隐式序列点。
*   `/OPTIMIZE`：尽可能将长指令优化为短指令。
*   `/FOLD`：将相同的方法体合并为一个。如果两个或多个方法具有完全相同的方法体（方法头、IL 代码和异常处理子句），则仅发出一个方法体，并将相应方法记录的 RVA 设置为指向此方法体。此选项可减小托管可执行文件的大小，但会降低汇编器的速度。
*   `/CLOCK`：测量并报告编译时间。
*   `/RESOURCE=<res_file>`：将指定的非托管资源文件（`*.res`）链接到生成的 PE 文件中。`<res_file>` 必须是完整的文件名（包含扩展名）。每个托管可执行文件只能链接一个 `.res` 文件。
*   `/OUTPUT=<targetfile>`：编译到指定名称的文件。必须显式指定文件扩展名，没有默认值。如果省略此选项，IL 汇编器将输出文件名设置为第一个源文件的名称，并根据是否指定 `/DLL` 选项将输出文件扩展名设置为 DLL（如果指定）或 EXE（否则）。
*   `/KEY=<keyfile>`：使用强名称签名进行编译。`<keyfile>` 指定包含私钥加密密钥的文件。
*   `/KEY=@<keysource>`：使用强名称签名进行编译。`<keysource>` 指定私钥加密密钥的来源名称。
*   `/INCLUDE=<path>`：设置 `#include` 指令中指定文件的搜索路径。如果 `#include` 指令中的文件说明包含路径，则忽略包含搜索路径。包含搜索路径也可以通过环境变量 `ILASM_INCLUDE` 设置。命令行选项 `/INCLUDE` 的优先级高于环境变量。



-   `/SUBSYSTEM=<int>`：设置 PE 头中的 `Subsystem` 值。最常用的 `<int>` 值为 3（Microsoft Windows 控制台应用程序）和 2（Microsoft Windows GUI 应用程序）。
-   `/SSVER=<int>.<int>`：设置 PE 头中的子系统版本号。
-   `/FLAGS=<int>`：设置公共语言运行时头中的 `Flags` 值。最常用的 `<int>` 值为 1（纯 IL 代码）和 2（混合代码）。`<int>` 值的第三位（表示 PE 文件具有强名称签名）将被忽略。
-   `/ALIGNMENT=<int>`：设置 NT 可选头中的 `FileAlignment` 值。`<int>` 值必须是 2 的幂，范围在 512 到 65536 之间。
-   `/BASE=<int>`：设置 NT 可选头中的 `ImageBase` 值（对于 32 位可执行文件，最大为 2GB）。
-   `/STACK=<int>`：设置 NT 可选头中的 `SizeOfStackReserve` 值。
-   `/MDV=<version_string>`：设置元数据版本字符串。使用 `/MDV=v1.0.3705` 生成 1.0 格式的元数据，使用 `/MDV=v1.1.4322` 生成 1.1 格式的元数据。使用 `/MDV="WindowsRuntime 1.2;NativeCode 1.2"` 或 `/MDV="WindowsRuntime 1.2;ManagedCode 1.2"` 生成 Windows 运行时（WinMD）格式的元数据（.NET v4.5 或更高版本）。如果不针对 v1.x 或 Windows 运行时，请不要使用此选项。
-   `/MSV=<int>.<int>`：设置元数据流版本号。使用 `/MSV=1.0` 生成 1.0 或 1.1 格式的元数据。
-   `/PE64`：创建 64 位映像（PE32+ 文件）。默认目标处理器：Intel Itanium。
-   `/HIGHENTROPYVA`：映像支持高熵虚拟地址（应用程序容器的默认值）。在 PE 头的 `DllCharacteristics` 中设置 `0x20` 位。此选项在 .NET v4.5 中引入。
-   `/ITANIUM`：目标处理器：Intel Itanium。目标文件格式：PE32+。
-   `/X64`：目标处理器：AMD/Intel X64 架构。目标文件格式：PE32+。
-   `/ARM`：目标处理器：ARM。目标文件格式：PE32。此选项在 .NET v4.5 中引入。
-   `/32BITPREFERRED`：映像文件可加载到任何进程中，但优先加载到 32 位进程。在 CLR 头的 `Flags` 中设置标志 `0x2002`。此选项在 .NET v4.5 中引入。
-   `/NOCORSTUB`：禁止生成 `CORExeMain` 存根（CLR 启动存根）。
-   `/STRIPRELOC`：指示不需要基址重定位。在 COFF 头中设置标志 `IMAGE_FILE_RELOC_STRIPPED`。
-   `/ENC=<file>`：从指定的源文件创建“编辑并继续”增量文件。此选项仅供 CLR 内部测试使用。请不要使用此选项，你无法用它做出任何有用的东西。
-   `/ERROR`：即使已报告编译错误，也尝试创建 PE 文件。使用 `/ERROR` 选项并不能保证 PE 文件一定会被创建：某些错误会导致中止，另一些错误则会直接导致 PE 文件创建失败。此选项还会禁用以下 IL 汇编器自动修正功能：
    -   未密封的值类型会自动标记为 *sealed*。
    -   同时声明为 *static* 和 *instance* 的方法会自动标记为 *static*。
    -   接口的非抽象、非虚实例方法会自动标记为 *abstract* 和 *virtual*。
    -   全局抽象方法会自动标记为 *nonabstract*。
    -   非静态全局字段和方法会自动标记为 *static*。

![image](img/sq.jpg) **警告** 除非你非常确定自己在做什么，否则不要使用 `/ERROR` 命令行选项。这很危险！你可能会制造出一个让应用程序崩溃的怪物。

### IL 反汇编器

IL 反汇编器的命令行结构如下：

```
ildasm[<选项>] [<输入文件名>] [<选项>]
```

如果未指定文件名，反汇编器将以图形模式启动。然后，你可以通过“文件/打开”菜单命令或将文件拖放到反汇编器的树视图窗口中，来打开特定的文件。

所有选项都通过选项键后的前三个字符识别，且不区分大小写。选项键可以是正斜杠（`/`）或连字符（`-`）。在指定参数的选项中，等号（`=`）与冒号（`:`）可以互换使用。

### 输出重定向选项

可用的选项如下：

-   `/OUT=<输出文件名>`：将输出定向到文件而不是 GUI。
-   `/OUT=CON`：将输出定向到启动 `ildasm.exe` 的控制台窗口，而不是 GUI。
-   `/TEXT`：`/OUT=CON` 的快捷方式。
-   `/HTML`：以 HTML 格式输出。此选项仅对定向到文件的输出有效。
-   `/RTF`：以 RTF 格式输出。此选项对定向到控制台的输出（选项 `/OUT=CON` 或 `/TEXT`）无效。

如果指定了 `/OUT` 选项或 `/TEXT` 选项，则也必须指定 `<输入文件名>`。

### ILAsm 代码格式化选项（仅适用于 PE 文件）

代码格式化选项指定将哪些信息以何种形式包含在反汇编文本中：

-   `/BYTES`：以十六进制注释形式显示实际的 IL 流字节。
-   `/RAWEH`：以规范（标签）形式显示结构化异常处理子句。
-   `/TOKENS`：以注释形式显示元数据令牌值。
-   `/SOURCE`：以注释形式显示原始源代码行。这要求被反汇编的 PE 文件附带 PDB 文件，并且存在原始源文件。如果在 PDB 文件中指定的位置找不到原始源文件，反汇编器会尝试在当前目录中查找。
-   `/LINENUM`：包含对原始源代码行的引用（`.line` 指令）。这要求被反汇编的 PE 文件附带 PDB 文件。
-   `/VISIBILITY=<vis>[+<vis>...]`：仅反汇编具有指定可见性的项。可见性子选项（`<vis>`）包括：
    -   `PUB`：公共
    -   `PRI`：私有
    -   `FAM`：族
    -   `ASM`：程序集
    -   `FAA`：族和程序集
    -   `FOA`：族或程序集
    -   `PSC`：私有范围
-   `/PUBONLY`：`/VIS=PUB` 的快捷方式。
-   `/QUOTEALLNAMES`：将所有名称括在单引号中。默认情况下，只对不符合 ILAsm 简单名称定义的名称加引号。
-   `/NOCA`：禁止输出自定义特性。
-   `/CAVERBAL`：以文字形式输出自定义特性初始化 Blob。默认为十六进制形式。
-   `/PROJECT`：在反汇编 Windows 运行时元数据文件时启用元数据适配器。WinRT 类型将自动转换为相应的 .NET 类型。此选项在 .NET v4.5 中引入，特定于 WinMD 程序集。
-   `/NOBAR`：禁止显示反汇编进度条的弹出窗口。

### 文件输出选项（仅适用于 PE 文件）

这些选项指定反汇编文本文件的编码。如果输出定向到 GUI 或控制台，则忽略这些选项。

-   `/UTF8`：使用 UTF-8 编码输出。默认为 ANSI。
-   `/UNICODE`：使用 Unicode（UTF-16）编码输出。

### 文件或控制台输出选项（仅适用于 PE 文件）

这些选项用于定向到文件或控制台的输出，如果输出定向到 GUI 则被忽略：

-   `/NOIL`：禁止输出 ILAsm 代码。
-   `/FORWARD`：使用前向类声明，类似于 ILDASM 1.0 和 1.1 版本。
-   `/TYPELIST`：输出模块中定义的所有类型列表，以在往返过程中保留类型声明顺序。
-   `/HEADERS`：在输出中包含 PE 头信息、运行时头信息和元数据头信息（作为注释）。
-   `/ITEM=<class>[::<method>[(<sig>)]`：仅反汇编指定的项。如果未指定 `<sig>`，则反汇编 `<class>` 中所有名为 `<method>` 的方法。如果未指定 `<method>`，则反汇编 `<class>` 的所有成员。



例如，`/ITEM="Foo"` 会生成 `Foo` 类及其所有成员的完整反汇编；`/ITEM="Foo::Bar"` 会生成 `Foo` 类中所有名为 `Bar` 的方法的反汇编。如果指定了方法名和签名，则签名的最后一个右括号应省略（这是 IL 反汇编程序中自 v2.0 开始的一个已知错误，在 v4.5 中仍未修复，这或许说明了该选项的流行程度）。例如，`/ITEM="Foo::Bar(instance void(int32,string)"` 会生成单个方法 `instance void Foo::Bar(int32,string)` 的反汇编。

*   `/STATS`：包含映像文件的统计信息（作为注释）。
*   `/CLASSLIST`：包含模块中定义的类的列表（作为注释）。
*   `/ALL`：组合 `/HEADER`、`/BYTES`、`/TOKENS`、`/CLASSLIST` 和 `/STATS` 选项。

### 元数据摘要选项

元数据摘要选项适用于文件或控制台输出，并且是唯一同时适用于 PE 和 COFF 托管文件的选项。如果将对象文件或对象库文件指定为输入文件，IL 反汇编程序会自动调用元数据摘要，而忽略所有其他选项。元数据摘要以注释形式输出。

*   `/METADATA[=<指定符>]`：显示元数据摘要。可选的 `<指定符>` 为以下之一（仅识别前三个字符，不区分大小写）：
    *   `MDHEADER`：显示元数据头信息和大小。
    *   `HEX`：显示签名的十六进制表示。
    *   `CSV`：显示 `#Strings`、`#Blob`、`#US` 和 `#GUID` 流的大小，以及元数据表及其记录的大小。
    *   `UNREX`：显示未解析的方法引用和未实现的方法定义列表。
    *   `SCHEMA`：显示元数据头和架构信息。
    *   `RAW`：显示原始形式的元数据表。
    *   `HEAPS`：显示原始形式的元数据堆。
    *   `VALIDATE`：调用元数据验证器并显示其输出。

*   `/OBJECTFILE=<对象文件名>`：显示对象库中单个对象文件的元数据摘要。此选项仅对托管 LIB 文件有效。

## 附录 E

![image](img/frontdot.jpg)

### 离线验证工具参考

微软 .NET Framework SDK 中附带了一个用于托管 PE 文件的离线验证工具 `PEVerify.exe`。该工具包含两个组件：元数据验证器 (`MDValidator`) 和 IL 验证器 (`ILVerifier`)。

`MDValidator` 在模块级别工作，对指定托管模块（PE 文件）的元数据执行有效性检查。指定模块是主模块还是辅助模块无关紧要。如果指定的模块是程序集的主模块，`MDValidator` 不会自动检查同一程序集的其他模块。

`ILVerifier` 在程序集级别工作，将程序集完全加载到内存中，解析内部引用，并验证程序集中所包含方法的 IL 代码。因此，如果指定的 PE 文件不是程序集的主模块，`ILVerifier` 将失败。

`MDValidator` 和 `ILVerifier` 所采用方法上的这种差异导致的结果是：只有单模块程序集才能通过验证工具的一次传递得到完全验证和校验。

`PEVerify` 工具如果在 PE 文件验证过程中发现错误，则将退出代码设置为 `1`，否则设置为 `0`。

命令行格式如下：

```
peverify <PE_file> <option>*
```

与 IL 汇编程序和 IL 反汇编程序不同，`PEVerify` 工具不允许在命令行上随意放置文件名和选项；相反，要验证的 PE 文件的名称必须是第一个命令行参数。另外，与汇编程序和反汇编程序选项仅通过前三个字符识别不同，`PEVerify` 选项必须完整拼写。

`PEVerify` 选项不区分大小写，选项键可以是正斜杠 (`/`) 或连字符 (`-`)。等号 (`=`) 不能用冒号 (`:`) 替换。

命令行选项包括以下内容：

*   `/IL`：检查 PE 结构并验证 IL 代码。
*   `/MD`：检查 PE 结构并验证元数据。如果既未指定 `/MD` 也未指定 `/IL`，则首先执行元数据验证；然后，如果没有发现元数据错误，则执行 IL 验证。如果指定了 `/MD` 或 `/IL` 选项，则仅分别执行元数据验证或 IL 验证。如果同时指定了 `/MD` 和 `/IL` 选项，则先执行元数据验证，然后执行 IL 验证，无论元数据验证阶段是否发现错误。
*   `/UNIQUE`：忽略重复的错误代码；仅报告每种错误类型的第一次出现。
*   `/HRESULT`：以十六进制格式显示错误代码。
*   `/CLOCK`：测量并报告验证和校验的时间。
*   `/IGNORE=<err_code>[,<err_code>...]`：忽略指定的错误代码。错误代码必须以十六进制格式指定。
*   `/IGNORE=@<err_code_file>`：忽略 `<err_code_file>` 中指定的错误代码，该文件是一个文本文件，包含以逗号和/或换行分隔的十六进制错误代码。
*   `/BREAK=<maxErrorCount>`：在出现 `<maxErrorCount>` 个错误后中止验证。`<maxErrorCount>` 的值是一个十进制数；如果为负数或未指定，则将 `<maxErrorCount>` 设置为 `1`。
*   `/TRANSPARENT`：仅验证安全透明方法；忽略安全关键和安全透明关键方法。此选项在 v4.0 中与透明度安全模型一同引入。
*   `/VERBOSE`：在 IL 验证错误消息中显示附加信息。
*   `/NOLOGO`：不显示产品版本和版权信息。
*   `/QUIET`：禁止报告错误；仅报告正在验证的文件和验证的最终结果。

以下示例演示了对一个异常错误的 PE 文件的验证，该文件是使用带有 `/ERROR` 选项的 IL 汇编程序创建的：

```
D:\MTRY>peverify mtry.exe /md /il /hresult /unique
Microsoft (R) .NET Framework PE Verifier  Version 4.0.30319.33440
Copyright (C) Microsoft Corporation. All rights reserved.

MD: Error: TypeDef is marked ValueType but not marked Sealed. [token:0x02000002]
MD: Error: TypeDef is not marked Nested but has an encloser type. [token:0x02000006]
MD: Error: Global item (field,method) must be Public, Private, or PrivateScope. [token:0x04000002]
MD: Error: Global item (field,method) must be Static. [token:0x04000002]
MD: Error: Field name value__ is reserved for Enums only. [token:0x04000008]
MD: Error: Illegal use of type 'void' in signature. [token:0x06000001]
MD: Error: Constructor, initializer must return void. [token:0x06000005]
MD: Error: ELEMENT_TYPE_SENTINEL is only allowed in MemberRef signatures. [token:0x06000009]
MD: Error: Trailing ELEMENT_TYPE_SENTINEL in signature. [token:0x06000009]
MD: Error: Signature has invalid calling convention=0x00000023. [token:0x0600000D]
MD: Error: Signature containing ELEMENT_TYPE_SENTINEL must be VARARG. [token:0x0A000006]
MD: Error: Multiple ELEMENT_TYPE_SENTINEL in signature. [token:0x0A000006]
MD: Error: FieldLayout2 record has Field token=0x04000003 marked Static. [token:0x00000001]
13 Errors Verifying mtry.exe
```

### 错误代码与消息

在表 E-1 和表 E-2 中，`0xff`、`0xffff` 和 `0xffffffff` 表示十六进制数，`99` 表示十进制数。

表 E-1.

# 元数据验证错误代码与消息

| HRESULT | 错误消息 |
| --- | --- |
| `0x80131203` | 错误（结构）：表=`0xffffffff`，列=`0xffffffff`，行=`0xffffffff` 中的 rid 超出范围。 |
| `0x80131204` | 错误（结构）：表=`0xffffffff`，列=`0xffffffff`，行=`0xffffffff` 中的编码令牌类型超出范围。 |
| `0x80131205` | 错误（结构）：表=`0xffffffff`，列=`0xffffffff`，行=`0xffffffff` 中的编码 rid 超出范围。 |
| `0x80131206` | 错误（结构）：表=`0xffffffff`，列=`0xffffffff`，行=`0xffffffff` 包含无效的字符串偏移量。 |
| `0x80131207` | 错误（结构）：表=`0xffffffff`，列=`0xffffffff`，行=`0xffffffff` 包含无效的 GUID 偏移量。 |
| `0x80131208` | 错误（结构）：表=`0xffffffff`，列=`0xffffffff`，行=`0xffffffff` 包含无效的 BLOB 偏移量。 |
| `0x80131209` | 错误：找到多个模块记录。 |
| `0x8013120A` | 错误：模块没有 MVID。 |
| `0x8013120B` | 错误：TypeRef 没有名称。 |
| `0x8013120C` | 错误：TypeRef 出现重复，令牌=`0xffffffff`。 |
| `0x8013120D` | 错误：TypeDef 没有名称。 |
| `0x8013120E` | 错误：基于名称+命名空间的 TypeDef 出现重复，令牌=`0xffffffff`。 |
| `0x8013120F` | 警告：基于 GUID 的 TypeDef 出现重复，令牌=`0xffffffff`。 |
| `0x80131210` | 错误：不是接口也不是 Object 类的 TypeDef 扩展了 Nil 令牌。 |
| `0x80131211` | 错误：Object 类的 TypeDef 扩展了令牌=`0xffffffff`，该令牌不为 nil。 |
| `0x80131212` | 错误：TypeDef 扩展的令牌=`0xffffffff` 被标记为 Sealed。 |
| `0x80131213` | 错误：TypeDef 是已删除记录，但未标记 RTSpecialName。 |
| `0x80131214` | 错误：TypeDef 标记了 RTSpecialName，但不是已删除记录。 |
| `0x80131215` | 错误：MethodImpl 重写了私有方法（令牌=`0xffffffff`）。 |
| `0x80131216` | 错误：程序集名称包含路径和/或扩展名。 |
| `0x80131217` | 错误：文件使用了保留的系统名称。 |
| `0x80131218` | 错误：MethodImpl 包含静态的重写方法（令牌=`0xffffffff`）。 |
| `0x80131219` | 错误：TypeDef 被标记为 Interface，但不是 Abstract。 |
| `0x8013121A` | 错误：TypeDef 被标记为 Interface，但扩展了非 Nil 令牌=`0xffffffff`。 |
| `0x8013121B` | 警告：TypeDef 被标记为 Interface，但没有 GUID。 |
| `0x8013121C` | 错误：MethodImpl 重写了 final 方法（令牌=`0xffffffff`）。 |
| `0x8013121D` | 错误：TypeDef 被标记为 ValueType，但未标记 Sealed。 |
| `0x8013121E` | 错误：参数设置了无效的标志 `0xffffffff`。 |
| `0x8013121F` | 错误：InterfaceImpl 出现重复，令牌=`0xffffffff`。 |
| `0x80131220` | 错误：MemberRef 没有名称。 |
| `0x80131221` | 错误：MemberRef 名称以 _VtblGap 开头。 |
| `0x80131222` | 错误：MemberRef 名称以 _Deleted 开头。 |
| `0x80131223` | 错误：MemberRef 的父级为 Nil，但模块是一个 PE 文件。 |
| `0x80131224` | 错误：MemberRef 签名包含无效的调用约定=`0xffffffff`。 |
| `0x80131225` | 错误：MemberRef 的父级是 MethodDef，但调用约定不是 VARARG（父级:`0xffffffff`；调用约定: `0xffffffff`）。 |
| `0x80131226` | 错误：MemberRef 的名称与父级 MethodDef 不同，令牌=`0xffffffff`。 |
| `0x80131227` | 错误：MemberRef 的固定部分签名与父级 MethodDef 不同，令牌=`0xffffffff`。 |
| `0x80131228` | 警告：MemberRef 出现重复，令牌=`0xffffffff`。 |
| `0x80131229` | 错误：ClassLayout 的父级 TypeDef 令牌=`0xffffffff` 被标记为 AutoLayout。 |
| `0x8013122A` | 错误：ClassLayout 包含无效的 PackingSize；有效的值集合为 {1,2,4,...,128}（父级: `0xffffffff`；PackingSize: `99`）。 |
| `0x8013122B` | 错误：ClassLayout 出现重复（父级: `0xffffffff`；重复的 rid: `0xffffffff`）。 |
| `0x8013122C` | 错误：FieldLayout2 记录包含无效偏移量（字段: `0xffffffff`；偏移量: `0xffffffff`）。 |
| `0x8013122D` | 错误：字段令牌=`0xffffffff` 的 FieldLayout2 记录的父级为 TypeDefNil。 |
| `0x8013122E` | 错误：类型的字段的 FieldLayout2 记录没有对应的 ClassLayout 记录（字段: `0xffffffff`；类型: `0xffffffff`）。 |
| `0x8013122F` | 错误：为标记为 AutoLayout 的类型的字段指定了显式偏移量（字段: `0xffffffff`；类型: `0xffffffff`）。 |
| `0x80131230` | 错误：字段令牌=`0xffffffff` 的 FieldLayout2 记录被标记为 Static。 |
| `0x80131231` | 错误：FieldLayout2 记录出现重复，rid=`0xffffffff`。 |
| `0x80131232` | 错误：ModuleRef 没有名称。 |
| `0x80131233` | 警告：ModuleRef 出现重复，令牌=`0xffffffff`。 |
| `0x80131234` | 错误：TypeRef 包含无效的解析范围。 |
| `0x80131235` | 错误：TypeDef 被标记为 Nested，但没有封闭类型。 |
| `0x80131236` | 警告：类型扩展的 TypeRef 解析为同一模块中的 TypeDef（TypeRef: `0xffffffff`；TypeDef: `0xffffffff`）。 |
| `0x80131237` | 错误：签名的大小为零。 |
| `0x80131238` | 错误：签名在字节=`0xffffffff` 处没有足够的剩余字节（按压缩方案指示）。 |
| `0x80131239` | 错误：签名包含无效的调用约定=`0xffffffff`。 |
| `0x8013123A` | 错误：方法被标记为 Static，但调用约定=`0xffffffff` 被标记为 HASTHIS。 |
| `0x8013123B` | 错误：方法未标记为 Static，但调用约定=`0xffffffff` 未标记为 HASTHIS。 |
| `0x8013123C` | 错误：签名在字节=`0xffffffff` 处没有参数计数。 |
| `0x8013123D` | 错误：修饰符后签名缺少元素类型（修饰符: `0xff`；偏移量: `0xffffffff`）。 |
| `0x8013123E` | 错误：元素 `0xffff` 后签名缺少令牌。 |
| `0x8013123F` | 错误：签名包含无效令牌（令牌: `0xffffffff`；偏移量: `0xffffffff`）。 |
| `0x80131240` | 错误：签名在字节=`0xffffffff` 处缺少函数指针。 |
| `0x80131241` | 错误：签名的函数指针在字节=`0xffffffff` 处缺少参数计数。 |
| `0x80131242` | 错误：签名在字节=`0xffffffff` 处缺少秩。 |
| `0x80131243` | 错误：签名在字节=`0xffffffff` 处缺少数组的维度计数。 |
| `0x80131244` | 错误：签名在字节=`0xffffffff` 处缺少数组的维度大小。 |
| `0x80131245` | 错误：签名在字节=`0xffffffff` 处缺少数组的下界计数。 |
| `0x80131246` | 错误：签名在字节=`0xffffffff` 处缺少数组的下界。 |
| `0x80131247` | 错误：签名包含无效的 ELEMENT_TYPE_*（元素类型: `0xffffffff`；偏移量: `0xffffffff`）。 |
| `0x80131248` | 错误：签名在字节=`0xffffffff` 处缺少 VALUEARRAY 的大小。 |
| `0x80131249` | 错误：字段签名包含无效的调用约定=`0xffffffff`。 |
| `0x8013124A` | 错误：方法没有名称。 |
| `0x8013124B` | 错误：方法的父级为 Nil。 |
| `0x8013124C` | 错误：方法出现重复，令牌=`0xffffffff`。 |
| `0x8013124D` | 错误：字段没有名称。 |
| `0x8013124E` | 错误：字段的父级为 Nil。 |
| `0x8013124F` | 错误：字段出现重复，令牌=`0xffffffff`。 |
| `0x80131250` | 错误：找到多个程序集记录。 |
| `0x80131251` | 错误：程序集没有名称。 |
| `0x80131252` | 错误：签名中 ELEMENT_TYPE_CLASS（_VALUETYPE）之后的令牌 `0xffffffff` 是值类型（分别是类）。 |
| `0x80131253` | 错误：ClassLayout 的父级 TypeDef 令牌=`0xffffffff` 被标记为 Interface。 |
| `0x80131255` | 错误：AssemblyRef 没有名称。 |
| `0x80131256` | 错误：TypeDef 未标记为 Nested，但有封闭类型。 |
| `0x80131258` | 错误：文件没有名称。 |
| `0x80131259` | 错误：ExportedType 没有名称。 |
| `0x8013125A` | 错误：TypeDef 扩展了自身的子级。 |
| `0x8013125B` | 错误：ManifestResource 没有名称。 |
| `0x8013125C` | 错误：文件出现重复，令牌=`0xffffffff`。 |
| `0x8013125D` | 错误：文件名是完全限定的，但不应该如此。 |
| `0x8013125E` | 错误：ExportedType 出现重复，令牌=`0xffffffff`。 |
| `0x8013125F` | 错误：ManifestResource 按名称出现重复，令牌=`0xffffffff`。 |

- 错误代码 `0x80131260`：`ManifestResource` 未标记为 `Public` 或 `Private`。
- 错误代码 `0x80131262`：`Enum` 中的字段 `value__`（标记=`0xffffffff`）被标记为 `static`。
- 错误代码 `0x80131263`：`Enum` 中的字段 `value__`（标记=`0xffffffff`）未标记为 `RTSpecialName`。
- 错误代码 `0x80131264`：`Enum` 中的字段（标记=`0xffffffff`）未标记为 `static`。
- 错误代码 `0x80131265`：`Enum` 中的字段（标记=`0xffffffff`）未标记为 `literal`。
- 错误代码 `0x80131267`：`Enum` 中字段（标记=`0xffffffff`）的签名与枚举类型不匹配。
- 错误代码 `0x80131268`：`Enum` 中的字段 `value__`（标记=`0xffffffff`）不是第一个字段。
- 错误代码 `0x80131269`：字段（标记=`0xffffffff`）被标记为 `RTSpecialName` 但未命名为 `value__`。
- 错误代码 `0x8013126A`：字段名 `value__` 仅供 `Enum` 使用。
- 错误代码 `0x8013126B`：`Interface` 中的实例字段。
- 错误代码 `0x8013126C`：`Interface` 中的非公共字段。
- 错误代码 `0x8013126D`：全局项（字段、方法）必须为 `Public`、`Private` 或 `PrivateScope`。
- 错误代码 `0x8013126E`：全局项（字段、方法）必须为 `Static`。
- 错误代码 `0x80131270`：类型/实例构造函数的 `RVA` 为零。
- 错误代码 `0x80131271`：字段标记为 `marshaled` 但没有封送信息。
- 错误代码 `0x80131272`：字段有封送信息但未标记为 `marshaled`。
- 错误代码 `0x80131273`：字段标记为 `HasDefault` 但没有常量值。
- 错误代码 `0x80131274`：字段有常量值但未标记为 `HasDefault`。
- 错误代码 `0x80131275`：项（字段、方法）标记为 `HasSecurity` 但没有安全信息。
- 错误代码 `0x80131276`：项（字段、方法）有安全信息但未标记为 `HasSecurity`。
- 错误代码 `0x80131277`：`PInvoke` 项（字段、方法）必须为 `Static`。
- 错误代码 `0x80131278`：`PInvoke` 项（字段、方法）没有 `Implementation Map`。
- 错误代码 `0x80131279`：项（字段、方法）有 `Implementation Map` 但未标记为 `PInvoke`。
- 警告 `0x8013127A`：项（字段、方法）有无效的 `Implementation Map`。
- 错误代码 `0x8013127B`：`Implementation Map` 有无效的 `Module Ref`，标记=`0xffffffff`。
- 错误代码 `0x8013127C`：`Implementation Map` 有无效的 `Member Forwarded`，标记=`0xffffffff`。
- 错误代码 `0x8013127D`：`Implementation Map` 没有导入名称。
- 错误代码 `0x8013127E`：`Implementation Map` 有无效的调用约定 `0xff`。
- 错误代码 `0x8013127F`：项（字段、方法）有无效的访问标志。
- 错误代码 `0x80131280`：字段同时标记为 `InitOnly` 和 `Literal`。
- 错误代码 `0x80131281`：`Literal` 字段必须为 `Static`。
- 错误代码 `0x80131282`：项（字段、方法）标记为 `RTSpecialName` 但未标记为 `SpecialName`。
- 错误代码 `0x80131283`：非抽象类型中的抽象方法（标记=`0xffffffff`）。
- 错误代码 `0x80131284`：接口中既非静态也非抽象的方法（标记=`0xffffffff`）。
- 错误代码 `0x80131285`：接口中的非公共方法（标记=`0xffffffff`）。
- 错误代码 `0x80131286`：接口中的实例构造函数（标记=`0xffffffff`）。
- 错误代码 `0x80131287`：全局构造函数。
- 错误代码 `0x80131288`：类型中的静态实例构造函数（标记=`0xffffffff`）。
- 错误代码 `0x80131289`：类型中的构造函数/初始化器（标记=`0xffffffff`）未标记为 `SpecialName`、`RTSpecialName`。
- 错误代码 `0x8013128A`：类型中的虚构造函数/初始化器（标记=`0xffffffff`）。
- 错误代码 `0x8013128B`：类型中的抽象构造函数/初始化器（标记=`0xffffffff`）。
- 错误代码 `0x8013128C`：类型中的非静态类型初始化器（标记=`0xffffffff`）。
- 错误代码 `0x8013128D`：标记为 `Abstract`/`Runtime`/`InternalCall`/`Imported` 的方法必须具有零 `RVA`，反之亦然。
- 错误代码 `0x8013128E`：方法标记为 `Final`/`NewSlot` 但未标记为 `Virtual`。
- 错误代码 `0x8013128F`：静态方法不能为 `Final` 或 `Virtual`。
- 错误代码 `0x80131290`：方法不能同时为 `Abstract` 和 `Final`。
- 错误代码 `0x80131291`：抽象方法标记为 `ForwardRef`。
- 错误代码 `0x80131292`：抽象方法标记为 `PInvokeImpl`。
- 错误代码 `0x80131293`：抽象方法未标记为 `Virtual`。
- 错误代码 `0x80131294`：非抽象方法未标记为 `ForwardRef`。
- 错误代码 `0x80131295`：非抽象方法必须具有 `RVA` 或是 `PInvokeImpl` 或 `Runtime`。
- 错误代码 `0x80131296`：`PrivateScope` 方法的 `RVA` 为零。
- 错误代码 `0x80131297`：全局方法标记为 `Abstract`、`Virtual`。
- 错误代码 `0x80131298`：签名包含长形式（例如 `ELEMENT_TYPE_CLASS`<`System.String` 的标记>）。
- 警告 `0x80131299`：方法具有多个语义。
- 错误代码 `0x8013129A`：方法具有无效的语义关联（标记=`0xffffffff`）。
- 错误代码 `0x8013129B`：方法具有不存在的语义关联（标记=`0xffffffff`）。
- 错误代码 `0x8013129C`：`MethodImpl` 重写了非虚方法（标记=`0xffffffff`）。
- 错误代码 `0x8013129E`：方法为关联（标记=`0xffffffff`）设置了多个语义标志。
- 错误代码 `0x8013129F`：方法未为关联（标记=`0xffffffff`）设置任何语义标志。
- 警告 `0x801312A1`：无法识别的 `Hash Algorithm ID`（`0xffffffff`）。
- 错误代码 `0x801312A4`：常量父标记（`0xffffffff`）超出范围。
- 错误代码 `0x801312A5`：无效的 `Assembly` 标志（`0xffff`）。
- 警告 `0x801312A6`：`TypeDef`（标记=`0xffffffff`）与 `TypeRef` 同名。
- 错误代码 `0x801312A7`：`InterfaceImpl` 具有无效的实现类型（`0xffffffff`）。
- 错误代码 `0x801312A8`：`InterfaceImpl` 具有无效的被实现类型（`0xffffffff`）。
- 错误代码 `0x801312A9`：`TypeDef` 有安全信息但未标记为 `HasSecurity`。
- 错误代码 `0x801312AA`：`TypeDef` 标记为 `HasSecurity` 但没有安全信息。
- 错误代码 `0x801312AB`：类型构造函数必须没有参数。
- 错误代码 `0x801312AC`：`ExportedType` 具有无效的 `Implementation`（标记=`0xffffffff`）。
- 错误代码 `0x801312AD`：`MethodImpl` 的方法体来自其他 `TypeDef`（标记=`0xffffffff`）。
- 错误代码 `0x801312AE`：类型构造函数具有无效的调用约定。
- 错误代码 `0x801312AF`：`MethodImpl` 具有无效的 `Type` 标记=`0xffffffff`。
- 错误代码 `0x801312B0`：`MethodImpl` 在 `Interface` 中声明（标记=`0xffffffff`）。
- 错误代码 `0x801312B1`：`MethodImpl` 具有无效的 `MethodDeclaration` 标记=`0xffffffff`。
- 错误代码 `0x801312B2`：`MethodImpl` 具有无效的 `MethodBody` 标记=`0xffffffff`。
- 错误代码 `0x801312B3`：`MethodImpl` 有重复项（`rid`=`0xffffffff`）。
- 错误代码 `0x801312B4`：字段具有无效的父级（标记=`0xffffffff`）。
- 警告 `0x801312B5`：参数顺序错乱（参数：`#99`；序号：`#99`）。
- 错误代码 `0x801312B6`：参数的序号超过参数个数（参数：`#99`；序号：`#99`；参数个数：`#99`）。
- 错误代码 `0x801312B7`：参数 `#99` 标记为 `HasFieldMarshal` 但没有封送信息。
- 错误代码 `0x801312B8`：参数 `#99` 有封送信息但未标记为 `HasFieldMarshal`。
- 错误代码 `0x801312BA`：参数 `#99` 标记为 `HasDefault` 但没有常量值。
- 错误代码 `0x801312BB`：参数 `#99` 有常量值但未标记为 `HasDefault`。
- 错误代码 `0x801312BC`：属性具有无效的作用域（标记=`0xffffffff`）。
- 错误代码 `0x801312BD`：属性没有名称。
- 错误代码 `0x801312BE`：属性没有签名。
- 错误代码 `0x801312BF`：属性有重复项（标记=`0xffffffff`）。
- 错误代码 `0x801312C0`：属性具有无效的调用约定（`0xff`）。
- 错误代码 `0x801312C1`：属性标记为 `HasDefault` 但没有常量值。
- 错误代码 `0x801312C2`：属性有常量值但未标记为 `HasDefault`。
- 错误代码 `0x801312C3`：属性的关联方法具有无效语义（方法：`0xffffffff`；语义：`0xffffffff`）。
- 错误代码 `0x801312C4`：属性的关联方法具有无效标记（`0xffffffff`）。
- 错误代码 `0x801312C5`：属性的关联方法属于其他类型（方法：`0xffffffff`；类型：`0xffffffff`）。
- 错误代码 `0x801312C6`：类型为（`0xff`）的常量必须具有 null 值。
- 错误代码 `0x801312C7`：类型为（`0xff`）的常量必须具有非 null 值。

| 错误码 | 错误描述 |
|--------|----------|
| `0x801312C8` | 错误：事件的作用域无效（token=`0xffffffff`）。 |
| `0x801312CA` | 错误：事件没有名称。 |
| `0x801312CB` | 错误：事件重复（token=`0xffffffff`）。 |
| `0x801312CC` | 错误：事件的 EventType 无效（token=`0xffffffff`）。 |
| `0x801312CD` | 错误：事件的 EventType（token=`0xffffffff`）不是类（flags=`0xffffffff`）。 |
| `0x801312CE` | 错误：事件的相关方法具有无效语义（method: `0xffffffff`; semantics: `0xffffffff`）。 |
| `0x801312CF` | 错误：事件的相关方法的 token 无效（`0xffffffff`）。 |
| `0x801312D0` | 错误：事件的相关方法属于另一个类型（method: `0xffffffff`; type: `0xffffffff`）。 |
| `0x801312D1` | 错误：事件没有与 AddOn 相关的方法。 |
| `0x801312D2` | 错误：事件没有与 RemoveOn 相关的方法。 |
| `0x801312D3` | 错误：ExportedType 的名称空间+名称与 TypeDef 相同，token `0xffffffff`。 |
| `0x801312D4` | 错误：ManifestResource 引用非 PE 文件但偏移量不为 0。 |
| `0x801312D5` | 错误：Decl.Security 分配给无效项（token=`0xffffffff`）。 |
| `0x801312D6` | 错误：Decl.Security 具有无效的操作标志（`0xffffffff`）。 |
| `0x801312D7` | 错误：Decl.Security 没有关联的权限 BLOB。 |
| `0x801312D8` | 错误：ManifestResource 具有无效的 Implementation（token=`0xffffffff`）。 |
| `0x801312DB` | 错误：构造函数、初始化器必须返回 void。 |
| `0x801312DC` | 错误：事件的 Fire 方法（`0xffffffff`）必须返回 void。 |
| `0x801312DD` | 警告：无效的区域设置字符串。 |
| `0x801312DE` | 错误：Constant 的父级类型无效（token=`0xffffffff`）。 |
| `0x801312DF` | 错误：ELEMENT_TYPE_SENTINEL 只允许出现在 MemberRef 签名中。 |
| `0x801312E0` | 错误：包含 ELEMENT_TYPE_SENTINEL 的签名必须是 VARARG。 |
| `0x801312E1` | 错误：签名中有多个 ELEMENT_TYPE_SENTINEL。 |
| `0x801312E2` | 错误：签名末尾有 ELEMENT_TYPE_SENTINEL。 |
| `0x801312E3` | 错误：签名缺少第 `99` 个参数。 |
| `0x801312E4` | 错误：byref 类型的字段。 |
| `0x801312E5` | 错误：ValueType 中的同步方法（token=`0xffffffff`）。 |
| `0x801312E6` | 错误：全名长度超过最大允许值（长度：`99`；最大值：`99`）。 |
| `0x801312E9` | 错误：ManifestResource 具有无效的标志（`0xffffffff`）。 |
| `0x801312EA` | 警告：ExportedType 没有 TypeDefId。 |
| `0x801312EB` | 错误：文件具有无效的标志（`0xffffffff`）。 |
| `0x801312EC` | 错误：文件没有哈希 BLOB。 |
| `0x801312ED` | 错误：模块没有名称。 |
| `0x801312EE` | 错误：模块名称是完全限定的。 |
| `0x801312EF` | 错误：TypeDef 标记为 RTSpecialName 但不是 SpecialName。 |
| `0x801312F0` | 错误：TypeDef 扩展了接口（token=`0xffffffff`）。 |
| `0x801312F1` | 错误：类型/实例构造函数标记为 PInvokeImpl。 |
| `0x801312F2` | 错误：System.Enum 未标记为 Class。 |
| `0x801312F3` | 错误：System.Enum 必须扩展 System.ValueType。 |
| `0x801312F4` | 错误：MethodImpl 的 Decl 和 Body 方法签名不匹配。 |
| `0x801312F5` | 错误：Enum 包含方法。 |
| `0x801312F6` | 错误：Enum 实现了接口。 |
| `0x801312F7` | 错误：Enum 包含属性。 |
| `0x801312F8` | 错误：Enum 包含一个或多个事件。 |
| `0x801312F9` | 错误：TypeDef 具有无效的方法列表（>方法数+1）。 |
| `0x801312FA` | 错误：TypeDef 具有无效的字段列表（>字段数+1）。 |
| `0x801312FB` | 错误：Constant 具有非法类型（`0xff`）。 |
| `0x801312FC` | 错误：Enum 没有实例字段。 |
| `0x801312FD` | 错误：Enum 有多个实例字段。 |
| `0x80131B00` | 错误：InterfaceImpl 的实现类型（`0xffffffff`）未标记为 tdInterface。 |
| `0x80131B01` | 错误：字段标记为 HasRVA 但没有 RVA 记录。 |
| `0x80131B02` | 错误：字段分配的 RVA 为零。 |
| `0x80131B03` | 错误：方法同时拥有 RVA!=0 和 Implementation Map。 |
| `0x80131B04` | 错误：标志中存在额外位（`0xffffffff`）。 |
| `0x80131B05` | 错误：TypeDef 扩展了自身。 |
| `0x80131B06` | 错误：System.ValueType 必须扩展 System.Object。 |
| `0x80131B07` | 警告：TypeDef 扩展了 TypeSpec（`0xffffffff`），版本 1 不支持。 |
| `0x80131B09` | 错误：值类既没有字段也没有大小参数。 |
| `0x80131B0A` | 错误：接口标记为 Sealed。 |
| `0x80131B0B` | 错误：NestedClass 记录中的 NestedClass token（`0xffffffff`）不是有效的 TypeDef。 |
| `0x80131B0C` | 错误：NestedClass 记录中的 EnclosingClass token（`0xffffffff`）不是有效的 TypeDef。 |
| `0x80131B0D` | 错误：重复的 NestedClass 记录（`0xffffffff`）。 |
| `0x80131B0E` | 错误：嵌套类型 token 有多个 EnclosingClass token（嵌套：`0xffffffff`；外部类：`0xffffffff`、`0xffffffff`）。 |
| `0x80131B0F` | 错误：FieldRVA 记录中字段 `0xffffffff` 的 RVA 为零。 |
| `0x80131B10` | 错误：FieldRVA 记录中的字段 token 无效（字段：`0xffffffff`；RVA：`0xffffffff`）。 |
| `0x80131B11` | 错误：另一个 FieldRVA 记录中存在相同的 RVA（RVA：`0xffffffff`；字段：`0xffffffff`）。 |
| `0x80131B12` | 错误：另一个 FieldRVA 记录中存在相同的字段（字段：`0xffffffff`；记录：`0xffffffff`）。 |
| `0x80131B13` | 错误：CLR 头中指定为 EntryPoint 的 token 无效。 |
| `0x80131B14` | 错误：CLR 头中指定为 EntryPoint 的是实例方法 token。 |
| `0x80131B15` | 错误：Enum 的实例字段类型无效（`0xffffffff`）。 |
| `0x80131B16` | 错误：方法具有无效的 RVA（`0xffffffff`）。 |
| `0x80131B17` | 错误：文本字段没有常量值。 |
| `0x80131B18` | 错误：类实现了接口但未实现方法（类：`0xffffffff`；接口：`0xffffffff`；方法：`0xffffffff`）。 |
| `0x80131B19` | 错误：CustomAttribute 的 Parent token 无效（`0xffffffff`）。 |
| `0x80131B1A` | 错误：CustomAttribute 的 Type token 无效（`0xffffffff`）。 |
| `0x80131B1B` | 错误：CustomAttribute 的 Type（`0xffffffff`）不是构造函数。 |
| `0x80131B1C` | 错误：CustomAttribute 的 Type（`0xffffffff`）签名无效。 |
| `0x80131B1D` | 错误：CustomAttribute 的 Type（`0xffffffff`）没有签名。 |
| `0x80131B1E` | 错误：CustomAttribute 的 blob 具有无效的 prolog（`0xffff`）。 |
| `0x80131B1F` | 错误：方法具有无效的局部签名 token（`0xffffffff`）。 |
| `0x80131B20` | 错误：方法具有无效的头。 |
| `0x80131B21` | 错误：EntryPoint 方法有多个参数。 |
| `0x80131B22` | 错误：EntryPoint 方法必须返回 void、int 或 unsigned int。 |
| `0x80131B23` | 错误：EntryPoint 方法必须接受字符串向量作为参数，或者没有参数。 |
| `0x80131B24` | 错误：签名中非法使用类型 'void'。 |
| `0x80131B25` | 错误：接口方法的多个实现（类：`0xffffffff`；接口：`0xffffffff`；方法：`0xffffffff`）。 |
| `0x80131B26` | 错误：GenericParam 没有名称。 |
| `0x80131B27` | 警告：GenericParam 的所属者为空。 |
| `0x80131B28` | 错误：GenericParam 基于所属者和名称重复，token=`0xffffffff`。 |
| `0x80131B29` | 错误：GenericParam 基于所属者和编号重复，token=`0xffffffff`。 |
| `0x80131B2A` | 错误：GenericParam 在所属者中顺序错乱。 |
| `0x80131B2B` | 错误：GenericParam 按编号顺序错乱。 |
| `0x80131B2C` | 错误：GenericParam 是协变或逆变的，但其所属者 token（`0xffffffff`）不是接口或委托。 |
| `0x80131B2D` | 错误：GenericParam 是方法类型参数，必须是非变体的，不能是协变或逆变。 |
| `0x80131B2E` | 错误：GenericParam 的标志中包含无效的变体值（`0xffffffff`）。 |
| `0x80131B2F` | 错误：GenericParam 的标志（`0xffffffff`）中包含不一致的特殊约束 ReferenceTypeConstraint 和 ValueTypeConstraint。 |
| `0x80131B30` | 错误：GenericParamConstraint 的所属者为空。 |
| `0x80131B31` | 错误：GenericParamConstraint 基于所属者和约束重复，token=`0xffffffff`。 |
| `0x80131B32` | 错误：GenericParamConstraint 与同一所属者的先前约束不连续，token=`0xffffffff`。 |
| `0x80131B33` | 错误：MethodSpec 的方法为空。 |

### 表 E-2. IL 验证错误代码和消息

| HRESULT | 错误消息 |
| --- | --- |
| `0x80131B34` | 错误：`MethodSpec` 的方法和实例化有重复，令牌=`0xffffffff`。 |
| `0x80131B35` | 错误：`MethodSpec` 签名具有无效的调用约定=`0xffffffff`。 |
| `0x80131B36` | 错误：`MethodSpec` 签名在字节=`0xffffffff` 处缺少元数。 |
| `0x80131B37` | 错误：`MethodSpec` 签名缺少类型参数 # `99`。 |
| `0x80131B38` | 错误：`MethodSpec` 具有元数 `99` 的泛型方法，但实例化的元数不同为 `99`。 |
| `0x80131B39` | 错误：`MethodSpec` 方法不是泛型方法。 |
| `0x80131B3A` | 错误：在字节=`0xffffffff` 处，签名缺少实例化泛型类型的元数。 |
| `0x80131B3B` | 错误：在字节=`0xffffffff` 处，签名具有元数 `99` 的泛型类型，但实例化的元数为 `99`，两者不同。 |
| `0x80131B3C` | 错误：方法不能同时是泛型方法和类构造函数。 |
| `0x80131B3E` | 错误：方法不能同时是泛型方法并在导入类型上定义。 |
| `0x80131B3F` | 错误：方法不能同时是泛型方法并使用非默认调用约定。 |
| `0x80131B40` | 错误：`CLR` 头中的入口点是泛型方法的令牌。 |
| `0x80131B41` | 错误：方法签名是泛型的，但在字节=`0xffffffff` 处缺少其元数。 |
| `0x80131B42` | 错误：方法签名是泛型的，但在字节=`0xffffffff` 处其元数为零。 |
| `0x80131B43` | 错误：`MethodSpec` 签名在字节=`0xffffffff` 处具有元数 `0`。 |
| `0x80131B44` | 错误：在字节=`0xffffffff` 处，签名具有以元数 `0` 实例化的泛型类型。 |
| `0x80131B45` | 错误：`MethodDef` 签名具有元数 `99`，但令牌拥有 `99` 个 `GenericParams`。 |
| `0x80131B46` | 错误：`CLR` 头中的入口点是泛型类型中某个方法的令牌。 |
| `0x80131B47` | 错误：`MethodImpl` 用泛型方法重写非泛型方法（令牌=`0xffffffff`）。 |
| `0x80131B48` | 错误：`MethodImpl` 用非泛型方法重写泛型方法（令牌=`0xffffffff`）。 |
| `0x80131B49` | 错误：`MethodImpl` 用元数 `99` 的泛型方法重写元数 `99` 的泛型方法（令牌=`0xffffffff`）。 |
| `0x80131B4A` | 错误：`TypeDef` 扩展了一个 `TypeSpec`（`0xffffffff`），该 `TypeSpec` 不是实例化类型。 |
| `0x80131B4B` | 错误：签名在偏移量 `0xffffffff` 处具有以 `ByRef` 实例化的类型。 |
| `0x80131B4C` | 错误：`MethodSpec` 在偏移量 `0xffffffff` 处具有以 `ByRef` 实例化的类型。 |
| `0x80131B4D` | 错误：`TypeSpec` 具有空签名。 |
| `0x80131B4E` | 错误：`TypeSpec` 的签名包含一个或多个哨兵元素。 |
| `0x80131B4F` | 错误：`TypeDef` 是泛型但具有显式布局。 |
| `0x80131B50` | 错误：签名在 `ELEMENT_TYPE_CLASS`（`_VALUETYPE`）之后有一个令牌，该令牌不是 `TypeDef` 或 `TypeRef`（令牌：`0xffffffff`；偏移量：`0xffffffff`）。 |
| `0x80131B51` | 警告：此类未在此模块中实现接口方法（类：`0xffffffff`；接口：`0xffffffff`；方法：`0xffffffff`）。 |
| `0x80131810` | 未知操作码 [`0xffffffff`]。 |
| `0x80131811` | 未知调用约定 [`0xffffffff`]。 |
| `0x80131812` | 未知 `ELEMENT_TYPE` [`0xffffffff`]。 |
| `0x80131818` | 内部错误。 |
| `0x80131819` | 堆栈过大。 |
| `0x8013181A` | 数组名称过长。 |
| `0x80131820` | 方法末尾有直落。 |
| `0x80131821` | Try 起始 >= Try 结束。 |
| `0x80131822` | Try 结束 > 代码大小。 |
| `0x80131823` | 处理程序起始 >= 处理程序结束。 |
| `0x80131824` | 处理程序结束 > 代码大小。 |
| `0x80131826` | Try 块起始于指令中间。 |
| `0x80131827` | 处理程序起始于指令中间。 |
| `0x80131829` | Try 块与另一个块重叠。 |
| `0x8013182A` | Try 块与筛选器/处理程序块相等。 |
| `0x8013182B` | Try 块在 finally 和 fault 之间共享。 |
| `0x8013182C` | 处理程序块与另一个块重叠。 |
| `0x8013182D` | 处理程序块与另一个块相同。 |
| `0x8013182E` | 筛选器块与另一个块重叠。 |
| `0x8013182F` | 筛选器块与另一个块相同。 |
| `0x80131830` | 筛选器包含 try。 |
| `0x80131831` | 筛选器包含处理程序。 |
| `0x80131832` | 嵌套筛选器。 |
| `0x80131833` | 筛选器起始 >= 代码大小。 |
| `0x80131834` | 筛选器起始于指令中间。 |
| `0x80131835` | 直落到异常块的末尾。 |
| `0x80131836` | 直落到异常处理程序中。 |
| `0x80131837` | 直落到异常筛选器中。 |
| `0x80131838` | 从 try 或 catch 块外部离开。 |
| `0x80131839` | 从 catch 处理程序外部重新抛出。 |
| `0x8013183A` | 从 finally 处理程序外部执行 endfinally。 |
| `0x8013183B` | 从异常筛选器块外部执行 endfilter。 |
| `0x8013183C` | 缺少 `Endfilter`。 |
| `0x8013183D` | 分支进入 try 块。 |
| `0x8013183E` | 分支进入异常处理程序块。 |
| `0x8013183F` | 分支进入异常筛选器块。 |
| `0x80131840` | 分支离开 try 块。 |
| `0x80131841` | 分支离开异常处理程序块。 |
| `0x80131842` | 分支离开异常筛选器块。 |
| `0x80131843` | 分支离开 finally 块。 |
| `0x80131844` | 从 try 块返回。 |
| `0x80131845` | 从异常处理程序块返回。 |
| `0x80131846` | 从异常筛选器块返回。 |
| `0x80131847` | Jmp/异常进入指令中间。 |
| `0x80131848` | 根据路径不同，类型不兼容。 |
| `0x80131849` | 根据路径不同，此处的初始化状态不同。 |
| `0x8013184A` | 根据路径不同，栈上的类型不兼容。 |
| `0x8013184B` | 根据路径不同，栈深度不同。 |
| `0x8013184C` | 缺少实例变量（`this`）。 |
| `0x8013184D` | 进入 try 块时 `this` 未初始化。 |
| `0x8013184E` | 在 `this` 未初始化时存储到 `this`。 |
| `0x8013184F` | 在 `this` 未初始化时从构造函数返回。 |
| `0x80131850` | 在所有字段初始化之前从构造函数返回。 |
| `0x80131851` | 在 `this` 未初始化时反向分支。 |
| `0x80131852` | 此参数需要值类型的 byref。 |
| `0x80131853` | 栈上的类型不兼容。 |
| `0x80131854` | 栈上的类型意外。 |
| `0x80131855` | 缺少异常的栈槽。 |
| `0x80131856` | 栈溢出。 |
| `0x80131857` | 栈下溢。 |
| `0x80131858` | 栈为空。 |
| `0x80131859` | 栈上存在未初始化的项。 |
| `0x8013185A` | 栈上需要 `I`、`I4` 或 `I8`。 |
| `0x8013185B` | 栈上需要 `R`、`R4` 或 `R8`。 |
| `0x8013185C` | 栈上出现意外的 `R`、`R4`、`R8` 或 `I8`。 |
| `0x8013185D` | 栈上需要数值类型。 |
| `0x8013185E` | 栈上需要 `Objref`。 |
| `0x8013185F` | 栈上需要 `Objref` 的地址。 |
| `0x80131860` | 栈上需要 `Byref`。 |
| `0x80131861` | 栈上需要指向函数的指针。 |
| `0x80131862` | 栈上需要一维数组。 |
| `0x80131863` | 栈上需要值类型实例。 |
| `0x80131864` | 栈上需要值类型的地址。 |
| `0x80131865` | 栈上出现意外的值类型实例。 |
| `0x80131866` | 此时局部变量不可用。 |
| `0x80131867` | 无法识别的局部变量编号。 |
| `0x80131868` | 无法识别的参数编号。 |
| `0x80131869` | 无法解析令牌。 |
| `0x8013186A` | 无法解析令牌的类型。 |
| `0x8013186B` | 需要 `memberRef`/`memberDef` 令牌。 |
| `0x8013186C` | 需要 `memberRef`/`fieldDef` 令牌。 |
| `0x8013186D` | 需要签名令牌。 |
| `0x8013186E` | 无法验证指令。 |
| `0x8013186F` | 操作数未指向有效的字符串引用。 |
| `0x80131870` | 返回类型为 `BYREF`、`TypedReference`、`ArgHandle` 或 `ArgIterator`。 |
| `0x80131871` | 从 void 函数返回时栈必须为空。 |
| `0x80131872` | 栈上缺少返回值。 |
| `0x80131873` | 栈上必须只包含返回值。 |
| `0x80131874` | 返回未初始化的数据。 |
| `0x80131875` | 非法的数组访问。 |
| `0x80131876` | 将非 Object 类型存储到 `Object` 数组中。 |

| 错误码 | 描述 |
|--------|------|
| `0x80131877` | 应为一维数组。 |
| `0x80131878` | 应为一维指针类型数组。 |
| `0x80131879` | 禁止访问数组字段。 |
| `0x8013187A` | 仅允许在可变参数方法中使用。 |
| `0x8013187B` | 应为值类型。 |
| `0x8013187C` | 方法不可见。 |
| `0x8013187D` | 字段不可见。 |
| `0x8013187E` | 此时无法使用该项。 |
| `0x8013187F` | 应为静态字段。 |
| `0x80131880` | 应为非静态字段。 |
| `0x80131881` | 禁止对该项取地址。 |
| `0x80131882` | 禁止对 byref 取地址。 |
| `0x80131883` | 禁止对文本字段取地址。 |
| `0x80131884` | 不能在构造函数外部更改 initonly 字段。 |
| `0x80131885` | 不能引发此对象。 |
| `0x80131886` | 对值类型方法调用 callvirt。 |
| `0x80131887` | 调用签名不匹配。 |
| `0x80131888` | 应为静态函数。 |
| `0x80131889` | 应为构造函数。 |
| `0x8013188A` | 不能对构造函数使用 callvirt。 |
| `0x8013188B` | 此处只允许使用 super::ctor 或 typeof(this)::ctor。 |
| `0x8013188C` | 可能多次调用了构造函数。 |
| `0x8013188D` | 无法识别的签名。 |
| `0x8013188E` | 无法解析数组类型。 |
| `0x8013188F` | ELEMENT_TYPE_PTR 类型的数组。 |
| `0x80131890` | ELEMENT_TYPE_BYREF 或 ELEMENT_TYPE_TYPEDBYREF 类型的数组。 |
| `0x80131891` | 无法验证 ELEMENT_TYPE_PTR。 |
| `0x80131892` | 不期望的可变参数。 |
| `0x80131893` | 不期望的 Void。 |
| `0x80131894` | BYREF 的 BYREF |
| `0x80131896` | 代码大小为 0。 |
| `0x80131897` | 无法识别的可变参数用法。 |
| `0x80131898` | 缺少 call/callvirt/calli。 |
| `0x80131899` | 不能将 byref 传递给尾调用。 |
| `0x8013189A` | 缺少 ret。 |
| `0x8013189B` | 尾调用应返回 Void 类型。 |
| `0x8013189C` | 尾调用的返回类型不兼容。 |
| `0x8013189D` | 尾调用后堆栈未清空。 |
| `0x8013189E` | 方法在指令中间结束。 |
| `0x8013189F` | 分支跳出方法。 |
| `0x801318A0` | finally 处理程序块重叠。 |
| `0x801318A1` | 词法嵌套。 |
| `0x801318A2` | 缺少 ldsfld/stsfld/ldind/stind/ldfld/stfld/ldobj/stobj/initblk/cpblk。 |
| `0x801318A3` | 缺少 ldind/stind/ldfld/stfld/ldobj/stobj/initblk/cpblk。 |
| `0x801318A4` | 应首先声明最内层的异常块。 |
| `0x801318A5` | 不允许对虚方法调用 call。 |
| `0x801318A6` | 不允许对抽象方法调用 call。 |
| `0x801318A7` | 堆栈上的数组类型不预期。 |
| `0x801318A9` | 试图在堆栈非空时进入 try 块。 |
| `0x801318AA` | 委托构造函数的参数无法识别。 |
| `0x801318AB` | 当函数指针参数为虚方法时，不允许在基本块开头使用委托构造函数。 |
| `0x801318AC` | 预期为 Dup、ldvirtftn、newobj delegate::.ctor() 模式（在同一基本块内）。 |
| `0x801318AD` | 调用委托构造函数前需要 Ldftn/ldvirtftn 指令。 |
| `0x801318AE` | 试图加载抽象方法的地址。 |
| `0x801318AF` | 签名中的 ELEMENT_TYPE_CLASS 值类型。 |
| `0x801318B0` | 签名中的 ELEMENT_TYPE_VALUETYPE 非值类型。 |
| `0x801318B1` | 对 TypedReference、ArgHandle 或 ArgIterator 进行装箱操作。 |
| `0x801318B2` | TypedReference、ArgHandle 或 ArgIterator 的 Byref。 |
| `0x801318B3` | TypedReference、ArgHandle 或 ArgIterator 的数组。 |
| `0x801318B4` | 退出异常筛选器时堆栈未清空。 |
| `0x801318B5` | 无法识别的委托构造函数签名；预期为 I。 |
| `0x801318B6` | 无法识别的委托构造函数签名；预期为 Object。 |
| `0x801318B7` | 对 TypedReference、ArgHandle 或 ArgIterator 使用 Mkrefany。 |
| `0x801318B8` | 不允许将值类型作为 catch 类型。 |
| `0x801318B9` | 不允许将 ByRef 作为 catch 类型。 |
| `0x801318BA` | 筛选器块应紧挨着处理程序块之前。 |
| `0x801318BB` | 对静态方法使用 ldvirtftn。 |
| `0x801318BC` | 对静态方法使用 callvirt。 |
| `0x801318BD` | 对于带有一个或多个局部变量的可验证方法，必须设置 initlocals。 |
| `0x801318BE` | 分支/离开到 catch/filter 处理程序的开头。 |
| `0x801318BF` | 仅允许在 .ctor 内部通过调用 .ctor 来初始化 this 指针。请尝试使用 newobj。 |
| `0x801318C0` | 应为值类型、ObjRef 类型或变量类型。 |
| `0x801318C1` | 堆栈上应为值类型、ObjRef 类型或变量类型的地址。 |
| `0x801318C2` | 无法识别的封闭类的类型参数。 |
| `0x801318C3` | 无法识别的封闭方法的类型参数。 |
| `0x801318C4` | 无法识别的引用类实例化的类型实参。 |
| `0x801318C5` | 无法识别的引用方法实例化的类型实参。 |
| `0x801318C6` | 无法解析泛型类型。 |
| `0x801318C7` | 方法实例化包含不可装箱的类型实参。 |
| `0x801318C8` | 方法父级实例化包含不可装箱的类型实参。 |
| `0x801318C9` | 字段父级实例化包含不可装箱的类型实参。 |
| `0x801318CA` | 无法识别的实例化泛型方法的调用约定。 |
| `0x801318CB` | 方法实例化中的泛型方法无法识别。 |
| `0x801318CC` | readonly 前缀后缺少 ldelema 或 call。 |
| `0x801318CD` | constrained 前缀后缺少 callvirt。 |
| `0x801318CE` | 方法父级存在循环的类类型参数约束。 |
| `0x801318CF` | 方法存在循环的方法类型参数约束。 |
| `0x801318D0` | 方法实例化未满足方法类型参数约束。 |
| `0x801318D1` | 方法父级实例化未满足类类型参数约束。 |
| `0x801318D2` | 字段父级实例化未满足类类型参数约束。 |
| `0x801318D3` | box 指令的类型操作数未满足类类型参数约束。 |
| `0x801318D4` | constrained 调用的 `this` 实参必须具有 ByRef 类型。 |
| `0x801318D5` | constrained 前缀指令的操作数必须是类型参数。 |
| `0x801318D6` | readonly 前缀只能应用于调用返回 ByRef 的数组方法。 |
| `0x801318D7` | 对只读 ByRef 的非法写入。 |
| `0x801318D8` | 只读 ByRef 不能与 mkrefany 一起使用。 |
| `0x801318D9` | “unaligned”前缀指定的对齐方式必须为 1、2 或 4。 |
| `0x801318DA` | 不能使用 tail.call（或 calli 或 callvirt）指令将控制权转移出 try、filter、catch 或 finally 块。 |
| `0x801318DB` | 所有点的堆栈高度必须能在 IL 的单次正向扫描中确定。 |
| `0x801318DC` | 调用值类型的基类型。 |
| `0x801318DD` | 无法构造抽象类的实例。 |
| `0x801318DE` | 非托管指针不是可验证类型。 |
| `0x801318DF` | 不能对非最终虚方法使用 LDFTN。 |
| `0x801318E0` | 访问具有重叠字段的类型。 |
| `0x801318E1` | 调用的 `this` 参数必须是调用方法的 `this` 参数。 |
| `0x801318E2` | 堆栈上应为 I4。 |
| `0x801318F0` | 不可验证的 PE 头/本机存根。 |
| `0x801318F1` | 无法识别的元数据，无法验证 IL。 |
| `0x801318F2` | 无法识别的应用程序域指针。 |
| `0x801318F3` | 类型加载失败。 |
| `0x801318F4` | 模块加载失败。 |

## 索引

![images](img/sq.jpg) A

- `A::Bar 方法`
- `A::Baz 方法`
- abstract 关键字
- abstract 方法，实现标志
- abstract 类型语义标志
- abstract 虚方法
- 可访问性标志
- AddressOfCallBacks 字段
- AddressOfFunctions 字段，IMAGE_EXPORT_DIRECTORY
- AddressOfIndex 字段
- AddressOfNameOrdinals 字段，IMAGE_EXPORT_DIRECTORY


`xhtml#cXXX.362)`    `AddressOfNames` 字段, `IMAGE_EXPORT_DIRECTORY`    `A::Foo` 方法    `_AGGRESIVE_WS_TRIM` 标志    别名    `field` 关键字    `method` 关键字    `.namespace` 指令    `Simple3.il`    `.typedef` 关键字    字母数字字符    `ansi bstr` 本机类型    `ansi` 字符串格式化标志    `AppBase`    绑定到 `AppDomain` 的对象    应用程序基目录（`AppBase`）    应用程序配置文件    应用程序域    体系结构数据地址    `arglist` 指令    `<arg_type>` 值    算术指令    算术运算    按位运算    块操作    常量加载    转换操作    `conv.r.un` 操作    对象引用    间接加载    间接存储    逻辑条件检查指令    溢出算术运算    溢出转换操作    移位操作    堆栈操作    `dup` 指令    `nop` 指令    `pop` 指令    数组    `ASMMETA` 工具    程序集    程序集可访问性标志    程序集声明    `.assembly extern` 指令    `Assembly Linker` 工具    程序集元数据表和声明    程序集方法，可访问性标志    `AssemblyRef` 声明    程序集引用元数据项    `AssemblyRef` 元数据表和声明    `Bar` 方法    `BuildNumber`    `Flags`    `HashValue`    `Locale`    `.locale` 指令    `MajorVersion` 列    `MinorVersion`    `Name`    `PublicKeyOrToken`    `.publickeytoken` 指令    `RevisionNumber`    `AssemblyRef` 令牌    `AsyncCallback` 委托    异步调用    特性，类    类布局信息    类引用    类可见性和友元程序集    标志    接口实现    概述    类型的父级    扩充    类    段    `autochar` 字符串格式化标志    `auto` 关键字    `auto` 布局标志    ![images](img/sq.jpg)  B    基地址冲突    基条目，导出目录表    Base 字段，`IMAGE_EXPORT_DIRECTORY`    基重定位表地址    `B::BarBaz` 方法    `B::Bar` 方法    `B::Baz` 方法    `B::Foo` 方法    `beforefieldinit` 标志    `beforefieldinit` 类型实现标志    `BeginInvoke` 方法    `BeginInvoke` 线程启动器    二进制标志条目    二进制标志    绑定    `binpath`    `_32BIT_MACHINE` 标志    `32BITREQUIRED` 标志    32 位特定程序集    可 blittable 类型    `#Blob` 流    布尔常量    布尔变量    `bool get_IsCompleted()` 方法    `bool` 类型    绑定导入表地址    装箱后的值    装箱    `Break` 指令    `bstr` 本机类型    `BuildNumber` 列    `bytearray`    Unicode 字符    `var` 数据类型    4 字节整数类型    `_BYTES_REVERSED_HI` 标志    `_BYTES_REVERSED_LO` 标志    ![images](img/sq.jpg)  C    `call` 指令    `callmostderived` 标志    `callvirt` 指令    C++ 编译器    `.cctor` 调用时机    `.cctor` 关键字    `.cctor` 方法    证书表地址    Characteristics 字段    `IMAGE_EXPORT_DIRECTORY`    `IMAGE_SECTION_HEADER` 结构    `char` 类型    [`char*` var 数据类型](#9781430267614_Ch09.xhtml#cXXX.



976)    `cil method`, `Code type`  
循环依赖，解决  
类增强  
类构造函数  
类声明  
`Class entry`, `MemberRef metadata table`  
`.class extern` 指令  
类  
类特性  
类布局信息  
类引用  
类可见性和友元程序集  
标志  
接口实现  
概述  
类型的父级  
类增强  
类元数据  
ClassLayout 元数据表  
InterfaceImpl 元数据表  
NestedClass 元数据表  
类型定义（`TypeDef`）  
TypeDef 元数据表  
类型引用（`TypeRef`）  
TypeRef 元数据表  
委托  
枚举  
完整类名  
接口  
嵌套类型  
签名中的表示  
值类型  
装箱和未装箱的值  
值类型的派生  
值类型的实例成员  
概述  
类标志  
类标识符（`CLSID`）  
`Class index`, `TypeDef table`  
类接口  
类布局  
类布局信息  
ClassLayout 元数据表  
类叶节点  
`Class method`, `MethodImpl table`  
类名  
类引用  
ClassSize 条目  
`<class_str>` 参数  
类类型  
`_CNT_CODE` 标志  
`_CNT_INITIALIZED_DATA` 标志  
`_CNT_UNINITIALIZED_DATA` 标志  
组件类  
CodeBase  
代码基址（`CodeBase`）  
代码增强  
压缩  
检查方法  
反汇编器和汇编器  
`Idloc Retval` 指令  
ILAsm 编译器  
`ldc.i4` 指令  
OddOrEven 示例应用程序  
保护  
控制台输出方法  
高级语言编译器  
`leave` 指令  
`pop` 和 `ldnull` 指令  
Simple2.il 修改  
结构化异常处理  
`.try-catch` 保护  
try/受保护块  
代码管理  
代码类型  
COFF 头  
冒号字符（`INSERT-COLON-HERE`）  
`COMIMAGE_FLAGS_32BITREQUIRED` 位标志  
`COMIMAGE_FLAGS_32BITREQUIRED` 标志  
`COMIMAGE_FLAGS_IL_LIBRARY` 位标志  
`COMIMAGE_FLAGS_ILONLY` 位标志  
`COMIMAGE_FLAGS_ILONLY` 公共语言运行时头标志  
`COMIMAGE_FLAGS_NATIVE_ENTRYPOINT` 位标志  
`COMIMAGE_FLAGS_STRONGNAMESIGNED` 位标志  
`COMIMAGE_FLAGS_TRACKDEBUGDATA` 位标志  
命令行选项  
IL 汇编器  
选项键  
源文件扩展名（`.il`）  
IL 反汇编器  
文件/控制台输出选项（仅限 PE 文件）  
文件输出选项（仅限 PE 文件）  
ILAsm 代码格式化选项（仅限 PE 文件）  
元数据选项  
输出重定向选项  
命令行选项，ILAsm 编译器  
公共中间语言（`CIL`）  
公共语言运行时（`CLR`）  
抽象中间表示  
程序集  
垃圾回收  
安装时代码生成  
加载器和 JIT 编译器  
托管代码  
托管可执行文件  
元数据  
模块  
面向 .NET 的编译器  
NGEN 实用工具  
概述  
中的基元类型  
数据指针类型  
函数指针类型  
修饰符  
本机类型  
概述  
基元数据类型  
变体类型  
向量和数组  
结构化异常处理  
类型控制  
公共语言运行时头  
数据常量  
数据节  
EntryPointToken 字段  
Flags 字段  
[头结构](#9781430267614_Ch04.xhtml#cXXX.



276) `managed resources` `overview` `relocation section` `resources` `StrongNameSignature field` `text section` `thread local storage` `unmanaged export table` `unmanaged resources` `v-table` `VTableFixups field` `Common language runtime header address` `Common Language Specification (CLS)` `Compilation control directives` `#define SYM1` `#define SYM2 “SomeText”` `#else` `#endif` `#ifdef SYM` `#ifndef SYM` `#include “MyHeaderFile.il”` `Simple4.il` `#undef SYM1` `compiling in debug mode` `composite (dotted) name` `configuration files` `Constant metadata` `Constant metadata table` `constants` `Constant table` `constrained virtual calls` `managed pointer` `object reference` `constraints` `constructors` `class constructors` `and beforefieldinit flag` `module constructors` `overview` `data constants` `instance constructors` `contents` `Context-bound objects` `Contract flags` `<cookie_str>` parameter `CorCallingConvention` enumeration `CorElementType` enumeration `CorFieldAttr` enumeration `CorHdr.h` header file `CorMethodAttr` enumeration `CorMethodImpl` enumeration `CorNativeType` enumeration `CorParamAttr` enumeration `CorUnmanagedCallingConvention` enumeration `COR_VTABLE_32BIT` flag `COR_VTABLE_64BIT` flag `COR_VTABLE_CALL_MOST_DERIVED` flag `COR_VTABLE_FROM_UNMANAGED` flag `cross-domain communications` `C# support method` `C++ support method` `CSV suboption`, `<met_opt>` `.ctor` keyword `.ctor` method `culture` `Current class` `.base` keyword `DEFLT_CTOR` symbol `keywords` `.nester` keyword `.this` keyword `Custom attributes` `AllowMultiple` Boolean property `assembly linker` `namespace` `System.Reflection` `System.Runtime.CompilerServices.AssemblyAttributesGoHere` class `AttributeUsageAttribute` `common language specification (CLS) compliance` `CLSComplianceAttribute` `ObsoleteAttribute` `CustomAttribute table` `parent entry` `Type entry` `Value entry` `declaration` `attribute declaration` `class reference` `code snippet` `hypothetical custom attribute` `IEnumerable` interface `ILAsm` directives `IL` disassembler `instance constructor` `InterfaceImpls` `item declaration` `StandAloneSigs` `verbal value description` `DeclSecurity metadata records` `definition` `enumeration` `execution engine and JIT compiler` `System.Diagnostics.DebuggableAttribute` `System.Security.UnverifiableCodeAttribute` `System.ThreadStaticAttribute` `globally unique identifier (GUID)` `inherited` Boolean property `interface description language (IDL)` `interoperation subsystem` `ComAliasNameAttribute` `ComConversionLossAttribute` `ComRegisterFunctionAttribute` `ComSourceInterfacesAttribute` `ComUnregisterFunctionAttribute` `ComVisibleAttribute` `DispIdAttribute` `GuidAttribute` `IDispatchImplAttribute` `ImportedFromTypeLibAttribute` `InterfaceTypeAttribute` `ProgIdAttribute` `TypeLibFuncAttribute` `TypeLibTypeAttribute` `TypeLibVarAttribute` `interoperation subsystem` `ClassInterfaceAttribute` `metadata validity rules` `overview`



`1471)` `伪自定义特性` `反射方法` `远程过程调用(RPC)` `远程处理子系统` `实例构造函数` `同步要求标志` `System.Runtime.Remoting.Activation.UrlAttribute`特性，类型定义 `System.Runtime.Remoting.Contexts.ContextAttribute`特性，类型定义 `System.Runtime.Remoting.Contexts.SynchronizationAttribute`特性，类型定义 `安全特性` `SuppressUnmanagedCodeSecurityAttribute` `System.AttributeUsageAttribute` `System.Security.Permissions`命名空间 `类型定义` `值 Blob 编码` `字节序列` `公共语言运行时` `ILAsm 表示法` `序言` `反射约定` `解析范围` `序列化代码` `序列化类型代码` `SERIALIZATION_TYPE_ENUM` `无符号 int16`值 `UTF-8 编码` `文字描述` `field`关键字 `object`关键字 `property`关键字 `序列化基元类型` `序列化类型` `string` `Visual Studio 调试器` ![images](img/sq.jpg)  D 数据常量 *另请参阅* 字段和数据常量，第 167 页 `公共语言运行时标头` `数据目录表` `<data_label>`非终结符 `数据指针类型` `数据节` `&数据类型` `<data_type>`非终结符 `调试数据地址` `DebuggableAttribute`特性 `调试模式，编译中` `_DEBUG_STRIPPED`标志 `声明` `默认标志值` `默认值` `定义类型` `定义整数` `延迟导入描述符地址` `委托` `委托接口` `依赖项` `值类型的派生` `反汇编文本` `_DLL`标志 `DllMain`函数 `点分隔名称` `<dotted_name>`值 `双重指针` `DWORD`条目 `DynamicInvoke`方法 ![images](img/sq.jpg)  E Ecma InternationalINSERT-FORWARDSLASH-HEREISO 标准规范 `EH 子句` `内部表示` `二进制标志` `条目` `胖标头` `leave`指令 `节标头` `小标头` `标签形式声明` `筛选处理程序/捕获处理程序` `finally 处理程序/fault 处理程序` `处理程序<标签>至<标签>代码` `词法顺序` `.try <标签>至<标签>代码` `范围形式声明` `筛选子句` `IL 反汇编器` `嵌套 EH 配置` `结构化规则` `类型` `0x0000`值 `0x0001`值 `0x0002`值 `0x0004`值 `元素地址加载` `受控可变性托管指针` `readonly.`指令 `EncBaseId`列 `EncId`列 `EnclosingClass`索引 `编码类型` `EndAddressOfRawData`字段 `EndInvoke`方法 `EntryPointToken` `EntryPointToken`条目 `EntryPointToken`字段 `枚举` `枚举` `标志` `语义伪标志` `等号(=)` `E_T_FNPTR`类型 `事件` `委托` `CombineImpl`实例方法 `事件侦听器` `事件接收器` `invoke`方法 `RemoveImpl` `源/发布者` `订阅者` `System.Delegate`方法 `System.Threading.WaitHandle`类 `虚方法` `事件声明` `事件元数据` `EventMap`表 `Event`表 `MethodSemantics`表 `异常处理` `EH 子句`（*参见* EH 子句） [`异常类型`](#9781430267614_Ch14.



## F

- `xhtml#cXXX.1425)`
- `execution engine exceptions`
- `interoperability exceptions`
- `JIT compiler exceptions`
- `loader exceptions`
- `subclassing exceptions`
- `unmanaged exception mapping`
- `platform invocation mechanism`
- `processing exceptions`
- `application execution`
- `endfilter instruction`
- `endfinally instruction`
- `execution engine`
- `filter block`
- `rethrow instruction`
- `stack evolutions`
- `TryLength entry, EH Clause`
- `TryOffset entry, EH Clause`
- `structured exception handling (SEH) mechanism`
- `Exception table address`
- `_EXECUTABLE_IMAGE flag`
- `executables (EXE files)`
- `explicit layout`
- `explicit layout flag`
- `explicit method overriding`
- `explicit modifier`
- `explicit type layout`
- `Export Address table (EAT)`
- `Export Directory table`
- `Export Directory table address`
- `ExportedType declarations`
- `ExportedType metadata table and declaration`
- `ExportedType table`
- `Export Name table (ENT)`
- `exposed items`
- `extends clause`
- `extends leaf`
- `Extends token`
- ![images](img/sq.jpg)
- `famandassem accessibility flag`
- `famandassem method, Accessibility flag`
- `family accessibility flag`
- `family method, Accessibility flag`
- `famorassem accessibility flag`
- `famorassem method, Accessibility flag`
- `Fat Header structure`
- `field declaration`
- `Field Definition (FieldDef) metadata item`
- `Field entry`
- `FieldLayout metadata table`
- `FieldRVA table`
- `field initialization`
- `field keyword`
- `FieldLayout metadata table`
- `FieldLayout table`
- `FieldList entry`
- `FieldList index`
- `field mapping`
- `FieldRVA records`
- `FieldRVA table`
- `fields and data constants`
- `constructors *vs*. data constants`
- `data constants declaration`
- `default values`
- `explicit layouts and union declaration`
- `field metadata`
- `defining Field`
- `overview`
- `referencing Field`
- `global fields`
- `instance and static fields`
- `mapped fields`
- `overview`
- `field signatures`
- `Field table`
- `field token`
- `File declarations`
- `file directive`
- `File metadata table and declaration`
- `file reference (File)`
- `Finalize method`
- `final method, Contract flag`
- `Fixup table`
- `flags`
- `method flags`
- `binary flag entry`
- `Flags column`
- `Flags entry`
- `Method parameter`
- `Method table`
- `Flags field`
- `float32 data type`
- `float64 data type`
- `floating-point format`
- `Foo class`
- `forward class declaration`
- `forwarder RVA`
- `forwardref method`
- `friend assemblies`
- `fromunmanaged flag`
- `full class names`
- `function pointer`

![images](img/sq.jpg)  G

- `Garbage collection`
- `garbage collection (GC) subsystem`
- `GC heap`
- `Generation column`
- `Generic methods`
- `calling`
- `function pointer`
- `instantiation`
- `ILAsm notation`
- `class constructors (.cctor)`
- `<flags> clause`
- `“<gen_params> clause”`
- `instance constructors (.ctor)`
- `instance methods`
- `metadata`
- `GenericParamConstraint table`
- `MethodSpec table`
- `overriding methods`
- `abstract virtual method`
- `Gen_virt.il`
- `type parameters`
- `void A<T>() method`
- `void B<U>() method`
- `overview`
- `signatures`
- `ILAsm notation`
- `IMAGE_CEE_CS_CALLCONV_GENERIC`
- [`method calling conventions`](#9781430267614_Ch12.xhtml#cXXX.


可变参数泛型方法    静态方法    泛型类型    类型参数寻址    具体类型    约束    约束标志    C++ 模板    循环依赖    环境    扩展边    extends 子句    `ILAsm`    `GenericParamConstraint` 表    `<gen_params>` 子句    implements 子句    继承    实例化    `class` 关键字    `ILAsm` 语法    类型实参    类型形参    `TypeSpec`    实例化依赖图    接口实现    成员    父类型    可变参数调用约定    虚方法    元数据    泛型元数    `GenericParamConstraint` 表    `GenericParam` 表    泛型签名    `ILAsm` 代码    类型定义 (`TypeDef`)    类型形参    类型引用 (`TypeRef`)    类型规范 (`TypeSpec`)    `TypeSpec` 元数据表    嵌套    C# 编译器    `ILAsm` 代码    `T` 类型形参    非扩展边    参数化类型    参数列表    类型变量    向量    `get_AsyncWaitHandle` 接口    `GetNextArg` 方法    `GetRemainingCount` 方法    `GetRemainingCount` 返回值    全局程序集缓存 (GAC)    全局字段    全局指针    GotDotNet    govern 类扩充    语法参考    类型别名    类声明    类体声明    泛型类型形参    类引用    编译控制指令    常量声明    自定义特性声明    数据声明    事件声明    字段声明    词法标记    清单声明    方法和字段    方法声明    外部源指令    IL 指令    托管异常    方法体    模块级声明    模块参数声明    非终结符    数据类型    标识符    属性声明    安全声明    签名    托管类型    本机类型    ![images](img/sq.jpg)  H    `HashAlgId` 列    哈希 Blob    `HashValue` 列    头结构    `HEA` 子选项, `<met_opt>`    启发式    `HEX` 子选项, `<met_opt>`    hidebysig 方法, Contract 标志    `HRESULT` 返回值    ![images](img/sq.jpg)  I    标识符    标识    `IDispatch` 标志    `ILAsm` 编译器    `ILAsm` 命名约定    `ILAsm` 表示法    `ILAsm` 源代码    `ILAsm` 语法    IL 汇编器    IL 汇编语言 (`ILAsm`)    类声明    公共语言运行时 (`CLR`) (参见 公共语言运行时 (CLR))    OddOrEven 示例应用程序    调用非托管代码    类声明    数据声明    字段声明    全局项    映射字段    方法声明    程序头    作为占位符的值类型    IL 反汇编器 (`ILDASM`)    高级语言中的 IL 内联    IL 指令集    参数和堆栈操作    参数类型    堆栈类型    `ILLINK`    `ILONLY` 标志    `IMAGE_CEE_CS_CALLCONV_DEFAULT` 方法    `IMAGE_CEE_CS_CALLCONV_EXPLICITTHIS` 方法    `IMAGE_CEE_CS_CALLCONV_FIELD` 字段    [`IMAGE_CEE_CS_CALLCONV_HASTHIS` 实例方法](#9781430267614_Ch08.xhtml#cXXX.


862)
`IMAGE_CEE_CS_CALLCONV_LOCAL_SIG local variable`
`IMAGE_CEE_CS_CALLCONV_PROPERTY property`
`IMAGE_CEE_CS_CALLCONV_UNMGD unmanaged calling convention`
`IMAGE_CEE_CS_CALLCONV_VARARG method`
`IMAGE_CEE_UNMANAGED_CALLCONV_C calling convention`
`IMAGE_CEE_UNMANAGED_CALLCONV_FASTCALL calling convention`
`IMAGE_CEE_UNMANAGED_CALLCONV_STDCALL calling convention`
`IMAGE_CEE_UNMANAGED_CALLCONV_THISCALL calling convention`
`IMAGE_REL_BASED_ABSOLUTE relocation type`
`IMAGE_REL_BASED_DIR64 relocation type`
`IMAGE_REL_BASED_HIGH3ADJ relocation type`
`IMAGE_REL_BASED_HIGHADJ relocation type`
`IMAGE_REL_BASED_HIGHLOW relocation type`
`IMAGE_REL_BASED_HIGH relocation type`
`IMAGE_REL_BASED_IA64_IMM64 relocation type`
`IMAGE_REL_BASED_LOW relocation type`
`IMAGE_REL_BASED_MIPS_JMPADDR16 relocation type`
`IMAGE_REL_BASED_MIPS_JMPADDR relocation type`
`IMAGE_REL_BASED_REL32 relocation type`
`IMAGE_REL_BASED_SECTION relocation type`
`IMAGE_SECTION_HEADER structure`
`implementation`
`Implementation column`
`Implementation entry`
`Implementation flags`
`Implementation token`
`implements clause`
`implements leaf`
`ImplFlags binary flag entry`
`ImplFlags entry, Method table`
`<impl> nonterminal symbol`
`Import Address table (IAT)`
`Import Address table address`
`import flag`
`Import table address`
`import type implementation flags`
`IndexOutOfRange exception`
`indirect call signatures`
`indirect loading`
`initialization data`
`init keyword`
`initonly contract flag`
`initonly flag`
`initonly method`
`InlineIL tool`
`input/output flags`
`INSERT-FORWARDSLASH-HEREBYTES option`
`INSERT-FORWARDSLASH-HEREDEBUG option, ILAsm compiler`
`INSERT-FORWARDSLASH-HEREDLL command-line option`
`INSERT-FORWARDSLASH-HEREDLL option, ILAsm compiler`
`INSERT-FORWARDSLASH-HEREITEM=<item_description> option`
`INSERT-FORWARDSLASH-HEREITEM option`
`INSERT-FORWARDSLASH-HEREKEYINSERT-COLON-HERE<private_key_file_name> option, ILAsm compiler`
`INSERT-FORWARDSLASH-HEREKEYINSERT-COLON-HERE@<private_key_source_name> option, ILAsm compiler`
`INSERT-FORWARDSLASH-HERELINENUM option`
[`INSERT-FORWARDSLASH-HEREMETAINFO[=<met_opt>] option`](#9781430267614_Ch19.xhtml#cXXX.19l)
`INSERT-FORWARDSLASH-HEREMETAINFO options`
`INSERT-FORWARDSLASH-HERENOBAR option`
`INSERT-FORWARDSLASH-HERENOIL option`
`INSERT-FORWARDSLASH-HEREOUTINSERT-COLON-HERE<file_name> option, ILAsm compiler`
`INSERT-FORWARDSLASH-HERERAWEH option`
`INSERT-FORWARDSLASH-HERERESINSERT-COLON-HERE<unmanaged_resource_file_name> option, ILAsm compiler`
`INSERT-FORWARDSLASH-HERETEXT option`
`INSERT-FORWARDSLASH-HERETOKENS option`
`INSERT-FORWARDSLASH-HEREUNICODE option`
`INSERT-FORWARDSLASH-HEREUTF8 option`
[`INSERT-FORWARDSLASH-HEREVISIBILITY=<vis>[+<vis>*] option`](#9781430267614_Ch19.xhtml#cXXX.19n)
`INSERT-FORWARDSLASH-HEREVIS option`
`INSERT-QUOTE-HEREsynthesizedINSERT-QUOTE-HERE (implicit) sequence points`
`Install-time code generation`
`instance constructor`
`instance destructors`
`instance fields`
`instance finalizers`
`instance initialization`
`instance keyword`
`instance members of value types`
`instance methods`
`instance modifier`
`instance vararg calling convention`
`instructions, IL`
`addressing fields`
`arithmetical instructions`
`arithmetical operations`
`bitwise operations`
`block operations`
`constant loading`
`conversion operations`
`indirect loading`
`indirect storing`
`logical condition check instructions`
`overflow arithmetical operations`
`overflow conversion operations`
`shift operations`
`stack manipulation`
`calling methods`
`constrained virtual calls`
`direct calls`
`indirect calls`
`tail calls`
`classes and value types`
`box <token> instruction`
`castclass <token> instruction`
`cpobj <token> instruction`
`initobj <token> instruction`
`isinst <token> instruction`
`ldnull instruction`
[`ldstr <token> instruction`](#9781430267614_Ch13.xhtml#cXXX.



`ldtoken` <token> 指令
`mkrefany` <token> 指令
`newobj` <token> 指令
`refanytype` <token> 指令
`refanyval` <token> 指令
`rethrow` 指令
`sizeof` <token> 指令
`stobj` <token> 指令
`throw` 指令
`unbox.any` <token> 指令
`unbox` <token> 指令
`代码可验证性`
`堆栈类型转换`
`验证规则`
`标签和流控制指令`
`break` 指令
`比较分支指令`
`条件分支指令`
`EH 块结束指令`
`整数偏移量`
`托管 EH 块退出指令`
`前缀指令`
`ret` 指令
`switch` 指令
`无条件分支指令`
`局部块分配`
`局部变量加载`
`局部变量引用加载`
`局部变量存储`
`长参数形式`
`方法参数地址加载`
`方法参数列表`
`方法参数加载`
`方法参数存储`
`概述`
`前缀指令`
`短参数形式`
`向量指令`
`元素地址加载`
`元素加载`
`元素存储`
`向量创建`
`int8` 数据类型
`int16` 数据类型
`int16` foo 字段
`int32` 数据类型
`int32` 标志
`int32` foo 字段
`int32` `Foo`(`int32`) 虚方法
[`int32[,]` 规范](#9781430267614_Ch08.xhtml#cXXX.803)
[`int32[ ][ ]` 规范](#9781430267614_Ch08.xhtml#cXXX.804)
`int64` 数据类型
`int64` 标志
`整数引用编号 (ID)`
`interface` 标志
`接口实现`
`InterfaceImpl` 元数据表
`InterfaceImpl` 记录
`接口`
`interface` 关键字
`Interface` 令牌
`接口类型语义` 标志
`中间语言 (IL)`
`internalcall` 方法
`国际标准化组织 (ISO)`
`互联网信息服务 (IIS)`
`互操作程序集`
`互操作性`
`互操作`
`基本步骤`
`分类`
`thunk 和包装器` (*参见* Thunk 和包装器)
`int` 值类型
`InvalidCast` 异常
`IProvideClassInfo`::`GetGUID()` 方法
`IProvideClassInfo`::`GetClassInfo()` 方法
`Itanium 专用程序集`
`IX` 接口
`IY` 接口
![images](img/sq.jpg)  J, K
`即时 (JIT) 编译器`
![images](img/sq.jpg)  L
`标签和流控制指令`
`break` 指令
`命令行选项 /OPT`
`比较分支指令`
`条件分支指令`
`EH 块结束指令`
`ILAsm 表示法`
`整数偏移量`
`托管 EH 块退出指令`
`前缀指令`
`ret` 指令
`switch` 指令
`无条件分支指令`
`Lame 链接器`
`_LARGE_ADDRESS_AWARE` 标志
`ldfld` 指令
`ldtoken` 指令
`_LINE_NUMS_STRIPPED` 标志
`字面量协定` 标志
`_LNK_INFO` 标志
`_LNK_NRELOC_OVFL` 标志
`加载配置表地址`
`加载器，搜索程序集`
`Locale` 列
`区域设置本地化`
`本地化`
`_LOCAL_SYMS_STRIPPED` 标志
`局部变量`
`局部变量签名`
`lpstr` 本机类型
`lptstr` 本机类型
`lpwstr` 本机类型
![images](img/sq.jpg)  M
`计算机类型`
`主程序集`
`MajorVersion` 列
`MajorVersion` 字段, `IMAGE_EXPORT_DIRECTORY`
`托管数组`
`托管代码`
`托管编译器`
`托管异常处理`
[`托管可执行文件的结构`](#9781430267614_Ch04.



xhtml#cXXX.35x)    `COFF header`
`common language runtime header`
`data constants`
`data sections`
`EntryPointToken` 字段
`Flags` 字段
`header structure`
`managed resources`
`overview`
`relocation section`
`resources`
`StrongNameSignature` 字段
`text section`
`thread local storage`
`unmanaged export table`
`unmanaged resources`
`v-table`
`VTableFixups` 字段
`file pointer`
`MS-DOS header`/存根和 PE 签名
`MS-DOS header/stub and PE signature`
`overview`
`PE header`
`data directory table`
`overview`
`relative virtual address (RVA)`
`section`
`section headers`
`virtual address (VA)`
`Managed executables`
`managed method`, `Code management`
`managed module`
`managed PE file`
`managed pointer`
`managed resource(s)`
`managed resource metadata and declaration`
`managed/unmanaged marshaling`
`managed vectors`
`mandatory methods`
`manifest`
`ManifestResource` 声明
`ManifestResource` 元数据表
`mapped fields`
`mapping instance fields`
`mapping static fields`
`marshaling`
`marshal(<native_type>)` 保留标志
`MaxStack` 值
`MDH` 子选项, `<met_opt>`
`mdtFieldDef` 令牌类型
`mdtMethodDef` 类型
`Member Reference` (`MemberRef`) 元数据项
`MemberRef` 元数据表
`MemberRef` 记录
`MemberRef` 签名
`MemberRef` 表
`MemberRef` 令牌
`_MEM_DISCARDABLE` 标志
`_MEM_EXECUTE` 标志
`_MEM_NOT_CACHED` 标志
`_MEM_NOT_PAGED` 标志
`_MEM_READ` 标志
`_MEM_SHARED` 标志
`_MEM_WRITE` 标志
`Metadata`
`class attributes`
`class descriptor`
`class metadata`
`ClassLayout` 元数据表
`InterfaceImpl` 元数据表
`NestedClass` 元数据表
`TypeDef` 元数据表
`TypeRef` 元数据表
`definition`
`field metadata`
`defining Field`
`overview`
`referencing Field`
`heaps`
`Blop`
`GUID`
`length compression formula`
`strings`
`managed module`
`method-related`
`method flags`
`method implementation flags`
`method implementation metadata`
`method name`
`method parameters`
`Method` 表记录条目
`referencing methods`
`optimized/compressed`
`pointer table`
`storage header structure`
`storage signature structure`
`stream header structure`
`stream referencing`
`structure of`
`table column descriptor structure`
`table column type codes`
`table descriptor structure`
`table stream`
`unoptimized/uncompressed`
`validation`
`Metadata tables`
`metadata token`
`method(s)`
`class constructors`
`and beforefieldinit flag`
`module constructors`
`overview`
`explicit method overriding`
`global`
`instance constructors`
`instance finalizers`
`local variables`
`metadata`
`method flags`
`method implementation flags`
`method implementation metadata`
`method name`
`method parameters`
`Method` 表记录条目
`overview`
`referencing methods`
`method header attributes`
`method overloading`
`method overriding and accessibility`
`overloading`
[`overview`](#9781430267614_Ch10.xhtml#cXXX.



`静态、实例、虚方法`](#9781430267614_Ch10.xhtml#cXXX.1092)    `可变参数列表`    `方法体`    `MethodBody` 方法，`MethodImpl` 表    `MethodDecl` 方法，`MethodImpl` 表    `方法定义 (MethodDef)`    `MethodDef` 令牌    `方法头`    `方法实现`    `MethodImpl` 表    `method 关键字`    `MethodList`    `MethodSemantics` 表    `触发方法`    `samemethod`    `语义入口`    `方法签名`    `MethodSpec` 表    `实例化`    `Method`    `Method` 表    `方法令牌`    `<met_opt>` 子选项    `Microsoft 中间语言 (MSIL)`    `Microsoft Windows 可移植可执行文件和通用对象文件格式 (PE/COFF)`    `MinorVersion` 列    `MinorVersion` 字段，`IMAGE_EXPORT_DIRECTORY`    `&` 修饰符    `modopt` 修饰符    [`modopt([mscorlib]System.Runtime.CompilerServices.IsConst)` 修饰符](#9781430267614_Ch08.xhtml#cXXX.815)    [`modopt([mscorlib]System.Runtime.CompilerServices.IsLong)int32` 修饰符](#9781430267614_Ch08.xhtml#cXXX.817)    `modopt` 令牌    `modreq` 修饰符    `modreq` 令牌    `模块构造函数`    `Module` 声明    `模块入口点`    `通过往返链接模块`    `Module` 元数据项    `Module` 元数据表和声明    `ModuleRef` 声明    `ModuleRef` 元数据表和声明    `ModuleRef` 令牌    `模块`    `模块和程序集`    `应用程序域`    `作为逻辑执行单元的应用程序域`    `Assembly` 元数据表和声明    `AssemblyRef` 元数据表和声明    `定义`    `ExportedType` 元数据表和声明    `File` 元数据表和声明    `用于查找程序集的加载器`    `托管资源` 元数据和声明    `清单`    `Module` 元数据表和声明    `ModuleRef` 元数据表和声明    `ILAsm 中清单声明的顺序`    `概述`    `私有和共享程序集`    `单模块和多模块程序集`    [`[mscorlib]System.Activator::CreateInstance` 方法](#9781430267614_Ch18.xhtml#cXXX.1646)    [`[mscorlib]System.ArgIterator` 类库值类型，.NET Framework](#9781430267614_Ch10.xhtml#cXXX.1166)    [`[mscorlib]System.Array` 抽象类](#9781430267614_Ch08.xhtml#cXXX.799)    [`[mscorlib]System.AsyncCallback` 类型](#9781430267614_Ch07.xhtml#cXXX.739)    [`[mscorlib]System.Delegate` 类型](#9781430267614_Ch07.xhtml#cXXX.733)    [`[mscorlib]System.Diagnostics.DebuggableAttribute` 特性](#9781430267614_Ch19.xhtml#cXXX.1780)    [`[mscorlib]System.Enum` 类](#9781430267614_Ch07.xhtml#cXXX.718)    [`[mscorlib]System.GC::SuppressFinalize` 类库方法，.NET Framework](#9781430267614_Ch10.xhtml#cXXX.1162)    [`[mscorlib]System.IAsyncResult` 接口](#9781430267614_Ch07.xhtml#cXXX.740)    [`[mscorlib]System.IConvertible` 接口](#9781430267614_Ch18.xhtml#cXXX.1669)    [`[mscorlib]System.Int32` 值类型](#9781430267614_Ch08.xhtml#cXXX.841)    [`[mscorlib]System.MulticastDelegate` 类型](#9781430267614_Ch07.xhtml#cXXX.732)    [`[mscorlib]System.Object` 类](#9781430267614_Ch08.xhtml#cXXX.840)    [`[mscorlib]System.Object` 父类](#9781430267614_Ch07.xhtml#cXXX.674)    [`[mscorlib]System` 前缀](#9781430267614_Ch08.xhtml#cXXX.774)    [`[mscorlib]System.Text.StringBuilder` 类](#9781430267614_Ch18.xhtml#cXXX.1660)    [`[mscorlib]System.Threading.WaitHandle` 类](#9781430267614_Ch07.xhtml#cXXX.744)    [`[mscorlib]System.Type::GetTypeFromProgID` 方法](#9781430267614_Ch18.xhtml#cXXX.1645)    [`[mscorlib]System.Type::InvokeMember` 方法](#9781430267614_Ch18.xhtml#cXXX.1647)    [`[mscorlib]System.ValueType` 类](#9781430267614_Ch07.xhtml#cXXX.717)    `MS-DOS 头`/存根    `多维数组`    `MultiDword` 值类型    `多语言项目`    `ASMMETA`    `在调试模式下编译`    `创造性往返`    `IL 反汇编器`    `高级语言中的 IL 内联`    `通过往返链接模块`    `概述`    `往返原理`    `解决循环依赖`    `使用类增强`    `多模块程序集`    `Mvid` 列    `MyNameSpace.Encl/Nestd1` 定义    `MyNameSpace.Encl/Nestd1/Nestd2` 定义    ![images](img/sq.jpg)  N    `Name` 列    `Name` 条目    `MemberRef` 元数据表    `Method` 参数    `Method` 表    `Name` 字段    `IMAGE_EXPORT_DIRECTORY`    `IMAGE_SECTION_HEADER` 结构    `名称指针表 (NPT)`    `Namespace`    `Namespace` 条目    [`Name` 类型](#9781430267614_Ch07.xhtml#cXXX.


`576)    `本地方法，代码类型`  
`Nestd1 类`  
`Nestd2 类`  
`嵌套程序集可见性标志`  
`NestedClass 元数据表`  
`NestedClass 类型`  
`嵌套 famandassem 可见性标志`  
`嵌套 family 可见性标志`  
`嵌套 famorassem 可见性标志`  
`嵌套 private 可见性标志`  
`嵌套 public 可见性标志`  
`嵌套类型`  
`.NET 导向编译器`  
`_NET_RUN_FROM_SWAP 标志`  
`newobj 指令`  
`newslot 标志`  
`newslot 方法控制标志`  
`NGEN 实用工具`  
`_NO_DEFER_SPEC_EXC 标志`  
[`[no ILAsm keyword] 保留标志`](#9781430267614_Ch09.xhtml#cXXX.920)  
`noinlining 方法`  
`非可布设类型`  
`非公共成员字段`  
`不可运行的可执行文件（DLL 文件）`  
`非虚方法`  
`nop 指令`  
`“普通”数据节`  
`非数值（NAN）`  
`notserialized 协定标志`  
`nullref 常量类型`  
`NumberOfFunctions 字段，IMAGE_EXPORT_DIRECTORY`  
`NumberOfLinenumbers 字段，IMAGE_SECTION_HEADER 结构`  
`NumberOfNames 字段，IMAGE_EXPORT_DIRECTORY`  
`NumberOfRelocations 字段，IMAGE_SECTION_HEADER 结构`  
`NumberOfSections 字段`  
`<num_of_args> 值`  
![images](img/sq.jpg)  O  
`对象`  
`对象引用`  
`对象类型`  
`Odd.or.Even 类`  
`OddOrEven 示例应用程序`  
`.assembly OddOrEven { }`  
`AssemblyRef 声明`  
`调用非托管代码`  
`类声明`  
`ansi 关键字`  
`auto 关键字`  
`类修订`  
`explicit 关键字`  
`.namespace Odd.or { … }`  
`伪标志`  
`sequential 关键字`  
`System.Object`  
`类型定义`  
`值类型`  
`数据声明`  
`字段声明`  
`可访问性标志`  
`字段定义`  
`int32 关键字`  
`public 和 static 关键字`  
`全局项`  
`映射字段`  
`方法声明`  
`AskForNumber 标签`  
`cil 和 managed 关键字`  
`.locals init (int32 Retval)`  
`成员引用`  
`元数据字符串常量`  
`MethodDef`  
`sentinel`  
`sscanf 方法`  
`stloc Retval`  
`vararg 方法`  
`void 关键字`  
`.module OddOrEven.exe`  
`Mscorlib.dll`  
`作为占位符的值类型`  
`脱机验证工具`  
`命令行选项`  
`错误代码和消息`  
`/ERROR 选项，IL 汇编器`  
`IL 验证器（ILVerifier）`  
`元数据验证器（MDValidator）`  
`PEVerify 工具`  
`偏移列`  
`OffSet 条目，FieldLayout 元数据表`  
`OffsetToData 特性`  
`操作码（opcode）`  
`optil 方法，代码类型`  
`优化`  
`可选头`  
`序号表（OT）`  
`OtherAssembly 程序集`  
`溢出异常`  
`重写方法`  
`显式方法重写`  
`方法重写与可访问性`  
![images](img/sq.jpg)  P  
`PackingSize 条目`  
`参数`  
`封送处理`  
`方法参数`  
`ParamList 条目，Method 表`  
`Param 元数据表`  
`Param 记录`  
`Parent 条目`  
`Parent 条目，Constant 元数据表`  
`类型的父级`  
`PE 头`  
`数据目录表`  
`概述`  
`PE 签名`  
`PEVerify 实用工具`  
`PhysicalAddress/VirtualSize 字段，IMAGE_SECTION_HEADER 结构`  
`pinned 修饰符`  
`PINSERT-FORWARDSLASH-HEREInvoke 实现映射`  
`PINSERT-FORWARDSLASH-HEREInvoke 交互`  
`PINSERT-FORWARDSLASH-HEREInvoke 转换代码`  
`pinvokeimpl 方法，实现标志`  
`平台无关程序集`  
`平台无关部门`  
`平台调用`  
`平台特定程序集`  
[`指针算术`](#9781430267614_Ch08.xhtml#cXXX.

`PointerToLinenumbers` 字段，`IMAGE_SECTION_HEADER` 结构  
`PointerToRawData` 字段，`IMAGE_SECTION_HEADER` 结构  
`PointerToRelocations` 字段，`IMAGE_SECTION_HEADER` 结构  
`preservesig` 方法  
`prime` 模块  
原始数据类型  
公共语言运行时中的原始类型  
数据指针类型  
函数指针类型  
修饰符  
本机类型  
概述  
原始数据类型  
变体类型  
向量和数组  
`private` 可访问性标志  
私有程序集  
`private` 标志  
私有实例构造函数  
私有方法，可访问性标志  
`privatescope` 可访问性标志  
`privatescope` 方法  
`privatescope` 方法，可访问性标志  
私有严格虚拟方法  
`private` 可见性标志  
处理器体系结构  
属性  
属性声明  
`<const_decl>` 方法  
`<param_type>` 方法  
`<semantics>` 方法  
属性元数据  
`get_<property_name>` 方法  
私有字段  
`PropertyMap` 表  
属性表  
`set_<property_name>` 方法  
属性签名  
`Property` 表  
访问器方法  
标志值  
`Name` 条目  
`PropFlags`  
`Type` 条目  
伪自定义属性  
`public` 可访问性标志  
`public` 标志  
`PublicKey` 列  
公共方法，可访问性标志  
`public` 可见性标志  
![images](img/sq.jpg)  Q  
`qsort` 函数  
![images](img/sq.jpg)  R  
`RAW` 子选项，`<met_opt>`  
实际类声明  
记录索引 (RID)  
冗余局部变量槽位  
引用，类  
引用类型  
引用变体  
反射方法  
区域  
重定位节  
`.reloc`，PE 文件  
`.reloc` 节  
`_RELOCS_STRIPPED` 标志  
`_REMOVABLE_RUN_FROM_SWAP` 标志  
签名中表示类  
`reqsecobj` 方法，保留标志  
请求的权限  
保留  
`Reserved` 字段  
保留标志  
`ResolutionScope` 条目  
`ResolutionScope` 指示符  
资源  
资源数据  
资源数据描述  
资源目录字符串  
资源目录表  
`Resource` 表地址  
`ret` 指令  
`<return_type>` 值  
`RevisionNumber` 列  
往返行程  
创意  
通过模块链接  
原则  
`.rsrc`，PE 文件  
`.rsrc` 节  
`rtspecialname` 标志  
`rtspecialname` 方法，保留标志  
`rtspecialname` 保留标志  
运行时  
运行时方法，代码类型  
`RVA` 条目  
`FieldRVA` 表  
`Method` 表  
`RVA` 值  
![images](img/sq.jpg)  S  
附属程序集  
`_SCALE_INDEX` 标志  
`SCH` 子选项，`<met_opt>`  
`.sdata`，PE 文件  
`.sdata` 节  
密封定义  
`sealed` 类型语义标志  
`SectionAlignment` 字段  
节头  
安全属性  
声明  
声明性操作  
`Assert` 操作  
`Demand` 操作  
`Deny` 操作  
`Inheritance Demand` 操作  
`Link Demand` 操作  
`Permit Only` 操作  
`Request Minimum` 操作  
`Request Optional` 操作  
`Request Refuse` 操作  
声明性安全  
操作代码  
元数据表  
在 .NET v4.0 中  
嵌入的安全要求  
声明性安全  
强制性安全  
[权限（*参见* 安全权限）](#9781430267614_Ch17.xhtml#cXXX.


1575)

`permission set blob encoding`

`security policies`

`Security permissions`

`access permissions`

`active directory`

`assertion`

`ControlAppDomain`

`ControlDomainPolicy`

`ControlEvidence`

`ControlPolicy`

`ControlPrincipal`

`ControlThread`

`Domain Name System (DNS)`

`EnvironmentPermission`

`execution`

`FileDialogPermission`

`FileIOPermission`

`Flags`

`Infrastructure property`

`IsolatedStorageFilePermission`

`ReflectionPermission`

`RegistryPermission`

`RemotingConfiguration`

`SerializationFormatter`

`Skipverification`

`UnmanagedCode`

`custom permissions`

`Caspol.exe utility`

`declarative security mechanism`

`egistryPermission`

`ISecurityEncodable interface`

`principles`

`identity permissions`

`assembly version`

`PublisherIdentityPermission`

`SiteIdentityPermission`

`StrongNameIdentityPermission`

`UrlIdentityPermission`

`ZoneIdentityPermission`

`instance constructors`

`.NET Framework class`

`permission sets`

`sentinel modifier (…)`

`separate resource file(s)`

`Sequence entry, Method parameter`

`sequence points, tracking`

`<sequence> sequence number`

`sequential layout flag`

`sequential type layout`

`serializable type implementation flags`

`shared assembly(ies)`

`signature(s)`

`calling conventions`

`field signatures`

`indirect call signatures`

`local variables signatures`

`MemberRef signatures`

`method and property signatures`

`overview`

`representing classes in`

`type specifications`

`Signature entry`

`MemberRef metadata table`

`Method table`

`signed integer values`

`single-dimensional arrays`

`single encoded type (SET)`

`single-module assemblies`

`single-quoted literal`

`Size characterize`

`.size directive`

`SizeOfRawData field, IMAGE_SECTION_HEADER structure`

`SizeOfZeroFill field`

`.size parameter`

`<sizes> parameter`

`<size_param_number> parameter`

`slash character (INSERT-FORWARDSLASH-HERE)`

[`Software development kit [SDK]`](#9781430267614_Ch01.xhtml#cXXX.141)

`SomeOtherAssembly assembly`

`specialname contract flag`

`specialname flag`

`specialname method, Implementation flags`

`specialname type semantics flag`

`StandAloneSig metadata table`

`StandAloneSig table`

`StandAloneSig token`

`StartAddressOfRawData field`

`startINSERT-FORWARDSLASH-HEREend parameters`

`static contract flag`

`static fields`

`static flag`

`static members`

`static method(s)`

`static method, Contract flag`

`strict flag`

`strict method, control flag`

`strict virtual method`

`StringBuilder class`

`string constant`

`string heap`

`string type`

`strong names`

`strong name signature`

`StrongNameSignature field`

`structured exception handling (SEH) mechanism`

`summary local variables signature`

`Switch instruction`

`synchronized method`

`System.AsyncCallback delegate instance`

`_SYSTEM flag`

`System.Int32 instance`

`System namespace`

`System.Object class`

`declarations`

`System.Resources.ResourceManager class`

`System.Runtime.CompilerServices.InternalsVisibleToAttribute attribute`

`System.Runtime.InteropServices.UnmanagedType enumerator`

![images](img/sq.jpg)  T

`tbstr native type`

`text section`

`.text, PE file`

`.text section`

`this pointer`

`thread local storage (TLS)`

[`Thunks and wrappers`](#9781430267614_Ch18.xhtml#cXXX.


`336a)    字符    ILAsm 关键字    实现映射    映射元数据    二进制标志    COM 可调用包装器    IJW 转换存根    实现映射    `ImportName` 条目    `ImportScop` 条目    `MappingFlag`    `MemberForward` 条目    VC++ 生成的混合代码    名称挖掘    `pinvokeimpl` 标志    P/Invoke 转换存根    `TimeDateStamp` 字段，`IMAGE_EXPORT_DIRECTORY`    TLS 目录结构    `tls` 关键字    `.tls`，PE 文件    TLS 表地址    令牌    编码令牌    编译器    内部编码    大小    标签    类型    类型和引用的表    用户定义的字符串    有效性    令牌压缩过程    最高位    `ToString()` 方法    跟踪，序列点    传统非托管客户端    二维数组    类型，父级    类型控制    `TypeDef` 标志    `TypeDefId` 令牌    `TypeDef` 元数据表    `TypeDef` 记录    `TypeDef` 表    `TypeDef` 令牌    `typedref` 类型化引用    类型条目，常量元数据表    类型初始化器    类型库    `.typelist` 指令    `TypeLoad` 异常    `TypeNamespace` 令牌    `TypeName` 令牌    `TypeRef` 元数据表    `TypeRef` 元数据令牌    `TypeRef` 令牌    类型，嵌套    类型规范    `TypeSpec` 记录    `TypeSpec` 表    ![images](img/sq.jpg)  U    未绑定对象    非装箱值    拆箱    Unicode 字符串格式化标志    Unicode (UTF-16) 格式    联合声明    `unmanagedexp` 方法，实现标志    非托管导出表    非托管方法，代码管理    非托管模块    非托管 PE 文件    非托管指针    非托管资源    未解析的 `MemberRef` “Format” 错误消息    `UNR` 子选项，`<met_opt>`    无符号整数    `_UP_SYSTEM_ONLY` 标志    `#US` 流    ![images](img/sq.jpg)  V    `VAL` 子选项，`<met_opt>`    值条目，常量元数据表    `_value_` 私有字段    值标志    值语义伪标志    值类型    装箱和非装箱值    派生    实例成员    概述    `valuetype` 类型    值类型变量    vararg 调用约定    vararg 方法    `VARENUM` 枚举    可变参数列表    变量声明    可变长度参数列表    局部变量    VC++ 编译器    向量    向量数组    向量指令    `Address` 方法    元素地址加载    元素加载    元素存储    `ldelem.*` 指令    `stelem.*` 指令    `ELEMENT_TYPE_ARRAY` 类型    `ELEMENT_TYPE_SZARRAY` 类型    `Get` 方法    `Set` 方法    向量创建    `.ver` 指令    版本策略    `VirtualAddress` 字段    `VirtualAddress` 字段，`IMAGE_SECTION_HEADER` 结构    虚调用指令    虚标志    虚方法    `Contract` 标志    重写    表控制标志    可见性，类    可见性过滤    Visual Basic for Applications (VBA)    `volatile.` 指令    虚表    虚表修正    `VTableFixup` 描述符    `VTableFixups` 字段    `VTableFixup` 表    [.`


`vtentry directive`    `.vtfixup declarations`    `.vtfixup directive`    ![图片](img/sq.jpg)  W    Windows 基础类 (WFC)    `WORD` 条目    `Wtypes.h` 文件    ![图片](img/sq.jpg)  X, Y, Z    X64 专用程序集
