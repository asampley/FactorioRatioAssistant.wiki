## Introduction

Welcome to the Factorio Ratio Assistant wiki!

The Factorio Ratio Assistant is useful for calculating ratios on how many assembling machines, or furnaces, or chemical plants, etc. you need to create a finished product, without waste. As an example, you need 3 machines creating copper cables, and 2 machines creating electronic circuits in order to fully utilize each machine. This is not too difficult to calculate by hand, but more complex recipes such as a processing unit quickly become tedious to do by hand. That is where the Factorio Ratio Assistant comes in.

The program is currently a command line only program that runs on java. You will need java 8 to get it to work. Once you get it running, you merely have to type in the name of an item, and the correct ratio for all the components it knows how to craft will be output in a tree format. Additional information is also given, such as the total number of each machine required and the raw materials consumed per second.

There are additional commands to augment the usefulness of this program, outlined <here>. Some examples include disabling certain recipes (do you really want to worry about furnaces all the time?), or changing the level of the machines used (because assembling machine 1 isn't going to cut it). More information can be found [here](https://github.com/asampley/FactorioRatioAssistant/wiki/Commands)

The ratio assistant is designed so that recipes and machine speeds can be changed easily by modifying plain text files. This means it is easy for any user to modify a recipe if it changes in a future patch, or add recipes or machines that may have been added by mods. More information can be found [here](https://github.com/asampley/FactorioRatioAssistant/wiki/Modification)
