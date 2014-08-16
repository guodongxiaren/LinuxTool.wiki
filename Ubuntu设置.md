在装完Ubuntu之后要做的一些针对个人喜好的定制工作
##安装基本软件
* sogou输入法
* Flash（可以在软件中心安装，或者自己去官网下载安装）
* wps

##安装开发软件
* Java（去Oracle官网下载官方版本，不去使用openJdk）
* Qt
* MySQL（去MySQL官网下载社区版，并参照指南安装）
  * server
  * client
  * workbench（图形化管理界面）

##配置Vim
可以直接使用
##展示右上角
    gsettings set com.canonical.indicator.session show-real-name-on-panel true
把**true**改成**false**可关闭。
![](http://main.makeuseoflimited.netdna-cdn.com/wp-content/uploads/2014/04/ubuntutweaks_name_corner.jpg?15f1a2)
##设置传统滚动条
    gsettings set com.canonical.desktop.interface scrollbar-mode normal
![](http://main.makeuseoflimited.netdna-cdn.com/wp-content/uploads/2014/04/ubuntutweaks_scroll_overlay2.jpg?15f1a2)
