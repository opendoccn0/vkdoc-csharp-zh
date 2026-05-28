## 使用应用程序相对 URL

我可以通过更新显式 URL 来包含前缀来解决此问题，但这并不总是可行，因为前缀可能在部署时发生变化，或者在开发时可能未知。更好的解决方案是使用应用程序相对 URL，其中静态内容的路径相对于可能已配置的任何前缀进行表示，如清单 25-24 所示。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

清单 25-24.
在 _Layout.cshtml 文件中使用应用程序相对 URL
```

波浪号由 `UrlResolutionTagHelper` 类检测，该类将波浪号替换为访问 `wwwroot` 文件夹内容所需的路径。如果你运行应用程序，你将看到内容已设置样式，并且检查发送到浏览器的 HTML 将显示 `link` 元素包含一个包含 `mvcapp` 前缀的 URL。

`UrlResolutionTagHelper` 会在多种元素中查找 URL，如表 25-9 所述。

### UrlResolutionTagHelper 转换的元素和属性

**表 25-9.** `UrlResolutionTagHelper` 转换的元素和属性

| 元素 | 属性 |
| --- | --- |
| `a` | `href` |
| `applet` | `archive` |
| `area` | `href` |
| `audio` | `src` |
| `base` | `href` |
| `blockquote` | `cite` |
| `button` | `formaction` |
| `del` | `cite` |
| `embed` | `src` |
| `form` | `action` |
| `html` | `manifest` |
| `iframe` | `src` |
| `img` | `src, srcset` |
| `input` | `src, formaction` |
| `ins` | `cite` |
| `link` | `href` |
| `menuitem` | `icon` |
| `object` | `archive, data` |
| `q` | `cite` |
| `script` | `src` |
| `source` | `src, srcset` |
| `track` | `src` |
| `video` | `src, poster` |

**提示**

如果你使用另一个内置的标签助手从路由系统生成 URL，它们生成的 HTML 将自动包含任何所需的前缀，该前缀从 `HttpRequest.PathBase` 上下文属性获取，其值由托管应用程序的服务器提供。