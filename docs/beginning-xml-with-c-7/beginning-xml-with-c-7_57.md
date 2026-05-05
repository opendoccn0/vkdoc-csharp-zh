# 删除现有内容

为了删除一名员工，我们需要从可用的 `<employee>` 元素中找到它，并将其从 XML 树中移除。“删除”按钮的 `Click` 事件处理程序负责执行此任务（参见清单 13-16）。

```
private void button3_Click(object sender, EventArgs e)
{
string employeeid = comboBox1.SelectedItem.ToString();
var employees = from item in doc.Descendants("employee")
where item.Attribute("employeeid").Value == employeeid
select item;
foreach (var employee in employees)
{
employee.Remove();
break;
}
comboBox1.Items.Remove(employeeid);
FillControls();
}
清单 13-16.
删除现有元素
```

代码首先找到要删除的员工。然后，它在员工 `XElement` 上调用 `Remove()` 方法。`Remove()` 方法会从树中移除当前元素。

