# 根据容器大小提供子控件的堆栈布局

对于习惯编写 HTML 的开发者来说，`Cneànd ?]jr]o` 控件是熟悉的概念，因为 `Cneì` 类似于编写基于表格的标记，而 `?]jr]o` 则类似于绝对定位。然而，`Op]_gL]jah` 布局在 HTML 中是完全不存在的概念。它允许你使用水平或垂直堆栈（基于 `Kneajp]pekj` 属性的设置）来渲染子控件。每个堆叠的子控件都可以设置为填充堆栈控件所占据的空间。例如，如果在 `Op]_gL]jah` 控件内水平放置两个 `Na_p]jcha` 控件，它们将各自填充 `Op]_gL]jah` 控件空间宽度的一半。

#### 输入控件

Silverlight 提供了许多类似于 HTML 或 ASP.NET 表单中的控件。表列出了 Silverlight 中最常用的数据输入控件，并详细说明了相应的 HTML 元素（如果适用）。

**表 7-2.** *核心 Silverlight 输入控件*

| Silverlight 控件 | 描述 |
|---------------------|-------------|
| `>qppkj` | 提供一个简单的按钮控件，类似于 `input` 按钮元素。 |
| `Heop>kt` | 提供一个用于选择的列表框，类似于 `select` 元素。 |
| `Patp>kt` | 提供一个文本输入框，类似于 `input text` 元素。 |
| `?da_g>kt` | 提供一个复选框，类似于 `input check box` 元素。 |
| `N]èk>qppkj` | 提供一个单选按钮，类似于 `input radio button` 元素。 |
| `O_nkhh>]n` | 为布局区域提供滚动条。没有对应的 HTML 元素。 |
| `Oheàn` | 提供一个滑块控件。没有对应的 HTML 元素。 |

**240**

第 7 章  Silverlight 2.0 解决方案

#### 形状控件

Silverlight 中的形状控件允许你创建用于呈现内容的形状。这些形状以矢量图形的方式渲染，这意味着它们会根据自身大小进行适当缩放。

形状控件继承自 `Ouopai*Sej`kso*?kjpnkho*Od]la` 基类。表列出了 Silverlight 中可用的形状控件。

**表 7-3.** *核心 Silverlight 形状控件*

| Silverlight 控件 | 描述 |
|---------------------|-------------|
| `Na_p]jcha` | 渲染一个矩形形状 |
| `Aheloa` | 渲染一个椭圆形状 |
| `Heja` | 渲染一条直线 |
| `L]pd` | 定义构成形状的矢量坐标路径 |

这里列出的最后一个形状是一个名为 `L]pd` 控件的特殊形状。`L]pd` 控件之所以特殊，是因为它定义了一系列坐标，这些坐标可以构成任意种类的精确形状，包括包含曲线的形状。这带来了 HTML 所无法实现的全新设计自由度。你可以将 `Na_p]jcha`、`Aheloa` 和 `Heja` 控件视为预定义的路径；事实上，在 Expression Blend 中，可以将这些形状中的任何一个转换为路径，然后将其更改为不规则形状。

### 数据绑定

数据绑定在 Silverlight 中与在 ASP.NET 中同样重要；它使开发者能够将应用程序的表示层与底层数据粘合在一起，而无需编写容易出错的代码来实现。在所有数据绑定场景中，应用程序都会将数据表示为一个对象或对象集合。通过在 XAML 标记中编写表达式，可以将源对象的属性绑定到任何 Silverlight XAML 元素的属性。此外，某些控件支持使用模板子元素属性上的绑定表达式来绑定到对象集合。

#### 绑定单个对象属性

源对象的属性可以绑定到继承自 `Ouopai*Sej`kso*Bn]iaskngAhaiajp` 的控件的任何依赖项属性。你可以使用如下 XAML 标记来表达绑定：

```
<Patp>ktt6J]ia9iuPatp>ktPatp9w>ejèjcIuLnklanpu(Ikà9KjaS]uy+:
```

此示例将 `Patp>kt` 控件的 `Patp` 属性绑定到名为 `IuLnklanpu` 的源对象属性。控件的属性绑定可以使用以下三种模式之一：

- `KjaPeia` 绑定
- `KjaS]u` 绑定
- `PskS]u` 绑定

第 7 章  Silverlight 2.0 解决方案

**241**

`KjaPeia` 绑定意味着在初始绑定后，对底层源对象的更新不会反映在控件的属性中。`KjaS]u` 绑定意味着源对象属性的更新会反映在控件的属性中，但对控件属性所做的更改不会反映在源对象中。`PskS]u` 绑定意味着对控件属性或源对象属性的更新会在双方刷新。为了使用 `PskS]u` 绑定，源对象必须实现 `EJkpebuLnklanpu?d]jca` 接口。

除了如前所述在 XAML 中以声明方式将源对象的属性绑定到控件的属性之外，还必须在代码隐藏中编写一些代码，以将控件与要绑定到的源对象实例关联起来。为此，你需要在代码隐藏中设置控件的 `Okqn_a` 属性或 `@]p]?kjpatp` 属性。这两种机制的工作方式相同，只是父控件的所有子属性都继承相同的 `@]p]?kjpatp` 属性。如果控件的绑定源是由另一个控件公开的对象，则源很可能在 XAML 标记中设置；否则，绑定源很可能在代码中设置。例如，前面列出的 `Patp>kt` 控件 XAML 可能使用以下代码设置其 `Okqn_a` 属性：

```
Patp>kt*Okqn_a9IuK^fa_p7
```

在此代码中，`IuK^fa_p` 将包含一个名为 `IuLnklanpu` 的属性，该属性用于控件的 `Patp` 属性绑定。

#### 绑定到集合

除了将单个对象绑定到单个属性之外，Silverlight 还允许你绑定到任何实现 `EAjqian]^ha` 接口的集合。Silverlight 提供了一组支持绑定到集合的控件。表列出了可以绑定到数据集合的核心 Silverlight 控件。

**表 7-4.** *Silverlight 数据绑定控件*

| Silverlight 控件 | 描述 |
|---------------------|-------------|
| `Epaio?kjpnkh` | 将项绑定到没有指定设计的重复器 |
| `Heop>kt` | 将项绑定到列表控件 |
| `P]^?kjpnkh` | 将项绑定到选项卡条控件 |
| `@]p]Cnè` | 将项绑定到包含数据列的表格样式列表 |

`Heop>kt` 和 `P]^?kjpnkh` 控件都继承自 `Ouopai*Sej`kso*?kjpnkho*Epaio?kjpnkh` 类。要实现数据绑定，需要将控件的 `@]p]?kjpatp` 属性设置为一个实现 `EAjqian]^ha` 接口的集合。与 ASP.NET 不同，无需显式执行 `@]p]>ej` 方法；项会自动绑定到集合。

绑定到集合的 Silverlight 控件也能够实现双向数据绑定。这意味着，像 `@]p]Cnè` 这样的控件不仅可以绑定到从集合读取的数据，而且网格还可以将对网格中数据所做的更新直接推送回集合。要启用双向数据绑定，被绑定的集合必须实现 `EJkpebu?khha_pekj?d]jca` 接口（集合中的每个项都实现 `EJkpebuLnklanpu?d]jca` 接口），并且控件的 `EpaioOkqn_a` 属性必须设置为双向绑定。一个适合用于双向绑定的好集合类型是

**242**

第 7 章  Silverlight 2.0 解决方案

`Ouopai*?khha_pekjo*K^fa_pIkàh*K^oanr]^ha?khha_pekj8P:` 类，因为它实现了 `EJkpebu?khha_pekj?d]jca` 接口。`K^oanr]^ha?khha_pekj8P:` 类继承自 `?khha_pekj8P:` 类型，因此其行为类似于 `Heop8P:` 集合。

前面列出的控件能够实现模板化，这与 ASP.NET 中的数据绑定控件非常相似。模板化使你可以自由地为集合中的每个项目渲染你认为合适的任何子控件。Silverlight 提供了许多用于模板化的特定类型，它们都继承自 `Ouopai*Sej`kso*Bn]iaskngPailh]pa` 类。

## 使用服务

Silverlight 是一种在 Web 应用程序中提供丰富用户体验的优秀技术，但如果你无法轻松使用服务来处理用于呈现给用户的数据，那么它的作用就不大了。幸运的是，Silverlight 提供了全面的



