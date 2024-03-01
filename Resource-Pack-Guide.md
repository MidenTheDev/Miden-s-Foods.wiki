# Intro
After you've added all of your custom foods, you may now be thinking "It's cool that they have an actual animation now, but I wish I could give them custom textures so that it looks like a real custom item." Thankfully, this is fully supported with the plugin, and this is how you would set that up:
**(This guide was largely adapted from user F604 in the plugin's discord server. Thanks again for writing this all out!)**

# Empty resource pack
The first step is to create your basic empty resource pack.

Make a new folder, and name the folder what you want to name your resource pack.
Next, use [this tool](https://misode.github.io/pack-mcmeta/) to generate a pack.mcmeta file. 
Below is a table of versions and pack formats, be sure to use the right format for your version of Minecraft:
| Version       | Pack Format   |
| --- | --- |
| 1.20.3-1.20.4 | 22            |
| 1.20.2        | 18            |
| 1.20.0-1.20.1 | 15            |
| 1.19.4        | 12            |
| 1.29.0-1.19.3 | 10            |
| 1.18.2        | 9             |

Formats for older versions can easily be found online, just keep in mind the plugin only works on 1.14 and above.
Put your newly generated pack.mcmeta file inside your resource pack folder.

Next, in your resource pack folder, create a new folder called "assets"
In your assets folder, create a folder called "minecraft"
Then, in your minecraft folder, create 2 new folders called "models" and "textures"
in both your textures and models folder, create a new folder called "item"

With that, you have created a blank, empty resource pack.

# Custom Textures

Next, you have to either create or find textures for your foods. You can use whatever program you like for this, I personally recommend [Aseprite](https://www.aseprite.org) (Only old versions are free), [Pixlr](https://pixlr.com/editor/) (First 3 exports free), or [Photopea](https://www.photopea.com) (100% free, but with ads). Textures must be 16x16 pixels. Make sure to give them descriptive, lower-case only names.

You can also find textures online on places like [Planet Minecraft](https://www.planetminecraft.com/texture-packs/) and [BuiltByBit](https://builtbybit.com/resources/categories/minecraft-textures.28/)

Once you have your textures, put them in the textures/item folder in your resource pack.

# Item Models
## Base Item Model Files

Use [This Tool](https://misode.github.io/assets/model/) to generate your Json files.

Under the "layer0:" area, set the item to your custom food's base item. (Like "minecraft:item/bread")
At the bottom, add an Override. Set the "Predicate" to "Custom Model Data," click + "+" button, then set the number to your custom food's ID
Set the model to "minecraft:item/yourcustomfoodname"

If you have multiple custom foods with the same base item, repeat the above step of adding an Override for every custom food.

Save this file, and set it's name to the food's base item (such as bread.json or dried_kelp.json).

## Custom Item Model Files

The last step to getting your food working.
Use [This Tool](https://misode.github.io/assets/model/) (The same tool from the Base Item Model Files section)

There's only two steps for this part:
1. Set the "layer0" section to your food's texture name (like "minecraft:item/toast")
2. Export the file, and set it's name to the food's custom item name  (such as toast.json). **Make sure that this is the same as the "yourcustomfoodname" from the Base Item model file**

Once youve done this, put this file in your models/item folder in your resource pack.

# Wrapping up

Once you've completed all of the above steps, you should have a completed and functional resource pack for your custom foods. Simply turn your folder into a .zip file, and you can redistribute it to your players however you see fit (I recommend using the [server resource pack](https://nodecraft.com/support/games/minecraft/adding-a-resource-pack-to-a-minecraft-server#h-size-limit-ddb45e5d2a) function of your server)

For organization purposes, you can create new folders named (almost) anything you like in your models/item and textures/item folders, and put ONLY your custom textures/models in these folders. If you do this, you'll have to go back into your model files (such as bread.json and toast.json) and update the file paths to match the new folders that they're in (Such as "minecraft:/item/foods/toast" if your new folder is called "foods").

An example resource pack (provided by F604 in the discord server) can be found [here](https://cdn.discordapp.com/attachments/1126285785126154291/1190101272263671838/customtextures.zip?ex=65f3a1ae&is=65e12cae&hm=0ed1e074cb439bda85b75113fc4b4b941c7a66bfe131fa4b453f4f066ef382fe&) or in the Discord server.