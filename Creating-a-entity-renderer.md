*This guide assumes you've already created and setup an Avoid project.*<br/>

<hr/>

**<u>§ Making an entity renderer with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.net.entity_renderer.Baker;
   import pl.olafcio.avoid.net.entity_renderer.LivingEntityRenderer;
   import pl.olafcio.avoid.net.id.Identification;

   public class HerobrineEntityRenderer
          extends LivingEntityRenderer<HerobrineEntity, HerobrineEntityState>
   {
       public HerobrineEntityRenderer(Baker baker) {
           super(baker, new HerobrineEntityModel(baker.bakeLayer("minecraft:player", "main")), 0.0f);
       }

       @Override
       public Identification getTextureLocation(HerobrineEntityState herobrineEntityState) {
           return new Identification("testmod", "textures/entity/herobrine.png");
       }

       @Override
       public void render(HerobrineEntity herobrineEntity, HerobrineEntityState herobrineEntityState, float v) {
       }
   }
   ```

   Of course you need to replace the class name and package.<br/>
   This creates a living entity:
   - with the `HerobrineEntityModel` model,
   - with the `minecraft:player` layer,
   - using the `testmod:textures/entity/herobrine.png` skin.<br/>

   The entity has the shadow radius of `0`.<br/>
   It doesn't have any additional rendering (default rendering is automatically called before the custom rendering for living entities).

3. Add any additional layers;<br/>
   It's possible to add content to another layers, by:
   - adding existing content *(e.g. `addCustomHead()`)*, or
   - adding new content with modelparts *(`baker.bakeLayer(/layer/, /element/)`)*.

4. Register the renderer;<br/>
   Go to your mod's main class, and override the `onLoad` method if you didn't yet.<br/>
   Then, paste this into it:

   ```java
   EntityRenderers.registerLiving(
       EntityType.of("testmod:herobrine"),
       HerobrineEntityRenderer::new,
       HerobrineEntityState::new
   );
   ```

   Of course, you need to replace these values.<br/>
   Replace:
   - the entity type ID (`testmod:herobrine`),
   - the entity renderer class ref,
   - the entity state class ref.

   If you don't know what that ID is, it's pretty simple to guess.<br/>
   Just look at your mod `avoid.mod.json` file, take the mod ID, and then add the snake-cased class name of your entity excluding the `Entity` word to it after a colon.
