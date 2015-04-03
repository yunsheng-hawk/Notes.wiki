虽然hibernate也可以设置show_sql=true，但打印出来的sql毕竟都是带着一堆参数占位符（？）的形式，不是很方便查看。

这里找了一个工具可以直接打印最终的sql，即log4jdbc

具体使用步骤：

1.下载jar:log4jdbc4-1.2.jar, http://code.google.com/p/log4jdbc/downloads/list

2.修改jdbc.properties:

    datasource.driverClassName=net.sf.log4jdbc.DriverSpy

    datasource.url= jdbc:log4jdbc:mysql://11.177.50.13:3306/nsp ...

(DriverSpy会自动加载常见的jdbc Driver，对我们项目来说已经足够)

3.修改log4j配置（这里是log4j.xml)

   定义一个单独的File Appender：

    <appender name="SQL" class="org.apache.log4j.RollingFileAppender">
    <param name="File" value="/var/log/tomcat/alpha.sql.log" />
    <param name="Append" value="true" />
    <param name="MaxFileSize" value="10240000" />
    <param name="MaxBackupIndex" value="10" />
    <layout class="org.apache.log4j.PatternLayout">
    <param name="ConversionPattern" value="%p, %d{yyyy-MM-dd HH:mm:ss} %c{1}.%M(%L) | %m%n" />
    </layout>
    </appender>  

   然后定义一个logger：  
   
    <logger name="jdbc.sqlonly" additivity="false">
        <level value="info"/>
    	<appender-ref ref="CONSOLE"/>
    	<appender-ref ref="SQL"/>
    </logger>

4.其他可以将上面的logger换成jdbc.sqltiming，这样打印sql的同时还会打印该条sql的执行时间；

另外，既然有了这个，就可以关闭hibernate的show_sql了，免得重复打印，干扰视线。。

5。该插件的官方页面：

http://code.google.com/p/log4jdbc/