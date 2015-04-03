先看看最终如何使用：    

    @Cacheable(value = "resCache", key = "#libId")
    UserLibrary loadUserLibrary(String libId);

    @CacheEvict(value = "resCache", key = "#lib.id")
    void updateUserLibaray(UserLibrary lib);


上述两个方法，显而易见，loadUserLibrary是加载用户资源库对象，但是会优先从缓存中加载，如果没有的话，则执行方法体，然后将结果返回的同时，将结果放入缓存中；updateUserLibrary是更新用户资源库对象，更新之后，会清除resCache缓存中指定id的UserLibrary对象。


需要注意的是，除了@Cacheable表明该方法可以被缓存，@CacheEvict表明该方法需要清除缓存之外，还有个注解@CachePut，这个注解的意思更新缓存。


我们在使用的时候，需要注意几点：  
1. 该注解应该放在接口上，而不是实现上（推荐这么做，虽然不强求，但这样更清晰）  
2. 内部调用不适用（this.loadUserLibrary将不会被拦截，也就不会从缓存取内容）  
3. 一定要注意清除缓存的时机，别忘了清除（非常重要。。。）

下面分别说一下，缓存实现为ehCache和memcached情况下如何配置：前者非常简单，后者需要借助第三方组件SimpleSpringMemcached（简称SSM）

    <!-- 开启缓存对注解的支持:接口方法可以使用@Cacheable, @CachePut， @CacheEvict来声明缓存使用 -->   
    <cache:annotation-driven cache-manager="ehCacheManager"/>   

    <!-- ehcacheManager工厂类，加载xml配置信息 -->      
    <bean id="ehCacheManagerFactoryBean" class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">        
        <property name="configLocation" value="classpath:ehcache.xml" />   
    </bean>       

    <!-- cacheManager类 -->   
    <bean id="ehCacheManager" class="org.springframework.cache.ehcache.EhCacheCacheManager" >         
        <property name="cacheManager" ref="ehCacheManagerFactoryBean" />   
    </bean>

上面是使用ehCache的配置，很简单清晰，无需多解释，需要注意的是ehcache.xml配置的cache名字要与注解的"resCache"一致。

如果换成memcached实现，则配置文件为：  

    <cache:annotation-driven cache-manager="ssmCacheManager"/>   

    <bean name="ssmCacheManager" class="com.google.code.ssm.spring.SSMCacheManager">     
    <property name="caches">         
        <set>             
            <bean class="com.google.code.ssm.spring.SSMCache">                 
                <constructor-arg name="cache" index="0" ref="ssmCacheFactory"/>                 
                <constructor-arg name="expiration" index="1" value="0"/>                 
                <constructor-arg name="allowClear" index="2" value="true"/>             
            </bean>         
        </set>     
    </property>   
	</bean>    

    <bean name="ssmCacheFactory" class="com.google.code.ssm.CacheFactory">   
    	<property name="cacheName" value="resCache"/>   
    	<property name="initializeTranscoders" value="false"/>     
    	<property name="cacheClientFactory">       
        	<bean name="cacheClientFactory" class="com.google.code.ssm.providers.xmemcached.MemcacheClientFactoryImpl"/>     
    	</property>     
    	<property name="addressProvider">         
        	<bean class="com.google.code.ssm.config.DefaultAddressProvider">           
            	<property name="address" value="127.0.0.1:11211"/>         
        	</bean>     
    	</property>     
    	<property name="configuration">         
        	<bean class="com.google.code.ssm.providers.CacheConfiguration">             
            	<property name="consistentHashing" value="true"/>       
        	</bean>     
    	</property>
    </bean>
    
在我们项目中采用ehCache作为缓存的实现（JVM内部，不涉及分布式/集群的情况下，性能肯定比memcached之类的要好得多），还需要注意ehcache.xml中缓存的两个配置copyOnRead和copyOnWrite。我们现在都设定为true了，这样可以避免一个线程从缓存中获取对象，然后直接使用它进行编辑，另一个线程再次去读的话就会读到第一个线程编辑后的内容。