# 基础 - KSP 如何对自己进行配置
KSP 大量运用了 ConfigNode（配置节点）这个东西来定义各种配置行为。Modder 们主要通过这个方式来对部件 (Parts) 进行配置。[这里有个地方有个文档专门介绍了这些东西（英文 Wiki 页面）](https://wiki.kerbalspaceprogram.com/wiki/User:Greys)。但为了彰显本文档的存在目的，我们先给出以下内容：

```
// 这是注释。 任意一行中的所有在 // 后面的内容都会被 KSP 忽略。
// 我们会用注释来对下面出现的 ConfigNode 进行解释。

// 这是个 top-level 节点，可以翻译为顶层节点，意为最外层的节点。要注意，定义节点名称不要忘了后面要跟着一对大括号
PART
{
    // 这个定义并初始化了 name（名称）的值。这只是个标准的【名称-值（name/value）】对，你可以理解为计算机学科中的【键-值对（key-value）】
    // 不过这种名称定义为“name”的键值，在 MM 中会受到一点特殊待遇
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
现在你可以在文件中任意地方使用 NEEDS 这个语法段。这不仅仅只是个 MM patch 了，这个玩意理论上可以用在任何地方：值、节点、patch，只要你喜欢，随便用。（这是前所未有的史诗级新功能）

举个例子：
```
PART:NEEDS[RealFuels|ModularFuelSystem]
{
    name = myPartName

    description:NEEDS[RealFuels&!ModularFuelSystem] = 安装 real fuels 时显示这个字段
    description:NEEDS[ModularFuelSystem&!RealFuels] = 安装 modular fuel system 时显示这个字段
}
```

所以有啥用呢，这意味着首先定义的这个部件只会在 GameData 下出现了 RealFuels 或是 ModularFuelSystem 文件夹时（即安装了 real fuels 或是 modular fuel system 的时候）才会被定义。然后根据出现的文件夹名称，description 字段会有 2 个不同的选择。

如果你是个 Mod 开发人员，想根据安装的内容来创建不同的部件，这就会非常有用。（PS. 实际上汉化也可以这么用，就是太烦）

这个 NEEDS 语法段的依赖项判断是基于下面：

* 某个 .dll 文件中的 Assembly name（程序集名称）
* 在 GameData 目录下存在的子文件夹名称。（如文件夹名称中存在空格也会被当成没有空格的名称，但还是请把空格去掉：`GameData/My Mod`=>`:NEEDS[MyMod]`）
* FOR[Blah] 的定义也会是 NEEDS[Blah]

利用程序集名称（Assembly name）作为判断（那种编译生成后的 DLL 文件就有这个内容）可以让你总是能够让 MM 调用到那个文件，不怕重命名 DLL 文件名称后 MM 就调用失效。程序集名称通常和 DLL 文件名称是一致的，通常，但不总是。你可以在文件资源管理器中找到那个 DLL 文件，然后右键-**属性**，然后选择**详细信息**，**文件说明**就是这个DLL的程序集名称。

你可以在 NEEDS 语法段内使用`&`（英文 ampersand）用来进行`逻辑与（AND）`操作，`|`（英文 pipe）来进行`逻辑或（OR）`操作，`!`（英文 exclamation）进行`逻辑非（NOT）`操作。为了向下兼容，逗号`,`（英文 comma）将作为`&`的别名（alias）使用。如果你组合使用了一堆`|`和`&`，例如`NEEDS[Mod1|Mod2&!Mod3|Mod4]`这语句等同于`(Mod1 OR Mod2) AND ((NOT Mod3) OR Mod4)`。在 MM 中括号不改变任何操作符的优先级顺序，作者声称实现这个功能呢对于一个解释器来说太过于复杂了。总会有个办法能只是利用这种形式来表示出你想要的约束条件，尽管可能写出来会很复杂，但是现在为止还没有真正看到那种非常非常复杂的用例。

在下面的章节中，为了文字内容清晰，我没有放入 NEEDS 语法段，但是再提一次，你可以在任何位置使用 NEEDS

## Patch 中可用的操作符 - 还有运算顺序

Patch 的一般形式为：

`<Op><Name-With_Wildcards>(,<index>)?`

`<操作符><带通配符名称>(,<index>)?`

现在将其分解：

* `<Op>`（Operator，操作符） 是下列其中之一
  * 不写，用来[插入](#插入Insert)
  * `@` 用来[修改](#修改)
  * `+`或`$`用来[复制](#复制)
  * `-`或`!`用来[删除](#删除)
  * `%` 用来[编辑或新建](#编辑或新建)
* `<Name-With_Wildcards>`：这可能会让你和值的名称混淆。通配符（Wildcards）不总是适合在任意操作中使用。通配符比如`?`，可代表任意的单个字符；`*`代表任意的字符串。请注意，patch 中的值名称只能够含有字母和数字。如果名称中包含空格或其他字符，请用`?`来匹配。
* `(, <index>?)`：Optional index. Again, not available with every option. Not that these indexes are ''with respect to all name matches'' not the total index in the node. I will support negative indexes for running back through the list soon. Also * is not yet supported.（没搞懂，先不翻）

节点（node）的一般形式为：

`<Op><NodeType>([<NodeNameWithWildcards>])?(:HAS[<has block>])?(, <index-or-*>)?`

`<操作符><节点类型>([<带通配符的节点名称>])?(:HAS[<HAS的语句段>])?(, <index-or-*>)?`

* `<Op>`：操作符，跟上面的一样
* `<NodeType>`：通常是 MODULE 或其他类似的。不能出现通配符（无法想象怎么会用到）
* `([NodeNameWithWildcards])?`：可选项，这是节点内的 name = <name> 值的通配符匹配。
  * 这等同于`:HAS[#name[<NodeNameWithWildcards>]]`，操作为过滤掉其他不带 name 的节点（这种节点不会很多，但还是会有的）。现在有个`FOOBAR[*]`语句，这意味着该语句将不会选中所有的类型为`FOOBAR`的节点，而只会选中那些定义了 name 的 FOOBAR 类型的节点。（如果你想要选择所有的 FOOBAR 节点，使用`FOOBAR, *`语句）
* `(:HAS[has block])?`：可选项。你不能（目前还不能）在 HAS 里使用 index。This has been described previously. If this is present then all matches will be matched, there's no indexing available currently. 
* `(,<index-or-*>)?`：Index to select particular match zero-based. 0 is the first node, -1 is the last node. Values "off the end" will match the end, so large positive matches the end, and large negative matches the beginning. Again this matches ''against everything the wildcard selects in order''. * here will match everything.

### 插入（Insert）

插入是默认的操作符：如果你没有指定任何其他的操作符，那么这个 patch 的行为就是插入操作。你现在可以指定要插入的位置索引，否则将默认在列表后端插入。

举个例子：

```
@PART[partName] 
{
    node_stack_atend = 0.0, 7.21461, 0.0, 0.0, 1.0, 0.0
    node_stack_atstart,0 =0.0, -7.21461, 0.0, 0.0, -1.0, 0.0  
    // 在列表开头插入 MODULE
    MODULE,0 
    {
        name = ModuleSomething
    }
}
```

这段语句首先会在 partName 中的键值对列表添加 2 个新的值，名称为node_stack_atend会在列表末尾添加，名称为node_stack_atstart会在列表开头添加，同时在列表开头中插入一个新的 module 模块。

很明显的，通配符、* indexes，还有其他的都不可用。只有这个值或者节点名称可以用。如果你输入了通配符，那么将会在输出流中一字不差的结束。

### 修改 - @

在指定位置修改某个节点（node）或值（value）。修改后列表内的顺序不会被调整（2.0.9 版本后的新功能）

对于节点（node）来说，存在的所有项都能用来指向定位到这个节点，包括index、* index、HAS和 name 中的通配符。如果有多个匹配项且没能提供index的值，则只会修改第一个匹配项。

举个例子

```
@MMTEST[nodeEdit]
{
	// edit by name, will select the first one if multiple nodes with same name
	@MODULE[module2] { ... }
	// edit by wildcard, will select the first module with name ending with 2.
	@MODULE[*2] { ... }
	// edit by index - will edit the second module (0 based indexing )
	@MODULE,1 { ... }
	// edit by name and index - will edit the second module with name=module2
	@MODULE[module2],1 { ... }
	// edit by wildcard and index - will edit the sixth module with name ending with 2. If there's no fifth, edit the last one defined
	@MODULE[*2],5 { ... }
	// edit by wildcard and index - edit the last module with three letter name starting with c
	@MODULE[c??],-1 { ... }
        // edit with wildcarded index - will edit all modules under the part. Use carefully!
        @MODULE,* { ... }
        // edit with wildcard and wildcarded index - will edit all modules with name ending with 2.
        @MODULE[*2],* { ... }
}
```