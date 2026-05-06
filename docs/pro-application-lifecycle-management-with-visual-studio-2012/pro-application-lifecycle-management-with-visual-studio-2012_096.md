# 使用 MSTest 从命令行运行测试

![图 22-24.](img/#9781430243441_Ch22.xhtml#_Fig02224) 使用 MSTest 从命令行运行测试

## 从测试用例运行测试

从命令行运行测试的另一个选项是使用测试用例管理命令行工具 `TCM.exe`。该工具安装在以下路径：

```
C:\Program Files (x86)\Microsoft Visual Studio 11.0\Common7\IDE\TCM.exe
```

有几种选项可以启动测试运行，例如：

*   运行测试套件中的所有测试。从 MTM 中的测试套件中找到套件 ID。

```
    tcm run /create /title:"UI Test Run" /planid:5 /suiteid:11 /configid:2 /
    collection:http://tfs.kangreen.com:8080/tfs /teamproject:"Expense Reporting"
```

你也可以使用 `tcm.exe` 来查找计划、套件和配置的 ID：

*   列出计划

```
    tcm plans /list /collection:http://tfs.kangreen.com:8080/tfs 
    /teamproject:"Expense Reporting"
```

*   列出套件

```
    Tcm suites /list /collection:http://tfs.kangreen.com:8080/tfs /teamproject:"Expense Reporting"
```

*   列出配置

```
    tcm configs /list /collection:http://tfs.kangreen.com:8080/tfs /teamproject:"Expense Reporting"
```

![image](img/sq.jpg) **注意** 计划 ID、套件 ID 等也会显示在 MTM 的相应页面中，但除非你主动查找，否则可能不会注意到。

![图 22-25](img/#9781430243441_Ch22.xhtml#Fig02225) 显示了使用 `tcm.exe` 创建测试运行的输出。

![9781430243441_Fig22-25a.jpg](img/9781430243441_Fig22-25a.jpg)

![9781430243441_Fig22-25b.jpg](img/9781430243441_Fig22-25b.jpg)

![图 22-25.](img/#9781430243441_Ch22.xhtml#_Fig02225) 使用 TCM.exe 从命令行运行测试

测试启动后，我们可以像处理手动测试一样在 MTM 中查看结果。

