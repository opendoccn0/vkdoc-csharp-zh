# 3. RESTful API

到目前为止，你一直在学习网络相关的底层概念。不过，网络编程大部分是在应用层完成的。这是 OSI 模型的最顶层，如图 3-1 所示，你的游戏就位于这一层。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig1_HTML.jpg](img/504537_1_En_3_Fig1_HTML.jpg)

图 3-1

OSI 七层网络模型

你的游戏可能会利用某种形式的网络服务来获取数据，例如排行榜、好友列表等。

`UnityWebRequest` 类可用于连接网络服务器并执行网络请求。虽然你也可以使用 `Sockets` 或 `TcpClient` 编写自己的代码来实现，但由于这个类已经存在并提供了你所需的许多功能，最好还是直接使用它。除此之外，它还可以通过所谓的 RESTful API 从网页获取数据。

## 什么是 RESTful API？

简单来说，RESTful API 是一种让客户端使用网络 URL（统一资源定位符）请求数据的方式，并且服务器可以以已知格式对请求给出响应。客户端可以使用 `GET`、`PUT` 和 `DELETE` 等 HTTP 动词对数据执行操作。这与典型的 CRUD（创建、读取、更新和删除）操作相匹配，例如获取排行榜数据、保存或替换玩家状态、以及删除存档槽位等。这意味着客户端不必与服务器使用同一种语言编写。由于请求使用 URL 和标准的 HTTP 消息，因此无需打开额外的端口。开发者只需要能够请求一个网页来读取或写入信息即可。

REST 是 *表述性状态转移* 的缩写。API 是 *应用程序编程接口* 的缩写。只要客户端和服务器就消息（请求及其响应的格式）以及如何使用 HTTP 发起这些请求达成一致，双方就能理解彼此传递的消息。

> **注意**
>
> REST 是一个概念；它并不定义 API。每个服务的 API 都是不同的。

如图 3-2 所示，使用 RESTful 调用向网站发起一个请求。返回的响应是一个 JSON 字符串。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig2_HTML.jpg](img/504537_1_En_3_Fig2_HTML.jpg)

图 3-2

一个 RESTful 请求和响应，展示了针对排行榜的 `GET` 请求以及返回的 JSON 响应

### RESTful 请求

每个用于访问 RESTful API 的 URL 都被称为一个 *请求*，它由四部分组成：

- 端点

- 方法

- 标头

- 数据，也称为主体

#### 端点

这是构成你所需数据请求的 URL。它有些随意，取决于 API 的创建者，但遵循以下结构：

```
https://server/path/feature/sub-feature
```

例如：

```
https://api.example.com/games/leaderboard
```

还有一个根端点。这是 API 的起始点，通常包含协议。例如：

```
https://api.example.com
```

#### 方法

路径是根端点之后的部分。例如：

```
/games/leaderboard
```

你需要查看服务的 API 文档，了解它提供的路径。例如，Steam API 在 [`https://developer.valvesoftware.com/wiki/Steam_Web_API`](https://developer.valvesoftware.com/wiki/Steam_Web_API) 上有详尽的文档。你可以将路径视为普通程序中的函数和方法。

有时 API 文档中的路径会指定一个冒号。这意味着你应该在那里填入一个值。例如，假设你的服务为许多游戏提供排行榜。你可能会在文档中看到如下定义的路径：

```
/games/:gamename/leaderboard
```

要访问你名为“Jump Game”的游戏的排行榜，你可能会有一个如下所示的路径：

```
/games/jump-game/leaderboard
```

#### 标头

标头为客户端和服务器提供额外信息。标头可用于多种目的，包括身份验证和为接收设备提供额外的元数据。

HTTP 标头是属性-值对，用冒号分隔。以下示例显示了一个将内容标识为 JSON 字符串的标头：

```
Content-Type: application/json
```

#### 数据

数据有时被称为主体或消息。它包含你想要发送到服务器的信息。此选项仅用于 `POST`、`PUT`、`PATCH` 和 `DELETE` 请求。示例如表 3-1 所示。

表 3-1

HTTP 动词及其用途

| HTTP 动词 | 用途 |
| --- | --- |
| `POST` | 在服务器上创建新内容，例如当玩家首次登录时。 |
| `PUT` | 创建或更新。可用于将玩家状态保存到服务器。 |
| `PATCH` | 更新少量信息。例如，当玩家更新密码时。 |
| `DELETE` | 从游戏中移除某些内容。例如，当玩家删除其账户时。 |

### RESTful 响应

响应的格式因服务而异，但通常格式化为 JSON 字符串。可以使用 JSON 解析器（例如 Unity 的 `JsonUtility` 类提供的解析器）轻松地将此字符串转换为类。

响应还可以包含额外的 HTTP 标头。这些与客户端/服务器请求的 HTTP 标头相同。更多信息请参见 [`https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)。

### 身份验证与限制

你应该尊重 API 提供者设定的限制。他们通常会将你限制在每分钟几百次调用。如果调用次数超过这个限制，并且屡次违规，你可能会被该服务封禁。

RESTful API 提供者还希望确保只有授权用户才能访问其服务。这意味着你很可能需要经历某种身份验证过程，例如 *OAuth*，或者提供一个作为 URL 一部分的令牌，通常称为 *API 令牌*，用于唯一标识你的应用程序。令牌通常采用大十六进制数的形式：

```
42dca02c33584aa783280d83d5e01d04
```

主要区别在于谁拥有使用网站的权限。使用 OAuth 时，用户必须使用用户名和密码向 Google、Facebook、Twitter 或 OpenID 等提供者验证自己的身份。结果是他们会收到一个令牌，用于与远程服务器通信。该令牌对用户是唯一的。

在客户端应用程序拥有授权的情况下，API 密钥就成为了令牌。该令牌对应用程序是唯一的。

> **注意**
>
> 始终确保令牌和密码的安全！不要让令牌落入坏人之手！

在本章后面详述的天气应用程序中，你将使用 `OpenWeatherMap` 更简单的 API 令牌方法，而不是 OAuth。

## `UnityWebRequest` 类

通过 `UnityWebRequest` 类，可以实现对远程网站的读写操作。你无需直接创建 `UnityWebRequest` 类的实例，而是使用 `Get()` 方法并传入 RESTful API 端点的 URL。

由于 `UnityWebRequest` 类具有异步特性，通常会在协程中使用。发起请求后，将在未来某个时刻收到该请求的响应。

Unity 中的普通函数必须完全执行完毕后，其他操作才能继续。如果某个函数耗时较长，就会影响游戏的性能。为解决此问题，Unity 引入了协程。这类函数在需要等待超过一帧时间才能完成时，会将控制权交还给 Unity。当函数再次被调用时，它会从上次中断的地方继续执行。更多详情请参阅 [`https://docs.unity3d.com/Manual/Coroutines.html`](https://docs.unity3d.com/Manual/Coroutines.html)。

错误处理通过检查请求操作完成后的 `isNetworkError` 和 `isHttpError` 属性来实现。错误文本包含在请求实例的 `error` 属性中。

响应内容位于网络请求的 `downloadHandler` 的 `text` 属性中。这是纯 C# 代码，无需进一步处理。响应通常采用 JSON 格式，因此只需使用 `JsonUtility.FromJson<T>()` 即可轻松从中创建类。

### 获取文本

清单 3-1 演示了如何获取网页内容。本例中获取的是 Google 首页。该脚本可以附加到游戏对象上（如空白项目中的主摄像机）并运行。

```
# 使用 UnityWebRequest 从网络获取数据

## 基础示例

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;
public class FetchGoogle : MonoBehaviour
{
IEnumerator Start()
{
UnityWebRequest request = UnityWebRequest.Get("https://www.google.com/");
yield return request.SendWebRequest();
if (request.result == UnityWebRequest.Result.Success)
{
Debug.Log(request.downloadHandler.text);
}
else
{
Debug.Log(request.error);
}
}
}
```

清单 3-1 使用 `UnityWebRequest` 从网络获取 Google 首页

`Start()` 方法是一个协程，在网络请求等待响应时不会阻塞游戏。`SendWebRequest()` 方法返回一个枚举器，当发生错误或接收到数据时，该枚举器会退出。

在本例中，如果发生错误，错误信息会打印到控制台。如果返回了数据，数据内容也会打印到控制台，如图 3-3 所示。这是 Google 首页的 HTML——即屏幕中间带有搜索框的那个页面。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig3_HTML.jpg](img/504537_1_En_3_Fig3_HTML.jpg)

图 3-3 `FetchGoogle` 脚本的输出，显示了 Google 首页的 HTML 内容

> **注意**
> 每个资源都需要一个请求。如果你正在构建一个 Web 服务器，则需要为 HTML 页面、每张图片、每个样式表和每个 JavaScript 文件发出多个请求，才能完整显示页面。

## 获取图片

`UnityWebRequest` 类可用于返回图片。以下示例从维基共享资源获取 Unity 标志，如图 3-4 所示。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig4_HTML.jpg](img/504537_1_En_3_Fig4_HTML.jpg)

图 3-4 维基共享资源网站上显示的 Unity 标志

### 创建项目

按以下步骤创建项目：

1. 从 Unity Hub 创建一个名为 `Fetch Example` 的新 2D 项目。
2. 在场景中添加一个名为 `Logo` 的空 `GameObject`。
3. 为 `Logo GameObject` 添加一个 `SpriteRenderer` 组件。
4. 在 `Assets` 中创建一个名为 `Scripts` 的新文件夹。
5. 在 `Scripts` 文件夹中，创建一个名为 `FetchLogo` 的 C# 脚本。
6. 使用“添加组件”按钮或将脚本拖拽到 `Logo` 上，将 `FetchLogo` 脚本附加到 `Logo`。

`GameObject` 的组件列表应如图 3-5 所示。保存场景。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig5_HTML.jpg](img/504537_1_En_3_Fig5_HTML.jpg)

图 3-5 添加到游戏对象的组件列表

### 使用 UnityWebRequestTexture

`UnityWebRequest` 类是一组用于从远程网站下载数据的类之一。要下载图片，请使用 `UnityWebRequestTexture` 类。

打开 `FetchLogo` 脚本，将其修改为如清单 3-2 所示。

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;
public class FetchLogo : MonoBehaviour
{
IEnumerator Start()
{
string url = "https://upload.wikimedia.org/wikipedia/commons/8/8a/Official_unity_logo.png";
var request = UnityWebRequestTexture.GetTexture(url);
yield return request.SendWebRequest();
if (request.result == UnityWebRequest.Result.Success)
{
var textureHandler = request.downloadHandler as DownloadHandlerTexture;
Texture2D texture = textureHandler.texture;
SpriteRenderer = GetComponent();
var rect = new Rect(0, 0, texture.width, texture.height);
spriteRenderer.sprite = Sprite.Create(texture, rect, Vector2.zero);
}
else
{
Debug.Log(request.error);
}
}
}
```

清单 3-2 使用 `UnityWebRequestTexture` 从网站获取图片

这里没有使用获取文本时所用的 `Get()` 方法，而是使用了 `GetTexture()` 方法。该方法返回一个 `UnityWebRequestTexture` 实例，但实际返回的是 `UnityWebRequest` 类型的对象。为了获取纹理，你需要进行一些类型转换才能得到所需的类型。

从 `UnityWebRequest` 返回的下载处理器是一个标准的 `DownloadHandler` 实例。然而，在将 `UnityWebRequestTexture` 的 `downloadHandler` 属性转换为 `DownloadHandlerTexture` 类后，我们就可以访问 `downloadHandler` 的 `texture` 属性。

然后，只需创建一个 `Sprite` 对象并传入下载的纹理即可。运行时，图片会被下载并构建精灵，如图 3-6 所示。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig6_HTML.jpg](img/504537_1_En_3_Fig6_HTML.jpg)

图 3-6 从远程站点下载后，Unity 标志显示在游戏中

### 获取其他类型

通过使用相应的 `UnityWebRequest` 类和关联的 `DownloadHandler`，可以从网站下载其他资源：

- 音频 – `UnityWebRequestMultimedia`/`DownloadHandlerAudioClip`
- 资源包 – `UnityWebRequestAssetBundle`/`DownloadHandlerAssetBundle`
- 文本 – `UnityWebRequest`/`DownloadHandler`
- 纹理 – `UnityWebRequestTexture`/`DownloadHandlerTexture`

资源包可以将资源分组在一起。典型用途包括纹理包和可下载内容（DLC）。

## 天气应用程序

在本章中，你将构建一个功能完整的应用程序，该程序使用远程站点提供的数据。通过 RESTful API 访问数据，并且需要一个令牌。

*OpenWeather* 项目提供准确的天气预报数据，并拥有一个可用于构建自己应用程序的 API。该网站位于 [`https://openweathermap.org/`](https://openweathermap.org/)，如图 3-7 所示。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig7_HTML.jpg](img/504537_1_En_3_Fig7_HTML.jpg)

图 3-7 OpenWeather 首页

### 注册并获取 API 密钥

开始之前，你需要获取一个 API 密钥。该密钥将用于你所有的查询。要获取密钥，你首先需要在该网站注册一个账户。为此，请找到页面顶部的“登录”菜单选项，然后点击“创建账户”链接。这将带你进入注册页面，如图 3-8 所示。

完成后，你会收到一封确认邮件，发送到你提供的邮箱地址。别忘了验证你的邮箱地址！

> **注意：** OpenWeather 在创建有效密钥期间，可能需要长达两个小时才能收到确认回复。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig8_HTML.jpg](img/504537_1_En_3_Fig8_HTML.jpg)

图 3-8 OpenWeather 注册页面

登录后，你将进入账户首页。点击图 3-9 中所示的“API 密钥”链接。
```

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig9_HTML.jpg](img/504537_1_En_3_Fig9_HTML.jpg)

*图 3-9：方框中显示的“API 密钥”链接*

默认情况下，系统会为你定义一个名为 `default` 的 API 密钥。你可以将其编辑为你喜欢的任何名称，例如你的应用程序名称。不过，最重要的部分是密钥本身。当你调用 API 时，将使用此密钥来验证你的应用程序。图 3-10 显示了我已重命名为“Unity Net Book”的 API 密钥。该名称更多是为你提供助记功能，在调用 API 时并非必需。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig10_HTML.jpg](img/504537_1_En_3_Fig10_HTML.jpg)

*图 3-10：默认 API 密钥已重命名为 Unity Net Book*

**注意：** 每个新应用程序都需要一个不同的 API 密钥。

### 用户界面

应用程序的用户界面如图 3-11 所示，包含一个允许用户输入城市和国家/地区的文本框、一个获取数据的按钮，以及一个在摄氏度和华氏度之间切换的按钮。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig11_HTML.jpg](img/504537_1_En_3_Fig11_HTML.jpg)

*图 3-11：显示纽约市五天预报的应用程序*

此项目的资源可通过点击位于 [`www.apress.com/9781484273579`](http://www.apress.com/9781484273579) 的“下载源代码”按钮获取。其中包括天气图标的图片、每日的预制件以及字体。

### 创建项目

请按照以下说明创建基本的 `WeatherApp` 项目：

1.  在 Unity Hub 中创建一个新的空白 2D 项目，命名为 `weather-app`。

2.  从 GitHub 仓库的资源文件夹中导入 `weather-application.unitypackage`，以获取预制件、图片、字体和起始场景。

#### 导入 weather-application.unitypackage

在 Unity 编辑器中，从主菜单中选择“资源” ➤ “导入包” ➤ “自定义包”。在“导入包”对话框中，找到 `weather-application.unitypackage` 并打开它。图 3-12 显示了该包的内容。这些文件将被添加到空白项目中。点击对话框右下角的“导入”按钮，将这些文件添加到你的项目中。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig12_HTML.jpg](img/504537_1_En_3_Fig12_HTML.jpg)

*图 3-12：显示 weather-package.unitypackage 内容的“导入 Unity 包”窗口*

### OpenWeather 每日预报端点

OpenWeather 每日预报端点允许客户端从系统请求最多 16 天的天气数据。端点文档位于 [`https://openweathermap.org/forecast16`](https://openweathermap.org/forecast16)。API 文档指出端点位于：

```
https://api.openweathermap.org/data/2.5/forecast/daily
```

该端点接收三个参数，这些参数将通过 HTTP 查询字符串传递给方法，你需要提供这些参数才能获取数据。

查询字符串是一组键值对，出现在网址的问号（`?`）字符之后。键和值用等号（`=`）分隔。查询字符串并不安全，因为它们是网址的一部分，并以纯文本形式发送。

这三个参数是：

*   `q` – 地点的城市和国家/地区代码。

*   `cnt` – 要返回的天数。在你的示例中，将其设置为 `5`。

*   `appid` – 应用程序的 API 密钥。

要请求波士顿未来五天的预报，URL 将如下所示（API 密钥已截断）：

```
https://api.openweathermap.org/data/2.5/forecast/daily?q=Boston&cnt=5&appid=dc54fac
```

可以使用 CURL 命令测试 API。Curl 代表 *客户端 URL*，用于在命令行从网站下载资源。因此，它非常适合测试 API。打开一个终端窗口或 DOS 提示符。在提示符下，按如下方式输入命令。不要忘记将你的 `appid` 更改为你应用程序的 ID：

```
$ curl "https://api.openweathermap.org/data/2.5/forecast/daily?q=Boston&cnt=5&appid=dc54fac"
```

查询（`q`）必须进行 URL 编码。这意味着字符串中的空白字符将被删除，有问题的字符将被替换为 HTML 实体。例如，空格变为加号（`+`）。示例显示了两行——普通文本后跟 URL 编码版本：

```
Niagara Falls, Ontario
Niagara+Falls%2c+Ontario
```

.NET 框架的 `HttpUtility` 类有一个名为 `UrlEncode()` 的方法，它接受一个字符串并返回 URL 编码版本：

```
var urlEncodedCity = HttpUtility.UrlEncode(city);
```

### 获取数据

通过包导入基本项目后，你需要创建额外的脚本，这些脚本将：

*   提供类来解码从 API 调用接收的 JSON 消息

*   使用通用函数进行 API 调用

*   在用户点击“获取”按钮时发送请求

让我们从创建所需的脚本文件开始。在 Unity 编辑器的“项目”视图中，打开 `Scripts` 文件夹并添加以下 C# 脚本文件：

*   `FetchResults`

*   `OpenWeatherMapAPI`

然后在 `Scripts` 中创建一个名为 `Serialization` 的新文件夹。在 `Serialization` 文件夹内创建以下 C# 脚本文件：

*   `ResponseContainer`

*   `ResponseItem`

*   `ResponseTemperature`

*   `WeatherItem`

最后四个 C# 脚本文件将保存来自服务器的响应。现在，你的项目应该看起来像图 3-13 所示的层次结构。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig13_HTML.jpg](img/504537_1_En_3_Fig13_HTML.jpg)

*图 3-13：天气应用程序的项目层次结构*

### 序列化类

`Scripts/Serialization` 中的序列化类只是普通的类，包含将被数据填充的公共字段。

**注意：** Unity 的 `JsonUtility` 只能序列化/反序列化公共字段。不要为你的序列化类使用属性！

数据的形状（即字段名称和类结构）由应用程序决定。以 `OpenWeather` 的每日预报为例，其数据形状定义在 [`https://openweathermap.org/forecast16#JSON`](https://openweathermap.org/forecast16%2523JSON) 中，图 3-14 展示了其中的一部分。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig14_HTML.jpg](img/504537_1_En_3_Fig14_HTML.jpg)

**图 3-14** – 示例展示了使用 OpenWeather API 进行每日预报时，API 端点返回的数据形状

日期（`dt`）、`sunrise` 和 `sunset` 字段的长度为 10 位数字。这些值是从 1970 年 1 月 1 日午夜开始经过的秒数。稍后你将在 `UnixTimeToDateTime()` 函数中学习如何创建一个函数，将它们转换为人类可读的格式。

根据这个层次结构，你可以绘制一个图表来表示每个类的父子关系，如图 3-15 所示。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig15_HTML.jpg](img/504537_1_En_3_Fig15_HTML.jpg)

**图 3-15** – OpenWeather API 调用返回的响应消息的父子关系

`ResponseContainer` 是从服务器接收到的消息。每个 `ResponseItem` 代表一周中的一天。

这个层次结构中的叶节点是我称之为 `WeatherItem` 的类，它在代码清单 3-3 中定义。

```
using System;
[Serializable]
public class WeatherItem
{
    public int id;
    public string main;
    public string description;
    public string icon;
}
```

**代码清单 3-3** – `WeatherItem` 脚本

这个类包含用于直观表示天气的图标以及天气本身的描述。与 `WeatherItem` 类配对的是 `ResponseTemperature` 类，如代码清单 3-4 所示。不出所料，它包含了一天中各时段的温度。API 返回的温度单位是开尔文。你将编写一个名为 `ToHumanTemperature()` 的函数，将温度从开尔文转换为摄氏度或华氏度。

**注意：** 零开尔文大约相当于零下 273 摄氏度或零下 460 华氏度！

```
using System;
[Serializable]
public class ResponseTemperature
{
    public float day;
    public float night;
    public float min;
    public float max;
    public float eve;
    public float morn;
}
```

**代码清单 3-4** – `ResponseTemperature` 脚本

每日温度、图标和描述包含在 `ResponseItem` 类中，如代码清单 3-5 所示。它除了表示当天的日出和日落时间外，还代表单日的结果。

```
using System;
[Serializable]
public class ResponseItem
{
    public long dt;
    public ResponseTemperature temp;
    public WeatherItem[] weather;
    public long sunrise;
    public long sunset;
}
```

**代码清单 3-5** – `ResponseItem` 脚本

`dt`、`sunrise` 和 `sunset` 字段不是 `DateTime` 格式。这是因为 `OpenWeatherMap` API 返回的时间是所谓的 UNIX 纪元时间。这是自 1970 年 1 月 1 日午夜以来的秒数。

最后，实际的消息本身在代码中表示为 `ResponseContainer`，如代码清单 3-6 所示。它包含一个 `ResponseItem` 实例的集合以及请求的天数计数。

```
using System;
[Serializable]
public class ResponseContainer
{
    public string cod;
    public float message;
    public int cnt;
    public ResponseItem[] list;
}
```

**代码清单 3-6** – `ResponseContainer` 脚本

现在可序列化的类已经定义好了，你可以看看如何创建一个 `MonoBehaviour`，它查询特定位置的 `OpenWeather` 端点并将结果返回给调用者。

### 调用 API

与前面的示例一样，你将使用 `UnityWebRequest` 类从远程服务器获取数据。`JsonUtility.FromJson<T>()` 用于从 JSON 响应创建 `ResponseContainer`。

有一个可通过 Unity 编辑器设置的公开字段用于 API 密钥。你需要自己提供该密钥。整个类如代码清单 3-7 所示。

```
using System.Collections;
using System.Web;
using UnityEngine;
using UnityEngine.Networking;

public class OpenWeatherMapAPI : MonoBehaviour
{
    private static readonly string ApiBaseUrl = "https://api.openweathermap.org/data/2.5/forecast/daily?q={0}&cnt=5&appid={1}";

    [Tooltip("允许访问 OpenWeatherMap API 的密钥")]
    public string apiKey;

    public ResponseContainer Response { get; private set; }

    public IEnumerator GetForecast(string city)
    {
        Response = null;
        string urlEncodedCity = HttpUtility.UrlEncode(city);
        string url = string.Format(ApiBaseUrl, urlEncodedCity, apiKey);

        UnityWebRequest webRequest = UnityWebRequest.Get(url);
        yield return webRequest.SendWebRequest();

        if (webRequest.result == UnityWebRequest.Result.Success)
        {
            string json = webRequest.downloadHandler.text;
            Response = JsonUtility.FromJson<ResponseContainer>(json);
        }
        else
        {
            Debug.Log(webRequest.error);
        }
    }
}
```

**代码清单 3-7** – `OpenWeatherMapAPI` MonoBehaviour 脚本

请注意，端点存储为一个名为 `ApiBaseUrl` 的常量，并且使用 `string.Format()` 方法将查询和 API 密钥放入查询中。同样值得注意的是 `UrlEncode()` 方法，它用于对查询字符串进行编码。

这个 `MonoBehaviour` 被你编写的最终脚本使用，该脚本充当整个应用程序的控制器。如果你正在编写一个使用大量 API 调用的应用程序，那么反复重写这段代码会相当低效。在本章末尾，你将了解如何使其更加通用。

#### 控制器：最终接线

控制器充当 UI 和 API 之间的胶水代码。该脚本附加到项目层级结构中的 `FetchButton` 对象上，如图 3-16 所示，同时附加的还有 `OpenWeatherMapAPI` MonoBehaviour 脚本。

![../images/504537_1_En_3_Chapter/504537_1_En_3_Fig16_HTML.jpg](img/504537_1_En_3_Fig16_HTML.jpg)

**图 3-16** 带有两个脚本组件 `FetchResults` 和 `OpenWeatherMapAPI` 的 `FetchButton` 游戏对象

如代码清单 3-8 所示，`FetchResults` 类为其所附加的按钮添加了一个点击事件处理程序。该事件处理程序调用 `FetchData()` 方法，该方法进而调用 `OpenWeatherMapAPI` 的 `GetForecast()` 方法。在成功响应后，填充日期预制体。

```
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.UI;
public class FetchResults : MonoBehaviour
{
    private static readonly string DefaultIcon = "01d";
    private bool isRunningQuery;
    private Button button;
    private OpenWeatherMapAPI api;
    private Dictionary<string, Sprite> sprites = new Dictionary<string, Sprite>();
    public GameObject loadingMessage;
    public TMP_InputField cityInputField;
    public DayCard[] dayCards;
    public Sprite[] spriteIcons;
    public CanvasGroup panel;
    void Awake()
    {
        button = GetComponent<Button>();
        api = GetComponent<OpenWeatherMapAPI>();
        // 创建将精灵名称映射到其图像的字典
        foreach (Sprite s in spriteIcons)
        {
            sprites[s.name] = s;
        }
        button.onClick.AddListener(delegate
        {
            if (!string.IsNullOrEmpty(cityInputField.text.Trim()) && !isRunningQuery)
            {
                StartCoroutine(FetchData(cityInputField.text));
            }
        });
    }
    private IEnumerator FetchData(string query)
    {
        isRunningQuery = true;
        panel.alpha = 0;
        loadingMessage.SetActive(true);
        yield return api.GetForecast(query);
        loadingMessage.SetActive(false);
        isRunningQuery = false;
        if (api.Response != null)
        {
            FillDays(api.Response);
            panel.alpha = 1;
        }
    }
    private void FillDays(ResponseContainer response)
    {
        panel.alpha = 1;
        for (int i = 0; i < dayCards.Length; i++)
        {
            var icon = response.list[i].weather[0].icon;
            if (!sprites.ContainsKey(icon))
            {
                icon = DefaultIcon;
            }
            Sprite sprite = sprites[icon];
            DayCardModel day = new DayCardModel(response.list[i], sprite);
            DayCard dayCard = dayCards[i];
            dayCard.SetModel(day);
        }
    }
}
```

**代码清单 3-8** `FetchResults` `MonoBehaviour` 脚本

最后要做的是在 Unity 编辑器的 `OpenWeatherMapAPI` 脚本中输入 API 令牌。此时，您可以测试应用程序——一切就绪！

### 运行天气应用程序

在您的编辑器/IDE 中保存所有打开的代码文件。在 Unity 编辑器中，点击“播放”按钮启动应用程序。在文本框中输入您的位置，然后点击“获取”按钮。您应该会看到日期出现。如果没有，请检查以下几点：

*   代码是否完全按照所写内容输入

*   您是否有网络连接

*   您是否正确输入了 API 令牌

*   您的令牌是否有效

请记住，`OpenWeather` 服务验证令牌可能需要长达两个小时。请检查您的电子邮件！

## 通用 RESTful API 客户端

正如我之前提到的，您可能会发现需要多次调用不同的端点来构建您的客户端。如果是这种情况，最好将远程调用从类中抽象出来，放入一个辅助类中。

代码清单 3-9 展示了如何使用静态类上的静态方法来实现这一点。`RestfulHelper` 类的 `Fetch` 方法接受三个参数：

*   `endPoint` – API 方法的端点

*   `onSuccess` – 客户端成功接收数据时要调用的操作

*   `onError` – 客户端无法检索数据时要调用的操作

该辅助类还通过将 `UnityWebRequest` 类包装在 `using` 块中，正确处理了其释放问题。

```
using System;
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;
public static class RestfulHelper
{
    public static IEnumerator Fetch<T>(string endPoint, Action<T> onSuccess, Action<string> onError) where T: class, new()
    {
        using (UnityWebRequest webRequest = UnityWebRequest.Get(endPoint))
        {
            yield return webRequest.SendWebRequest();
            if (webRequest.isNetworkError || webRequest.isHttpError)
            {
                onError?.Invoke(webRequest.error);
            }
            else
            {
                string json = webRequest.downloadHandler.text;
                onSuccess?.Invoke(JsonUtility.FromJson<T>(json));
            }
        }
    }
}
```

**代码清单 3-9** `RestfulHelper` 类

现在可以重写 `OpenWeatherMapAPI` 类（参见代码清单 3-10），以利用这个新的辅助类。任何额外的端点调用都可以在此类中定义，并通过单独的方法进行调用。由于您只调用一个端点，因此使用 `GetForecast()`，但您可以添加其他方法，例如 `GetDailyForecast()`、`GetGlobalAlerts()` 等。

```
using System;
using System.Collections;
using System.Web;
using UnityEngine;
class OpenWeatherMapAPI : MonoBehaviour
{
    private static readonly string ApiBaseUrl = "https://api.openweathermap.org/data/2.5/forecast/daily?q={0}&cnt=5&appid={1}";
    [Tooltip("允许访问 OpenWeatherMap API 的密钥")]
    public string apiKey;
    public IEnumerator GetForecast(string city, Action<ResponseContainer> onSuccess)
    {
        string urlEncodedCity = HttpUtility.UrlEncode(city);
        string url = string.Format(ApiBaseUrl, urlEncodedCity, apiKey);
        yield return RestfulHelper.Fetch<ResponseContainer>(url, onSuccess, print);
    }
}
```

**代码清单 3-10** 重构后的 `OpenWeatherMapAPI` 类，利用了 `RestfulHelper` 静态类

随着 `GetForecast()` 签名的改变，`Action<ResponseContainer>` 已被添加为必需参数。您还必须修改 `FetchResults.FetchData()` 方法，如代码清单 3-11 所示。

```
private IEnumerator FetchData(string query)
{
    isRunningQuery = true;
    panel.alpha = 0;
    loadingMessage.SetActive(true);
    yield return api.GetForecast(query, FillDays);
    loadingMessage.SetActive(false);
    isRunningQuery = false;
}
```

**代码清单 3-11** `FetchResults` 类中修改后的 `FetchData()` 方法

加粗的代码行是执行 API 调用以获取预报数据的那一行。一旦远程调用成功完成，`FillDays()` 方法将被自动调用。

## 总结

您的游戏可以充当远程服务的客户端，该服务通过 RESTful 接口公开各种方法。这将允许您对远程数据执行读取和写入操作。这些操作通过请求特定的 URL 或端点来执行。

有两种身份验证方法：一种是按用户，另一种是按应用程序。OAuth 要求用户登录到 Google、Twitter 等服务并获取令牌。另一种方法是应用程序提供令牌。然后，令牌通过每次对远程服务器的调用传递，以验证请求。过期或无效的令牌将被拒绝。

来自远程服务的结果通常以 JSON 格式返回。可以使用 Unity 内置的 JSON 函数轻松创建类。

如果您要多次调用不同的端点，最好创建一个通用函数来执行远程调用。

天气应用程序使用了高级的客户端-服务器架构。现在是时候转换思路，看看作为 .NET 框架一部分提供的底层套接字编程了，因为这将允许您创建自己的协议。