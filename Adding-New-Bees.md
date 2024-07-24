Adding bees is a fairly simple process

```java
BeeLookups.addBee("gracious","noble",1000,3.0f,false,false,0.75f,Items.HONEYCOMB,Reforested.ROYAL_JELLY);
```
where:
* you first provide a name of the bee type
* the species/branch of the bee
* how long the bee will stay in the hive after it comes back with nectar (in ticks)
* how "productive" a bee is - how may of its items it makes per iteration
* if the bee occurs naturally in the world (if this is set to `true` then the bee will be automatically added to the natural world)
* if the bee likes humid biomes (see https://minecraft.wiki/w/Biome - it's to do with the downfall in the biome being above 0.85)
* the bees preferred temperature, although they will operate in +- 0.2
* the primary item generated, this is obtained using shears
* the secondary item generated, this is obtained using a bottle (this parameter does not need to exist if you do not need it)

added bees will also automatically generate textures if you use `fabric/runDatagen`

## adding bee breeding combinations
you can add a breeding combination to you bee using 
```java
BeeLookups.addBreedingCombination("busy","civil","stringy",0.3f);
```
where you need:
* one type of bee
* another type of bee
* the type the bee can become (or the "mutation")
* the chance this will occur when a breeding check occurs (approximately every 5000 ticks, assuming a hive has a space, and at least two bees)

## adding centrifuge recipes
Whilst not technically directly bee related (the centrifuge doesn't actually check if it's bee related, so, go ham) for most intents and purposes centrifuge recipes are related to bees, you can add a new recipe as such (It does not matter when you register the recipe, it checks each tick)
```java
CentrifugeRecipes.RECIPES.put(Reforested.FIBROUS_COMB,new ChancePair[]{new ChancePair(Items.STRING,0.9f),new ChancePair(Items.STRING,0.5f),new ChancePair(Reforested.PROPOLIS,0.3f)});
```
* the first entry is what you put in the centrifuge
* the next entry is an array of ChancePairs, which are constructed with an item and the chance to get the item






