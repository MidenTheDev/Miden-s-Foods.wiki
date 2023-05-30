See contents below to navigate this page.
This page primarily serves the purpose of showing you how to add custom foods to the plugins

| Contents          |
| ------------------|
| [Adding a food](https://github.com/MidenTheDev/Miden-s-Foods/wiki/Config#adding-a-food)     |
| Food properties   |
| Food events       |
| Add a recipe      |
| Shaped recipes    |
| Shapeless recipes |
| Cooked recipes    |


## Adding a food

The first step to adding a custom food to the game using my plugin is to set up our config area. A blank recipe on in the config looks as such:

```
Recipes:
  RECIPE_NAME:
    Name: ""
    Type: ""
    Base: ""
    Id: 1
```

These 4 properties plus the RECIPE_NAME are the absolute _minimum_ required to add a custom food to the game.
**The Id option and RECIPE_NAME _must_ be unique for every food you wish to add.**

For the purposes of this guide, I will be creating a custom food called "toast"

There are some properties foods can have that can't be replicated via plugins, such as eating time.

If you, for example, wanted to add a cupcake that could be eaten quickly, you would set the base item to dried kelp, since dried kelp has a shorter eating animation than other foods in the game.

For our purposes, we will be adding _Toast_ to the game, and I'm going to