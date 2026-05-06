# MVC 视图

MVC 中的视图代表 MVC 站点的 UI。最初，MVC 视图是使用 Web Forms 视图引擎构建的。现在，你可以选择使用 Razor 视图引擎或 Web Forms 视图引擎，尽管大多数 MVC 站点都是使用 Razor 构建的。MVC 视图旨在非常轻量级，将服务器端处理传递给控制器，将客户端处理传递给 JavaScript。

## Razor 视图引擎

Razor 视图引擎被设计为 Web Forms 视图引擎的改进版，并使用 Razor 作为核心语言。Razor 是一种模板标记语法，在服务器端被解释为 C#（或 VB.NET 代码）。在视图中使用 Razor 以及 HTML 和 CSS，可以生成更清晰、更易读的标记。虽然在视图中使用 Razor 有许多改进，但基于 Razor 的视图仍然支持你对 Web 表单所期望的一切。

#### Razor 语法

Web Forms 视图引擎与 Razor 视图引擎之间的第一个区别是，你使用 `@` 符号添加代码。Razor 还内置了智能功能，无需添加闭合的 `@` 符号，这与 Web Forms 不同，后者需要开闭“代码块”（`<% %>`）。



