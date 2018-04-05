1、idea生产注册码过程：下载jar包，设置host，生成注册码；
https://blog.csdn.net/qq_34273222/article/details/78810799

2、mac安装brew命令
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" 
将brew 命令添加到path
export_path:/usr/local/bin:$PATH
source .bash_profile 使配置生效

brew update  更新brew；
brew install {应用名，如git} 安装软件


3、rabbitmq命令
1）. 服务器启动与关闭
启动: rabbitmq-server –detached
关闭:rabbitmqctl stop
若单机有多个实例，则在rabbitmqctlh后加–n 指定名称
2）. 插件管理
开启某个插件：rabbitmq-plugins enable xxx
关闭某个插件：rabbitmq-plugins disable xxx
通过web插件管理rabbitmq，执行命令：rabbitmq-plugins enable rabbitmq_management
注意：重启服务器后生效。
安装目录：/usr/local/sbin
6）. 获取服务器状态信息
服务器状态：rabbitmqctl status


4、kafka安装目录：/usr/local/Cellar/kafka/1.0.0
To have launchd start kafka now and restart at login:
  brew services start kafka
Or, if you don't want/need a background service you can just run:
  zookeeper-server-start /usr/local/etc/kafka/zookeeper.properties & kafka-server-start /usr/local/etc/kafka/server.properties

To have launchd start zookeeper now and restart at login:
  brew services start zookeeper
Or, if you don't want/need a background service you can just run:
  zkServer start