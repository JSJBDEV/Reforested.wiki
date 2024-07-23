To add a tree using the Reforested backend is fairly simple:

Firstly you need to add a `PromisedWoodType` to `RisingEarly.java`, for example:

```java
RisingEarly.PROMISED_WOOD_TYPES.add(new PromisedWoodType("pink_ivory",new int[]{-3,-83,-83},new int[]{-81,22,-49},new int[]{128,84,13},"oak",false));
```
to construct a `PromisedWoodType` you need:
* a name for you wood type `pink_ivory`
* if you are using `RVibeBasedTexturer` then you need a planks colour - this is determined relative to the greyscale base textures in `reforested/textures/block/base_X.png`
* as above, you need a leaves colour (relative to the greyscale again)
* additionally you can specify an outer logs colour (again, relative to the greyscale) or you can just write `null`
* then you need to specify what vanilla tree your tree should generate like (oak, spruce, jungle etc)
* and finally you should specify if your tree is natural or not -> this is currently unused, but will by dynamic in the future

you can then run `fabric/runDatagen` and all of the various blocks, items, recipes, entities and models will be generate for your tree


## Adding fruit
whilst trees have to be registered using `RisingEarly` to add fruit your normal `ModInitializer` class should be used, you can add a line like this:
```java
RLootProvider.ADDITIONAL_LEAF_DROPS.put("pistachio", Reforested.PISTACHIO_NUT);
```
use your same wood type you specified in the `PromisedWoodType` and then any item you want the leaves to sometimes drop, then run `fabric/runDatagen` to have it generate into the leaf code.

## Adding tree breeding "recipes"
if your tree is suppose to be non-natural to the minecraft world, you can add a "recipe" where two saplings are placed next to tree canes:

```java
TreeBreedingRecipes.RECIPES.add(new TreeBreedingPair(Registries.BLOCK.get(Identifier.of("reforested","plum_sapling")),Blocks.CHERRY_SAPLING,Blocks.DARK_OAK_SAPLING,0.3f));
```
where a `TreeBreedingPair` is defined as:
* The sapling block you want to make
* one sapling block to make it with
* the other sapling block to make it with
* the chance of this occuring per sapling level 2 update