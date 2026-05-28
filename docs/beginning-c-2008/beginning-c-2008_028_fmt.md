# 代码注释与解决方案导航

## 单行注释与多行注释

在编写代码时，留下简单的注释总是值得的，因为这有助于理清应用程序的逻辑。但如果你想留下更长的注释——比如几行长的详细注释来描述整个类——该怎么办？在这种情况下，你应该使用多行注释的语法：

```
/* Here's the first line of a multiline comment.
 * Here's the second line.
 * Here's the third line.
 */
```

如你所见，在多行注释中，`/*` 开始注释，`*/` 结束注释；两者之间的任何内容都会被编译器忽略。请注意，第二行和第三行前面的星号是 Visual C# Express 添加的额外装饰，并非多行注释的必要组成部分。（换句话说，你不需要自己添加星号，当然如果你想加也可以。但你必须确保包含结束的 `*/` 符号。）让我们为 Windows 应用程序编写一个多行注释：

```
namespace Example1
{
    /* This is the example simple form for Chapter 1,
     * which displays text when the user clicks the button.
     * It is a first look at event-driven programming.
     */
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // When the user clicks the button, we
        // display text in the text box
        private void button1_Click(object sender, EventArgs e)
        {
            textBox1.Text = "hello, world";
        }
    }
}
```

Visual C# Express 支持其他类型的注释，这些注释对最终用户以及审查你代码的其他程序员都有帮助。你将在第 10 章了解这些其他方法。

## 解决方案的用户控件导航

编写代码时，最重要的导航形式是`解决方案资源管理器`（Solution Explorer），它是一个树形控件，包含对解决方案和项目的引用。将`解决方案资源管理器`视为你的开发者仪表板，你可以用它来微调 .NET 应用程序的组装和执行方式。

我建议你花点时间在`解决方案资源管理器`中点击浏览。尝试右键单击各种元素。上下文相关的点击是快速微调解决方案和项目特定方面的好方法。但是，在点击时，请不要在任何对话框中点击“确定”；目前请点击“取消”，以免意外保存任何更改。

`解决方案资源管理器`的左侧窗格是你的工作区——你在这里编写代码或编辑用户界面。工作区一次只显示一条信息，可以是代码、用户界面或项目。正如你之前所见，当你在`解决方案资源管理器`中双击 `Program.cs` 时，工作区会显示与 `Program.cs` 文件相关的代码。

`Program.cs` 是来自 `Example1` 的一个普通源代码文件。普通源代码文件在 Visual C# Express 中没有特殊表示，仅包含源代码。`Program.cs` 包含初始化应用程序的源代码，如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows.Forms;

namespace Example1
{
    static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new Form1());
        }
    }
}
```

普通源代码文件包含使应用程序执行有用操作的逻辑。普通源代码文件的优点是它们提供了应用程序逻辑的完整视图。一个典型的应用程序会包含许多普通源代码文件。

![Image 16](img/index-30_1.png)

`解决方案资源管理器`还显示特殊分组，这些是 Visual C# Express 识别并组织的特定项目。一个特殊分组包含多个相互依赖并实现特定功能的文件。`Form1` 是一个特殊分组的例子，它管理用户界面的布局、用户界面元素以及你的自定义代码。`Form1` 的各个文件部分如图 1-8 所示。

**图 1-8.** *包含三个文件的特殊分组*

在图 1-8 中，`解决方案资源管理器`包含一个名为 `Form1.cs` 的顶级项目，这是一个源代码文件，包含 `Form1` 的用户定义部分，这些部分可以在工作区中以两种方式之一表示：图形方式和文本方式（源代码）。大多数情况下，你将使用源代码和图形方式编辑 `Form1.cs`，并让 Visual C# Express 处理 `Form1.Designer.cs` 和 `Form1.resx` 文件。

`Form1` 特殊分组的存在是为了让你和 IDE 更容易管理表示 `Form1` 用户界面的代码组织。你仍然可以编辑 `Form1.Designer.cs` 和 `Form1.resx` 文件。如果你双击 `Form1.Designer.cs`，你会看到可以修改的源代码。但请注意，如果你搞乱了该文件中的源代码，Visual C# Express 在编辑 `Form1` 时可能无法正常运行。

既然你知道名为 `Form1` 的特殊分组应该被视为一个整体，你可能会想知道 `textBox1` 的定义来自哪里。答案是 `textBox1` 是在 IDE 生成的源代码文件中定义和赋值的。图 1-9 说明了生成的源代码文件如何处理 `textBox1`。

![Image 17](img/index-31_1.png)

**图 1-9.** *Visual C# Express 生成的代码*

请注意，所有内容——定义、事件与操作的连接以及控件的放置——都由 Visual C# Express 管理。例如，如果你通过更改位置坐标来改变 `textBox1` 的放置位置，Visual C# Express 会读取并处理该更改。但是，如果你进行了 Visual C# Express 无法处理的较大更改，则会破坏用户界面。

现在你已经了解了 IDE 的工作原理，让我们继续我们的示例。接下来是控制台应用程序。

## 创建控制台应用程序

控制台应用程序是基于文本的应用程序。这意味着它使用命令行界面，而不是显示 GUI。

控制台有着非常悠久的历史，因为控制台是与计算机交互的第一种方式。控制台不太用户友好，对于任何复杂操作来说都变得非常繁琐，但有些人声称控制台就是你所需要的全部。（有关控制台的更多信息，请参见 http://en.wikipedia.org/wiki/Command_line_interface。）

写入控制台仅在当前运行的应用程序拥有控制台时才有效。要在 Windows 中打开控制台，请选择“开始”➤“附件”➤“命令提示符”。或者，选择“开始”➤“运行”，然后在对话框中输入 `cmd`。

Visual C# Express 可以创建、构建和管理控制台应用程序。

### 向解决方案添加控制台应用程序项目

我们现在将创建一个向控制台输出文本“hello, world”的应用程序。请按照以下步骤将新项目添加到 `ThreeExamples` 解决方案：

1. 在`解决方案资源管理器`中，右键单击解决方案名称 `ThreeExamples`。

2. 选择“添加”➤“新建项目”。

3. 选择“控制台应用程序”，并将名称更改为 `Example2`。

`解决方案资源管理器`会发生变化，显示新增的项目，并且工作区会显示新 `Program.cs` 中的源代码。

请注意控制台应用程序的简洁性。它只包含一个名为 `Program.cs` 的普通源代码文件。控制台应用程序通常没有任何特殊分组，也没有任何事件。