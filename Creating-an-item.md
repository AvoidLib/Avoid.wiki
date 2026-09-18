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
   In your project `src/main/resources`, create the folder `assets/{yourModID}`.<br/>
   In that folder, create the following structure:
   > ↳ models<br/>
   > &emsp;↳ item<br>
   > &emsp;&emsp;↳ `{yourItemID}`.json<br>
   > ↳ textures<br/>
   > &emsp;↳ item<br/>
   > &emsp;&emsp;↳ `{yourItemID}`.png<br/>
   > ↳ items<br/>
   > &emsp;↳ `{yourItemID}`.json
   ###### (Replace `{yourModID}` with your mod ID, e.g. `testmod`.<br/>&nbsp;Replace `{yourItemID}` with your item name ID-ified, e.g. `magic_wand`.)

   Now:
   - in the `models/item/{yourItemID}.json` file, paste the following content:
     ```json
     {
       "parent": "minecraft:item/generated",
       "textures": {
         "layer0": "{yourModID}:item/{yourItemID}"
       }
     }
     ```

     There are ways to customize this, e.g. to make multiple layers of an item.<br/>
     Take a look at Minecraft's assets (inside the Minecraft JAR) - they can be a good reference.

     <hr/>

   - in the `items/{yourItemID}.json` file, paste the following content:
     ```json
     {
       "model": {
         "type": "minecraft:model",
         "model": "minecraft:item/{yourItemID}"
       }
     }
     ```

     **Note:** If you are creating a block item, set the model to `minecraft:block/{yourBlockID}` instead.

     <hr/>

   - as the `textures/item/{yourItemID}.json` file, paste your item texture.
