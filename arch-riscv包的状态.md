# arch-riscv 包的状态

---

更新目前包验证的状态与进度

|               包名               |                 x86_64 状态                 | QEMU RISC-V 状态 | RISC-V 真机状态 |     问题      |
| :------------------------------: | :-----------------------------------------: | :--------------: | :-------------: | :-----------: |
|         `asciidoc-9.1.0`         | `downloaded ok but failed to verify source` |   `reproduced`   |                 |               |
|             `cmake`              |                                             |                  |                 |               |
|         `coreutils-8.32`         |                `reproduced`                 |                  |                 |  build error  |
|       `devtools-20210202`        |                `reproduced`                 |   `reproduced`   |                 |               |
|        `fakeroot-1.25.3`         |                `reproduced`                 |   `reproduced`   |                 |               |
|              `fftw`              |                `reproduced`                 |   `reproduced`   |                 |               |
|              `gcc`               |                                             |                  |                 |  build error  |
|             `glibc`              |                                             |                  |                 |  build error  |
|             `gpgme`              |                                             |                  |                 |               |
|      `imagemagick-7.1.0.4`       |                `reproduced`                 |   `reproduced`   |                 |               |
|         `libaio-0.3.112`         |                `reproduced`                 |                  |                 |  build error  |
|          `libb2-0.98.1`          |                `reproduced`                 |   `reproduced`   |                 |               |
|         `libdrm-2.4.107`         |                `reproduced`                 |   `reproduced`   |                 |               |
|      `libimagequant-2.15.1`      |                `reproduced`                 |   `reproduced`   |                 |               |
|           `libseccomp`           |                                             |                  |                 |  build error  |
|        `libunwind-1.5.0`         |                `reproduced`                 |   `reproduced`   |                 |               |
|    `linux-firmware-20210716`     |                `reproduced`                 |   `reproduced`   |                 |               |
|             `linux`              |                                             |                  |                 |  build error  |
|         `mariadb-10.6.3`         |                `reproduced`                 |   `reproduced`   |                 |               |
|          `mesa-21.2.0`           |                `reproduced`                 |   `reproduced`   |                 |               |
|   `mkinitcpio-busybox-1.33.1`    |                `reproduced`                 |   `reproduced`   |                 |               |
|         `nettle-3.7.3-1`         |                `reproduced`                 |   `reproduced`   |                 |               |
|           `nss-3.68-1`           |                `reproduced`                 |   `reproduced`   |                 |               |
|        `openmpi-4.1.1-2`         |               `unreproduced`                |                  |                 |               |
|            `openssl`             |                                             |                  |                 |               |
|   `pacman-mirrorlist-20190613`   |               `reproducible`                |   `reproduced`   |                 |               |
|          `pacman-6.0.0`          |              `failed to build`              |   `reproduced`   |                 |               |
|           `pcre-8.45`            |                `reproduced`                 |   `reproduced`   |                 |               |
|          `pcre2-10.37`           |                `reproduced`                 |   `reproduced`   |                 |               |
|        `pinentry-1.1.1-1`        |                `reproduced`                 |   `reproduced`   |                 |               |
|        `pixman-0.40.0-1`         |                `reproduced`                 |   `reproduced`   |                 |               |
|           `postgresql`           |                                             |                  |                 |  build error  |
|           `rustup-bin`           |                                             |                  |                 |               |
|            `systemd`             |                                             |                  |                 |  build error  |
|        `xfsprogs-5.12.0`         |                `reproduced`                 |   `reproduced`   |                 |               |
|           `acl-2.3.1`            |              `failed to build`              |   `reproduced`   |                 |               |
|   `archlinux-keyring-20210802`   |                `reproduced`                 |   `reproduced`   |                 |               |
|        `argon2-20190702`         |                `reproduced`                 |   `reproduced`   |                 |               |
|          `attr-2.5.1-1`          |                `reproduced`                 |   `reproduced`   |                 |               |
|          `audit-3.0.3`           |                `reproduced`                 |   `reproduced`   |                 |               |
|           `auditconf`            |                                             |   `reproduced`   |                 |               |
|           `auditmake`            |                                             |                  |                 | [build error](https://gist.github.com/IEAST/4eaf8a7af3c21726664fb09f48da8f2c) |
|       `b43-fwcutter-019-3`       |                `reproduced`                 |   `reproduced`   |                 |               |
|            `base-2-2`            |                `reproduced`                 |   `reproduced`   |                 |               |
|          `bash-5.1.008`          |                `reproduced`                 |   `reproduced`   |                 |               |
|        `binutils-2.36.1`         |                `reproduced`                 |   `reproduced`   |                 |               |
|          `bison-3.7.6`           |              `failed to build`              |   `reproduced`   |                 |               |
|       `btrfs-progs-5.13.1`       |                `reproduced`                 |   `reproduced`   |                 |               |
|          `bzip2-1.0.8`           |                `reproduced`                 |   `reproduced`   |                 |               |
|    `ca-certificates-20210603`    |                `reproduced`                 |   `reproduced`   |                 |               |
| `ca-certificates-utils-20210603` |                `reproduced`                 |   `reproduced`   |                 |               |
|        `cracklib-2.9.7-2`        |              `failed to build`              |   `reproduced`   |                 |               |
|          `crda-4.14-4`           |                `reproduced`                 |   `reproduced`   |                 |               |
|         `cronie-1.5.7-2`         |                `reproduced`                 |   `reproduced`   |                 |               |
|        `cryptsetup-2.3.6`        |                `reproduced`                 |   `reproduced`   |                 |               |
|          `curl-7.78.0`           |                `reproduced`                 |   `reproduced`   |                 |               |
|        `dash-0.5.11.4-1`         |                `reproduced`                 |   `reproduced`   |                 |               |
|          `db-5.3.28-5`           |                `reproduced`                 |   `reproduced`   |                 |               |
|              `dbus`              |                                             |                  |                 |  build error  |
|           `dbus-docs`            |                                             |                  |                 |  build error  |
|        `elfutils 0.185-1`        |                `reproduced`                 |   `reproduced`   |                 |               |
|       `debuginfod 0.185-1`       |                `reproduced`                 |   `reproduced`   |                 |               |
|         `lvm2 2.03.12-1`         |                `reproduced`                 |   `reproduced`   |                 |               |
|    `device-mapper 2.03.12-1`     |                `reproduced`                 |   `reproduced`   |                 |               |
|         `dhcpcd 9.4.0-1`         |                `reproduced`                 |   `reproduced`   |                 |               |
|    `dialog-1:1.3_20210621-1`     |                                             |   `reproduced`   |                 |               |
|           `diffutils`            |                                             |                  |                 |  build error  |
|       `ding-libs-0.6.1-3`        |                `reproduced`                 |   `reproduced`   |                 |               |
|             `dmraid`             |                                             |                  |                 |  build error  |
|   `dnssec-anchors-20190629-3`    |                `reproduced`                 |   `reproduced`   |                 |               |
|        `dosfstools-4.2-1`        |                `reproduced`                 |   `reproduced`   |                 |               |
|       `e2fsprogs-1.46.3-3`       |                `reproduced`                 |   `reproduced`   |                 |               |
|           `ed-1.17-1`            |                `reproduced`                 |   `reproduced`   |                 |               |
|        `efibootmgr-17-2`         |                `reproduced`                 |   `reproduced`   |                 |               |
|          `efivar-37-4`           |                `reproduced`                 |   `reproduced`   |                 |               |
|         `expat-2.4.1-1`          |                `reproduced`                 |   `reproduced`   |                 |               |
|          `file-5.40-5`           |              `failed to build`              |   `reproduced`   |                 |               |
|    `filesystem-2021.05.31-1`     |                  `reproduced`               |   `reproduced`   |                 |               |
|           `findutils`            |                                             |                  |                 |  build error  |
|          `flex-2.6.4-3`          |              `failed to build`              |   `reproduced`   |                 |               |
|              `gawk`              |                                             |                  |                 |  build error  |
|          `gdbm-1.20-1`           |                 `reproduced`                |   `reproduced`   |                 |               |
|            `gettext`             |                                             |                  |                 | Missing dependencies: `emacs` `git` |
|             `glib2`              |                                             |                  |                 | Missing dependencies: `gtk-doc` `shared-mime-info` `python` `git` `meson` `dbus` `desktop-file-utils`|
|`gmp-6.2.1-1`|`reproduced`|`reproduced`|||
|`gnupg-2.2.29-1`|`reproduced`|`reproduced`|||
|`gnutls-3.7.2-2`|`failed to build`|`reproduced`|||
|`gpm1.20.7.r38.ge82d1a6-3`|`reproducible`|`reproduced`|||
|`grep`|||||build error|
|`groff-1.22.4-6`||`reproduced`|||
|`gssproxy-0.8.4-1`||`reproduced`|||
|`gzip-1.10-3`||`reproduced`|||
|`hdparm-9.62-1`||`reproduced`|||
|`hwids`|||||
|`icu`||||Missing dependencies: `git` `unoconv`|
|`ifenslave-1.1.0-11`||`reproduced`|||
|`inetutils`|||||
|`iproute2`|
|`iptables`|
