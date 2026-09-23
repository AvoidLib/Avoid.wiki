v1.26 introduced many changes, and while it should mostly keep backward compatibility, it is recommended to stop using<br/>
&emsp;&emsp;&nbsp;&nbsp;`@Deprecated` items; they may be removed or lose access to new features.

## Entity 'uuidstring' constructor parameter removal

While this shouldn't affect Avoid mods, as Entity constructors are pretty much internal and require net.minecraft,<br/>
it is still listed incase you dug deep into the internals.

## $\color{#174e35}{\text{C}}\color{#1d624e}{\text{h}}\color{#247668}{\text{a}}\color{#2a8b83}{\text{n}}\color{#309f9b}{\text{g}}\color{#37b4b5}{\text{e}}$

From:

```java
    public Entity(
            int id, EntityType type, IVect3 position, IVect3 velocity, UUID uuid, String stringUUID, BaseComponent<?> name,
            net.minecraft.world.entity.Entity underlyingEntity
    ) { ... }
```

To:

```java
    public Entity(
            int id, EntityType type, IVect3 position, IVect3 velocity, UUID uuid, BaseComponent<?> name,
            net.minecraft.world.entity.Entity underlyingEntity
    ) { ... }
```

## Creating custom items is done without the 'custom' subpackage now

This probably affects most addons using Avoid (if any ;p), as it's a deprecation of the `net.item.custom` subpackage.<br/>
What you should do instead is extend the `net.item.Item` class directly *(it has been made extendable now)*.

## $\color{#174e48}{\text{C}}\color{#1d5a5d}{\text{h}}\color{#246675}{\text{a}}\color{#2a738c}{\text{n}}\color{#307fa1}{\text{g}}\color{#378bb9}{\text{e}}$

From:

```java
import pl.olafcio.avoid.net.item.custom.Item;

@AutoItem
@AutoID

public class RankVoucherItem extends Item { ... }
```

To:

```java
import pl.olafcio.avoid.net.item.Item;

@AutoItem
@AutoID

public class RankVoucherItem extends Item { ... }
```
