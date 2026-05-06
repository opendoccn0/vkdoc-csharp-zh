# 第 6 章：武器

**183**

**注意** 关于终极 API 祖先类 `Object` 的更多信息，可在线查阅 Unity 文档，网址为 [`docs.unity3d.com/Documentation/ScriptReference/Object.html`](https://docs.unity3d.com/Documentation/ScriptReference/Object.html)。

- **第 14、17、20 和 24 行。** 这些公共类变量定义了 `Damage`、`Range`、`Ammo` 和 `RecoveryDelay` 属性。每种武器都会在其*射程*内对敌人造成*伤害*，并且只有在剩余*弹药*充足时才能使用。然而，每次使用后都会有一段短暂的*恢复/延迟*时间（以秒为单位），在此期间玩家无法再次开火。玩家必须等待恢复期结束后才能进行第二次攻击。这是为了模拟使用武器时的真实恢复时间。

- **第 27 行。** 这是一个布尔值，用于确定武器是否已被玩家拾取。对于除拳头/徒手攻击外的所有武器，该值初始应为 *false*。

- **第 30 行。** 此布尔值指定已拾取的武器当前是否处于激活状态并被玩家使用。因此，在任何时候，只能有一把武器将此标志设置为 `true`。

- **第 33 行。** `CanFire` 是一个布尔值，用于描述已拾取并装备的武器当前是否可以开火。如果该值为 *false*，则是因为武器的 `RecoveryDelay` 尚未结束。

那么，我们如何从这个抽象基类继承出两种新武器呢？只需创建两个新的脚本文件，每种武器一个，并将 `Weapon` 类指定为*祖先类*，而不是 `MonoBehaviour`。这样一来，两个类都继承了 `Weapon` 的所有行为和功能：也就是说，`Weapon` 的公共属性也成为了派生类的公共属性（分别参见清单 6-2 和 6-3 中的 `Weapon_Punch.cs` 和 `Weapon_Gun.cs`，它们已配置为继承关系，可供进一步细化和编码）。

*清单 6-2 Weapon_Punch.cs：从武器基类派生的拳击武器*

```
01 //------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //------------------------------------------------
05 public class Weapon_Punch : Weapon
06 {
07 }
```

*清单 6-3 Weapon_Gun.cs：从武器基类派生的枪械武器*

```
01 //------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //------------------------------------------------
05 public class Weapon_Gun : Weapon
06 {
07 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**184**

