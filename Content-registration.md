New content (items, blocks) can be registered into the game with a separate function system.
You have to put `*.mccontent` files under `<minecraft home>/functionapi/<your namespace>/content`.Only the ones in the root folder will run on init, anything in subfolders can be included, but will not run on their own.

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
`register postfix <string>`

It is useful when you want to register multiple variants of the same block, you can register the main names in one file, and have a single file that converts all of them to stairs, slabs etc.

# Built-in helpers

The following scripts can be included for specific settings:
* function_api:api/make_sand -> Will set up the block to behave like sand, falling not included atm.
* function_api:api/make_gravel -> Will set up the block to behave like gravel, falling not included atm.
* function_api:api/make_glass -> Will set up the block to behave like glass, translucency, and sounds.

