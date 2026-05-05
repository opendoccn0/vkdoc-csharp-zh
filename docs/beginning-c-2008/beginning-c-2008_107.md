# .NET 应用程序配置与动态加载

让我们先定义构成 .NET 应用程序配置文件的 XML。所有 .NET 应用程序配置文件都可以使用 Visual C# Express 按照以下步骤创建：

1. 右键单击 `CallRuntimeImplementation` 项目，然后选择“添加”➤“新建项”。
2. 选择“应用程序配置文件”。
3. 保留默认名称并单击“添加”。此时将创建 `App.config` 文件。

保留文件名不变是可以的，因为在编译 .NET 应用程序时，.NET 应用程序配置文件会被重命名并放置在 .NET 应用程序旁边。

> **注意** .NET 应用程序配置文件适用于可执行的 .NET 应用程序。因此，如果某个程序集使用了配置 API，那么应用的配置文件将是与调用应用程序关联的那个。默认情况下，类库程序集不与配置文件关联。有一些方法可以读取与类库程序集关联的配置信息。有关将配置文件与类库关联的更多信息，请参阅 Suzanne Cook 关于 `App.config` 文件的博客文章：http://blogs.msdn.com/suzcook/archive/2003/06/02/57160.aspx。

打开新的 `App.config` 文件，您将看到以下 XML：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
</configuration>
```

第一行是 XML 文件及其将使用的编码的声明。第二行和第三行定义了一个根 XML 节点（也称为 XML 元素）。可以将根 XML 节点类比为根文件夹，所有其他文件夹都将存储在其中。

根节点以 `configuration` 标识符开头，并用尖括号括起来。该节点以相同的标识符和尖括号结束，并在标识符前添加一个斜杠（`/`）前缀。唯一可以放置其他 XML 节点的位置是在开始和结束 XML 节点之间。例如，以下 XML 是无效的：

```xml
<configuration>
  <item>
</configuration>
</item>
```

在示例中，`<item>` 在 `<configuration>` 的声明内部开始，但其结束标记 `</item>` 却在 `<configuration>` 的声明外部。因此，以下 XML 代码才是正确的：

```xml
<configuration>
  <item>
  </item>
</configuration>
```

> **注意** `<item>` 和 `</item>` 元素前的缩进有助于显示元素的层次结构（此处为 `configuration` 和 `item` 之间的关系）。虽然缩进 XML 代码以指示结构关系是惯例，但并非必需。

## 添加动态加载配置项

添加配置文件后，下一步是添加动态加载器将使用的元素。其思路是定义一些抽象标识符，这些标识符将与类型和程序集交叉引用。要加载 `Implementations1.Implementation`，我们将使用标识符 `Impl1`、类型 `Implementations1.Implementation` 和程序集 `Implementations1.dll`。类似地，`Impl2` 将交叉引用到类型 `Implementations2.Implementation` 和程序集 `Implementations2.dll`。

我们将修改配置文件，使其看起来像这样：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="Assemblies"
         value="Impl1,Implementations1.Implementation,Implementations1.dll,
                Impl2,Implementations2.Implementation,Implementations2.dll" />
  </appSettings>
</configuration>
```

`<appSettings>` 节点（您可以将其视为添加了一个名为 `appSettings` 的文件夹）包含标识符为 `<add>` 的 XML 节点。该节点在配置文件中定义了一个包含应用程序设置的部分，这些设置以键/值对的形式表示。每个键/值对都在 XML 节点中使用 XML 属性 `key` 和 `value` 定义。

请注意，XML 节点 `<add>` 不是成对出现的；也就是说，即使它有开始元素，也没有显示结束元素。这是完全可以接受的。`<add>` 节点的内容以一个带有斜杠前缀的尖括号结束，表示不需要结束元素。

配置文件还定义了一个 `Assemblies` 键和一个包含逗号分隔标识符缓冲区的值。这些标识符表示支持的动态加载程序集的标识符、类型和程序集。

配置文件现已完成。不过，它不会影响应用程序的行为，因为必须向应用程序添加读取配置文件设置的源代码，如下一节所述。

> **注意** 对于本章中的示例，请使用列表中显示的 XML。XML 并不难学，但目前，您应该能够通过此处显示的内容应付过去。有关 XML 的更多信息，请访问 MSDN XML 开发者中心：http://msdn2.microsoft.com/en-us/xml/default.aspx。

## 读取配置文件

读取配置文件很简单，因为 .NET Framework 附带了一个易于使用的配置 API。例如，要读取 `Assemblies` 键的值，您可以使用以下代码，该代码将在应用程序首次启动时（例如在控制台程序的 `Main()` 方法中）添加到您的应用程序中：

```csharp
string value = System.Configuration.ConfigurationManager.AppSettings["assemblies"];
```

`ConfigurationManager` 类是一个静态类，它提供了从配置文件读取项的入口点。

在此示例中，我们做了一些假设。第一个假设是我们希望从当前正在执行的应用程序中读取配置设置。第二个假设是我们希望读取存储在 XML 节点 `<appSettings>` 中的配置项。基于这两个假设，设置存储在一个名为 `AppSettings` 的静态属性中，该属性返回一个 `NameValueCollection` 类型的实例。（引用 `AppSettings` 的方式使其看起来像一个索引器，但实际上并非如此。）当使用 `ConfigurationManager` 检索逗号分隔标识符的缓冲区时，我们需要解析该缓冲区，然后理解其中的信息，如下一节所述。

## 动态加载程序集

在 .NET 术语中，要将配置文件与动态加载的应用程序一起使用，我们需要加载程序集，然后从程序集中实例化类型。我们可以引用本地程序集，也可以从 GAC 中引用它们。

### 动态实例化类型

动态实例化类型的代码需要将逗号分隔的缓冲区解析为其各自的标识符。为了保持条理清晰，我们将这三条信息存储在一个类中，该类可以称为*数据类*，因为它只有数据成员。

数据类是一个占位符，仅由用于动态加载类型的代码需要。该占位符使得将数据类定义为私有类成为可能，因为私有类意味着只有父类才能实例化它。

将 `ConfigurationLoader` 类定义为用于动态实例化其他类型的类后，私有类可以这样声明（添加到 `Definitions` 程序集中）：

```csharp
namespace Definitions
{
    public class ConfigurationLoader {
        private class ConfigurationInfo {
            public string AssemblyName;
            public string TypeName;
            public string EasyName;
        }

        Dictionary<string, ConfigurationInfo> _availableTypes;
    }
}
```

`ConfigurationInfo` 包含三个数据成员：`AssemblyName`、`TypeName` 和 `EasyName`。该类以 `private` 关键字为前缀，表示 `ConfigurationLoader` 类外部的任何内容都无法实例化该配置。如果 `ConfigurationInfo` 是用 `public` 关键字声明的，那么以下代码将是合法的：



```csharp
ConfigurationLoader.ConfigurationInfo cls =
    new ConfigurationLoader.ConfigurationInfo();
```

**334**

