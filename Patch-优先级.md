# 按顺序应用 Patch

在很多情况下，你会想以一个特定的顺序在同一个 Mod 中、在不同的 Mod 中或在不同的文件中来应用 patch。但如果不知道模组管理器（Module Manager, MM）是怎么个原理，怎么在游戏中应用 patch 的话，那这可能会非常有挑战性。本文档旨在扫清那些环绕在知识的周围的迷雾，这样 mod 作者和 patch 作者就可以运用出这强大武器的能力了。

## 概述
你可以通过这 5 个命令来控制 MM 应用 patch 的顺序。这些命令应用在顶层节点。只有**一**个可以应用在特定的顶层 patch 中。
* :FIRST 
* :BEFORE[ _modname_ ]
* :FOR[ _modname_ ]
* :AFTER[ _modname_ ]
* :LAST[ _modname_ ]
* :FINAL

Patch 会根据以下顺序应用：
1. 不带有任何操作符（默认行为为“插入”）的节点会最先被 KSP 的 GameDatabase 载入。
2. 删除那些NEEDS、BEFORE、AFTER 语法段中 _modname_ 不存在的 patch。
3. 所有使用 :FIRST 的 patch 将会应用。
4. 未使用任何控制优先级命令（FIRST、:BEFORE、:FOR、:AFTER、:LAST、:FINAL）的 patch 将会应用
5. _modname_ 按 Unicode 编码排序生成一个列表：
    * 所有使用了 :BEFORE 的 patch 将会应用
    * 所有使用了 :FOR 的 patch 将会应用
    * 所有使用了 :AFTER 的 patch 将会应用
6. 所有使用 :LAST 的 patch 将会应用
7. 所有使用了 :FINAL 的 patch 将会应用

## 不带操作符的节点
在顶层节点上，INSERT 操作会在 MM 接手前就进行。因此，在执行任何 patch 之前都会创建一个新的节点。

举个例子：
```
PART
{
    name = MyNewPart
}
```

这个部件将会加载到游戏中，并在所有的 patch 和控制优先级命令中保持可调用状态。

## 有效的 [ _modname_ ]

MM 会通过以下操作来生成一个不区分大小写的包含 mod 名称的一个列表，为 NEEDS、BEFORE、AFTER 调用：
* 扫描所有已加载的 DLL 文件，并添加 _modname_.dll 文件名到已加载 mod 列表中（仅添加 _modname_ 部分）
* 扫描所有配置文件（CFG）并解析 FOR[ _modname_ ] 内容，然后添加 _modname_ 到已加载 mod 列表中
* 扫描 GameData 目录并将 _modname_ 添加到加载的 mod 列表中，删除文件夹名称中的空格字符（空格、tab 制表符和 Unicode/.NET 定义的某几个字符都会被删除）

MM 之后会删除那些带有 NEEDS、BEFORE、AFTER 的且 _modname_ 无效的 patch

举个例子：下列 3 个的任意一个操作都能让你的 MyCoolMod 被其他 mod 所引用：

有 DLL 文件且文件名或程序集名称为MyCoolMod
> ```
> GameData/ModMakerName/Mod/MyCoolMod.dll
> ```

使用:FOR[]
> ```
> %PART:FOR[MyCoolMod]
> {
>     name = MyNewPart
> }
> ```

存在文件夹MycoolMod
> ```
> GameData/MycoolMod
> ```

因为 MM 的这种功能，所以我们鼓励 Mod 作者的 Mod 拥有子目录时，至少编写一个带 :FOR 的 patch，这样可以让其他 Modder 们可以引用到该 Mod

## :FIRST 命令
这些 patch 会在游戏载入完 database 后运行/应用，顺序在其他任何的 patch 之前。所有的带有 :FIRST 的 patch 都会按照【目录名|子目录名|文件名】的字母顺序应用

举个例子：对部件的复制操作永远都不会生效，因为这个部件在执行复制操作前已经在执行带有 FIRST 命令的语句中被删除。

> ```
> PART
> {
>     name = MyNewPart
>     valueEdit1 = 1
> }
> 
> !PART[MyNewPart]:FIRST {}
> 
> +PART[MyNewPart]
> {  
>     name = MyNewPart2
>     @valueEdit1 = 2
> }
> ```

## :BEFORE[ _modname_ ]、:FOR[ _modname_ ] 和 :AFTER[ _modname_ ] 命令
这些命令只会在指定的 modname 成功加载到列表后 patch 才会应用。patch 会遍历按字母顺序排列的 _modname_ 列表，应用所有的带 BEFORE、FOR 最后带 AFTER 的 patch。

patch 都会按照【目录名|子目录名|文件名】的字母顺序应用

### 不推荐使用 :FOR 命令去引用你当前的 Mod 以外的其他 Mod
其他命令（:BEFORE[ _modname_ ]、:AFTER[ _modname_ ]、:LAST[ _modname_ ]）不会像 :FOR 那样记录 _modname_

举个例子：

现在有一个部件：

```
PART
{
    name = MyCoolPart
    value = ORIGINAL
}
```

现有一堆 patch 在 2 个 mod 里，分别为 MOD00 和 MOD005

MOD00/PATCH00.cfg
```
@PART[MyCoolPart]
{
    @value = PATCH00
}
```

MOD00/PATCH01.cfg
```
@PART[MyCoolPart]:BEFORE[MOD01]
{
    @value = PATCH01
}
```

MOD00/PATCH02.cfg
```
@PART[MyCoolPart]:AFTER[MOD00]
{
    @value = PATCH02
}
```

MOD00/PATCH03.cfg
```
@PART[MyCoolPart]:FOR[MOD00]
{
    @value = PATCH03
}
```

MOD05/PATCHMOD00FROMMOD05.cfg
```
@PART[MyCoolPart]:FOR[MOD00]
{
    @value = PATCHMOD00FROMMOD05
}
```

当 MM 在处理这些时：
* PATCH01.cfg 的 patch 会被删除，因为 BEFORE 的条件不满足（没有MOD01）
* value 的值会先被设置为 PATCH00 （在 :FIRST 操作后，但在其他操作之前）
* value 的值被设置为 PATCH03 在 FOR[MOD00] 的 patch 应用后
* value 的值被设置为 PATCHMOD00FROMMOD05 在FOR [MOD00] 的patch 应用之后，根据字母顺序应用
* value 的值最后被设置为 PATCH02 在 AFTER[MOD00] 执行后。

理清在 MM 中哪些操作会覆盖哪些操作会成为一大挑战性难题，特别是在那些，比如那种会在所有 PART 节点上修改内容的 Mod 中。

## :FINAL 命令

This pass should be reserved, if possible, for end-user patches only, not distributed mods.（不是很懂这句话啥意思）
这个命令会在所有的 FIRST 运行完毕后、无命令的 patch 加载、BEFOR/FOR/AFTER 的 patch 全部完成后才会运行。
patch 都按照【目录名|子目录名|文件名】的字母顺序应用