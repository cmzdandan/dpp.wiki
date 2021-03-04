#### 前言

DPP服务是用于召回的漏斗模型中的一层，TPS和RT都有较高的要求。
我们要求：RT小于20ms，TPS大于300.

#### 流程梳理

DPP算法服务，主要分为下面几个大的步骤：

- 接收到请求，拿到请求参数；
- 根据请求参数组装DPP算法需要的入参；
- DPP算法计算相似矩阵；
- DPP算法计算核矩阵；
- DPP算法计算最优子集；
- 组装最优子集与非最优子集；
- 封装为Response对象，返回给调用者。

#### 调优过程

###### JVM预热

代码完成后，在本机进行单元测试，每次耗时多达100多ms。
<font color='red'>分析：单元测试时，每次都是重新启动JVM，并没有进行充分预热。</font>
JVM预热：JVM Warm Up。一旦类加载完成，所有重要的类（在进程启动时使用）都会被推送到JVM缓存（本机代码）中，这使得它们在运行时可以更快地访问。第一个请求通常比进程的生命周期中的平均响应时间慢得多。这个预热期通常可以归因于延迟类加载和及时编译。
<font color='red'>对于低延迟应用程序，我们需要预先缓存所有类，以便在运行时访问时立即可用。</font>
SpringBoot项目启动成功后执行一段代码，对JVM进行预热，使其充分JIT。
通常有两种方法，一种是实现ApplicationRunner接口，另一种是实现CommandLineRunner接口，不同之处在于run方法的参数类型。
当项目中同时实现了ApplicationRunner和CommondLineRunner接口时，可使用Order注解或实现Ordered接口来指定执行顺序，值越小越先执行。
我在ApplicationRunnerImpl类中写了循环UUID，然后调用DPP服务接口，根据日志打印信息发现，后面几乎每次都非常快，一度达到4ms以内，不过这不是压力测试，只是串行请求。

###### JVM调优

当代码部署到服务器后，进行了压测，发现耗时情况分布很没有规律；
有时候计算相似矩阵非常耗时而计算核矩阵非常快，有时候JSON解析非常耗时而计算DPP却非常快。
该快的地方表现的很慢，该慢的地方表现的很快，看上去不太合理。
<font color='red'>分析：这种情况一般是gc停顿导致的耗时分布不均匀。</font>
查看GC日志，果然是出现了不少的FullGC，STW停顿很久跟日志中耗时的环节吻合。
应用启动后，加载220W的商品特征数据常驻内存，每个特征是64维，使用的数据结构是：Map<String, float[]>
一个SPU大概是16位长度，String类型的一个SPU占16个字节，
一个SPU有64维，每个float类型数据占4个字节，总共是 256字节；
方便计算：200W * 256B ≈ 500M，所以，全量加载220W的商品数据到内存，肯定是大于500M的，小于1G。
FullGC通常是停顿时间比较久，因为老年代的空间一般比较大(相对新生代)，通常需要回收的垃圾比较多，所以，每次FullGC耗时比较久。
查看JVM参数配置发现是用的OSP服务的默认配置，2G，并且新生代和老年代比例是1:1。在压力测试情况下，请求太多，显然内存空间太小，老年代空间很快不足，会经常发生FullGC。
<font color='red'>调优：调整JVM参数，加大内存；-Xmx4g -Xms4g</font>

###### 配置线程池

调整JVM参数后，虽然不再有FullGC，平均耗时有所下降，依然是耗时很高。然而，CPU使用率却非常低。
分析：对于每个请求我们的上述步骤都是串行执行，没有使用多线程充分利用CPU资源。然后配置了线程池。
`import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;

/**
 * @author cobin.chen 线程池配置
 */
@Configuration
@EnableAsync
public class ThreadPoolConfig {

	@Bean
	public Executor taskExecutor() {
		ThreadPoolTaskExecutor taskExecutor = new ThreadPoolTaskExecutor();
		taskExecutor.setCorePoolSize(8);
		taskExecutor.setMaxPoolSize(30);
		taskExecutor.setQueueCapacity(100);
		taskExecutor.setKeepAliveSeconds(30);
		taskExecutor.setThreadNamePrefix("taskExecutor--");
		taskExecutor.setWaitForTasksToCompleteOnShutdown(true);
		taskExecutor.setAwaitTerminationSeconds(30);
		System.out.println("thread pool init.");
		return taskExecutor;
	}

}`

###### 代码优化

刚开始写的代码主要是追求功能完成，没有考虑性能方面，现在必须着手分析代码哪些点位可以优化提升。
分析：上述的步骤，整体是串行的，不可并行化。但是计算相似矩阵和核矩阵可以多线程计算。
计算相似矩阵：对特征矩阵乘以其转置(features*featuresT)，对计算过程进行分析发现，可以用多个任务，每个任务处理几行。
我们的特征矩阵是 300×64，那么计算出来的相似矩阵是 300×300，所以，我们可以用300个线程，每个线程计算1行数据。
计算核矩阵：相似矩阵每一项乘上一个分值。同样的道理，用300个线程，每个线程负责1行的计算即可。
<font color='red'>调优：对矩阵计算用多线程并行计算。</font>
另外：在DPP计算局部最优值时，也对两次循环(提取最优候选集、从最优候选集找最大值)合并到一次完成。
上述的多线程计算，并非要把线程池大小设置为300，我最初设置了核心数8，最大数30，队列大小500.

###### 线程池使用方式调整

通过上面的代码优化后，发现响应耗时依然比较高，抓取火焰图进行分析。

![火焰图](https://github.com/cmzdandan/dpp/blob/main/images/%E7%81%AB%E7%84%B0%E5%9B%BE.png)

发现两个问题：

- 线程池那块的aop占用CPU时间比较长
  我使用的是SpringBoot托管方式，在使用异步时直接用@Async注解即可，简单方便。但是，它底层使用了动态代理，性能上肯定有损耗；

- 日志打印比较耗时
  代码中确实有大量写日志的地方，用来收集每个步骤的耗时，结果它自己却成为占用CPU时长比较大的一员，并且查看日志打印方式，发现是同步打印。

调优：

- 自己new一个静态线程池；

  `private static ExecutorService threadPool = new ThreadPoolExecutor(32, 64, 1, TimeUnit.SECONDS, new LinkedBlockingDeque<>(500));`

- 异步打印日志

  `<appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
      <neverBlock>true</neverBlock>
      <queueSize>${log.async.queue.size}</queueSize>
      <appender-ref ref="FILE"/>
  </appender>`

###### 线程池参数配置调优

经过上述优化后，继续压测，响应时间能达到17ms，观察服务器性能指标发现，CPU使用率依然不太高，20%左右。
分析：线程已经开了很多，CPU压不上去，说明线程可能并不忙碌。

验证：
ps -ef | grep java 	查看当前进行ID  // 348

jstack 348 > jstack.log		抓取线程快照

查看jstack.log文件内容，大概看看有哪些种类的线程

根据查看的情况知道，当前进程中，有很多种线程。
grep 'java.lang.Thread.State' jstack.log | wc -l 	统计当前线程总数
grep -C 5 'runnable' jstack.log	查看jstack.log文件中含有runnable的上下5行的内容
上面的 pool-14-thread 就是我自己创建的静态线程池，后面的8是当前线程池中的8号线程。
cat jstack.log | grep 'pool-14-thread'   查看我的业务线程池中各个线程的状态，发现多数都处于waiting on condition状态。
从而知道，线程多数是处于空闲状态，也就是线程虽然多，但是都没怎么干活儿。

分析：人多活儿少，浪费CPU切换开销。为什么会出现大量线程闲置的状态？
线程池的7大参数及工作原理回顾：
核心线程数、最大线程数、存活时间、存活单位、队列大小、线程工厂、拒绝策略；
当有请求过来的时候开始创建线程，当线程数到达设定的核心数之后，再来请求放进队列。
当队列满了后，再来请求则创建新的线程，当线程总数达到最大线程数，继续来请求则走拒绝策略逻辑。
我设置的核心数32个，最大数64个，队列大小500，存活时间1分钟，默认线程工厂，默认拒绝策略(抛异常)
我的业务场景，当一个请求过来，需要300个线程计算相似矩阵和核矩阵(实际上不需要这么多，因为线程计算一行数据特别快)，这样感性分析还是能知道，当并发量上来后，32个线程很快用完，500个队列也很快填满，然后迅速创建新的线程，很快达到64个最大线程数，然后抛异常，查看日志，果然有异常信息，但不多。
但是，CPU的使用率却没有上去，很可能是在请求峰值时，创建出了大量闲置线程，峰值过后，每分钟内每个线程可能都多少有点活，线程不会消亡。
其实每个线程的工作潜力很大，但是工作不饱和，需要进一步调优，压榨线程的工作能力。

调优：
我的单机TPS预估峰值为500，在计算相似矩阵和核矩阵的时候，让每条线程计算30行，所以300维只需要10条线程即可。(之前是每行给一条线程干)。
所以，如果峰值时，可能同时需要500×10条线程干活。但是，CPU的性能没有被压出来，所以，调整的方案是减少核心数，加大队列容量。
核心数调整为8(CPU核数是8)，队列容量5000，最大线程数32(队列够大，应该就不会出现闲置线程了)
![压测结果](https://github.com/cmzdandan/dpp/blob/main/images/%E5%8E%8B%E6%B5%8B%E6%95%88%E6%9E%9C.png)
可以看到，平均响应时间已经到了15ms以内，实际上客户端到服务端中间还有网络开销，客户端还有封包拆包开销，所以，服务器内部处理时间肯定低于15ms。


补充说明：
根据之前的日志统计耗时分布的经验，又做了一次统计，结果如下：

RT：<font color='red'>9ms</font>

TP95：<font color='red'>11ms</font>

TP99：<font color='red'>14ms</font>
