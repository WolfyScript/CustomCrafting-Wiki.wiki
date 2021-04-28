### How can I install the plugin? Do I need any dependencies?
You can download the plugin from SpigotMC and it requires WolfyUtilities as a dependency. Follow the installation steps [here](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Installation).

------
### Where can I find all the commands and permissions of the plugin?
You can find all of the commands and permissions listed on the SpigotMC page. You can find a list of all permissions [here](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Permissions)!

------
### Why are the recipes not working for Bedrock users via Geyser?
Geyser is not supported by CustomCrafting. There is no way to support Geyser at this point due the crafting differences between Java and Bedrock!  

------
### Is there a version for older Minecraft versions like 1.8 - 1.12 and 1.13?
There is no version for legacy or 1.13 Minecraft versions! Please consider using the latest Minecraft versions! You could also use plugins like ViaBackwards and ViaRewind to use the latest Minecraft version on the server, while allowing players from as low as 1.8 to join the server, however, be aware that this might cause issues. Also see [<1.14 notice](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki#minecraft-114-notice)!  

-----
### Why do the recipes not work and the plugin breaks after using /reload?
Never reload CustomCrafting as it might cause issues especially when using 1.14!
This includes the `/reload` command and plugins that allow you to disable/enable other plugins!
CustomCrafting has its own command to reload the items and recipes, so please use `/cc reload` instead.

-----
### Where do I get the Advanced or Elite Crafting Table? How do I make recipes for them?
The Advanced and Elite Crafting Tables are very different! You can find their functionality [here](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Terminology-&-Features#workstations)!

-----
### Is it possible to make a recipe to have multiple item results?
Yes, it is, but only one item at a time.  
__Stacked Result__  
They are just the same item stacked like you are used to in Minecraft.  
__Weighted Results__  
When **Shift-right-clicking** the result slot in the GUI you can set multiple items from which one is chosen at random.  
They are weighted, so the more you add one item the higher the possibility it will be chosen.

-----
### I have made a recipe, but it doesn't work!
Make sure you are using the same items which you used to create the recipe, the NBT data is the same.  
Try to execute the `/cc reload` command. If you still can't craft your recipe, try restarting the server, sometimes when you add recipes or edit them, the server needs to restart so that it registers the new recipes.
Still not able to craft?
Ask us for help on the discord.

-----
### How can I disable recipes?
To toggle a recipe (vanilla or custom) follow the tutorial of the [Recipe List](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Recipe-List)

-----
### Does the plugin have a custom recipe book where I can view all the recipes?
Yup! You can use `/recipes` or get the book item using `/cc give <player> customcrafting:recipe_book`