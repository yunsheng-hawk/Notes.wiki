首先，pom.xml添加im4java组件：
<dependency>  
  <groupId>org.im4java</groupId>  
  <artifactId>im4java</artifactId>  
  <version>1.4.0</version>
</dependency>

其次，代码中调用im4java封装的对象/方法，例如下面是制作缩略图的代码：
IMOperation op = new IMOperation();        
op.addImage(srcImgPath);                          
op.resize(width, height);        
op.addImage(outImgPath);                 
ConvertCmd convert = new ConvertCmd();                 
convert.setSearchPath(imageMagickPath); //windows下才需要设置ImageMagick的安装路径                
convert.run(op);