# 4. 绑定

绑定的目标必须是 UI 元素上的 `dependencyproperty`；源可以是任何对象的任何属性。这是一个非常强大的表述；这意味着你无需在源中创建任何特殊内容。一个简单的类，例如 POCO（普通旧 CLR 对象），就足够了。表示数据的类通常被称为模型。

在任何有意义的 Windows UWP 应用程序中，核心粘合剂都是在 UI 中显示数据。简单来说，绑定允许你将一个对象的值连接到另一个对象的属性。这种连接被称为绑定。最常见的用途是将数据对象（一个 .NET 类）的属性绑定到 UI 中的控件。例如，客户的信息可能被绑定到一系列文本框。这种用例非常普遍，以至于绑定通常被称为数据绑定。

需要注意的是，控件上的任何 `dependencyproperty` 都可以绑定到数据源上的任何可访问属性。我们将在本章后面看到一个示例。

**注意：** 有关依赖项属性的更多信息，请参见第 3 章。

## DataContext

如前所述，数据绑定需要一个模型来提供数据，以及一个 `dependencyproperty` 来接收模型某个属性的值。如果绑定语句直接指定了信息，绑定引擎会将数据值从模型发送到控件。然而，当多个控件绑定到同一个模型时，就需要大量的输入工作，因为每个绑定语句都必须提供模型的信息。除了预先绑定 UI 所需的额外工作外，如果模型发生任何变化（或者必须将模型替换为另一个模型），你必须使用新信息更新每个控件。

如果绑定语句不包含指定如何查找模型的信息，绑定引擎将使用 `DataContext`。如果控件没有指定 `DataContext`，绑定引擎将沿着控件树向上查找，直到找到 `DataContext`。一旦绑定引擎在 `UIElement` 树中找到指定了 `DataContext` 的控件，绑定引擎就会在该元素包含的所有控件的绑定语句中使用该定义。

使用 `DataContext` 而不是在每个绑定语句中显式引用模型，可以构建一个更易于维护的 UI。它还极大地增强了在运行时通过单个语句更改数据源的能力。

## 创建简单绑定

从理论到实践的最佳方式是编写一些简单的代码，如下所示：通过选择“空白应用（通用 Windows）”并命名为 `Binding1` 来创建一个新的 Windows 10 UWP 项目。向项目中添加一个名为 `Person` 的新类。此类将成为保存数据的模型，并将绑定到 UI。`Person` 类如下所示：

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

图 4-1 显示了一个提示，其中包含我们想要显示的输出以及名字和姓氏的值。

![A305665_2_En_4_Fig1_HTML.jpg](img/A305665_2_En_4_Fig1_HTML.jpg)

**图 4-1** 名字和姓氏

我们当然可以通过添加四个文本块来创建它，如下所示：

然后，我们通过将 `Person` 实例中的值写入文本块的 `Text` 属性来填充文本块：

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    txtFirstName.Text = person.FirstName;
    txtLastName.Text = person.LastName;
}
```

当 XAML 页面加载到视图中时，会引发 `OnNavigated` 事件。本书稍后讨论导航时会介绍它。它用于设置每个页面的状态。

虽然这可行并且是完全有效的代码，但在处理集合时它缺乏灵活性且极其繁琐。数据绑定更强大、更灵活、更易于维护，并且通常更可取。

要将控件更改为数据绑定到模型，首先按如下方式更改 XAML：

数据绑定语句作为包含在花括号内的字符串，并以单词 `binding` 开头。在这些示例中，文本块的 `Text` 属性分别绑定到 `FirstName` 和 `LastName` 属性。这样好多了；至少，我们已经从过程式代码转向了声明式代码，这在 Blend 或 Visual Studio 等工具中更容易操作。我们将在下一节中更深入地研究绑定语法，但目前，这种程度的描述已经足够了。

只指定了模型上的属性，而不是模型本身。这会导致数据绑定引擎接下来检查 `TextBlock` 的 `DataContext`。如果没有找到，它会接着检查两个 `StackPanel`（从内部的 `StackPanel` 开始），最后检查窗口本身。

`DataContext` 可以通过编程方式（在代码中）或声明方式（在 XAML 中）设置。在此示例中，我将在页面级别设置 `DataContext`，并通过设置类（即页面本身）的 `DataContext` 以编程方式完成。页面是最高级别的容器，因此页面上的所有元素都将继承 `Person` 类作为 `DataContext`。为此，请将 `OnNavigatedTo` 事件中文本块的赋值替换为以下代码：

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    DataContext = person;
}
```

当应用程序运行时，`DataContext` 被设置为 `Person` 实例，值将填充到文本块中。

## 数据绑定语句

如前所述，最简单的声明性绑定语句形式如下：

`{Binding bindingArgs}`

`bindingArgs` 是一组名称-值对，用于进一步细化绑定。虽然还有许多选项可供探索，但以下是一些最常用的绑定参数：

*   `Path`：路径定义了模型中将被数据绑定到 `dependencyproperty` 的属性。它可以是一个简单属性，也可以是使用点号表示法的复杂属性链，遍历模型的属性，例如 `Address.StreetName`。如果只有一个参数且该参数不是 `binding` 属性，绑定引擎将将其用作路径。例如，以下两个语句是等效的：

    ```xml
    {Binding Path=Address.Streetname}
    {Binding Address.Streetname}
    ```

*   `Source`：`Source` 属性指定绑定语句将用于获取数据的模型。当设置了 `DataContext` 时，此属性不是必需的。

*   `FallbackValue`：`Binding.FallbackValue` 在绑定失败时提供一个值显示在控件中。

*   `TargetNullValue`：`TargetNullValue` 在绑定值为 `null` 时提供一个值显示在控件中。

*   `ElementName`：XAML 允许一个控件将其某个属性绑定到另一个控件的属性。这通常称为元素绑定。绑定设置为元素的名称，而不是使用数据上下文。

*   `Mode`：绑定模式指定绑定是 `OneWay`、`TwoWay` 还是 `OneTime`。如果未指定 `Mode`，则默认为 `OneWay`。

*   `UpdateSourceTrigger`：`UpdateSourceTrigger` 确定在双向绑定情况下何时触发更新。可能的值有 `Default`、`Explicit` 和 `PropertyChanged`。

*   `Converter`：值转换器允许绑定不同类型，例如根据模型上属性的数值更改元素的颜色。

## 绑定错误

如果您以前没有使用过 XAML，有一个关于数据绑定的非常重要的事实您应该知道：当绑定语句失败时，什么也不会发生。没错，用户不会收到任何通知，也没有任何错误对话框——它只是一个静默失败。

一方面，这非常好。在 Windows Forms 时代，当出现绑定错误时，用户会看到一个模态对话框。这个对话框来自框架，可能会非常具有破坏性。特别是如果绑定问题出现在网格中，用户会收到源源不断的模态对话框。

XAML 世界中的数据绑定错误则非常不同。不会向用户显示任何内容（除非您特意添加了该交互），默认行为是错误只会在一个地方显示——Visual Studio 的输出窗口中。为了说明这一点，将 `LastName` 属性的 `Binding` 语句更新为：

`{Binding LastName1}`

当您运行应用程序时，查看 Visual Studio 中的输出窗口。将会出现类似于以下内容的语句（实际上要长得多，并且在您的机器上可能略有不同）：

```
Error: BindingExpression path error: 'LastName1' property not found on 'Binding1.Person, Binding1,...
```

注意：如果您没有打开输出窗口，可以在“调试”菜单下的“窗口”➤“输出”中找到它。

数据绑定中有两个专门用于处理问题情况的特性：`FallbackValue` 在绑定出错时提供了一个安全阀，而 `TargetNullValue` 在源为 `null` 时提供了一个要显示的值。

### FallbackValue

`FallBackValue` 使我们能够指定在绑定失败时要显示的值。要指定回退值，请将 `Binding` 语句更新为以下内容：

`{Binding LastName, FallbackValue="Doe"}`

现在，当您运行应用程序时，结果将如图 4-2 所示。

![A305665_2_En_4_Fig2_HTML.jpg](img/A305665_2_En_4_Fig2_HTML.jpg)

**图 4-2** 使用 FallbackValue 的窗口

需要注意的是，该控件并未进行数据绑定。它本质上显示的是一个水印。

### TargetNullValue

另一个绑定选项允许您指定当绑定属性为`null`时要显示的内容。为了说明这一点，将`Binding`语句更正为再次绑定到`LastName`并添加`TargetNullValue`：

```
"{Binding LastName, FallbackValue="Doe", TargetNullValue="Unknown"}"
```

接下来的更改是修改`Person`类的创建，使其不提供姓氏。

```
public Person person = new Person { FirstName = "Jon"};
```

当您运行项目时，您将得到如图 4-3 所示的结果。

![A305665_2_En_4_Fig3_HTML.jpg](img/A305665_2_En_4_Fig3_HTML.jpg)

**图 4-3** TargetNullValue

与`FallbackValue`一样，UI 中显示的值只是表面装饰。它不会影响模型的值。

## 绑定到元素

除了绑定到诸如`Person object`之类的对象外，您还可以自由地绑定到其他控件的值。例如，您可以在页面中添加一个滑块和一个`TextBlock`，并将`TextBlock`的`Text`属性绑定到`Slider`的`Value`属性。

要查看此效果，请创建一个新项目并将其命名为`Binding2`。添加以下 XAML：

```
<Slider x:Name="MySlider" Minimum="0" Maximum="100" />
<TextBlock Text="{Binding ElementName=MySlider, Path=Value}" />
```

这样就完成了；不需要代码。您已将文本块绑定到滑块。当滑块的值改变时，文本块中的值也会更新，如图 4-4 所示。

![A305665_2_En_4_Fig4_HTML.jpg](img/A305665_2_En_4_Fig4_HTML.jpg)

**图 4-4** 元素绑定

此时您可能会想：“这很有趣。我为什么要用它？”元素绑定是一种非常强大的技术，可以使您的应用程序用户界面更具交互性。

一个常见的例子是根据其他控件的状态启用或禁用控件。图 4-5 是一个示例，用户必须勾选一个复选框以接受条件（可能是最终用户许可协议）才能继续。选中复选框应启用按钮，以便用户可以继续。

![A305665_2_En_4_Fig5_HTML.jpg](img/A305665_2_En_4_Fig5_HTML.jpg)

**图 4-5** 控件被禁用后出现的接受/继续按钮

这当然可以通过代码实现，但也可以完全通过利用元素绑定的标记来完成。只需将按钮的`IsEnabled`属性绑定到复选框的`IsChecked`属性，即可将它们链接在一起。`Binding`语句编写如下：

```
IsEnabled="{Binding ElementName=MyCheckBox,Path=IsChecked}"
```

当复选框被选中时，按钮变为启用状态，如图 4-6 所示。

![A305665_2_En_4_Fig6_HTML.jpg](img/A305665_2_En_4_Fig6_HTML.jpg)

**图 4-6** 复选框被点击后启用的按钮

此示例的完整 XAML 如下所示：

```
<CheckBox x:Name="MyCheckBox" Content="I accept the terms" />
<Button Content="Continue" IsEnabled="{Binding ElementName=MyCheckBox, Path=IsChecked}" />
```

### 绑定模式

绑定模式设置了绑定发生的方向。绑定有三种“模式”：

*   `OneWay`

*   `TwoWay`

*   `OneTime`

### 绑定模式

在绑定语句中指定模式是可选的。如果未指定，模式将设置为默认值`OneWay`。`OneTime`模式会在窗口首次加载时设置目标的值，然后断开绑定。对源的任何更改都不会更新目标。要查看此效果，请更新文本块上的`Binding`语句，添加`Mode=OneTime`，如下所示：

```
Text="{Binding ElementName=MySlider, Path=Value, Mode=OneTime}"
```

运行项目，文本块中的值将设置为 50（滑块的初始值）。更改滑块不会更改文本块中的值。

`OneWay`绑定模式与`OneTime`一样设置初始值，但会保持连接活动，以便对源的更改可以反映在目标中。将模式更改为`OneWay`（或完全删除`Mode`属性）将使示例恢复为单向，更改滑块将更改文本块中的值。

需要注意的是，此示例之所以有效，是因为目标绑定到了`Slider`上的`dependencyproperty`。如果您绑定到第一个绑定示例中构建的`Person`类，然后更新源，目标值将不会更改。这是因为该类（按照我们编写的方式）缺少一些必要的基础结构。幸运的是，解决方法是利用`INotifyPropertyChanged`。这非常简单，将在下一节中介绍。

`TwoWay`绑定允许绑定回源，以便用户输入可以更新数据源。当您的应用程序绑定到应用程序数据时，这是您应该期望的行为。要查看`TwoWay`绑定的工作方式，请将`TextBlock`更改为`TextBox`，并将绑定模式设置为`TwoWay`，如下所示：

运行应用程序并移动滑块；`TextBox`中的值会更新。现在在`TextBox`中输入一个介于 0 和 100 之间的新值，然后按 Tab 键。滑块的值会更改以反映您输入的值。这就是双向绑定的工作方式。

## UpdateSourceTrigger

在前面的示例中，`Slider`的值直到`TextBox`失去焦点时才更改，但`TextBox`在`Slider`的值更改时立即更新。为什么行为不同？实际上，框架确定何时发送更新的方式非常巧妙。默认情况下，更新在非文本控件的值更改时发送，而在文本控件失去焦点时发送。如果屏幕在每次按键时都跳转（或者在用户仍在输入时发送大量错误消息），用户不会停留太久。

`UpdateSourceTrigger`绑定属性有三个选项：

*   `Default`

*   `Explicit`

*   `PropertyChanged`

`Default`保持与之前解释相同的行为。`Explicit`阻止绑定框架更新目标，需要通过调用`UpdateSource`方法以编程方式更新值。`PropertyChanged`会在每次属性更改时触发（失去焦点时除外）。

通过添加`UpdateSourceTrigger=PropertyChanged`来更改上一个示例中的`Binding`语句，如下所示：

```
Text="{Binding ElementName=MySlider, Path=Value, Mode=TwoWay,  UpdateSourceTrigger=PropertyChanged}"
```

运行程序并开始在文本框中输入。当您输入时，滑块会更新。

##### INotifyPropertyChanged

在数据显示给用户后，数据中属性的值可能会更改。您希望该值在视图中更新。例如，您可能正在从数据库检索数据，而数据被程序的另一个实例更改。用户界面跟上这些更改可能至关重要。

想象一下，一位顾客打电话给某家商店，询问温斯顿·丘吉尔的《英语民族史》。员工查看应用程序以了解库存中有多少本书，发现还剩一本。在他与潜在买家协商价格时，另一位员工卖掉了最后一本书。如果第一位员工的屏幕没有更新以显示商店现在已售罄，他就有出售他没有的产品的真正风险。

为了防止这种情况发生，我们通常让将作为视图模型的类实现`INotifyPropertyChanged`接口。该接口只包含一个事件：`PropertyChanged`。每次属性更改时，您都会引发此事件，并传入一个包含属性名称的`EventArg`。XAML 框架会监听此事件，然后更新绑定到模型上名称与`EventArg`中名称匹配的属性的任何控件。如果`EventArg`为空，则所有属性都将被更新。

为了说明这一点，创建`Binding1`项目的副本，并将其命名为`Binding3`。向`Person`类添加一个名为`NotifyPropertyChanged`的辅助方法，该方法包装事件以减少重复代码。

# 绑定到集合

数据绑定的关键过程之一是显示项目列表。用于显示列表的主要控件是`ListView`。为了展示绑定到集合，我们将创建一个应用程序，该应用程序获取人员列表并将其显示在`ListView`中（如图 4-8 所示）。

![A305665_2_En_4_Fig8_HTML.jpg](img/A305665_2_En_4_Fig8_HTML.jpg)

**图 4-8** 数据绑定的 ListView

## 创建集合

在我们看到它的工作方式之前，我们需要创建一个列表。首先创建一个名为`Binding4`的新应用程序。我们不会手动创建`Person`对象列表，而是创建一个辅助函数，该函数将为每个`Person`对象生成名称。在`Person`类中，创建一些数组来保存一些名字和姓氏，以及一个城市数组，如下所示：

```csharp
private static readonly string[] firstNames = { "Adam", "Bob", "Carl", "David", "Edgar", "Frank", "George", "Harry", "Isaac", "Jesse", "Ken", "Larry" };

private static readonly string[] lastNames = { "Aaronson", "Bobson", "Carlson", "Davidson", "Enstwhile", "Ferguson", "Harrison", "Isaacson", "Jackson", "Kennelworth", "Levine" };

private static readonly string[] cities = { "Boston", "New York", "LA", "San Francisco", "Phoenix", "San Jose", "Cincinnati", "Bellevue" };
```

然后，我们可以通过从每个数组中随机选择来“组装”新的 `Person` 对象，根据需要创建任意数量的人员。为简单起见，我们将在静态方法中执行此操作，以便可以从 `MainPage.xaml.cs` 中调用它，而无需实例化对象。`ListView` 与 `IEnumerable` 的绑定效果很好，因此我们将让它返回一个 `IEnumerable<Person>`，如下所示：

```csharp
public static IEnumerable CreatePeople( int count )

{

var people = new List();

var r = new Random();

for ( int i = 0; i < count; i++ )

{

var p = new Person()

{

FirstName = firstNames[r.Next( firstNames.Length )],

LastName = lastNames[r.Next( lastNames.Length )],

City = cities[r.Next( cities.Length )]

};

people.Add( p );

}

return people;

}
```

现在整个 `Person` 类如下所示：

```csharp
public class Person : INotifyPropertyChanged

{

public event PropertyChangedEventHandler PropertyChanged;

private void NotifyPropertyChanged([CallerMemberName] string caller = "")

{

PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(caller));

}

private string firstName;

private string lastName;

public string FirstName

{

get

{

return firstName;

}

set

{

if (value != firstName)

{

firstName = value;

NotifyPropertyChanged();

}

}

}

public string LastName

{

get

{

return lastName;

}

set

{

if (value != lastName)

{

lastName = value;

NotifyPropertyChanged();

}

}

}

private string city;

public string City

{

get

{

return city;

}

set

{

if (value != city)

{

city = value;

NotifyPropertyChanged();

}

}

}

private static readonly string[] firstNames = { "Adam", "Bob", "Carl", "David", "Edgar", "Frank", "George", "Harry", "Isaac", "Jesse", "Ken", "Larry" };

private static readonly string[] lastNames = { "Aaronson", "Bobson", "Carlson", "Davidson", "Enstwhile", "Ferguson", "Harrison", "Isaacson", "Jackson", "Kennelworth", "Levine" };

private static readonly string[] cities = { "Boston", "New York", "LA", "San Francisco", "Phoenix", "San Jose", "Cincinnati", "Bellevue" };

public static IEnumerable CreatePeople(int count)

{

var people = new List();

var r = new Random();

for(int i=0; i <count; i++)

{
```

var p = new Person()
{
    FirstName = firstNames[r.Next(firstNames.Length)],
    LastName = lastNames[r.Next(lastNames.Length)],
    City = cities[r.Next(cities.Length)]
};
people.Add(p);
}
return people;
}
}
```

## 创建数据绑定的 ListView

`ListView` 将数据垂直排列在单列中。当应用程序处于纵向或贴靠模式时，由于视图屏幕宽度减小，`ListView` 最常被使用。`ListView` 垂直滚动，这是纵向和贴靠视图的首选滚动方向。

要创建新的 `ListView`，请打开 `MainPage.xaml`，然后从工具箱中将 `ListView` 拖到页面上并将其命名为 `MyListView`，或者输入以下 XAML：

我们需要将 `ListView` 的 `ItemsSource` 属性设置为调用我们添加到 `Person` 类的静态 `CreatePeople` 函数的结果。在 `MainPage` 中添加以下代码行。我们将在 `MainPage.xaml.cs` 的构造函数中执行此操作，如下所示：

```csharp
public MainPage()
{
    this.InitializeComponent();
    MyListView.ItemsSource = Person.CreatePeople(25);
}
```

运行此代码时，你不会得到预期的结果，如图 4-9 所示。

![A305665_2_En_4_Fig9_HTML.jpg](img/A305665_2_En_4_Fig9_HTML.jpg)

图 4-9

没有数据模板的绑定

绑定工作正常；25 个 `Person` 对象各有一个条目。问题在于 `ListView` 不知道如何显示 `Person` 对象，因此它只能回退到仅显示类型的名称。数据绑定的列表控件（如 `ListView`）需要 `ItemTemplate` 来定义列表中每个项目的显示方式。`ItemTemplate` 需要包含一个 `DataTemplate`，其中包含定义每个项目显示方式的标记。将 `ListView` 的 XAML 更新为以下内容：

我们来分解一下 `ItemTemplate`。主容器是 `DataTemplate`，其 `DataContext` 是集合中的当前项。只需按照你的喜好格式化数据即可。示例中 `TextBlock` 内部是一个 XAML 技巧，允许将更复杂的绑定放入单个 `TextBlock` 中。通过使用 `<Run/>` 标记，你可以添加多个绑定语句来构建单个 `TextBlock`。在本例中，我们将 `FirstName`、`LastName` 和 `City` 数据元素与一些标点符号组合在一起。此模式将针对 `ListView` 中的所有 25 个条目重复，如图 4-10 所示。

![A305665_2_En_4_Fig10_HTML.jpg](img/A305665_2_En_4_Fig10_HTML.jpg)

图 4-10

ListView

## INotifyCollectionChanged

正如你希望在属性值更改时更新应用程序一样，你也希望当集合的内容发生更改时（例如，添加、删除项目等）收到通知。与 `INotifyPropertyChanged` 类似，有一个专门针对此场景的接口：`INotifyCollectionChanged`。此接口只有一个事件：

```csharp
public event NotifyCollectionChangedEventHandler CollectionChanged;
```

每次从集合中添加或删除项目时都需要调用此事件。我们可以继承一个专门的集合并自己编写代码（就像我们在 `Person` 类中为 `INotifyPropertyChanged` 所做的那样），但微软已经为我们完成了这项工作，并提供了一个名为 `ObservableCollection<T>` 的自定义类。你可以像使用其他集合类一样使用 `ObservableCollection<T>` 类。

实际上，你可以修改 `Person.cs` 以使用 `ObservableCollection<Person>`，程序将继续像以前一样工作，并增加了当从集合中添加或删除项目时 `ListView` 会得到更新的功能。我们只需要将 `CreatePeople` 方法的返回类型更改为返回 `ObservableCollection<Person>`，并将内部变量从 `List<Person>` 更改为 `ObservableCollection<Person>`：

```csharp
public static ObservableCollection<Person> CreatePeople( int count )
{
    var people = new ObservableCollection<Person>();
```

> **注意：** `ObservableCollection` 类仅在添加或删除项目时更新客户端，但如果项目发生更改（例如，集合中项目的属性发生更改），则不会更新。如果你希望收到项目更改的通知，则需要在项目上实现 `INotifyPropertyChanged`。

## 数据转换器

有时你会希望将对象绑定到控件，但类型无法正确匹配。例如，你可能希望将复选框绑定到一个值，如果该值不为零，则设置选中标记。为此，你需要将整数值转换为布尔值，因此需要一个 `DataConverter`。`DataConverter` 是实现 `IValueConverter` 的任何类，它包含两个方法：`Convert` 和 `ConvertBack`。

要查看其工作原理，请创建一个新项目并将其命名为 `Binding5`。在 `MainPage.xaml` 中，我们将有一个 `CheckBox`，如果 `Person` 对象的 `Num` 属性不为零，则会选中该复选框。一个文本块将显示 `Num` 属性，并且有一个按钮将随机生成一个新的 `Num` 属性。

请注意，`CheckBox` 的 `IsChecked` 绑定调用了在 `Resources` 部分中标识的 `DataConverter`。

我们将使用之前迭代中用到的 `Person` 类，并为其添加一个 `Num` 属性，以便能够绑定到该属性（例如，孩子数量等）：

```csharp
public class Person : INotifyPropertyChanged
{
    private string firstName;
    public string FirstName
    {
        get { return firstName; }
        set
        {
            firstName = value;
            NotifyPropertyChanged();
        }
    }

    private string lastName;
    public string LastName
    {
        get { return lastName; }
        set
        {
            lastName = value;
            NotifyPropertyChanged();
        }
    }

    private int num;
    public int Num
    {
        get { return num; }
        set
        {
            num = value;
            NotifyPropertyChanged();
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    private void NotifyPropertyChanged( [CallerMemberName] string caller = "" )
    {
        if ( PropertyChanged != null )
        {
            PropertyChanged( this, new PropertyChangedEventArgs( caller ) );
        }
    }
}
```

当然，实现这一功能的关键在于转换器。创建一个名为 `IntegerToBooleanConverter` 的新类，并让它实现 `IValueConverter`，如下所示：

```csharp
public class IntegerToBooleanConverter : IValueConverter
{
    public object Convert( object value, Type targetType, object parameter, string language )
    {
        int num = int.Parse( value.ToString() );
        if ( num != 0 )
            return true;
        else
            return false;
    }

    public object ConvertBack( object value, Type targetType, object parameter, string language )
    {
```

绑定机制将负责传入值（此处为 `num`）、`targetType`（此处为 `Boolean`）、参数（如果有）以及语言。我们的任务是将该值转换为布尔值，我们在 `Convert` 方法的主体中完成此操作。最终效果是将任何非零值转换为布尔值 `true`，从而设置复选框，如图 4-11 所示。

![A305665_2_En_4_Fig11_HTML.jpg](img/A305665_2_En_4_Fig11_HTML.jpg)

图 4-11 布尔转换器

`ConvertBack` 用于 `TwoWay` 绑定场景。例如，如果你需要将模型中的数字格式化为用户本地货币的样式，你可以使用 `ConvertMethod` 来实现。为了将该数字保存回模型，需要将其从包含货币符号和逗号的字符串表示形式转换回数字。

## 总结

绑定是 Windows 10 UWP 编程的关键要素。通过数据绑定，你可以将数据源（几乎可以是任何对象）连接到可视化元素的属性（或者你可以将两个可视化元素绑定在一起）。在此过程中，你可以将数据从一种类型转换为另一种类型以方便绑定。`INotifyPropertyChanged` 接口允许你的视图在数据发生变化时进行更新。`TwoWay` 绑定允许你的数据对象根据用户输入进行更改。

# 5. 本地数据

所有重要的 Windows 10 UWP 应用程序都会管理和存储某种数据。这些数据可以大致分为应用程序数据和用户数据。前者，即应用程序数据，指的是应用程序在任何给定时间点的状态，包括：

*   用户当前所在的页面
*   哪些表单字段已被填写
*   已做出的选择和其他选项

另一方面，用户数据是用户专门输入以供应用程序处理和存储的数据。用户数据可以以多种格式存储，并且可以存储在磁盘上的多个位置或云端。

本章首先向你展示如何存储应用程序数据，然后探讨一些最流行的用户数据存储方式。

## 应用程序数据

当你的 Windows 10 UWP 应用程序运行时，你希望始终在保存数据。毕竟，你可以随时切换到另一个应用程序，届时你只有五秒钟时间来保存数据。

虽然确实需要始终保存主要数据点，但某些“状态”值你只想在最后一刻才存储。这可能包括可见信息、已选中的信息、当前已填写的字段等等。

存储这些信息的一个好方法是使用 `ApplicationDataContainer` 控件。它可以与你的本地或漫游设置一起存储，并且不需要操作系统的特殊权限；这些文件被认为是安全的。

### 设置容器

有三个可用于本地存储的设置容器：本地、漫游和临时。本地设置存储在设备上，并在应用程序启动之间持续存在。漫游设置也存储在本地，但会根据当前登录的用户在设备之间同步。临时设置，嗯，是临时的。系统可以随时将其删除。

## 保存、读取和删除本地数据

让我们创建一个用于存储、读取和删除应用程序数据的应用程序。我们的 UI 非常简单——它包含一个用于输入信息的文本框、一个用于显示已检索信息的文本块以及三个按钮，如图 5-1 所示。

![A305665_2_En_5_Fig1_HTML.jpg](img/A305665_2_En_5_Fig1_HTML.jpg)

图 5-1 用于保存、检索和删除数据的视图

从一个基于“空白应用（通用 Windows）”模板的新项目开始，并将你的应用程序命名为 `AppSettings`。选择你想要支持的 Windows 10 版本。在此示例中，我们将选择可用的最早版本的 Windows 10 以及最新版本的 Windows 10，如图 5-2 所示。这不是强制要求，但在定位用户时提供了最大的灵活性。请注意，你的最低版本和目标版本范围越广，你能使用的新功能选项就越少，这些新功能可能是在最新版本的 Windows 10 中发布的。

![A305665_2_En_5_Fig2_HTML.jpg](img/A305665_2_En_5_Fig2_HTML.jpg)

图 5-2 选择 Windows 10 的最低版本和目标版本

现在打开 `MainPage.Xaml.cs` 并在文件顶部添加以下 `using` 语句：

```csharp
using Windows.Storage;
```

然后，在类的顶部添加以下声明：

```csharp
private ApplicationDataContainer settings =
    ApplicationData.Current.LocalSettings;
```

这将创建一个引用本地数据存储的局部变量。

接下来，打开 `MainPage.xaml` 并用以下 XAML 替换默认的 `Grid`：

继续打开 `MainPage.xaml.cs` 文件并添加另一个类级变量。此变量将用于消除“魔数”的使用，魔数可能导致拼写错误和运行时错误。

```csharp
private string settingName = "UserSetting";
```

当用户单击“保存”按钮时，文本框中的内容将被写入设置集合，然后文本框被清空。在 `MainPage.xaml.cs` 中为 `SaveSettings` 按钮创建事件处理程序，并输入以下代码：

```csharp
private void SaveSettings_Click(object sender, RoutedEventArgs e)
{
    string userValue = txtSettings.Text;
    settings.Values[settingName] = userValue;
    txtSettings.Text = string.Empty;
}
```

如果字典中已存在 `UserSetting`，则当前值将被覆盖。如果不存在，则会创建它。

检索文本同样简单。我们将文本作为对象从设置集合中取出，如果它不为 `null`，则将其转换为字符串。如果该设置不存在，它将返回 `null`。仍在 `MainPage.xaml.cs` 中，为 `RetrieveSettings` 按钮创建事件处理程序并添加以下代码：

```csharp
private void RetrieveSettings_Click(object sender, RoutedEventArgs e)
{
    string val = settings.Values[settingName]?.ToString();
    if (!string.IsNullOrEmpty(val))
    {
        txtSettingOutput.Text = val;
    }
}
```

最后，删除设置只需调用 `Remove` 方法。我们还需要清空输出文本框。为 `DeleteSettings` 按钮创建事件处理程序，并添加以下代码：

```csharp
private void DeleteSettings_Click(object sender, RoutedEventArgs e)
{
    settings.Values.Remove(settingName);
    txtSettingOutput.Text = string.Empty;
}
```

管理应用程序状态就是这么简单。小菜一碟，易如反掌。完整代码如下：

```csharp
public sealed partial class MainPage : Page
{
    private ApplicationDataContainer settings = ApplicationData.Current.LocalSettings;
    private string settingName = "UserSetting";

    public MainPage()
    {
        this.InitializeComponent();
    }

    private void SaveSettings_Click(object sender, RoutedEventArgs e)
    {
        string userValue = txtSettings.Text;
        settings.Values[settingName] = userValue;
        txtSettings.Text = string.Empty;
    }

    private void RetrieveSettings_Click(object sender, RoutedEventArgs e)
    {
        string val = settings.Values[settingName]?.ToString();
        if (!string.IsNullOrEmpty(val))
        {
            txtSettingOutput.Text = val;
        }
    }

    private void DeleteSettings_Click(object sender, RoutedEventArgs e)
    {
        settings.Values.Remove(settingName);
        txtSettingOutput.Text = string.Empty;
    }
}
```

## 创建数据层

依赖数据的应用程序最好将数据相关类分离到独立的层中。在大型应用中，这个数据访问层通常是一个独立项目。为简化示例，我们假设所有类都在同一个项目中。

首先，使用**空白应用程序**模板创建一个新的 Windows 10 UWP 应用程序，并将其命名为`LocalFolderSample`。在接下来的章节中，你将为本章其余示例奠定基础。

### 创建仓库接口

基本数据操作包括创建、读取、更新和删除，通常称为 CRUD 操作。一种非常常见的模式是仓库模式。虽然本节不打算完全实现该模式，但我们会将这些功能放入仓库类中。首先，为数据访问层中的所有仓库创建一个通用接口。即使本例中只创建一个仓库，这也是一个良好的实践。

首先，在项目中新建一个名为`Data`的文件夹：右键单击项目名称，选择**添加 ➤ 新建文件夹**。接着，右键单击刚创建的文件夹，选择**添加 ➤ 新建项**，然后选择**接口**，添加一个新接口。将接口命名为`IDataRepository`，并输入以下代码：

```csharp
public interface IDataRepository
{
    Task Add(T customer);
    Task> Load();
    Task Remove(T customer);
    Task Update(T customer);
}
```

要使用`ObservableCollection`，需要添加对`System.ComponentModel`的`using`引用。在文件顶部添加以下语句：

```csharp
using System.Collections.ObjectModel;
```

这个接口包含很多内容，在继续之前值得讨论一下。该接口使用泛型创建，以便实现类能够强类型化。`ObservableCollection`类自 Windows Presentation Foundation (WPF) 以来就已存在，它是一个实现了`INotifyCollectionChanged`和`INotifyPropertyChanged`的类。每当向集合中添加或删除项，或对集合类进行其他更改时，都会触发这些事件。Windows 10 UWP XAML 应用中的数据绑定引擎会监听这些事件，并自动将绑定元素更新为新值。此外，所有方法都定义为返回`Task<T>`，以支持异步操作。

### 创建数据模型

接下来，我们需要创建用于保存和传输数据的类。有时称为数据传输对象 (DTO) 或普通旧 CLR 对象 (POCO)，最常用的术语是`Model`。右键单击`Data`文件夹，选择**添加 ➤ 新建项 ➤ 类**，添加一个新类。将类命名为`Customer.cs`，并添加以下代码：

```csharp
public class Customer
{
    public int Id { get; set; }
    public string Email { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Title { get; set; }
}
```

## 创建 ViewModel

最后要创建的类是视图模型。该类将充当视图的数据上下文。为此，右键单击`Data`文件夹，然后选择**添加 ➤ 新建项 ➤ 类**。将文件命名为`ViewModel.cs`。`ViewModel`将使用数据仓库接口的实例来获取必要的数据（以及进行任何更新），因此我们添加一个类级变量来保存该实例。打开`ViewModel.cs`并添加一个类型为`IDataRepository<Customer>`的成员变量：

```csharp
private IDataRepository data;
```

为了将仓库实例注入视图模型，我们使用构造函数注入。构造函数接收一个`IDataRepository`并初始化局部变量，如下所示：

```csharp
public ViewModel(IDataRepository data)
{
    this.data = data;
}
```

### 实现 INotifyPropertyChanged

在此示例中，我们希望视图模型实现`INotifyPropertyChanged`而不是模型。将接口`INotifyPropertyChanged`添加到类中，并创建一个`PropertyChanged`事件（这是`INotifyPropertyChanged`中唯一的成员）。

```csharp
public class ViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
```

你需要添加一个`using`指令到`System.ComponentModel`，如下所示：

```csharp
using System.ComponentModel;
```

常见的实现方式是创建一个方法来封装`PropertyChanged`事件的触发。为此，创建一个名为`RaisePropertyChanged()`的新方法。添加以下代码：

```csharp
private void RaisePropertyChanged([CallerMemberName] string fieldName = "")
{
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(fieldName));
}
```

你需要添加一个`using`指令到`System.Runtime.CompilerServices`，如下所示：

```csharp
using System.Runtime.CompilerServices;
```

此方法检查是否有事件侦听器，然后使用`fieldname`作为事件参数触发事件。我们对变量`fieldname`使用了`CallerMemberNameAttribute`。这允许我们在 setter 中调用`RaisePropertyChanged`而无需传入参数，因为它将使用调用该方法的字段名称。随着我们开发视图模型的其余部分，这一点将变得更加重要。请注意，`CallerMemberName`要求参数具有默认值。我们还在`PropertyChanged`事件后使用了 null 条件运算符`?`。这将允许我们调用`Invoke`（实际执行绑定到事件的方法），当且仅当`PropertyChanged`不为`null`时。我们可以像过去一样通过使用`if`语句来检查`null`，但使用 null 条件运算符将减少所需的样板代码。以下代码显示了视图模型的当前状态：

```csharp
public class ViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    private IDataRepository data;

    public ViewModel(IDataRepository data)
    {
        this.data = data;
    }

    private void RaisePropertyChanged([CallerMemberName] string fieldName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(fieldName));
    }
}
```

## 添加公共属性

`ViewModel`中有两个公共属性：`SelectedItem`和`Customers`。我们不能使用自动属性，因为我们要利用`PropertyChanged`通知系统。因此，我们必须使用带有支持字段的属性语句。

要创建的第一个属性是`SelectedItem`。将以下代码添加到`ViewModel.cs`：

```csharp
private Customer selectedItem;

public Customer SelectedItem
{
    get { return selectedItem; }
    set
    {
        if(value != selectedItem)
        {
            selectedItem = value;
            RaisePropertyChanged();
        }
    }
}
```

在 `Setter` 中，如果值已更改，则调用 `RaisePropertyChanged` 方法。

下一个属性是 `Customers`，它是一个 `Customer` 类的 `ObservableCollection`。在添加此属性之前，请确保添加了 `System.Collections.ObjectModel` 的 `using` 指令：

```csharp
using System.Collections.ObjectModel;
```

然后，添加属性：

```csharp
private ObservableCollection customers;

public ObservableCollection Customers
{
    get {return customers;}
    set
    {
        customers = value;
        RaisePropertyChanged();
    }
}
```

继续创建一个 `async` 方法来加载数据：

```csharp
public async void Initialize()
{
    Customers = await _data.Load();
}
```

最后，你可以实现 CRUD 操作，将工作委托给仓库。操作如下：

```csharp
internal void AddCustomer(Customer cust)
{
    data.Add(cust);
}

internal void DeleteCustomer(Customer cust)
{
    data.Remove(cust);
}
```

`ViewModel` 类就完成了。通过使用仓库，我们使视图模型保持简单、干净，并且可重用于不同的存储方法。

### 本地数据

本地数据文件包括应用中的任何数据，包括用户输入且应持久保存的数据。一种选择是将这些数据持久保存在本地或漫游设置中，如上一节所述。这可能不太理想，尤其是在数据量较大的情况下。

另一种选择是将数据存储在已登录用户名下的文件夹中的文件中。这与使用 `LocalSettings` 不同。`LocalSettings` 是一个存储在注册表中的字典对象，因此其大小有限。本地和漫游文件夹与应用程序一起存储在磁盘上。

## 使用 JSON 格式化数据

在深入探讨读写数据文件的核心内容之前，我们需要考虑可用的不同存储格式。本地数据文件是文本文件，因此所有存储的数据都将是简单的字符串。曾几何时，XML 是字符串数据的主要格式。然而，XML 由于所有标签而显得臃肿，并且可能难以处理。

当前文本数据的领导者是 JSON——JavaScript 对象表示法。JSON 最初因其轻量级格式以及文本与对象图之间易于转换而受到网络的推崇，它正在赢得格式之战，大多数 Windows 10 UWP 开发人员都使用 JSON 进行本地文本存储。

C# 开发人员处理 JSON 数据的主要包是 Json.NET。将 Json.NET 添加到项目的一种方法是从 [`http://json.codeplex.com/`](http://json.codeplex.com/) 下载该包，安装它（或根据下载方式解压缩），然后引用正确的程序集。更简单的添加方法是使用 NuGet 快速轻松地将 JSON 添加到项目中。有关更多信息，请参阅侧边栏。

### 使用 NuGet 安装 Json.NET

无需从 [`http://json.codeplex.com`](http://json.codeplex.com) 下载 Json.NET 包，你可以通过 NuGet 安装它。要通过 NuGet 安装 Json.NET，请选择 **工具 ➤ 库包管理器 ➤ 包管理器控制台**。这将在屏幕底部打开控制台窗口，显示包管理器提示符（`PM>`）。然后，输入命令以加载 Json.NET：

```
PM> Install-Package Newtonsoft.Json
```

请记住在 `Install` 和 `Package` 之间包含连字符。几秒钟后，包将被安装。

正如工具章节中所讨论的，你也可以使用 NuGet 的 GUI，它包含一个不错的搜索功能。无需知道确切的包名称，你可以搜索 JSON，然后选择正确的包。

## 本地数据容器

与设置容器一样，有三个可用于本地存储的本地数据容器：本地、漫游和临时。本地数据存储在设备上，并在应用程序启动之间持久存在。漫游数据也存储在本地，但会根据当前登录的用户在设备之间同步。临时数据同样是临时的，系统可以随时删除它。

## 创建文件仓库

文件的实际存储非常简单，但我们将基于之前创建的接口构建一个完全可复用的仓库模型。以接口为基础，使我们日后能够将相同的模式应用于其他存储方式。我们从数据文件本身开始。为保持简单，我将沿用存储和检索客户数据的思路。

要创建文件仓库，首先在 `Data` 目录中添加一个新的类文件：右键点击该目录，选择“添加” ➤ “新建项” ➤ “类”。将类命名为 `FileRepository`。

接下来，将 `IDataRepository<Customer>` 接口添加到该类中，并实现所需的成员。该类将如下所示：

```csharp
public class FileRepository : IDataRepository
{
    public Task Add(Customer customer)
    {
        // TODO: 实现此方法
        throw new NotImplementedException();
    }

    public Task> Load()
    {
        // TODO: 实现此方法
        throw new NotImplementedException();
    }

    public Task Remove(Customer customer)
    {
        // TODO: 实现此方法
        throw new NotImplementedException();
    }

    public Task Update(Customer customer)
    {
        // TODO: 实现此方法
        throw new NotImplementedException();
    }
}
```

最后，添加 `System.Collections.ObjectModel` 和 `Windows.Storage` 所需的 `using` 指令：

```csharp
using System.Collections.ObjectModel;
using Windows.Storage;
```

接下来，我们需要添加成员变量：一个用于存储文件名的字符串、一个 `Customer` 的可观察集合，以及一个引用 `LocalFolder` 的 `StorageFolder`，代码如下：

```csharp
private string fileName = "customers.json";
ObservableCollection customers;
StorageFolder folder = ApplicationData.Current.LocalFolder;
```

构造函数调用 `Initialize` 方法，在本示例中该方法不执行任何操作。`Initialize` 方法将在本章后面介绍 SQLite 时使用。

```csharp
public FileRepository()
{
    Initialize();
}

private void Initialize()
{
}
```

接下来，在 `FileRepository` 类中创建两个辅助方法，用于将客户数据集合保存到磁盘以及从磁盘读取。我们首先需要添加以下 `using` 语句：

```csharp
using Newtonsoft.Json;
```

第一个辅助方法将客户集合序列化，然后：

```csharp
private Task WriteToFile()
{
    return Task.Run(async () =>
    {
        string JSON = JsonConvert.SerializeObject(customers);
        var file = await OpenFileAsync();
        await FileIO.WriteTextAsync(file, JSON);
    });
}

private async Task OpenFileAsync()
{
    return await folder.CreateFileAsync(fileName, CreationCollisionOption.OpenIfExists);
}
```

```
请注意，`WriteToFile`将`customers`集合转换为 JSON，然后异步打开要写入的文件，最后再次异步写入文件。为了打开文件，我们添加了辅助方法`OpenFileAsync`。请注意，在打开文件时，我们通过指定`CreationCollisionOption.OpenIfExists`来处理文件已存在的情况。

现在是时候添加处理列表中客户添加、删除和更新的方法了。`Add`方法将客户（作为参数传入）添加到`customers`集合，然后调用`WriteToFile`：

```csharp
public Task Add(Customer customer)
{
    customers.Add(customer);
    return WriteToFile();
}
```

`Remove`方法从`customers`集合中移除客户（作为参数传入），然后调用`WriteToFile`，如下所示：

```csharp
public Task Remove(Customer customer)
{
    customers.Remove(customer);
    return WriteToFile();
}
```

第三个接口方法是`Update`。这里我们需要做的工作稍多一些：必须找到要更新的记录，如果该记录不为`null`，则删除旧版本并保存新版本。

```csharp
public Task Update(Customer customer)
{
    var oldCustomer = customers.FirstOrDefault(
        c => c.Id == customer.Id);
    if (oldCustomer == null)
    {
        throw new System.ArgumentException("未找到客户。");
    }
    customers.Remove(oldCustomer);
    customers.Add(customer);
    return WriteToFile();
}
```

### 读取和写入整个文件

那么，为什么要删除旧记录并添加新记录呢？虽然 JSON 是一种非常高效的文本存储和传输机制，但它不是关系型数据库。简单地删除旧记录并用新记录替换，比遍历所有属性并更新记录要高效得多。由于没有自增 ID（或其他任何关系型数据库概念）的概念，我们不会丢失任何东西，只会获得速度上的提升。

类似地，有人可能会问，为什么每次有更改时都要保存整个文件，而不是只更新单个记录？答案基本相同：与每次更改时写入整个文件相比，替换/添加/更改单个记录所需的时间和精力使得每次写入文件成为更快、更不易出错的选择。

如果你的文本文件非常大怎么办？那么我建议考虑更偏向数据库的解决方案，例如本章后面讨论的 SQLite。

最后，我们来看`Load`方法。在这里，我们异步创建文件，如果文件不为`null`，则将文件内容读入字符串。然后，将该字符串反序列化为客户列表，并添加到类的`ObservableCollection<Customer>`中。在完善`Load`方法之前，我们需要添加一个`System.Collections.Generic`的`using`指令，如下所示：

```csharp
using System.Collections.Generic;
```

如果`Load`方法没有标记为`async`，你现在需要这样做。然后将以下代码添加到`Load`方法中：

```csharp
public async Task<IList<Customer>> Load()
{
    var file = await _folder.CreateFileAsync(
        _fileName, CreationCollisionOption.OpenIfExists);
    string fileContents = string.Empty;
    if (file != null)
    {
        fileContents = await FileIO.ReadTextAsync(file);
    }
    IList<Customer> customersFromJSON =
        JsonConvert.DeserializeObject<IList<Customer>>(fileContents)
        ?? new List<Customer>();
    _customers = new ObservableCollection<Customer>(
        customersFromJSON);
    return customers;
}
```

然后，你将 JSON 字符串中的客户反序列化为`IList<Customer>`，并根据该`IList`创建一个`ObservableCollection<Customer>`。现在仓库已经完成，接下来是创建视图。

### 创建视图

我们将创建的视图非常简单。它由四个带标签的文本框组成，用于添加新记录，数据输入区域下方是当前客户列表。这并非获奖级别的 UI，但足以展示本章的概念。UI 的最后一部分是一个包含“保存”和“删除”命令按钮的命令栏。UI 如图 5-3 所示。

![A305665_2_En_5_Fig3_HTML.jpg](img/A305665_2_En_5_Fig3_HTML.jpg)

**图 5-3** 本地数据示例的 UI

打开`MainPage.xaml`，并将以下样式添加到`Page.Resources`部分：

接下来，向`BottomAppBar`添加一个`CommandBar`，并添加“保存”和“删除”按钮：

然后，创建一组用于收集数据的堆栈面板和一个用于显示数据的`ListView`，如下所示：

请注意`ItemsSource`和`SelectedItem`的绑定。

代码隐藏部分很简单。我们首先实例化一个`IDataRepository`并声明`ViewModel`：

```csharp
public sealed partial class MainPage : Page
{
    private IDataRepository data;
    private ViewModel vm;
```

这需要添加`Data`文件夹的命名空间：

```csharp
using LocalFolderSample.Data;
```

在构造函数中，我们创建`ViewModel`，传入仓库，然后调用 VM 的`initialize`方法，最后将 VM 设置为页面的`DataContext`：

```csharp
public MainPage()
{
    this.InitializeComponent();
    data = new FileRepository();
    vm = new ViewModel(data);
    vm.Initialize();
    DataContext = vm;
}
```

剩下的就是实现两个事件处理程序，如下所示：

```csharp
private void cmdSave_Click(object sender, RoutedEventArgs e)
{
    Customer cust = new Customer
    {
        Email = Email.Text,
        FirstName = FirstName.Text,
        LastName = LastName.Text,
        Title = Title.Text
    };
    vm.AddCustomer(cust);
}

private void cmdDelete_Click(object sender, RoutedEventArgs e)
{
    vm?.DeleteCustomer(vm.SelectedItem);
}
```

运行应用程序时，你会看到前面图 5-3 所示的视图。填写一个条目，点击右下角的三个点（或从底部向上滑动）调出应用栏，然后点击“保存”。该条目会立即出现在列表框中。

一旦你保存了至少一条记录，`Customers.json` 文件就会保存在应用程序数据中。你可以在主驱动器（对大多数人来说是 C 盘）的 `AppData` 目录下找到它（见图 5-4）。

![A305665_2_En_5_Fig4_HTML.jpg](img/A305665_2_En_5_Fig4_HTML.jpg)

图 5-4

AppData 中的数据文件

双击该文件即可查看你保存的 JSON 内容：

```json
[{"Id":0,"Email":"john@domain.com","FirstName":"John","LastName":"Doe","Title":"Scientist"}]
```

##### 漫游

要将数据存储从本地存储改为漫游存储，只需修改一行代码。回到`FileRepository.cs`文件中，将`LocalFolder`改为`RoamingFolder`（见图 5-5）。

![A305665_2_En_5_Fig5_HTML.jpg](img/A305665_2_En_5_Fig5_HTML.jpg)

图 5-5

可用的设置选项

瞧！无需任何额外工作，你的应用程序数据现在可以在任何安装了该应用的 Windows 8 计算机上使用。

##### 用户指定位置

本地文件和漫游文件是存储应用程序数据的有效方案，但有时你可能希望将数据写入更常见的位置。在 Windows 10 中，你可以让用户在运行时显式选择一个位置来实现这一点。

## 创建 FileOperations 类

为了创建`FileOperations`类，我们需要对之前编写的程序做一些修改。接口保持不变，但`DataRepository`的实现略有变化，并且我们添加了一个新类来封装文件选择器的使用。

首先，在`DataModel`文件夹中添加一个名为`FileOperations`的新类，并添加三个静态类级变量：

```csharp
public static ApplicationDataContainer settings = ApplicationData.Current.LocalSettings;

private static string mruToken; 

private static string tokenKey = "mruToken";
```

我们需要添加一个方法，在文件不存在时创建它：

```csharp
private static async Task CreateFile(string fileName)

{

    FileSavePicker savePicker = new FileSavePicker();

    savePicker.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;

    savePicker.FileTypeChoices.Clear();

    savePicker.FileTypeChoices.Add("JSON", new List() { ".json" });

    var file = await savePicker.PickSaveFileAsync();

    return SaveMRU(file);

}
```

你需要添加一个`using`指令来包含`Windows.Storage.Pickers`。用户选择文件后，我们希望将该文件保存到`MostRecentlyUsedList`中。此列表会记住用户已授予打开该文件的权限，因此列表中存储的文件在后续加载时是可访问的。实现此功能的代码如下：

```csharp
private static StorageFile SaveMRU(StorageFile file)

{

    if(file != null)

    {

        mruToken = StorageApplicationPermissions.MostRecentlyUsedList.Add(file);

        settings.Values["mruToken"] = mruToken;

        return file;

    }

    else

    {

        return null;

    }

}
```

确保已添加`using: Windows.Storage`。

我们还使用`FileOpenPicker`来支持在`MRUToken`不可用时从计算机加载文件：

```csharp
private static async Task GetFile()

{

    FileOpenPicker openPicker = new FileOpenPicker();

    openPicker.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;

    openPicker.ViewMode = PickerViewMode.List;

    // 筛选以包含文件类型的示例子集。

    openPicker.FileTypeFilter.Clear();

    openPicker.FileTypeFilter.Add(".json");

    // 打开文件选择器。

    var file = await openPicker.PickSingleFileAsync();

    return SaveMRU(file);

}
```

如果`MRUToken`确实存在，我们可以通过以下方式大大简化获取文件的过程：

```csharp
private static async Task GetFileFromMRU()

{

    return

    await StorageApplicationPermissions

    .MostRecentlyUsedList.GetFileAsync(_mruToken);

}
```

最后，我们创建`FileOperations`的入口方法：

```csharp
public static async Task OpenFile(string fileName)

{

    mruToken = settings.Values[tokenKey] != null ? settings.Values[tokenKey].ToString() : null;

    if(mruToken != null)

    {

        return await GetFileFromMRU();

    }

    var file = await GetFile();

    if(file != null)

    {

        return file;

    }

    else

    {

        return await CreateFile(fileName);

    }

}
```

构建好`FileOperations`类后，只需对`FileRepository`类进行少量修改。在`FileRepository`类的顶部，我们需要删除`StorageFolder`的实例化：

```csharp
StorageFolder folder = ApplicationData.Current.RoamingFolder;
```

然后，将`OpenFileAsync`更新为以下内容：

```csharp
private async Task OpenFileAsync()

{

    return await FileOperations.OpenFile(fileName);

}
```

最后，我们更新`Load`方法，删除第一行：

```csharp
var file = await folder.CreateFileAsync(

    fileName, CreationCollisionOption.OpenIfExists);
```

并将其替换为：

```csharp
var file = await FileOperations.OpenFile(fileName);
```

## 为 JSON 文件添加文件关联

要为 JSON 文件添加文件关联，请打开 `Package.appxmanifest` 文件并点击“声明”选项卡。打开可用声明的下拉列表，选择“文件类型关联”，然后点击“添加”，如图 5-6 所示。

![A305665_2_En_5_Fig6_HTML.jpg](img/A305665_2_En_5_Fig6_HTML.jpg)

图 5-6 声明文件类型关联

添加文件类型关联后，你还需要在右侧面板中填写以下字段：

*   **显示名称**：`json` 文件
*   **名称**：`json`
*   **内容类型**：`text/plain`
*   **文件类型**：`.json`
*   **打开是安全的**：已勾选

填写完成的表单如图 5-7 所示。

![A305665_2_En_5_Fig7_HTML.jpg](img/A305665_2_En_5_Fig7_HTML.jpg)

图 5-7 声明

添加文件类型关联声明后，你的应用可以从文件资源管理器加载 `*.json` 文件，如图 5-8 所示。

![A305665_2_En_5_Fig8_HTML.jpg](img/A305665_2_En_5_Fig8_HTML.jpg)

图 5-8 使用应用打开 .json 文件

### SQLite

使用存储库的主要好处之一是我们可以将数据存储替换为 SQLite。我们基于 `IDataRepository` 接口创建一个新的存储库，其余代码基本保持不变。实际上，视图模型保持不变，而 `Customer.cs` 和 `MainPage.Xaml.cs` 只需进行微小的调整。要查看实际效果，请基于空白应用模板创建一个名为 `SQLiteSample` 的新项目。

我们将使用 Entity Framework Core 来实际与 SQLite 数据库进行通信。因此，我们需要下载两个先决条件：`Microsoft.EntityFrameworkCore.Sqlite` 和 `Microsoft.EntityFrameworkCore.Tool`。安装完成后，你可能需要重启 Visual Studio。如果不重启 Visual Studio，在设置迁移时将会遇到问题。

### 创建 SQLite 数据上下文

现在我们已经安装了先决条件，需要创建我们的 `DataContext`。这是我们的仓库，它遵循仓库模式。我们仍将继续使用之前示例中创建的 `IDataRepository<T>`。我们将创建 `CustomerContext` 类，它继承自 `DbContext`。我们还重写了 `OnConfiguring` 事件，以便可以使用 SQLite，并向其传递数据源。在本示例中，我们使用名为 `customer.db` 的文件。参见图 5-9。

```csharp
public class CustomerContext : DbContext
{
    public DbSet<Customer> Customers { get; set; }
    private static readonly string DataSource = "customer.db";
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite($"Data Source={DataSource}");
    }
}
```

我们有一个类型为 `Customer` 的 `DbSet`，命名为 `Customers`。`DbSet` 相当于 SQL 中的表。这段代码的意思是，我们有一个名为 `Customers` 的表。

然而，在这段代码生效之前，我们需要使用以下命名空间：

![A305665_2_En_5_Fig9_HTML.jpg](img/A305665_2_En_5_Fig9_HTML.jpg)

图 5-9 Windows 10 UWP 的 SQLite 引用

```csharp
using Microsoft.EntityFrameworkCore;
```

最后，我们需要安装 `Microsoft.EntityFrameworkCore.Sqlite` NuGet 包。这次，我们不使用控制台，而是选择“工具” ➤ “库包管理器” ➤ “管理解决方案的 NuGet 包”，这会打开 NuGet GUI。在那里，你可以搜索并安装 SQLite，如图 5-10 所示。

![A305665_2_En_5_Fig10_HTML.jpg](img/A305665_2_En_5_Fig10_HTML.jpg)

图 5-10 `Microsoft.EntityFrameworkCore.Sqlite` NuGet 包

与之前的示例一样，创建一个名为 `Data` 的文件夹，并从 `LocalFolder` 示例中添加 `IDataRepository`、`ViewModel` 和 `Customer` 类。由于我们可以利用 SQLite 是一个数据库引擎这一事实，我们需要先通过 NuGet 进行一些设置，以获取依赖项。你需要获取以下包：`Microsoft.EntityFrameworkCore.Sqlite` 和 `Microsoft.EntityFrameworkCore.Tools`，如图 5-11 所示。

![A305665_2_En_5_Fig11_HTML.jpg](img/A305665_2_En_5_Fig11_HTML.jpg)

图 5-11 SQLite 所需的 NuGet 包

安装好依赖项后，你需要创建一个继承自 `DbContext` 的类。将类命名为 `CustomerContext`，并按如下方式实现。

```csharp
public class CustomerContext : DbContext
{
    public DbSet<Customer> Customers { get; set; }
    private static readonly string DataSource = "customer.db";
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite($"Data Source={DataSource}");
    }
}
```

我们继承自 `DbContext`，然后创建一个名为 `Customers` 的公共属性，其类型为 `DbSet<Customer>`。`DbSet` 类让 Entity Framework 知道这是数据库中映射到 `Customer` 类型的一个表，我们接下来将看到 `Customer` 的实现。我们添加一个私有字符串成员来提供数据库名称，并重写 `OnConfiguring` 方法，以确保我们使用 SQLite 而不是其他数据库引擎。这个 `Customer` 类看起来很普通，与之前相比没有实质性的区别。

```csharp
public class Customer
{
    public int Id { get; set; }
    public string Email { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Title { get; set; }
}
```

现在，在 `Data` 目录中创建一个名为 `SQLiteRepository` 的新类，并实现 `IDataRepository` 接口。首先添加对 `Windows.Storage`、`System.Collections.ObjectModel` 和 `System.IO` 的 `using` 指令：

```csharp
using Windows.Storage;
using System.Collections.ObjectModel;
using System.IO;
```

接下来，添加一个类级别的变量，用于指定我们想要存储数据库的位置：

```csharp
private static readonly string dbPath = Path.Combine(ApplicationData.Current.LocalFolder.Path, "app.SQLite");
```

我们还声明了一个 `ObservableCollection<Customer>`，如下所示：

```csharp
private ObservableCollection<Customer> customers;
```

再次，构造函数调用 `Initialize`，但这次 `Initialize` 有实际的工作要做。

```csharp
public SQLiteRepository()
{
    Initialize();
}
```


# Initialize 方法

```csharp
public async void Initialize()
{
    using (var db = new CustomerContext())
    {
        if (!db.Customers.Any())
        {
            db.Database.Migrate();
            db.Customers.Add(new Customer { FirstName = "Phil", LastName = "Japikse" });
            db.Customers.Add(new Customer() { FirstName = "Jon", LastName = "Galloway" });
            db.Customers.Add(new Customer() { FirstName = "Jesse", LastName = "Liberty" });
            db.Customers.Add(new Customer() { FirstName = "Jon", LastName = "Hartwell" });
            db.SaveChanges();
        }
        else
        {
            await Load();
        }
    }
}
```

`Initialize`的第一步是实例化`CustomerContext`的一个实例，它是我们 SQLite 数据库的后端。当然，`using`语句确保我们使用完资源后立即释放它。SQLite 是使用 COM 和其他非托管资源构建的，因此确保所有资源都被释放非常重要。然后我们检查数据库中是否已有任何客户。如果没有客户，我们在`CustomerContext`实例的`Database`属性上调用`Migrate()`。这将创建表，然后我们用硬编码的数据填充它。如果 SQLite 数据库中已有客户数据，我们就像之前一样调用`Load`。

## Load 方法

```csharp
public async Task<ObservableCollection<Customer>> Load()
{
    using (var db = new CustomerContext())
    {
        return new ObservableCollection<Customer>(await db.Customers.ToListAsync());
    }
}
```

`Load`将使用`CustomerContext`类连接到 SQLite 实例，然后进行异步调用，将`Customers`表转换为`List<Customer>`。然后我们用它来填充新的`ObservableCollection<Customer>`，该集合绑定到 UI。

## Add 和 Remove 方法

类似地，`Add`和`Remove`方法分别连接到数据库并插入或删除客户。我们需要确保使用参数`true`调用`SaveChangesAsync`，以确保更改能写回数据库。截至撰写本文时，SQLite 和 Entity Framework 存在一些问题：如果在调用`SaveChangesAsync`时没有为`acceptAllChangesOnSuccess`参数传递`true`，更改将不会持久化到数据库。

```csharp
public Task Add(Customer customer)
{
    using (var db = new CustomerContext())
    {
        db.Customers.Add(customer);
        return db.SaveChangesAsync(true);
    }
}

public Task Remove(Customer customer)
{
    using (var db = new CustomerContext())
    {
        db.Customers.Remove(customer);
        return db.SaveChangesAsync(true);
    }
}
```

## Update 方法

接下来，`Update`方法与之前的情况类似，它会找到客户的原始值，移除旧值并用新值替换。然后对数据库中的客户执行更新。

```csharp
public Task Update(Customer customer)
{
    using (var db = new CustomerContext())
    {
        var existingCustomer = db.Customers.Find(customer);
        existingCustomer = customer;
        db.Customers.Update(existingCustomer);
        return db.SaveChangesAsync(true);
    }
}
```

## UI 集成

最后，我们将上一个示例中`MainPage.xaml`的`Page`指令之后的 XAML 复制到本示例的`MainPage.xaml`中。同样，我们将上一个示例中`MainPage.xaml.cs`中从公共密封分部类开始的所有代码复制并粘贴到本示例的`MainPage.xaml.cs`中。以这种方式复制 XAML 和 C# 代码可以保留文件中的命名空间和`using`指令。然后我们只需要更新一行代码，即实例化`IDataRepository`的地方。更新后的代码行应如下所示：

```csharp
private IDataRepository data = new SQLiteRepository();
```


你可以看到，我们成功地将第一个示例中使用的仓储模式延续到了 SQLite 示例中，这为我们节省了大量的重新思考和重新设计工作。对于在何处以及如何存储用户数据，你有多种选择，但实现起来都不算太难。

## 总结

当你的应用需要在设备本地存储数据时，有多种选项可供选择。简单的数据可以存储在应用程序设置或设备上的文件中。更复杂的数据可以存储在 SQLite 中。列表中明显缺少的一项是 SQL Server。SQL Server 不能在 ARM 设备上运行，也不支持 WinRT。

如果你的应用需要访问 SQL Server，则必须通过服务来实现。在下一章中，我们将探讨如何访问远程数据。

# 6. 应用程序生命周期

在 Windows 7 中，与所有先前版本的 Windows（以及几乎所有其他操作系统）一样，应用程序的生命周期在很大程度上由用户决定。用户启动应用程序，并在完成后关闭它。例外情况是崩溃和其他意外终止。对于 Windows 8.1 现代设计应用，其流程与 Windows 7（甚至 Windows 8.1 桌面应用程序）截然不同。用户可以通过点击（或单击）应用磁贴以常规方式启动应用，但他们也可以通过多种新方法启动应用，包括搜索和共享。他们可以在应用之间切换，完成后通常不会关闭应用，而是直接打开另一个应用。

随着 Windows 8 的发布，操作系统在新版本的每个应用程序的生命周期中扮演了更重要的角色。当一个应用不再拥有焦点时，Windows 8.1 会将其挂起。被挂起的应用不会在后台运行，而是真正处于空闲状态。这意味着完全不占用处理器时间，只有其状态保留在内存中。如果用户随后将该应用带回前台，它将再次获得处理器时间并恢复正常运行。

被挂起的应用也可能被操作系统终止。终止应用最常见的原因是内存压力，尽管还有其他一些方式可能导致终止。用户除了知道自己的应用不在运行中的应用列表中外，并不知道它们已被终止。

Windows 10 通用 Windows 平台（UWP）建立在 Windows 8 的开发成果之上。与 Windows 8 一样，Windows 10 UWP 中操作系统扮演着更重要的角色。操作系统可以挂起或终止应用程序，并在需要资源时执行此操作。然而，随着 Windows 10 版本 1607 的发布，微软重新引入了在后台运行应用的概念。应用可能不会直接进入挂起状态，而是转为在后台运行。与普通的 Win32 应用程序在后台运行相比，Windows 10 UWP 在后台运行的最大区别在于，Windows 10 会限制 Windows 10 UWP 应用程序在后台运行时可以消耗的资源量。

## 三种应用程序状态

应用有三种状态：运行中、已挂起和已终止。正如刚才提到的，操作系统（而非用户）在决定应用程序状态方面起着关键作用。实现这一点有多种原因，但其中最重要的两个原因是：匹配用户使用移动设备的方式，以及节省电池电量和其他资源。

对于移动设备而言，与插电使用的台式机（或笔记本电脑）不同，它们的设计初衷就是移动！电池续航时间是消费者选择移动设备的关键因素。在前台运行多个应用程序会在很短时间内耗尽电池电量。话虽如此，从 Windows 10 版本 1607 开始，应用程序不仅可以在前台运行，还可以在后台运行。在后台运行的应用程序比传统应用程序受到更多限制。它们有内存限制，并且如果系统资源不足，仍然可能被关闭。

平板电脑已经问世足够长的时间，其典型使用模式已广为人知。当用户设备屏幕上有一个应用时，它就是用户关注的焦点。当一个应用被移到后台时，它就被“眼不见，心不烦”了。

### 运行中

如果你的用户能在其设备上看到你的应用，那么它就在运行中。运行中的应用可以获得处理器时间、内存、访问设备硬件的权限以及所有其他预期资源。

### 已挂起

当用户将应用移到后台（使其从视图中消失）时，应用将进入已挂起状态。当应用进入后台时，它有五秒钟的时间来保存其状态。一旦应用进入后台，它就与操作系统完全隔离。应用内存中的任何内容都将保留在那里，但它无法访问处理器线程或任何其他资源。因此，作为开发人员，你必须将挂起事件视为你的应用即将被终止。

缺乏资源利用可以最大限度地减少不在前台的应用的功耗，有助于延长设备的电池寿命。它还有助于保持前台应用更加响应迅速，因为系统资源专用于前台应用（这些应用对用户可见）。

通过在内存中保留应用的状态，用户可以通过将应用重新调回视图来近乎即时地切换回该应用，这给人一种它一直在后台运行的错觉。

### 已终止

如前所述，当某些条件存在时，操作系统可以终止应用，最常见的是内存压力。由于应用无法访问任何系统资源（除了它进入挂起状态时正在使用的内存），因此终止发生时不会发出任何通知。

虽然操作系统在决定终止哪些应用时肯定遵循某种算法，但作为开发人员，你无法获得这些信息，并且你必须假设你的应用一旦被挂起就会被终止。如果你没有保存应用的数据和状态（包括会话和导航），这些信息将会丢失。下次用户启动你的应用时，它看起来就像崩溃了一样。实际上，如果你的应用没有在挂起时保存其状态，那么它确实崩溃了。

## 状态转换

应用状态转换可能由用户或操作系统操作触发。如图 6-1 所示，有六种操作可以影响应用的状态：启动、激活、挂起、恢复、终止和杀死。

![A305665_2_En_6_Fig1_HTML.jpg](img/A305665_2_En_6_Fig1_HTML.jpg)

**图 6-1** 状态转换

### 启动

启动应用是一个用户驱动的操作。它发生在用户点击应用以加载它时。这会将应用置于运行中状态。

### 激活

应用进入运行中状态的另一种方式是激活。激活通过操作系统发生。激活的一些示例包括搜索和共享超级按钮以及通知。

在激活期间，传递给 `OnLaunched` 事件的参数提供了有关先前执行状态的信息。这使你能够确定应用是如何转换到未运行状态的。如果先前的执行状态是已终止，你需要恢复在挂起过程中保存的状态。

### 挂起

当应用不再位于前台时，操作系统将挂起该应用。

### 恢复

## 应用程序生命周期管理

### 当挂起的应用返回前台时

当挂起的应用返回前台时，应用会恢复运行。由于挂起的应用会保持状态，因此无需在代码中执行任何操作即可提供预期的用户体验。

### 终止

操作系统可能因多种原因终止你的应用，包括内存压力导致需要关闭你的应用以允许其他应用运行、应用启动时间过长，或应用挂起时间过长。

### 结束进程

只有当应用被结束时，它才会直接从运行状态变为未运行状态（跳过挂起状态）。应用可能因以下任一情况被结束：

*   用户从屏幕顶部向下滑动（或按下 `Alt-F4`）
*   用户注销、关机或重启计算机
*   用户在任务管理器中结束进程
*   应用冻结、挂起时间超过五秒，或启动时间超过 15 秒
*   调用了应用退出

如果用户执行关闭手势（从屏幕顶部向下滑动），应用会在被结束前挂起 10 秒。这可以在应用被意外关闭时提供更好的用户体验。用户可以立即重新启动应用，并保持相同的状态。

### 管理生命周期

对于本章的示例代码，我们从空白应用模板开始。首先，通过选择“文件”➤“新建项目”➤“Visual C#”➤“Windows 通用”➤“空白应用 (XAML)”，并将项目名称设置为 `LifeCycle`，创建一个新的空白应用项目，如图 6-2 所示。

![A305665_2_En_6_Fig2_HTML.jpg](img/A305665_2_En_6_Fig2_HTML.jpg)

**图 6-2** 创建 `LifeCycle` 项目

## 构建示例应用

为了演示保存和恢复数据及状态，我们需要一个包含数据且具有多个页面的简单应用，以证明我们可以恢复数据和导航。主页面（如图 6-3 所示）包含一个需要完成的任务列表。点击“添加”按钮或选择一个项目并点击“编辑”会将用户带到详细信息页面（如图 6-4 所示），该页面允许用户添加或编辑列表值。这个应用故意设计得非常简单，因为主要目标是展示如何保存和恢复状态及应用数据。

![A305665_2_En_6_Fig4_HTML.jpg](img/A305665_2_En_6_Fig4_HTML.jpg)

**图 6-4** 项目追踪器应用的详细信息页面

![A305665_2_En_6_Fig3_HTML.jpg](img/A305665_2_En_6_Fig3_HTML.jpg)

**图 6-3** 项目追踪器应用的主页面

### 添加导航参数类

当从一个页面导航到另一个页面时，任何对象都可以作为参数传递给新页面。在我们的示例应用中，需要一个自定义对象来将两个值从详细信息页面传回主页面。

为此，向项目中添加一个名为 `NavigationParameter.cs` 的新类。在该类中，输入以下代码：

```csharp
public class NavigationParameter
{
    public string OriginalItem { get; set; }
    public string UpdatedItem { get; set; }
}
```

### 创建详细信息页面

详细信息页面允许用户添加或编辑任务。右键单击项目，添加一个名为`Details.xaml`的空白页面，并完成以下步骤：

1.  打开`Details.xaml`，在结束的`</Grid>`标签之前添加以下标记：

```xml
<StackPanel>
    <TextBox x:Name="ItemTitle" Header="Item Title" />
    <Button x:Name="Submit" Content="Save" Click="Submit_Click" />
</StackPanel>
```

2.  在`Details.xaml.cs`中添加`Submit_Click`方法的存根：

```csharp
public void Submit_Click(object sender, RoutedEventArgs e)
{
    var param = new NavigationParameter
    {
        OriginalItem = this.OriginalItem,
        UpdatedItem = ItemTitle.Text
    };
    this.Frame.Navigate(typeof(MainPage), param);
}
```

3.  添加一个变量来保存用户编辑现有列表项时的原始值。在构造函数之前添加此代码：

```csharp
private string OriginalItem = string.Empty;
```

4.  在`Details.xaml.cs`中添加以下方法来处理参数数据（如果有的话）：

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    if(e.Parameter != null)
    {
        string param = e.Parameter as string;
        if(!string.IsNullOrEmpty(param))
        {
            OriginalItem = param;
            ItemTitle.Text = param;
        }
        else
        {
            ItemTitle.Text = "Add a new item...";
        }
    }
}
```

### 创建主页面

主页面包含两个按钮和一个`ListView`控件，它将作为一个简单的项目追踪器/待办事项应用。打开`MainPage.xaml`并完成以下步骤：

1.  从之前创建的项目中打开`MainPage.xaml`。在结束的`</Grid>`标签之前添加以下XAML：

```xml
<StackPanel>
    <ListView x:Name="ItemsList" />
    <Button x:Name="Add" Content="Add" Click="Add_Click" />
    <Button x:Name="Edit" Content="Edit" Click="Edit_Click" />
</StackPanel>
```

2.  打开`MainPage.xaml.cs`并添加两个按钮的点击方法处理程序以及以下代码：

```csharp
public void Edit_Click(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(Details), ItemsList.SelectedValue);
}
public void Add_Click(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(Details), string.Empty);
}
```

3.  通过将以下代码复制到类顶部构造函数之前，向`ListView`添加初始数据：

```csharp
string[] _defaultItems = {"Go shopping","Motorcycle maintenance","Build underground lair"};
string[] _items;
```

4.  在文件顶部添加`Windows.Storage`的`using`指令：

```csharp
using Windows.Storage;
```

5.  添加一个应用程序数据容器来保存应用程序数据：

```csharp
private ApplicationDataContainer _settings = ApplicationData.Current.RoamingSettings;
```

### 处理添加/编辑列表项

每当导航到某个页面时，都会执行`OnNavigatedTo`方法。以下代码首先检查应用程序数据容器的漫游设置中是否有已添加到`OnNavigatedTo`方法的项目，然后检查是否传入了导航参数。如果是，则相应地更新列表，将应用数据保存在应用程序数据容器中，并将`ListView`的`ItemsSource`属性设置为项目集合。在`MainPage.xaml.cs`文件中，添加此代码：

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    _items = _settings.Values["StoredItems"] as string[] ?? _defaultItems;
    var param = e.Parameter as NavigationParameter;
    if(param != null && !string.IsNullOrEmpty(param.UpdatedItem))
    {
        List<string> items = new List<string>();
        if(!string.IsNullOrEmpty(param.OriginalItem))
        {
            items.Remove(param.OriginalItem);
        }
        items.Add(param.UpdatedItem);
        _settings.Values["StoredItems"] = items.ToArray();
    }
    ItemsList.ItemsSource = items;
}
```

### 响应应用挂起

如前所述，操作系统会在应用挂起时通知应用，但在应用被结束或终止时不会通知。在Windows 10版本1607发布之前，你会在`OnSuspending`事件中处理状态的保存。随着版本1607的发布，增加了在后台运行和在前台运行的功能。自Windows 10版本1067起，任何状态保存都应在`EnteredBackgroundEvent`中进行。有关将应用数据保存到本地或漫游设置的更多信息，请参阅第6章。

#### OnSuspending 事件

如果你使用的是提供的模板之一，应用挂起事件在`App.xaml.cs`中已经有一个名为`OnSuspending`的处理程序。默认版本包含如下所示的三行代码：

```csharp
private void OnSuspending(object sender, SuspendingEventArgs e)
{
    var deferral = e.SuspendingOperation.GetDeferral();
    //TODO: 保存应用程序状态并停止任何后台活动
    deferral.Complete();
}
```

`GetDeferral`的调用返回一个`SuspendingDeferral`类型的对象，它只有一个方法：`Complete`。如果你正在使用异步方法，你需要将你的工作夹在这两个调用之间。如“使用异步方法”部分所述，`SuspensionManager`的调用是异步调用。使用异步时，`OnSuspending`方法会一直运行，直到你调用`Complete`或分配的 5 秒时间耗尽，以先到者为准。如果你运行的是 Windows 10 1067 版本之前的版本，你需要在此处处理保存数据。

## `EnteredBackground`事件

在 Windows 10 1607 版本中，状态保存应全部在`EnteredBackground`事件中完成。此事件表示应用程序现在在后台运行，而不是在前台。不过，我们还需要经历额外的步骤。当应用程序进入“在后台运行”状态时，该应用程序可用的内存量会减少。因此，我们也需要手动处理内存使用事件。

为了跟踪我们的应用程序是否在后台运行，我们需要创建一个`bool`成员，如下所示：

```csharp
private bool isInBackground;
```

然后，我们需要附加到以下事件：`EnteredBackground`、`LeavingBackground`、`AppMemoryUsageLimitChanging`和`AppMemoryUsageIncreased`。我们在`App.xaml.cs`中`App`类的构造函数中执行此操作。我们还将`isInBackground`变量初始化为`false`，以指示我们当前不在后台运行。

```csharp
public App()
{
    this.InitializeComponent();
    this.Suspending += OnSuspending;
    this.EnteredBackground += OnEnteredBackground;
    this.LeavingBackground += OnLeavingBackground;
    Windows.System.MemoryManager.AppMemoryUsageLimitChanging += MemoryManager_AppMemoryUsageLimitChanging;
    Windows.System.MemoryManager.AppMemoryUsageIncreased += MemoryManager_AppMemoryUsageIncreased;
    isInBackground = false;
}
```

由于此示例中没有任何重型对象，`OnEnteredBackground`和`OnLeavingBackground`相当简洁：

```csharp
private void OnEnteredBackground(object sender, EnteredBackgroundEventArgs e)
{
    isInBackground = true;
}
```

首先，是`OnEnteredBackground`事件处理程序。如前所述，我们的应用程序中没有很多对象，因此没有太多需要保存的内容（我们已经在编辑时进行了保存）。我们只需要通过将`isInBackground`设置为`true`来确保我们的应用程序知道我们正在进入“在后台运行”状态。

当我们的应用程序在后台运行时，我们必须确保它不会使用超过允许范围的资源。我们通过`AppMemoryUsageLimitChanging`和`AppMemoryUsageIncreased`事件来实现这一点。每当我们的应用程序允许消耗的内存量发生变化时，`AppMemoryUsageLimitChanging`事件就会触发。这通常发生在应用程序首次在后台运行时，以及应用程序再次转换到前台运行时。我们只关心内存限制降低的情况，因为这意味着我们可能需要采取行动。以下代码显示了`App.xaml.cs`中`AppMemoryUsageIncreased`和`AppMemoryUsageLimitChanging`事件的实现。

```csharp
private void MemoryManager_AppMemoryUsageIncreased(object sender, object e)
{
    var memUsage = Windows.System.MemoryManager.AppMemoryUsageLevel;
    if (memUsage == Windows.System.AppMemoryUsageLevel.OverLimit
        || memUsage == Windows.System.AppMemoryUsageLevel.High)
    {
        FreeMemory(Windows.System.MemoryManager.AppMemoryUsageLimit);
    }
}

private void MemoryManager_AppMemoryUsageLimitChanging(object sender, Windows.System.AppMemoryUsageLimitChangingEventArgs e)
{
    if (Windows.System.MemoryManager.AppMemoryUsage >= e.NewLimit)
    {
        FreeMemory(e.NewLimit);
    }
}
```

当内存使用量增加时，我们想要检查当前的使用级别，然后确定它是否超过限制或处于高位。如果属于这两种情况之一，我们需要采取行动。而当使用限制发生变化时，我们只需要检查我们的使用量是否超过了新的内存限制。如果是，那么我们必须确保尽我们所能释放内存，使用`FreeMemory`方法。

```csharp
private void FreeMemory(ulong size)
{
    if (isInBackground && Window.Current.Content != null)
    {
        Window.Current.Content = null;
    }
    GC.Collect();
}
```

`FreeMemory`方法确定我们是否在后台运行以及当前 UI 是否为`null`。如果我们在后台运行并且尚未释放 UI，那么我们可以通过释放 UI 元素轻松利用可以获得的额外空间。我们将当前 UI 内容设置为`null`，然后调用垃圾回收器。如果我们有知道不再需要的更大对象，我们也可以在此实例中清理它们。

当应用程序开始再次在前台运行时，会触发`LeavingBackground`事件。在这里，我们将成员变量`isInBackground`设置为`false`，以指示我们不再在后台运行，然后确定当前 UI 是否为`null`。请记住，我们有可能在`FreeMemory`方法中释放了 UI 元素。因此，如果需要确保不引用`null`对象，我们调用`CreateRootFrame`。

```csharp
private void OnLeavingBackground(object sender, LeavingBackgroundEventArgs e)
{
    isInBackground = false;
    if (Window.Current.Content == null)
    {
        CreateRootFrame(ApplicationExecutionState.Running, string.Empty);
    }
}
```

`CreateRootFrame`方法取自`OnLaunched`方法的一部分，并创建新的 UI，赋予其默认外观。

```csharp
private void CreateRootFrame(ApplicationExecutionState previousState, object arguments)
{
    Frame rootFrame = Window.Current.Content as Frame;
    // Do not repeat app initialization when the Window already has content,
    // just ensure that the window is active
    if (rootFrame == null)
    {
        // Create a Frame to act as the navigation context and navigate to the first page
        rootFrame = new Frame();
        rootFrame.NavigationFailed += OnNavigationFailed;
        if (previousState == ApplicationExecutionState.Terminated)
        {
            //TODO: Load state from previously suspended application
        }
        // Place the frame in the current Window
        Window.Current.Content = rootFrame;
    }
}
```

## 响应应用程序激活

当应用程序被激活时，会引发`OnLaunched`事件。我们在注册应用程序的根框架时已经使用过它。此方法也是恢复应用程序会话的地方。

### 确定先前的应用程序状态

`OnLaunched`事件的自定义事件参数（`LaunchActivatedEventArgs`）包含一个`PreviousExecutionState`属性，其类型为`ApplicationExecutionState`。`ApplicationExecutionState`枚举包含代表应用程序在激活之前可能处于的五种状态的值：

*   `NotRunning`
*   `Running`
*   `Suspended`
*   `Terminated`
*   `ClosedByUser`

### 测试恢复导航状态

Visual Studio 使得测试终止和激活变得非常容易。在应用程序运行时，找到“挂起”菜单。它会根据自定义设置而有所不同，但默认位置是第三行工具栏的左侧。（如果未显示，您可以通过选择“视图”➤“工具栏”➤“调试位置”来启用该工具栏。）“挂起”菜单为您提供挂起、恢复或挂起并关闭正在调试的应用程序的选项。此菜单如图 6-5 所示。

![A305665_2_En_6_Fig5_HTML.jpg](img/A305665_2_En_6_Fig5_HTML.jpg)

图 6-5 Visual Studio 中的挂起选项

按照以下步骤运行测试：

1.  运行应用程序。
2.  在主页面点击“添加”以导航到详细信息页面。
3.  返回 Visual Studio，在 `Suspend` 菜单上，单击 `Suspend and Shutdown`。当应用完成终止后，Visual Studio 的菜单栏将恢复到非运行状态。
4.  再次运行该应用，应用将加载并以 `Details Page` 作为当前页面。

## 测试恢复会话信息

要测试应用状态信息的恢复，请使用与测试导航信息恢复相同的过程：

1.  运行应用。
2.  选择列表中的某一项。
3.  返回 Visual Studio，在 `Suspend` 菜单上，单击 `Suspend and Shutdown`。当应用完成终止后，Visual Studio 的菜单栏将恢复到非运行状态。
4.  再次运行该应用，应用将加载到 `Main Page`，并且之前选择的项目会再次被选中。
5.  在 `Main Page` 上单击 `Edit` 以导航到 `Details Page`。文本框将填入所选项目。对文本框进行编辑。
6.  返回 Visual Studio 并重复步骤 4——单击 `Suspend and Shutdown`。当应用完成终止后，Visual Studio 的菜单栏将恢复到非运行状态。
7.  再次运行该应用，应用将加载到 `Details Page`，并且文本框将恢复到之前的值。

## 总结

由于 Windows 10 UWP 应用可以在许多具有不同硬件配置的设备上运行，因此应用生命周期已得到更新，以确保应用程序仍可在后台运行，但不会过度消耗资源。其中一种机制用于防止后台应用在用户未主动交互时窃取宝贵的资源。当应用在屏幕上不可见时，它可能会进入挂起状态或在后台运行。在挂起期间，您的应用无法访问任何处理器周期。在后台运行时，应用允许消耗的资源量会受到严格限制。如果系统资源变得过低，Windows 将终止您的应用。

您的应用优雅地处理应用终止非常重要。如果您的应用在终止后不恢复会话数据和状态，那么用户会（合理地）认为应用崩溃了并且不稳定。通过在应用挂起时保存会话数据和状态（并在应用终止后重新启动时恢复它们），用户体验将是无缝的，用户不会有任何担忧的理由。

## 索引

### A

#### 应用程序生命周期

##### 激活

`ApplicationExecutionState`

恢复导航状态

恢复会话信息

状态转换

激活

终止

启动

恢复

挂起

终止

挂起

`EnteredBackground` 事件

`OnSuspending` 事件

`SuspensionManager`

`Blank App`

`Details Page` 创建

`Item Tracker` 应用

`Main Page` 创建

导航参数类

`OnNavigatedTo` 方法

`Windows 10`

运行

挂起状态

终止应用

### B

#### 绑定

##### 集合

数组

数据绑定的 `ListView`

`IEnumerable<Person>`

`INotifyCollectionChanged`

`ListView` 创建

`Person` 类

`DataContext`

`DataConverter`

布尔值

`ConvertBack`

`IValueConverter`

方法

`Num` 属性

`Person` 类

元素

接受/继续按钮

复选框按钮

XAML

错误

`FallbackValue`

`LastName` 属性

`TargetNullValue`

`INotifyPropertyChanged`

`EventArg`

`Person` 类

文本块

UI

模式

`OneTime`

`OneWay`

`TwoWay`

`Person` 类创建

语句

文本块属性

`UpdateSourceTrigger`

用户界面

XAML

`Border` 控件

### C

#### 控件

`CheckBox`

`ComboBox`

`DatePickers` 和 `TimePickers`

事件处理程序

浮出控件

基础

定义

菜单

标题和水印

`HyperLinkButton`

`Image` 控件

`ListBox`

`ListView`

`PasswordBox`

`ProgressBar` 控件

`RadioButton`

`Slider` 控件

拼写检查

`StackPanel`

`Stretch` 属性

`TextBlock` 和 `TextBox`

`TextBox` 实例

切换按钮

`ToggleSwitch`

工具提示

`Controls5a`

CRUD 操作

### D, E, F

#### 数据绑定语句

数据绑定的 `ListView`

`DataContext`

#### 依赖属性

`Callback` 方法

数据隐藏

`DependencyObject`

输入

`Register` 方法

分布式版本控制系统 (DVCS)

### G

##### Git

提交更改

DVCS

函数

适用于 Windows 的 GitHub

选择 Microsoft Git 提供程序

###### 远程仓库

###### 仓库设置

##### 源代码管理系统

###### TFS

##### TFVC

##### 图形用户界面（GUI）

### H

#### 页眉和水印控件

### I

#### 图像控件

### J, K

#### JavaScript 对象表示法（JSON）

#### Json.NET 包

### L

#### ListBox 控件

#### ListView 控件

#### 本地数据

##### 应用程序数据

##### 数据文件

##### 数据存储

# 魔幻字符串

##### MainPage.xaml.cs 文件

###### Remove 方法

##### 设置容器

##### 存储、读取和删除

##### 文件仓库

###### Add 方法

##### 创建

###### FileRepository 类

###### Initialize 方法

###### Load 方法

###### OpenFileAsync 方法

###### Remove 方法

###### System.Collections.ObjectModel 和 Windows.Storage

##### Update 方法

###### 实现事件处理程序

##### JSON

##### 层

###### 创建仓库接口

###### DataModel

###### ViewModel 创建

###### SeeViewModel

##### 本地、漫游和临时数据容器

##### 漫游

##### 保存和删除命令按钮

#### SQLite

##### Add 和 Remove 方法

###### 优势

##### COM 和非托管资源

##### 数据库引擎

# SqLite NuGet 包

##### Update 方法

##### Windows.Storage 和 System.Collections.ObjectModel

##### XAML 和 C# 代码

##### 堆栈面板

##### 用户界面

##### 用户指定位置

###### FileOperations 类

###### 文件关联、JSON 文件

#### ViewModel

### M

#### MainPage.xaml 文件

##### Microsoft Store

#### 模型-视图-视图模型（MVVM）

##### 应用测试

##### 创建

##### 客户模型

##### 添加客户属性

##### INotifyPropertyChanged

##### DataContext

##### 指南

##### 模式

##### 视图创建

### N

##### NuGet

###### 命令行安装

###### GUI

###### Json.NET 安装

###### 包源

### O

#### OnNavigatedTo 方法

### P, Q

#### Package.appxmanifest 文件

##### 应用程序选项卡

##### 功能选项卡

##### 内容 URI 选项卡

##### 声明选项卡

##### 打包选项卡

##### 视觉资产选项卡

##### 内边距

#### 面板

##### Border 控件

##### Canvas 控件

##### 打开 MainPage.xaml

##### 矩形和椭圆

##### Visual Studio

##### XAML 代码

#### ZIndex

##### 旗帜设计

##### Grid 控件

##### 四值边距

##### 水平对齐

##### 外边距

##### 内边距

##### 双值边距

##### 行和列

##### 单值边距

##### 垂直对齐

##### RelativePanel 控件

#### StackPanel 控件

#### PasswordBox 控件

#### 普通旧 CLR 对象（POCO）

#### ProgressBar 控件

### R

#### RadioButton 控件

#### RelayCommand 类

### S

#### Slider 控件

#### 源代码管理（SCM）系统

#### 拼写检查

#### SQLite

##### Add 和 Remove 方法

###### 优势

##### COM 和非托管资源

##### 数据库引擎

# SqLite NuGet 包

##### Update 方法

##### Windows.Storage 和 System.Collections.ObjectModel

##### XAML 和 C# 代码

#### StackPanel 控件

### T, U

#### Team Foundation Server (TFS)

#### Team Foundation 版本控制 (TFVC)

#### TextBlock 和 TextBox 控件

#### 主题

#### TimePicker 和 DatePicker 控件

#### ToggleSwitch 控件

#### 工具提示控件

### V

#### ViewModel

##### 异步方法

##### CRUD 操作

##### customers 属性

##### 实现 INotifyPropertyChanged

##### MainPageViewModel 类

##### SelectedItem 属性

##### System.Collections.ObjectModel

##### Visual Studio 2017

##### Blend for

###### 资产选项卡

###### 优势

###### 数据选项卡

###### MainPage.xaml

###### 对象和时间线

###### 页面设计器、标记和代码

###### 项目选项卡

###### 属性选项卡

###### 资源选项卡

###### 状态选项卡

##### 版本

##### Community 版

##### MSDN

##### 模拟器

##### Windows 10 应用创建

###### App.xaml 文件

###### 基本页面文件

###### 使用 FrameRateCounter 调试

###### 新建项目

###### 运行工具栏实用工具

###### 模拟器控件

###### 解决方案资源管理器文件

### W, X, Y

#### Windows 10 应用程序

##### 创建

###### App1_TemporaryKey.pfx

###### App.xaml 文件

###### 资产

###### MainPage.xaml

###### Package.appxmanifest

###### 参见 Package.appxmanifest 文件

###### 属性

###### 标准引用节点

###### 文件夹和文件

##### Git

###### 提交更改

###### 函数

###### GitHub for Windows

###### 选择 Microsoft Git 提供程序

###### 远程仓库

###### 仓库设置

###### SCM 系统

###### TFS

##### Microsoft 设计

###### 云漫游

###### 连接且活跃

###### 契约

###### 快速流畅

###### 完美缩放

###### 磁贴

###### UX 指南

##### Microsoft Store

##### MVVM

###### 参见 模型-视图-视图模型 (MVVM)

##### 导航

###### 返回按钮

###### 框架创建

###### MainPage

###### NavigatedTo 事件处理程序

###### 新建页面创建

###### UI 创建

##### NuGet

###### 命令行安装

###### GUI

###### Json.NET 安装

###### 包源

##### 目标和最低版本

##### Visual Studio 2017

###### 参见 Visual Studio 2017

##### Windows Presentation Foundation (WPF)

### Z

#### ZIndex