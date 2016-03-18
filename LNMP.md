#安装LNMP环境

##一、安装前环境准备：

```
	1.确保可以访问互联网并且解析正常 
	2.配置好Gentoo的Portage源 
	3.根据需要选择USE标记和MongoDB版本
```

####1.1 配置网络环境

```
~$ echo “config_eno1="10.0.0.50/23"” >> /etc/conf.d/net
~$ echo "routes_eno1="default via 10.0.0.1"" >> /etc/conf.d/net
~$ echo "nameserver=8.8.8.8" >> /etc/resolv.conf
```	
验证网络环境：

	~$ ping www.baidu.com
	
####1.2 配置Portage源

	~$ echo "GENTOO_MIRRORS="http://mirrors.ustc.edu.cn/gentoo/""
	~$ mdir /etc/portage/repos.conf
	~$ vim /etc/portage/repos.conf/gentoo.conf
		[DEFAULT]
		main-repo = gentoo
		
		[gentoo]
		location = /usr/portage
		sync-type = rsync
		sync-uri = rsync://mirrors.163.com/gentoo-portage/
		auto-sync = yes
		
####1.3 选择版本和USE标记

查看可用版本需要先安装eix命令

	~$ emerge -av eix

使用eix查看www-servers/nginx可用版本：

![](https://img1.doubanio.com/view/photo/photo/public/p2325675598.jpg)

使用eix查看dev-lang/php可用版本:

![](https://img1.doubanio.com/view/photo/photo/public/p2325675594.jpg)

使用eix查看dev-db/mysql可用版本:

![](https://img3.doubanio.com/view/photo/photo/public/p2325675591.jpg)


##二、安装

登录[官网](packages.gentoo.org)查看nginx可用USE标记:

![](https://img1.doubanio.com/view/photo/photo/public/p2325677367.jpg)


###1.nginx选择USE标记

添加如下USE标记：

```
~$ cat /etc/portage/package.use/nginx
www-servers/nginx aio http http-cache ssl luajit vim-syntax nginx_modules_http_access nginx_modules_http_auth_basic nginx_modules_http_autoindex nginx_modules_http_browser nginx_modules_http_charset nginx_modules_http_fastcgi nginx_modules_http_geo nginx_modules_http_gzip nginx_modules_http_gzip_static nginx_modules_http_limit_req nginx_modules_http_limit_conn nginx_modules_http_map nginx_modules_http_memcached nginx_modules_http_proxy nginx_modules_http_realip nginx_modules_http_referer nginx_modules_http_rewrite nginx_modules_http_scgi nginx_modules_http_split_clients nginx_modules_http_ssi nginx_modules_http_stub_status nginx_modules_http_sub nginx_modules_http_upstream_ip_hash nginx_modules_http_userid nginx_modules_http_lua


USE标记含义：

aio						# 启动文件异步IO
http					# 启动HTTP核心支持
http-cache 			# 启动HTTP缓存支持
ssl 					# 启动https加密传输
luajit 				# 构建lua http模块使用dev-lang/luajit
vim-syntax 			# 启用vim 语法脚本
nginx_modules_http_access 		# 添加主机访问控制
nginx_modules_http_auth_basic # 添加基本认证
nginx_modules_http_autoindex  # 添加自动目录列表
nginx_modules_http_browser 	# 创建变量，依赖于请求头部“User-agent”
nginx_modules_http_charset    # 可以重新编码转换为另一种
nginx_modules_http_fastcgi    # nginx于fastcgi进行交互
nginx_modules_http_geo 			# 创建变量，依赖于客户端的IP-adress
nginx_modules_http_gzip 		# 启动gzip即时压缩
nginx_modules_http_gzip_static # 从服务磁盘上的文件到启用gzip的客户端之前，该模块将查找在同一地点预压缩文件
nginx_modules_http_limit_req  # 限制会话的请求数量
nginx_modules_http_limit_conn # 限制连接数和为所分配的会话
nginx_modules_http_map 			# 允许分类或一组值映射到不同的阻值，并将结果保存在变量
nginx_modules_http_memcached # 用来获得从memcached服务器的缓存响应
nginx_modules_http_proxy      # 代理服务器功能
nginx_modules_http_realip 	   # 允许客户端的ip地址更改 例如X-Real-IP or X-Forwarded-For
nginx_modules_http_referer 	# 它可以阻止本着“引用”的请求头中的不正确的值访问该网站。
nginx_modules_http_rewrite 	# 正则表达式和重定向url
nginx_modules_http_scgi 		# 简单通用网关接口的实现。
nginx_modules_http_secure_link	# 检查请求的url的安全令牌
nginx_modules_http_split_clients # 提供agent端和bower端测试支持
nginx_modules_http_ssi        # 一个过滤器处理服务器端包含（SSI）输入
nginx_modules_http_stub_status  # 获取nginx状态
nginx_modules_http_sub 			# 可以搜索文件并替换nginx的响应文本
nginx_modules_http_upstream_ip_hash # 分发客户端ip地上的上游请求
nginx_modules_http_userid    # 识别客户端的cookies
nginx_modules_http_lua       # 嵌入lua的功能转换为nginx的
```

安装nginx

```
~$ emerge -av www-servers/nginx
```

###2.mysql选择USE标记
登录[官网](packages.gentoo.org)查看mysql可用use标记

![](https://img1.doubanio.com/view/photo/photo/public/p2325677362.jpg)

添加如下USE标记：

```
~$ cat /etc/portage/package.use/mysql
=dev-db/mysql-5.6.28 extraengine profiling


use标记含义：

profiling   # 添加报表分析支持
extraengine 添加替代存储引擎（归档，CSV，黑洞，联合支持
```

安装mysql:

```
~$ emerge -av =dev-db/mysql-5.6.28
```

###3.php选择use标记

登录[官网](packages.gentoo.org)查看php可用use标记

![](https://img1.doubanio.com/view/photo/photo/public/p2325677364.jpg)

添加如下USE标记：

```
~$ cat /etc/portage/package.use/php 
=dev-lang/php-5.6.18 apache2 bzip2 cli cgi crypt ctype fileinfo filter fpm gd  hash iconv json ladp mysql nls phar posix readline session simplexml snmp sockets tokenizer unicode xml xmlrpc zlib zip threads xmlrpc

use标记含义：

apache2  # 添加apache2服务支持
bzip2 	  # 使用bzlib压缩库
cgi			# 添加cgi脚本支持
cli			# 添加cgi脚本支持
crypt     # dd加密支持，使用bcrypt
ctype		#　启动ctype函数
fileinfo  # 添加fileinfo的扩展支持
filter    # 添加filter的扩展支持
fpm			# 启用FastCGI进程管理器
gd			# 增加了对GD支持（绑定于PHP）
hash		# 启用hansh扩展
iconv		# iconv字符集转换库nable支持
json		# 启用JSON语法支持
ladp		# 添加ldap支持
mysql		# 添加mysql数据库支持
nls			# 添加Native语言支持
phar		# 启用Phar扩展提供存档支持
posix		# 添加posix兼容性支持
readline  # 启动libreadline支持
session   # 添加持久会话支持
simplexml # 支持简单的XML
snmp      # 添加简单网络传输网络管理协议支持
sockets	# 添加支持tcp/ip套接字支持
tokenizer # 添加php文件语法分析
unicode   # 启用unicode编码
xml			# 添加支持xml文件支持
xmlrpc		# 支持xml-rpc库
zlib		# 支持zlip压缩
zip			# 支持zip文件
threads	# 添加线程各种封装的支持

```

安装php:

```
~$ emerge -av =dev-lang/php-5.6.18
```

安装过程提示如下报错：

```
require：
=app-eselect/eselect-php-0.9.1 fpm apache2
```

解决报错：

```
~$ echo "=app-eselect/eselect-php-0.9.1 fpm apache2" > /etc/portage/package.use/eselect
```

重新emerge即可安装成功。


##三、配置服务


###1.MySQL

首次安装使用需要安装初始化：

```
emerge --config =dev-db/mysql-5.6.18
```
由于这是一个新的安装，需要按提示在配置MySQL数据库时，配置设置，其中包含的管理信息，例如数据库，表，用户，权限和多个主MySQL数据库。



如果提示如下报错：

```
* ERROR: dev-db/mysql-5.6.18::gentoo failed (config phase): * Your machine must NOT be named localhost * * Call stack: * ebuild.sh, line 93: Called pkg_config * environment, line 4423: Called mysql-multilib_pkg_config * environment, line 3966: Called die * The specific snippet of code: * [[ "${HOSTNAME}" == "localhost" ]] && die "Your machine must NOT be named localhost"; - See more at: http://www.drupalnotes.cn/node/119#sthash.SWKWTUj6.dpuf
```


修复这个错误，需要临时修改主机名为local:

```
~$ hostname local
```

启动mysql服务

```
~$ /etc/init/mysql start
```

添加开机启动服务

```
rc-update add mysql default
```

###2.Nginx和php

创建网页文件目录：

```
~$　mkdir /var/www/htdocs
```

编辑Nginx配置文件：

```

  server {
      listen 80;
      server_name localhost;
        location / {
            root /var/www/htdocs;
            index index.php index.html index.htm;
         }
        location ~ \.php$ {
           fastcgi_pass   127.0.0.1:9000;
           fastcgi_index  index.php;
           fastcgi_param  SCRIPT_FILENAME  /var/www/htdocs$fastcgi_script_name;
           include        fastcgi_params;
        }
    }
```


启动nginx和php服务

```
~$ service nginx start
~$ service php start
```

添加开启启动服务

```
~$ rc-update add nginx default 
~$ rc-update add php default
```

测试php服务：

打开浏览器：
![](https://img1.doubanio.com/view/photo/photo/public/p2325716324.jpg)

测试服务正常打开使用访问
