> 本文环境：yosemite

> 如果操作过程中遇到任何问题，任何需要补充的，请留言，立志打造一个高可用、零bug、不挖坑的最简单教程

### 安装homebrew

homebrew 类似mac下的apt-get,yum，更多信息查看 [homebrew](http://brew.sh/)

`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

> 需要先安装xcode，去app store下载吧

### 安装nginx

`brew install nginx`

访问 localhost:8080 查看是否安装成功

使用homebrew安装完nginx后可对nginx做如下操作

* 打开 nginx

`sudo nginx`
* 重新加载配置|重启|停止|退出 nginx

`nginx -s reload|reopen|stop|quit`
* 测试配置是否有语法错误

`nginx -t`

### 安装php-fpm
mac中已经自带了php-fpm，只要修改下配置启动下就行了

    sudo mv /private/etc/php-fpm.conf.default /private/etc/php-fpm.conf
    sudo vim /private/etc/php-fpm.conf

php-fpm的日志配置默认是/usr/var/log，但mac下并没有这个目录，启动的时候会报错
找到 error_log配置，改为 error_log = /usr/local/var/log/php-fpm.log

php.ini也放在/private/etc目录下

    sudo mv /private/etc/php.ini.default /private/etc/php.ini

php-fpm 不支持重启，可用以下命令重启

    killall php-fpm && php-fpm

也可以参考[这篇文章](http://www.jb51.net/article/42715.htm)用脚本重启

### 配置nginx支持php

    sudo vim /usr/local/etc/nginx/nginx.conf

    server{
        listen 8080; //监听端口
        server_name localhost; 
        root /Users/admin/project/www;  //php项目目录，根据自己机器情况修改

        access_log /usr/local/var/log/nginx/8080.access.log;
        error_log /usr/local/var/log/nginx/8080.error.log;

         location ~ \.php$ {
                fastcgi_pass   127.0.0.1:9000;  //根据php-fpm.conf的listen配置 可以是unix socket也可以是TCP socket
                fastcgi_index  index.php;
                fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;   //注意这里要把默认的/scripts 改为 $doucment_root否则会报错
                include        fastcgi_params;
         }
    }

 > 让nginx已当前登陆身份运行可以直接访问主目录下的文件，避免恼人的权限问题

     user=admin(这里改为实际登录的用户)

### 安装mysql

安装

    brew install mysql
启动

    mysql.server start

默认密码为空