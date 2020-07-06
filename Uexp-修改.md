**警告:这是很复杂的东西，而且我没有能力做得更好或者写一个强大的工具，如果你可以，你可以通过这个方式来修改一切内容。**

**同时，我也希望真正的天才能够去创造一个蓝图修改器，这样大家都可以制作自定义物品。**

伙计们，我给你们一点我研究到的方式来修改uexp。

打开一个uexp，uasset里有一些数据索引，例如(Buyprice)，如果你很擅长，你可以对照去修改，那些是不错的参考。

![](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/e_1.png)

我要修改的是DLC的Ice Pillar，这个技能冷却20秒，消耗7点，我打算修改为消耗5点，冷却1秒。

同样的，请您搜索，整数或者是小数，来搜索7或者20。

![](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/e_2.png)

如果能得到唯一的答案，恭喜！这就是了！如果有多个，请你多次修改尝试。

一般来说，类型是一样的，比如冷却时间如果是float，那么其他文件里也会是float。

![](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/e_3.png)

找到之后，我们在右边直接输入5，程序会自动修改好。

![](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/e_4.png)

然后我们再搜索20，再改成5，这也是个float，如果你找不到，你可以试试整数，都改好之后，我们打包。

然后去测试。

![](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/e_5.png)

![](https://github.com/HaoJun0823/CODEVEIN-Mod-Guide/blob/master/e_6.png)