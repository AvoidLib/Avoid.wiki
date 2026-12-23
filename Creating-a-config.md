*This guide assumes you've already created and setup an Avoid project.*

<hr/>

**<u>§ Making a config with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.mods.annotation_processor.AutoConfig;
   import pl.olafcio.avoid.mods.annotation_processor.AutoFilename;
   import pl.olafcio.avoid.net.config.AutoConfiguration;
   import pl.olafcio.avoid.net.config.annotations.Nested;
   import pl.olafcio.avoid.net.config.annotations.YAML;

   @AutoConfig
   @AutoFilename

   public class Config implements AutoConfiguration {
     @YAML(comment = "Your comment!", multiline = true)
     String tuff = "123";

     @Nested
     Services services = new Services();

     class Services {
        @YAML
        String block = "123";
     }
   }
   ```

   Of course you need to replace the class name and package.<br/><br/>
   You can access this config's instance by using `Configurations.get(YourConfig.class)` *(`pl.olafcio.avoid.net.config.Configurations`)*.

3. Customize it as you wish;<br/><br/>
   `@YAML` means this field is a config property (configurations are stored with .yml),<br/>
   `@Nested` means this field's type also contains config properties.<br/><br/>
   I think it's pretty self-explanatory.
