# 基础 - KSP 如何对自己进行配置
KSP 大量运用了 ConfigNode（配置节点）这个东西来定义各种配置行为。Modder 们主要通过这个方式来对部件 (Parts) 进行配置。[这里有个地方有个文档专门介绍了这些东西（英文 Wiki 页面）](https://wiki.kerbalspaceprogram.com/wiki/User:Greys)。但为了彰显本文档的存在目的，我们先给出以下内容：

```
// 这是注释。 任意一行中的所有在 // 后面的内容都会被 KSP 忽略。
// 我们会用注释来对下面出现的 ConfigNode 进行解释。

// 这是个 top-level 节点，可以翻译为顶层节点，意为最外层的节点。要注意，定义节点名称不要忘了后面要跟着一对大括号
PART
{
    // 这个定义并初始化了 name 的值。这只是个标准的【名称-值（name/value）】对，你可以理解为计算机学科中的【键-值对（key-value）】
    // 不过这种名称定义为“name”的键，在 MM 中会受到一点特殊待遇
    name = myPart

    // 这里是另外一个同样的东西。注意定义的时候一定要是【名称 = 值（name = value）】的形式。你不能在定义的时候只有名称而没有给出值，
    // 但是你可以单单给出一个值而省略掉名称（treated as the empty string for name ）
    module = Part

    // 这是个一个名称为“MODULE”的节点（node）。 It's a collection of further values and modules
    MODULE
    {
        name = ModuleEngines
    }
}

// This is a patch. Note the prefix - this will be one of  '@' for edit, '+' or '$' for copy,
// '-' or '!' for delete, '%' to edit-or-create. A patch takes some pre-existing top-level node and modifies it
@PART[myPart]
{
    // Edit the value with name 'module'
    @module = PartEnhanced

    // Delete all 'MODULE' nodes.
    -MODULE,* { }
}
```
