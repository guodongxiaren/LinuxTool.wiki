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

****************************************************
卸载
=====
##移除Dash中Amazon的搜索结果
    sudo apt-get autoremove unity-scope-home
##卸载自带的Amazon的webapp
    sudo apt-get remove unity-webapps-common
很明显这将卸载所有的webapp。所幸刚装机的时候只有这一款webapp。以后你还可能会自己添加**Youtube**,**Facebook**的webapp。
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
