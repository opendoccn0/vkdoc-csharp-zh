# 容器构建模式

本节介绍几种构建 Docker 镜像的常见方法。根据 Alex Collins 的文章（[`alexecollins.com/developing-with-docker-building-patterns/`](https://alexecollins.com/developing-with-docker-building-patterns/)），主要有以下几种选择：`scratch + binary`（空白镜像+二进制文件）、`language stack`（语言栈）和 `distribution+ package manager`（发行版+包管理器）。`scratch + binary` 中的 `scratch` 是最基础的空白基础镜像，它完全不包含任何文件或程序。要使用此模式，我们必须构建一个*独立的二进制应用程序*。以下是一个示例。首先，我们将使用 Docker 构建一个独立的二进制应用程序。步骤如下：

1.  创建一个空目录，然后创建一个 `main.go` 应用程序：

```
package main
import "fmt"
// 这是一个注释
func main() {
    fmt.Println("Hello World")
}
```

2.  编译该应用程序：

```
docker run --rm -ti -v $(pwd):/go/src/myapp google/golang go build myapp
```

3.  为应用程序创建一个 Dockerfile：

```
FROM scratchADD myapp /CMD ["myapp"]
```

4.  最后，构建并运行该镜像：

```
docker build -t myapp:1 .docker run --rm -ti myapp:1
```

这会在终端输出 `Hello World`。

此模式适用于可以打包为独立二进制文件的应用程序。由于没有语言运行时环境，较大的应用程序必然会占用更多磁盘空间。

Docker 为常见语言的运行时环境提供了许多预构建的基础镜像。示例如下：

1.  创建一个新的空目录，并编写 `Main.java` 应用程序：

```
public class Main {  public static void main(String[] args) {    System.out.println("Hello World");  }}
```

2.  现在，使用 **Java 开发工具包**（**JDK**）编译此应用程序：

```
docker run --rm -ti -v $(pwd):/myapp -w /myapp java:8-jdk javac Main.java
```

3.  使用 **Java 运行时环境**（**JRE**）创建以下 Dockerfile：

```
FROM java:8-jreADD Main.class /CMD ["java", "-cp", "/", "Main"]
```

4.  最后，构建并运行此 Docker 镜像：

```
docker build -t myapp:1 .docker run --rm -it myapp:1
```

一旦基础镜像下载完成，部署此应用程序的速度会更快；并且如果同一个基础镜像被许多其他应用程序使用，那么所需的额外层会非常小。

要构建一个不受支持的语言栈的镜像，有必要从一个发行版开始，自行构建镜像，然后使用包管理器添加所需的依赖项。Linux 总是包含包管理器。

以下注释用于安装 JRE：

```
FROM ubuntu:15.10 RUN apt-get update && apt-get install --no-install-recommends -y openjdk-8-jre ADD Main.class / CMD ["java", "-cp", "/", "Main"]
```

现在，构建并运行此基础镜像：

```
docker build -t myapp:1 .docker run --rm -it myapp:1
```

其优势在于，我们可以构建一个应用程序，并且可以将多个应用程序放入单个镜像中（使用 `systemd`）。

