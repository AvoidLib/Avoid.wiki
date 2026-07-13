*This guide assumes you've already created and setup an Avoid project.*<br/>
*This guide uses meta-programming. Another way may either not be implemented or you may need to figure it out on your own.*

<hr/>

**<u>§ Making a entity model with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.net._3d.model.ModelPart;
   import pl.olafcio.avoid.net.entity_renderer.EntityModel;

   public class HerobrineEntityModel extends EntityModel<HerobrineEntityState> {
       public HerobrineEntityModel(ModelPart modelPart) {
           super(modelPart);
       }
   }
   ```

   Of course you need to replace the class name and package.

3. Add animations;<br/>
   You can optionally override the `setupAnim(S state)` method to add animations onto the model.<br/>
