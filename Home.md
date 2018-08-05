Welcome to the linux_skill wiki!
utuntu技巧：
查看Ubuntu版本
root@hubery-desktop:~# lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 16.04.5 LTS
Release:	16.04
Codename:	xenial


apt-get remove 软件包名称：

    删除已安装的软件包（保留配置文件）。
apt-get --purge remove 软件包名称：

     删除已安装包（不保留配置文件)。

查看块设备

lsblk
hubery@hubery-desktop:~$ lsblk
NAME    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0     7:0    0  86.9M  1 loop /snap/core/4917
sda       8:0    0 232.9G  0 disk 
├─sda2    8:2    0     1K  0 part 
├─sda9    8:9    0   9.3G  0 part /
├─sda12   8:12   0  18.6G  0 part /home
├─sda7    8:7    0 792.7M  0 part 
├─sda10   8:10   0    14G  0 part 
├─sda5    8:5    0  37.9G  0 part 
├─sda1    8:1    0 112.3G  0 part 
├─sda13   8:13   0   296M  0 part /boot/efi
├─sda8    8:8    0   7.6G  0 part [SWAP]
├─sda11   8:11   0 189.8M  0 part /boot
└─sda6    8:6    0  31.9G  0 part 


显示硬盘挂载情况。

sudo df -l
root@hubery-desktop:~# df -l
文件系统          1K-块    已用     可用 已用% 挂载点
udev            3784136       0  3784136    0% /dev
tmpfs            769368    9628   759740    2% /run
/dev/sda9       9481180 8588184   388332   96% /
tmpfs           3846832   38980  3807852    2% /dev/shm
tmpfs              5120       4     5116    1% /run/lock
tmpfs           3846832       0  3846832    0% /sys/fs/cgroup
/dev/loop0        89088   89088        0  100% /snap/core/4917
/dev/sda12     19088084  527960 17567460    3% /home
/dev/sda11       184083  147157    23324   87% /boot
/dev/sda13       302496    3496   299000    2% /boot/efi
tmpfs            769368     100   769268    1% /run/user/1000
/dev/loop1         1792    1792        0  100% /snap/mosquitto/39

在终端窗口中输入如下命令：
sudo mount -t ntfs /dev/sda6 /home/documents

说明：

指定硬盘分区文件系统类型为ntfs ，同时将/dev/sda6 分区挂载到目录/home/documents

3、再次在终端窗口中输入如下命令：

sudo df -l

如挂载错了可以卸载挂载：

sudo umount /dev/sda6

注意：一定要卸载再挂，否则会出问题




查看硬盘的分区

sudo fdisk -l
设备       启动     Start    末尾    扇区   Size Id 类型
/dev/sda1           16065 235545029 235528965 112.3G  7 HPFS/NTFS/exFAT
/dev/sda2       235545091 488393070 252847980 120.6G  f W95 扩展 (LBA)
/dev/sda5       235545093 315017239  79472147  37.9G  7 HPFS/NTFS/exFAT
/dev/sda6       419874903 486753664  66878762  31.9G  7 HPFS/NTFS/exFAT
/dev/sda7       486769626 488393070   1623445 792.7M  7 HPFS/NTFS/exFAT
/dev/sda8       315019264 331018239  15998976   7.6G 82 Linux 交换 / Solaris
/dev/sda9       332019712 351550961  19531250   9.3G 83 Linux
/dev/sda10      390612992 419874901  29261910    14G 83 Linux
/dev/sda11      331020288 331408959    388672 189.8M 83 Linux
/dev/sda12      351551488 390602751  39051264  18.6G 83 Linux
/dev/sda13 *    331409408 332015615    606208   296M ef EFI (FAT-12/16/32)



连续监视内存使用情况

watch  -d free
# 使用 Ctrl + c 退出


显示22端口现在运行什么程序

lsof -i :22 


在後台运行程序，退出登录後，并不结束程序

nohup 程序 &
#查看中间运行情况　tail nohup



查看网络的当前流量
#安装 bwm-ng 
sudo apt-get install bwm-ng
#查看当前网络流量
bwm-ng


如何切换到root帐号
sudo -s
sudo -i
sudo su


对比两个文件之间的差异　

diff file1 file2

一边比较一边编辑还是彩色的：（需要安装 Vim）

vimdiff file1 file2


显示隐藏文件

Ctrl+h


命令关机

sudo halt
sudo shutdown -h now              #现在关机

定时关机

sudo shutdown -h 23:00           #晚上11点自动关机
sudo shutdown -h +60          #60分钟后关机

命令重启电脑

sudo reboot
sudo shutdown -r now


     /bin - 重要的二进制 (binary) 应用程序
    /boot - 启动 (boot) 配置文件
    /dev - 设备 (device) 文件
    /etc - 配置文件、启动脚本等 (etc)
    /home - 本地用户主 (home) 目录
    /lib - 系统库 (libraries) 文件
    /lost+found - 在根 (/) 目录下提供一个遗失+查找(lost+found) 系统
    /media - 挂载可移动介质 (media)，诸如 CD、数码相机等
    /mnt - 挂载 (mounted) 文件系统
    /opt - 提供一个供可选的 (optional) 应用程序安装目录
    /proc - 特殊的动态目录，用以维护系统信息和状态，包括当前运行中进程 (processes) 信息。
    /root - root (root) 用户主文件夹，读作“slash-root”
    /sbin - 重要的系统二进制 (system binaries) 文件
    /sys - 系统 (system) 文件
    /tmp - 临时(temporary)文件
    /usr - 包含绝大部分所有用户(users)都能访问的应用程序和文件
    /var - 经常变化的(variable)文件，诸如日志或数据库等



PPA 全称为 Personal Package Archives（个人软件包档案）
sudo 是一个具有超级权限的命令，可以干很多事情，翻译成英语因该是 super do，然后我们取他的前两个字母，就是 sudo




