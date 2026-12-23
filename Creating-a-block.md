*This guide assumes you've already created and setup an Avoid project.*<br/>
*This guide uses meta-programming. Another way may either not be implemented or you may need to figure it out on your own.*

<hr/>

**<u>§ Making a block with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.mods.annotation_processor.AutoBlock;
   import pl.olafcio.avoid.mods.annotation_processor.AutoBlockItem;
   import pl.olafcio.avoid.mods.annotation_processor.AutoID;
   import pl.olafcio.avoid.net.block.Block;
   import pl.olafcio.avoid.net.block.properties.*;
   import pl.olafcio.avoid.net.block.values.MapColor;
   import pl.olafcio.avoid.net.block.values.NoteBlockInstrument;

   @AutoBlock
   @AutoBlockItem
   @AutoID

   @_strength(0.8F)
   @_ignitedByLava
   @_instrument(NoteBlockInstrument.BANJO)

   public class AlphaDirtBlock extends Block {
       @Override
       public MapColor getMapColor() {
           return MapColor.COLOR_BLACK;
       }
   }
   ```

   Of course you need to replace the class name and package.<br/>

3. Customize it as you wish;<br/>
   I would say the API is quite easy once it clicks, as all block properties are done with these little underscore (_)-prefixed annotations.<br/>
   You can change the block's map color, tick methods (and maybe more at the time you're reading this) in the class contents itself [by overriding inherited Block methods].

4. Add assets;<br/>
   In your project `src/main/resources`, create the folder `assets/{yourModID}`.<br/>
   In that folder, create the following structure:
   > ↳ blockstates<br/>
   > &emsp;↳ `{yourBlockID}`.json<br/>
   > ↳ models<br/>
   > &emsp;↳ block<br>
   > &emsp;&emsp;↳ `{yourBlockID}`.json<br>
   > ↳ textures<br/>
   > &emsp;↳ block<br/>
   > &emsp;&emsp;↳ `{yourBlockID}`.png
   ###### (Replace `{yourModID}` with your mod ID, e.g. `testmod`.<br/>&nbsp;Replace `{yourBlockID}` with your block name ID-ified, e.g. `black_button`.)

   Now:
   - in the `blockstates/{yourBlockID}.json` file, paste the following content:
     ```json
     {
       "variants": {
         "": {
           "model": "{yourModID}:block/{yourBlockID}"
         }
       }
     }
     ```

     There are ways to change block models based on their properties.<br/>
     However, I think it is not possible to define or inherit properties within Avoid currently.

     <hr/>

   - in the `models/block/{yourBlockID}.json` file, paste the following content:
     ```json
     {
       "parent": "minecraft:block/cube_all",
       "textures": {
         "texture": "{yourModID}:block/{yourBlockID}"
       }
     }
     ```
     <b>NOTE:</b> If this doesn't work, try `"all"` instead of `"texture"`. I think this is a minecraft version specific thing.

     There are ways to customize this, e.g. to make a button.<br/>
     Take a look at Minecraft's assets (inside the Minecraft JAR) - they can be a good reference.

     <hr/>

   - as the `textures/block/{yourBlockID}.png` file, paste your block texture.

5. Add item assets;<br/>
   If you want your block to have an item auto-generated, you're almost there.<br/>
   Here's what it requires:
   - `@AutoBlockItem` annotation on the block *(you already have it)*,
   - adding item model file: https://github.com/AvoidLib/Avoid/wiki/Adding-block-item-assets<br/>
     (don't worry, it's just a simple json file)
