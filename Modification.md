## Introduction
Recipes and machines can easily be added, removed, or modified by simply adding plain text files to the configuration directory (specified as the first argument when running the program). The types and locations of the files are shown here.

## Init File
Tired of always switching to assembling machine 3 when starting it up? Create an init file, which is just a series of commands, and run the program with the init file passed as the second argument.

Format:
```
<Command 1>
<Command 2>
<Command 3>
...
```
Example:
```
/level assembling machine 3
/level furnace 3
/machineoff furnace
/raw electronic circuit
```

## Items and Fluids Lists
There is a file that contains the list of all valid items, and another that contains fluids. Items can be found in <code>\<config directory>/items</code>, and fluids can be found in <code>\<config directory>/fluids</code>. These files are used to ensure no typos or invalid items are used in recipes, to make mistakes easier to catch. This way, one does not end up writing "electronic circuts" in a file, and not notice until they are trying to find ratios for the item that uses them.

These files are both just a list of names separated by newline characters. The only difference between the items and fluids is that items are only allowed to be integers in recipes.

Format:
```
<Item 1>
<Item 2>
<Item 3>
...
```
Example:
```
Electronic Circuit
Copper Cable
Iron Plate
Copper Plate
```

## Recipe Files
Recipe files specify the time it takes to make something, what it makes, how many it makes, and what ingredients are required. The machine that they are created in is not specified by the recipe, but by the folder it is in. For example, a recipe made in a chemical plant would be found in <code>\<config directory>/recipes/chemical plant</code>, or more generally, <code>\<config directory>/recipes/\<machine type></code>. The machine type folder is always lower case, and machine types are defined in their own files.

Format:
```
<Time>
<Output Item> : <Output Count>
<Input Item 1> : <Input Item 1 Count>
<Input Item 2> : <Input Item 2 Count>
<Input Item 3> : <Input Item 3 Count>
...
```
Example:
```
0.5
Electronic Circuit : 1
Iron Plate : 1
Copper Cable : 3
```

## Machine Files
Machine files specify a type of machine, as well as different levels of that machine, which can each have their own crafting speed. They are found in the directory <code>\<config directory>/machines</code>.

Format:
```
<Machine Type Name>
<Name Level 1> : <Crafting Speed Level 1>
<Name Level 2> : <Crafting Speed Level 2>
<Name Level 3> : <Crafting Speed Level 3>
...
```
Example:
```
Furnace
Stone Furnace : 1
Steel Furnace : 2
Electric Furnace : 2
```