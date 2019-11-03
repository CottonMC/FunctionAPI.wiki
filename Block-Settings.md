The `blocksettings` allows you to set the properties of the registered blocks. It will affect all of the blocks you registered!

`blocksettings mininglevel <integer>`

`blocksettings disableitem` removes the item form of the blocks

`blocksettings invisible` makes the block invisible

`blocksettings ethereal` disables collision

`blocksettings air` the block will be treated like air

`blocksettings nomobspawning` disables mob spawning on the block.

`blocksettings type stairs|slab|fence` sets the type of the registered blocks (use fence for walls)

`blocksettings rendermode translucent|cutout|cutoutmipped` translucent will let you use transparent textures, cutout is what glass uses, cutoutmipped is what leaves use (same as glass, looks better from afar in large quantities)

`blocksettings tool pickaxe|axe|shovel|hoe|sword` Sets the tool to mine the blocks with.

### Blockstate
You can also add blockstate properties to your blocks.

`blocksettings state boolean <name>` adds a boolean (true/false) property

`blocksettings state range <name> <min> <max>` adds a number range property, from min to max (eg 0-15)

`blocksettings state <name> <value>` adds a named property, with a string(text) value. calling it again with the same name will add a new value to it.

### Built-in types

`blocksettings type stairs|fence|slab|normal` will make the blocks behave like built-in vanilla blocks.(hitbox, placement etc)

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

