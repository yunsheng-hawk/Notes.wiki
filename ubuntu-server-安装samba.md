记录一下在repository这台serer上命令行下安装配置samba的过程：
1.终端输入：sudo apt-get install samba smbfs
（如果遇到包冲突，需要自行解决）
2.创建一个共享文件夹。比如：
     mkdir /home/repo/share
     chmod 777 /home/repo/share
3.sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak（备份下）
4.修改配置文件。
   sudo vi /etc/samba/smb.conf
  做如下的修改:
   下面请注意在以下几处动刀子。
        (1)请搜索查找到 #security = user的地方，然后以下面这几行取代:
        security = user(前面有#号去掉)
        username map = /etc/samba/smbusers     
        (2)同样请搜寻到［global］把 workgroup = MSHOME 改成:
        workgroup = WORKGROUP
        display charset = UTF-8
        unix charset = UTF-8
        dos charset = cp936
      
        (3)文件末尾加上：
         [Share]
        comment = Shared Folder with username and password
        path = /home/repo/share 
        public = yes
        writable = yes
        valid users = repo
        create mask = 0700
        directory mask = 0700
        force user = nobody
        force group = nogroup
        available = yes
        browseable = yes 
5.创建Ubuntu samba帐户
  sudo touch /etc/samba/smbpasswd
  sudo smbpasswd -a repo
6.重启samba
  sudo service smbd restart
  sudo service nmbd restart