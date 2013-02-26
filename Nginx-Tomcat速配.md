无论从服务器的稳定性还是扩展性来说，目前的单独一台tomcat服务器肯定是不够的，在现有的nginx+tomcat的基础上实现集群其实非常简单。

以11.177.50.105这台测试器为例：

1.将alpha整个目录完整的拷贝一份：

    cd /usr/local/tomcat

    sudo cp alpha alpha2 -R

    (alpha和alpha2中均含有一个tomcat6，tomcat6的ROOT即为alpha应用相关的文件）

2.修改alpha2的tomcat的server.conf，主要是几个端口，简单的改法就是8xxx统一改为9xxx，省事，hoho

3.启动alpha2，监视log，看是否正常启动，同时可以打开浏览器访问http://11.177.50.105:9086

    cd alpha2/apach*/bin

    sudo ./startup.sh

    tail -f ../logs/catalina.out

4.以上都没有问题（即两台tomcat都能正常访问）后，就可以修改nginx的配置文件了，vim /etc/nginx/nginx.conf

    upstream alpha.nstar.com {

        ip_hash;

        server 11.177.50.105:8086;

        server 11.177.50.105:9086;

    }

    server {

        listen        80;

        server_name alpha.nstar.com;

        location / {

            proxy_set_header Host $host;

            proxy_set_header X-Real-IP $remote_addr;

            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_pass http://alpha.nstar.com;

        }

    }

注意，其中的ip_hash在这里还是很重要的，它能保证不同的客户端始终访问同一个tomcat服务器，否则会出现不同的request访问不同的tomcat导致被踢出去的情况（当然，如果你部署的tomcat是无状态的restful的service就没问题了）

5.重启nginx

  sudo service nginx restart

6.打开浏览器，同时监视两个tomcat的后台输出，可以看到效果