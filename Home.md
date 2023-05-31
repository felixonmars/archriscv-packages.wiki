**Welcome to the archriscv-packages wiki! / 欢迎来到 archriscv-packages 百科！**

* [Setup Arch Linux RISC-V (qemu-user)](https://github.com/felixonmars/archriscv-packages/wiki/Setup-Arch-Linux-RISC-V-Development-Environment)
* [Setup Arch Linux RISC-V (qemu-system)](https://github.com/felixonmars/archriscv-packages/wiki/Setup-Arch-Linux-RISC-V-using-qemu-system)

## 贡献指南 / Contributing

如果你是第一次贡献这个项目，可以从这里开始：[完全新人指南](https://github.com/felixonmars/archriscv-packages/wiki/%E5%AE%8C%E5%85%A8%E6%96%B0%E4%BA%BA%E6%8C%87%E5%8D%97)

接下来：

  - [了解一些必要概念](https://github.com/felixonmars/archriscv-packages/wiki/%E9%9C%80%E8%A6%81%E7%86%9F%E7%9F%A5%E7%9A%84%E6%A6%82%E5%BF%B5)
  - [申请使用性能更好的编译机](https://github.com/felixonmars/archriscv-packages/wiki/%E5%9F%BA%E5%BB%BA%E7%94%B3%E8%AF%B7)
  - 了解工作群的[机器人使用指南](https://github.com/felixonmars/archriscv-packages/wiki/%E7%BE%A4%E7%BB%84%E6%9C%BA%E5%99%A8%E4%BA%BA%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)
  - 了解公会页的一些[隐藏查询技巧](https://riscv-notes.sh1mar.in/docs/guide/build-guide#%E5%B7%A5%E4%BC%9A%E9%A1%B5%E7%9A%84%E5%8F%AF%E7%94%A8%E6%9F%A5%E8%AF%A2%E5%8F%82%E6%95%B0)
  - 了解我们的约定俗成的[工作流](https://riscv-notes.sh1mar.in/docs/guide/PR-guide)
  - 了解一些[常见的错误和我们的维护方式](https://github.com/felixonmars/archriscv-packages/wiki/%E6%88%91%E4%BB%AC%E7%9A%84%E5%B7%A5%E4%BD%9C%E4%B9%A0%E6%83%AF)
  - 如果你遇到了不知道怎么解决的问题，可以参考这篇[问题收录](https://riscv-notes.sh1mar.in/docs/record/collection)，可以在右上角搜索框进行中文分词搜索。

## 项目负责人 / Maintainers
- Felix Yan / [@felixonmars](https://github.com/felixonmars): 项目主要负责人，以肥猫代称

## 项目地址 / Repository
https://github.com/felixonmars/archriscv-packages

## 签名密钥 / GPG Keyring

[0xB5971F2C5C10A9A08C60030F786C63F330D7CB92](https://keys.openpgp.org/vks/v1/by-fingerprint/B5971F2C5C10A9A08C60030F786C63F330D7CB92)

**如果正在使用 Arch Linux 则肥猫的 Key 已经在 archlinux-keyring 中**

## 社区交流 / Contact & Community

[Telegram 工作群 (申请加入需达到进组标准)](https://t.me/+A7KlWkQiihw1Mzhl)

[Arch Linux RISC-V 中文社区](https://t.me/+-9sGBqGNQ4ZkOGJl)

## 镜像站 / Mirrors

- 加拿大 / Canada
    - 肥猫 (主站 / Main): https://archriscv.felixc.at/
- 芬兰 / Finland
    - 肥猫: https://mirrors.felixc.at/archriscv/
- 中国 / China
    - 中科院软件研究所: https://mirror.iscas.ac.cn/archriscv/
    - 南方科技大学: https://mirrors.sustech.edu.cn/archriscv/
    - 武昌首义学院: https://mirrors.wsyu.edu.cn/archriscv/

### 目录结构 / Directory Structure
|目录 / Directory |描述 / Description |
| :--: | :--: |
| /images | rootfs 基本环境 / rootfs stage tarball |
| /repo | 二进制包仓库 / binary repository |

## 移植进程 / Porting Progress

https://archriscv.felixc.at/.status/status.htm

### 常见状态 / Common Status
|状态名 / Name | 描述 / Description |
| :--: | :--: |
| 2.6.1-1 -> 2.6.1-2 | 正常版本迭代 / Update |
| FTBFS | 无法从源代码直接构建 / Fails To Build From Source |
| Dependency '*' not satisfied. | 依赖不满足 |
| Leaf package, port it! | 无关联依赖包，可直接移植 |