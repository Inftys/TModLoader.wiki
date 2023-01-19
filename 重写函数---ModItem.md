---

[Terraria.ModLoader.ModItem Class Reference](https://docs.tmodloader.net/html_released/class_terraria_1_1_mod_loader_1_1_mod_item.html)

---

# `SetStaticDefaults`

```cs
public override void SetStaticDefaults() {
    base.SetStaticDefaults();
}
```

用于设置物品基本信息(名称、提示信息、不同语言翻译等)

---

# `SetDefaults`

```cs
public override void SetDefaults() {
    base.SetDefaults();
}
```

用于设置物品基础属性(武器的伤害、使用方式、使用时间等；弹幕的存活时间、能否穿墙等，以及其他类型的属性)

---

# `Shoot`

```cs
public override bool Shoot(Player player, EntitySource_ItemUse_WithAmmo source, Vector2 position, Vector2 velocity, int type, int damage, float knockback) {
    return base.Shoot(player, source, position, velocity, type, damage, knockback);
}
```

用于设置弹幕的行为方式

扩展：
1. `Projectile.NewProjectileDirect(IEntitySource spawnSource, Vector2 position, Vector2 velocity, int type, int damage, float knockback, [int owner = 255], [float ai0 = 0], [float ai1 = 0])`

2. `Dust.NewDustDirect(Vector2 Position, int Width, int Height, int Type, [float SpeedX = 0], [float SpeedY = 0], [int Alpha = 0], [Color newColor = default], [float Scale = 1])`

---