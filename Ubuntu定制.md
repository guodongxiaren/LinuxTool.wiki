在装完Ubuntu之后要做的一些针对个人喜好的定制工作
>**[Forbidden]** CCSM

安装
====
##基本软件
* sogou输入法
* Flash（可以在软件中心安装，或者自己去官网下载安装）
* WPS
* Chrome浏览器

####安装Ubuntu-Tweak
    sudo  apt-get  install  unity-tweak-tool
###安装天气指示器
     sudo add-apt-repository -y ppa:atareao/atareao && sudo apt-get update && sudo apt-get install -y my-weather-indicator
###安装系统负载指示器
    sudo apt-get install indicator-multiload
###安装大小写指示器
    sudo add-apt-repository ppa:tsbarnes/indicator-keylock
    sudo apt-get update
    sudo apt-get install indicator-keylock
##命令行工具
* git
* aptitude（软件包管理器，能自动解决依赖）

##开发软件
* Java（去Oracle官网下载官方版本，不去使用openJdk）
* Qt
* MySQL（去MySQL官网下载社区版，并参照指南安装）
  * server
  * client
  * workbench（图形化管理界面）

Oracle官方java的命令行安装方法：

    sudo add-apt-repository -y ppa:webupd8team/java && sudo apt-get update && sudo apt-get install oracle-java8-installer
****************************************************
卸载
=====
>##移除Dash中Amazon的搜索结果
    sudo apt-get autoremove unity-scope-home
突然这条命令产生了副作用，会删掉ubuntu-desktop导致菜单栏，侧边栏消失。

##卸载自带的Amazon的webapp
    sudo apt-get remove unity-webapps-common
很明显这将卸载所有的webapp。所幸刚装机的时候只有这一款webapp。以后你还可能会自己添加**Youtube**,**Facebook**的webapp。
##删除登陆屏幕白点
    sudo xhost +SI:localuser:lightdm
sudo su lightdm -s /bin/bash
gsettings set com.canonical.unity-greeter draw-grid false

****************************************************
配置
======
##配置Vim
可以直接使用ma6174
```bash
wget https://raw.github.com/ma6174/vim/master/setup.sh -O ma6174_vim_setup.sh && bash ma6174_vim_setup.sh
```
##电源选项
设置为**当充电/使用时显示**

##展示右上角
    gsettings set com.canonical.indicator.session show-real-name-on-panel true
把**true**改成**false**可关闭。
![](http://main.makeuseoflimited.netdna-cdn.com/wp-content/uploads/2014/04/ubuntutweaks_name_corner.jpg?15f1a2)
##设置传统滚动条
    gsettings set com.canonical.desktop.interface scrollbar-mode normal
![](http://main.makeuseoflimited.netdna-cdn.com/wp-content/uploads/2014/04/ubuntutweaks_scroll_overlay2.jpg?15f1a2)
##安全隐私
###依次进入**系统设置**->**安全隐私**。勾掉 *视频*。
##设置tty英文环境
由于tty默认和X-Window是同样的语言环境--中文。但是tty显示中文都是小方块，一些错误的提示信息也成了小方块。
这就还不如改成英文环境。在用户目录下的**.bashrc**文件后追加几行。
```bash
if [ -z "$DISPLAY" ]; then
    export LANG=en_US.UTF-8
    export LANGUAGE=en_US
fi
```
当然了，如果用ls查看文件名，中文文件还是小方块，这是不会变的。

我们一般只有在系统出错，打不开X-Window的时候会进入tty。

此时执行一些修复的命令，提示信息是小方块很碍事，而我们要修改的配置文件也都是全英文的。

中文文件一般是用户自己的一些文档而已。