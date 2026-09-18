Since Avoid supports multiple modloaders, it also has a connected way of creating mods that use its API.<br/>
Here's how you can make a mod with it:

<hr/>

<b><u>1. Creating your project</u></b>

*<b>(Prerequisites: GitHub account)</b>*

<hr/>

1. Open the [Avoid Mod Template](https://github.com/AvoidLib/Avoid-Mod-Template) in a new tab, and click `Use Template`.

    <img width="641" height="89" alt="image" src="https://github.com/user-attachments/assets/5587486c-6265-4e0d-9689-c5ae1862e68c" />

2. Then, select `Create a new repository`.

   <img width="259" height="127" alt="image" src="https://github.com/user-attachments/assets/a3f6fa00-293e-4b96-a53c-d07521d03581" />

    (select `Clone all branches`!)

<hr/>

<b><u>2. Opening your project</u></b>

*<b>(Prerequisites: Git Bash, IntelliJ IDEA)</b>*

<hr/>

1. Click `Win + R` and type `cmd`
2. In that command prompt, type `mkdir %USERPROFILE%\IdeaProjects & cd %USERPROFILE%\IdeaProjects & git clone [your_github_repo_link] & idea`
3. In the opened IntelliJ IDEA, click `Open Project`, and select the folder of your repository name in the IdeaProjects folder.

<hr/>

<b><u>3. Using build tasks</u></b>

<hr/>

You can configure build tasks like this:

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

Now, you can use it by clicking the new appeared option:<br/><br/>
<img width="301" height="103" alt="image" src="https://github.com/user-attachments/assets/66924f02-7d52-4825-8930-4ed9c2c734c9" />

If you want to run the Fabric client, you can add a `runClient` task.<br/>
If you want to run the Fabric server, you can add a `runServer` task.
