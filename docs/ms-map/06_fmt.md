# 六、使用必应地图做更多事情

现在，您已经学会了构建您的第一个必应地图 web 应用。您可以使用图钉在阿炳地图上显示地理数据。你甚至学会了如何画一些基本的几何图形。现在是有趣的时候了！必应地图可以比我们在第五章展示的基础应用走得更远。使用 Bing Maps REST(表述性状态转移)服务，您将能够计算各路点之间的路线，或者查询交通事故等等。必应地图 REST 服务 API 由以下 API 组成:

*   **位置 API** :根据地址或查询找到位置
*   **Elevations API** :返回一个位置、路径或给定地球区域的标高
*   **图像 API** :返回静态地图或必应地图的图像信息
*   **路线 API** :计算两个路点之间的路线，或者从一条主干道开始。您也可以选择驾车或步行方向。
*   **交通 API** :用于获取交通信息或施工等其他道路事件。

除了 REST 服务之外，Bing Maps AJAX Control v7 还提供了一些模块，这些模块提供了许多与 REST 服务相同的功能，而不需要通过 REST 服务。例如，您也可以加载 Bing，而不是向 REST 服务查询路线。`Maps.Directions` 模块并使用该模块请求路线。一些可用的模块是方向模块、覆盖模块和主题模块；但是，您也可以下载自定义模块或创建自己的模块。

在本章中，我们将带您了解一些关键服务和其他模块，您可以添加这些服务和模块来获得更多特性和功能。本书涵盖的功能有:

*   **位置**:根据地址或兴趣点确定位置
*   **路线选择**:确定给定航路点之间的路线
*   **交通**:判断当前的交通状况
*   **主题化**:在你自己的应用中应用最新的必应地图网站设计

我们还将向您展示如何创建和添加自定义模块。当然，你还可以用必应地图做其他事情；然而，这些 API 与我们在本章中讨论的 API 非常相似，因此我们建议您参考必应地图 API 在线了解具体信息。

## 位置

你可能会问的第一个位置类型的问题是“它在哪里？”。例如，如果我们有一个字符串“中国北京”，我们希望能够根据这个查询字符串确定纬度和经度。为了回答这个问题，我们使用 Bing Maps REST 服务并查询位置。当然，我们可能会问的另一个位置类型的问题是“我在哪里？”。这个问题可以由 AJAX 控件提供的 `GeoLocationProvider` 类来回答。在接下来的部分中，我们将带您回答这两个问题。

### 它在哪里？

`Location API` 使您能够根据查询字符串以经度和纬度的形式返回位置。此类查询的其余调用将如下所示:

```cs
var searchRequest = 'http://dev.virtualearth.net/REST/v1/Locations/' + queryLocation +
'?output=json&jsonp=searchServiceCallback&key=' + 'Your Bing Map Key';
```

查询位置字符串，`queryLocation`，可以是类似于“华盛顿州西雅图市”的内容。Bing Map REST 服务将返回 XML 或 JSON 响应对象。在本例中，我们已经指定返回一个 JSON 对象，因为我们正在处理 Javascript 代码。此外，在上面的查询中，我们已经将函数 callback 指定为 `searchServiceCallback`。

一旦有了完整的查询搜索字符串，就将这个字符串 `searchRequest` 传递给脚本，如下所示:

```cs
var mapscript = document.createElement('script');
mapscript.type = 'text/javascript';
mapscript.src = searchRequest;
document.getElementById('myMap').appendChild(mapscript)
```

您创建一个脚本文档元素，并将类型设置为 Javascript，然后您只需将源指定为您的查询字符串。让我们带您浏览一个样例应用，该应用查询 `Location REST API` 来查找位置，并在地图上用图钉显示结果。

### 示例位置查询应用

我们再次遵循第 5 章中的标准 MVC 模型。创建一个名为地理位置的模型，并将清单 6-1 中的代码粘贴到其中。

***[清单 6-1](#_list1)*** 。`GeoLocation.cs` .地理位置模型

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using Microsoft.Maps.MapControl.WPF;

namespace MvcBingMapLocationByQuery.Models
{
    public class GeoLocation
    {
        public string LocationName { get; set; }
        public string City { get; set; }
        public Location Location { get; set; }

        public GeoLocation(string locationName, string city, Location where)
        {
            LocationName = locationName;
            City = city;
            Location = where;
        }
    }
}
```

请注意，您应该添加对 `Microsoft.Maps.MapControl.WPF` 的引用。该模型将由控制器填充，您创建并命名为 `HomeController.cs`，并将清单 6-2 粘贴到其中。

***[清单 6-2](#_list2)*** 。控制器用地理位置数据填充模型类，并将数据传递给视图

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using MvcBingMapLocationByQuery.Models;
using Microsoft.Maps.MapControl.WPF;

namespace MvcBingMapLocationByQuery.Controllers
{
    public class HomeController : Controller
    {
        //
        // GET: /Home/

        public ActionResult Index()
        {
            var locations = GetLocations();
            return View(locations);
        }

        public List<GeoLocation> GetLocations()
        {
            var locations = new List<GeoLocation>();
            var loc1 = new Location(37.788302, -122.408513);
            var geoLoc1 = new GeoLocation("Union Square", "San Francisco", loc1);
            var loc2 = new Location(37.436703, -122.160273);
            var geoLoc2 = new GeoLocation("Stanford University", "Palo Alto", loc2);
            locations.Add(geoLoc1);
            locations.Add(geoLoc2);

            return locations;
        }

    }
}
```

最后，右键单击 `Index()` 函数声明，添加一个视图 `Index.ascx`。如第 5 章中的所示，您将需要为地理定位模型创建一个强类型视图。一旦创建完成，你就可以粘贴清单 6-3 中的。

***[清单 6-3](#_list3)*** 。索引。Ascx。显示带有图钉的地图，图钉指示查询字符串的结果位置

```cs
<%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl<List<MvcBingMapLocationByQuery.Models.GeoLocation>>" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
   <head>
      <title>Find a location by query</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script type="text/javascript"
src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>
      <script type="text/javascript">
          var map = null;
          var query;
          function getMap() {
              map = new Microsoft.Maps.Map(document.getElementById('myMap'), { credentials: 'Your
Bing Map Key' });
          }

          function findLocation() {
              query = '<%=Model[0].City%>';
              map.getCredentials(callSearchService);
              query = '<%=Model[1].City%>';
              map.getCredentials(callSearchService);

          }

          function callSearchService(credentials) {
              var searchRequest = 'http://dev.virtualearth.net/REST/v1/Locations/' + query +
'?output=json&jsonp=searchServiceCallback&key=' + credentials;
              var mapscript = document.createElement('script');
              mapscript.type = 'text/javascript';
              mapscript.src = searchRequest;
              document.getElementById('myMap').appendChild(mapscript)
          }

          function searchServiceCallback(result) {
              var output = document.getElementById("output");
              if (output) {
                  while (output.hasChildNodes()) {
                      output.removeChild(output.lastChild);
                  }
              }
              var resultsHeader = document.createElement("h5");
              output.appendChild(resultsHeader);

              if (result &&
              result.resourceSets &&
              result.resourceSets.length > 0 &&
              result.resourceSets[0].resources &&
              result.resourceSets[0].resources.length > 0) {
                  resultsHeader.innerHTML = "Bing Maps REST Search API  <br/>  Found location " + result.resourceSets[0].resources[0].name;
                  //var bbox = result.resourceSets[0].resources[0].bbox;
                  //var viewBoundaries = Microsoft.Maps.LocationRect.fromLocations(new Microsoft
.Maps.Location(bbox[0], bbox[1]), new Microsoft.Maps.Location(bbox[2], bbox[3]));
                  map.setView({ center: new Microsoft.Maps.Location(<%=Model[1].Location.
Latitude%>,<%=Model[1].Location.Longitude%>), zoom: 9 });
                  var location = new Microsoft.Maps.Location(result.resourceSets[0].resources[0].
point.coordinates[0], result.resourceSets[0].resources[0].point.coordinates[1]);
                  var pushpin = new Microsoft.Maps.Pushpin(location);
                  map.entities.push(pushpin);
              }
              else {
                  if (typeof (response) == 'undefined' || response == null) {
                      alert("Invalid credentials or no response");
                  }
                  else {
                      if (typeof (response) != 'undefined' && response && result && result
.errorDetails) {
                          resultsHeader.innerHTML = "Message :" + response.errorDetails[0];
                      }
                      alert("No results for the query");

                  }
              }
          }

      </script>
   </head>
   <body onload="getMap();">
      <div id='myMap' style="position:relative; width:1000px; height:500px;"></div>
      <div>
         <input type="button" value="FindLocation" onclick="findLocation();" />
      </div>
      <div id="output"></div>
   </body>
</html>
```

在函数`findLocations`中，我们获取查询名称“`San Francisco`”和“`Palo Alto`”，然后将这些名称传递给执行 REST 查询的函数`callSearchService`。最后，函数`searchServiceCallback`设置地图视图，并在 Location REST 查询返回的结果位置添加图钉。[图 6-1](#Fig1) 显示了这个示例应用的最终输出。

# 地理位置与路由

## 位置查询

![9781430261094_Fig06-01.jpg](img/9781430261094_Fig06-01.jpg)

[图 6-1](#_Fig1) 。旧金山和帕洛阿尔托 T3 的位置查询结果

我在哪里？

`GeoLocationProvider` 类将使用兼容的浏览器返回用户的当前位置，这些浏览器支持 W3C 地理位置 API (`http://dev.w3.org/geo/api/spec-source.html`)。在清单 6-2 中，我们提供了请求用户位置的代码。此代码清单和以前的视图清单之间的主要区别在于以下命令:

```cs
var geoLocationProvider = new Microsoft.Maps.GeoLocationProvider(map);
geoLocationProvider.getCurrentPosition();
```

***[清单 6-2](#_list2a)*** 。返回用户的当前位置并显示在地图上

```cs
<%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl<dynamic>" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
   <head>
      <title>Get location</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script type="text/javascript" src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>
      <script type="text/javascript">
          var map = null;

          function getMap() {
              map = new Microsoft.Maps.Map(document.getElementById('myMap'), { credentials: 'Your Bing Map Key' });
          }

          function getCurrentLocation() {
              var geoLocationProvider = new Microsoft.Maps.GeoLocationProvider(map);
              geoLocationProvider.getCurrentPosition();
              //alert('Current location set, based on your browser support for geo location API');
          }
     </script>
   </head>
   <body onload="getMap();">
      <div id='myMap' style="position:relative; width:1000px; height:500px;"></div>
      <div>
         <input type="button" value="GetCurrentLocation" onclick="getCurrentLocation();" />
      </div>
      <div id='output'> </div>
   </body>
</html>
```

我们实例化 `GeoLocationProvider` 类并用我们的地图初始化它。然后我们调用 `getCurrentPosition` 返回位置。在[图 6-2](#Fig2) 中，我们向您展示了生成的地图，假设用户位于斯坦福大学校园内。

![9781430261094_Fig06-02.jpg](img/9781430261094_Fig06-02.jpg)

[图 6-2](#_Fig2) 。用户的地理位置显示在阿炳地图上

## 路由

也许人们使用地图的最常见的任务之一是路由。Bing Maps 提供了一个 Routing REST API，可以返回各路点之间的路线指示。在本节中，我们将向您展示如何使用该 API 将其集成到您自己的地图应用中。您首先需要熟悉的是 Routing REST 查询字符串，如下所示:

```cs
var routeRequest = 'http://dev.virtualearth.net/REST/v1/Routes?wp.0=' + start + '&wp.1=' + end + '&routePathOutput=Points&output=json&jsonp=routeCallback&key=' + credentials;
```

您会注意到，查询字符串与进行位置查询的查询字符串非常相似。向`http://dev.virtualearth.net/REST/v1/Routes`发出请求，并通过航路点(`wp`)传递。在这种情况下，我们添加了两个路点，起点和终点。我们再次使用 JSON 响应对象。然后，查询字符串以与位置查询相同的方式传递给 javascript:

```cs
var mapscript = document.createElement('script');
mapscript.type = 'text/javascript';
mapscript.src = routeRequest;
document.getElementById('myMap').appendChild(mapscript);
```

### 路由查询应用示例

该示例将使用与位置查询示例应用相同的代码。该模型将与来自[清单 6-1](#list1) 的 `GeoLocation.cs` 模型相同，并且控制器将与[清单 6-2](#list2) 相同。主要的区别在于视图，它将从[清单 6-4](#list4) : 中粘贴过来

***[清单 6-4](#_list4)*** 。`Index.ascx`. View 显示带有路线说明的地图

# Bing Maps路线规划示例

```cs
<%@ Page Language="C#" Inherits="System.Web.Mvc.ViewPage<List<MvcBingMapRouting.Models.GeoLocation>>" %>

<!DOCTYPE html>

<html>
<head>
    <title>Find directions</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <script type="text/javascript" src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>
    <script type="text/javascript">
        var map = null;
        var end;
        var start;

        function getMap() {
            map = new Microsoft.Maps.Map(document.getElementById('myMap'), { credentials: 'Your Bing Map Key' });
        }

        function callRouteService(credentials) {
            var routeRequest = 'http://dev.virtualearth.net/REST/v1/Routes?wp.0=' + start + '&wp.1=' + end + '&routePathOutput=Points&output=json&jsonp=routeCallback&key=' + credentials;
            var mapscript = document.createElement('script');
            mapscript.type = 'text/javascript';
            mapscript.src = routeRequest;
            document.getElementById('myMap').appendChild(mapscript);
        }

        function routeCallback(result) {
            var output = document.getElementById("output");
            if (output) {
                while (output.hasChildNodes()) {
                    output.removeChild(output.lastChild);
                }
                var resultsHeader = document.createElement("h5");
                var resultsList = document.createElement("ol");
                output.appendChild(resultsHeader);
                output.appendChild(resultsList);
            }

            if (result && result.resourceSets && result.resourceSets.length > 0 && result.resourceSets[0].resources && result.resourceSets[0].resources.length > 0) {
                resultsHeader.innerHTML = "Bing Maps REST Route API  <br/>  Route from " + result.resourceSets[0].resources[0].routeLegs[0].startLocation.name + " to " + result.resourceSets[0].resources[0].routeLegs[0].endLocation.name;
                var resultsListItem = null;

                for (var i = 0; i < result.resourceSets[0].resources[0].routeLegs[0].itineraryItems.length; ++i) {
                    resultsListItem = document.createElement("li");
                    resultsList.appendChild(resultsListItem);
                    resultStr = result.resourceSets[0].resources[0].routeLegs[0].itineraryItems[i].instruction.text;
                    resultsListItem.innerHTML = resultStr;
                }
                var bbox = result.resourceSets[0].resources[0].bbox;
                var viewBoundaries = Microsoft.Maps.LocationRect.fromLocations(new Microsoft.Maps.Location(bbox[0], bbox[1]), new Microsoft.Maps.Location(bbox[2], bbox[3]));
                map.setView({ bounds: viewBoundaries });
                var routeline = result.resourceSets[0].resources[0].routePath.line;
                var routepoints = new Array();
                for (var i = 0; i < routeline.coordinates.length; i++) {
                    routepoints[i] = new Microsoft.Maps.Location(routeline.coordinates[i][0], routeline.coordinates[i][1]);
                }
                var routeshape = new Microsoft.Maps.Polyline(routepoints, { strokeColor: new Microsoft.Maps.Color(200, 0, 0, 200) });

                var startPushpinOptions = { anchor: new Microsoft.Maps.Point(10, 32) };
                var startPin = new Microsoft.Maps.Pushpin(new Microsoft.Maps.Location(routeline.coordinates[0][0], routeline.coordinates[0][1]), startPushpinOptions);

                var endPushpinOptions = { anchor: new Microsoft.Maps.Point(10, 32) };
                var endPin = new Microsoft.Maps.Pushpin(new Microsoft.Maps.Location(routeline.coordinates[routeline.coordinates.length - 1][0], routeline.coordinates[routeline.coordinates.length - 1][1]), endPushpinOptions);
                map.entities.push(startPin);
                map.entities.push(endPin);
                map.entities.push(routeshape);
            }

            else {
                if (typeof (result.errorDetails) != 'undefined') {
                    resultsHeader.innerHTML = result.errorDetails[0];
                }
                alert("No Route found");
            }
        }

        function getDirections() {
            start = '<%=Model[0].LocationName%>, ' + '<%=Model[0].City%>';
            end = '<%=Model[1].LocationName%>, ' + '<%=Model[1].City%>';
            map.getCredentials(callRouteService);
        }
    </script>
</head>
<body onload="getMap();">
    <div id='myMap' style="position: relative; width: 1000px; height: 500px;"></div>
    <div>
        <input type="button" value="GetDirections" onclick="getDirections();" />
    </div>
    <div id="output"></div>
</body>
</html>
```

在这个示例应用中，我们通过视图的两个路径点，旧金山的联合广场和帕洛阿尔托的斯坦福大学，以及它们相应的位置。视图解析这些位置，并请求各路点之间的路线指示。在`routeCallback()`中，用图钉将地图从一个航点填充到另一个航点，并绘制一个折线形状，通过连接路线沿线的点来反映路线方向。你会记得我们在第 5 章中讲述了如何绘制折线，现在你知道为什么了！该示例应用的结果将类似于[图 6-3](#Fig3)。

![9781430261094_Fig06-03.jpg](img/9781430261094_Fig06-03.jpg)

[图 6-3](#_Fig3)。旧金山联合广场和帕洛阿尔托斯坦福大学之间的路线指引

或者，您可以加载方向模块，而不是使用 REST 服务。

## 方向模块

使用方向模块，您还可以获得路线信息。在[清单 6-5](#list5)中，我们向你展示了如何使用该模块获取驾驶方向。为了使用该模块，您必须首先加载该模块。在功能`createDirections`中，您将找到加载方向模块的命令：

```cs
Microsoft.Maps.loadModule('Microsoft.Maps.Directions', { callback: createDrivingRoute })
```

然后，该命令调用创建航路点的函数，并将它们设置为路线的起点和终点。当然，沿途你可能会有额外的路点。本例使用与上例相同的起点和终点。你会注意到，你可以设置一个地址或特定的纬度和经度的路点。

[清单 6-5](#_list5)。使用方向模块创建行驶方向

```cs
<%@ Page Language="C#" Inherits="System.Web.Mvc.ViewPage<List<MvcBingMapsDirections.Models
.GeoLocation>>" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
   <head>
      <title>Create Driving Route</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script type="text/javascript" src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol
.ashx?v=7.0"></script>
      <script type="text/javascript">
          var map = null;
          var directionsManager;
          var directionsErrorEventObj;
          var directionsUpdatedEventObj;

          function getMap() {
              map = new Microsoft.Maps.Map(document.getElementById('myMap'), { credentials: 'Your
Bing Map Key' });
          }

          function createDirectionsManager() {

              if (!directionsManager)
              {
                  directionsManager = new Microsoft.Maps.Directions.DirectionsManager(map);
              }

              directionsManager.resetDirections();
              directionsErrorEventObj = Microsoft.Maps.Events.addHandler(directionsManager,
'directionsError' );
              directionsUpdatedEventObj = Microsoft.Maps.Events.addHandler(directionsManager,
'directionsUpdated');
          }

          function createDrivingRoute() {
              if (!directionsManager) { createDirectionsManager(); }
              directionsManager.resetDirections();
              // Set Route Mode to driving
              directionsManager.setRequestOptions({ routeMode: Microsoft.Maps.Directions.RouteMode
.driving });
              var Waypoint1 = new Microsoft.Maps.Directions.Waypoint({ address: '<%=Model[0]
.LocationName%>, <%=Model[0].City%>' });
              directionsManager.addWaypoint(Waypoint1);
              var Waypoint2 = new Microsoft.Maps.Directions.Waypoint({ location: new Microsoft.Maps
.Location(<%=Model[1].Location.Latitude%>, <%=Model[1].Location.Longitude%>) });
              directionsManager.addWaypoint(Waypoint2);
              // Set the element in which the itinerary will be rendered
              directionsManager.setRenderOptions({ itineraryContainer:
document.getElementById('directionsItinerary') });
              directionsManager.calculateDirections();
          }

          function createDirections() {
              if (!directionsManager) {
                  Microsoft.Maps.loadModule('Microsoft.Maps.Directions', { callback:
createDrivingRoute });
              }
              else {
                  createDrivingRoute();
              }
          }
      </script>
   </head>
  <body onload="getMap();">
      <div id='myMap' style="position:relative; width:1000px; height:500px;"></div>
      <div>
         <input type="button" value="CreateDrivingRoute" onclick="createDirections();" />
      </div>
      <div id='directionsItinerary'> </div>
   </body>
</html>
```

在[图 6-4](#Fig4)中，我们向您展示了生成的地图和方向。

![9781430261094_Fig06-04.jpg](img/9781430261094_Fig06-04.jpg)

[图 6-4](#_Fig4)。使用方向模块驾驶方向

您可能想获得步行或公交路线，而不是驾驶路线。有了方向模块，你也可以很容易地做到这一点。只需将路线模式从驾车改为步行或公交，如下所示：

## 交通

如果方向是关键的地图用例之一，那么检查交通信息就在那里。幸运的是，必应地图还提供了 REST 服务，可以快速方便地查询交通信息。像路由一样，Bing Maps AJAX 控件 v7 也提供了一个流量模块。如果您只想查看当前的交通状况，您可以为地图加载一个交通模块，如下所示:

```cs
var trafficLayer = new Microsoft.Maps.Traffic.TrafficLayer(map);
trafficLayer.show();
```

您需要使用 `map.setView()` 将地图视图设置为以感兴趣的特定区域为中心。在[清单 6-6](#list6) 中，我们向您展示了我们从模型传递给视图的给定位置的显示交通状况的完整列表。

***[清单 6-6](#_list6)*** 。在地图上显示给定位置的交通状况

```cs
<%@ Page Language="C#" Inherits="System.Web.Mvc.ViewPage<List<MvcBingMapTraffic.Models.GeoLocation>>" %>

<!DOCTYPE html>

<html>
   <head>
      <title>Add/Show Traffic Layer</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script type="text/javascript" src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>
      <script type="text/javascript">
          var map = null;
          function trafficModuleLoaded() {
              setMapView();
          }
          function loadTrafficModule() {
              Microsoft.Maps.loadModule('Microsoft.Maps.Traffic', { callback: trafficModuleLoaded });
          }
          function setMapView() {
              map.setView({ zoom: 10, center: new Microsoft.Maps.Location(<%=Model[0].Location
.Latitude%>,<%=Model[0].Location.Longitude%>) })
          }
          function getMap() {
              map = new Microsoft.Maps.Map(document.getElementById('myMap'),
{ credentials: 'At_LKBdN_d_G9Y6N53J-GtmMY8ZB-1iEc8hMlwoq6tlNldu-nkGkDPMnaye_a6XT' });
              loadTrafficModule();
          }
          function showTrafficLayer() {

              var trafficLayer = new Microsoft.Maps.Traffic.TrafficLayer(map);
              // show the traffic Layer
              trafficLayer.show();
          }
      </script>
   </head>
 <body onload="getMap();">
      <div id='myMap' style="position:relative; width:1000px; height:500px;"></div>
      <div>
         <input type="button" value="ShowTrafficLayer" onclick="showTrafficLayer();" />
      </div>
      <div id='output'> </div>
   </body>
</html>
```

在[图 6-5](#Fig5) 中，我们向你展示了旧金山联合广场周围的交通状况。

![9781430261094_Fig06-05.jpg](img/9781430261094_Fig06-05.jpg)

[图 6-5](#_Fig5) 。给定位置的交通状况

有时你会想得到具体的交通事故。例如，您可能想要确定是否发生了交通事故或正在施工。Traffic REST API 允许您查询这些信息。基本查询如下所示:

检索交通信息的 REST 查询如下:

```cs
var trafficRequest = 'http://dev.virtualearth.net/REST/v1/Incidents/' + latitude1 + ',' + longitude1
+ ',' + latitude2 + ',' + longitude2 + '?key=' + credentials;
```

在上面的查询中，我们指定了一个边界框，我们希望返回该边界框的交通事件。除了地图区域，还有许多其他可选字段可以包含在查询中:

*   `includeLocationCodes` :布尔型参数，默认为 `false`。它返回位置代码，提供预定义的路段交通信息。

*   `严重程度`:表示事件的严重程度。返回值从 1(低影响)到 4(严重)

*   `Type` :指定要返回的交通事件的类型。有 11 种不同的类型:

1.  事故

2.  拥挤

3.  残疾车辆

4.  公共交通

5.  多方面的

6.  其他新闻

7.  计划事件

8.  道路危险

9.  建筑

10.  警报

11.  天气

JSON 响应示例如下:

```cs
{
   "authenticationResultCode":"ValidCredentials",
   "brandLogoUri":"http:\/\/dev.virtualearth.net\/Branding\/logo_powered_by.png",
   "copyright":"Copyright © 2011 Microsoft and its suppliers. All rights reserved. This API cannot be accessed and the content and any results may not be used, reproduced or transmitted in any manner without express written permission from Microsoft Corporation.",
   "resourceSets":[
      {
         "estimatedTotal":131,
         "resources":[
            {
               "__type":"TrafficIncident:http://schemas.microsoft.com/search/local/ws/rest/v1",
               "point":{
                  "type":"Point",
                  "coordinates":[
                     38.85135,
                     -94.34033
                  ]
               },
               "congestion":"",
               "description":"MO-150 is closed between 5th Ave S and Court Dr - construction",
               "detour":"",
               "end":"\/Date(1310396400000)\/",
               "incidentId":210546697,
               "lane":"",
               "lastModified":"\/Date(1309391096593)\/",
               "roadClosed":true,
               "severity":3,
               "start":"\/Date(1307365200000)\/",
               "type":9,
               "verified":true
            },
            {
               "__type":"TrafficIncident:http://schemas.microsoft.com/search/local/ws/rest/v1",
               "point":{
                  "type":"Point",
                  "coordinates":[
                     38.85872,
                     -94.54638
                  ]
               },
               "congestion":"",
               "description":"Botts Rd is closed between Andrews Rd and 142nd St - construction",
               "detour":"To go north take US-71 NB to 140th St and go west on 140th St to access Botts Rd- To go south continue west on MO-150 to Thunderbird Rd to 149th St",
               "end":"\/Date(1315244760000)\/",
               "incidentId":191097424,
               "lane":"",
               "lastModified":"\/Date(1309391096593)\/",
               "roadClosed":true,
               "severity":1,
               "start":"\/Date(1295704800000)\/",
               "type":9,
               "verified":true
            }
         ]
      }
   ],
   "statusCode":200,
   "statusDescription":"OK",
   "traceId":"38491198bf6a42f5b7e60c18aa08ec02"
}
```

或者，通过将输出参数指定为`(o=xml)`，您可以接收 xml 输出。

### 主题化

您可能希望将最新的必应地图站点设计应用到自己的应用中。为此，您将使用主题模块。与其他模块一样，您将使用`loadModule()`命令加载主题模块。我们已经在第 5 章的[中向你展示了如何添加图钉](05.html)，但是你也可以使用主题模块添加图钉。在[清单 6-7](#list7)中，我们展示了如何为给定位置添加图钉和信息框。下面的代码在给定的位置放置一个图钉，并添加一个包含兴趣点名称的信息框。同样，我们使用了与本章中所有其他示例应用相同的模型和控制器，因此您不会对图 6-6 中显示的位于联合广场和斯坦福大学的图钉感到惊讶。将鼠标悬停在其中一个图钉上时，会出现信息框。

[清单 6-7](#_list7)。添加图钉和信息框的主题模块。

# 构建您自己的模块

到目前为止，我们已经向您展示了如何使用 Bing Maps AJAX control 为您提供的现成模块。其中一个很好的特性是，您可以构建自己的模块，并将它们包含在您的 web 应用中。

你要做的第一件事是构建模块本身。在[清单 6-8](#_list8) 中，我们已经编写了一个简单的 javascript 模块，它采用四个位置，并使用这些位置作为顶点绘制一个多边形。

## 清单 6-8：自制模块，为给定位置绘制多边形

```cs
// polygonmodule.js

function PolygonModule(map)
{
   // Draw a polygon using the given locations as vertices
   this.drawPolygon = function(location0, location1, location2, location3)
       {
           // Initialize the polygon locations
           var points = new Array(5);
           points[0] = location0;
           points[1] = location1;
           points[2] = location2;
           points[3] = location3;
           points[4] = location0;
           var polyline = new Microsoft.Maps.Polyline(points, null);

           map.entities.push(polyline);

       }
}
Microsoft.Maps.moduleLoaded('PolygonModule');
```

这个模块有一个函数 `drawPolygon` 用来绘制实际的多边形。模块的最后一行是微软的 `Microsoft.Maps.moduleLoaded('PolygonModule')`，它对于调用主代码的回调函数是必不可少的。这个模块现在必须托管在你选择的网络服务器上。

接下来，您必须注册模块:

```cs
Microsoft.Maps.registerModule("PolygonModule", "http://YourWebServer/polygonmodule.js");
```

然后，您可以像加载预构建模块一样加载模块:

```cs
Microsoft.Maps.loadModule("PolygonModule", { callback: myModuleLoaded });
```

```cs
<%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl<List<MvcBingMapTheming.Models
.GeoLocation>>" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
                <head>
                <title>Load map with navigation bar module</title>
                <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
                <script type="text/javascript" src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol
.ashx?v=7.0"></script>
                <script type="text/javascript">
                    var map = null;
                    function getMap() {
                        Microsoft.Maps.loadModule('Microsoft.Maps.Themes.BingTheme', {
                            callback: function () {
                                map = new Microsoft.Maps.Map(document.getElementById('myMap'),
                        {
                            credentials: 'Your Bing Maps Key,
                            theme: new Microsoft.Maps.Themes.BingTheme()
                        });
                                var pin1 = new Microsoft.Maps.Pushpin(new Microsoft.Maps
.Location(<%=Model[0].Location.Latitude%>,<%=Model[0].Location.Longitude%>), null);
                                map.entities.push(pin1);
                                map.entities.push(new Microsoft.Maps.Infobox(new Microsoft.Maps
.Location(<%=Model[0].Location.Latitude%>,<%=Model[0].Location.Longitude%>), { title: '<%=Model[0]
.LocationName%>', description: 'description here', pushpin: pin1 }));
                                var pin2 = new Microsoft.Maps.Pushpin(new Microsoft.Maps.
Location(<%=Model[1].Location.Latitude%>,<%=Model[1].Location.Longitude%>), null);
                                map.entities.push(pin2);
                                map.entities.push(new Microsoft.Maps.Infobox(new Microsoft.Maps.
Location(<%=Model[1].Location.Latitude%>,<%=Model[1].Location.Longitude%>), { title: '<%=Model[1].
LocationName%>', description: 'description here', pushpin: pin2 }));
                                map.setView({ center: new Microsoft.Maps.Location(<%=Model[0].
Location.Latitude%>,<%=Model[0].Location.Longitude%>), zoom: 10});
                            }
                        });
                    }
                </script>
                </head>
                <body onload="getMap();">
                <div id='myMap' style="position:relative; width:1000px; height:500px;"></div>
                </body>
</html>
```

![9781430261094_Fig06-06.jpg](img/9781430261094_Fig06-06.jpg)

[图 6-6](#_Fig6) 。使用主题模块添加图钉和信息框

最后，您可以调用该模块。我们使用旧金山的联合广场作为我们的位置，就像我们在第五章中学习如何画多边形一样。不出所料，生成的地图看起来和在[第五章](05.html)中的一样，尽管使用了绘图多边形模块，正如你在[图 6-7](#Fig7) 中看到的。这个例子有点傻，因为它抽象了一个不需要抽象的函数，但是我们保持了它的简单性，所以代码清单很容易理解。视图的完整代码清单在`代码清单 6-9`中。

![9781430261094_Fig06-07.jpg](img/9781430261094_Fig06-07.jpg)

[图 6-7](#_Fig7) 。使用`代码清单 6-8`中的多边形模块在联合广场周围绘制多边形

[`清单 6-9`](#_list9) 。调用自定义模块

```cs
<%@ Page Language="C#" Inherits="System.Web.Mvc.ViewPage<List<MvcBingMapsModules.Models.GeoLocation>>" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html>
   <head>
      <title></title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8">

      <script type="text/javascript"
src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>

      <script type="text/javascript">

          var map;

          function myModuleLoaded() {
              var polygonModule = new PolygonModule(map);
              polygonModule.drawPolygon(new Microsoft.Maps.Location(37.788327, -122.408447),
                  new Microsoft.Maps.Location(37.788531, -122.406837),
                  new Microsoft.Maps.Location(37.787607, -122.406676),
                  new Microsoft.Maps.Location(37.787412, -122.408264));

              map.setView({zoom: 15, center: new Microsoft.Maps.Location(<%=Model[0].Location
.Latitude%>,<%=Model[0].Location.Longitude%>) })
          }

          function GetMap() {
              // Initialize the map
              var options = { credentials: "Your Bing Map Key" };
              map = new Microsoft.Maps.Map(document.getElementById('mapDiv'), options);

              // Register and load the arrow module
              Microsoft.Maps.registerModule("PolygonModule", "http://YourWebServer/polygonmodule.js");
              Microsoft.Maps.loadModule("PolygonModule", { callback: myModuleLoaded });

          }

      </script>
   </head>
   <body onload="GetMap();">
      <div id='mapDiv' style="position:relative; width:1000px; height:500px;"></div>
   </body>
</html>
```

## 包扎

在本章中，您学习了如何在基于 web 的应用中使用必应地图完成更多工作。路由、地理定位和交通信息查询都已经成为地图的基本用例。我们向您展示了如何使用`REST`服务或`AJAX`控制模块来实现这一点。模块的美妙之处在于必应地图允许你建立自己的模块。在后续章节中，你将学习如何为其他平台(如 Windows Phone)创建必应地图应用。