All recipes are removed by unique identifier. To find the unique identifier, open the JEI page for a rustichromia machine and shift hover over the gear icon.

## Results
All `result[]` parameters are actually `IAny[]`.
Supported elements of `result[]` parameters:
- Itemstack (eg `<minecraft:stone>`) - Will be ejected like a normal item
- Weighted ItemStack (eg `<minecraft:diamond> % 20`) - Will be ejected like a normal item
- Blockstate - Will be placed at the output

## Quern
```
mods.rustichromia.Quern.add(String id, IIngredient[] inputs, result[] outputs, double minPower, double maxPower, double time);
mods.rustichromia.Quern.remove(String id);
mods.rustichromia.Quern.removeAll();
```

## Gin
```
mods.rustichromia.Gin.add(String id, IIngredient[] inputs, result[] internal, result[] external, double minPower, double maxPower, double time);
mods.rustichromia.Gin.remove(String id);
mods.rustichromia.Gin.removeAll();
```
### Internal and External
The internal buffer will only be ejected if the Gin is turned off (no power input).

## Assembler
```
mods.rustichromia.Assembler.add(String id, int tier, IIngredient[] inputs, result[] outputs, double minPower, double maxPower, double time);
mods.rustichromia.Assembler.remove(String id);
mods.rustichromia.Assembler.removeAll();
```
### Tier
- 1 - Single Assembler, has 2 input slots
- 2 - Double Assembler, has 4 input slots
- 3 - Advanced Assembler, has 6 input slots