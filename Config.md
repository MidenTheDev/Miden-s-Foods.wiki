See contents below to navigate this page.
This page primarily serves the purpose of showing you how to add custom foods to the plugins

| Contents          |
| ------------------|
| [Adding a food](https://github.com/MidenTheDev/Miden-s-Foods/wiki/Config#adding-a-food)     |
| [Food Properties](https://github.com/MidenTheDev/Miden-s-Foods/wiki/Config#food-properties)   |
| Food events       |
| Add a recipe      |
| Shaped recipes    |
| Shapeless recipes |
| Cooked recipes    |


# Adding a food

| Contents              |
| ------------------    |
| Set your food's Base  |
| Set your food's Name  |
| Food events           |
| Add a recipe          |
| Shaped recipes        |
| Shapeless recipes     |
| Cooked recipes        |

When adding a food using my plugin, you can either add one from scratch by just creating a new field under "Recipes" or modify one of the existing fooditems to match what you want. This guide goes over every detail and step for that first option.

The first step to adding a custom food to the game using my plugin is to set up our config area. A blank recipe on in the config looks as such:

```
Recipes:
  RECIPE_NAME:
    Name: ""
    Type: ""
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
    Type: ""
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
    Type: ""
    Base: "BREAD"
    Hunger-Fill: 0
    Saturation: 0
    Id: 1
```

If you wanted the color to be white and unformatted, like an item from the vanilla game, add an *&f* before your food's name. This will make it have the same look as a vanilla item.

## Set your food's Type

The "type" field for every custom food represents Recipe Type. This can be set to any of the following values: _Shaped_, _Shapeless_, _Furnace_, _Smoker_, _Campfire_, or _None_.

Each of these options leads to different types of recipes for the items, each of which are explained further down. See the corresponding categories for _Shaped_ and _Shapeless_ and see the _Cooked Recipes_ category Furnace, Smoker, and Campfire. For now, I'll set the Type to "None," which means no recipe.

```
Recipes:
  Toast:
    Name: "&6Toast"
    Type: "None"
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
    Type: "None"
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
