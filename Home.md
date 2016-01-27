1. 游戏容器
----------
游戏使用[smartfoxserver](http://www.smartfoxserver.com/) 作为容器支持，具体目前来看主要是下面的功效：

1. smartfox作为网络容器。包括网络会话管理，消息以及序列化等。
2. web项目的rpc支持。webProxy。详细web部分会有说明。
3. 整体来说跟项目耦合度比较高，要剥离有很大难度，而且协议的原因需要结合client一起搞。

smartfox跟业务的结合方式是使用配置切入：
![](http://i.imgur.com/JjOpwOs.png)
通过加载Extension来进行ioc注入。


`COKExtension`作为业务和smartfox的切入类来启动整个业务结构`GameEngine`。

目前来说最不爽的就是这种ioc式的编程方式，因为主控制流在smartfox那里，而且它还是收费不开源的，基本纯黑盒，搞起来很被动，调试困难（调试的问题目前基本解决）。




2. game结构
----------
首先看看整体的结构分层：

![](http://i.imgur.com/vuwTklV.png)
按照层次来看：

- Extension。这里是smartfox暴露到外面的扩展点，游戏业务功能通过这里进行ioc注入。
- handler。处理器层，游戏各个具体业务的回调层，所有的业务都放在这里处理。
- template。模板层，策划配置的映射入口。
- actor。很好的设计，但是游戏中没有用，用来并发处理中代替线程和锁的模型。
- schedule。调度层，很简单，直接用的ScheduleService。
- concurrency&lock。并发的线程和锁。

业务对象结构：

![](http://i.imgur.com/F286D7w.png)
业务对象围绕UserProfile展开，有各种业务以及数据管理器。


2.1 登录以及世界结构
----------
![](http://i.imgur.com/TlQAjI0.png)

2.2 登录登出时序
----------
![](http://i.imgur.com/uP80PuD.png)

登录处理流分为两支：

1. 自动注册创建。
2. 加载已有信息。

2.3 核心处理流
----------
![](http://i.imgur.com/dPQMmad.png)

核心处理流也分为两支：

1. akka的actor驱动的。一个美好的设想，但是别注掉了，估计是整体推行hold不住。
2. smartfox的io线程直接驱动的。目前项目中用的应该是这种。


3. 线程结构
----------
1. 看到了akka的框架，但是后来发现这里被注释掉了没有用。如果使用akka的actor的话，结构上是正确的，这样可以使得网络Io线程和业务驱动线程解耦，编程生产者消费者的结构，可以使得双方的任务同构化，方便后续优化。
2. 目前是io线程直接驱动，这样就有了任务的异构问题，而且要选择合适的方式解决并发问题。
3. 目前项目中解决并发问题的方式是毫无框架级别并发控制的加锁，而且加锁的方式也是根据个人爱好？好几种。这样的编程模型本身维护和扩展都比较困难，很容易导致死锁等问题。

整理下加锁的方式：

1. 玩家相关数据UserProfile。使用对象锁的方式。


		private Object itemLock = new Object();
		private Object fightLock = new Object();
		private Object skillLock = new Object();
		private Object scoreLock = new Object();
		private Object payLock = new Object();
2. DailyTashManager中使用synchronized方法。


			public synchronized void findNewDailyTask(UserProfile userProfile) {
			    Map<String, HashMap<String, String>> allDailyQuestMap = new GameConfigManager("daily_quest").getGroupMap("daily_quest");
			    findNewDailyTask(userProfile, allDailyQuestMap ,true);
			}

3. 使用资源锁`ConcurrentLock`。这里可以稍微说说，这里是资源锁的概念，策略用的悲观策略，简单的说就是如果A线程在访问的时候，如果发现B线程已经持有此锁，那么A线程的访问就会失败。看码：

		public class CreateBuilding extends AbstractClientRequestHandler {
		    public static final String REQUEST_ID = "build.create";
		
		    @Override
		    public ISFSObject handleRequest(User user, ISFSObject params) throws COKException {
		        String itemId = params.getUtfString("itemId");
		        int pos = params.getInt("pos");
		        int gold = params.getInt("gold"); //gold=0：直接建造， 1:立即建造, 2:资源不够，购买资源后建造
		        boolean immediatelyCreating = gold == 1 ? true : false;
		        boolean isBuyRes = gold == 2 ? true : false;
		        UserProfile userProfile = GameEngine.getInstance().getUserProfile(user);
		        String lockPos = userProfile.getUid() + pos;
		        ConcurrentLock.LockValue lock = new ConcurrentLock.LockValue(ConcurrentLock.LockType.CREATE_POS_BUILDING, lockPos);
		        ISFSObject retObj = null;
		        if (ConcurrentLock.getInstance().lock(lock)) {
		            try {
		                retObj = userProfile.getUbManager().createBuilding(itemId, pos, immediatelyCreating, isBuyRes);
		            } finally {
		                ConcurrentLock.getInstance().unLock(lock);
		            }
		        }
		        return retObj;
		    }
		}
这是创建建筑的一个例子。



4. 数据层
----------
数据层结构：
![](http://i.imgur.com/p5XrQjt.png)

1. orm框架使用mybatis，比较轻量级，接口实体化，操作sql化，优化起来也比较方便。
2. 数据操作直接嵌入业务中同步操作，这个略微蛋疼，会导致任务异构化，不好优化。
3. 数据层跟线程结合起来就更显蛋疼，因为理论上io操作这类费事操作是千万不要锁起来的，这样效率会及其的低下。






5. web结构
----------
1. 整体结构：
![](http://i.imgur.com/epO0Bew.png)
AbstractHttpServlet作为抽象结构，之类根据功能模块进行实现，比如支付，gm功能，服务器管理功能等等。通过smartfox做rpc层取到对象的WebProxy代理接口来操作。


2. skeleton骨架端工作时序：
![](http://i.imgur.com/qAShRl9.png)
大体意思就是：引起在启动初始化的时候进行基于smartfox的rpc注册。

3. stub桩端工作时序：
![](http://i.imgur.com/97KSMpT.png)
web端直接通过smartfor取到WebProxy的stub，然后进行rpc调用。



6. 日志
----------

MD这里没有仔细看，待续吧。。。

1. log4j和logback都看到了。



7. zookeeper集群
----------
zookeeper作为分布式的解决方案，但是目前看不会直接用到，而是提供给dubbo作为注册表使用。

1. 启动服务器以后，看zookeeper的根节点。

		[zk: localhost:2181(CONNECTED) 3] ls /
		[dubbo, zookeeper]
发现多了一个dubbo节点

2. 往dubbo节点里头走

		[zk: localhost:2181(CONNECTED) 4] ls /dubbo
		[com.elex.cok.gameengine.cross.WorldService]
发现多了世界服务

3. 再往里头走

		[zk: localhost:2181(CONNECTED) 15] ls /dubbo/com.elex.cok.gameengine.cross.WorldService
		[providers, configurators]
看到了providers

4. 看看providers

		[zk: localhost:2181(CONNECTED) 16] ls /dubbo/com.elex.cok.gameengine.cross.WorldService/providers
		[dubbo%3A%2F%2F10.0.6.125%3A20880%2Fcom.elex.cok.gameengine.cross.WorldService%3Fanyhost%3Dtrue%26application%3Dslg-app%26dubbo%3D2.4.9%26group%3Ds1%26interface%3Dcom.elex.cok.gameengine.cross.WorldService%26methods%3DgetAllianceScienceEffect%2CgetMaxCityDef%2CdonateScience%2CupgradeScience%2CbuyGoodsFromAlliance%2CgetWorldPointDetail%2CsendMail%2CpushRemoteRoom%2CaddComment%2CmoveCityForCrossFight%2CgetSrcCastlePointId%2ChandleBeforeRepairFakeCity%2CpushRemoteUser%2CsendFeedReward%2CmoveCityRollback%2CgetUid%2CsetRankName%2CchangeAllianceAttr%2CpushRemoteAlliance%2CbuyGoodsIntoAlliance%2CfindBornPoint%2CcrossMemberRank%2CgetExchangeInfo%2CgetThroneOrTrebuchetInfo%2CmoveCity%2ChandleInviteeEvent%2CsearchAlliance%26pid%3D9284%26side%3Dprovider%26timestamp%3D1453812459027]
		[zk: localhost:2181(CONNECTED) 17] ls /dubbo/com.elex.cok.gameengine.cross.WorldService/configurators
		[]

5. 停服再看节点

		[zk: localhost:2181(CONNECTED) 24] ls /dubbo/com.elex.cok.gameengine.cross.WorldService/providers
		[]
服务提供者节点已经清除掉了

问题：为毛没看到consumers节点？？？研究一下

7.1 zookeeper集群搭建
----------
这个so easy了。这里就不写了，以后有机会可以整体说一下。




8. dubbo
----------
整体架构中使用
[dubbo](http://dubbo.io/)作为rpc层。dubbo是淘宝开源的rpc框架，也是阿里巴巴SOA服务化治理的核心框架，久经考验，值得信赖。同时dubbo又可以使用zookeeper作为注册表层。dubbo的工作原理如图：

![](http://i.imgur.com/qt9v9Cy.png)

再说项目中的应用状况：

首先是consumer:
![](http://i.imgur.com/pvfrGb6.png)

然后是provider:
![](http://i.imgur.com/35HxOe8.png)

还是provider:
![](http://i.imgur.com/SMvdIOO.png)

然后是在码中如何启动：

	  private void initSpringContext() {
	        ClassLoader origLoader = Thread.currentThread().getContextClassLoader();
	        ClassLoader extensionLoader = getClass().getClassLoader();
	        Thread.currentThread().setContextClassLoader(extensionLoader);
	        String server = String.format("%s/provider%s.xml", Constants.GAME_CONFIG_PATH, getZoneIdStr());
	        new ClassPathXmlApplicationContext(server).start();
	        String client = String.format("%s/consumer.xml", Constants.GAME_CONFIG_PATH);
	        context = new ClassPathXmlApplicationContext(client);
	        context.start();
	        Thread.currentThread().setContextClassLoader(origLoader);
	  }
如上使用spring作为容器来扫描加载，也就是经典的dubbo + zookeeper + spring的组合。思想也是consumer作为rpc的client的stub端，provider作为rpc的skeleton端。rpc服务都统一注册到zookeeper进行管理，具体细节去研究dubbo即可。

游戏中如何获取rpc接口，看GameEngine中的码：

	public WorldService getRemoteWorldService(int serverId) {
	        String beanName = Constants.REMOTE_WORLD_SERVICE + serverId;
	        if (null != context && context.containsBean(beanName)) {
	            return (WorldService) context.getBean(beanName);
	        } else {
	            synchronized (refreshContextLock) {
	                refreshSpringContext(serverId);
	            }
	            return (WorldService) context.getBean(beanName);
	        }
	}
原理很简单，直接从spring中根据serverId取出即可。





9. 问题
----------
1. 如何更方便的开发和调试？
2. 游戏配置管理优化
3. 并发处理基本毫无规范，如何设计更好的结构，使得程序员更不容易犯错
4. 数据层跟业务的剥离
5. template层也是要了命了，操作接口不够高级，更业务嵌入太深，orm化？




10. 如何优化
----------
1. 调试的问题？

	目前基本已经解决，使用建立launcher项目的方式，在启动的时候拦截：进行一次项目gradle的构建工作，然后launcher依赖src工程。

2. 配置管理优化？

	

3. 线程模型优化？

	要权衡，目前无规律的加锁方式在业务逻辑中嵌入太深。

4. 数据层优化？

5. 模板管理优化？

	要权衡，配置这里跟业务嵌入太深，大动手脚需要慎重。





