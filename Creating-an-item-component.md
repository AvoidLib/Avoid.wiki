*This guide assumes you've already created and setup an Avoid project.*<br/>

<hr/>

**<u>§ Making an item component with the Avoid Framework</u>**

<hr/>

Go to your mod's main class, and override the `onLoad` method if you didn't yet.<br/>
Then, paste this into it:

```java
ItemComponents.create("avoidtestproject:poop", Payload.TYPE);
```

Of course, you need to replace these values.<br/>
Replace:
- the component id (`avoidtestproject:poop`),
- the component value type (`Payload.TYPE`).

The component ID should use your mod's ID.
