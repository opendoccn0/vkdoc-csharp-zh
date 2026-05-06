# 排版后的内容

这样做可能会比较棘手，因为 JavaScript 和 HTML 以不同的方式表示文本。清单 21-8 展示了一个包含脚本的视图，我们在其中插入了一个用户提供的值。

*清单 21-8. 在 script 元素中插入用户提供的值*

```
@model string

@{
    ViewBag.Title = "Search";
}

<h4>Results</h4>
<ul id="results"></ul>
```

![图 215](img/index-711_1.png)

第 21 章 ■ 安全与漏洞

```
<script type="text/javascript">
$(function () {
    // 以下这行是本示例中唯一真正重要的代码
    var searchTerm = "@Model";
    $.getJSON("http://ajax.googleapis.com/ajax/services/search/web?callback=?",
        { q: searchTerm, v: "1.0" },
        function (searchResults) {
            // 清空 results 的 <ul>，然后为每个结果追加一个 <li>
            $("#results").children().remove();
            $.each(searchResults.responseData.results, function () {
                $("#results").append($("<li>").html(this.title));
            });
        }
    );
});
</script>
```

这个脚本获取用户发送给操作方法的值，并将其用作查询 Google 的搜索词。`Razor` 会自动对用户提供的值进行编码，以保护我们免受 XSS 攻击。

这种方法在用户搜索需要转义特殊字符的词时效果很好。如果搜索词是 `.NET Apress`，那么一切都会按预期进行，但如果用户搜索 `".NET" Apress`（在 `.NET` 周围加上引号），那么就会出现问题。内置的 `Razor` 编码会将引号替换为 `&quot;`，导致脚本中的关键行在浏览器中呈现如下：

```
var searchTerm = "&quot;.NET&quot; Apress";
```

JavaScript 无法识别 `&quot;` 作为转义序列，最终会将这个被破坏的词传递给 Google，产生一些非常奇怪的结果，如图 21-3 所示。

*图 21-3. 被破坏的搜索词导致的结果*

我们不能依赖 HTML 编码，也不想在不确保安全的情况下渲染用户提供的值。幸运的是，还有一种替代方案，尽管它可能没有我们期望的那么优雅。我们在第 19 章首次看到的 `Ajax` 辅助类有一个名为 `JavaScriptStringEncode` 的方法，该方法会对字符串进行编码，使其可以安全显示，并转义字符以便 JavaScript 能够理解它们。

清单 21-9 展示了将此方法应用于视图的情况。

*清单 21-9. 为 JavaScript 编码字符串*

```
@model string

@{
    ViewBag.Title = "Search";
}

<h4>Results</h4>
<ul id="results"></ul>

<script type="text/javascript">
$(function () {
    // 以下这行是本示例中唯一真正重要的代码
    var searchTerm = "@Html.Raw(Ajax.JavaScriptStringEncode(Model))";
    $.getJSON("http://ajax.googleapis.com/ajax/services/search/web?callback=?",
        { q: searchTerm, v: "1.0" },
        function (searchResults) {
            // 清空 results 的 <ul>，然后为每个结果追加一个 <li>
            $("#results").children().remove();
            $.each(searchResults.responseData.results, function () {
                $("#results").append($("<li>").html(this.title));
            });
        }
    );
});
</script>
```

请注意，我们必须对 `Ajax` 辅助类生成的结果使用 `Html.Raw`。如果不这样做，`Razor` 会对结果进行 HTML 编码，那么我们就回到了原点。通过这一更改，搜索词 `".NET" Apress` 会导致关键脚本行被正确渲染如下：

```
var searchTerm = "\".NET\" Apress";
```

### 会话劫持

如果攻击者能够成功策划一次 XSS 攻击，那么下一步通常是控制用户的账户。实现这一目标的常见策略称为*会话劫持*，也称为*Cookie 窃取*。

在浏览会话过程中，ASP.NET 通过会话 ID Cookie（默认名为 `ASP.NET_SessionId`）来识别用户。如果我们使用表单身份验证，则会使用第二个 Cookie（默认名为 `.ASPXAUTH`）。



