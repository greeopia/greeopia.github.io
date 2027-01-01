---
title: "FreeRTOS的更偏OS的特性以及与POSIX/Linux的衔接 - 绿帽子玩家"
tags:
  - "计算机"
categories:
  - "博客园"
date: "2026-12-06 19:55:00"
updated: "2026-12-31 22:51:00"
cnblogs_url: "https://www.cnblogs.com/greenpia/p/23673883"
cnblogs_full: true
cnblogs_source_hash: "23cc21d8c6f07c5a857dbace4b22e4a3cab20d5f5c2c19332e344398a5863b0f"
cnblogs_content_hash: "7b8004df6d3fba85465b2d3fb77f29975d6c5cfa3803075813c62d64ca2203f2"
---

信号量，锁，线程，消息队列，mailbox，软件定时器 啥啥的 好像还有 mutex (EventGroup 用的少不看) ; Stream Buffer / Message Buffer ; TaskNotify ; 感谢咲夜学长的博客，基本上可以让我将RTOS的概念与Linux的对照，为了不打扰他这里就不贴链接了 呃呃呃计算机。。。 前置：linux中的进程和线程 进程由mmu分配页表而来，资源分配和地址空间隔离的单位 我们std::thread pthread_create() 的是线程 只有 同一可执行文件中的fork() / 不同可执行程序间 会有多进程...
<!-- more -->

<p>信号量，锁，线程，消息队列，mailbox，软件定时器 啥啥的<br>
好像还有 mutex (EventGroup 用的少不看) ; Stream Buffer / Message Buffer ; TaskNotify ;</p>
<p>感谢咲夜学长的博客，基本上可以让我将RTOS的概念与Linux的对照，为了不打扰他这里就不贴链接了<br>
<s>呃呃呃计算机。。。</s></p>
<blockquote>
<p>前置：linux中的进程和线程<br>
进程由mmu分配页表而来，资源分配和地址空间隔离的单位<br>
我们std::thread pthread_create() 的是线程<br>
只有 同一可执行文件中的fork() / 不同可执行程序间 会有多进程<br>
（可以说RTOS的任务切换是同一进程的多线程操作）<br>
注意 .data .bss .heap .stack .text .rodata<br>
同页表（同进程间的线程通信）: std::mutex std::conditional_variable std::atomic<typename t=""> std::counting_semaphore/std::binary_semaphore<br>
不同进程间的通信 : 见 <a href="https://www.cnblogs.com/huansky/p/13170125.html" target="_blank">https://www.cnblogs.com/huansky/p/13170125.html</a> &amp;&amp; <a href="https://www.runoob.com/knowledge/operating-systems-fundamentals/interprocess-communication.html" target="_blank" rel="noopener nofollow">https://www.runoob.com/knowledge/operating-systems-fundamentals/interprocess-communication.html</a></typename></p>
</blockquote>
<blockquote>
<h2 id="一进程级-api管地址空间组配额进程级调度与内存">一、进程级 API（管地址空间、组配额、进程级调度与内存）</h2>
<table>
<thead>
<tr>
<th style="text-align: left">类别</th>
<th style="text-align: left">常见 API / 入口</th>
<th style="text-align: left">简要讲解</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left">创建 / 替换 / 退出</td>
<td style="text-align: left"><code>fork()</code>、<code>execve()</code>、<code>waitpid()</code>、<code>_exit()</code></td>
<td style="text-align: left">复制出新进程或替换映像；属于多进程边界，不在单进程多线程原语内。</td>
</tr>
<tr>
<td style="text-align: left">进程级优先级</td>
<td style="text-align: left"><code>setpriority(PRIO_PROCESS, pid, nice)</code>、<code>getpriority()</code></td>
<td style="text-align: left">按进程维度改 <code>nice</code> 值（传 <code>0</code> 表示当前进程）；和 CFS <code>vruntime</code> 挂钩。</td>
</tr>
<tr>
<td style="text-align: left">进程级调度策略</td>
<td style="text-align: left"><code>sched_setscheduler(pid, policy, &amp;param)</code></td>
<td style="text-align: left">设 <code>SCHED_OTHER</code> / <code>SCHED_FIFO</code> / <code>SCHED_RR</code> 等；需要相应权限（如 <code>CAP_SYS_NICE</code>）。</td>
</tr>
<tr>
<td style="text-align: left">地址空间 / 锁内存</td>
<td style="text-align: left"><code>mlockall(MCL_CURRENT | MCL_FUTURE)</code>、<code>mmap()</code></td>
<td style="text-align: left">锁住整块进程地址空间防缺页（Page Fault），或做映射；注意 <code>RLIMIT_MEMLOCK</code> 上限。</td>
</tr>
<tr>
<td style="text-align: left">资源组 / 带宽限制</td>
<td style="text-align: left">cgroups v2（<code>/sys/fs/cgroup</code>）</td>
<td style="text-align: left">管 CPU 带宽、内存上限与线程模式分组；偏系统/容器级治理，不是同步原语。</td>
</tr>
<tr>
<td style="text-align: left">进程级信号与守护</td>
<td style="text-align: left"><code>sigaction()</code>、<code>/dev/watchdog</code>、<code>systemd</code></td>
<td style="text-align: left">信号默认投递到进程级（需配合线程掩码路由）；看门狗/服务管理器用于防跑飞与拉起。</td>
</tr>
</tbody>
</table>
<h2 id="二线程级-api管执行流栈属性亲和性局部同步">二、线程级 API（管执行流、栈/属性、亲和性、局部同步）</h2>
<h3 id="1-c-stdthread--stdthis_thread偏-raii-外壳">1. C++ <code>std::thread</code> / <code>std::this_thread</code>（偏 RAII 外壳）</h3>
<ul>
<li><code>std::thread(f, args...)</code>：类型擦除后启动线程，析构若仍 <code>joinable()</code> 会触发 <code>std::terminate()</code>。</li>
<li><code>join()</code> / <code>detach()</code>：显式回收或分离生命周期；移动构造/赋值转移所有权。</li>
<li><code>native_handle()</code>：掏出底层原生句柄（Linux 下通常对应 <code>pthread_t</code>），用来补齐标准库没暴露的策略配置。</li>
<li><code>std::this_thread::get_id()</code> / <code>yield()</code> / <code>sleep_for()</code> / <code>sleep_until()</code>：当前线程查 ID、让出时间片、相对/绝对休眠。</li>
</ul>
<h3 id="2-posix-pthread_偏显式控制与-rt-衔接">2. POSIX <code>pthread_*</code>（偏显式控制与 RT 衔接）</h3>
<ul>
<li><code>pthread_create(&amp;tid, &amp;attr, fn, arg)</code>：创建线程；线程属性继承（<code>PTHREAD_INHERIT_SCHED</code> vs <code>PTHREAD_EXPLICIT_SCHED</code>）在创建前定好最稳。</li>
<li><code>pthread_attr_setstacksize()</code> / <code>pthread_attr_setstack()</code>：控栈大小或自定义栈内存，对应 RTOS 建任务时的 <code>uxStackDepth</code> / 静态栈。</li>
<li><code>pthread_setschedparam()</code> / <code>pthread_setschedprio()</code>：改指定线程的调度策略与优先级，最接近 RTOS 手动调任务优先级。</li>
<li><code>pthread_setaffinity_np()</code> / <code>pthread_getaffinity_np()</code>：把线程钉在指定 CPU 核上（<code>cpu_set_t</code>），减少跨核迁移与 cache 抖动。</li>
<li><code>pthread_setname_np()</code>：给线程起名字，方便 <code>top -H</code>、<code>htop</code> 线程视图或调试器定位。</li>
<li><code>pthread_sigmask()</code> / <code>sigwait()</code>：线程级屏蔽/同步等待信号，避免异步信号处理器里乱调非异步信号安全函数。</li>
</ul>
</blockquote>
<p>这篇文章暂且只涉及单进程</p>
<p>先是调度器。。。</p>
<h2 id="linux">Linux:</h2>
<p>CFS, 采用完全公平调度（如 Linux CFS），动态调整优先级，防止线程饥饿，保证所有任务都能推进，但不保证绝对响应时间。<br>
调度器调度TCB底层为红黑树，排队依据为vruntime: 和实际占用cpu时间，线程优先级(nice值)有关</p>
<p>与我们相关的。。。</p>
<pre><code class="language-bash">nice
renice

chrt # 666

top
htop
# 上面两个相当于JLink ?
</code></pre>
<pre><code class="language-cpp">#include &lt;sys/resource.h&gt;
// 将当前进程 (0) 的 nice 值设为 -5
setpriority(PRIO_PROCESS, 0, -5);

</code></pre>
<h3 id="vruntime">vruntime</h3>
<hr>
<p>&amp;&amp; Cgroup: RT组调度，任务占cpu时限限制(CPU 带宽限制)，/sys/fs/cgroup （其实就是对于线程占用cpu时间管理器）</p>
<p>还有 /dev/watchdog -&gt; IWDG (或者借助Daemon, systemd来看程序是否跑飞)</p>
<pre><code class="language-cpp">// C
#include &lt;pthread.h&gt;

int pthread_create(pthread_t *thread, // 强制要求的线程句柄
                   const pthread_attr_t *attr, // 反正是一些打包的配置吧
                   void *(*start_routine)(void *), // 线程入口函数
                   void *arg); // 线程入口函数的参数

typedef struct {
  int detachstate;    // 线程的分离状态
  int schedpolicy;  // 线程调度策略
  struct sched_param schedparam;  // 线程的调度参数
  int inheritsched;   // 线程的继承性
  int scope;         // 线程的作用域
  size_t guardsize; // 线程栈末尾的警戒缓冲区大小
  int stackaddr_set;
  void* stackaddr;      // 线程栈的位置
  size_t stacksize;       // 线程栈的大小
}pthread_attr_t;
// 谢谢 https://www.cnblogs.com/baiduboy/p/6037677.html
#include &lt;sched.h&gt;

struct sched_param 
{ 
    int32_t  sched_priority; 
    int32_t  sched_curpriority; 
    union 
    { 
        int32_t  reserved[8]; 
        struct 
        {    
            int32_t  __ss_low_priority;  
            int32_t  __ss_max_repl;  
            struct timespec     __ss_repl_period;   
            struct timespec     __ss_init_budget;   
        }           __ss;   
    }           __ss_un;    
}

#define sched_ss_low_priority   __ss_un.__ss.__ss_low_priority
#define sched_ss_max_repl       __ss_un.__ss.__ss_max_repl
#define sched_ss_repl_period    __ss_un.__ss.__ss_repl_period
#define sched_ss_init_budget    __ss_un.__ss.__ss_init_budget

// C++
// Linux环境下，C++的std::thread库底层是对pthread的封装
#include &lt;thread&gt;

template&lt;typename _Callable, typename... _Args, typename = _Require&lt;__not_same&lt;_Callable&gt;&gt;&gt;
explicit thread(_Callable&amp;&amp; __f, _Args&amp;&amp;... __args)
// __f: 任意可调用对象，支持普通函数、Lambda 表达式、函数对象（仿函数）以及类的成员函数指针
// _Args&amp;&amp;... __args: 传递给 f 的可变参数列表，可以来std::ref() std::cref()
</code></pre>
<p>我已放在了<a href="https://github.com/greeopia/pi4b-practise/blob/main/learning%2FlearnThread.cpp" target="_blank" rel="noopener nofollow">github</a><br>
std::unique_lock -&gt; 更灵活的std::lock_guard</p>
<h2 id="rtos">RTOS:</h2>
<p>当然是手给优先级的了（）调度器调度TCB底层为双向链表+bitmap(什么优先级位图)，<a href="https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/89592801dd8b73329a7583719b7e3567b50910e5/tasks.c" target="_blank" rel="noopener nofollow">源码</a></p>
<pre><code class="language-c">// Tasks
 BaseType_t xTaskCreate( TaskFunction_t pvTaskCode,
                         const char * const pcName,
                         const configSTACK_DEPTH_TYPE uxStackDepth,
                         void *pvParameters,
                         UBaseType_t uxPriority,
                         TaskHandle_t *pxCreatedTask
                       );
// TaskFunction_t pvTaskCode, void *pvParameters, TaskHandle_t *pxCreatedTask
// 任务函数签名固定为 void(void *) 传 pvParameters
// 然后是uxStackDepth uxPriority, stack大小和优先级
// pxCreatedTask 传控制线程的标志符
</code></pre>
<p><a href="https://zhuanlan.zhihu.com/p/601893971" target="_blank" rel="noopener nofollow">https://zhuanlan.zhihu.com/p/601893971</a> 哇这个看不懂哇，只是想搜RTOS的join和detach的</p>
<p>eee...<br>
docker的命名卷和挂载卷。。。可移植性和方便（直接指定mount目录）的冲突</p>
<h3 id="线程延时">线程延时：</h3>
<hr>
<p>Linux:</p>
<pre><code class="language-cpp">std::this_thread::sleep_for(std::chrono::seconds(1)); std::this_thread::sleep_for(std::chrono::milliseconds(1)); std::this_thread::sleep_for(std::chrono::microseconds(1));
</code></pre>
<p>FreeRTOS(CMSIS):</p>
<pre><code class="language-c">osDelay(1); vTaskDelay(pdMS_TO_TICKS(1000));
BaseType_t xTaskDelayUntil( TickType_t *pxPreviousWakeTime,
                            const TickType_t xTimeIncrement );

xTaskGetTickCount()
xTaskGetTickCountFromISR()

</code></pre>
<h3 id="信号量">信号量:</h3>
<hr>
<p>Linux:<br>
(当然就没有任务和中断之间的了)<br>
感谢学长开源<br>
<s>不贴嘿嘿</s></p>
<p>FreeRTOS:<br>
<a href="https://greeopia.github.io/20261112/2026-11-12-23627253-FreeRTOS-2-%E7%BB%BF%E5%B8%BD%E5%AD%90%E7%8E%A9%E5%AE%B6/" target="_blank" rel="noopener nofollow">引用一下</a><br>
不过注意一下如果是按键的话使用了RTOS这样的任务的方式就不要再使用EXTI了<br>
xSemaphoreTake( xSemaphore, xBlockTime )</p>
<p>在中断中:</p>
<pre><code class="language-c">void vExampleISR( void ) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    // 1. 在中断中释放信号量，唤醒等待的任务
    xSemaphoreGiveFromISR( xBinarySemaphore1, &amp;xHigherPriorityTaskWoken ); // 多了一种抢占的来源是吧（），可以从某个任务中触发的的中断之后跳到另一个任务
    xSemaphoreGiveFromISR( xBinarySemaphore2, &amp;xHigherPriorityTaskWoken );
    
    // 2. 如果唤醒了更高优先级的任务，请求在中断退出时立即进行上下文切换
    portYIELD_FROM_ISR( xHigherPriorityTaskWoken );
}

// 如果有涉及到了按键消抖

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
  static uint32_t debounceTime = 0;
  uint32_t now = HAL_GetTick();
  if((GPIO_Pin == GPIO_PIN_9) &amp;&amp; (now - debounceTime &gt; 10)) {
    xSemaphoreGive(xBuzzerSemphr);|
    debounceTime = now;
}
// 注意中断优先级和任务优先级
// 这里也有不可抢占（）

</code></pre>
<p>如果是二进制信号量 + dma的组合...<br>
嗯。。对于我想要做的树莓派的视频传输部分来说，这一个是有用的，不过我可能并不怎么需要了解？<br>
说是这种组合可以用消息队列来代替<br>
<s>HAL库的dma还是太简单了</s><br>
这样用dma还是很简单，任务函数里面DMA发送后等取信号就好</p>
<p>计数信号量：</p>
<pre><code class="language-c">xSemaphoreCreateCounting( uxMaxCount, uxInitialCount )  // 计数信号量
uxSemaphoreGetCount( xSemaphore ) // 计数信号量
uxSemaphoreGetCountFromISR( xSemaphore ) // 计数信号量

xSemaphoreGive( xSemaphore )    
xSemaphoreGiveFromISR( xSemaphore, pxHigherPriorityTaskWoken ) 
</code></pre>
<p><img src="/images/cnblogs/23673883-3818850-20261203023323732-860113148-9b22cdd84c.png" alt="image" loading="lazy" class="lazyload"><br>
？！强强！？</p>
<h3 id="软件定时器其实要说这对于模拟很多东西很友好的-非常重要">软件定时器：(其实要说这对于模拟很多东西很友好的, 非常重要)</h3>
<h2 id="但其实没什么好说的">但其实没什么好说的</h2>
<p>FreeRTOS:</p>
<pre><code class="language-c">// typedef void (*TimerCallbackFunction_t)(TimerHandle_t xTimer);
TimerHandle_t Timer = xTimerCreate("Timer",
                                  pdMS_TO_TICKS(100),/* 定时器周期 100ms */
                                  pdTRUE,/* 周期模式 */
                                  1,/* 为每个计时器分配一个索引的唯一ID */
                                  (TimerCallbackFunction_t)Timer_cb); 
if (Timer != NULL) {
    xTimerStart(Timer, 0);
}
</code></pre>
<p>Linux:</p>
<h3 id="消息队列--mailbox">消息队列 &amp;&amp; mailbox</h3>
<hr>
<p>这个会很常用吧</p>
<p>FreeRTOS:</p>
<pre><code class="language-c">/*
 * Definition of the queue used by the scheduler.
 * Items are queued by copy, not reference.  
 */
typedef struct QueueDefinition 
{
    int8_t * pcHead;          
    int8_t * pcWriteTo;       

    union
    {
        QueuePointers_t xQueue;    
        SemaphoreData_t xSemaphore; 
    } u;

    List_t xTasksWaitingToSend;            
    List_t xTasksWaitingToReceive;        

    volatile UBaseType_t uxMessagesWaiting; 
    UBaseType_t uxLength;                   
    UBaseType_t uxItemSize;                

    volatile int8_t cRxLock;               
    volatile int8_t cTxLock;                

    #if ( ( configSUPPORT_STATIC_ALLOCATION == 1 ) &amp;&amp; ( configSUPPORT_DYNAMIC_ALLOCATION == 1 ) )
        uint8_t ucStaticallyAllocated; 
    #endif

    #if ( configUSE_QUEUE_SETS == 1 )
        struct QueueDefinition * pxQueueSetContainer;
    #endif

    #if ( configUSE_TRACE_FACILITY == 1 )
        UBaseType_t uxQueueNumber;
        uint8_t ucQueueType;
    #endif
} xQUEUE;

typedef xQUEUE Queue_t;

</code></pre>
<p>emm 我也不知道为什么 Queue_t 要设为static... Queue_t 可以算是一个基础设施了</p>
<pre><code class="language-c">/*
 * Definition of the only type of object that a list can contain.
 */
struct xLIST;
struct xLIST_ITEM
{         
    configLIST_VOLATILE TickType_t xItemValue;         
    struct xLIST_ITEM * configLIST_VOLATILE pxNext;   
    struct xLIST_ITEM * configLIST_VOLATILE pxPrevious;
    void * pvOwner;                                
    struct xLIST * configLIST_VOLATILE pxContainer;           
};
typedef struct xLIST_ITEM ListItem_t;

#if ( configUSE_MINI_LIST_ITEM == 1 )
    struct xMINI_LIST_ITEM
    {
        configLIST_VOLATILE TickType_t xItemValue;
        struct xLIST_ITEM * configLIST_VOLATILE pxNext;
        struct xLIST_ITEM * configLIST_VOLATILE pxPrevious;
    };
    typedef struct xMINI_LIST_ITEM MiniListItem_t;
#else
    typedef struct xLIST_ITEM      MiniListItem_t;
#endif

/*
 * Definition of the type of queue used by the scheduler.
 */
typedef struct xLIST
{     
    configLIST_VOLATILE UBaseType_t uxNumberOfItems;
    ListItem_t * configLIST_VOLATILE pxIndex; 
    MiniListItem_t xListEnd;                    
} List_t;

</code></pre>
<p>Linux:<br>
依赖于 &lt;semaphore.h&gt;<br>
只要涉及到dma就很恶心啊。。。什么dma CB(链表) 和 mailbox 打配合<br>
前面stm32标准库里只usart+dma发送的函数就能搞死我。。。iic spi等事务性uart的dma更是不敢想；什么USART_IT_IDLE USART_IT_TC DMA_IT_HT DMA_IT_TC 变着法子来搞我</p>
<blockquote>
<p>不定长发送：DMA_TC USART_TC<br>
不定长接收：USART_IDLE DMA_HT DMA_TC<br>
/dev/vcio /dev/gpiochipX /dev/mem</p>
</blockquote>
<p>/dev/* : open -&gt; ioctl -&gt; mmap :read/write<br>
can 视作 socket ，要用再看</p>
<blockquote>
<p>我可以在只有两路pwm的情况下产生18对pwm波.jpeg</p>
</blockquote>
<p>epoll -&gt; timerfd eventfd signalfd pidfd pipe2/FIFO mqd_t io_uring</p>
<blockquote>
<h2 id="编辑中20261227">编辑中20261227</h2>
</blockquote>
