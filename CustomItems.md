CustomItems in CustomCrafting make it a lot easier to manage your recipes and are more flexible than just using items with NBT.

These items are saved to a config file and contain an id, so they can be identified by the plugin. 

### Benefits
- They perform (way) better in recipes because it only has to check for one NBT Tag.
- Players can rename or enchant the item and then still use it inside recipes.  
- You can change the item later on and it'll be updated in all the recipes it's used in.
- They have extra settings like custom durability and more.
<br>

### Create & Save
CustomItems can be created and saved via the ItemCreator (MainMenu bottom left).  
Once you saved one you can get it via `/cc give <player> <item>`.  
<br>

### Usage
Make sure to only use the items you got via `/cc give` to create the recipe.  
(The GUI will look for the id and save it accordingly).  

Then when crafting the recipe you also need use the item that contains the id and it should all work fine.