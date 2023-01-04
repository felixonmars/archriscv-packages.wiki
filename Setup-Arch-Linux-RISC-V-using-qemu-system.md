## CAUTION

We (distro packagers) decided to [modify GCC spec](https://github.com/felixonmars/archriscv-packages/blob/ae724a145a117c64c12ccbf1ed59e123e0e94a88/gcc/riscv64.patch#L92) to get rid of just way too many atomic symbol missing error. AFAIK debian does the same thing in the same way.

So, you may notice that some program compiles without `-latomic` flag, but that's not the case if you switch to some other distros. I wrote [[another blog post](https://blog.jiejiss.com/A-RISC-V-gcc-pitfall-revealed-by-a-glibc-update/)](https://blog.jiejiss.com/A-RISC-V-gcc-pitfall-revealed-by-a-glibc-update/) explaining this in detail.

In short: For GCC you should add `-latomic` if you use `std::atomic<T>` where `sizeof(T)` is lower than 4. Also apply to those `__atomic_compare_exchange_2()` stuff. Clang is not affected.

## Method

This approach requires you to be on an non-RISC-V **Arch Linux** (x86_64 or aarch64, etc.) machine, because we use `pacstrap` and `pacman`.

```sh
# pacman -Syu then reboot is recommended before this
sudo pacman -S arch-install-scripts git qemu-img qemu-system-riscv riscv64-linux-gnu-gcc
git clone https://github.com/CoelacanthusHex/archriscv-scriptlet.git
cd archriscv-scriptlet
./mkrootfs
./mkimg
./startqemu.sh
```

If, in the last step, you find yourself stucked at `[  OK  ] Reached target Graphical Interface` for over 5 minutes, just press <kbd>Ctrl</kbd>-<kbd>C</kbd> and re-run `startqemu.sh`.

After booting the machine, you may need to install necessary packages:

```sh
sudo pacman -S git vim gcc
```

## Detailed Explanation

TBD