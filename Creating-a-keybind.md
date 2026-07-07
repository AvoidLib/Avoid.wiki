*This guide assumes you've already created and setup an Avoid project.*<br/>
*This guide uses meta-programming. Another way may either not be implemented or you may need to figure it out on your own.*

<hr/>

**<u>§ Making a keybind with the Avoid Framework</u>**

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Paste the following code:<br/>
   ```java
   package com.example.avoidtmpl;

   import pl.olafcio.avoid.mods.annotation_processor.KeyHandler;
   import pl.olafcio.avoid.net.keyboard.Keyboard;

   public class KeyListener {
       @KeyHandler(Keyboard.B)
       public static void b() {
           System.out.println("B pressed!");
       }
   }
   ```

   Of course you need to replace the class name and package.<br/>
   You can also paste the method in any existing class instead.<br/>
   You can also change the method's name to anything you want.

3. Customize it as you wish;<br/>
   To change the keybind that triggers the method, change the value inside the `@KeyHandler(...)` declaration.
