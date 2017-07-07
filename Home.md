命令杂项
=======
### killall gnome-session
用于注销gnome/unity图形化界面，回到登录界面。
### locate
在系统数据库索引中搜索文件位置。
>注意，该数据库在系统登录时自动建立，此后如果文件发生变动，需要手动`sudo updatedb`来更新索引。

### uname
不加选项，只输出`Linux`，一般使用`uname -a`来查看内核版本。
偶数为稳定版，奇数为测试版。内核从2.4发布（2000年）标志着进军企业领域，而不再只是*玩具*。

## 校验码
md5早于sha1出现。md5更快，但sha1更有好。
### md5sum
    md5sum 文件名
显示32个十六进制数字（128位）
### sha1sum
    sha1sum 文件名
显示40个十六进制数字（160位）
## 格式化文件系统

    mkfs [options] [-t <type>] [fs-options] <device> [<size>]

比如格式化U盘(如已挂载，首先要卸载)

    sudo mkfs -t ntfs /dev/sdb1
 