---
title: "FreeRTOS的更偏OS的特性以及与POSIX/Linux的衔接 - 绿帽子玩家"
tags:
  - "计算机"
categories:
  - "博客园"
date: "2026-12-06 19:55:00"
updated: "2026-12-19 23:22:00"
cnblogs_url: "https://www.cnblogs.com/greenpia/p/23673883"
cnblogs_full: true
cnblogs_source_hash: "61e68814cb2f2c2915aa0393e7436c6e07ce976b5d016fccce6c38aea019ef7b"
cnblogs_content_hash: "b8a398fb83ef19f3abd32f8718bdc99416cd3eb130e1168bc85750a017b812be"
---

信号量，锁，线程，消息队列，mailbox，软件定时器 啥啥的 感谢咲夜学长的博客，基本上可以让我将RTOS的概念与Linux的对照，为了不打扰他这里就不贴链接了 呃呃呃计算机。。。 先是调度器。。。 Linux: CFS, 采用完全公平调度（如 Linux CFS），动态调整优先级，防止线程饥饿，保证所有任务都能推进，但不保证绝对响应时间。 调度器调度TCB底层为红黑树，排队依据为vruntime: 和实际占用cpu时间，线程优先级(nice值)有关 与我们相关的。。。 nice renice chrt # 666 top htop # 上面两个相当于JLink ? #include...
<!-- more -->

<p>信号量，锁，线程，消息队列，mailbox，软件定时器 啥啥的</p>
<p>感谢咲夜学长的博客，基本上可以让我将RTOS的概念与Linux的对照，为了不打扰他这里就不贴链接了<br>
<s>呃呃呃计算机。。。</s></p>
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
<hr>
<p>FreeRTOS:</p>
<pre><code class="language-c">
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
依赖于 &lt;semaphore.h&gt; or 原生的 &lt;mqueue.h&gt;<br>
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
<blockquote>
<h2 id="编辑中20261218">编辑中20261218</h2>
</blockquote>
