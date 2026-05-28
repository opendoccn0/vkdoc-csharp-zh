# 微软 Blazor

## [微软 Blazor](README.md)

[![](img/978-1-4842-7845-1_CoverFigure.jpg)](microsoft-blazor_00.md)

[引言](microsoft-blazor_01.md)

[致谢](microsoft-blazor_02.md)

[关于作者](microsoft-blazor_03.md)

[关于技术审阅者](microsoft-blazor_04.md)

## 1. WebAssembly 与 Blazor 简介

[microsoft-blazor_05.md](microsoft-blazor_05.md)

想象一个需要向用户展示数据，并捕获用户所做的更改以保存修改后数据的应用程序。构建此类应用的一种方法是：获取数据后，遍历每个数据项。例如，对于列表中的每个成员，你生成相同的重复元素，然后在元素内部生成文本框、下拉列表及其他展示数据的 UI 元素。之后，当用户做出一些更改后，你再遍历已生成的元素，对每个元素检查其子元素的数据是否被更改。如果已更改，则将数据复制回将用于保存数据的对象中。

## 3. Blazor 应用程序的组件与结构

[microsoft-blazor_07.md](microsoft-blazor_07.md)

生成并运行。等待 5 秒。警告框应该隐藏！

构建并运行 `PizzaPlace` 应用程序。除了一个小问题外，其他一切应如往常般工作。还记得上一章中的调试提示吗？当你更改客户姓名时，该提示不会正确更新。只有点击按钮后才会更新。我们来修复这个问题。

## 4. 高级组件

[microsoft-blazor_10.md](microsoft-blazor_10.md)

## 5. 服务与依赖注入

[microsoft-blazor_11.md](microsoft-blazor_11.md)

## 6. 数据存储与微服务

[microsoft-blazor_12.md](microsoft-blazor_12.md)

## 7. 与微服务通信

[microsoft-blazor_13.md](microsoft-blazor_13.md)

当 `OnInitializedAsync` 方法完成后，`forecasts` 字段中便存有数据，你的 razor 文件将遍历这些数据，显示一个包含预报信息的表格，如清单 7-3 的 `else` 部分所示。

## 8. 单元测试

[microsoft-blazor_15.md](microsoft-blazor_15.md)

你是否曾遇到过某段代码的行为与预期完全不符？说实话，我会开始怀疑自己的理智，比如“我是不是疯了？”或者你是否用过别人写的、文档糟糕且行为不正常的某个方法？借助单元测试，你可以设置检查机制，来验证某个方法的行为是否符合你的预期。如果不符合，或许你需要和作者沟通，看看怎样更合理。当你有了单元测试，可以将其附在缺陷报告上，让作者轻松复现该缺陷。我们再来看一个例子。现在，我想验证当传入一个大整数时（而且由于取值范围有限，并非每个整数的平方都能用整数表示），`Square` 方法是否会抛出错误。添加另一个测试方法，如代码清单 [8-7] 所示。这里我们使用最大的 `int` 值来调用 `Square`。结果必然无法放入 `int` 中，因此我们期望它会抛出 `OverflowException`。

## 使用 MOQ 实现存根和模拟

[microsoft-blazor_17.md](microsoft-blazor_17.md)

## 9. 单页应用与路由

[microsoft-blazor_18.md](microsoft-blazor_18.md)

代码清单 9-14 的第一部分

## 10. JavaScript 互操作性

[microsoft-blazor_20.md](microsoft-blazor_20.md)

## 11. Blazor 状态管理

[microsoft-blazor_21.md](microsoft-blazor_21.md)