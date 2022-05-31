# 项目内容

我们的主要工作内容是把 [Arch Linux x86_64](https://archlinux.org/packages/) 架构上的软件包移植到 [RISC-V](https://riscv.org/china/) 64 位架构上。由于指令集差异，这些软件有时没法在 RISC-V 上正常通过编译和打包流程。我们的工作就是给软件的上游提交报告，尝试移植并 **暂时** 将修复的 [patch](https://en.wikipedia.org/wiki/Patch_(computing)) 放在这个仓库里。我们的终极目标是消灭这个代码仓库里的所有修复，在上游 RISC-V 的优先级提高。

# 工作流程

在我们的 [工会页](https://plct-archrv.ax64.workers.dev/) 有一列的包状态记录，最右边标记 `*failing` 的都是无法正常编译打包的软件包。第二列 user 列则记录了这个包目前由哪位用户负责，你可以在工会页里找一个还没有人领取的包尝试进行修复。

> 每个失败的包的名字都是一个超链接，你可以点进去看失败的构建日志

# 打包前的环境部署

在修复之前，你需要先配置一下必要的构建环境。

## archbuild

Arch Linux 里软件打包的脚本是一个 PKGBUILD 文件，其本质是一个 shell 脚本。如果你不熟悉 PKGBUILD 脚本的内容，可以在 [Arch Linux Wiki](https://wiki.archlinux.org/title/PKGBUILD) 阅读学习。如果你不熟悉打包流程，可以参考 [Creating packages](https://wiki.archlinux.org/title/Creating_packages) 。在本仓库工作的过程中我们会默认你已经有了基础的打包知识基础。

为了[在干净的环境下打包](https://wiki.archlinux.org/title/DeveloperWiki:Building_in_a_clean_chroot)，Arch Linux 提供了 [devtools](https://archlinux.org/packages/extra/any/devtools/) 工具。而我们需要为 RISC-V 架构[适配](https://github.com/felixonmars/archriscv-packages/wiki/archbuild-%E8%84%9A%E6%9C%AC%E8%A7%A3%E8%AF%BB#%E5%AE%89%E8%A3%85-devtools)的 devtools。这个特殊版本的 devtools 在 Arch Linux CN 上有提前修改打包好的版本，你可以添加 [Arch Linux CN](https://github.com/archlinuxcn/repo#usage) 源并使用 pacman 下载。

```bash
# 添加源
echo '
[archlinuxcn]
Server = https://repo.archlinuxcn.org/$arch' >> /etc/pacman.conf && \
sudo pacman -Sy && sudo pacman -S archlinuxcn-keyring

# 下载 devtools
sudo pacman -S devtools-riscv64
```

## QEMU

在平常调试的时候，你可能需要一个虚拟机环境。你可以参考这一篇 [Wiki](https://github.com/felixonmars/archriscv-packages/wiki/%E4%BD%BF%E7%94%A8Qemu%E5%92%8Csystemd-nspawn%E6%90%AD%E5%BB%BARISC-V%E8%BD%BB%E9%87%8F%E7%BA%A7%E7%94%A8%E6%88%B7%E6%A8%A1%E5%BC%8F%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83) 来搭建 QEMU user 虚拟机。如果你需要 QEMU system 虚拟机，可以参考使用 [CoelacanthusHex/archriscv-scriptlet](https://github.com/CoelacanthusHex/archriscv-scriptlet)的脚本。