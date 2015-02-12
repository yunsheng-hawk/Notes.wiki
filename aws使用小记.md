1.mac上ssh连接
可以通过登录ec2控制台查看当前instance的public dns（IP可能会改变），然后切换到pem文件所在目录
命令行执行：
ssh -i xxxx.pem ubuntu@ec2-xxxxxxxx.ap-southeast-1.compute.amazonaws.com

2.拷贝文件用scp,要加上-i xxxx.pem
scp -i xxxx.pem ~/Downloads/apach* ubuntu@ec2-xxxxxxxx.ap-southeast-1.compute.amazonaws.com:~/