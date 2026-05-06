# 将对象引用设置为 null

C/C++ 程序员经常将指针变量设置为 `null`，以确保它们不再引用非托管内存。鉴于此，你可能想知道在 C# 中将对象引用赋值为 `null` 的最终结果是什么。例如，假设 `MakeACar()` 子例程现在已更新如下：

```csharp
static void MakeACar()
{
  Car myCar = new Car();
  myCar = null;
}
```

当你将对象引用赋值为 `null` 时，编译器会生成 CIL 代码，确保该引用（本例中的 `myCar`）不再指向任何对象。如果你再次使用 `ildasm.exe` 查看修改后的 `MakeACar()` 的 CIL 代码，你会发现 `ldnull` 操作码（它将一个 `null` 值推送到虚拟执行栈上），后跟一个 `stloc.0` 操作码（它将 `null` 引用设置到变量上）。

```cil
.method private hidebysig static void MakeACar() cil managed
{
  // 代码大小 10 (0xa)
  .maxstack 1
  .locals init ([0] class SimpleGC.Car myCar)
  IL_0000:  nop
  IL_0001:  newobj instance void SimpleGC.Car::.ctor()
  IL_0006:  stloc.0
  IL_0007:  ldnull
  IL_0008:  stloc.0
  IL_0009:  ret
} // end of method Program::MakeACar
```

然而，你必须理解的是，将引用赋值为 `null` 并不会以任何方式强制垃圾回收器在那一刻启动并从堆中移除该对象。你唯一完成的事情是显式地切断了引用与其先前指向的对象之间的连接。鉴于此，在 C# 中将引用设置为 `null` 远不如在其他基于 C 的语言中那样重要；然而，这样做当然不会造成任何伤害。

