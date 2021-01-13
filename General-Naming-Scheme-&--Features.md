This page explains and clears up the naming scheme of CustomCrafting that is being used and describes the basic features available.

The goal of CustomCrafting is to make it as easy as possible to create custom recipes and still provide a lot of functionality.
It provides a complete in-game GUI to create your recipes and items.

The GUI consist of basically these GUIs:
* **MainMenu** -- The menu that will open up when executing `/cc`. From here you can go to the settings and Creators.
* **RecipeCreator** -- GUI to create all types of recipes. The type depends on the type selected on the MainMenu.
* **ItemCreator** -- GUI to create Items and CustomItems.
* **RecipeList** -- A list of all the custom recipes you created. From here they can be edited, deleted, or disabled. It also displays vanilla recipes, which can be disabled.
* **Recipe Book** -- The GUI itself, that contains all your custom recipes. It allows your players to view the recipes. It can also be accessed via `/recipes`

Workstations available in CustomCrafting:
* **Advanced Crafting Table** -- This crafting table uses the vanilla crafting GUI. It allows you to craft recipes specifically made for it. There is only one crafting table available and you can't create more.
* **Elite Crafting Table** -- This crafting table uses a custom crafting GUI. It can have up to a 6x6 crafting grid. There is no default one available and it needs to be created using the ItemCreator.

Names that are used in CustomCrafting and this wiki:
* **Namespaced Key** -- namespaced keys are used to identify and register recipes and items. They are represented in the format `namespace:key`. 
They prevent duplicates of other custom items/recipes or vanilla items/recipes. Usually, when asked to type it into the chat, the format `namespace key`(with space instead of a column) is used. (Also see vanilla [Namespaced ID](https://minecraft.gamepedia.com/Namespaced_ID))
* **CustomItem** -- The items that are created using the ItemCreator and saved in CustomCrafting. They can be accessed using `/cc give <namespaced_key>`. They can be configured with more data like Elite Crafting Table, Recipe Book, etc.