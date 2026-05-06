# 创建测试控制台 C# 应用程序

现在您需要一个简单的控制台应用程序，它将向 WCF Net TCP 通道发送一条消息，该通道将使用基于内容的路由筛选器将消息路由到您的 WCF 服务的发送/接收端口。WCF Net TCP 绑定将等待，直到超时，以便将响应路由回它。控制台应用程序将

第 8 章  在 BIZTALK 中使用 ADO.NET 数据服务

**281**

创建 WCF Net TCP 通道，该通道将使用一个通用的非类型化服务协定`E>POCajane_`，该协定允许发送或接收任何响应。当您希望向客户端公开一个非类型化接口，而客户端不会察觉到该接口实际上正在将请求转发到另一个终结点时，通用协定非常有用。

1. 在 Visual Studio 2008 中，通过选择**文件** > **新建** > **项目**来创建一个新的 C# ASP.NET 类项目。选择**类库** Visual Studio 项目模板，并输入`Apress.Data.Services.BizTalk.BizTalkToDSClient`作为项目名称。

2. 右键单击项目并选择**添加引用**。添加以下程序集引用：
   - `System.ServiceModel`
   - `System.Runtime.Serialization`

3. 用清单 8-6 中的代码覆盖`Class1.cs`中的代码。

**清单 8-6.** *测试 BizTalk 数据服务终结点控制台应用程序*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.ServiceModel;
using System.ServiceModel.Channels;
using System.Xml;

namespace BizTalkClient
{
    class BizTalkClient
    {
        static void Main(string[] args)
        {
            NetTcpBinding binding = new NetTcpBinding();
            EndpointAddress address = new
```

（注意：原始代码片段似乎已损坏或编码。以上是基于典型模式的重建示例。请用清单 8-6 中的实际代码替换。）



