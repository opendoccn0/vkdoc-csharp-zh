# 修改现有元素

对 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素值的任何更改，都会在“更新”按钮的 `Click` 事件中保存到 XML 树中（参见清单 13-15）。

```
private void button2_Click(object sender, EventArgs e)
{
string employeeid = comboBox1.SelectedItem.ToString();
var employees = from item in doc.Descendants("employee")
where item.Attribute("employeeid").Value == employeeid
select item;
foreach (var employee in employees)
{
employee.SetElementValue("firstname", textBox1.Text);
employee.SetElementValue("lastname", textBox2.Text);
employee.SetElementValue("homephone", textBox3.Text);
employee.SetElementValue("notes", textBox4.Text);
}
}
清单 13-15.
修改现有元素
```

代码首先仅选择 `employeeid` 属性与组合框中选定项匹配的 `<employee>` 元素。然后，它在选定的员工上调用 `XElement` 类的 `SetElementValue()` 方法。`SetElementValue()` 方法接受两个参数：要设置值的元素名称以及该元素的新值。如果该元素不存在，则会将其添加为当前元素的子元素。

