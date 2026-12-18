*This guide assumes you've already created and setup an Avoid project.*<br/>

<hr/>

**<u>§ Including a JAR within your project's JAR with the Avoid Framework</u>**

<hr/>

Currently, Avoid Jar-in-Jar unfortunately doesn't have too ~~any~~ *great* Gradle integration.<br/>
The `jars` section in avoid.mod.json/avoid.mod.yml should look like this:

```json
"jars": [
  "nested_mod.jar",
  {
    "path": "nested_lib.jar",
    "mod": false,
    "library": true
  },
  {
    "path": "nested_bs.jar",
    "mod": true,
    "library": false
  }
]
```

/ YML variant:

```yml
jars:
  - "nested_mod.jar"

  - path: "nested_lib.jar"
    mod: false
    library: true

  - path: "nested_bs.jar"
    mod: true
    library: false
```
