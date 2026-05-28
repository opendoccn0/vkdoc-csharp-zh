# 以下代码处于类级别，将实例化该类，然后调用 `PrintMessage()`

```python
scopeTest = ScopeTest()
scopeTest.PrintMessage()
```

注意 变量 `self` 被传递给 `PrintMessage()` 方法，但显然并未使用，这是怎么回事？先别急，我们将在几页后讨论 `self` 的重要性。

图 7–4. 作用域演示的输出

在与另一个类定义相同的缩进级别添加另一个类，会为其成员创建一个单独的作用域，如清单 7-4 所示。此代码的输出显示在图 7-5 中。

清单 7–4. 添加第二个类以演示各自的作用域

```python
from System import *
```