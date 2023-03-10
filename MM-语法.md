# 基础 - KSP 如何配置自己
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
用 BEFORE、FOR 和 AFTER 这些关键字用来控制你写的 patch 的应用顺序，详情请看[这个页面](Patch-优先级)。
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
现在你可以在文件中任意地方使用 NEEDS 这个语法段。这不仅仅用于 MM patch 上，这个玩意理论上可以用在任何地方：值、节点、patch，只要你喜欢，随便用。（这是前所未有的史诗级新功能）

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

如果你是个 Mod 开发人员，想根据安装的内容来创建不同的部件，这就会非常有用。_（PS. 实际上汉化也可以这么用，就是太烦）_

这个 NEEDS 语法段的依赖项判断是基于下面：

* 某个 .dll 文件中的 Assembly name（程序集名称）
* 在 GameData 目录下存在的子文件夹名称。（如文件夹名称中存在空格也会被当成没有空格的名称，但还是请把空格去掉：`GameData/My Mod`=>`:NEEDS[MyMod]`）
* FOR[Blah] 的定义也会是 NEEDS[Blah]

利用程序集名称（Assembly name）作为判断（那种编译生成后的 DLL 文件就有这个内容）可以让你总是能够让 MM 调用到那个文件，不怕重命名 DLL 文件名称后 MM 就调用失效。一般来说，程序集名称和 DLL 文件名称是同一个，通常是这样的，但总有不是的。好在你可以在文件资源管理器中查看程序集名称，只要先找到那个 DLL 文件，然后右键-**属性**，然后选择**详细信息**，上面的**文件说明**就是这个DLL的程序集名称。

你可以在 NEEDS 语法段内使用`&`（英文 ampersand）用来进行`逻辑与（AND）`操作，`|`（英文 pipe）来进行`逻辑或（OR）`操作，`!`（英文 exclamation）进行`逻辑非（NOT）`操作。为了向下兼容，逗号`,`（英文 comma）将作为`&`的别名（alias）使用。如果你组合使用了一堆`|`和`&`，例如`NEEDS[Mod1|Mod2&!Mod3|Mod4]`这语句等同于`(Mod1 OR Mod2) AND ((NOT Mod3) OR Mod4)`。在 MM 中括号不改变任何操作符的优先级顺序，作者声称实现这个功能呢对于一个解释器来说太过于复杂了。总会有个办法能只是利用这种形式来表示出你想要的约束条件，尽管可能写出来会很复杂，但是现在为止还没有真正看到那种非常非常复杂的用例。

在下面的章节中，为了文字内容清晰，我没有放入 NEEDS 语法段，但是再提一次，你可以在任何位置使用 NEEDS

## Patch 中可用的操作符 - 还有运算顺序

Patch 的一般形式为：

`<Op><Name-With_Wildcards>(,<index>)?`

`<操作符><带通配符名称>(,<index>)?`

现在将其分解：

* `<Op>`（Operator，操作符） 是下列其中之一
  * 不写，用来[插入](#插入)
  * `@` 用来[修改](#修改---)
  * `+`或`$`用来[复制](#复制----或-)
  * `-`或`!`用来[删除](#删除----或--)
  * `%` 用来[修改或新建](#修改或新建---)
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

### 插入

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

这段语句首先会在 partName 中的键值对列表添加 2 个新的值，名称为 node_stack_atend 会在列表末尾添加，名称为 node_stack_atstart 会在列表开头添加，同时在列表开头中插入一个新的 module 模块。

很明显的，通配符、* indexes，还有其他的都不可用。只有这个值或者节点名称可以用。如果你输入了通配符，那么将会在输出流中一字不差的结束。

### 修改 - @

在指定位置修改某个节点（node）或值（value）。修改后列表内的顺序不会被调整（2.0.9 版本后的新功能）

对于节点（node）来说，存在的所有项都能用来指向定位到这个节点，包括index、* index、HAS和 name 中的通配符。如果有多个匹配项且没能提供index的值，则只会修改第一个匹配项。

举个例子

```
@MMTEST[nodeEdit]
{
	// 根据 name 进行修改，如果多个节点拥有相同的 name 则选择只第一个
	@MODULE[module2] { ... }
	// 根据通配语句进行修改，只会选择第一个 name 的值以 2 结尾的 MODULE
	@MODULE[*2] { ... }
	// 根据 index 索引 - 会选择第2个 MODULE 进行修改操作 （index 以 0 开始）
	@MODULE,1 { ... }
	// 根据 name 和 index 修改 - 只会选择第 2 个出现且 name = module2 的 MODULE
	@MODULE[module2],1 { ... }
	// 根据通配语句和 index 修改 - 将会修改第 6 个 name 以 2 结尾的 MODULE，如果数量不满 6 个，则会修改最后一个符合匹配的项
	@MODULE[*2],5 { ... }
	// 根据通配语句和 index 修改 - 修改列表中最后一个 name 为 3 个字符且以 c 开头的 MODULE
	@MODULE[c??],-1 { ... }
        // 根据 wildcarded index 修改 - 将会修改这个 part 下所有的 MODULE。 谨慎使用！
        @MODULE,* { ... }
        // 根据通配符和 wildcarded index 修改 - 将会修改所有 name 以 2 结尾的 MODULE。
        @MODULE[*2],* { ... }
}
```

对于值来说，你还可对节点内现存在的项，基于其中的值进一步进行修改，修改方式可以通过标准算术运算符和字符串的正则表达式。注意：“如果没有指定 index，那么只有第一个匹配的项会被修改”。还有一旦用了`,*`，那么这个语句将会修改所有的匹配项，所以对于写 patch 的维护人员来说，还是老老实实用`,0`会比较好一些。

举个例子：
```
@PART[somePart1]
{
	// 未指定 index - 修改第 1 个
	@name = somePart2
	// 算术运算 - 加 5 然后乘以 20。仍然未指定 index 所以还是只修改第 1 个
	@numeric += 5
	@numeric *= 20
        @numeric != 2 // 对 numeric 的值的进行开方
	// 正则表达式。 对出现的任何“tw”替换为“mo”，所以这样会将“twotwo”变成“moomoo”
        // 还要注意指定 index
	@multiVal,1 ^= :tw:mo:
}
```

在使用正则表达式替换时，列表中出现的第 1 个字符会用来当做分隔符。你当然可以使用任何你喜欢的字符，但是`:`冒号通常会是一个很棒的选择。当然，同时很明显，在正则表达式中不要有这个字符存在。

请注意，在写正则表达式的时候通常是会让人抓狂的，你需要先不停的验证才能最终得到你想要的结果。假如你真的很想用这个功能，你应该要很熟悉正则表达式的原理，正则表达式怎么变来变去都难不倒你。在这个功能的使用上你最好参阅各种 .net 相关文档（[英文页面](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx) | [这是中文页面](https://learn.microsoft.com/zh-cn/dotnet/standard/base-types/regular-expression-language-quick-reference?redirectedfrom=MSDN)）或其他网站上的文档。作者不会为那些提出“正则表达式怎么写”的人提供任何帮助。请务必靠自己来解决这个问题。

这里是一些有用的正则语句：
* `:$: Some Extra Stuff:` `$`匹配字符串结尾，一个简单的方式来添加后缀
* `:^: Preamble :` 和上面的差不多，`^`匹配字符串开头
* `:^.*$: Preamble $0 Some extra stuff:` 结合上述 2 种语法。`^.*$`将会精确匹配整个输入，`$0`则会将其粘贴到输出。

### 复制 - + 或 $

复制行为等同于修改，但与修改节点和值不一样，这会复制一个完整的副本内容。复制的内容总是会添加在列表中的末尾。

注意：对于部件（part）来说，你必须给出一个新的 name 的值，否则这有点没有意义。

举个例子：
```
+PART[myPartName]
{
    @name = myNewPartCopy

    @MODULE[ModuleEnginesFX]
    {
        // 复制的部件的最大引擎推力加倍
        @maxThrust *= 2
    }
}
```
上面的内容将会给我们一个 myPartName 的完整副本（在这个例子中代表的是一个引擎部件），有一个新的 name 并且引擎的最大推力加倍。其他剩下的属性，如 AtmosphereCurves（比冲）和 description（描述）都会保持与原部件一致。

### 删除 - ! 或 -

删除节点或值。在列表中的后面的所有东西的顺序都会往前一步。
对于节点来说，所有包含的项都能用于来定位指向这个节点，包括 index、* index、HAS 和 name 中的通配符。如果这里有多个匹配项且 index 未指定，则默认对所有节点进行进行操作。

对于值来说，同样的所有选项也是能用于来定位指向这个值。如未指定 index 那么所有匹配的值将会被删除 - **这与修改操作的行为不同**。作者说未来可能会改一下将修改也变成这样的。

举个例子：

```
@PART[nodeDelete]
{
	// 删除第一个副本
	-MODULE[module2] {}
	// 删除指定 index 的项
	-MODULE,2 { }
	// 删除倒数第 index 项
	-MODULE,-2 { }
	// 删掉指定 index 的项，如超出，则删除末尾的项
	-MODULE,9999 { }
	@MODULE[module1]
	{
		// 未指定 index （全部删除）
		-multiVal = dummy
		// 指定 index
		-multiVal2,0 = dummy
		// 通配符
		-num*ic = dummy
	}
}
```

注意你仍然需要使用 { 和 } 来指定节点，使用值来指定值。如果不这样做，KSP 会将值和节点视认为无效，并在 Module Manager 接手前就删掉该内容。

### 修改或新建 - %

该操作会先判断是否存在被操作值，如果存在则进行修改，如不存在则会新建并插入。

对于已存在节点，该操作等同于修改操作，否则将会新建一个节点，name 为节点的名称。明显的，这是个插入的部件，考虑到不合理的结果所以通配符不要使用。_这个创建节点的行为在目前的构建版本中不会视为是一个错误。_

对于值来说，该操作等同于先删除该值，然后插入一个新的。不支持通配符和 index。在删除值的过程中会先删除所有匹配项。这个操作有很大的功能局限性，但用不用看你喽。

### 新建 - &

这将会新建一个值，当且仅当这个值不存在时。Useful to provide a default value if nothing else provides a "real" one.（未清楚含义）

### 重命名节点 - |

这个操作符重命名那些包含键（key）的节点。这个键的 name 可以是任意的，这无关紧要。

不能对顶层节点进行重命名。

举个例子：
```
@EXAMPLE
{
    |_ = RENAMED
}
```

结果

```
RENAMED
{
    // 内容省略。
}
```

### 复制节点 - \#

将位于其他位置的节点复制到指定位置是可行的操作：

```
EXAMPLE { NESTED { TARGET { foo = bar } } }
@EXAMPLE
{
    #/NESTED/TARGET {}
}
```

结果

```
EXAMPLE
{
    NESTED { TARGET { foo = bar } }
    TARGET { foo = bar }
}
```

## 测试用例 / 例子

[这里](https://github.com/sarbian/ModuleManager/tree/master/Tests)有些用来进行自动化测试的测试用例。这些用例也是展示它能如何工作的绝佳好例子。

## 变量 ##

[社区论坛链接](https://forum.kerbalspaceprogram.com/index.php?/topic/50533-18x-112x-module-manager-422-june-18th-2022-the-heatwave-edition/page/57/#comment-1402467)（更新，英文页面）

概述：`#`表示某种类型的变量。
`$`表示字符串变量的起始位置。`@`表示当前所在节点位置的不同顶层节点
从这里开始，你可以像浏览文件目录一样定位节点：
```
//这会返回 RE-M3“主帆”液体燃料引擎：
@title = #$@PART[liquidEngine1-2]/title$ 

//这里将会返回当前部件的质量：
@MODULE[ModuleEngines]
{
    @PROPELLANT[LiquidFuel]
    {
        @mass = #$../../mass$
    }
}
```
