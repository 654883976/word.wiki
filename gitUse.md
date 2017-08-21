1.3.1 安装

首先在终端下面敲入 git --version， 如果正确回显版本号，则说明已经安装好，如果没有则在终端敲入下面这条命令进行安装

$ sudo apt-get install git -y

1.3.2 配置用户名与邮箱配置用户名### 如果想设置为全局生效，添加 --global 参数
$ git config --global user.name "你的用户名"
$ git config --global user.email "你的邮箱"

查看更新  >>> git status
下载      >>> git pull
添加      >>> git add    /  >>> git add xiaoming.txt
提交      >>> git commit -m "这是汉堡包"
>>> git push origin master

push很好理解吧，origin master 代表你的权限。多用几次就熟悉了！

