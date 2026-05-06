# 排版后的内容

**提示** 除了这些方法之外，还有其他方法可以直接读取或写入元素的样式属性，包括 `height()`、`width()` 和 `position()`。更多详情请参阅 jQuery API 参考文档。

### 操作 DOM

jQuery 对 DOM 操作的支持非常全面，以至于本书只能浅尝辄止。我们可以添加、删除和更改 DOM 元素，甚至可以将元素从 DOM 的一个部分移动到另一个部分。在本节中，我们将提供一些基本示例，但要全面理解 jQuery 的 DOM 功能，需要仔细研读 API 参考文档并进行一些细致的实验。清单 20-15 演示了如何在 DOM 中创建新元素，并使用 jQuery 向表格中添加一个新列，以英尺为单位表示山峰的高度。

*清单 20-15. 向 DOM 添加新元素*

```javascript
<script type="text/javascript">

$(document).ready(function () {

$('table').addClass('summitTable');

$('tr:even').css('background-color', 'silver');

$(':submit[value="Reset"], a:contains("Add")')

.css('float', 'left')

.css('margin', '5px');

$('th:nth-child(2)').text('Height (m)').after('<th>Height (ft)</th>');

$('td:nth-child(2)')

.after('<td/>')

.each(function () {

$(this).next().text((parseInt($(this).text()) * 3.28).toFixed(0));

});

});

</script>
```

这个脚本中只有两条新语句，但由于 jQuery 富有表现力的特性以及对方法链的支持，其中涉及的操作很多。让我们从第一条语句开始：`$('th:nth-child(2)').text('Height (m)').after('<th>Height (ft)</th>');`

我们首先选择那些作为其父元素第二个子元素的 `th` 元素。示例 HTML 中唯一的 `th` 元素集合位于 `table` 元素内，而第二个子元素就是“高度”表头。我们使用 `text` 方法将所选元素的文本内容设置为 `Height (m)`，以表明表格中的这一列包含以米为单位的山峰高度。然后我们链式调用 `after` 方法，该方法会在所选元素之后插入一个新元素作为同级元素。`after` 方法的参数是我们想要插入的元素，在本例中是一个新的 `th` 元素，其文本内容为 `Height (ft)`。

当我们使用 `after` 方法时，新元素会被插入到每个所选元素之后。我们只选择了一个 `th` 元素，因此只创建了一个新元素。然而，在第二条 jQuery 语句中，我们创建了多个元素：

```javascript
$('td:nth-child(2)')

.after('<td/>')

.each(function () {

*...*

});
```

这条语句中的选择器匹配任何作为其父元素第二个子元素的 `td` 元素。我们选择的是“高度”列（现在已重命名为 `Height (m)`）中的 `td` 元素。

然后我们链式调用 `each` 方法，该方法接受一个函数作为参数，该函数会为每个选中的元素执行一次。我们的函数包含一条语句：

```javascript
$(this).next().text((parseInt($(this).text()) * 3.28).toFixed(0));
```

我们从特殊选择器 `$(this)` 开始，它创建了一个包含当前正在处理的元素的选择集。我们传递给 `each` 方法的函数会为每个选中的元素执行一次，而 `this` 指向当前正在调用该函数的元素。我们需要将 `this` 传递给主 jQuery 函数，以便能够在该元素上调用方法。在这种情况下，选择器 `this` 将指向我们最初查询的每个 `td` 元素。

我们调用 `next` 方法来选择当前元素之后紧邻的同级元素。这样我们就得到了刚刚创建的元素。然后我们使用 `text` 方法获取一个 `td` 元素的文本内容，并设置另一个元素的内容。我们在客户端计算以英尺为单位的高度（1 米等于 3.28 英尺）。

图 20-7 显示了新添加的列。

*图 20-7. 使用 jQuery 添加新内容*

我们选择这个示例有两个原因。第一个原因是它使用了不同类型的 jQuery DOM 方法。



我们使用`after`来创建新元素，并使用`next`在 DOM 中导航。第二个原因是，执行任务有多种不同的方式。这在 jQuery 中并不罕见，我们可以组合不同的方法以达到类似的效果。清单 20-16 展示了一个添加新列的替代脚本。

*清单 20-16. 向 Summits 表添加内容的另一种方法*

```
$('th:nth-child(2)').text('Height (m)').after('<th>Height (ft)</th>');

$('td:nth-child(2)').each(function () {

var height = (parseInt($(this).text()) * 3.28).toFixed(0);

$('<td/>').insertAfter($(this)).text(height).css('border', 'thin solid red');

});
```

关键区别在于加粗显示的语句。在前一个示例中，我们使用了`after`方法。该方法返回的是被选中的元素，而不是我们刚刚创建的元素。任何链式调用在`after`之后的方法都将应用于原始元素。清单 20-16 中的语句使用了`insertAfter`方法，其效果与`after`相同，但返回的是新创建的元素，这意味着所有链式方法都将应用于新元素，而不是现有元素（你还会注意到，我们在主 jQuery 函数中指定了新元素，并将现有元素作为`insertAfter`方法的参数）。这意味着我们可以将方法应用于新创建的元素，而无需再次选择它们或导航到它们。作为演示，我们添加了一个 CSS 边框，如图 20-8 所示。

*图 20-8. 创建元素的另一种方法*

关键在于，实现同一目标通常有多种方式，值得尝试不同的方法，以找到一种既稳健又让你感到舒适的方式。表 20-8 列出了一些常见的 jQuery DOM 相关操作，但可用的方法相当多，你应该查阅 jQuery API 参考文档以获取完整列表。

*表 20-8. 选定的 jQuery DOM 操作方法*

| 方法 | 描述 |
|------|------|
| `before('new')` | 在选中的元素之前或之后插入新元素`new`。 |
| `after('new')` | |
| `insertBefore()` | 与`before`和`after`类似，但新元素和选择器的顺序相反，并且这些方法返回新创建的元素。参见清单 20-16 中的示例。 |
| `insertAfter()` | |
| `prepend('new')` | 在选中的元素内部插入新元素`new`，作为第一个或最后一个子元素。 |
| `append('new')` | |
| `prependTo()` | 与`prepend`和`append`类似，但新元素和选择器的顺序相反，并且这些方法返回新创建的元素。 |
| `appendTo()` | |
| `empty()` | 移除选中元素的所有子元素。 |
| `remove()` | 从 DOM 中移除选中的元素。 |
| `attr('name', 'val')` | 在选中的元素上设置属性`name`的值为`val`；如果属性不存在，则会创建该属性。 |
| `removeAttr('name')` | 从选中的元素上移除属性`name`。 |

jQuery 还定义了一组用于在 DOM 中导航的方法。表 20-9 列出了一些最常用的方法。

*表 20-9. 选定的 jQuery DOM 导航方法*

| 方法 | 描述 |
|------|------|
| `children()` | 获取选中元素的子元素 |
| `next()` | 获取紧跟在选中元素之后的同级元素 |
| `prev()` | 获取紧跟在选中元素之前的同级元素 |
| `parent()` | 返回选中元素的直接父元素 |
| `siblings()` | 返回选中元素的同级元素 |

导航方法接受一个可选的选择器参数；只有匹配该选择器的元素才会作为结果返回。

### 使用 jQuery 事件

jQuery 库包含一个出色的事件处理系统，它支持所有底层 JavaScript 事件，但使它们更易于使用、跨浏览器一致，并且与选择器兼容。清单 20-17 包含一个演示。

*清单 20-17. 使用 jQuery 事件*

```
<script type="text/javascript">

$(document).ready(function () {

$('table').addClass('summitTable');

$('tr:even').css('background-color', 'silver');
```



```javascript
$(':submit[value="Reset"], a:contains("Add")')
.css('float', 'left')
.css('margin', '5px');

$('th:nth-child(2)').text('Height (m)').after('<th>Height (ft)</th>');

$('td:nth-child(2)')
.after('<td/>')
.each(function () {
$(this).next().text((parseInt($(this).text()) * 3.28).toFixed(0));
});

$('form[action$="/DeleteSummit"]').submit(function () {
var summitName = $(':hidden', this).attr('value');
return confirm('Are you sure you want to delete ' + summitName + ' ?');
});
```

在本例中，我们使用 `submit` 方法注册了一个函数，该函数将在表单提交时被调用。我们选择了那些 `action` 属性值以 `/DeleteSummit` 结尾的表单，这些表单嵌入在 HTML 表格中，负责从列表中删除单个山峰。

函数返回的结果决定了表单是否会被提交。如果返回 `true`，则提交；如果返回 `false`，则不提交。在本例中，我们通过 `confirm` 函数生成结果，该函数会提示用户，如图 20-9 所示。

![图片 209](img/index-690_1.png)

*图 20-9. 在从列表中删除山峰前提示用户*

通过这种方式，我们添加了一个提示，要求用户在表单提交前确认是否要删除某座山峰。请注意，为所有选中的表单元素添加事件处理程序是多么简单。我们只需使用常规的 jQuery 选择器，并调用 `submit` 方法来注册函数。jQuery 会处理其余所有事情。jQuery 支持所有底层 JavaScript 事件；有关完整详情，请查阅 jQuery API 参考。

### 使用 jQuery 视觉效果

jQuery 库包含一些基础但有效的视觉效果。这些效果无法替代 jQuery UI 的全部功能（详见下一节），但对于简单任务来说非常实用，而且它们有一个优点：不需要任何额外的库文件。清单 20-18 展示了一个依赖某些视觉效果的脚本。

*清单 20-18. 使用 jQuery 视觉效果*

```javascript
<script type="text/javascript">
$(document).ready(function () {
$('table').addClass('summitTable');
$('tr:even').css('background-color', 'silver');
$(':submit[value="Reset"], a:contains("Add")')
.css('float', 'left')
.css('margin', '5px');
```

![图片 210](img/index-691_1.png)

```javascript
$('<th>Height (ft)</th>').insertAfter('th:nth-child(2)').addClass("heightFt");
$('<td/>')
.insertAfter('td:nth-child(2)')
.each(function () {
$(this).text((parseInt($(this).prev().text()) * 3.28).toFixed(0));
})
.addClass('heightFt');
$('<button>Toggle Feet</button>').insertAfter('form[action$="/ResetSummits"]')
.css('float', 'left')
.css('margin', '5px')
.click(function () {
$('.heightFt').toggle();
});
});
</script>
```

我们构建了表格列，使得所有 `th` 和 `td` 元素都被分配了 `heightFt` 类。然后我们创建了一个按钮元素，将其插入文档中，并为 `click` 方法注册了一个处理函数，该方法在按钮被点击并释放时调用。

视觉效果以粗体显示。我们选择了所有被分配了 `heightFt` 类的元素，并调用 `toggle` 方法。如果元素可见，jQuery 会隐藏它们；如果不可见，jQuery 会在页面上显示它们。图 20-10 展示了效果。

*图 20-10. 切换元素的可见性*

`toggle` 方法会立即切换元素的可见性，但 jQuery 也支持简单的动画过渡效果。如果我们改用 `fadeToggle` 方法，表格列会优雅地淡入淡出。表 20-10 描述了最常用的视觉效果。

*表 20-10. 选定的 jQuery 视觉效果方法*

| 方法 | 描述 |
|--------|-------------|
| `fadeIn()` | 通过增加不透明度逐渐显示选中的元素 |
| `fadeOut()` | 通过降低不透明度逐渐隐藏选中的元素 |
| `fadeTo()` | 将元素淡出到指定的不透明度 |
| `fadeToggle()` | 通过改变不透明度逐渐显示或隐藏元素 |
| `hide()` | |



### jQuery 效果方法

`hide()` - 立即隐藏选中的元素

`show()` - 立即显示选中的元素

`slideDown()` - 通过向下滑动动画显示元素

`slideToggle()` - 通过滑动效果显示或隐藏元素

`slideUp()` - 通过向上滑动动画显示元素

`toggle()` - 立即隐藏可见元素，显示隐藏元素

部分视觉效果方法接受可选参数，允许我们控制效果执行的方式，例如，通过指定选中元素可见性变化的时间周期。

> **提示**：jQuery 还定义了一个通用的`animate()`方法，可用于随时间改变 CSS 属性。详情请参阅 jQuery API 参考。

### 使用 jQuery UI

近年来，JavaScript 库的范围和功能呈爆炸式增长，jQuery UI 就是一个很好的例子。它是由 jQuery 团队在核心 jQuery 库基础上构建的用户界面工具包。像 jQuery UI 这样优秀的 JavaScript UI 工具包，允许我们构建具有更动态用户控件的 Web 应用程序，并进一步扩展页面的视觉主题。

jQuery UI 库拥有众多功能，从拖放到使元素和小部件移动、脉冲和闪烁的特殊效果，当然还有一套用于改善用户交互的丰富小部件。我们无法在本章中全面介绍 jQuery UI。相关文档可在 [`jqueryui.com`](http://jqueryui.com) 找到，如果您想要更教程化的学习方式，我们推荐 Dan Wellman 的 Packt Publishing 出版的《jQuery UI》一书。

### 引用 jQuery UI

要将 jQuery UI 添加到 MVC Framework 应用程序中，我们需要添加两个引用。第一个引用是 jQuery UI 库文件，第二个是包含所用主题的 CSS 文件。与主 jQuery 库一样，我们可以将这些引用添加到单个视图或布局视图中（如果打算在整个应用程序中使用）。清单 20-19 显示了我们添加到`~/Views/Shared/_Layout.cshtml`文件中的内容。

*清单 20-19. 引用 jQuery UI 库和 CSS 文件*

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")" type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery-ui.min.js")" type="text/javascript"></script>
    <link href="@Url.Content("~/Content/themes/base/jquery-ui.css")" rel="stylesheet" type="text/css" />
</head>
<body>
    @RenderBody()
</body>
</html>
```

两个文件都必须添加。没有 CSS 文件，jQuery UI 将无法工作。主 jQuery 库也必须被引用，因为 jQuery UI 依赖于 jQuery。

> **使用 ThemeRoller**
> 
> jQuery UI 对主题有非常强大的支持，主题控制 jQuery UI 包含的所有小部件和效果的外观和感觉。您可以使用 jQuery UI ThemeRoller 工具创建自定义主题，该工具可在 [`jqueryui.com/themeroller`](http://jqueryui.com/themeroller) 找到。您还可以创建包含您的主题的自定义 jQuery UI 库，并仅选择应用程序中需要的组件。这可以减少客户端必须下载的库大小，但如果库大小是您关心的问题，使用 CDN 可能更好。

### 制作更好的按钮

我们最喜欢的 jQuery UI 功能之一也是最简单的：创建主题化按钮以增强 HTML 元素的能力。清单 20-20 包含一个示例。

*清单 20-20. 使用 jQuery UI 按钮功能*

```javascript
<script type="text/javascript">
$(document).ready(function () {
    $('table').addClass('summitTable');
    $('tr:even').css('background-color', 'silver');
    $('<th>Height (ft)</th>').insertAfter('th:nth-child(2)').addClass("heightFt");
    $('<td/>')
        .insertAfter('td:nth-child(2)')
        .each(function () {
            $(this).text((parseInt($(this).prev().text()) * 3.28).toFixed(0));
        })
        .addClass('heightFt');
    $('<button>Toggle Feet</button>').insertAfter('form[action$="/ResetSummits"]')
        .click(function () {
            $('.heightFt').toggle();
        });
    $('a, :submit').button().css('float', 'left').css('margin', '5px');
});
</script>
```

从粗体显示的语句可以看出，jQuery UI 与标准 jQuery 选择器和过滤器配合使用。在此示例中，我们选择了锚点（`a`）元素以及所有类型为`submit`的输入元素。然后我们调用`button()`方法来应用 jQuery UI 按钮功能，结果如图 20-11 所示。

![Image 211](img/index-695_1.png)

*图 20-11. jQuery UI 按钮功能的效果*

从图中可以看出，`button()`方法为选中的元素应用了一致的按钮外观。我们在此示例中创建的按钮是完全成型的，这意味着使按钮适应底层 HTML 元素所需的所有事件都会自动为我们处理。

> **提示**：这些按钮是主题化的，这意味着它们的外观将与其他 jQuery UI 小部件保持一致。

不幸的是，默认主题相当乏味。有关创建更具视觉吸引力的 jQuery UI 主题的详细信息，请参阅“使用 ThemeRoller”侧边栏。

### 使用滑块

本节中的第二个示例展示了 jQuery UI 如何与底层 jQuery 功能良好地互操作，特别是事件、视觉效果，当然还有选择器。我们将向页面添加一个范围滑块，允许我们根据山峰高度过滤表格中显示的山峰集合。

首先，我们在页面上添加了一些额外的 HTML 元素，用于构建新功能，如清单 20-21 所示。

*清单 20-21. 添加支持滑块的元素*

```html
...
</table>
<label id="min">5000</label>
<div id="slider"></div>
<label id="max">9000</label>
<div style="clear:both" />
@Html.ActionLink("Add", "AddSummit")
@using (Html.BeginForm("ResetSummits", "Home")) {
    <input type="submit" value="Reset" />
}
```

我们可以动态生成这些元素，但我们想演示 jQuery 和 jQuery UI 同样可以很好地与应用程序生成的 HTML 配合使用。我们添加了几个`label`元素，用于显示山峰高度的范围，以及一个`div`，jQuery UI 将用它来显示滑块。我们还添加了一个`div`来控制页面布局。

元素就位后，我们可以将滑块功能添加到脚本中，如清单 20-22 所示。

*清单 20-22. 使用滑块控制表格内容*

```javascript
<script type="text/javascript">
$(document).ready(function () {
    $('table').addClass('summitTable');
    $('tr:even').css('background-color', 'silver');
    $('<th>Height (ft)</th>').insertAfter('th:nth-child(2)').addClass("heightFt");
    $('<td/>')
        .insertAfter('td:nth-child(2)')
        .each(function () {
            $(this).text((parseInt($(this).prev().text()) * 3.28).toFixed(0));
        })
        .addClass('heightFt');
    $('<button>Toggle Feet</button>').insertAfter('form[action$="/ResetSummits"]')
        .click(function () {
            $('.heightFt').toggle();
        });
    $('a, :submit').button().css('float', 'left').css('margin', '5px');
    $('#slider').slider({
        range: true,
        min: 5000,
        max: 9000,
        values: [5000, 9000],
        slide: function (event, ui) {
            $('#min').text(ui.values[0]);
            $('#max').text(ui.values[1]);
            $('tbody tr').each(function () {
                var height = parseInt($('td:eq(1)', this).text());
                if (height < ui.values[0] || height > ui.values[1]) {
                    $(this).hide();
                } else {
                    $(this).show();
                }
            });
            $('tr:visible:even').css('background-color', 'silver');
            $('tr:visible:odd').css('background-color', 'transparent');
        }
    });
});
</script>
```



我们通过选择添加到视图中的 `div` 元素并调用 `slider` 方法来创建 jQuery UI 滑块，并通过传入选项对其进行配置。在我们的示例中，我们需要一个范围滑块，它有两个手柄，分别代表范围的上限和下限。为此，我们将 `range` 选项设置为 `true`。我们使用 `min` 和 `max` 选项硬编码了范围的上下限，并使用 `values` 选项设置了手柄的初始位置。所有这些选项（以及更多选项）都在 jQuery UI 网站上有详细说明。

我们使用 `slide` 选项注册一个函数，该函数将在滑块值每次变化时被调用。我们的函数接收事件对象和一个指向 UI 组件的引用。这个函数是我们将滑块集成到页面其余部分的方式。我们将逐步讲解这个函数，从以下语句开始：

```
$('#min').text(ui.values[0]);
$('#max').text(ui.values[1]);
```

我们将 `ui` 参数的 `values` 方法传递给函数，以获取滑块值的当前位置，并更新我们在清单 20-21 中添加到视图的标签元素。这样做是为了让用户对他们应用于山峰列表的筛选条件获得一些视觉反馈。然后，我们执行实际的筛选操作：

```
$('tbody tr').each(function () {
    var height = parseInt($('td:eq(1)', this).text());
    if (height < ui.values[0] || height > ui.values[1]) {
        $(this).hide();
    } else {
        $(this).show();
    }
});
```

我们选择表格主体中包含的所有 `tr` 元素，并使用 `each` 方法获取该行显示的山峰高度。如果高度在用户通过滑块创建的范围内，我们就调用 `show` 方法。如果不在，则调用 `hide` 方法将其从页面中移除。

**提示：** 我们可以通过提取表格行及其包含的高度来使这个过程更高效，而不是在滑块每次变化时都重新选择和解析。这可以使用 jQuery 的 `map` 方法来完成；详情请参阅 jQuery API 参考。

最后，我们重新为表格应用斑马条纹，如下所示：

```
$('tr:visible:even').css('background-color', 'silver');
$('tr:visible:odd').css('background-color', 'transparent');
```

请记住，当用户在滑块中移动手柄时，我们正在向表格中添加或移除行。这意味着我们最终可能会出现连续行具有相同背景色的情况。我们通过筛选出那些可见的行，为偶数行应用颜色，并移除奇数行的任何颜色来解决这个问题。

最终结果是，我们添加了一个滑块，它可以根据用户指定的范围动态修改 HTML 表格中行的可见性，如图 20-12 所示。

*图 20-12. 使用 jQuery UI 滑块动态改变表格行可见性*

### 总结

jQuery 和 jQuery UI 是功能强大、灵活且特性丰富的库，我们可以用它们来改善用户的客户端体验。我们仅仅触及了这些库所能实现功能的皮毛，建议您花时间访问 [`jquery.com`](http://jquery.com) 和 [`jqueryui.com`](http://jqueryui.com) 以了解更多可用的特性和 API。

---

**第三部分**

**交付成功的 ASP.NET MVC 3 项目**

阅读到这里，您已经对 ASP.NET MVC 3 框架有了非常详细的理解。您知道它的功能以及它是如何工作的。但是，要成功应用您的知识，您还需要了解这项技术如何融入更广泛的背景中。

剩下的三章将描述，作为一名 ASP.NET MVC 3 开发人员，您如何避免典型的安全问题，并将应用程序部署到生产 Web 服务器上。

---

## 第 21 章：安全性与漏洞

成为一名称职的 Web 应用程序开发人员，部分要求是在 HTTP 请求和响应层面具备扎实的 Web 安全意识。所有 Web 应用程序都可能受到一系列常见攻击的威胁——例如跨站脚本攻击（XSS）、跨站请求伪造（CSRF）和 SQL 注入——但通过清晰地理解这些攻击类型，我们可以减轻每一种攻击的风险。

MVC 框架本身并不会引入重大的新风险；它采用了一种易于理解的、精简的方法来处理 HTTP 请求和生成 HTML 响应，因此几乎没有不确定性需要担心。

在本章开始时，我们将回顾最终用户操纵 HTTP 请求（例如，修改 Cookie 或隐藏/禁用的表单字段）是多么容易，这将使我们以正确的心态来清晰地考虑 Web 安全。之后，我们将依次考虑每种最流行的攻击媒介，学习它们的工作原理以及它们如何应用于 MVC 框架。我们将描述如何阻止每种形式的攻击——或者更好的是，在设计阶段就将其消除。最后，我们将讨论一些特定于 MVC 框架的安全问题。

**注意：** 本章讨论的是 Web 安全问题。它不涉及实现诸如用户帐户和角色之类的访问控制功能；关于这些，请参阅第 13 章关于 `[Authorize]` 过滤器的介绍，以及第 22 章关于核心 ASP.NET 平台身份验证和授权设施的介绍。

### 所有输入都可能被伪造

在我们讨论真正的攻击媒介之前，我们可以先消除一整类极其基础但普遍存在的漏洞。我们可以将其总结为“不要信任用户输入”，但究竟什么属于不可信的用户输入类别呢？

- 传入的 URL（包括 `Request.QueryString[]` 值）
- 表单 POST 数据（即 `Request.Form[]` 值，包括来自隐藏和禁用字段的值）
- Cookie
- 其他 HTTP 标头中的数据（例如 `Request.UserAgent` 和 `Request.UrlReferrer`）

基本上，用户输入包括任何传入 HTTP 请求的全部内容（有关 HTTP 的更多信息，请参阅“HTTP 是如何工作的？”边栏）。这并不意味着我们应该停止使用 Cookie 或查询字符串；它只是意味着在设计应用程序时，我们不应该依赖 Cookie 数据或隐藏表单字段是用户无法操纵的。

**HTTP 是如何工作的？**

作为一名阅读技术书籍的 Web 开发人员，您很可能已经对 HTTP 请求的样子有了扎实的了解——它们如何表示 GET 和 POST 请求，如何传输 Cookie，以及实际上它们如何完成浏览器和 Web 服务器之间的所有通信。

尽管如此，为了确保您的记忆完全刷新，这里有一个快速提醒。

**一个简单的 GET 请求**

当您的 Web 浏览器请求 URL `http://www.example.com/path/resource` 时，浏览器会执行 DNS 查找以获取 `www.example.com` 的 IP 地址，打开一个到该 IP 地址的 80 端口 TCP 连接，并发送以下数据：

```
GET /path/resource HTTP/1.1
Host: www.example.com
[空行]
```

通常还会有一些额外的标头，但严格来说，这些就是全部所需。Web 服务器的响应类似于以下内容：

```
HTTP/1.1 200 OK
Date: Wed, 31 Mar 2010 14:39:58 GMT
Server: Microsoft-IIS/6.0
Content-Type: text/plain; charset=utf-8

<HTML>
<BODY>
I say, this is a <i>fine</i> web page.
</BODY>
</HTML>
```

**带有 Cookie 的 POST 请求**

POST 请求并不复杂多少。主要区别在于它们可以包含一个在 HTTP 标头之后发送的*有效载荷*。以下是一个示例，这次包含了一些更常见的 HTTP 标头：

```
POST /path/resource HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 Firefox/2.0.0.12
Accept: text/xml,application/xml,*/*;q=0.5
```



`Content-Type: application/x-www-form-urlencoded`

`Referer: http://www.example.com/somepage.html`

`Content-Length: 45`

`Cookie: Cookie1=FirstValue; Cookie2=SecondValue`

`firstFormField=value1&secondFormField=value2`

该负载是一组名称/值对，通常代表表单标签中的所有输入控件。如你所见，Cookie 在单个 HTTP 标头中以分号分隔的名称/值对序列形式传输。

请注意，你无法严格控制 Cookie 的过期时间。你可以设置一个建议的过期日期，但无法强制浏览器遵循该建议（浏览器可以随心所欲地持续发送 Cookie 数据）。

### 伪造 HTTP 请求

发送任意 HTTP 请求最基本、最低级的方法是使用 DOS 控制台程序 `telnet`，而不是 Web 浏览器。打开命令提示符，输入 `telnet www.example.com 80` 连接到远程主机的 80 端口。然后你可以输入一个 HTTP 请求，并以一个空行结束，返回的 HTML 将显示在命令窗口中。这表明任何人都可以向 Web 服务器发送任意一组标头和 Cookie 值。

> **提示** `telnet` 在 Windows Vista 或 7 中默认未安装。你可以通过控制面板 → 程序和功能 → 打开或关闭 Windows 功能 → Telnet 客户端来安装它。

然而，手动输入完整的 HTTP 请求而不出错是很困难的。更简单的方法是拦截实际的 Web 浏览器请求，然后对其进行修改。Fiddler 是一款出色且完全合法的调试工具，可以让你做到这一点。它充当本地 Web 代理，因此你的浏览器会通过 Fiddler 发送请求，而不是直接发送到互联网。Fiddler 可以拦截并暂停任何请求，在友好的图形用户界面中显示，并允许你在发送前编辑其内容。

你还可以在响应数据返回浏览器之前对其进行修改。有关如何下载和设置 Fiddler 的完整详细信息，请参阅 `www.fiddler2.com`。

例如，如果一个设计非常糟糕的网站使用名为 `IsAdmin` 的 Cookie（取值为 `true` 或 `false`）来控制对其管理功能的访问，那么你只需使用 Fiddler 更改随任何特定请求发送的 Cookie 值，就能轻松获得访问权限，如图 21-1 所示。

![图 213](img/index-704_1.png)

*图 21-1. 使用 Fiddler 编辑实时 HTTP 请求*

类似地，我们可以编辑 POST 负载数据以绕过客户端验证，或发送伪造的 `Request.UrlReferrer` 信息。Fiddler 是用于操作 HTTP 请求和响应的强大通用工具，但还有更简单的方法来编辑某些内容：*Firebug* 是一款适用于 Firefox 的出色免费调试工具（Chrome 也有功能较弱的版本），对于编写 JavaScript 的人来说尤其不可或缺。我们可以用它做的许多事情之一，就是探索和修改所浏览页面的文档对象模型（DOM）。当然，这意味着我们可以编辑字段值，无论它们是隐藏的、禁用的，还是受 JavaScript 验证约束的。

*Web Developer Toolbar* 是另一个 Firefox 插件。在众多功能中，它允许我们查看和编辑 Cookie 值，并立即将所有表单字段设为可写。

*Internet Explorer 和 Google Chrome 拥有*内置的开发工具，允许我们操作 DOM 和 CSS 规则，包括添加、编辑和删除表单字段。

除非我们将每个单独的 HTTP 请求都视为可疑，否则恶意或好奇的访问者只需更改查询字符串、表单或 Cookie 数据，就能轻易访问他人的数据或执行未经授权的操作。解决方案不是阻止请求篡改，也不是期望 ASP.NET MVC 为我们做这件事，而是检查每个接收到的请求对于已登录的访问者是否合法。有关设置用户帐户和角色的更多信息，请参阅第 22 章。

### 跨站脚本攻击与 HTML 注入

一种更阴险的攻击策略是，强迫不知情的第三方浏览器代表攻击者发送不需要的 HTTP 请求，滥用你的应用程序与该受害者之间已建立的身份关系。

跨站脚本攻击是影响 Web 应用程序的最著名且被广泛利用的安全问题之一。原理很简单：如果攻击者能让我们的网站向访问者返回一些任意的 JavaScript，那么攻击者的脚本就可以控制我们访问者的浏览会话。攻击者随后可能会动态更改我们的 HTML DOM，使网站看起来被篡改，巧妙地注入不同的内容，或立即将访问者重定向到其他网站。或者，攻击者可能会悄悄窃取私人数据（如密码或信用卡详细信息），或滥用访问者对我们域名或品牌的信任，说服或强迫他们在其 PC 上安装恶意软件。

关键因素是，如果攻击者让*我们的*服务器向其他访问者返回*攻击者的*脚本，那么该脚本将在*我们的*域的安全上下文中运行。攻击者主要有两种方式实现这一点：

- *持久性*，通过向某个交互功能（如留言板）输入精心构造的恶意输入，希望我们将其存储到数据库中，然后将其发送给其他访问者。
- *非持久性*，或*被动性*，通过找到一种方法，在请求中将恶意数据发送到我们的应用程序，并让我们的应用程序在其响应中原样返回该数据。然后攻击者找到一种方法诱骗受害者发出这样的请求。

> **提示** 如果你对执行被动 XSS 攻击的较不常见的方法感兴趣，可以研究 HTTP 响应拆分、DNS 固定以及跨域浏览器漏洞的整个主题。这些攻击相对罕见且更难执行。

### 理解 XSS 漏洞

在第 8 章中，我们向 `CartController` 类添加了一个接受名为 `returnUrl` 参数的 `Index` 操作方法。该参数值被复制到 `CartIndexViewModel` 对象中，该对象作为视图模型对象传递给视图。视图使用该值渲染一个如下所示的链接标签：

```html
<a href="@Model.ReturnUrl">继续购物</a>
```

很容易看出被动 XSS 漏洞的可能性。由于部分响应标记是使用来自 `returnUrl` 查询字符串参数的数据生成的，攻击者可能会尝试提供特制的 `returnUrl` 查询字符串参数，导致生成的页面包含恶意脚本。例如，攻击者可能会诱骗用户点击类似清单 21-1 中的 URL。

*清单 21-1. 试图利用 XSS 的 URL*

```
http://yoursite/Cart/Index?returnUrl="+onmousemove="alert('XSS!')"+style="position: absolute;left:0;top:0;width:100%;height:100%;
```

你可能认为很难诱骗用户点击这样的 URL，但实际上这相当简单。例如，我们可以通过 URL 缩短服务（如 `tinyurl.com`）隐藏该 URL，并将其包含在电子邮件中。有些用户会点击任何他们认为能导向色情内容、金钱或猫咪图片的链接。

如果我们思考一下 `returnUrl` 值是如何注入到 `a` 元素中的，就会发现攻击者有可能向该元素添加任意属性，包括脚本。清单 21-2 显示了攻击者希望通过前面的 URL 生成的锚点元素。

*清单 21-2. 向锚点元素注入 HTML 属性*

```html
<a href="" onmousemove="alert('XSS!')" style="position:absolute;left:0;top:0; width:100%;height:100%;">继续购物</a>
```



