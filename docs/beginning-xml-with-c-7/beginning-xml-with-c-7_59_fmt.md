# 显示员工详细信息

在前面的代码中，我们使用 `FillControls()` 辅助方法来显示当前员工的详细信息。此方法如清单 13-18 所示。

```
private void FillControls()
{
    if (comboBox1.SelectedIndex == -1)
    {
        comboBox1.SelectedIndex = 0;
    }
    string employeeid = comboBox1.SelectedItem.ToString();
    var employees = from item in doc.Elements()
                    where item.Attribute("employeeid").Value == employeeid
                    select item;
    foreach (var employee in employees)
    {
        textBox1.Text = employee.Element("firstname").Value;
        textBox2.Text = employee.Element("lastname").Value;
        textBox3.Text = employee.Element("homephone").Value;
        textBox4.Text = employee.Element("notes").Value;
    }
    label6.Text = $"员工 {(comboBox1.SelectedIndex + 1)} / {comboBox1.Items.Count}";
}
```

清单 13-18：显示当前员工的详细信息

`FillControls()` 辅助方法仅检索 `employeeid` 属性与组合框中选定项匹配的 `<employee>` 元素。然后，它用 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素的值填充文本框。`Element()` 方法接受一个 XML 元素的名称，并返回该元素的第一个匹配项作为 `XElement` 实例。