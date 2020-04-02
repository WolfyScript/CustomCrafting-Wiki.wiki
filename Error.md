Here you can find and solve your error. If, even after following these explanations, the errors are still there, contact the developer via Discord (`WolfyScript#7517`).

## An Internal Error Occured...

1. Open your latest log  : `/logs/latest.log`
2. If there is this error : 

```
[Server thread/ERROR]: Could not load 'plugins/customcrafting-1.5.5.0.jar' in folder 'plugins'
org.bukkit.plugin.UnknownDependencyException: WolfyUtilities
	at org.bukkit.plugin.SimplePluginManager.loadPlugins(SimplePluginManager.java:224) ~[patched_1.14.4.jar:git-Paper-243]
	at org.bukkit.craftbukkit.v1_14_R1.CraftServer.loadPlugins(CraftServer.java:355) ~[patched_1.14.4.jar:git-Paper-243]
	at org.bukkit.craftbukkit.v1_14_R1.CraftServer.reload(CraftServer.java:857) ~[patched_1.14.4.jar:git-Paper-243]
	at org.bukkit.Bukkit.reload(Bukkit.java:610) ~[patched_1.14.4.jar:git-Paper-243] . . .
```

You don't have correctly installed [WolfyUtilities](https://www.spigotmc.org/resources/wolfyutilities-core-plugin-api-1-13-2-1-15-x.64124/) (Not at all installed, or not the latest version). Install it [Here](https://www.spigotmc.org/resources/wolfyutilities-core-plugin-api-1-13-2-1-15-x.64124/)