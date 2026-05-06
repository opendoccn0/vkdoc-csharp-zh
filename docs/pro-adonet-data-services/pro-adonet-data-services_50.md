# System.ServiceModel

## System.ServiceModel.dll

### 3.

删除 `Http-*.*`。

### 实现行为扩展元素

我们行为的关键特性在于能够指定消息所需的 HTTP 谓词和内容类型；这些属性在 `BehaviorExtensionElement` 中指定，并使用 `WConfigurationPropertyY` 属性进行修饰，稍后的清单 8-2 将展示这一点。当 WCF 首次执行该行为时，它会调用 `CreateBehavior()` 方法，该方法会将这些配置属性发送给 `IEndPointBehavior` 的实现。WCF 通道使用 `BehaviorType` 属性来初始化我们的 `IEndPointBehavior` 实现。

第 8 章 在 BIZTALK 中使用 ADO.NET 数据服务

**273**

**1.**

通过右键单击项目并选择“添加”>“新建项”，为 `HttpVerbBehavior` 项目创建一个新类。在“添加新项”对话框中，选择类项目模板，并输入名称 `Code.cs`。

**2.**

要实现所需的功能，你需要引用六个 `System.ServiceModel.*` 程序集。复制清单 8-1 中所示的结构。

**清单 8-1.** *类结构*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.ServiceModel.Description;
using System.ServiceModel.Channels;
using System.ServiceModel.Dispatcher;
using System.ServiceModel;
using System.Configuration;
using System.Net;
namespace Press.Data.Services.BizTalk.HttpVerbBehavior
{
}
```

**3.**

通过在命名空间 `Press.Data.Services.BizTalk.HttpVerbBehavior` 的花括号之间输入清单 8-2 中的代码，添加行为扩展元素的实现。

**清单 8-2.** *行为扩展元素*

```
public class HttpVerbElement : BehaviorExtensionElement
{
    public override Type BehaviorType
    {
        get { return typeof(HttpVerbBehavior); }
    }
    protected override object CreateBehavior()
    {
        return new HttpVerbBehavior(this.Verb, this.ContentType);
    }
    ConfigurationPropertyCollection properties;
    [ConfigurationProperty("verb")]
    public string Verb
    {
        get { return (string)base["verb"]; }
        set { base["verb"] = value; }
    }
    [ConfigurationProperty("contentType")]
    public string ContentType
    {
        get { return (string)base["contentType"]; }
        set { base["contentType"] = value; }
    }
    protected override ConfigurationPropertyCollection Properties
    {
        get
        {
            if (this.properties == null)
            {
                ConfigurationPropertyCollection configProperties = new ConfigurationPropertyCollection();
                configProperties.Add(new ConfigurationProperty("verb",
                    typeof(string), null, null, null,
                    ConfigurationPropertyOptions.None));
                configProperties.Add(new ConfigurationProperty
                    ("contentType", typeof(string), null, null,
                    null, ConfigurationPropertyOptions.None));
                this.properties = configProperties;
            }
            return this.properties;
        }
    }
}
```

**274**

第 8 章 在 BIZTALK 中使用 ADO.NET 数据服务

### 实现 IEndPointBehavior 接口

`IEndPointBehavior` 接口包含四个标准方法：`AddBindingParameters()`、`ApplyClientBehavior()`、`ApplyDispatchBehavior()` 和 `Validate()`。你只需关注 `ApplyClientBehavior()` 方法的实现，因为其他三个方法对于 WCF 终结点行为无需实现。`ApplyClientBehavior()` 方法会将 `IClientMessageInspector`（`VerbMessageInspector`）的实现添加到将由 WCF 通道执行的行为集合中。

**1.**

通过在命名空间 `Press.Data.Services.BizTalk.HttpVerbBehavior` 的花括号之间输入清单 8-3 中的代码，添加 `IEndPointBehavior` 接口的实现。

**清单 8-3.** *在 IEndpointBehavior 接口中应用客户端行为*

```
public class HttpVerbBehavior : IEndPointBehavior
{
    public HttpVerbBehavior(string verb, string contentType)
    {
        this.verb = verb;
        this.contentType = contentType;
    }
    string verb;
    string contentType;
    region IEndPointBehavior Members
    public void AddBindingParameters(ServiceEndpoint endpoint(
```

**275**



