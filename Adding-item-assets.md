*This guide assumes you've already created and setup an Avoid project.*<br/>
*Avoid does not yet provide a datagen or pack manipulation classes. You may need to use net.minecraft for that.*

<hr/>

**<u>§ Adding item assets with the Avoid Framework</u>**

<hr/>

1. In your project `src/main/resources`, create the folder `assets/{yourModID}`.<br/>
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

2. Now:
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
         "model": "{yourModID}:item/{yourItemID}"
       }
     }
     ```

     <hr/>

   - as the `textures/item/{yourItemID}.png` file, paste your item texture.
