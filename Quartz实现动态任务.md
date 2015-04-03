在uc中，需要设计一种同步插件，负责定时扫描uc中数据变化，属于热插拔类型，一旦配上，就可以立即运行。实现的思路如下：  
1.设计模型：  
BaseSyncPlugin，所有同步插件的父类，负责插件的框架代码，扫描比较uc的数据变化，至于之后的处理，交给子类实现；  
PluginCategory，插件（类型）定义对象，描述插件的名称、对应的Bean、job的cron表达式；  
SyncPluginJobManager，同步插件job管理类，负责动态加载PluginCategory定义的bean，以及job的启动/停止；  
2.核心代码：  
2.1 xml中定义两个bean    

     <bean id="scheduler" class="org.springframework.scheduling.quartz.SchedulerFactoryBean"/>
     <bean id="syncPluginLoader" class="cn.xxx.xxx.job.SyncPluginJobManager"/>
2.2 SyncPluginJobManager主要方法  
2.2.1 加载动态bean  

    /**
     * 根据PluginCategory对象的信息，动态加载同步插件bean
     * @param bean
     * @return
     */
    private BaseSyncPlugin loadPluginBean(PluginCategory category) {
        String beanName = this.getBeanName(category); //一定的机制生成的唯一标识
        if (!applicationContext.containsBean(beanName)) {
	        //如果beanfactory没有，加载该bean
	        try {
	            BeanDefinitionBuilder beanDefinitionBuilder = BeanDefinitionBuilder.genericBeanDefinition(Class.forName(category.getBeanName()));    
	            ((DefaultListableBeanFactory)this.applicationContext.getBeanFactory()).registerBeanDefinition(beanName, beanDefinitionBuilder.getRawBeanDefinition());
	        } catch (Exception e) {
	            logger.error("注册同步插件失败,插件名称:"+ category.getPluginName(), e);
	            return null;
	        }
        } 
		
        //返回该bean
        BaseSyncPlugin plugin = (BaseSyncPlugin)applicationContext.getBean(beanName);
        plugin.setPluginCategory(category.getId());
		
        return plugin;
    }
2.2.2 启动job 
 
    /**
     * 启动同步job。
     * 
     * @param bean
     * @return
     */
    public boolean startSync(PluginCategory category) {
    Object loadedJob = this.loadPluginBean(category);
    if (loadedJob==null) {
        return false;
    }

    try {
        MethodInvokingJobDetailFactoryBean jobDetail = new MethodInvokingJobDetailFactoryBean();
        jobDetail.setTargetObject(loadedJob);
        jobDetail.setTargetMethod(TARGET_METHOD);
        jobDetail.setName(getJobName(category));
        jobDetail.setConcurrent(false);
        jobDetail.afterPropertiesSet();

        /* SimpleTriggerBean trigger = new SimpleTriggerBean();
            trigger.setBeanName("MyTrigger");
            trigger.setJobDetail((JobDetail) jobDetail.getObject());
            trigger.setRepeatInterval(5000);
            trigger.afterPropertiesSet();
        */

        // create CRON Trigger
        CronTriggerBean cronTrigger = new CronTriggerBean();
        cronTrigger.setBeanName(getCronTriggerName(category));

        cronTrigger.setCronExpression(category.getCronExpress());
        cronTrigger.afterPropertiesSet();

        scheduler.scheduleJob((JobDetail) jobDetail.getObject(), cronTrigger);

        // Start Scheduler        
        scheduler.start();
            
        logger.info("启动job成功");
        return true;
    } catch (Exception e) {
        logger.error("启动job失败", e);
        return false;
    }
    }    
2.2.3 停止job  

    /**
     * 停止同步job
     * 
     * @param bean
     * @return
     */
    public boolean stopSync(PluginCategory category) {
    try {
        scheduler.deleteJob(getJobName(category), null);

        logger.info("停止job成功");
        return true;
    } catch (SchedulerException e) {
        logger.error("停止job失败", e);
        return false;
    }
    }  