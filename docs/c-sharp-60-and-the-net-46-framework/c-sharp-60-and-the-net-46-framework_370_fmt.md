# 构建和使用自定义类库

为了开始探索 .NET 类库的世界，你首先将创建一个包含少量公共类型的 `*.dll` 程序集（名为 `CarLibrary`）。要使用 Visual Studio 构建代码库，请通过“文件”![image](img/image01665.jpeg)“新建项目”菜单选项选择“类库”项目工作区（参见图 14-2）。

![9781484213339_Fig14-02.jpg](img/image01736.jpeg)

图 14-2. 创建 C# 类库

## 定义抽象基类 Car

你的汽车库设计从一个名为 `Car` 的抽象基类开始，该类通过自动属性语法定义了各种状态数据。这个类还有一个名为 `TurboBoost()` 的抽象方法，该方法使用一个自定义枚举 (`EngineState`) 来表示汽车发动机的当前状态，如下所示：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace CarLibrary
{
  // 表示发动机的状态。
  public enum EngineState
  { engineAlive, engineDead }

  // 层次结构中的抽象基类。
  public abstract class Car
  {
    public string PetName {get; set;}
    public int CurrentSpeed {get; set;}
    public int MaxSpeed {get; set;}

    protected EngineState egnState = EngineState.engineAlive;
    public EngineState EngineState
    {
      get { return egnState; }
    }
    public abstract void TurboBoost();

    public Car(){}
    public Car(string name, int maxSp, int currSp)
    {
      PetName = name; MaxSpeed = maxSp; CurrentSpeed = currSp;
    }
  }
}
```

## 实现派生类 MiniVan 和 SportsCar

现在假设你有两个直接继承自 `Car` 类型的类，名为 `MiniVan` 和 `SportsCar`。每个类都通过 Windows 窗体消息框显示适当的消息来重写抽象的 `TurboBoost()` 方法。在你的项目中插入一个新的 C# 类文件，命名为 `DerivedCars.cs`，其中包含以下代码：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

// 继续阅读！在引用 .NET 库之前，此代码无法编译。
using System.Windows.Forms;

namespace CarLibrary
{
  public class SportsCar : Car
  {
    public SportsCar(){ }
    public SportsCar(string name, int maxSp, int currSp)
      : base (name, maxSp, currSp){ }

    public override void TurboBoost()
    {
      MessageBox.Show("冲撞速度！", "越快越好...");
    }
  }

  public class MiniVan : Car
  {
    public MiniVan() { }
    public MiniVan(string name, int maxSp, int currSp)
        : base(name, maxSp, currSp) { }

    public override void TurboBoost()
    {
        // 小型货车涡轮增压性能较差！
        egnState = EngineState.engineDead;
        MessageBox.Show("哎呀！", "你的发动机缸体爆炸了！");
    }
  }
}
```

请注意每个子类如何使用 Windows 窗体的 `MessageBox` 类实现 `TurboBoost()`，该类定义在 `System.Windows.Forms.dll` 程序集中。为了让你的程序集能够使用这个外部程序集中定义的类型，`CarLibrary` 项目必须通过“添加引用”对话框（参见图 14-3）添加对该程序集的引用，你可以通过 Visual Studio 项目 ![image](img/image01665.jpeg) 添加引用菜单选项访问该对话框。

![9781484213339_Fig14-03.jpg](img/image01737.jpeg)

图 14-3. 使用“添加引用”对话框引用外部 .NET 程序集

*非常*重要的是要理解，“添加引用”对话框的“框架”区域中显示的程序集并不代表你机器上的所有程序集。“添加引用”对话框*不会*显示你的自定义库，也*不会*显示位于 GAC 中的所有库（本章后面会详细介绍）。相反，此对话框只是列出了 Visual Studio 预先编程好要显示的一组常见程序集。当你构建的应用程序需要使用“添加引用”对话框中未列出的程序集时，你需要单击“浏览”节点，手动导航到相关的 `*.dll` 或 `*.exe` 文件。

![Image](img/image01664.jpeg) **注意** 请注意，“添加引用”对话框的“最近”部分会保留先前引用过的程序集的运行列表。这很方便，因为许多 .NET 项目倾向于使用相同的核心外部库集。