# 按顺序应用 Patch

在很多情况下，你会想以一个特定的顺序在同一个 Mod 中、在不同的 Mod 中或在不同的文件中来应用 patch。但如果不知道模组管理器(Module Manager, MM)是怎么个原理，怎么在游戏中应用 patch 的话，那这可能会非常有挑战性。本文档旨在扫清那些环绕在知识的周围的迷雾，这样 mod 作者和 patch 作者就可以运用出这强大武器的能力了。

## 概述
你可以通过这 5 个命令来控制 MM 应用 patch 的顺序。这些命令应用在顶层节点。只有**一**个可以应用在特定的顶层 patch 中。
* :FIRST 
* :BEFORE[_modname_]
* :FOR[_modname_]
* :AFTER[_modname_]
* :LAST[_modname_]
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

## 有效的 [_modname_]
MM 会通过以下操作来生成一个不区分大小写的包含 mod 名称的列表，为 NEEDS、BEFORE、AFTER 调用：
* 扫描所有已加载的 DLL 文件，并添加 _modname_.dll 文件名到已加载 mod 列表中（仅添加 _modname_ 部分）
* 扫描所有配置文件（configs）以便解析 FOR[_modname_] ，然后添加_modname_到已加载 mod 列表中
* 扫描 GameData 目录并将 _modname_ 添加到加载的 mod 列表中，删除文件夹名称中的空格字符（空格、tab 制表符和 Unicode/.NET 定义的某几个字符都会被删除）

MM 之后

## :FIRST 命令
## :BEFORE[_modname_]、:FOR[_modname_] 和 :AFTER[_modname_] 命令

### 不推荐使用

## :FINAL 命令