用户在使用archbuild时，archbuild会检查是从哪个链接文件调用的，然后读取相应的配置文件，以riscv64为例，这里我们看到setarch会读取 "@pkgdatadir@/setarch-aliases.d/${arch}" 下的 $arch 文件，对应的是 `/usr/share/devtools/setarch-aliases.d/` 目录
那么我们可以通过在该目录下创建riscv64文件来改变set_arch的值，至于为什么要这么做，是因为到目前位置setarch 还没 riscv64 的支持，我们的临时方案如下：
```
[tsuibin@archlinux devtools]$ cat /usr/share/devtools/setarch-aliases.d/riscv64
x86_64
```
从该处源码得到的临时解决方案：

```
if [[ -f "@pkgdatadir@/setarch-aliases.d/${arch}" ]]; then
	read -r set_arch < "@pkgdatadir@/setarch-aliases.d/${arch}"
else
	set_arch="${arch}"
fi
```

这里会设置set_arch的值 , set_arch 是 setarch的重要参数之一 ，目前也在准备向 karelzak/util-linux 提交setarch的riscv64支持pr。

```
	setarch "${set_arch}" mkarchroot \
		-C "${pacman_config}" \
		-M "${makepkg_config}" \
		"${chroots}/${repo}-${arch}/root" \
		"${base_packages[@]}" || abort
```
我们在这段代码中可以看到除了set_arch 以外，在mkarchroot时，还读入了 pacman_config 和 makepkg_config，以riscv64架构为例，这两个文件对应的是在 `/usr/share/devtools`目录下

```
[tsuibin@archlinux devtools]$ ls -l /usr/share/devtools
total 56
-rw-r--r-- 1 root root 6258 Jul 31 16:20 makepkg-riscv64.conf
-rw-r--r-- 1 root root 5788 Jul 31 16:40 makepkg-x86_64.conf
-rw-r--r-- 1 root root 2790 Jul 31 16:20 pacman-extra-riscv64.conf
-rw-r--r-- 1 root root 2722 Jul 31 16:40 pacman-extra.conf
-rw-r--r-- 1 root root 2873 Jul 31 16:40 pacman-gnome-unstable.conf
-rw-r--r-- 1 root root 2769 Jul 31 16:40 pacman-kde-unstable.conf
-rw-r--r-- 1 root root 3094 Jul 31 16:40 pacman-multilib-staging.conf
-rw-r--r-- 1 root root 2937 Jul 31 16:40 pacman-multilib-testing.conf
-rw-r--r-- 1 root root 2944 Jul 31 16:40 pacman-multilib.conf
-rw-r--r-- 1 root root 2820 Jul 31 16:40 pacman-staging.conf
-rw-r--r-- 1 root root 2718 Jul 31 16:40 pacman-testing.conf
drwxr-xr-x 2 root root 4096 Jul 31 16:42 setarch-aliases.d

```

对应的是 makepkg-riscv64.conf 和 pacman-extra-riscv64.conf 文件，这两个文件默认是不存在的，是通过 makepkg-x86_64.conf 和 pacman-extra.conf 文件修改而来
在 makepkg-riscv64.conf 中，
我们需要修改编译工具链，架构，参数等，几个比较重要的修改如下：
```
 CARCH="riscv64"
 CHOST="riscv64-unknown-linux-gnu"
```
这里修改架构和编译工具
```
 CFLAGS="-march=rv64gc -mabi=lp64d -O2 -pipe -fno-plt -fexceptions \
         -Wp,-D_FORTIFY_SOURCE=2 -Wformat -Werror=format-security \
         -fstack-clash-protection"
 CXXFLAGS="$CFLAGS -Wp,-D_GLIBCXX_ASSERTIONS"
```
这里修改编译参数
```
COMPRESSZST=(zstd -c -z -q -)
```
包格式参数

其中pacman-extra-riscv.conf中要把archlinux的源更换为archriscv的源,这里可以使用 `https://mirrors.wsyu.edu.cn/archriscv/`

```
Architecture = riscv64
```
修改架构信息
```
[core]
Server = https://mirrors.wsyu.edu.cn/archriscv/repo/$repo

[extra]
Server = https://mirrors.wsyu.edu.cn/archriscv/repo/$repo

[community]
Server = https://mirrors.wsyu.edu.cn/archriscv/repo/$repo
```
修改软件源



