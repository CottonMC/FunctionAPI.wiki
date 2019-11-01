New content (items, blocks) can be registered into the game with a separate function system.
You have to put `*.mccontent` files under `<minecraft home>/functioanpi/<your namespace>/content`. They are handled like function files, but only the ones in the root folder will run on init.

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

## Block settings

It allows you to set the properties of the registered blocks. It will affect all of the blocks you registered!

`blocksettings mininglevel <integer>`
`blocksettings disableitem` removes the item form of the blocks
`blocksettings invisible` makes the block invisible
`blocksettings ethereal` disables collision
`blocksettings air` the block will be treated like air
`blocksettings nomobspawning` disables mob spawning on the block.
`blocksettings type stairs|slab|fence` sets the type of the registered blocks (use fence for walls)

`blocksettings rendermode translucent|cutout|cutoutmipped` translucent will let you use transparent textures, cutout is what glass uses, cutoutmipped is what leaves use (same as glass, looks better from afar in large quantities)
`blocksettings tool pickaxe|axe|shovel|hoe|sword` Sets the tool to mine the blocks

### Material

`blocksettings material <material>`

* air
* anvil
* bamboo
* bamboo_sapling
* barrier
* bubble_column
* cactus
* cake
* carpet
* clay
* cobweb
* earth
* egg
* fire
* glass
* ice
* lava
* leaves
* metal
* organic
* packed_ice
* piston
* plant
* portal
* pumpkin
* redstone_lamp
* replaceable_plant
* sand
* seagrass
* shulker_box
* snow
* snow_block
* sponge
* stone
* structure_void
* underwater_plant
* water
* wood
* wool

### Sound

Sets the sounds of the block (break, step etc)

`blocksettings sound <soundgroup>`

* anvil
* bamboo
* bamboo_sapling
* coral
* crop
* glass
* grass
* gravel
* ladder
* lantern
* metal
* nether_wart
* sand
* scaffolding
* slime
* snow
* stone
* sweet_berry_bush
* wet_grass
* wood
* wool

