*This guide assumes you've already created and setup an Avoid project.*<br/>
*This guide uses meta-programming. Another way may either not be implemented or you may need to figure it out on your own.*

<hr/>

**<u>§ Making an item with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.mods.annotation_processor.AutoID;
   import pl.olafcio.avoid.mods.annotation_processor.AutoItem;
   import pl.olafcio.avoid.net.item.component.values.Rarity;
   import pl.olafcio.avoid.net.item.custom.Item;
   import pl.olafcio.avoid.net.item.properties.*;

   @AutoItem
   @AutoID

   @_rarity(Rarity.COMMON)
   @_fireResistant
   @_stacksTo(4)

   public class PencilItem extends Item {
   }
   ```

   Of course you need to replace the class name and package.<br/>

3. Customize it as you wish;<br/>
   I would say the API is quite easy once it clicks, as all item properties are done with these little underscore (_)-prefixed annotations.<br/>
   Currently, there's only one inherited method you can override (at the time of writing):
   - `public ItemStack newStack(ItemStack stack)`: a method that is invoked for every new itemstack of the item.

4. Add assets;<br/>
   - If you are making a block item: https://github.com/AvoidLib/Avoid/wiki/Adding-block-item-assets
   - If you are making a regular item: https://github.com/AvoidLib/Avoid/wiki/Adding-item-assets
