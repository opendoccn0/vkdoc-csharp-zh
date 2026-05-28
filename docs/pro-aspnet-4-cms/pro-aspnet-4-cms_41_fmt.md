# 第二个类定义

```python
class NewScope:
    # 此方法包含在 NewScope 类中
    def PrintMessage(self):
        # 此代码包含在 PrintMessage() 方法中
        Console.WriteLine("这是第二个具有自身作用域的类。")
```

这些位于类级别，将实例化它，然后调用`PrintMessage()`。

`scopeTest = ScopeTest()`
`scopeTest.PrintMessage()`
`scopeTest2 = NewScope()`
`scopeTest2.PrintMessage()`

图 7–5. 新类基于缩进拥有独立的作用域。

![Image 99](img/index-214_1.jpg)

第 7 章 ■ 通过 IronPython 编写脚本

注意 如这段代码所示，IronPython 以`instance = className(parameters)`的形式实例化类。将类分配给实例后，可以使用 C# 开发者熟悉的点号表示法，以`instance.Method(parameters)`的形式调用方法，或以`variableName = instance.Method(parameters)`的形式赋值返回值。

我们可以通过简单地将对象本身作为输出传递给控制台来显示每个对象的实例信息，如清单 7–5 所示。请注意图 7–6 中显示的输出；`scopeTest`是`ScopeTest`类的一个实例，而`scopeTest2`是`NewScope`类的一个实例。

清单 7–5. 显示我们创建的对象的实例信息

```python
# 代码内容缺失
```