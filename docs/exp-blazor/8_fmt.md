# 八、客户端的练习任务

我们已经从这本书中学到了很多，但是要真正学会，你必须练习。在这一章中，我们将有几个项目供你构建。

你会在本章中发现

*   第一项任务的描述
*   第一项任务的解决方案
*   第二个任务的描述
*   第二项任务的解决方案

## 任务 1

您的第一个任务将提供几个简单的练习来练习 Blazor 的一般语法，以及一个需要使用组件和本地存储的更复杂的练习。

### 描述

创建 Blazor 客户端应用，允许您根据提供的说明进行计算。

#### 年龄计算器

年龄计算器只允许输入两个日期，并返回不同的年份。

#### 圆柱体表面积

使用以下公式:

*   `A = 2πrh + 2πr^2`
*   在哪里
    *   `A` =面积
    *   `r` =半径
    *   `h` =高度

允许从其余变量中计算所有变量。

#### 矩形地

使用以下公式:

*   `A = a * b`
*   在哪里
    *   `A` =面积
    *   `a` =侧
    *   `b` =侧

允许从其余变量中计算所有变量。

允许将计算结果保存在本地供以后使用。

#### 梯形面积计算器

使用以下公式:

*   `A = (a + b) / 2 * h`
*   在哪里
    *   `A` =面积
    *   `a` =基数 1
    *   `b` =基数 2
    *   `h` =高度

允许从其余变量中计算所有变量。

#### 三角形面积计算器

使用以下公式:

*   `A = (h * b) / 2`
*   在哪里
    *   `A` =面积
    *   `h` =高度
    *   `b` =碱基长度

允许从其余变量中计算所有变量。

#### 矩形面积计算器

使用以下公式:

*   `A = a * b`
*   在哪里
    *   `A` =面积
    *   `a` =侧
    *   `b` =侧

这个计算很基本，但是还有一个额外的任务。如果用户希望保存计算，您需要在本地保存每个计算。然后，计算历史将显示在页面中，用户将能够选择其中之一，并从记录中插入变量值。

### 解决办法

我们的解决方案将被分成几个部分，对每个部分的描述和以往一样；这只是许多可能的解决方案之一，而不是唯一的。

![img/487978_1_En_8_Fig1_HTML.jpg](img/487978_1_En_8_Fig1_HTML.jpg)

图 8-1 解决方案的项目结构

每个计算都有自己的页面(见图 [8-1](#Fig1) )，除了矩形，我们也有一个历史组件。

#### 年龄计算器解决方案

在这一部分，我们来看看年龄计算器的解决方案。

```cs
@page "/agecalculator"
<p>Birthdate: <input  @onchange="@((args) => { birthdate = Convert.ToDateTime((string)args.Value); Calculate(); })"  type="date"/></p>

<p>To: <input @bind="@To"  type="date"/></p>
<p><button @onclick="@InsertToday">Insert today</button></p>

<p>Age: @age</p>

@code {
    DateTime birthdate = new DateTime(1965,12,15);
    DateTime To = DateTime.Now;
    double age;

    void InsertToday()
    {
        To = DateTime.Now;
    }

    void Calculate()
    {
        age = birthdate.Subtract(To).TotalDays / 365;
    }

}

Listing 8-1 Age calculator page
```

如您所见，年龄计算器非常简单(参见清单[8-1](#PC1))；我们只有两个 `DateTime` 类型的变量，并将它们与适当的输入字段绑定在一起。更有趣的部分是我们如何执行 `Calculate` 方法。这项任务没有任何具体的要求，但你可以做一个简单的按钮，点击执行，或者做一些更令人兴奋的事情，就像我们在这里。当值改变时，我们将新值赋给变量，同时我们也执行计算。这是一种在单个事件中处理多个操作的快捷方式。

#### 圆柱体表面积计算器

在这一节中，我们来看看圆柱体表面积的计算。

```cs
@page "/cylindersurfaceareacalculator"
<h3>Cylinder Surface Area Calculator</h3>
<p><input class="inputstyle"  @bind="@A" placeholder="A"/> = 2π * <input @bind="@r" class="inputstyle" placeholder="r"> ∗ <input @bind="@h" class="inputstyle" placeholder="h">
     + 2π * <input @bind="@r" class="inputstyle" placeholder="r" /><sup>2</sup></p>
<p>A = 2πrh + 2πr<sup>2</sup></p>
<p>A - area <button @onclick="@Calculate_A">calculate A</button></p>
<p>r - radius <button @onclick="@Calculate_r">calculate r</button></p>
<p>π - @Math.PI</p>
<p>h - height <button @onclick="@Calculate_h">calculate h</button></p>
@code {
    double r = 0;
    double h = 0;
    double A = 0;

    void Calculate_A()
    {
        A = 2 * Math.PI * r * h + 2 * Math.PI * Math.Pow(h,2);
    }

    void Calculate_r()
    {
        r = 0.5 * Math.Sqrt(Math.Pow(h, 2) + 2 * (A / Math.PI)) - (h / 2);
    }

    void Calculate_h()
    {
        h = (A / (2 * Math.PI * r)) - r;
    }

}

Listing 8-2 Cylinder surface area calculator page
```

对于圆柱体面积计算器(列表 [8-2](#PC2) )，我们主要进行一些基本的计算。这项任务的诀窍是把事情放在适当的位置，而不是把事情搞得一团糟，例如两个不同的输出有相同的公式。首先，我们以基本的文本格式显示我们的公式，然后我们还有包含输入字段的公式。对于每个变量，我们有不同的方法来计算值，对于每个变量，我们有不同的按钮来执行这些方法。

#### 梯形面积计算器

在这一节，我们来研究一下梯形面积的计算。

```cs
@page "/trapezoidareacalculator"

<p>@A = (<input @bind="@a"   class="inputstyle" placeholder="a"/> +
    <input @bind="@b"   class="inputstyle" placeholder="b">) / 2 * <input @bind="@h"   class="inputstyle" placeholder="h"></p>
<p>A = (a + b) / 2 * h</p>
<p>A - area</p>
<p>a - base 1</p>
<p>b - base 2</p>
<p>h - height</p>
<p><button @onclick="@Calculate"></button></p>

@code {
    double A;
    double a;
    double b;
    double h;

    void Calculate()
    {
        A = (a + b) / 2 * h;
    }
}

Listing 8-3 Trapezoid area calculator page
```

梯形计算器和前面的很像(列表 [8-2](#PC2) )。同样，困难不在于发现新的东西，而在于将所有变量恰当地分配到合适的位置(见 [8-3](#PC3) )。

#### 三角形面积计算器

这一节我们来研究一下三角形面积的计算。

```markdown
# 三角形面积计算器

我们的三角形计算（列表 [8-4](#PC4)）还是很基本的，这只是一种方法。当然，您可以在不同的事件上这样做，或者您可能只想以一种没有交互式公式的方式显示输出。

```cs
@page "/triangleareacalculator"
    <p>
        <input class="inputstyle" @bind="@A"   placeholder="A"> =
        (<input class="inputstyle" @bind="@h" placeholder="h"> * <input class="inputstyle" @bind="@b" placeholder="b">) / 2
    </p>

<p>A = (h ∗ b) / 2</p>
<p>A - area <button @onclick="@Calculate_A">Calculate</button></p>
<p>h - height <button @onclick="@Calculate_h">Calculate</button></p>
<p>b - base length <button @onclick="@Calculate_b">Calculate</button></p>

@code {
    double A;
    double h;
    double b;

    void Calculate_A()
    {
        A = (h * b) / 2;
    }

     void Calculate_h()
    {
        h = A * 2 / b;
    }

     void Calculate_b()
    {
         b = A * 2 / h;
    }

}

Listing 8-4Triangle area calculator page
```

### 矩形面积计算器

这一节我们来研究一下矩形面积的计算。

```cs
@page "/rectangularareacalculator"
@inject IJSRuntime js
@using System.Runtime.Serialization.Formatters.Binary;

<p>
    <input @bind="@currentcalculation.A"  class="inputstyle" placeholder="A"> =
    <input @bind="@currentcalculation.a"  class="inputstyle" placeholder="a">

    *
    <input  @bind="@currentcalculation.b" class="inputstyle" placeholder="b">
</p>
<p>A = a * b</p>
<p>A - area <button @onclick="@Calculate_A">Calculate</button></p>
<p>a - side a <button @onclick="@Calculate_a">Calculate</button></p>
<p>b - side b <button @onclick="@Calculate_b">Calculate</button></p>
<p>Save calculations <input type="checkbox" @bind="@savecalculation" /></p>
<p>History: </p>
@foreach (var item in calculationhistory)
{
    <RectangularAreaHistoryItemComponent @key="@item.id" item="@item" OnSelect="Selected"></RectangularAreaHistoryItemComponent>
}
@code {
    var calculationhistory = new List<RectangularAreaHistoryItemModel>();
    bool savecalculation;
    var currentcalculation = new RectangularAreaHistoryItemModel();

    void Calculate_A()
    {
        currentcalculation.A = currentcalculation.a ∗ currentcalculation.b;
        if (savecalculation)
        {
            SaveCalculation();
        }
    }

    void Calculate_a()
    {
        currentcalculation.a = currentcalculation.A / currentcalculation.b;
        if (savecalculation)
        {
            SaveCalculation();
        }

    }

    void Calculate_b()
    {
        currentcalculation.b = currentcalculation.A / currentcalculation.a;
        if (savecalculation)
        {
            SaveCalculation();
        }
    }

    async void SaveCalculation()
    {
        var formatter = new BinaryFormatter();
        var tempstream = new System.IO.MemoryStream();
        currentcalculation.id = Guid.NewGuid().ToString();
        calculationhistory.Add(currentcalculation);
        formatter.Serialize(tempstream, calculationhistory);
        string base64 = Convert.ToBase64String(tempstream.ToArray());
        await js.InvokeAsync<object>("localStorage.removeItem", "rectareacalculationhistory");
        await js.InvokeAsync<object>("localStorage.setItem", "rectareacalculationhistory", base64);
    }

    protected override async Task OnInitializedAsync()
    {
         string base64  = await js.InvokeAsync<string>("localStorage.getItem", "rectareacalculationhistory");

        var formatter = new BinaryFormatter();
        var tempstream = new System.IO.MemoryStream(Convert.FromBase64String(base64));
        calculationhistory =  (List<RectangularAreaHistoryItemModel>)formatter.Deserialize(tempstream);
    }

    void Selected(string id)
    {
        currentcalculation = calculationhistory.Find(x => x.id == id);
    }
}

Listing 8-6Calculator page
```

# 任务 2

## 描述

由于我们的发票被简化，我们将只有一对夫妇的公司细节，最大的发展部分将是销售项目。用户应该能够添加尽可能多的项目，他们想要的，每次的总数应该添加到发票的总数。

输入

*   身份

*   描述

*   总计(由项目生成)

销售项目

*   描述

*   价格

*   税

*   总数

在销售项目中，您还需要提供每个项目的总数。使用销售项目的组件。请注意，您不需要做任何实际的 PDF、PNG 或发票的其他可视输出。

## 解决办法

就像前面的任务一样，这不是唯一可能的解决方案，但您的项目应该非常相似。

![img/487978_1_En_8_Fig2_HTML.jpg](img/487978_1_En_8_Fig2_HTML.jpg)

图 8-2 解决方案的项目结构

```cs
@inherits LayoutComponentBase

    <div style="width:100%;float:left;">
        @Body
    </div>
```

清单 8-8 Main layout

因为这个应用只需要一个页面，所以我们不会有太多的文件，相反，我们将在索引页面上工作，并为销售项目创建一个单独的组件，我们将在后面进行探讨。布局也很基本(清单 [8-8](#PC8) 和图[8-2](#Fig2))；我们已经删除了所有默认的东西，只留下一个框架布局。

```cs
namespace WebApplication1.DataModels

{
    public class SalesItemModel
    {
        public string itemid { get; set; }
        public string description { get; set; }
        public double price { get; set; } = 0;
        public double tax { get; set; } = 0;
        public double total { get; set; } = 0;
    }
}
```

清单 8-10 Sales item model

```cs
using System.Collections.Generic;

namespace WebApplication1.DataModels

{
    public class InvoiceModel
    {
        public string id { get; set; }
        public string description { get; set; }
        public double total { get; set; }
        public List<SalesItemModel> salesitems
        {
            get;  set;
        }
}
}
```

清单 8-9 Invoice model

矩形特征比其他特征稍微复杂一些；除了页面，我们还需要一个历史输出组件。组件(清单 [8-5](#PC5) )不做太多；它只是获取并显示所提供的数据，并包含一个回调变量，该变量将用于删除元素。在页面(清单 [8-6](#PC6) )中，我们首先需要查看方法，并将序列化列表作为 `base64` 插入本地存储。如果我们的复选框被选中，我们对每个计算执行 `SaveCalculation` 方法，如果没有，我们不保存它，它保存的方式我们已经在第 [6 章](6.html)中介绍过；唯一的区别是，我们希望在不访问 JavaScript 的情况下清除键/值对；因此，我们只需先删除它，然后创建一个新的。阅读部分也几乎与我们在第 [6](6.html) 章中涉及的代码相同；我们只读取字符串，并将其反序列化到我们的历史项目列表中。

```cs
<p>A: @item.A</p>
<p>side a: @item.a</p>
<p>side b: @item.b</p>
<p><button @onclick="@(async () => await OnSelect.InvokeAsync(item.id))">Pick</button></p>
@code {
    [Parameter]
    public BlazorApp1.RectangularAreaHistoryItemModel item { get; set; }

    [Parameter]
    public EventCallback<string> OnSelect  { get; set; }

}
```

清单 8-5 Calculation history item component

最后，因为它很适合我们，对于导航，我们没有清除大多数默认设置(参见清单[8-7](#PC7))；我们只是根据现有的页面设置导航链接。在现实世界的项目中，如果您采用这种方法，更改设计将是一个好主意。

```cs
<div class="top-row pl-4 navbar navbar-dark">

    <a class="navbar-brand" href="">BlazorApp1</a>
    <button class="navbar-toggler" @onclick="ToggleNavMenu">
        <span class="navbar-toggler-icon"></span>
    </button>
</div>

<div class="@NavMenuCssClass" @onclick="ToggleNavMenu">
    <ul class="nav flex-column">
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="" Match="NavLinkMatch.All">
                <span class="oi oi-home" aria-hidden="true"></span> Home
            </NavLink>
        </li>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="cylindersurfaceareacalculator">
                Cylinder surface area calculator
            </NavLink>
        </li>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="triangleareacalculator">
                triangle area calculator
            </NavLink>
        </li>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="agecalculator">
                age calculator
            </NavLink>
        </li>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="rectangularareacalculator">
                Rectangle area calculator
            </NavLink>
        </li>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="trapezoidareacalculator">
                trapezoid area calculator
            </NavLink>
        </li>
    </ul>
</div>

@code {
    bool collapseNavMenu = true;

    string NavMenuCssClass => collapseNavMenu ? "collapse" : null;

    void ToggleNavMenu()
    {
        collapseNavMenu = !collapseNavMenu;
    }
}
```

清单 8-7 Navigation page

对于我们的发票，我们需要创建几个数据模型（参见清单 [8-9](#PC9) 、 [8-10](#PC10) ）。虽然任务不要求我们生成文件，但我们仍然希望为此做好准备。发票只包含一个 `id`、描述、总数，然后添加销售项目。销售项目也很基本；我们有项目 `id`，描述，价格，税收和总数。这里的一切都很普通，有趣的部分将从索引页开始。

```cs
<div style="float:left;width:100%;">

    <p><button @onclick="@(async () => await OnRemove.InvokeAsync(_itemid))">Remove</button></p>
    <p>description:</p>
    <p><input @onchange="@(async (args) => await OnDescriptionChange.InvokeAsync(new KeyValuePair<string, string>(_itemid, (string)args.Value)))"></p>
    <p>value:</p>
    <p><input  @onchange="@((args) =>  ReeveluateAfterValueChange(Convert.ToDouble(args.Value)))" ></p>

    <p>tax:</p>
    <p><input @onchange="@((args) =>  ReeveluateAfterTaxChange(Convert.ToDouble(args.Value)))" ></p>

    <p>total:</p>
    <p>@total</p>
    <p>@_itemid</p>
</div>
@code  {
    [Parameter]
    public string _itemid { get; set; }

    [Parameter]
    public EventCallback<string> OnRemove { get; set; }

    [Parameter]
    public EventCallback<KeyValuePair<string,string>> OnDescriptionChange { get; set; }

    [Parameter]
    public EventCallback<KeyValuePair<string,double>> OnValueChange { get; set; }

    [Parameter]
    public EventCallback<KeyValuePair<string,double>> OnTaxChange { get; set; }

    [Parameter]
    public EventCallback<KeyValuePair<string,double>> OnTotalChange { get; set; }

    double total;
    double value;
    double tax;

    async void ReeveluateAfterValueChange(double newvalue)
    {
        value = newvalue;
        await OnValueChange.InvokeAsync(new KeyValuePair<string, double>(_itemid,value));
        total = value + (tax / 100) * value;
        await OnTotalChange.InvokeAsync(new KeyValuePair<string, double>(_itemid, total));
    }

     async void ReeveluateAfterTaxChange(double newvalue)
    {
        tax = newvalue;
        await OnValueChange.InvokeAsync(new KeyValuePair<string, double>(_itemid,value));
        total = value + (tax / 100) * value;
        await OnTotalChange.InvokeAsync(new KeyValuePair<string, double>(_itemid, total));
    }

}
```

## Listing 8-12Sales item component

# Listing 8-11 Main page

```cs
@page "/"
@inject IJSRuntime js
    <div style="float:left;width:100%;">

        <p>Total: @total</p>
        <p>Total tax: @totaltax</p>
        <p>Description</p>
        <p><textarea @bind="@currentinvoice.description"></textarea></p>
        <p>Sales items</p>
        <p><button @onclick="@AddNewItem">Add</button></p>
    </div>

@foreach (var item in currentinvoice.salesitems)
{
    <WebApplication1.Pages.Components.SalesItem OnDescription Change="ChangeForItemDescription" OnValueChange="ChangeForItemValue" OnTotalChange="ChangeForItemTotal" OnTaxChange="ChangeForItemTax" OnRemove="RemoveItem" @key="item.itemid" _itemid="@item.itemid"></WebApplication1.Pages.Components.SalesItem>
}

@code {
    DataModels.InvoiceModel currentinvoice = new DataModels.InvoiceModel() { id = Guid.NewGuid().ToString(), salesitems = new List<DataModels.SalesItemModel>() };

    double total = 0;
    double totaltax = 0;

    void AddNewItem()
    {
        currentinvoice.salesitems.Add(new DataModels.SalesItemModel() { itemid = Guid.NewGuid().ToString() });

    }

    void RemoveItem( string id)
    {
        currentinvoice.salesitems.Remove(currentinvoice.salesitems.Where(x => x.itemid == id).ToArray()[0]);
    }

    void ChangeForItemDescription(KeyValuePair<string,string> args)
    {
        currentinvoice.salesitems.Find(x => x.itemid == args.Key).description = args.Value;
    }

    void ChangeForItemValue(KeyValuePair<string,double> args)
    {
        currentinvoice.salesitems.Find(x => x.itemid == args.Key).price = args.Value;
    }

    void ChangeForItemTax(KeyValuePair<string,double> args)
    {
        currentinvoice.salesitems.Find(x => x.itemid == args.Key).tax = args.Value;
        totaltax = 0;
        foreach (var item in currentinvoice.salesitems)
        {
            totaltax += item.tax;
        }
    }

    void ChangeForItemTotal(KeyValuePair<string,double> args)
    {
        currentinvoice.salesitems.Find(x => x.itemid == args.Key).total = args.Value;
        total = 0;
        foreach (var item in currentinvoice.salesitems)
        {
            total += item.total;
        }
    }

}
```

虽然 invoice page 和 items 组件可能看起来很复杂，但仔细观察，它们只使用了 Blazor 最基本的功能。这里最困难的部分是处理组件和尝试计算变化。`Component`(清单 [8-12](#PC12) )只是为它取一个 id，因为当它被生成时，所有的值都是空的。这里最重要的部分是回调；如您所见，所有的输入字段都有一个，它们的行为都不同。描述是最简单的，因为它只返回 id 和新的描述值。税收和价值更复杂；我们首先需要建立方法，这些方法将计算组件中的值，并将它们直接显示在组件中。然后，这些方法调用我们的回调；为了更进一步，我们需要切换到页面。我们的页面(清单 [8-11](#PC11) )以不同的方式处理回调，但在大多数情况下，这个想法是将值分配给条目列表，因为这将生成某种视觉格式。

## 摘要

这两项任务不仅给了你一个练习技能的机会，还向你展示了客户端 Blazor 如何让你的业务更加高效。对于这些任务中的任何一个，都完全没有必要去服务器端，这为你节省了很多钱。这样，组件的使用简化了开发，并使您的代码更加整洁。