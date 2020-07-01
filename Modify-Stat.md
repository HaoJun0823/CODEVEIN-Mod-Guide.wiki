Guys, let me talk about how to modify the attributes and requirements of blood codes and equipment.
This is relatively simple but requires careful work. I am modifying uasset by modifying the binary (Hex Hack). So there are still limitations.

**You need to prepare a Hex Editor, I use HxD Hex Editor ([https://mh-nexus.de/en/hxd/](https://mh-nexus.de/en/hxd/)), which is free and useful, when you install it, we can start:**

# 1. Unlock the game's data file.
Just use Umodel, the content we want to export is: {Umodel directory}
\Game\Characters\Blueprints\Player

![Umodel ](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/1.png)

**The "DA_" files in the folders BloodCode, Jinkaku, Ketsuki, and Weapons can be modified according to this tutorial.**


# 2. Find the object file you need to modify, copy it out, and create a path that can replace the game source file.

This time we demonstrate how to modify the eclipse minions, this is located in: **{your extracted directory}\Game\Characters\Blueprints\Player\Jinkaku\Gauntlet\DA_JinkakuArticle_Gauntlet9**

![The exported file](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/2.png)

**We need two files, uasset (index) and uexp (data?), and the target of our modification will always start with "DA_", please ignore "BP_", because I don't know how to explain those files.**

Copy these two files, and then create a package Mod file path, used to cover the original file of the game, this file path should be like this:

Just like me:
Super_Venous_Claw_1_53_P\CodeVein\Content\Characters\Blueprints\Player\Jinkaku\Gauntlet

**In short, take it from where you took it. Note that the root directory of the file you extracted is "Game\", but in fact we need "CodeVein\Content\"**

![Your established path](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/3.png)

Then, we can open the Hxd Hex Editor and start modifying.

![HxD](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/4.png)

# 3. Replace content

**We only open uasset (uexp guarantees compatibility for subsequent version updates),**

![Open the uasset file](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/5.png)

Don't panic, **we use Ctrl+F (or "Search" under the "Edit" menu) to open the search interface:**

[Find](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/1.png)

**After inputting two "::", select "all" in "Find Directory", and finally, click the "Search All" button.**

![https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/7.png](Results)

**You can see the result at the bottom, which is what we want to modify.**

The way to refer to objects in C++ is ::, so we can replace these sub-references.

**Note: As you can see, these references are not repeated, because this is not the actual attribute value definition, so when you replace C_Plus with S_Plus, the game will replace all C+ of the equipment with S+, whether it is in The attribute is still required.**