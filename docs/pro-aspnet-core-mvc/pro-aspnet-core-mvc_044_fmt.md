# 使用第三方身份验证

基于声明的系统（如 `ASP.NET Core Identity`）的优势之一在于，任何声明都可以来自外部系统，甚至包括那些用于向应用程序标识用户的声明。这意味着其他系统可以代表应用程序对用户进行身份验证，而 `ASP.NET Core Identity` 正是基于这一理念，使得通过 Microsoft、Google、Facebook 和 Twitter 等第三方添加对用户身份验证的支持变得简单易行。