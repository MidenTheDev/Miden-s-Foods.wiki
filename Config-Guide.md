This page primarily serves the purpose of showing you how to add custom foods to the plugins

DO NOTE: This guide is for the latest version of the plugin only. Expect inconsistencies if using an older version of the plugin, _especially_ versions before 1.0.

# Adding a food


When adding a food using my plugin, you can either add one from scratch by just creating a new field under "Recipes" or modify one of the existing fooditems to match what you want. This guide goes over every detail and step for that first option.

The first step to adding a custom food to the game using my plugin is to set up our config area. A blank recipe on in the config looks as such:

```
Recipes:
  RECIPE_NAME:
    Name: ""
    Recipe-Type: ""
    Base: ""
    Hunger-Fill: 0
    Saturation: 0
    Id: 1
```

These 4 properties plus the RECIPE_NAME are the absolute _minimum_ required to add a custom food to the game. 
**The Id option and RECIPE_NAME _must_ be unique for every food you wish to add.**

## Set your food's Base
Once your skeleton is set, you next need to decide on a Base for your food.

There are some properties foods can have that can't be replicated via plugins, such as eating time.

If you, for example, wanted to add a cupcake that could be eaten quickly, you would set the base item to dried kelp, since dried kelp has a shorter eating animation than other foods in the game.

For our purposes, we will be adding _Toast_ to the game, and I'm going to set it's base item to Bread, which looks like this:

```
Recipes:
  Toast:
    Name: ""
    Recipe-Type: ""
    Base: "BREAD"
    Hunger-Fill: 0
    Saturation: 0
    Id: 1
```

The previously mentioned RECIPE_NAME option should be set as well. This name should be indicative of the item you're adding so as to make your food easier to spawn in via commands later.

When setting the base food of a food item, you are also setting the item's texture if the player on the server does not have the server resource pack which would give the food item a custom texture. Food bases should be referred to as their in-game item IDs (ex: Dried Kelp -> DRIED_KELP)



## Set your food's name
The name of the food is what the player would see as if they had set the name of an item in an anvil, and is completely separate from the RECIPE_NAME from earlier. This field supports the built-in color codes, a which can be found [here](https://htmlcolorcodes.com/minecraft-color-codes/). Since I want the color to be gold, I will add *&6* before the name of the item *without a space*.

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: ""
    Base: "BREAD"
    Hunger-Fill: 0
    Saturation: 0
    Id: 1
```

If you wanted the color to be white and unformatted, like an item from the vanilla game, add an *&f* before your food's name. This will make it have the same look as a vanilla item.

## Set your food's Type

The "Recipe-Type" field for every custom food represents Recipe Type. This can be set to any of the following values: _Shaped_, _Shapeless_, _Furnace_, _Smoker_, _Campfire_, or _None_.

Each of these options leads to different types of recipes for the items, each of which are explained further down. See the corresponding categories for _Shaped_ and _Shapeless_ and see the _Cooked Recipes_ category Furnace, Smoker, and Campfire. For now, I'll set the Type to "None," which means no recipe.

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Hunger-Fill: 0
    Saturation: 0
    Id: 1
```

The "None" option should also be used when you're intending to use a different plugin to handle crafting recipes rather than my plugin, which I honestly recommend doing.

## Set your food's Hunger Fill and Saturation

Last, we need to set our food's Hunger Fill and Saturation values. Both of these values are numbers ranging from 1-20, but are slightly different. Hunger-Fill represents the amount of hunger the food actually fills on your hunger bar, where 1 is equal to a half of a hunger thing. Bread, which replenishes 2 and a half hunger bars would have a value of 5 here.
The vanilla values can be found on the minecraft wiki or in the hungervalues.yml file in your plugin's config folder.

Saturation is an invisible value which represents the amount of time before your hunger starts going down again.
The vanilla values can be found on the minecraft wiki or in the satvalues.yml file in your plugin's config folder.

Since I want my recipe to feed just a bit more than plain bread, I'll set my hunger-fill to 6, and since I'd like that hunger to last a smidge longer as well, I'll set the saturation to 6.5.

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

With that, the food is now fully eatable when obtained in game via the command /cf give, and can be obtained after the server is restarted (do not rely on the /cf reload command or the /reload command). This also leaves only one required option left.

## Set your food's ID

The food's ID is a simple section if you don't intend to set up a resource pack for your server. It can be any number greater than zero and below 2,147,483,647, Java's integer limit.

If you're intending to set up a resource pack, the ID you set here will be used as your Custom Model Data ID later, so set it according to whatever formula you use.

I, personally, just set them in order of creation, which means that I'll leave the ID as 1. However, the next food I would add to my config would have an ID of 2.

# Food Properties

After your food's skeleton is added, there is a ton of other properties you can add to make your food even more unique. This includes adding Lore, potion effects, and setting commands to run when a food is eaten.

## Set your food's Lore

When you want to add Lore to your fooditem in order to add a description, tooltips, or whatever you may want displayed when hovering over the item in the inventory, the plugin can do this easily. 

The lore is handled as a string list, and supports however many lines of lore you want. Like the name, the lore also supports color codes. Here's what adding lore looks like in the config:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

If I wanted to add a second line of lore, it would look like this:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    - '&bline #2'
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```
Now, when hovering over the fooditem in your inventory, the lore should be displayed. If your food has special effects, I'd recommend putting them here.

## Set your food's effects

Speaking of effects, one major way you may wish to make your foods special is by giving them effects when eaten. Golden apples are a great example of this in the base game. Having foods that give players buffs is a good way of keeping things fresh and interesting.

Adding an effect to a food looks like this:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Effects:
      REGENERATION:
        Duration: 60
        Amplifier: 0
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

Make a new field under your specific food item "Effects." Within that field, make _another_ new field with the exact potion effect type name you want, which can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html). 

In there, add 2 options, Duration and Amplifier. The duration is the duration in ticks, and there's 20 ticks per second on 99% of servers. The amplifier is the potion's "level" minus one, so poison 2 would have an amplifier of 1.

The given example adds a short, 3 second regeneration effect to our toast.

If you wanted to add more effects to your food, you simply add more fields under the "Effects" field, like so:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Effects:
      REGENERATION:
        Duration: 60
        Amplifier: 0
      CONFUSION:
        Duration: 40
        Amplifier: 0
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

This example adds 2 seconds of nausea to our toast on top of the 3 second regeneration.

## Set your food's commands

Another extremely important feature of the plugin is running commands when a food is eaten. This is very useful if you have something very specific you want to happen when the food is eaten that the plugin doesn't natively support. For example, if you want someone to earn money from eating the food, this is how you would do that.

Adding commands looks like this:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Commands:
      - eco give %player% 10
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

You can use %player% as a placeholder for the player's username who ate the food. You can add as many commands as you like, and adding more is as easy as just adding another line:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "None"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Commands:
      - eco give %player% 10
      - msg %player% You've earned $10!
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

All commands are executed at the console level, so keep this in mind. 

# Food Recipes

Now that your food is customized to your liking, we're going to set up the recipe so that players can obtain the food in-game. 

I always recommend using a separate plugin to handle recipes, like Wolfyscript's Custom Crafing or Craftenhance, but the plugin alone should be able to handle most, if not all of your custom recipe needs.

The type of crafting recipe your food has is determined by the "Recipe-Type" field from earlier. See the relevant section above under "Adding a food"

## Shapeless Recipes

The simplest recipe to add is a shapeless recipe. Shapeless recipes are crafting table or inventory crafting recipes that don't have a specific shape, just ingredients. Adding such a recipe to our food looks like this:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "Shapeless"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Recipe:
      Ingredients:
        BREAD: 1
        BLAZE_POWDER: 1
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

Here, we've done a few things. First, we set the "Recipe-Type" field to "Shapeless." Then, we add a new field titled "Ingredients" to show what ingredients the recipe will consume. Each field under this is the in game item ID, followed by the amount. 

The amounts have a maximum of 9 to fit in a crafting table and 4 to fit in the inventory crafting window.

With this, you'll now be able to craft our toast by putting a piece of bread in a crafting table with a bit of blaze powder.

## Shaped Recipes

The most common recipe you may be adding is shaped recipes. These are recipes which have a specific defined shape in the crafting table (like cake), and account for most of the recipes in the game. Here's what this looks like in your config:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "Shaped"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Recipe:
      TableLine1: " F "
      TableLine2: " L "
      TableLine3: " B "
      LetterKeys:
        B: "BREAD"
        L: "LAVA_BUCKET"
        F: "FURNACE"
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

What we've done is set the "Type" field to "Shaped," to indicate that the recipe type is now a shaped recipe. Then, we add the three TableLine fields. Each of these should have a string with 3 characters in it, where Line 1 indicates the top row of the crafting table, 2 the middle row, and 3 the bottom row.

When filling in your Table Lines, put a space where you want there to be an empty space in the crafting grid, and put a letter for every different material.

Once your letters are picked out, make the LetterKeys field and under that field, make new fields corresponding with the letters you selected prior. These fields should contain a string matching the Material you want that letter to represent in your recipe.

## Furnace, Smoker, Campfire, and Blast Furnace

All four of these recipe types follow the exact same format, the only difference is the "Recipe-Type" field, which will say Campfire, Smoker, Campfire, or Blast Furnace (with the space) depending on which recipe type you want.

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "Furnace"
    # Can also be "Smoker," "Campfire," or "Blast Furnace"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Recipe:
      Ingredient: "Bread"
      Cook-Time: 100
      Experience: 5
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

For these recipes, all you need to set is an Ingredient to be cooked in the cooking recipe, the amount of time in Ticks that the recipe will take, and the amount of Experience gained for making the recipe. Quite simple.

## Setting an amount.

You also have to ability to customize the amount produced by a recipe. Say, when you cook your bread to make toast, you want it to produce 2 pieces of toast. This is how you would do that:

```
Recipes:
  Toast:
    Name: "&6Toast"
    Recipe-Type: "Furnace"
    Base: "BREAD"
    Lore:
    - '&bmmm... toasty'
    Recipe:
      Ingredient: "Bread"
      Cook-Time: 100
      Experience: 5
      Amount: 2
    Hunger-Fill: 6
    Saturation: 6.5
    Id: 1
```

By adding the "Amount" field under the "Recipe" field in any food's recipe, my plugin will know to give the player that much of the food rather than the default 1.