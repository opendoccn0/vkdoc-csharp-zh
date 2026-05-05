# XSLT 样式表的使用

用于转换的 XSLT 样式表通过 `SqlXmlCommand` 类的 `XslPath` 属性指定。这样，`SqlXmlCommand` 类就知道要将哪个样式表应用于返回的 XML 数据。其余代码你应该很熟悉，因为我们在之前的示例中已经讨论过。它只是将转换后的 XML 数据保存到磁盘文件中，并在 Web 浏览器控件中显示该文件。

