# 第 8 章 ■ 粒子系统

2. 移除 `AddParticleAt()` 函数，并用 `AddEmitterAt()` 函数替换它。

通过这样做，你现在可以生成一系列从指定位置发射的粒子。以下代码会生成 50 到 100 之间的随机数量的粒子：
```csharp
public void AddEmitterAt(Vector2 pos)
{
    ParticleEmitter e = new ParticleEmitter(pos, (int) Game1.RandomNumber(50, 100));
    mAllEmitters.Add(e);
}
```

3. 接下来，你需要修改 `UpdateParticles()` 函数，以处理新添加的发射器。通过遍历发射器列表，发射每个粒子，并移除已过期的发射器：

```csharp
public void UpdateParticles()
{
    int emittersCount = mAllEmitters.Count;
    for (int i = emittersCount - 1; i >= 0; i--)
    {
        mAllEmitters[i].EmitParticles(mAllParticles);
        if (mAllEmitters[i].Expired)
            mAllEmitters.RemoveAt(i);
    }
    ...
}
```

最后，你可以对 `GameState` 类进行快速修改，以便使用新的 `ParticleEmitter` 类。

## 修改 `GameState` 类

1. 修改 `CollisionUpdate()` 函数，将原有的 `AddParticleAt()` 函数调用替换为新的 `AddEmitterAt()` 函数。现在，当碰撞发生时，一个发射器会在消失前持续一段时间产生粒子。

```csharp
private void CollisionUpdate()
{
    ...
    #region Collide the hero with the flower
    ...
    if (mHeroPixelCollision)
    {
        mParticleSystem.AddEmitterAt(pixelCollisionPosition);
    }
    ...
    #endregion
```

