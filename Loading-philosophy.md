<hr/>

**<u>§ Loading philosophy in the Avoid Framework</u>**

<hr/>

If you need access to the parent modloader (e.g. with `AvoidWrappedLoader` [very recommended if you do]), or you got confused by why a part of the Avoid addon loader behaves in some way, here's a few rules:

1. **Loader Presence**<br/>
   Although Avoid currently runs on single modloaders, you should expect that it might provide interfaces into multiple.<br/>
   For example, you should not assert mod types; a NeoForge mod should be deemed possible next to a Fabric mod.

2. **Avoid addons should not be platform mods**<br/>
   Avoid tries to skip loading of platform mods, as there's no way to skip loading of a platform mod.<br/>
   This is done because, if it wouldn't, the log would say the mod has been loaded "twice". Which would be weird.

   ###### Yea, this is the real reason

<!-- todo consider rewriting this it looks weird -->
