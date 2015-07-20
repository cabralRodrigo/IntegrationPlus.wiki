# Animal Scanner

![Animal Scanner](https://github.com/cabralRodrigo/IntegrationPlus/blob/master/wiki/blocks/animal_scanner.png)

The animal scanner enables you to scanner the animals on the world and read information about them.

## Usage
The animal scanner is used like any other computercraft peripheral. Just wrap as peripheral and use the following methods:

Method            | Documentation                                             | Returns
----------------- | --------------------------------------------------------- | ------------------------------
getAnimalsInRange | Gets information about all animals in the scanner's range | table (see information below)
getScannerRadius  | Gets the range of the scanner (in block radius)           | number

The table returned by the method **getAnimalsInRange** contains the following information:

Property  | Type    | Animals
--------- | ------- | ---------
id        | string  | All animals
type      | string  | All animals
health    | number  | All animals
maxHealth | number  | All animals
isChild   | boolean | All animals
nameTag   | string  | All animals (if the animal has a custom name)
color     | string  | Sheep
jump      | number  | Horse
speed     | number  | Horse
horseType | string  | Horse
isTamed   | boolean | All tamable animals
owner     | string  | All tamable animals that have a owner


## Recipes
The animal scanner comes in 3 tiers: basic, enhanced and advanced:

**Basic:** Scans all animals in a 1 blocks radius above

![Animal Scanner Basic Recipe](https://github.com/cabralRodrigo/IntegrationPlus/blob/master/wiki/blocks/animal_scanner_basic_recipe.png)

**Enhanced:** Scans all animals in a 2 blocks radius above

![Animal Scanner Basic Recipe](https://github.com/cabralRodrigo/IntegrationPlus/blob/master/wiki/blocks/animal_scanner_enhanced_recipe.png)

**Advanced:** Scans all animals in a 3 blocks radius above

![Animal Scanner Basic Recipe](https://github.com/cabralRodrigo/IntegrationPlus/blob/master/wiki/blocks/animal_scanner_advanced_recipe.png)