*This guide assumes you've already created and setup an Avoid project.*<br/>
*Avoid does not yet provide a datagen or pack manipulation classes. You may need to use net.minecraft for that.*

<hr/>

**<u>§ Adding block item assets with the Avoid Framework</u>**

<hr/>

1. In your project `src/main/resources`, create the folder `assets/{yourModID}`.<br/>
   In that folder, create the following structure:
   > ↳ items<br/>
   > &emsp;↳ `{yourItemID}`.json
   ###### (Replace `{yourModID}` with your mod ID, e.g. `testmod`.<br/>&nbsp;Replace `{yourItemID}` with your item name ID-ified, e.g. `magic_wand`.)

2. Now:
   - in the `items/{yourItemID}.json` file, paste the following content:
     ```json
     {
       "model": {
         "type": "minecraft:model",
         "model": "{yourModID}:block/{yourBlockID}"
       }
     }
     ```

     <hr/>
