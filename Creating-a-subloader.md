*This guide assumes you've already created and setup an Avoid project.*

<hr/>

**<u>§ Making a subloader with the Avoid Framework</u>**

<hr/>

Subloaders are kind of extensions to the Avoid mod loader.<br/>
Not only that - since v1.28 brought pre-mod-loading, they are even kind of extensions to the running platform!

Subloaders by themselves work on all platforms Avoid supports: **Fabric, NeoForge, Sponge and Paper.**<br/>
However, Sponge and Paper don't have all the fancy stuff implemented-that is, `PreModLoader#addToClassPath`, `PreModLoader#addTransformer` and mixins.

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid_loader.subloaders.ILoader;

   public class LoaderTest implements ILoader {
     @Override
     public void load() {
       // here should be the stuff that loads after all Avoid addons have been collected
     }

     // you can optionally override `processAvoidMod`, to have a function invoked for each Avoid addon loaded.
     // it runs after your `load` method.
   }
   ```

   Of course you need to replace the class name and package.<br/>
   <b><u><i>This code is outdated. Please see https://github.com/AvoidLib/Avoid/wiki/%5Bv1.31-%E2%80%90--v2.0%5D-Migration-Guide for a way to update this onto the new stuff (just a few lines change).</i></u></b>

3. Add your loader to your `avoid.mod.json` file;<br/>
   For example, like this:<br/><br>
   <img width="517" height="377" alt="image" src="https://github.com/user-attachments/assets/7c03061b-87f3-4963-9b2f-8d17a0d690f2" />
