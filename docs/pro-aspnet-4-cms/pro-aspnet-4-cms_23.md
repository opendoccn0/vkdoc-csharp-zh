# CMS 内容页面

## 样式表

```html
<link href="../css/main.css" rel="stylesheet" type="text/css" />
```

## 客户端库

```html
<script src="js/jquery-1.3.2.min.js" type="text/javascript"></script>
```

## 页面结构

```html
<form name="form1" method="post" action="?id=1" id="form1">
<div>
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE"
value="/wEPDwUKMTEyMDI3NDAzMmRk6N+0dTiimk08O1j4Hrr5Cn1Gy9E=" />
</div>
<div>
<input type="hidden" name="__EVENTVALIDATION" id="__EVENTVALIDATION"
value="/wEWAgKXgvvODwLs/J3YDmPBnk9FT+e0Zz6Lrs6vFr171iQd" />
</div>
```

## 头部区域

```html
<header>
<h1>头部容器</h1>
<h2>文章标题</h2>
<p>此处为一些内容。</p>
<h2>文章标题</h2>
<p>此处为一些内容。</p>
```

### 客户端脚本

```html
<script type="text/javascript">
function ModifyTagList(tagname) {
    var tagboxContents = document.getElementById('txtTagBox').value;
    if (tagboxContents.indexOf(tagname) > -1) {
        tagboxContents = tagboxContents.replace(tagname + ' ', '');
        document.getElementById('txtTagBox').value = tagboxContents;
    }
    else {
        document.getElementById('txtTagBox').value += tagname + ' ';
    }
}
</script>
```

```html
<input name="header$ctl02$txtTagBox" type="text" id="header_ctl02_txtTagBox" class="tagBox" />
<div id="header_ctl02_pnlTagLinks" class="tagPanel">
</div>
<p>
<a href="#" onclick="javascript:ModifyTagList('apress');return false;">apress</a>
<a href="#" onclick="javascript:ModifyTagList('book');return false;">book</a>
<a href="#" onclick="javascript:ModifyTagList('.net');return false;">.net</a>
<a href="#" onclick="javascript:ModifyTagList('c#');return false;">c#</a>
</p>
</header>
```

## 导航区域

```html
<nav>
<h2>主导航容器</h2>
<!-- 为简洁起见，其余标记已省略 -->
```

![图片 42](img/index-87_1.png)

