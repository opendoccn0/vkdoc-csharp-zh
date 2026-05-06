# MainWindowViewModel.cs

将`MainWindowViewModel.cs`放入该文件夹。添加以下命名空间并将类设为`public`：

```csharp
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Windows.Input;
using WpfViewModel.Cmds;
using WpfViewModel.Models;
```

> **注意**：一种流行的约定是根据视图模型所支持的窗口来命名视图模型。我通常遵循这一约定，并将在本章中这样做。然而，与任何模式或约定一样，这不是一条规则，你会在这方面发现各种不同的观点。

## 移动`MainWindow.xaml.cs`中的代码

几乎所有来自代码隐藏文件的代码都将被移动到视图模型中。最后，只会剩下几行代码，包括对`InitializeComponent()`的调用以及将窗口的数据上下文设置为视图模型的代码。

创建一个类型为`IList<Car>`的公共属性，命名为`Cars`，如下所示：

```csharp
public IList<Car> Cars { get; } =
    new ObservableCollection<Car>();
```

创建一个默认构造函数，并将所有创建`Car`的代码从`MainWindow.xaml.cs`文件中移过来，同时更新列表变量名。你也可以从`MainWindow.xaml.cs`中删除`_cars`变量。以下是视图模型的构造函数：

```csharp
public MainWindowViewModel()
{
    Cars.Add(
        new Car { Id = 1, Color = "Blue", Make = "Chevy", PetName = "Kit", IsChanged = false });
    Cars.Add(
        new Car { Id = 2, Color = "Red", Make = "Ford", PetName = "Red Rider", IsChanged = false });
}
```

接下来，将所有与命令相关的代码从窗口代码隐藏文件移动到视图模型中，并将`_cars`变量引用更新为`Cars`。以下是更改后的代码：

```csharp
// 为简洁起见，省略其余部分
private void DeleteCar(Car car)
{
    Cars.Remove(car);
}
```

## 更新`MainWindow`代码和标记

大部分代码已从`MainWindow.xaml.cs`文件中移除。删除为组合框分配`ItemsSource`的行，只保留对`InitializeComponent`的调用。现在它应该如下所示：

```csharp
public MainWindow()
{
    InitializeComponent();
}
```

在文件顶部添加以下`using`语句：

```csharp
using WpfViewModel.ViewModels;
```

接下来，创建一个强类型属性来保存视图模型的实例：

```csharp
public MainWindowViewModel ViewModel { get; set; }
    = new MainWindowViewModel();
```

最后，在 XAML 中为窗口声明添加`DataContext`属性：

```xml
DataContext="{Binding ViewModel, RelativeSource={RelativeSource Self}}"
```

## 更新控件标记

现在窗口的`DataContext`已设置为视图模型，需要更新控件的 XAML 绑定。从组合框开始，通过添加`ItemsSource`来更新标记：

```xml
<ComboBox Name="cboCars" Grid.Column="1" DisplayMemberPath="PetName" 
          ItemsSource="{Binding Cars}" />
```

这样做是可行的，因为窗口的数据上下文是`MainWindowViewModel`，而`Cars`是视图模型上的一个公共属性。回想一下，绑定会沿着元素树向上查找，直到找到数据上下文。

接下来，你需要更新`Button`控件的绑定。这很简单；由于绑定已经设置为窗口级别，你只需更新绑定语句，使其以`DataContext`属性开头，如下所示：

```xml
<Button x:Name="btnAddCar" Content="Add Car" Margin="5,0,5,0" Padding="4, 2"
        Command="{Binding Path=DataContext.AddCarCmd,
                  RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
        CommandParameter="{Binding ElementName=cboCars, Path=ItemsSource}"/>

<Button x:Name="btnDeleteCar" Content="Delete Car" Margin="5,0,5,0" Padding="4, 2"
        Command="{Binding Path=DataContext.DeleteCarCmd,
                  RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
        CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}" />

<Button x:Name="btnChangeColor" Content="Change Color" Margin="5,0,5,0" Padding="4, 2"
        Command="{Binding Path=DataContext.ChangeColorCmd,
                  RelativeSource={RelativeSource Mode=FindAncestor, AncestorType={x:Type Window}}}"
```



