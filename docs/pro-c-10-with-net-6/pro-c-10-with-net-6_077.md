# 字段大小和可空性

通过使用`Property()`方法选择属性，然后使用其他方法配置该属性来配置属性。您已经在将`CarId`属性映射到`InventoryId`列的示例中看到了这一点。

`IsRequired()`方法接受一个可选的`bool`参数，默认为`true`，用于定义数据库列的可空性。`HasMaxLength()`方法设置列的大小。以下是设置`Color`和`PetName`属性为必填且最大长度为 50 个字符的 Fluent API 代码：

```
modelBuilder.Entity<Car>(entity =>
{
    ...
    entity.Property(e => e.Color)
        .IsRequired()
        .HasMaxLength(50);
    entity.Property(e => e.PetName)
        .IsRequired()
        .HasMaxLength(50);
});
```

