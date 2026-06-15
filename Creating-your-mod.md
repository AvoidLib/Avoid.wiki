Since Avoid supports multiple modloaders, it also has a connected way of creating mods that use its API.<br/>
Here's how you can make a mod with it:

<hr/>

<b><u>1. Setting up your project</u></b>

*<b>(Prerequisites: IntelliJ IDEA)</b>*

<hr/>

1. Create a new Java project in your IDE.<br/>
   As the build system, pick `Gradle`<br/>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with the version `9.2.0`.

2. Download the newest Avoid jar for your desired Minecraft version.<br/>
   You can do this on [Avoid's Modrinth page](https://modrinth.com/mod/avoid/versions).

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
       compileOnly(fileTree(rootProject.file("libs")))
   }
   ```

   <hr/>

5. Finally, sync your project by clicking the Gradle-sync icon in the top-right corner of your IDE.<br/>
   If it doesn't appear, click Shift 3 times, select `Actions` and search for `Sync All`.<br/>
   Then, click on `Sync All Gradle Projects`.
