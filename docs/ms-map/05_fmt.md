# 五、将必应地图用于地图可视化

现在，我们终于能够开始使用您在前面章节中制作的所有组件来创建您的第一个必应地图应用了！在这一章中，你将学习如何使用在[第四章](04.html)中开发的 WCF 数据服务，在[第二章](02.html)中创建的 Azure 托管的基于网络的必应地图上可视化我们在[第三章](03.html)中收集的地震数据。

本章一开始，我们将带你了解一些基本的必应地图 API。在本书中，我们将使用 `Bing Maps Ajax Control` 版，它与 `Bing Maps REST` 服务相结合，为您提供创建基于 web 的 Bing Maps 应用的能力。这些控件的大量 API 可在 MSDN 网站上获得：`http://bit.ly/1cCGT6R`。还有一个交互式 SDK online，它为许多功能提供了模板代码：`http://bit.ly/1eAcEKz`。

## 必应地图 Ajax 控件基础

在第 2 章中，你学习了如何显示一个基本的基于网络的必应地图，并在 Windows Azure 上托管它。回想一下，为了显示地图，你需要你的必应地图钥匙，它是在[第二章](02.html)中获得的。然后，您将用该密钥替换以下命令中的字符串“您的必应地图密钥”：

```cs
map = new Microsoft.Maps.Map(document.getElementById('SDKmap'),
    {credentials: 'Your Bing Maps Key'});
```

生成的地图将看起来像[图 5-1](#Fig1)。这种基本地图作为一个出发点，以各种不同的地图选项和功能。我们将在本章的剩余部分讨论其中的几个选项。

![9781430261094_Fig05-01.jpg](img/9781430261094_Fig05-01.jpg)

[图 5-1](#_Fig1)。带地图键的基本必应地图

## 玩地图视图

当默认地图打开时，它出现在[图 5-1](#Fig1)中。有时，您可能希望地图以不同的位置为中心。您可以如下指定地图的中心：

```cs
map.setView({ center: new Microsoft.Maps.Location(47.6, -122.33) });
```

现在地图的中心位于美国西雅图附近的某个地方，但仍将保持与图 5-2 中相同的缩放级别。

![9781430261094_Fig05-02.jpg](img/9781430261094_Fig05-02.jpg)

[图 5-2](#_Fig2)。以美国西雅图为中心的基本必应地图

如果我们想放大地图，我们可以通过在`setView`命令中设置缩放级别来改变缩放比例：

```cs
map.setView({ center: new Microsoft.Maps.Location(47.6, -122.33), zoom: 10});
```

现在，地图将在西雅图位置以[图 5-3](#Fig3)所示的缩放级别放大。

![9781430261094_Fig05-03.jpg](img/9781430261094_Fig05-03.jpg)

[图 5-3](#_Fig3)。在缩放级别 10 下放大西雅图位置的基本地图

## 地图标记

最常见的地图标记类型是基本图钉。基本图钉可使用[清单 5-1](#list1)中列出的代码添加。您会注意到它类似于基本地图的代码，只是增加了以下命令：

```cs
var pushpin= new Microsoft.Maps.Pushpin(map.getCenter(), null);
map.entities.push(pushpin);
```

***[清单 5-1](#_list1)***。将基本图钉插入必应地图的 HTML 代码

```cs
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
   <head>
      <title>Add default pushpin</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script type="text/javascript"
src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>
      <script type="text/javascript">
      var map = null;

      function getMap()
      {
        map = new Microsoft.Maps.Map(document.getElementById('myMap'),
          {credentials: 'Your Bing Maps Key'});
      }

      function addDefaultPushpin()
      {
        var pushpin= new Microsoft.Maps.Pushpin(map.getCenter(), null);
        map.entities.push(pushpin);
      }
      </script>
   </head>
   <body onload="getMap();">
      <div id='myMap' style="position:relative; width:400px; height:400px;"></div>
      <div>
         <input type="button" value="AddDefaultPushpin"            onclick="addDefaultPushpin();" />
      </div>
   </body>
</html>
```

将创建一个图钉，其位置设置为地图中心。然后，新创建的图钉被推到地图上，如[图 5-4](#Fig4)所示。

![9781430261094_Fig05-04.jpg](img/9781430261094_Fig05-04.jpg)

[图 5-4](#_Fig4)。位置设置为的默认图钉位于地图的中心

### 设置图钉的位置

如果我们想要将图钉的位置指定到地图中心以外的位置，那么我们将创建图钉命令更改为：

```cs
var pushpin = new Microsoft.Maps.Pushpin(
  new Microsoft.Maps.Location(myLatitude, myLongitude),
  null);
```

参数`myLatitude`和`myLongitude`被替换为您希望图钉出现的位置的相应纬度和经度。您会注意到，到目前为止，`Microsoft.Maps.Pushpin`命令有两个参数，其中第二个命令我们留在了`null`。这实际上是我们可以放置一些附加图钉选项的地方。选项列表可以在这里找到：`http://bit.ly/1cnjUO3`。例如，可以将图钉可见性设置为 true 或 false，甚至可以指定图钉的高度和宽度。一些图钉选项的示例如下：

```cs
var pushpinOptions = { text: 'hi', visible: true };
var pushpin = new Microsoft.Maps.Pushpin(
  new Microsoft.Maps.Location(myLatitude, myLongitude),
  pushpinOptions);
```

选项集是图钉将字符串“hi”放置在图钉中，可见性设置为 true。它将如图 5-5 中的[所示。](#Fig5)

![9781430261094_Fig05-05.jpg](img/9781430261094_Fig05-05.jpg)

[图 5-5](#_Fig5)。必应地图中的图钉，设置了位置，打开了文本选项并设置为“hi”

## 多边形

必应地图的另一个可能选项是能够在地图上绘制多边形。最基本的多边形是折线。使用下面的代码片段，我们可以在旧金山的联合广场周围画一个正方形。我们还在联合广场将地图居中，并将缩放级别设置为 15，这样折线就可见了。

# 把它们放在一起

现在我们已经学习了一些基本的地图选项，我们准备为这一章构建我们的示例代码。在这个示例应用中，我们将使用图钉在基于 web 的 必应地图上显示我们在第 3 章中检索到的地震数据。

首先设置您的解决方案:

1.  在 Visual Studio 中用 C# 创建一个空项目(“文件”>“新建项目”)。在 C# > Web 下，选择 `ASP.NET MVC 4 Web 应用`。

2.  将这个应用命名为 `MvcEarthquakeMap` 并单击 OK。

3.  选择一个空的项目模板和视图引擎。单击“确定”, Visual Studio 将为您的项目创建所有虚拟文件夹和文件。

您现在已经创建了一个模型-视图-控制器项目。在本书中，我们不会涉及 MVC 范例的细节；然而，我们将提供一个与我们的特定示例相关的简单解释。在图 5-8 中，我们已经画出了我们的 MVC 是如何使用的。

![9781430261094_Fig05-08.jpg](img/9781430261094_Fig05-08.jpg)

[图 5-8](#_Fig8) 。这个示例应用中使用的模型-视图-控制器

## 创建模型

我们从一个 `Earthquake` 模型开始。这个模型是一个基本类，包含表示地震数据所需的数据类型。我们已经在[第 3 章](03.html)中使用了这个类，为了清晰起见，在代码[清单 5-2](#list2) 中重新列出了代码。在 Visual Studio 的解决方案资源管理器中右键单击文件夹模型，并选择 Add > Class。将这个类命名为 `seismic . cs`，并将清单 5-2 粘贴到创建的类上。

***[清单 5-2](#_list2)*** 。地震. cs

```cs
using System;
using Microsoft.Maps.MapControl.WPF;

namespace MvcEarthquakeMap.Models
{
    public class Earthquake
    {
        public DateTime When { get; set; }
        public Location Location { get; set; }
        public float Depth { get; set; }
        public float Magnitude { get; set; }
        public string MagType { get; set; }
        public int NbStation { get; set; }
        public int Gap { get; set; }
        public float Distance { get; set; }
        public float RMS { get; set; }
        public string Source { get; set; }
        public string EventID { get; set; }
        public float Version { get; set; }
        public string Title { get; set; }
        public string Description { get; set; }

        public Earthquake(DateTime when, Location where,
            float depth, float magnitude, string magType,
            int nbStation, int gap, float distance,
            float rms, string source, string eventId, float version,
            string title, string description = "")
        {
            When = when;
            Location = where;
            Depth = depth;
            Magnitude = magnitude;
            MagType = magType;
            NbStation = nbStation;
            Gap = gap;
            Distance = distance;
            RMS = rms;
            Source = source;
            EventID = eventId;
            Version = version;
            Title = title;
            Description = description;
        }
    }
}
```

您需要通过右键单击 References 并选择 Add Reference 来添加 `Microsoft.Maps.MapControl.WPF` 引用。

### 加载地震数据(控制器)

一旦创建了 `Earthquake` 模型，您需要将地震数据加载到其中。这一步是在控制器中完成的，您可以通过右键单击控制器并选择添加>控制器来创建控制器。选择空的控制器并将其命名为 `EarthquakeController.cs.` 一旦选择 OK，相应的存根代码将被创建。现在，您需要在页面顶部添加地震模型的名称空间:

```cs
map.entities.clear();
var polyline = new Microsoft.Maps.Polyline(
  [
    new Microsoft.Maps.Location(37.788327,-122.408447),
    new Microsoft.Maps.Location(37.788531,-122.406837),
    new Microsoft.Maps.Location(37.787607,-122.406676),
    new Microsoft.Maps.Location(37.787412,-122.408264),
    new Microsoft.Maps.Location(37.788327,-122.408447)
  ], null);
map.setView( { center: new Microsoft.Maps.Location(37.788327,-122.408447), zoom:15});
map.entities.push(polyline);
```

多段线由四个纬度和经度对组成，第一个点在末端重复以闭合环:(37.788327，-122.408447)，(37.788531，-122.406837)，(37.787607，-122.406676)，(37.787412，-122.408264)。生成的地图如[图 5-6](#Fig6) 所示。

![9781430261094_Fig05-06.jpg](img/9781430261094_Fig05-06.jpg)

[图 5-6](#_Fig6) 。在旧金山联合广场周围画的折线

例如，如果我们想画一个多边形，我们可以使用多边形而不是折线。代码将更改如下:

```cs
map.entities.clear();
var polygon = new Microsoft.Maps.Polygon(
  [
    new Microsoft.Maps.Location(37.788327,-122.408447),
    new Microsoft.Maps.Location(37.788531,-122.406837),
    new Microsoft.Maps.Location(37.787607,-122.406676),
    new Microsoft.Maps.Location(37.787412,-122.408264),
    new Microsoft.Maps.Location(37.788327,-122.408447)
  ], null);
map.setView( { center: new Microsoft.Maps.Location(37.788327,-122.408447), zoom:15});
map.entities.push(polygon);
```

地图上的结果多边形将出现在[图 5-7](#Fig7) 中。你会注意到，因为我们使用了相同的位置对，形状仍然与[图 5-6](#Fig6) 相同，然而，它现在被加了阴影。您还可以对多边形应用其他选项，例如调整颜色、填充颜色的不透明度和线条粗细，我们建议您查看 API 以了解有关这些选项的更多信息。

![9781430261094_Fig05-07.jpg](img/9781430261094_Fig05-07.jpg)

[图 5-7](#_Fig7) 。旧金山联合广场周围绘制有多边形的阿炳地图

# 在ASP.NET MVC中显示地震数据

```cs
using MvcEarthquakeMap.Models;
```

在第4章的[中，我们讨论了如何创建一个从SQL数据库中提取地震数据的WCF数据服务。我们将假设这些数据被神奇地加载到函数`GetLocations()`中一个名为`quakes`的`List`中:](04.html)

```cs
public ActionResult Index()
{
       List<Earthquake> quakes = GetLocations();
       return View(quakes);
}
```

然后，我们将包含地震模型的数据结构传递给视图。

## 显示地震数据(视图)

要创建视图，可以右击控制器功能:

```cs
Public ActionResult Index()
```

并选择`添加视图`。将名称保留为`索引`，选择`ASPX`作为视图引擎，并`检查创建强类型视图`，以及地震(`MvcEarthquakeMap.型号`)作为型号类别，如图5-9中的[所示。您选择的强类型视图将允许`Earthquake`模型在新创建的视图中可见。](#Fig9)

![9781430261094_Fig05-09.jpg](img/9781430261094_Fig05-09.jpg)

[图5-9](#_Fig9)。创建视图表单。创建一个强类型视图，以便从视图中可以看到模型

一旦您点击`Add`，视图的存根代码将被创建。在`Index.aspx`的顶部，您会发现以下代码行:

```cs
<%@ Page Language="C#" Inherits="System.Web.Mvc.ViewPage<MvcEarthquakeMap.Models.Earthquake>" %>
```

通过包含它，您已经使模型在这个视图中可见。然而，您会记得，我们向视图传递了一系列的`Earthquake`模型，而不仅仅是地震模型。因此，我们更改代码以反映列表数据结构:

```cs
<%@ Page Language="C#"
Inherits="System.Web.Mvc.ViewPage<List<MvcEarthquakeMap.Models.Earthquake>>" %>
```

现在，模型的整个列表在视图中可见。将清单5-3中的[粘贴到`Index.aspx`中](#list3)

### 清单5-3。在地图中显示地震数据的视图列表

```cs
<%@ Page Language="C#" Inherits="System.Web.Mvc.ViewPage<List<MvcEarthquakeMap.Models.Earthquake>>" %>
<!DOCTYPE html>

<html>
 <head>
      <title>Add default pushpin</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script type="text/javascript"
src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>

       <script type="text/javascript">
           var map = null;

           function getMap() {
               map = new Microsoft.Maps.Map(document.getElementById('myMap'),
               { credentials: 'your_bing_maps_credentials' });
           }

           function addPushpins() {
               var offset = new Microsoft.Maps.Point(0, 5);
               <% foreach (var item in Model)
                  {%>
               var pushpinOptions = { text: '<%=item.Magnitude%>',
                 visible: true, textOffset: offset };
               var pushpin = new Microsoft.Maps.Pushpin(
                 new Microsoft.Maps.Location(<%=item.Location.Longitude%>,
                    <%=item.Location.Latitude%>),
                    pushpinOptions);
               map.entities.push(pushpin);
               <%}%>

           }
       </script>

   </head>
<body onload="getMap();">
      <div id='myMap' style="position:relative; width:1000px; height:400px;"></div>
      <div>
          <input type="button" value="AddPushpins" onclick="addPushpins();" />
      </div>
   </body>
</html>
```

第2章中的大部分代码清单大家都很熟悉，因为基本的映射保持不变。主要区别是增加了函数`addPushpins()`和调用它的按钮`AddPushpins`。在功能`addPushpins`中，我们使用默认图钉选项，我们通过迭代`Earthquake`模型列表并在`item.Location.Latitude`和`item.Location.Longitude`为每个模型添加图钉来指定图钉的位置。您会注意到`<%= %>`标签的使用。这些标签将使用aspx文件中的模型。因此，每当您引用模型时，您将在引用周围加上标签。

```cs
var pushpin = new Microsoft.Maps.Pushpin(new Microsoft.Maps.Location(
  <%=item.Location.Latitude%>, <%=item.Location.Longitude%>), pushpinOptions);
```

此外，我们添加了一个图钉选项，将每个地震对象的相应震级添加为图钉的文本。

```cs
var pushpinOptions = { text: '<%=item.Magnitude%>', visible: true, textOffset: offset };
```

如果你运行这个项目，你会看到阿炳地图显示我们在第三章第一章和第四章第三章检索到的地震数据。(注意:您的图钉与我们的位置不同，因为您的地震数据与我们的不同。)

![9781430261094_Fig05-10.jpg](img/9781430261094_Fig05-10.jpg)

图5-10。必应地图显示地震数据及其相应的震级

## 包扎

必应地图Ajax控件允许您以最小的努力创建基于web的必应地图应用。在线交互式SDK创建了您需要的大部分代码片段，因此所需的大部分工作可以通过复制-粘贴来完成！如果你对ASP.NET和MVC编程有一个基本的了解，一个简单的应用，比如本章中的样例应用，可以在几个小时内编写完成。在这一章中，我们讨论了图钉和多边形。在接下来的章节中，我们将向您展示如何进一步使用API并使用必应地图构建丰富的地图应用！