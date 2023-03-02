# 基础 - KSP 如何对自己进行配置
KSP 大量运用了 ConfigNode（配置节点）这个东西来定义各种配置行为。Modder 们主要通过这个方式来对部件 (Parts) 进行配置。[这里有个地方有个文档专门介绍了这些东西（英文 Wiki 页面）](https://wiki.kerbalspaceprogram.com/wiki/User:Greys)。但为了彰显本文档的存在目的，我们先给出以下内容：

```
// 这是注释。 任意一行中的所有在 // 后面的内容都会被 KSP 忽略。
// 我们会用注释来对下面出现的 ConfigNode 进行解释。

// 这是个 top-level 节点，可以翻译为顶层节点，意为最外层的节点。要注意，定义节点名称不要忘了后面要跟着一对大括号
PART
{
    // 这个定义并初始化了 name（名称）的值。这只是个标准的【名称-值（name/value）】对，你可以理解为计算机学科中的【键-值对（key-value）】
    // 不过这种名称定义为“name”的键，在 MM 中会受到一点特殊待遇
    name = myPart

    // 这里是另外一个同样的东西。注意定义的时候一定要是【名称 = 值（name = value）】的形式。你不能在定义的时候只有名称而没有给出值，
    // 但是你可以单单给出一个值而省略掉名称（名称被会当成空的字符串）
    module = Part

    // 这是个一个名称为“MODULE”的节点（node）。这是一个集合，可以为了你后来加入更多定义的值和模块
    MODULE
    {
        name = ModuleEngines
    }
}

// 这是一个 patch（补丁）。 值得注意的是这个前缀：这里的“@”代表进行编辑操作（edit），“+”或“$”代表复制操作（copy），
// “-”或“!”代表删除操作（delete），“%” 代表【编辑或新建（edit-or-create）】操作。
// 这个 patch 意思是要对一个已存在的顶层节点来进行修改操作
@PART[myPart]
{
    // 对名称为“module”的值进行修改
    @module = PartEnhanced

    // 删除所有的“MODULE”节点
    -MODULE,* { }
}
```
### 顶层节点（Top-level Node）
（作者鸽了，我也没办法，只能鸽）
### Selection
（原文只有一个 Soon，也是鸽）
### Patch 应用顺序（Patch order）
用 BEFORE、FOR 和 AFTER 这些关键字用来控制你写的 patch 的应用顺序，详情请看[这个页面]()。
### 样例
在`GameData/New_Horizons/.../SomePlanet.cfg`（New Horizons 这是个老牌星球包 Mod 了，不知道 1.12 还能不能用）里：
```
// 这会在 Kopernicus 之后运行
@Kopernicus:AFTER[Kopernicus]
{
...
}
```
在`GameData/MyMod/.../MyMod.cfg`里：
```
// 这会在 New_Horizons 之后运行 这里多嘴一下，New_Horizons 是 GameData 里的存在的文件夹名称而不是 Mod 名称
@Kopernicus:AFTER[New_Horizons]
{
...
}
```
### 依赖项（Dependency）
（与作者同鸽，下节有看）
## Mod 依赖检查（Mod dependency checking）
现在你可以在文件中任意地方使用 NEEDS 这个语法段。这不仅仅只是个 MM patch了，这个玩意理论上可以用在任何地方：值、节点、patch，只要你喜欢，随便用。（这是前所未有的史诗级新功能）
举个例子：
```
PART:NEEDS[RealFuels|ModularFuelSystem]
{
    name = myPartName

    description:NEEDS[RealFuels&!ModularFuelSystem] = 这个地方会在安装了 real fuels 时生效
    description:NEEDS[ModularFuelSystem&!RealFuels] = 这个地方会在安装了 modular fuel system 时生效
}
```
所以有啥用呢，这意味着首先定义的这个部件只会在 GameData 下出现了 RealFuels 或是 ModularFuelSystem 文件夹时（即安装了 real fuels 或是 modular fuel system 的时候）才会被定义。然后根据出现的文件夹名称，description 字段会有 2 个不同的选择。
如果你是个 Mod 开发人员，想根据安装的内容来创建不同的部件，这就会非常有用。（PS. 实际上汉化也可以这么用，就是太烦）
这个 NEEDS 语法段的依赖项判断是基于下面：
- 有指定名称的 .dll 插件文件
- 在 GameData 目录下有个指定名称的子文件夹。（文件夹名称中存在空格也会被当成同一个，但还是请把空格去掉：`GameData/My Mod`=>`:NEEDS[MyMod]`）
