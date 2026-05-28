# Spring 框架

Spring 是一个非常流行的 Web 应用开发框架，其设计遵循两种架构模式：前端控制器模式和 MVC 模式。其架构如下图所示：

![](img/1aa38905-4d60-4952-97ad-1b2c3314ffad.png)

`Dispatcher Servlet` 组件是充当前端控制器并处理所有传入请求的单一 `Servlet`。然后，`Dispatcher Servlet` 调用 `Handler Mapping` 以查找能够处理该请求的对象。随后，请求被交给控制器对象，以便 `Dispatcher` 可以腾出时间，根据用户请求执行与业务逻辑实现相关的功能。控制器对象返回一个包含模型对象和视图对象的封装对象。这由 `ModelAndView` 类表示。如果 `ModelAndView` 包含视图的逻辑名称，`Dispatcher Servlet` 会调用 `View Resolver` 从其逻辑名称获取实际视图对象的详细信息。然后，`Dispatcher Servlet` 将模型对象交给视图对象，以便将其显示给最终用户。