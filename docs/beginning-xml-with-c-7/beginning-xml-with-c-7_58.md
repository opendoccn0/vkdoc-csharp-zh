# 将修改后的 XML 树保存到文件

可以使用 `XElement` 类的 `Save()` 方法将修改后的 XML 树保存回磁盘。清单 13-17 展示了相关代码。

```
private void button8_Click(object sender, EventArgs e)
{
doc.Save($"{Application.StartupPath}\\Employees.xml");
}
清单 13-17.
将 XML 树保存到文件
```

`Save()` 方法仅接受要保存 XML 树的文件路径。除了将 XML 树保存到文件之外，您还可以使用 `Save()` 方法将 XML 树序列化为 `XmlWriter` 或 `TextWriter` 对象。

