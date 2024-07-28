For whatever reason this is somewhat trickier than the other things here:

firstly you need to register your beehive to Reforested because of how block entities work, use:

```java
ADD_BEEHIVE.add(Reforested.APIARY_BLOCK);
```

then you need to make sure you register your hive as a point of interest (do this in your initializer)
```java
Reforested.registerPOI(RegistryKey.of(RegistryKeys.POINT_OF_INTEREST_TYPE,Identifier.of("reforested","apiary")),ImmutableSet.copyOf(APIARY_BLOCK.getStateManager().getStates()), 0, 1);
```

then you need to make sure you add your hive to `minecraft/tags/block/beehives` and `minecraft/tags/point_of_interest_type/bee_home`

eventually this process may be streamlined