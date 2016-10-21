# Mongo3+的安装
1. 创建文件  
/etc/yum.repos.d/mongodb-org-3.0.repo

2. 输入下面内内容

		[mongodb-org-3.0]
		name=MongoDB Repository
		baseurl=http://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
		gpgcheck=0
		enabled=1

3. 安装  
sudo yum install -y mongodb-org

4. 运行  
sudo service mongod start

5. 从mongodb导出数据
	
		mongodump --authenticationDatabase egenie --host 192.168.0.140 -uejltest -pejltest -o ~/
注1：-o表示将数据库导出到那个目录  
注2：导出来的每个数据库一个目录，可以通过scp命令拷贝其他服务器，如：

		scp -r egenie/ root@192.168.0.137:~/.
6. 像mongodb导入数据

		mongorestore -d egenie egenie/
注：-d 表示需要建立的数据库名称，一般跟目录对应		