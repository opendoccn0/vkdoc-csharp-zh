# .NET IL 汇编器

## 目录

- [.NET IL 汇编器](README.md)
- [.NET IL 汇编程序](net-il-assembler_01.md)
- [目录](net-il-assembler_02.md)
- [![image](img/sq1.jpg) 第 10 章：方法](net-il-assembler_03.md)
- [![image](img/sq1.jpg) 第 11 章：泛型类型](net-il-assembler_04.md)
- [![image](img/sq1.jpg) 第 12 章：泛型方法](net-il-assembler_05.md)
- [![image](img/sq1.jpg) 第 13 章：IL 指令](net-il-assembler_06.md)
- [![image](img/sq1.jpg) 第 17 章：安全性特性](net-il-assembler_07.md)
- [![image](img/sq1.jpg) 第 18 章：托管与非托管代码互操作](net-il-assembler_08.md)
- [![image](img/sq1.jpg) 第 19 章：多语言项目](net-il-assembler_09.md)
- [![image](img/sq1.jpg) 附录 A：ILAsm 语法参考](net-il-assembler_10.md)
- [![image](img/sq1.jpg) 附录 B：元数据表参考](net-il-assembler_11.md)
- [![image](img/sq1.jpg) 附录 C：IL 指令集参考](net-il-assembler_12.md)
- [![image](img/sq1.jpg) 附录 D：IL 汇编器与反汇编器命令行选项](net-il-assembler_13.md)
- [![image](img/sq1.jpg) 附录 E：离线验证工具参考](net-il-assembler_14.md)

## 技术说明

- [关键字 `int32` 定义了字段的类型，即 32 位有符号整数。（第 8 章介绍了类型和签名。）当然，`val` 是字段的名称。](net-il-assembler_15.md)
- [原始（非托管）`sscanf` 的可选参数应指向你希望在解析缓冲区字符串时填充的项（变量）的指针。这些指针的数量和基本类型根据格式规范字符串（`sscanf` 的第二个参数）定义。在此例中，给定格式规范字符串 `"%d"`，`sscanf` 将期望一个类型为 `int*` 的可选参数。当你调用 `sscanf` 的托管 thunk 时，你提供类型为 `int32*` 的可选参数，仅当你处理的是非 32 位 Intel 平台（例如 AMD 或 Intel 64 位平台）时，才可能需要封送到本机整数指针。](net-il-assembler_16.md)
- [第 2 章](net-il-assembler_17.md)
- [第 4 章](net-il-assembler_18.md)
- [第 4 阶段：完成](net-il-assembler_19.md)
- [第 5 章](net-il-assembler_20.md)
- [第 6 章](net-il-assembler_21.md)
- [一种构建多模块程序集的技术基于“发言人”方法：分析各个模块，并创建一个额外的首要模块，该模块仅包含清单和（可能）强名称签名。这样的首要模块自身不携带任何功能或正规定义；它只是功能模块的前端，一个代表功能模块与加载器打交道的“发言人”。.NET Framework 分发的 `程序集链接器` 工具就使用此技术从非首要模块集合构建多模块程序集。](net-il-assembler_22.md)
- [第 7 章](net-il-assembler_23.md)
- [值类型与装箱](net-il-assembler_24.md)
- [第 8 章](net-il-assembler_25.md)
- [IL 有两组用于字段加载和存储的指令。实例字段的指令是 `ldfld`、`ldflda` 和 `stfld`；静态字段的指令是 `ldsfld`、`ldsflda` 和 `stsfld`。尝试对实例字段使用静态字段指令会导致 JIT 编译失败。相反的组合可以工作，但需要在栈上加载实例指针，这对于静态字段而言完全是多余的。允许对静态字段使用实例字段指令的好处是，它允许以相同的方式访问静态字段和实例字段。](net-il-assembler_26.md)
- [编译器如何处理字面量字段](net-il-assembler_27.md)
- [第 10 章](net-il-assembler_28.md)
- [以下算法用于识别泛型类型声明的继承和实现中的循环依赖。首先，列出所有相互依赖的泛型类型（在此示例中为 ``A`1``、``B`1`` 和 ``C`1``）及其类型参数。然后，列出这些类型的 `extends` 和 `implements` 子句中使用的所有泛型实例化，包括用作其他实例化类型参数的那些实例化（如 ``C`1<B`1<!T>>`` 中所示）。接着，构建一个图，该图的边从实例化中提到的每个类型参数指向被实例化的泛型类型对应的类型参数。使用两种边：*非扩展边*（nonexpanding edge）表示类型参数被替换为另一个类型的“裸”参数；*扩展边*（expanding edge）表示类型参数被替换为涉及另一个类型参数的实例化。例如，类 `C`1<V>` 的实例化 `class C`1<!U>` 创建了一条从 `U` 到 `V` 的非扩展边，因为“裸”的 `!U` 替代了 `V`；同时，同一个类 `C`1<V>` 的实例化 `class C`1<class B`1<!T>>` 创建了一条从 `T` 到 `V` 的扩展边，因为涉及 `!T` 的实例化（`class B`1<!T>`）替代了 `V`。](net-il-assembler_29.md)
- [第 16 章](net-il-assembler_30.md)
- [第 17 章](net-il-assembler_31.md)