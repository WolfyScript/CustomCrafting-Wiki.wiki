The Recipe Book allows your players to view the recipes you created and how they can be used.

Your players have multiple ways to open the Recipe Book.<br/>
Either via the `/recipes` command or via the Recipe Book Item, which you can get via `/cc give <player> customcrafting:recipe_book`.<br/>
The /recipes command also requires the `customcrafting.cmd.recipes`.

They will only be able to view the recipes they have permission to use.


### Configure Categories
In the latest versions of CustomCrafting there is the possibility to create your own categories for the Recipe Book.
The GUI allows to create basic categories, but doesn't include all features.

For a more detailed configuration you need to edit the `recipe_book.json`.<br/>
Before you edit it, make sure the **server is stopped** or that you edit a copy of the `recipe_book.json`, that you replace the original file with once you stopped the server.

Each Category consists of:
- a unique `id`
- an `icon` (Material)
- a `name`.
- a `description` (Optional)
- a list of `recipes`, that contains all the NamespacedKeys of the recipes. Recipes with similar results will get merged into one entry.
- 
