## Introduction

Welcome to the Factorio Ratio Assistant wiki!

The Factorio Ratio Assistant is useful for calculating ratios on how many assembling machines, or furnaces, or chemical plants, etc. you need to create a finished product, without waste. As an example, you need 3 machines creating copper cables, and 2 machines creating electronic circuits in order to fully utilize each machine. This is not too difficult to calculate by hand, but more complex recipes such as a processing unit quickly become tedious to do by hand. That is where the Factorio Ratio Assistant comes in.

The program is currently a command line only program that runs on java. You will need java 8 to get it to work. Once you get it running, you merely have to type in the name of an item, and the correct ratio for all the components it knows how to craft will be output in a tree format. Additional information is also given, such as the total number of each machine required and the raw materials consumed per second.

There are additional commands to augment the usefulness of this program, outlined <here>. Some examples include disabling certain recipes (do you really want to worry about furnaces all the time?), or changing the level of the machines used (because assembling machine 1 isn't going to cut it). More information can be found [here](https://github.com/asampley/FactorioRatioAssistant/wiki/Commands)

The ratio assistant is designed so that recipes and machine speeds can be changed easily by modifying plain text files. This means it is easy for any user to modify a recipe if it changes in a future patch, or add recipes or machines that may have been added by mods. More information can be found [here](https://github.com/asampley/FactorioRatioAssistant/wiki/Modification)

## Installation
Download everything in the build folder. If you do not have Java 8 installed, install it.

## Usage
Run the FactorioRatioAssitant.jar by opening a command line and typing <code> java -jar FactorioRatioAssitant.jar ./0.15.11 </code>. If you are in a different directory than where the jar file is, this command will differ. The <code> ./0.15.11 </code> argument refers to where the program will read the recipes from, and can be changed to any directory which has a similar structure (this can be used by having different directories for different patches or mod configurations). An optional second argument can be supplied as an init file, such as the example on <code> java -jar FactorioRatioAssistant.jar ./0.15.11 ./init.txt </code> (for more details, see [wiki](https://github.com/asampley/FactorioRatioAssistant/wiki/Modification#init-file)).

Once the program is running, all you need to do is type the name of the item that you would like to find the correct ratio for. This will give you a tree structure with the number of machines needed for each component along the way (that there is a recipe for). By default this uses the Assembling Machine 1, but can be changed using some commands.
