新产品采用nginx + tomcat x 2的部署结构，可以缓解高并发访问下的服务器压力，但同时也带来新的问题，就是两台tomcat服务器都应用了ehcache作为服务器本地缓存，自然就带来了缓存不同步的问题。比如用户A登录了tomcat服务器1，发布了一条询价，此时登录tomcat服务器1的其他用户都可以看到该询价，因为tomcat1服务器的缓存会及时失效并重新加载；但是用户B如果登录在tomcat服务器2上，则无法看到该条询价，因为tomcat2根本不知道这回事。

啰嗦了一堆之后，切入正题，解决这个问题的办法有不少，比如换集中缓存解决方案，例如memcached，但这样的话，姑且不说对现有系统的改造太大，但就性能本身来说，集中缓存的效率跟本地缓存的效率也不是一个层次上的，我们目前大量的计算都应用了ehcache本地缓存，因此不考虑这种方案；

看了ehcache的官网，嗯，ehcache针对分布式环境的解决方案也是有不少的，譬如通过Terracotta 也可实现分布式的缓存（这个现在没时间去研究），同时也提供Cache replicate的机制，我们新产品就采取这种方案来解决缓存同步的问题，完全能够满足目前的应用需求。

只需要3个地方的配置就可以实现其中一种基于RMI的缓存同步：

1，添加Peer Provider，这里有手动发现与自动发现两种，以下是手动配置的例子：

conf1:

<cacheManagerPeerProviderFactory class="net.sf.ehcache.distribution.RMICacheManagerPeerProviderFactory"

properties="peerDiscovery=manual,rmiUrls=//11.177.50.121:40002/demo"/>

conf2:

<cacheManagerPeerProviderFactory class="net.sf.ehcache.distribution.RMICacheManagerPeerProviderFactory"

properties="peerDiscovery=manual,rmiUrls=//11.177.50.121:40001/demo"/>

2，添加PeerListener

conf1:

<cacheManagerPeerListenerFactory

class="net.sf.ehcache.distribution.RMICacheManagerPeerListenerFactory"

properties="port=40001"/>

conf2:

<cacheManagerPeerListenerFactory

class="net.sf.ehcache.distribution.RMICacheManagerPeerListenerFactory"

properties="port=40002"/>

3，添加Replicators

<cache name="demo" 

        maxElementsInMemory="10000" 

        eternal="false"

        overflowToDisk="true" 

        timeToIdleSeconds="0" 

        timeToLiveSeconds="180"

        diskPersistent="false"

        memoryStoreEvictionPolicy="LRU" >

<cacheEventListenerFactory class="net.sf.ehcache.distribution.RMICacheReplicatorFactory"/>

</cache>

(conf1, conf2相同)

自动发现的机制更简单，也更灵活（因为理论上可以随时添加一台ehcache server而不需要修改原有的server的配置）。
最终的生产环境还是运用自动发现的机制的，并能完美运行在Hibernate+Ehcache集群的环境下，配置文件如下：
<ehcache updateCheck="false">
    <diskStore path="/var/cache/nsp-hibernate/"/>
    <cacheManagerPeerProviderFactory class="net.sf.ehcache.distribution.RMICacheManagerPeerProviderFactory" 
 properties="peerDiscovery=automatic,multicastGroupAddress=230.0.0.1,multicastGroupPort=4446,timeToLive=32"/>

    <cacheManagerPeerListenerFactory
  class="net.sf.ehcache.distribution.RMICacheManagerPeerListenerFactory"
  properties="hostName=11.177.50.110,port=40001,socketTimeoutMillis=120000"/>

    <defaultCache
        maxElementsInMemory="100000"
        eternal="false"
        overflowToDisk="true"
        timeToIdleSeconds="0"
        timeToLiveSeconds="18000"
        diskPersistent="false"
        diskExpiryThreadIntervalSeconds="120">
 <cacheEventListenerFactory class="net.sf.ehcache.distribution.RMICacheReplicatorFactory"/>
    </defaultCache>

    <cache name="org.hibernate.cache.StandardQueryCache"
        maxElementsInMemory="20000" 
        eternal="false"
        overflowToDisk="true" 
        timeToIdleSeconds="0" 
        timeToLiveSeconds="30000"
        diskPersistent="false"
        memoryStoreEvictionPolicy="LRU" >
        <cacheEventListenerFactory class="net.sf.ehcache.distribution.RMICacheReplicatorFactory"/>
    </cache>
 <cache name="org.hibernate.cache.UpdateTimestampsCache"
        maxElementsInMemory="20000" 
        eternal="false"
        overflowToDisk="true" 
        timeToIdleSeconds="0" 
        timeToLiveSeconds="30000"
        diskPersistent="false"
        memoryStoreEvictionPolicy="LRU" >
     <cacheEventListenerFactory class="net.sf.ehcache.distribution.RMICacheReplicatorFactory"/>
    </cache>

</ehcache>

另外一个Tomcat服务器的ehcache的PeerProvider端口要设为不同的，例如40002，其余的不用变