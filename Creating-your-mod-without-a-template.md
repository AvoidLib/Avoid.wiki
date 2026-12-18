Since Avoid supports multiple modloaders, it also has a connected way of creating mods that use its API.<br/>
Here's how you can make a mod with it:

<hr/>

<b><u>1. Setting up your project</u></b>

*<b>(Prerequisites: IntelliJ IDEA)</b>*

<hr/>

1. Create a new Java project in your IDE.<br/>
   As the build system, pick `Gradle`<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with the version `9.8.0`.

2. Download the newest Avoid jar for your desired Minecraft version.<br/>
   You can do this on [Avoid's Modrinth page](https://modrinth.com/mod/avoid/versions#download).

3. Drag the newest Avoid jar onto a new directory called `libs` in your IDE into your project root.<br/>
   After moving it there, right-click on it and select `Add As Library...` (Project Library, OK).

4. Double-click on the `build.gradle(.kts)` in your project root in your IDE.<br/>
   Then, copy the following text and paste it in the place of the `dependencies` section:

   <hr/>

   ```java
   dependencies {
       testImplementation(platform("org.junit:junit-bom:5.10.0"))
       testImplementation("org.junit.jupiter:junit-jupiter")
       testRuntimeOnly("org.junit.platform:junit-platform-launcher")
       implementation(fileTree(rootProject.file("libs")))
       compileOnly("org.joml:joml:1.10.8")
   }
   ```

   <hr/>

5. Finally, sync your project by clicking the Gradle-sync icon in the top-right corner of your IDE.<br/>
   If it doesn't appear, click Shift 3 times, select `Actions` and search for `Sync All`.<br/>
   Then, click on `Sync All Gradle Projects`.

<hr/>

<b><u>2. Creating AvoidLib mod structure</u></b>

<hr/>

After your project is ready to operate, we still have something left to do.<br/>
That is, actually making a mod with the AvoidLib jar in our possesion.

1. In the `src/main/java` directory of your project root, create a package, like: `com.example.exmod`.<br/>
   In that package, create a file called `ExampleMod`.<br/>
   Then, paste the following content onto it:

   ```java
   package com.example.exmod;

   import pl.olafcio.avoid.mods.AvoidMod;

   public class ExampleMod extends AvoidMod {
       @Override
       public void onEnable() {
           System.out.println("Enabled ExampleMod!");
       }
   }
   ```

2. In the `src/main/resources` directory of your project root, create a file called `avoid.mod.json`.<br/>
   Then, paste the following content onto it:

   ```json
   {
     "__schema": 1,

     "id": "testmod",
     "version": "1.0",
     "version-system": "semver",

     "name": "TestMod",
     "author": "Me",
     "description": "An example mod made with AvoidLib.",

     "main-class": "com.example.exmod.ExampleMod"
   }
   ```

   In this snippet, however, there are placeholders you need to fill in.<br/>
   Replace:
   - the id (`testmod`) with your mod ID (which is essentially its name without spaces or special characters),
   - the name (`TestMod`) with your mod name (used for displaying in the GUI and identifying the mod to users),
   - the author (`Me`) with your nickname,
   - the description (`An example mod with AvoidLib.`) with your mod description,
   - the main class (`com.example.exmod.ExampleMod`) with the package name combined with the structure name of your main mod class.


<hr/>

<b><u>3. Testing your mod</u></b>

*<b>(Prerequisites: IntelliJ IDEA)</b>*

<hr/>

Unfortunately, there's not yet a built-in way to test your Avoid mod without adding it to your Minecraft instance.<br/>
To do that, however, we need to make a .jar of your Avoid mod - which is called *building*. Here's how to do it:

1. Click on the `Current File` text on the menubar of your IDE:<br/><br/>
   <img width="326" height="111" alt="image" src="https://github.com/user-attachments/assets/9b13963e-7dc6-4297-b8e5-bbfcec6f0b4f" />

2. Click on the `Edit Configurations...` button in the context menu that opened:<br/><br/>
   <img width="298" height="147" alt="image" src="https://github.com/user-attachments/assets/43bbe3c4-e2e1-44ff-bfdc-4507e71e2a57" />

3. Click on the plus icon in the window that opened:<br/><br/>
   <img width="816" height="747" alt="image" src="https://github.com/user-attachments/assets/76f2d39e-a8d4-4b78-a939-d44be4da2f1f" />

4. Select `Gradle`:<br/><br/>
   <img width="236" height="742" alt="image" src="https://github.com/user-attachments/assets/666c3ebf-62be-4a03-a842-79fb509c3332" />

5. Check `Store project file` and set the command as `build --no-rebuild`:<br/><br/>
   <img width="828" height="209" alt="image" src="https://github.com/user-attachments/assets/d00d675f-7870-411c-9018-39ffdcfc0b98" />

6. Click `OK`:<br/><br/>
   <img width="830" height="129" alt="image" src="https://github.com/user-attachments/assets/d4c97d38-a483-41d4-b6d2-27c9fd71c818" />

Now, you can build your mod by clicking the new appeared option:<br/><br/>
<img width="301" height="103" alt="image" src="https://github.com/user-attachments/assets/66924f02-7d52-4825-8930-4ed9c2c734c9" />
