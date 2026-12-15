*This guide assumes you've already created and setup an Avoid project.*

<hr/>

**<u>§ Adding mixins with the Avoid Framework</u>**

<b>WARNING: Mixins in Avoid do not run on Sponge, Paper and Forge!</b>

<hr/>

1. Add the `mixins` field to your avoid.mod.json file;<br/>
   Like this:<br/><br/>
   <img width="537" height="385" alt="image" src="https://github.com/user-attachments/assets/8b8dc0f1-6df0-46ab-af02-393c5ee83075" />

2. Create the `mymod.mixins.json` file in your project resources root;<br/>
   It should be like the following:

   ```json
   {
     "required": true,
     "minVersion": "0.8",
     "package": "com.example.mymod.mixin",
     "compatibilityLevel": "JAVA_21",
     "mixins": [
     ],
     "client": [
     ],
     "injectors": {
       "defaultRequire": 1
     },
     "overwrites": {
       "requireAnnotations": true
     },
     "mixinextras": {
       "minVersion": "0.5.3"
     }
   }
   ```

3. As an optional step, you may install the [Minecraft Dev](https://plugins.jetbrains.com/plugin/8327-minecraft-development) extension if you're using IntelliJ IDEA.
