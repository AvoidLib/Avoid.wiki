<hr/>

**<u>§ Deprecation rules in the Avoid Framework</u>**

<hr/>

Sometimes you may be wondering, *is this API safe to use?*<br/>
Good thought. And, well, the answer depends on the library you use.

In most Minecraft mods, the answer is **no**.<br/>
Most likely Minecraft will receive a hundred more incompatible changes in the next update, and the given library would adapt (what other way after all?).

<hr/>

But what about Avoid? Well, the answer is: **high chance it is**.<br/>
Okay, well sorry for triggering the little fear of absolute breakage & anger.<br/>
But it's not that bad at all - let me explain.

1. Stable elements should use the annotation `@NeverRemoval`.<br/>
   Type presence doesn't always indicate all-member presence.

2. Incubating elements should use the annotation `@Discouraged`.<br/>
   This means they're not yet fully established; incompatible changes may emerge.

3. Deprecated elements should use the annotation `@Deprecated`.<br/>
   This means they shouldn't be used anymore.

Well then, with those excellent rules, why worry?<br/>
Unfortunately I don't always keep the promise. I do my best to not disappoint you, but sometimes that stupid `@NeverRemoval` element preventing further progress just has to be wiped out of existence.

Don't hesitate to use cool-looking APIs, though.<br/>
If an API looks good and you don't see any implementation or concept errors/mistakes, then you're most likely fine.
