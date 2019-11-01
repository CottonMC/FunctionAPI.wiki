New content (items, blocks) can be registered into the game with a separate function system.
You have to put `*.mccontent` files under `<minecraft home>/functionapi/<your namespace>/content`.Only the ones in the root folder will run on init, anything in subfolders can be included, but will not run on their own.

Every file in the root will be executed separately, they will not have any effects on each other's results, even if they include each other! (At this point there is no protection against recursive includes (including 2 files from each other)!)
# Commands

## Print

Prints a message to the game's console.
`print <string>`

## Include

It allows you to import another script by its identifier.
It is recommended that you have all of your included scripts in a subfolder, so they would not run!
eg:
`include function_api:include/included`

## Register

The `register` command adds a new identifier to the context. 

`register block namespace:path`

`register item namespace:path`

You can also add a postfix to the name:
`register addpostfix <string>`


It is useful when you want to register multiple variants of the same block, you can register the main names in one file, and have a single file that converts all of them to stairs, slabs etc.

### example

include/blocks.mccontent
```
register block test:mat1
register block test:mat2
```
gravel_ore.mccontent
```
#include the names from the ores
include test:ores
#make them gravel
include function_api:api/make_gravel
#
register addpostfix gravel
```
ores.mccontent
```
register addpostfix ore
include test:include/blocks
```

registers:
* test:mat1_ore_gravel
* test:mat1_ore_gravel
* test:mat1_ore
* test:mat1_ore

If another entry is added to include/blocks.mccontent, the ore and gravel_ore files will cause the mod to register those variants with no more effort on your part.

# Built-in helpers

The following scripts can be included for specific settings:
* function_api:api/make_sand -> Will set up the block to behave like sand, falling not included atm.
* function_api:api/make_gravel -> Will set up the block to behave like gravel, falling not included atm.
* function_api:api/make_glass -> Will set up the block to behave like glass, translucency, and sounds.

