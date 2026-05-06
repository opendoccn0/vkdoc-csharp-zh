# `Cache-Control` 标头

`Cache-Control` 标头用于控制响应缓存。中间件仅会缓存那些包含 `public` 指令的 `Cache-Control` 标头的响应。`max-age` 指令用于指定响应可被缓存的时间段，以秒为单位。清单 17-14 中使用的 `Cache-Control` 标头启用了缓存，并指定响应可被缓存两分钟。

启用响应缓存很简单，但验证其是否生效需要格外小心。当您重新加载浏览器窗口或在 URL 栏中按回车键时，浏览器会在请求中包含一个 `Cache-Control` 标头，并将其 `max-age` 指令设置为零，这会绕过响应缓存，导致端点生成新的响应。请求不带 `Cache-Control` 标头的 URL 的唯一可靠方法是使用 HTML 锚点元素进行导航，这就是为什么清单 17-14 中的端点使用 `IResponseFormatter` 服务生成 HTML 响应，并使用 `LinkGenerator` 服务创建可用于锚点元素 `href` 属性的 URL。要检查响应缓存，请重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/sum`。一旦生成了响应，请点击“重新加载”链接以请求相同的 URL。您将看到响应中的两个时间戳都没有变化，这表明整个响应已被缓存，如图 17-4 所示。

`Cache-Control` 标头可以与 `Vary` 标头结合使用，以对哪些请求被缓存进行精细控制。有关这两个标头提供功能的详细信息，请参阅 [`https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) 和 [`https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary)。

