# 自定义控件

`<UserControl x:Class="CooldownButtonTest.MainPage"`
`mc:Ignorable="d"`
`d:DesignHeight="300" d:DesignWidth="400">`
`<Grid x:Name="LayoutRoot" Background="White">`
`<bsl:CoolDownButtonControl`
`CoolDownSeconds="3"`
`Width="150" Height="60" />`
`</Grid>`
`</UserControl>`

4. 运行项目。你应该能看到你的按钮。

5. 测试按钮的各种状态。当鼠标悬停在按钮上时，边框厚度会增加。在按钮上点击鼠标时，边框会变薄。松开鼠标后，边框恢复正常，同时覆盖层会出现。你可以继续将鼠标移到按钮上，但会注意到在 3 秒过去之前，按钮不会响应任何事件。图 14-7 展示了控件的各种状态。

***图 14-7.** 按钮状态*

显然，这个冷却按钮还有很大的改进空间。不过，我们的目标是向你展示创建自定义控件所涉及的基本步骤。你肯定能看出，这个过程相当复杂，但遵循最佳实践所带来的回报是值得的。当控件像这样正确构建后，你可以对其应用自定义模板来大幅改变其外观，而无需重写任何代码逻辑。

## 总结

毫无疑问，这是本书迄今为止涵盖的最复杂的内容。我们的目标是让你基本了解在 Silverlight 中正确创建自定义控件所涉及的内容。

在本章中，我们探讨了何时需要创建自定义控件。然后，你学习了 Silverlight 控件模型中的一些关键概念，包括“部件与状态”模型和依赖属性。最后，你构建了自己的自定义控件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

