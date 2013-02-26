主从式mysql最常见的备份机制之一了（可以具体参见mysql的官方手册，很详细），在这里我们打算实现1主3从+读写分离的策略。

下面分别简介如何配置mysql的主从和利用proxy实现读写分离。

一、mysql的主从同步配置过程

1.两台ubuntu上分别安装（最新）mysql-server: sudo apt-get install mysql-server

2.分别修改两台服务器的my.cnf, 注释掉  "bind-address =127.0.0.1"这一行，否则外网访问不了

3.分别修改两台服务器的访问控制，在本机用root登陆，执行

grant all privileges on *.* to root@"%" identified by 'p4ssword' with grant option;  //p4ssword这里换成实际密码

  flush privileges;

  (至此，两台服务器应该都可以在局域网内访问到，否则从机访问不了主机就悲剧了。。。）

4. 分别打开主从服务器的binary日志

  sudo vi /etc/mysql/my.cnf，在[mysqld]部分添加下面代码：

  log-bin=/var/log/mysql/mysql-bin #主服务器必须打开，从服务器其实不用；与网上有所不同，这里指定的是完整的log路径，会自动加000001之类的后缀

  server-id=109 #通常是ip的最后一段（保证不同服务器的id不同）

  binlog-do-db=nsp #指定需要自动复制的数据库 （从服务器对应的：replicate-do-db=nsp）

5. 重启主服务器，用root登陆上去，添加一个账户用来负责复制(Replication):

  grant replication slave on *.* to 'repl'@'%' identified by 'p4ssword'; #密码替换成实际密码，%可以换成指定ip，否则不限ip

  show master status; #记住结果中的File和Position

6. 重启从服务器，用root登陆上去，执行：

  change master to master_host='11.177.50.109', master_user='repl', master_password='p4ssword', master_log_file='mysql-bin.000001', master_log_pos=1;

  (注，这里的用户密码与第5步授权的完全一致，log file路径不需要指定全路径，但文件名和position一定要与第5步的结果一致）

  start slave;

  show slave master\G; #顺利的话，这一步就齐活了，不会报什么错误，且Slave_IO_Running和Slave_SQL_Running都是Yes

  （到此为止，可以简单的测试了，在主服务器建表，插入语句，检查从服务器，会发现自动同步过来了）

二、mysql proxy的使用

  上面只是做到了Master的数据库操作自动同步到Slave，但实际应用中起码还得需要考虑负载均衡，读写分离以及故障切换等场景，经过google一番，大致有几种解决方法，

  这里只考虑貌似最常用的两种：

  a）mysql官方提供一个ReplicationDriver，貌似可以直接支持主从配置，略过具体步骤

  b）mysql proxy，顾名思义，这种类似于nginx的反向代理，是我个人比较推崇的做法，因为对应用来说是不需要关心有多少个主从配置的，只需要提供一个可用的数据库存储代理即可。

  详细配置过程如下：

1. sudo apt-get install mysql-proxy

2. 命令行启动mysql-proxy，注意一些参数：

   mysql-proxy --admin-username=root --admin-password=p4ssword

               --admin-lua-script=/usr/lib/mysql-proxy/lua/admin.lua 

               --proxy-read-only-backend-addresses=11.177.50.120:3306 

               --proxy-read-only-backend-addresses=11.177.50.140:3306 

               --proxy-backend-addresses=11.177.50.109:3306 

               --proxy-lua-script=/usr/share/mysql-proxy/rw-splitting.lua

               --log-file=/var/log/mysql/proxy.log

               --log-level=message

               --keepalive

               --daemon

3. 测试

注：
1. mysql-proxy默认的两个端口：4040（proxy），4041（admin）
具体参数可以参见：http://dev.mysql.com/doc/refman/5.5/en/mysql-proxy-configuration.html

2. mysql的主从复制有3种策略：
  1).基于STATEMENT
  2).基于ROW
  3).MIXED
简单的来说，第一种的复制策略是把主服务器执行的语句都拷贝到从服务器重新执行一遍，达到同步的目的；
第二种的复制策略则是把主服务器的受影响的行的结果拷贝到从服务器再来一遍（例如，删掉了一行，修改了一行，增加了一行。。。）
第三种，顾名思义就是混合这两种，具体策略在此不做说明。
第一种和第二种各有利弊，分别针对不同的使用场景有不同的优缺点，我们目前采用的是第二种，基于行（也就是基于结果）的复制，貌  似不容易出现主从不同步或者同步错误的情况。。。

3. 有时候遇到主从同步的错误，而这种错误经过分析之后确认可以忽略的（比如，在从库建了一张表，它不会被同步到主库，然后再在主库建同样的表，同步时候就会报错），可以通过下面的mysql命令，快速消除。
stop slave; set global sql_slave_skip_counter=1; slave start;show slave status\G
当然，对于同步的异常，一定要审慎分析，不要轻易skip错误，更不可以全局ini里设置全部忽略，这样从库就不可信任了