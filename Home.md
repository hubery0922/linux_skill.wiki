utuntu技巧：
查看Ubuntu版本
root@hubery-desktop:~# lsb_release -a



apt-get remove 软件包名称：

    删除已安装的软件包（保留配置文件）。
apt-get --purge remove 软件包名称：

     删除已安装包（不保留配置文件)。

查看块设备

lsblk
hubery@hubery-desktop:~$ lsblk



显示硬盘挂载情况。

sudo df -l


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


