There are several commands in addition to just typing the item name to get the correct ratio. They are outlined here. Similar information can be obtained for each command using <code>/help \<command></code> from the program.

| **Command** | **Description** | **Example** |
|-------------|-----------------|-------------|
| <code>/commands</code> | Print a list of all the commands possible. | <code>/commands</code> |
| <code>/help \<command></code> | Print the help information for a command. If no command is supplied, than it is equivalent to calling <code>/help help</code>. | <code>/help raw</code> |
| <code>/recipe \<item></code> | Prints the recipe that is used in solving ratios. This will print a recipe even if it is currently disabled by a call to <code>/raw</code>. | <code>/recipe boiler</code> |
| <code>/craft \<item></code> | A command which is equivalent to just typing in the item name. Prints the ratio of machines for crafting. | <code>/craft advanced circuit</code> |
| <code>/level \<machine type> \<level> | Changes the level of a type of machine. This affects the time to make an item for ratio calculations. | <code>/level assembling machine 3</code> |
| <code>/raw \<item></code> | Ignore any recipes for this item, so that no machines that make it are included in the ratio. This may be useful if you have another factory already making a surplus of this item. | <code>/raw electronic circuit</code> |
| <code>/unraw \<item></code> | Opposite of <code>/raw</code>. This readds any recipes for an item so that machines are once again included for this item in ratio calculations. | <code>/unraw electronic circuit</code> |
| <code>/machineoff \<machine type></code> | A convenient command that is equivalent to making all items that are produced by a machine considered raw. The same effect could be achieved with many <code>/raw</code> commands. This means that individual recipes can still be turned on after this call using <code>/unraw</code>. | <code>/machineoff furnace</code> |
| <code>/machineon \<machine type></code> | Opposite of <code>/machineoff</code>. This will turn on all recipes made by a machine. Note that this will override previous uses of <code>/raw</code> for recipes using this machine as well. | <code>/machineon furnace</code> |