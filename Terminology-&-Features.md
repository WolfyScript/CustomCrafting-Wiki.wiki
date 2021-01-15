This page should explain and clear up the names and terms used in CustomCrafting.
It also prevents misconceptions about the custom Workstations available in CustomCrafting.

### GUI
* **MainMenu** -- The menu that will open up when executing `/cc`. From here you can go to the Settings and Creators.
* **RecipeCreator** -- GUI to create all types of recipes. The type depends on the type selected on the MainMenu.
* **ItemCreator** -- GUI to create Items and CustomItems.
* [**RecipeList**](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Recipe-List) -- A list of all the custom recipes you created. From here they can be edited, deleted, or disabled. It also displays vanilla recipes, which can be disabled.
* **Recipe Book** -- GUI that contains all your custom recipes. It allows your players to view the recipes. It can also be accessed via `/recipes`

### Workstations
* [**Advanced Crafting Table**](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Advanced-Crafting-Table) -- This crafting table uses the vanilla crafting GUI. It allows you to craft recipes specifically made for it. There is only one crafting table available and you can't create more.
* [**Elite Crafting Table**](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/Elite-Crafting-Table) -- This crafting table uses a custom crafting GUI. It can have up to a 6x6 crafting grid. There is no default one available and it needs to be created using the ItemCreator.

### Items
* **CustomItem** -- These Items are all the items, which where created in WolfyUtilities or CustomCrafting ItemCreator and are saved with an [NamespacedKey](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/General-Naming-Scheme-%26--Features/_edit#utils--naming-schemes). They can contain special options, that are saved to a config. CustomItems can also work as a link to Items saved in other plugins like Oraxen, MythicMobs. They will save a config value that correspond to the specific plugin and load it accordingly. Changes made to linked Items will be directly applied to the Recipes/CustomItems containing the link. A CustomItem cannot link to itself!

* **Recipe Book** -- Item that corresponds to the Recipe Book GUI. It is a default CustomItem provided by CC. 
* **Advanced Crafting Table** -- This Item as described [above](https://github.com/WolfyScript/CustomCrafting-Wiki/wiki/General-Naming-Scheme-%26--Features/_edit#workstations) is the CustomItem for the Advanced Crafting Table Workstation provided by CC.


### Utils & Naming Schemes
* **Namespaced Key** -- namespaced keys are used to identify and register recipes and items. They are represented in the format `namespace:key`. 
They prevent duplicates of other custom items/recipes or vanilla items/recipes. Usually, when asked to type it into the chat, the format `namespace key`(with space instead of a column) is used. (Also see vanilla [Namespaced ID](https://minecraft.gamepedia.com/Namespaced_ID))