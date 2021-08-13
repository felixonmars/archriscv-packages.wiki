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
|           `libseccomp`           |                                             |                  |                 |  Missing dependencies: `gperf` `cython` `python-setuptools`|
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
|`grep`||||build error|
|`groff-1.22.4-6`||`reproduced`|||
|`gssproxy-0.8.4-1`||`reproduced`|||
|`gzip-1.10-3`||`reproduced`|||
|`hdparm-9.62-1`||`reproduced`|||
|`hwids`||||Missing dependencies: `git` `unoconv`|
|`icu`||||gpg: keyserver receive failed: No data|
|`ifenslave-1.1.0-11`||`reproduced`|||
|`inetutils-2.1-1`||`reproduced`|||
|`iproute2`||||Missing dependencies: `linux-atm`|
|`iptables-1:1.8.7-1`||`reproduced`|||
|`iptables-nft-1:1.8.7`||`reproduced`|||
|`iputils-20210722`||`reproduced`|||
|`iw-5.9-1`||`reproduced`|||
|`jfsutils`||||build error|
|`json-c-0.15-1`||`reproduced`|||
|`kbd`||||Missing dependencies: `extra-cmake-modules` `python` `mariadb-libs` `postgresql` `qt5-tools` `doxygen` `qt5-doc`|
|`keyutils-1.6.3-1`||`reproduced`|||
|`kmod`||||build error|
|`krb5-1.19.2-1`||`reproduced`|||
|`ldns-1.7.1-2`||`reproduced`|||
|`sqlite-3.36.0-1`||`reproduced`|||
|`lemon-3.36.0-1`||`reproduced`|||
|`less-1:590-1`||`reproduced`||||
|`libarchive-3.5.1-1`||`reproduced`||||
|`libassuan-2.5.5-1`||`reproduced`|||
|`libcap-2.51-1`||`reproduced`|||
|`libcap-ng-0.8.2-3`||`reproduced`|||
|`libedit-20210714_3.1-1`||`reproduced`|||
|`libelf-0.185-1`||`reproduced`|||
|`libevent-2.1.12-1`||`reproduced`|||
|`libffi`||||Build failed|
|`libgcrypt-1.9.3-1`||`reproduced`|||
|`libgpg-error-1.42-1`||`reproduced`|||
|`libgssglue-0.4-4`||`reproduced`|||
|`libinih-53-1`||`reproduced`|||
|`libksba-1.6.0-1`||`reproduced`|||
|`openldap-2.4.59-2`||`reproduced`|||
|`libldap-2.4.59-2`||`reproduced`|||
|`libmicrohttpd-0.9.73-1`||`reproduced`|||
|`libmnl-1.0.4-3`||`reproduced`|||
|`libmpc-1.2.1-1`||`reproduced`|||
|`libnetfilter_conntrack-1.0.8-1`||`reproduced`|||
|`libnfnetlink-1.0.1-4`||`reproduced`|||
|`libnftnl-1.2.0-1`||`reproduced`|||
|`libnghttp2-1.44.0-1`|||||
|`libnl-3.5.0-3`|||||
|`libnsl-1.3.0-2`|||||
|`p11-kit-0.24.0-1`|||||
|`libp11-kit-0.24.0-1`|||||
|`libpcap-1.10.1-1`|||||
|`libpipelin-1.5.3-1`|||||
|`libpsl-0.21.1-1`|||||
|`libsasl-2.1.27-3`|||||
|`libsecret`||||Missing dependencies: `docbook-xsl` `gobject-introspection` `vala` `git` `gtk-doc` `meson` `valgrind` `python-dbus` `dbus-glib` `python-gobject` `gjs`|
|`libssh2`|||[build error](https://gist.github.com/IEAST/d0753c22ae77f1951e7491c3e68d5409)|
|`libtasn1-4.17.0-1`||`reproduced`|||
|`libtirpc`|||||
|`libtool`|||||
|`libunistring`|||||
|`libusb`|||||
|`libxcrypt`|||||
|`licenses`|||| ERROR: One or more files did not pass the validity check! ERROR: Could not download sources.|
|`links`||||Missing dependencies: `libtiff` `libpng` `libxt` `librsvg`|
|`lz4`|||||
|`lzo`|||||
|`m4`||||A failure occurred in check().  Aborting...|
|`make`|||||
|`man-db`|||||
|`man-pages`|||||
|`zlib`|
|`minizip`|
|`mlocate`|
|`mpfr`|
