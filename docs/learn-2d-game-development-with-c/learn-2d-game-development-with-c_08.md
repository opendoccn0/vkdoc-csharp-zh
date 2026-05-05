# 第 8 章 ■ 粒子系统

```csharp
    #region Collide the hero with planes
    ...
    if (mHeroPixelCollision)
    {
        mParticleSystem.AddEmitterAt(pixelCollisionPosition);
    }
    ...
    #endregion
}
```

## 小结

在本章中，你了解了如何在游戏中实现粒子系统。这个粒子系统由一系列粒子组成，每个粒子包含的属性决定了其在指定生命周期内的行为。此外，你还看到了如何对粒子应用混合效果，为粒子系统定制外观。

具体来说，你学习了如何实现 alpha 混合和加法混合。

最后，你学习了如何实现粒子发射器以支持持续的粒子发射。持续的粒子发射对于火焰以及其他需要长时间存在的效果非常有用。

## 快速参考

| **要实现的功能** | **操作方法** |
|---|---|
| 创建瞬时爆发效果 | 实例化 `ParticleSystem` 类，并调用 `AddParticleAt()` 函数在指定位置创建粒子效果。 |
| 创建持续时间较长的效果（例如火焰或爆炸） | 实例化 `ParticleEmitter` 类，指定要发射的粒子数量以及发射持续时间，然后将发射器添加到 `ParticleSystem` 类中。 |
| 创建自定义粒子效果 | 1. 子类化 `ParticlePrimitive` 类（如 `ReddishParticlePrimitive` 类所示），并对颜色、移动方向、速度、生命周期等实现自定义初始化和更新行为。<br>2. 创建你自己的发射器类（例如，子类化 `ParticleEmitter` 类），并自定义粒子的创建和发射行为。 |

