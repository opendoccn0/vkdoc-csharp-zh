# ASP.NET Web Forms 服务器控件

你已经了解到 ASP.NET 配置文件 (`web.config`) 是一个 XML 文件。XML 在 ASP.NET 中的使用并不仅限于此。ASP.NET Web Forms 使用一种特殊的 XML 词汇表来表示其服务器控件，这些控件是可以从服务器端代码访问的可编程控件。

请考虑清单 1-4 中以粗体显示的标记。

清单 1-4.
服务器控件标记

```
protected void Button1_Click(object sender, EventArgs e)
{
    Label2.Text = TextBox1.Text;
}
```

前面的片段展示了一些 ASP.NET Web Forms 服务器控件的标记。如你所见，`Label` 控件由 `<asp:Label>` 标记标签表示。类似地，`Button` 控件由 `<asp:Button>` 标记标签表示。这是一种特殊的 XML 词汇表，并遵循 XML 语法的所有规则。