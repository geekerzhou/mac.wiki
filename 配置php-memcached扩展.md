> 按照本文操作前，请确认已按照[[配置php nginx mysql]]正确操作完成

> 本文环境：yosemite

> 如果操作过程中遇到任何问题，任何需要补充的，请留言，立志打造一个高可用、零bug、不挖坑的最简单教程

### 安装xcode命令行工具

    xcode-select --install

 > 这个需要花比较长的时间，但很关键，如果不先装这个工具，各种折腾各种错，笔者就是饱受其害

### 安装pear

 * 下载

    `curl -O http://pear.php.net/go-pear.phar`

    `sudo php -d detect_unicode=0 go-pear.phar`

 * 安装
  1. 输入1 回车
  2. 输入

      `/usr/local/pear`
  3. 输入4 回车
  4. 输入

      `/usr/local/bin`
  5. 回车
 
 * 验证

     `pear version`

### 安装依赖库

    brew install autoconf pkg-config libmemcached

### 安装memcached

 终于到主角登场了

    sudo pecl install memcached

 根据提示修改php.ini

    extension=memcached.so

 **验证**

    php -i | grep memcached

 > 参考 [pear官网](http://pear.php.net/manual/en/installation.getting.php) ,
  [Install PEAR and PECL on Mac OS X](http://jason.pureconcepts.net/2012/10/install-pear-pecl-mac-os-x/) ,
  [Installing the PHP "memcached" Extension on OS X 10.9 Mavericks / 10.10 Yosemite](https://donatstudios.com/OS-X-Mavericks-Memcached-PHP-Extension-Installation)