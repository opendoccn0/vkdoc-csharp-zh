# 约定

本书中，您会看到多种文本样式，用于区分不同类型的信息。以下是这些样式的示例及其含义说明。

正文中的代码词、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入以及 Twitter 账号等，会以如下形式呈现："我们可以通过使用`include`指令来包含其他上下文。"

代码块示例如下：

```
package main
import "fmt"
// 这是一个注释
func main() {
    fmt.Println("Hello World")
}
```

当我们需要您特别注意代码块的某一部分时，相关行或项目会以**粗体**显示：

```
package main
import "fmt"
// 这是一个注释
func main() {
    fmt.Println("Hello World")
}
```

任何命令行输入或输出会以如下形式呈现：

```
docker run --rm -ti -v $(pwd):/go/src/myapp google/golang go build myapp
```

新术语和重要词汇会以**粗体**显示。

警告或重要说明会以如下形式呈现。技巧和提示会以如下形式呈现。

