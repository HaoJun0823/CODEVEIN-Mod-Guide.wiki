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
