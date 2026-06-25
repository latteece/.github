# Latteece

Latteece is a language designed to generate rules for [DDNet](https://ddnet.org) ([GitHub repository](https://github.com/ddnet/ddnet)). Its goal is to simplify writing rules by providing a more user-friendly and powerful syntax.

You can use the [online transpiler](https://latteece.github.io/website/) to convert Latteece into DDNet rules. For more information on how to write Latteece, check out the [wiki](https://github.com/lomination/Latteece/wiki).

Special thanks to Toom for significant technical help and advice with Scala, Ssor for support and ideas, and [archimede67](https://github.com/archimede67) for fixing [bugs](https://github.com/ddnet/ddnet/issues/8134) that almost led me to abandon the project!

## About

### DDNet Rules Introduction

DDNet is a 2D retro platformer where the player controls a tee. Each tee has a hook that is the main mechanic of the game. The DDNet client also includes a map editor which features an automapper. The automapper allows for automatic placement of tiles depending on given conditions on the adjacent tiles. For instance, detecting through the analysis of the adjacent tiles that a tile is a corner, a corner appearance can be automatically assigned. Inorder to specify the conditions that must be met to place given tile, the mapper must write rules: they describe, for each tile of a tileset, the conditions for it to be placed.

### Why Latteece?

Writing rules for the DDNet automapper is often tricky. It can be confusing because of its format which is neither readable nor intuitive. Moreover, writing rules is often about writing the same patterns: first making grass or freeze, then adding 2×2 or 3×3 shapes and finally finishing with some random variations.

That's why Latteece was born. It enables anyone to make rules thanks to a simpler usage. Its goal is to make rules accessible to anyone instead of the "more developpers" ones.

It follows a linear structure like the original DDNet rules format. The patterns have been implemented into commands to improve both the readability and the ease.

## Repositories

### Compiler [(link)](https://github.com/latteece/compiler)

The program that allows to convert Latteece into DDNet rules.

### Website [(link)](https://github.com/latteece/website)

The website of Latteece, that can be visited at [latteece.github.io/website](https://latteece.github.io/website).

### Wiki [(link)](https://github.com/latteece/wiki)

The wiki of the language, including usefull documentation and tutorials. The content can either be viewed with a markdown rendered or via the [website](https://latteece.github.io/website/wiki).

## Contributing and Issue Reporting

Contributions are welcome on all Latteece repositories! There are many ways to help this project so if you are motivated, feel free to contact @lomination on Discord.

Moreover, if you have any suggestions, feel free to reach out via GitHub issues or Discord.

If you would like to report an issue, please open a Github issue on the relevant repository!
- [Compiler](https://github.com/latteece/compiler): Latteece language or compiler features/improvements/bugs.
- [Website](https://github.com/latteece/website): website features/improvements/bugs.
- [Wiki](https://github.com/latteece/wiki): wiki content or formatting features/improvements/bugs.

## Usefull Links

This section is about related information and projects.

### Related documentation

#### DDNet official wiki [(link)](https://wiki.ddnet.org/wiki/Automapper)

The automapper page of the official DDNet wiki. Available in multiple languages.

#### Forum post [(link)](https://forum.ddnet.org/viewtopic.php?t=2428)

A tutorial for basic understanding of how the automapper works. Some parts are possibly outdated but the content can still be usefull to learn rules. Available in English and French.

#### Forum post [(link)](https://www.teeworlds.com/forum/viewtopic.php?pid=92492)

Another similar tutorial. Some parts are possibly outdated as well.

### Similar projects

#### Simple DDNet Automapper App [(link)](https://github.com/AssassinTee/SimpleDDNetAutomapper)

Work-in-progress stage application to create rules.

#### Teeworlds Automap Tool [(link)](https://github.com/ZonsaC/Teeworlds-Automapper)

Program to simplify the creation of rules.

#### Teeworlds Rule Generator [(link)](https://github.com/tw-tooling/tw-rule-generator)

Web-based tool designed to generate rules for grass and freeze patterns.

#### Rules++ [(link)](https://github.com/HiPulsar/rpp)

A language to generate rules more easily.
