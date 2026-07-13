*This guide assumes you've already created and setup an Avoid project.*<br/>
*This guide uses meta-programming. Another way may either not be implemented or you may need to figure it out on your own.*

<hr/>

**<u>§ Making an entity with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.mods.annotation_processor.AutoEntity;
   import pl.olafcio.avoid.mods.annotation_processor.AutoID;
   import pl.olafcio.avoid.net.entity.custom.Entity;
   import pl.olafcio.avoid.net.entity_type.properties._attributes;
   import pl.olafcio.avoid.net.entity_type.properties._category;
   import pl.olafcio.avoid.net.entity_type.properties._fireImmune;
   import pl.olafcio.avoid.net.entity_type.properties._living;
   import pl.olafcio.avoid.net.entity_type.properties.attribute.Attribute;
   import pl.olafcio.avoid.net.entity_type.properties.attribute.AttributeBase;
   import pl.olafcio.avoid.net.entity_type.values.Category;

   @AutoEntity
   @AutoID

   @_living
   @_category(Category.MONSTER)
   @_fireImmune
   @_attributes(base = AttributeBase.LIVING_ENTITY,
                attributes = {
                   @Attribute(type = Attribute.Type.MAX_HEALTH, value = 100)
                })

   public class HerobrineEntity extends Entity {
       public HerobrineEntity(int id, Object... args) {
           super(id, args);
       }
   }
   ```

   Of course you need to replace the class name and package.

3. Customize it as you wish;<br/>
   The API uses underscore (_)-prefixed annotations to describe most of default behaviour.

4. Create a state class;<br/>
   More info [here](https://github.com/AvoidLib/Avoid/wiki/Creating-a-entity-state-class).

5. Create a model;<br/>
   More info [here](https://github.com/AvoidLib/Avoid/wiki/Creating-a-entity-model).

6. Create a renderer;<br/>
   More info [here](https://github.com/AvoidLib/Avoid/wiki/Creating-a-entity-renderer).
