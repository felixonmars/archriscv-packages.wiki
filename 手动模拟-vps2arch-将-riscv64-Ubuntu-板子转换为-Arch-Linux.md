0. 请确保你或你的同伴可以在物理上（通过串口）访问到板子。否则，你的板子将会失联。

1. 首先，以 root 身份回到根目录：

   ```sh
   sudo su
   cd /
   ```

2. 下载 rootfs tarball（确保安装了 `wget`）：

   ```sh
   mkdir new && cd new
   wget curl -O https://archriscv.felixc.at/images/archriscv-20220727.tar.zst
   tar -xf archriscv-20220727.tar.zst
   cd ..
   ```

3. 在根目录创建 `old` 文件夹：

   ```sh
   mkdir old
   ```

4. 看一下 `fstab`：

   ```sh
   cat /etc/fstab
   ```

   最好拍张照。

5. 看一下 `ip addr`：

   ```sh
   ip addr show dev eth0
   ```

   记录 `inet` 行的 IP，之后会用到。（包括 IP 后面的 `/24`，如果不是 `/24` 之后也要对应修改成查到的值）

   其实理论上这步不需要的，用 dhcp 即可。但似乎 PLCT 南京内网的端口转发本质上基于静态 IP，依赖了 dhcp 客户端重启后服务端优先发放此前释放的 IP 的特征，并不稳定。建议还是在第七步里配成静态 IP。

   **如果目标板子不在 PLCT 南京内网，建议在此停下，先和群友讨论清楚网络拓扑再继续**。

6. 开始更换 rootfs：

   1. 记录几个关键路径（不用真的记，反正这里有）：

      ```sh
      /new/usr/lib/    # 后面步骤中会设置为 LD_LIBRARY_PATH
      /new/lib/ld-linux-riscv64-lp64d.so.1
      ```

   2. 移动文件夹

      ```sh
      mv etc home media mnt opt root srv var old/  # 这里保留 /boot
      mv new/etc new/home new/mnt new/opt new/root new/srv new/var ./
      mv old/etc/default/u-boot /etc/default/
      ```

   3. 继续移动文件夹

      ```sh
      LD_LIBRARY_PATH=/new/usr/lib/ /new/lib/ld-linux-riscv64-lp64d.so.1 /new/usr/bin/mv bin sbin usr lib old/
      LD_LIBRARY_PATH=/new/usr/lib/ /new/lib/ld-linux-riscv64-lp64d.so.1 /new/usr/bin/mv new/bin new/sbin new/usr new/lib ./
      mv old/lib/firmware ./lib/
      ```

   4. 修改 `fstab`

      ```sh
      echo "LABEL=cloudimg-rootfs   /        ext4   discard,errors=remount-ro       0 1" >> /etc/fstab
      ```

   5. 重启机器

7. 此时已经是 Arch Linux 了。开始配网络：

   ```sh
   echo test > test.txt  # 测试 / 是否被 mount 为 rw。如果报错，跑下面一行注释掉的内容，然后停下并联系群友
   # mount -o remount,rw /
   ip addr add 你之前记录下的内网IPv4地址/24 dev eth0
   ip link set eth0 up
   ip route add default via 10.8.8.254 dev eth0
   echo 'nameserver 114.114.114.114' > /etc/resolv.conf
   systemctl start systemd-timesyncd
   pacman -Syu --noconfirm
   pacman -Syy vim openssh dhcpcd
   systemctl start sshd.service
   systemctl enable sshd.service
   touch .ssh/authorized_keys
   
   vim /etc/dhcpcd.conf  # 配置见下
   ```

   ```ini
   # /etc/dhcpcd.conf
   
   interface eth0
   static ip_address=你之前记录下的内网IPv4地址/24	
   static routers=10.8.8.254
   static domain_name_servers=114.114.114.114
   ```

8. 更新 pacman 软件源，随后再次重启

   ```sh
   pacman -Syu --noconfirm
   # 手动重启
   ```

9. 完成

