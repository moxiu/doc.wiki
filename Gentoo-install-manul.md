

## 第一步：下载安装介质

**Gentoo** 的 **Minimal Install CD** 每周都会自动构建一个版本，服务器一般使用最新的 **x86\_64** 版本。 国内的镜像下载地址是：

* http://mirrors.ustc.edu.cn/gentoo/
* http://mirrors.aliyun.com/gentoo/
* http://mirrors.xmu.edu.cn/gentoo/
* http://mirrors.sohu.com
* http://mirrors.163.com

## 第二步：启动机器，设置网络环境和开启 SSH 服务

用 **Minimal Install CD** 光盘启动进入到 **livecd** 的环境，进入liveCD之前会提示boot交互式提示符，需要键入：
```
gentoo dopcmcia
```

在安装后需要设置网络环境,通过命令 **ifconfig** 命令检查机器是否分配到IP。

可以通过下面的几条命令自行设置，也可以使用 **net-setup** 命令进行设置：

```
ifconfig eno1 10.0.0.50/23 #设置IP地址
route add default gw 10.0.0.1 #设置网关
echo nameserver 10.0.12.1 > /etc/resolv.conf #设置域名解析服务器
```

net-setup(可选）
```
net-setup eno1
```

启动 **SSH** 服务：

```
vim /etc/ssh/sshd_config   # 允许root用户登录
  #PermitRootLogin prohibit-password  --修改为-> PermitRootLogin yes

/etc/init.d/sshd start #启动ssh服务
```

设置 **root** 用户的密码：


```
passwd
```

现在可以使用 **PuTTY** 或者 **Terminal** 远程登录到机器进行安装。


## 第三步：准备使用 fdisk 命令对硬盘分区

```
fdisk /dev/sda
The number of cylinders for this disk is set to 6527.
There is nothing wrong with that, but this is larger than 1024, and could in certain setups cause problems with:
1) software that runs at boot time (e.g., old versions of LILO)
2) booting and partitioning software from other OSs (e.g., DOS FDISK, OS/2 FDISK)
Command (m for help):
```


**fdisk** 的几个基本命令：

* **n** 创建一个分区
* **p** 显示所有的分区
* **a** 指定一个分区为启动分区，显示的时候这个分区标有一个 \*\*\*\*\*
* **d** 删除一个分区
* **t** 改变一个分区的类型，**Linux swap / Solaris** 的编号是 **82**
* **l** 显示所有的分区类型

使用这些命令为硬盘创建一个 **boot** 分区，一个 **swap** 区和一个 **root** 分区：

```

/dev/sda1  *       2048       6143       4096    2M 83 Linux
/dev/sda2          6144     415743     409600  200M 83 Linux
/dev/sda3        415744    1439743    1024000  500M 82 Linux swap / Solaris
/dev/sda4       1441792 3905945599 3904503808  1.8T 83 Linux
```


使用 **w** 命令保存结果退出。


## 第四步：格式化分区并挂载到 Livecd 环境

由于 **Grub** 不支持 **ext4** 的 **boot** 分区，所以 **boot** 分区格式化为 **ext2** 类型， **root** 分区可以格式化 **ext3** 或者 **reiserfs** 类型。

```
mke2fs /dev/sda2 #格式化ext2的boot分区
mkfs.reiserfs /dev/sda4 #格式化reiserfs的root分区
mkswap /dev/sda3 && swapon /dev/sda3 #初始化和激活交换分区
# 挂载分区
mount /dev/sda4 /mnt/gentoo
mkdir /mnt/gentoo/boot
mount /dev/sda2 /mnt/gentoo/boot
```

## 第五步：安装最新版本的 Stage 和 Portage

使用 **links** 命令下载最新版本的 **x86\_64** **Stage3** 和 **portage**，然后进行解压到当前目录。

```
cd /mnt/Gentoo
links http://mirrors.sohu.com
tar xvjpf stage3-\*.tar.bz2
tar xvjf /mnt/gentoo/portage-latest.tar.bz2 -C /mnt/gentoo/usr
```

## 第六步：配置编译选项

环境是没有 **VIM** 的，只能使用 **nano** 编辑配置文件。

```
nano -w etc/portage/make.conf
```

在 **make.conf** 中添加 **MAKEOPTS** 参数，使用 **MAKEOPTS** 可以定义在安装软件的时候同时编译的数量，一般是 **CPU** 的数目加 **1**。

```
MAKEOPTS="-j3"
```

添加 **unicode** 的全局编译参数，保证编译的软件支持 **unicode** 编码。 

```
USE="bindist unicode bash-completion vim-syntax jpeg png mmx sse sse2"
```

添加 **GENTOO\_MIRRORS** 和 参数，指定下载的镜像地址

```
GENTOO\_MIRRORS="http://mirrors.sohu.com/gentoo/"  
```

添加 **Poatage源** 
```
mkdir /etc/portage/repos.conf/

添加如下：
vim /etc/portage/repos.conf/gentoo.conf
[gentoo]

location = /usr/portage

sync-type = rsync

sync-uri = rsync://mirrors.163.com/gentoo-portage

auto-sync = yes


```

## 第七步：切换系统


```
cd /
mount -t proc proc /mnt/gentoo/proc  # 不挂载无法使用
mount -o bind /dev /mnt/gentoo/dev   # 不挂载无法使用
cp -L /etc/resolv.conf /mnt/gentoo/etc/ 
chroot /mnt/gentoo /bin/bash
env-update && source /etc/profile    #　此处非常重要，查看是否有报错信息，一定不要有错误提示
export PS1="(chroot) $PS1" #盘符从livecd变为(chroot)。
```

## 第八步：设定locale、时区和主机名

时区的配置文件都保存在 **/usr/share/zoneinfo** 中。

```
cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

**Important**

为了能够使用中文，在 **locale** 中添加中文 **UTF-8** 的支持，修改 **/etc/locale.gen** 文件。

```
nano -w /etc/locale.gen
```

添加：

```
en\_US.UTF-8 UTF-8
zh\_CN.UTF-8 UTF-8
zh\_CN.GBK GBK
```


执行 **locale-gen** 命令让修改的 **locale** 生效。

```
locale-gen
```

设定主机的名称。

```
nano -w /etc/conf.d/hostname
```

修改文件中的 **hostname** 为 **moxiu** 。

## 第九步：配置编译内核

```
emerge -avt gentoo-sources 
zcat /proc/config.gz > /root/kernel-`uname -r`.config
genkernel --color --loglevel=5 --menuconfig --save-config --makeopts=-j9 --kernel-config=/root/kernel-`uname -r`.config all

确认R720网卡驱动编译进入内核
Device Drivers ---> 
[*] Network device support ---> 
<M> PHY Device support and infrastructure ---> or <*> PHY Device support and infrastructure ---> 
<M> Drivers for Broadcom PHYs or <*> Drivers for Broadcom PHYs 
```

编译后会在 /boot 目录下生成内核文件。

## 第十步：编辑 /etc/fstab

在默认的 **fstab** 文件中，**BOOT**、**ROOT** 和 **SWAP** 需要用实际的分区名替换掉。

```
nano -w /etc/fstab
/dev/sda2 /boot ext2 noauto,noatime 1 2
/dev/sda4 / reiserfs noatime 0 1
/dev/sda3 none swap sw 0 0
```


系统启动时会读取 **fstab** 中的配置并自动对硬盘进行挂载，因此如果有其他硬盘需要自动挂载，也需在 **fstab** 中进行配置。
**boot** 分区的启动参数中 **noauto** 的意思是说启动分区不自动 **mount** 到系统中。

## 第十一步：系统基本配置

配置系统的网络地址、启动 **SSH** 服务、设置 **root** 用户的密码、安装一些系统的基本服务和在系统启动时启动一些服务。
**eth0** 根据不同机器需要改成相应名字。


```
emerge --ask --noreplace net-misc/netifrc net-misc/dhcpcd # 安装DHCP服务系统默认使用DHCP。如果使用DHCP的话，你需要安装一个DHCP客户端

dmesg | grep -i name # 查看一下对应接口使用的网卡接口名称

echo 'config\_eth0="10.0.0.50/23" ' >> /etc/conf.d/net    #　网络地址
echo 'routes\_eth0="default via 10.0.0.1" ' >> /etc/conf.d/net # 路由网关
echo 'dns\_servers\_eth0="10.0.12.1 8.8.8.8" ' >> /etc/conf.d/net # DNS解析
cd /etc/init.d
ln -s net.lo net.eth0  # 创建启动链接脚本
rc-update add net.eth0 default # 添加开机启动

passwd   # 切记修改密码

useradd moxiu   # 创建新的用户
passwd moxiu

rc-update add sshs default   #　添加开启启动

```

## 第十二步：配置引导程序

**Gentoo** 推荐使用 **Grub** 来引导系统

```
emerge --ask sys-boot/grub　
grub2-install /dev/sda  # 安装GRUB2所需的文件到/boot/grub/目录
grub2-mkconfig -o /boot/grub/grub.cfg  #生成最终的GRUB2配置
```

## 第十三步：安全软件包

```
emerge pcituls modutils eix   #　依次为lscpi，lsmod，eix命令

其他(可选)：
emerge cdrtools   # 使用mkisofs 如果需要制作iso光盘的话,需要使用此包。
```

## 第十四步：重启进入新系统

```
exit
umount /mnt/gentoo/dev /mnt/gentoo/proc /mnt/gentoo/boot /mnt/gentoo
reboot
```

经过这样的安装有了一个最基本的系统。

## 第十五步：更新系统


```
如果无法识别网卡：
lscpi -k # 查看一下网卡是否被使用
dmesg | grep -i network   #　查看对应的网络接口的模块是什么，我的为tg3模块
lsmod | grep tg3  # 查看是否导入模块，导入的话重新导入，没有导入直接导入
modprobe -r tg3
modprobe tg3
modprobe -r broadcom  # 此处模块也需要导入,如果不导入也是无法使用的
modprobe broadcom


emerge --sync
emerge -avt gentoolkit
emerge --update --deep --newuse -avt @world
revdep-rebuild
etc-update
```
完成后就把当前系统更新到最新的版本，可以开始对系统进行更详细的定制。

## 第十六步：定制hostname

修改 **/etc/conf.d/hostname** :

```
hostname="gentoo"
```

生成的 **id\_rsa** 私钥拷贝到需要登录的机器，修改文件权限为 **400**。修改 **/etc/ssh/sshd\_config** 配置文件：

```
AddressFamily any
PasswordAuthentication no
ChallengeResponseAuthentication no
```

## 第十七步：配置系统默认参数

### /etc/security/limits.conf


```
root soft noproc 65535
root hard noproc 65535
root soft nofile 65535
root hard nofile 65535
```

**root** 代表用户，如果设置任意用户，可以使用 \*\*\*\*\*，**noproc** 为进程数量，**nofile** 为文件数量，**root soft noproc 65535** 即 **root** 用户能够打开的最大进程数的软限制是 **65535**。注意软限制不能超过硬限制。


## 总结：遇到的问题　

**Q**:emerge vim 等软件时候提示错误,没有查找到对应的包和依赖关系

**A**: 将现有的更新到最新版本emerge --sync



**Q**: 下载源码内核emerge sys-kernel/aufs-sources等源码时候,会提示profile need updateing等错误

**A**: 首先查看测试eselect profile list 的版本是否正确，测试后不是profile版本问题，切换其他的也会出现相关问题。
后又使用etc-update命令进行更行，按照提示 选择合并所有的文件 -3 to auto merge all remaining files可以解决此问题。



**Q**: 启动sshd服务器之后使用ssh命令还是提示无法连接

**A**: 排查是因为ssh5.0版本之后模式不允许root用户直接登录，需要手动开启此选项。
编辑／etc/ssh/sshd_config

```
#PermitRootLogin prohibit-password  --修改为-> PermitRootLogin yes
```


**Q**: 中间出过几次No route to host. 无法下载portage和stage3 

**A**: 发现有一次切换根之前没有复制/etc/resolv.conf 配置文件至/mnt/gentoo/etc目录下，导致没有办法正常解析。还有就是镜像源站点的问题，换其他的镜像站就没有错误。

**Q**: This setting is Deprecated and no longer used.  Please ensure your 'sync-type' and 's
livecd gentoo # etc-update 'sync-uri' are set correctly in /etc/portage/repos.conf/gentoo.conf

**A**:查看新版本的gentoo中的make.conf配置文件中的SYNC变量已经被废弃，需要手动配置gentoo包的源 类似于centos系统内的yum源，如果没有源码包是无法执行env-update、emerge等命令操作，需要将之前make.conf中的SYNC的变量注释掉或删掉，配置portage源。
尝试配置了中国科学技术大学和厦门大学的portage源都是无法正常使用，后切换为163源之后才正常。

/etc/portage/repos.conf/gentoo.conf
可以配置多种方式如svn、git、rsync等
**配置如下**：
>
[gentoo]

> location = /usr/portage

> sync-type = rsync

> sync-uri = rsync://mirrors.163.com/gentoo-portage

> auto-sync = yes

> [git]

> location = /usr/portage

> sync-type = git

> sync-uri = git://github.com/gentoo/gentoo-portage-rsync-mirror

> auto-sync = true


**Q**:emerge grub不成功

**A**:最初以为是没有更新同步portage源的问题或者是依赖关系问题，后分析日志发现，系统无法识别/boot分区，手动重新挂载/boot后解决此问题。

**Q**：编译内核重启之后发现系统无法启动

**A**: 排查得知 在挂载/dev/ 和/sys等文件系统的时候，把liveCD和gentoo的根系统目录弄混没有正常挂载，导致系统无法罩内系统文件和设备文件。

**Q**:编译内核的时候WARNING... WARNING... WARNING...报错中断

**A**:根据提示的信息和google搜索得知，grub2的启动分区/boot 不支持ext4文件系统，只支持ext2,3文件系统 故文件系统改为ext2问题得到解决。

**Q**：emerge 程序是提示Connecting to 10.206.0.2:9999....faild

**A**：排查了网络和portage源的问题，先后换了163、aliyun、sohu镜像源也都是提示报错，后开始尝试在make.conf内的GENTOO_MIRRORS变量更改为中国科学技术大学的镜像源之后才可以正常使用


**Q**:编译完成之后系统正常启动，但是无法识别网卡
**A**:
> 
     dmesg | grep -i net  # 查看网卡的模块
     lsmod | grep MOD_NAME # 查看是否导入
     modprobe -r MOD_NAME # 移除，重新导入
     modprobe MOD_NAME 
> 

**Q**:编译全部完成后 登录账户root账户无法登录

**A**:密码在连击ssh之前已经设置完成，并且没有记错的情况下也是无法登录，后排查在重启之前也要需要在进行修改一次密码(此次密码问gentoo根的密码）之前修改的密码为liveCD的密码，两者密码不可重叠使用。