*This guide assumes you've already created and setup an Avoid project.*<br/>
*This guide uses meta-programming. Another way may either not be implemented or you may need to figure it out on your own.*

<hr/>

**<u>§ Adding panels to F3 with the Avoid Framework</u>**

# <b><u> PLEASE NOTE THAT THIS GUIDE IS WORK-IN-PROGRESS AND WHAT IT DESCRIBES IS ONLY AVAILABLE IN DEVELOPMENT. </u></b>

<hr/>

1. Create a java class;<br/>
   You can pick any location within your project source code directory.

2. Add the following code into your main class:<br/>
   ```java
    @Override
    public void onLoad() {
        DebugHUD.addCategory(
                Identification.of("loadingstate:keybinds"),
                new DebugCategory(Components.literal("LoadingState!"))
        );

        DebugHUD.addPanel(
                Identification.of("loadingstate:cooler"),
                new Panel(
                        "Cooler", 0xff0000, Panel.Side.LEFT,
                        Identification.of("loadingstate:keybinds"),
                        new MyElementGroup()
                )
        );
    }

    @InProfile("default")
    private static class MyElementGroup extends ElementGroup {
        public MyElementGroup() {
            super(Identification.of("loadingstate:eleg_lol"));
        }

        @Override
        public Element[] display() {
            return new Element[]{
                    new Element("Hi bruh", Element.Align.LEFT)
            };
        }
    }
   ```

3. Customize it as you wish;<br/>
   Currently there's no full AP for this, like autoelementgroup etc. That stuff doesnt exist yet.
