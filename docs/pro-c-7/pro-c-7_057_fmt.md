# 理解 WCF 协定

理解`协定`的概念是构建 WCF 服务的关键。虽然不是强制要求，但绝大多数 WCF 应用程序都会从定义一组 .NET 接口类型开始，这些接口用于表示给定 WCF 服务将支持的成员集。具体来说，表示 WCF 协定的接口被称为`服务协定`。实现它们的类（或结构）被称为`服务类型`。

WCF 服务协定带有各种属性，其中最常见的定义在`System.ServiceModel`命名空间中。当服务协定（接口中的方法）的成员仅包含简单数据类型（例如数值数据、布尔值和字符串数据）时，你只需使用`[ServiceContract]`和`[OperationContract]`属性即可构建一个完整的 WCF 服务。

但是，如果你的成员公开了自定义类型，你可能会使用`System.Runtime.Serialization.dll`程序集的`System.Runtime.Serialization`命名空间中的各种类型（见图 23-4）。在这里，你将找到其他属性（例如`[DataMember]`和`[DataContract]`），用于微调定义复合类型在传入和传出服务操作时如何序列化为 XML 以及从 XML 反序列化的过程。

严格来说，你不需要使用 CLR 接口来定义 WCF 协定。许多相同的属性可以应用于公共类（或结构）的公共成员上。然而，考虑到基于接口编程的诸多好处（例如多态性和优雅的版本控制），可以认为使用 CLR 接口来描述 WCF 协定是一种最佳实践。

![A340876_8_En_23_Fig4_HTML.jpg](img/A340876_8_En_23_Fig4_HTML.jpg)

**图 23-4.** `System.Runtime.Serialization`定义了构建 WCF 数据协定时使用的许多属性