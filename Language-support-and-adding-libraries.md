*This guide assumes you've already created and setup an Avoid project.*<br/>

<hr/>

**<u>§ Requiring a Maven Library in Avoid Framework</u>**

<hr/>

1. Open your project's `src/main/resources/avoid.mod.json` file.

2. Paste the following code:
   ```json
   "libraries": [
      "org.apache.groovy:groovy:5.0.6"
   ]
   ```

   It should look like this:<br/><br/>
   <img width="439" height="356" alt="image" src="https://github.com/user-attachments/assets/6bcdbb60-383c-49b4-a4b9-e14069893051" />

   Of course you can change groovy to any other maven library, e.g. Kotlin, Apache Commons, etc.

   Please note that **this only works for packages in the official maven repository!**<br/>
   For other cases, use shadowing or library mods/plugins/addons.

<hr/>

**<u>§ List of language packages</u>**

<hr/>

1. Groovy: `org.apache.groovy:groovy:5.0.6`
2. Kotlin:
   - `org.jetbrains.kotlin:kotlin-stdlib:2.4.20`
   - `org.jetbrains.kotlin:kotlin-reflect:2.4.20`
