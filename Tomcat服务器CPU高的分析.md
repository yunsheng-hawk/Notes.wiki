# CPU高的分析步骤

1. top命令查看进程
输入top命令，Shift+P按照CPU占用高低排序（Shift+M按照内存占用高低排序），可以查看到耗CPU的那个进程id
	
		top
这里查出来的进程id为7079
	
2. ps命令显示线程列表

		ps -mp 7079 -o THREAD,tid,time
执行该命令将会显示7079进程下的全部线程，以及他们的CPU占用百分比、时间等，这里查出来的线程id为21622
3. 进一步找到耗CPU的线程id，换算为16进制

		printf "%x\n" 21622
换算结果为5476
4. 利用jstack打印该线程的堆栈信息

		jstack 7079 | grep 5476 -A60
	