# 探索 CIL

回想一下，程序集不包含特定于平台的指令；相反，它包含与平台无关的通用中间语言（CIL）指令。当 .NET 运行时将程序集加载到内存中时，底层的 CIL 会被编译（使用 JIT 编译器）成目标平台可以理解的指令。例如，回到 `ildasm.exe`，如果你双击 `SportsCar` 类的 `TurboBoost()` 方法，`ildasm.exe` 将打开一个新窗口，显示实现此方法的 CIL 标记。

```
.method public hidebysig virtual instance void
  TurboBoost() cil managed
{
  // 代码大小       18 (0x12)
  .maxstack 8
  IL_0000: nop
  IL_0001: ldstr  "冲撞速度！"
  IL_0006: ldstr  "越快越好..."
  IL_000b: call  valuetype [System.Windows.Forms]System.Windows.Forms.DialogResult
    [System.Windows.Forms]System.Windows.Forms.MessageBox::Show(string, string)
  IL_0010: pop
  IL_0011: ret
} // 方法 SportsCar::TurboBoost 结束
```

再次强调，虽然大多数 .NET 开发人员不需要每天深入了解 CIL 的细节，但 `第 18 章` 提供了关于其语法和语义的更多细节。信不信由你，理解 CIL 的语法在你构建需要高级服务（例如运行时构造程序集）的更复杂应用程序时会很有帮助（同样，请参见 `第 18 章`）。