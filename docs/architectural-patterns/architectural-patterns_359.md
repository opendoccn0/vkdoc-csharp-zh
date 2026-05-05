# 使用绑定挂载卷

将编译步骤作为容器构建过程的一部分并不好。普遍的期望是 Docker 镜像需要高度可重用。如果源代码被修改，那么就需要重新构建构建镜像，但人们希望*再次运行相同的构建镜像*。

因此，编译步骤必须移到 `ENTRYPOINT` ([`docs.docker.com/engine/reference/builder/#entrypoint`](https://docs.docker.com/engine/reference/builder/#entrypoint)) 或 `CMD` 指令中。源文件不应成为构建上下文的一部分，而应作为绑定挂载卷挂载到正在运行的构建容器内部。

这样做有很多优点。每次运行构建容器时，它都会编译 `/project/source/` 中的文件，并在 `/project/target/` 中生成一个新的可执行文件。由于 `/project` 是一个绑定挂载卷，可执行文件会自动在宿主机的 `target/` 目录中可用。无需显式地从容器中复制它。一旦应用程序文件位于宿主机上，就可以轻松地将它们复制到服务镜像中，因为可以使用常规的 `COPY` 指令来完成。

