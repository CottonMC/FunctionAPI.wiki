The `inventory` command allows you to manipulate inventories directly.
This command is really complex, your best bet is going off of the in-game help.

```
inventory amount(int)
         -> move block/entity block/entity selector(source) block/entity block/entity selector(target)
         -> item(an item argument)
                  -> move block/entity block/entity selector(source) block/entity block/entity selector(target)
                  -> damage block/entity block/entity selector eventID
                  -> consume block/entity block/entity selector eventID
```
Damage and consume will launch events, if the target item could be damaged or removed. The damage/removed amounts are taken from the `amount argument`.

Move without a filter takes the first available item. If you put in an amount higher then the amount in the inventory, then it will move everything.

If there is no block with an inventory in the given location, then the command will use all of the floating items in that position. If you target a position without an inventory, the items will be dropped into the world.

Blocks also need to be supplied with a side to interact with.