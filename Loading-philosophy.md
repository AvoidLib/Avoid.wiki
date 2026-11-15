<hr/>

**<u>§ Loading philosophy in the Avoid Framework</u>**

<hr/>

If you need access to the parent modloader (e.g. with `AvoidWrappedLoader` [very recommended if you do]), or you got confused by why a part of the Avoid addon loader behaves in some way, here's a few rules to know:

1. **Loader Presence**<br/>
   Although Avoid currently runs on single modloaders, you should expect that it might provide interfaces into multiple.<br/>
   For example, you should not assert mod types; a NeoForge mod should be deemed possible next to a Fabric mod.

2. **~~Avoid addons should not be platform mods~~**<br/>
   This behaviour has been removed.<br/>
   All Avoid addons can be Fabric/Forge/Neo/... mods as well.
