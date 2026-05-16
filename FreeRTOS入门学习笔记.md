# FreeRTOS入门学习笔记

## 一、 基础知识介绍

###  1、什么是任务调度器

答：任务调度器就是使用相关的调度算法来决定当前需要执行的哪个任务。

### 2、FreeRTOS的任务调度方式

答：FreeRTOS一共支持三种任务调度方式：

- **抢占式调度** ：主要是==针对优先级不同的任务==，每一个任务都有一个任务优先级，优先级高的任务可以抢占低优先级的任务的CPU使用权。
- **时间片调度** ：主要==针对相同优先级的任务==，当多个任务的优先级相同时，任务调度器会在每个时钟节拍到来的时候切换任务。
- 协程式调度（少用） ：其实就是轮询，当前执行任务将会一直运行，同时高优先级的任务不会抢占低优先级任务。FreeRTOS现在虽然还在支持，但官方已经明确表示不再更新协程式调度。



###  3、什么是时间片

答：**同等优先级任务**轮流享有相同的CPU时间(可设置)，叫做时间片，在FreeRTOS中，**一个时间片等于SysTick中断周期**。

（可以通过配置systick的中断周期决定每个任务的运行时间）



##  二、任务状态

### 1、FreeRTOS的任务状态

答：FreeRTOS中任务存在4种状态：

- **运行态** ：正在执行的任务，该任务就处于运行状态(注意：在STM32中，同一时间仅一个任务处于运行态)。
- **就绪态** ：如果该任务已经能够被执行，但当前还未被执行，那么该任务处于就绪态。
- **阻塞态** ：如果一个任务因为延时或者等待外部事件发生，那么这个任务就处于阻塞态。
- **挂起态** ：类似于暂停，调用函数vTaskSuspend()进入挂起态，需要调用解挂函数vTaskResume()才可以进入就绪态。



### 2、任务状态列表

答：任务的四种状态中，除了运行态，其他三种任务状态的任务都有其对应的任务状态列表。

<span style="color:#ff0000 !important;">（注意：运行态是没有任务状态列表的）</span>

| 列表名称 (变量名)              | 类型     | 数量                          | 作用                                                         |
| :----------------------------- | :------- | :---------------------------- | :----------------------------------------------------------- |
| **`pxReadyTasksLists`**        | **数组** | **`configMAX_PRIORITIES`** 个 | **==就绪列表==**。这是最重要的列表，按优先级分组。比如你有 32 个优先级，这里就有 32 个链表。 |
| **`xDelayedTaskList1`**        | 链表     | 1 个                          | **==延时列表1==**。存放正在延时的任务（按唤醒时间排序）。    |
| **`xDelayedTaskList2`**        | 链表     | 1 个                          | **==延时列表2==**。用于处理系统时钟溢出（双缓冲机制）。      |
| **`xPendingReadyList`**        | 链表     | 1 个                          | **==挂起就绪列表==**。存放“调度器挂起期间”变为就绪的任务，等调度器恢复后再移入就绪列表。 |
| **`xSuspendedTaskList`**       | 链表     | 1 个                          | **==挂起列表==**。存放被显式调用 `vTaskSuspend` 暂停的任务。 |
| **`xTasksWaitingTermination`** | 链表     | 1 个                          | **==等待删除列表==**。存放已被删除但内存尚未由空闲任务回收的任务（仅在开启任务删除功能时存在）。 |



## 三、FreeRTOS文件讲解

### 1、文件结构讲解

![image-20260423151228081](FreeRTOS入门学习笔记.assets/image-20260423151228081.png)

![image-20260423151444231](FreeRTOS入门学习笔记.assets/image-20260423151444231.png)

------

### 2、Source文件夹讲解（重要）

![image-20260423153255724](FreeRTOS入门学习笔记.assets/image-20260423153255724.png)



![image-20260423153316803](FreeRTOS入门学习笔记.assets/image-20260423153316803.png)

### 3、Demo文件夹讲解（了解）

里面都是一些不同芯片对应的不同FreeROTS的例程，可以用来参考





## 四、FreeRTOS移植

------

### 1、准备FreeRTOS源码

以下文件都是新建在**FreeRTOS文件夹**中的

![image-20260423155758571](FreeRTOS入门学习笔记.assets/image-20260423155758571.png)

<span style="color:#ff0000 !important;">注意事项：在官方的源码中是没有FreeRTOSConfig.h的源码的</span>❗❗❗

`FreeRTOSConfig.h`获取方法：

- 根据当前的芯片型号，去对应的demo中去复制。
- 自己手写。。。
- **用以前配置过的，然后移动到include文件夹中**





### 2、工程文件中添加源码

在**Middlewares文件夹**中添加上面得到的FreeRTOS文件夹。

![image-20260423160111981](FreeRTOS入门学习笔记.assets/image-20260423160111981.png)

### 3、调整FreeRTOS源码文件结构

![image-20260423160310741](FreeRTOS入门学习笔记.assets/image-20260423160310741.png)



==下面讲解portable文件夹，会对他进行裁剪==

![image-20260423160708489](FreeRTOS入门学习笔记.assets/image-20260423160708489.png)



其中选择**RVDS**中的**ARM_CM4F**是需要根据**当前芯片的型号**决定的，如下图

![image-20260423160851712](FreeRTOS入门学习笔记.assets/image-20260423160851712.png)





### 4、keil中添加分组

如下图所示进行分组，其中关注<span style="color:#ff0000 !important;">port分组</span>。

这里我们使用==heap_4.c==和上面说的**RVDS**中的**ARM_CM4F**的==port.c==

![image-20260423160959640](FreeRTOS入门学习笔记.assets/image-20260423160959640.png)





### 5、keil中添加路径

一共添加4个路径。

![image-20260423161724041](FreeRTOS入门学习笔记.assets/image-20260423161724041.png)







### 6、修改stm32f4xx_it.c文件

#### 具体做法

- 注释掉**PendSV_Handler**和**SVC_Handler**函数

```c
//void PendSV_Handler(void)
//{
//}

//void SVC_Handler(void)
//{
//}
```



- 重新实现**SysTick_Handler**函数

```c
#include "FreeRTOS.h"
#include "task.h"

extern void xPortSysTickHandler(void);

void SysTick_Handler(void)
{
	HAL_IncTick();//这个函数是HAL库的时基函数，标准库不需要
    /* OS 开始跑了,才执行正常的调度处理 */
    if (xTaskGetSchedulerState() != taskSCHEDULER_NOT_STARTED)
    {
		xPortSysTickHandler();
    }
}
```

------

<span style="color:#ff0000 !important;">注意：如果STM32的型号不同，这三个函数在的位置会不一样，请参考下图</span>

![image-20260423210257589](FreeRTOS入门学习笔记.assets/image-20260423210257589.png)



#### 为什么这样做

- **SVC_Handler (超级用户调用)**
  - **作用**：它的核心任务是**启动第一个任务**。当你调用 `vTaskStartScheduler()` 时，FreeRTOS 会通过汇编代码触发一个 SVC 异常，然后进入这个中断。在这里，FreeRTOS 会恢复第一个任务的上下文（寄存器、堆栈等），让 CPU 正式开始跑任务。这个过程涉及到大量的汇编操作，FreeRTOS 的移植层（`port.c` 或 `portasm.s`）已经为你写好了。
- **PendSV_Handler (可挂起的系统调用)**
  - **作用**：它的核心任务是**执行任务切换**。这是 FreeRTOS 的心脏。当高优先级任务就绪，或者当前任务延时结束时，FreeRTOS 会“挂起”一个 PendSV 请求。CPU 会在合适的时机（通常是中断返回前）进入 PendSV 中断，在这里保存当前任务的“现场”（所有寄存器值），并恢复下一个任务的“现场”。这个过程同样极其复杂，完全由 FreeRTOS 的汇编代码接管。

总结：

- ==PendSV_Handler 和 SVC_Handler 已经被FreeRTOS实现了，因此需要注释掉，防止重定义。==
- ==而SysTick_Handler需要自己手动实现，并顺便加上HAL库的时基函数。==









### 7、修改FreeRTOSConfig.h文件

- **将下列配置项置0**

```c
#define configUSE_IDLE_HOOK				0	//空闲任务钩子
#define configUSE_TICK_HOOK				0	//系统心跳钩子
#define configCHECK_FOR_STACK_OVERFLOW	0	//堆栈溢出检测钩子
#define configUSE_MALLOC_FAILED_HOOK	0	//内存分配失败钩子
```

<span style="color:#ff0000 !important;">原因：这些一旦定义了就需要自己手动实现钩子函数，暂时未用到。</span>



- **修改__NVIC_PRIO_BITS**（在STM32F407xx_H文件）

```c
#define __NVIC_PRIO_BITS          4U       /*!< STM32F4XX uses 4 Bits for the Priority Levels */
//将上面代码改为下面的
#define __NVIC_PRIO_BITS          4U       /*!< STM32F4XX uses 4 Bits for the Priority Levels */
```

```c
#ifdef __NVIC_PRIO_BITS
	/* __BVIC_PRIO_BITS will be specified when CMSIS is being used. */
	#define configPRIO_BITS       		__NVIC_PRIO_BITS
#else
	#define configPRIO_BITS       		4        /* 15 priority levels */
#endif
```



- **修改条件编译 #ifdef \__ICCARM__**

```C
#ifdef __ICCARM__
    #include <stdint.h>
    extern uint32_t SystemCoreClock;
#endif

//上面修改为下面代码

#include "stm32f407xx.h"

/* Ensure stdint is only used by the compiler, and not the assembler. */
#if defined (__ICCARM__)||defined (__CC_ARM)||defined (__GNUC__)
	#include <stdint.h>
	extern uint32_t SystemCoreClock;
#endif
```











### 8、修改delay.c文件

- 修改delay_init函数
- 修改delay_us函数
- 修改delay_ms函数
- 修改HAL_Delay函数

```c
/**
 * @brief     初始化延迟函数
 * @param     sysclk: 系统时钟频率, 即CPU频率(rcc_c_ck), 168MHz
 * @retval    无
 */  
void delay_init(uint16_t sysclk)
{
	#if SYS_SUPPORT_OS
	 uint32_t reload;
	#endif
	 HAL_SYSTICK_CLKSourceConfig(SYSTICK_CLKSOURCE_HCLK);
	 g_fac_us = sysclk;
	 
	#if SYS_SUPPORT_OS
	 reload = sysclk;
	 /* 使用 configTICK_RATE_HZ 计算重装载值
	 * configTICK_RATE_HZ 在 FreeRTOSConfig.h 中定义
	 */
	 reload *= 1000000 / configTICK_RATE_HZ;
	 /* 删除不用的 g_fac_ms 相关代码 */
	 SysTick->CTRL |= SysTick_CTRL_TICKINT_Msk;
	 SysTick->LOAD = reload;
	 SysTick->CTRL |= SysTick_CTRL_ENABLE_Msk;
	#endif 
}


/**
 * @brief     延时nus
 * @note      无论是否使用OS, 都是用时钟摘取法来做us延时
 * @param     nus: 要延时的us数
 * @note      nus取值范围: 0 ~ (2^32 / fac_us) (fac_us一般等于系统主频, 自行套入计算)
 * @retval    无
 */
void delay_us(uint32_t nus)
{
	 uint32_t ticks;
	 uint32_t told, tnow, tcnt = 0;
	 uint32_t reload = SysTick->LOAD;
	 /* 删除适用于 μC/OS 用于锁定任务调度器的自定义函数 */
	 ticks = nus * g_fac_us;
	 told = SysTick->VAL;
	 while (1)
	 {
		 tnow = SysTick->VAL;
		 if (tnow != told)
		 {
			 if (tnow < told)
			 {
				tcnt += told - tnow;
			 }
			 else
			 {
				tcnt += reload - tnow + told;
			 }
			 told = tnow;
			 if (tcnt >= ticks)
			 {
				break;
			 }
		 }
	 }
	 /* 删除适用于 μC/OS 用于解锁任务调度器的自定义函数 */
}


/**
 * @brief     延时nms
 * @param     nms: 要延时的ms数 (0< nms <= (2^32 / fac_us / 1000))(fac_us一般等于系统主频, 自行套入计算)
 * @retval    无
 */
void delay_ms(uint16_t nms)
{
	 uint32_t i;
	 
	 for (i=0; i<nms; i++)
	 {
		delay_us(1000);
	 }
}

/**
 * @brief       HAL库内部函数用到的延时
 * @note        HAL库的延时默认用Systick，如果我们没有开Systick的中断会导致调用这个延时后无法退出
 * @param       Delay : 要延时的毫秒数
 * @retval      None
 */
void HAL_Delay(uint32_t Delay)
{
     delay_ms(Delay);
}

```













### 9、修改sys.h文件

- **将SYS_SUPPORT_OS置1**

```c
/**
 * SYS_SUPPORT_OS用于定义系统文件夹是否支持OS
 * 0,不支持OS
 * 1,支持OS
 */
#define SYS_SUPPORT_OS         1
```











## 五、 FreeRTOS系统配置文件详解

------

### 1、FreeRTOSConfig.h配置文件作用

答：对FreeRTOS进行功能配置和裁剪，以及API函数的使能。

### 2、学习途径

1. 官方的在线文档中有详细说的说明：[https://www.freertos.org/a00110.html](https://gitee.com/link?target=https%3A%2F%2Fwww.freertos.org%2Fa00110.html) 。
2. 正点原子《FreeRTOS开发指南》第三章的内容 --- FreeRTOS系统配置。

### 3、配置文件中相关宏的分类

答：相关宏大致可以分为三类。

- **‘INCLUDE’开头** --- 配置FreeRTOS中可选的API函数。
- **’config‘开头** --- 完成FreeRTOS的功能配置和裁剪(如调度方式、使能信号量功能等)。
- **其他配置** --- PendSV宏定义、SVC宏定义。









## 六、 FreeRTOS任务创建和删除

------

### 1、动态任务创建



#### 1.1使用流程【核心】

1. 将FreeRTOSConfig.h文件中宏configSUPPORT_DYNAMIC_ALLOCATION配置为1。
2. 调用xTaskCreate()函数，并传入参数。





#### 1.2函数xTaskCreate()使用

```c
/*********		函数原型		**************/
BaseType_t xTaskCreate(
     TaskFunction_t 				pxTaskCode,		//指向任务函数的指针
     const char * 					const pcName,	//任务名，最大长度为 configMAX_TASK_NAME_LEN
     const configSTACK_DEPTH_TYPE 	usStackDepth,	//任务堆栈大小，单位：字（注意，单位不是字节）
     void * const 					pvParameters,	//传递给任务函数的参数(用户数据)
     UBaseType_t 					uxPriority,		//任务优先级，最大值为(configMAX_PRIORITIES-1)
     TaskHandle_t * const 			pxCreatedTask	//任务句柄，任务成功创建后，会返回任务句柄(即任务控制块TCB)
);




/*********		示例程序		**************/
//函数参数定义
#define TASK1_TASK_PRIO			2
#define TASK1_STK_SIZE			120
void task1_task(void * pvParameters);
TaskHandle_t Task1Task_Handler;		//任务句柄

//创建Task1
xTaskCreate((TaskFunction_t	) task1_task,
            (char*			) "task1_task",
            (uint16_t		) TASK1_STK_SIZE,
            (void * 		) NULL,
            (UBaseType_t	) TASK1_TASK_PRIO,
            (TaskHandle_t*	) &Task1Task_Handler);

//任务函数实现
void task1_task(void * pvParameters)
{
	char task1_num=0;
	
	while(1)
	{
		task1_num++;
		
		LED_Toggle(0);
		printf("task1正在执行\n");
		
		vTaskDelay(1000);
	}
}
```





#### 1.3函数xTaskCreate()解析

内部实现简介：

- **申请两块内存**，一块是该**任务的TCB结构体**，一块是**任务栈的大小**。
- 给TCB结构体(任务控制块)成员**赋初值**
- 添加新任务到**就绪列表**中。





#### 1.4创建任务内部实现（源码解读）



**大致流程图：**

![image-20260426220115934](FreeRTOS入门学习笔记.assets/image-20260426220115934.png)



**任务栈的具体介绍：**

![image-20260426220354807](FreeRTOS入门学习笔记.assets/image-20260426220354807.png)

------



#### 1.5TCB结构体介绍

| 成员名称             | 类型   | 核心作用                         | 你的关注点                  |
| :------------------- | :----- | :------------------------------- | :-------------------------- |
| **`pxTopOfStack`**   | 指针   | **栈顶指针**，指向当前栈顶位置   | **必须掌握** (任务切换核心) |
| **`pxStack`**        | 指针   | **栈底指针**，指向栈内存起始地址 | **必须掌握** (溢出检测用)   |
| **`xStateListItem`** | 列表项 | 用于将任务挂载到就绪、阻塞等列表 | **必须掌握** (调度核心)     |
| **`xEventListItem`** | 列表项 | 用于将任务挂载到事件等待列表     | **必须掌握** (通信核心)     |
| **`uxPriority`**     | 变量   | 当前优先级                       | 决定谁能抢到 CPU            |
| **`pcTaskName`**     | 数组   | 任务名称                         | 调试时看名字                |

![image-20260426220253530](FreeRTOS入门学习笔记.assets/image-20260426220253530.png)

注意：==TCB结构体 = 任务句柄==

------







### 2、任务删除



#### 2.1函数vTaskDelete()使用

```c
/*************		函数原型		**************/
void vTaskDelete(TaskHandle_t xTaskToDelete);

/*************		使用方法		**************/
vTaskDelete(StartTask_Handler);		//传入任务句柄（TCB结构体）
```

注意：

1. 当**传入的参数为NULL**，则代表**删除任务自身**(当前正在运行的任务)。
2. 空闲任务会负责释放被删除任务中由系统分配的内存，但是由用户在任务删除前申请的内存空间，必须用户在任务被删除前提前释放，否则将会导致内存泄漏。



#### 2.2函数vTaskDelete()解析

内部实现：

- **将传入的任务句柄从以下列表中移除**
  - 就绪任务列表
  - 阻塞任务列表
  - 挂起任务列表
  - 事件列表
- **判断所需要删除的任务**
  - 删除任务自身，需要先添加到等待删除列表，内存释放将在空闲任务执行。
  - 删除其他任务，释放内存，任务数量。
- **更新下个任务的阻塞时间 **
  - 以防止被删除的任务就是下一个阻塞超时的任务。







### 3、静态任务创建



#### 3.1使用流程【核心】

1. 将FreeRTOSConfig.h文件中宏**configSUPPORT_STATIC_ALLOCATION**配置为1。
2. 定义**空闲任务**&**定时器任务**的**任务堆栈**以及**TCB**。
3. 实现两个接口函数(vAppLicationGetldleTaskMemory() 空闲任务接口函数和vApplicationGetTimerTaskMemory()定时器任务接口函数)。
4. 调用xTaskCreateStatic()创建任务。





#### 3.2函数xTaskCreateStatic()使用

```c
/*********		函数原型		**************/
TaskHandle_t xTaskCreateStatic(
             TaskFunction_t 		pxTaskCode,
             const char *			const pcName,
             const uint32_t 		ulStackDepth,
             void * const 			pvParameters,
             UBaseType_t 			uxPriority,
             StackType_t * const 	puxStackBuffer,
             StaticTask_t * const 	pxTaskBuffer);

/*********		示例程序		**************/
#define TASK1_TASK_PRIO			2
#define TASK1_STK_SIZE			120
void task1_task(void * pvParameters);
TaskHandle_t Task1Task_Handler;					//任务句柄	 
StackType_t Task1TaskStack[TASK1_STK_SIZE]; 	//任务堆栈数组
StaticTask_t Task1TaskTCB;						//TCB结构体

Task1Task_Handler = xTaskCreateStatic(
					 (TaskFunction_t )	task1_task, 
					 (const char* )		"task1", 
					 (uint32_t )		TASK1_STK_SIZE, 
					 (void* )			NULL, 
					 (UBaseType_t )		TASK1_TASK_PRIO, 
					 (StackType_t* )	Task1TaskStack, /* 任务堆栈（数组） */
					 (StaticTask_t* )	&Task1TaskTCB); /* 任务控制块（结构体指针） */
```



### 4、总结

#### 4.1创建任务思路【核心】

一共有两种方式：

- 创建一个起始任务，并且**开启任务调度**（这样才能让起始任务运行），然后在起始任务中将所有用到的任务都创建好，完成创建后，删除起始任务。
- 直接在main函数中创建所有任务，然后**开启任务调度**。





#### 4.2动态创建任务例程

```c
#include "demo.h"
#include "FreeRTOS.h"
#include "task.h"
#include "BSP/LED/led.h"
#include "BSP/key/key.h"
#include "stdio.h"

#define START_TASK_PRIO			1
#define START_STK_SIZE			120
void start_task(void * pvParameters);  //任务函数
TaskHandle_t StartTask_Handler;		//任务句柄	 
 
 
#define TASK1_TASK_PRIO			2
#define TASK1_STK_SIZE			120
void task1_task(void * pvParameters);
TaskHandle_t Task1Task_Handler;		//任务句柄	 
 
#define TASK2_TASK_PRIO			3
#define TASK2_STK_SIZE			120 
void task2_task(void * pvParameters);
TaskHandle_t Task2Task_Handler;		//任务句柄	

void freertos_demo(void)
{
	xTaskCreate((TaskFunction_t	) start_task,
				(char*			) "start_task",
				(uint16_t		) START_STK_SIZE,
				(void * 		) NULL,
				(UBaseType_t	) START_TASK_PRIO,
				(TaskHandle_t*	) &StartTask_Handler);
    vTaskStartScheduler();          //开启任务调度
	
}

void start_task(void * pvParameters)
{
	taskENTER_CRITICAL();
	//创建Task1
	xTaskCreate((TaskFunction_t	) task1_task,
				(char*			) "task1_task",
				(uint16_t		) TASK1_STK_SIZE,
				(void * 		) NULL,
				(UBaseType_t	) TASK1_TASK_PRIO,
				(TaskHandle_t*	) &Task1Task_Handler);
				
	//创建Task2
	xTaskCreate((TaskFunction_t	) task2_task,
				(char*			) "task2_task",
				(uint16_t		) TASK2_STK_SIZE,
				(void * 		) NULL,
				(UBaseType_t	) TASK2_TASK_PRIO,
				(TaskHandle_t*	) &Task2Task_Handler);
	taskEXIT_CRITICAL();
	vTaskDelete(StartTask_Handler); //NULL
	
}

void task1_task(void * pvParameters)
{
	char task1_num=0;
	
	while(1)
	{
		task1_num++;
		
		LED_Toggle(0);
		printf("task1正在执行\n");
		
		vTaskDelay(1000);
	}
}
 
void task2_task(void * pvParameters)
{
	char task2_num=0;
	while(1)
	{
		task2_num++;
		printf("task2正在执行----\n");
		LED_Toggle(1);
		if (Key_Get_Event(&Key_A0)) 
		{
			vTaskDelete(Task1Task_Handler);
            vTaskDelete(NULL);
			printf("task1,2正在执行----\n");
        }
		vTaskDelay(100);
	}
}
```







#### 4.3静态创建任务例程

```c
#include "demo.h"
#include "FreeRTOS.h"
#include "task.h"
#include "BSP/LED/led.h"
#include "BSP/key/key.h"
#include "stdio.h"

//定义空闲任务内存
static StaticTask_t IdleTaskTCB;
static StackType_t IdleTaskStack[configMINIMAL_STACK_SIZE];

void vApplicationGetIdleTaskMemory(	StaticTask_t **ppxIdleTaskTCBBuffer,
									StackType_t **ppxIdleTaskStackBuffer,
									uint32_t *pulIdleTaskStackSize)
{
	*ppxIdleTaskTCBBuffer 	= &IdleTaskTCB;
	*ppxIdleTaskStackBuffer = IdleTaskStack;
	*pulIdleTaskStackSize 	= configMINIMAL_STACK_SIZE;
}


//定义软件定时器内存
static StaticTask_t TimerTaskTCB;
static StackType_t TimerTaskStack[configTIMER_TASK_STACK_DEPTH];
void vApplicationGetTimerTaskMemory(StaticTask_t **ppxTimerTaskTCBBuffer,
									StackType_t **ppxTimerTaskStackBuffer,
									uint32_t *pulTimerTaskStackSize)
{
	*ppxTimerTaskTCBBuffer 		= &TimerTaskTCB;
	*ppxTimerTaskStackBuffer 	= TimerTaskStack;
	*pulTimerTaskStackSize 		= configTIMER_TASK_STACK_DEPTH;
}


#define START_TASK_PRIO			1
#define START_STK_SIZE			120
void start_task(void * pvParameters);  			//任务函数
TaskHandle_t StartTask_Handler;					//任务句柄	 
StackType_t start_task_stack[START_STK_SIZE]; 	//任务堆栈数组
StaticTask_t start_task_tcb;					//TCB结构体


#define TASK1_TASK_PRIO			2
#define TASK1_STK_SIZE			120
void task1_task(void * pvParameters);
TaskHandle_t Task1Task_Handler;		//任务句柄	 
StackType_t Task1TaskStack[TASK1_STK_SIZE]; 	//任务堆栈数组
StaticTask_t Task1TaskTCB;					//TCB结构体


#define TASK2_TASK_PRIO			3
#define TASK2_STK_SIZE			120 
void task2_task(void * pvParameters);
TaskHandle_t Task2Task_Handler;		//任务句柄	
StackType_t Task2TaskStack[TASK2_STK_SIZE]; 	//任务堆栈数组
StaticTask_t Task2TaskTCB;					//TCB结构体


#define TASK3_TASK_PRIO			3
#define TASK3_STK_SIZE			120 
void task3_task(void * pvParameters);
TaskHandle_t Task3Task_Handler;		//任务句柄
StackType_t Task3TaskStack[TASK3_STK_SIZE]; 	//任务堆栈数组
StaticTask_t Task3TaskTCB;					//TCB结构体

void freertos_demo(void)
{
	Task2Task_Handler = xTaskCreateStatic(
					 (TaskFunction_t)	start_task, 
					 (const char*)		"task1", 
					 (uint32_t)			TASK1_STK_SIZE, 
					 (void*)			NULL, 
					 (UBaseType_t)		TASK1_TASK_PRIO,
					 (StackType_t*)		start_task_stack, /* 任务堆栈（数组） */
					 (StaticTask_t*)	&start_task_tcb); /* 任务控制块（结构体指针） */

	
    vTaskStartScheduler();          //开启任务调度,才会进入start_task中
	
}

void start_task(void * pvParameters)
{
	taskENTER_CRITICAL();
	/* 创建任务 1 */
	Task1Task_Handler = xTaskCreateStatic(
					 (TaskFunction_t )	task1_task, 
					 (const char* )		"task1", 
					 (uint32_t )		TASK1_STK_SIZE, 
					 (void* )			NULL, 
					 (UBaseType_t )		TASK1_TASK_PRIO, 
					 (StackType_t* )	Task1TaskStack, /* 任务堆栈（数组） */
					 (StaticTask_t* )	&Task1TaskTCB); /* 任务控制块（结构体指针） */
	 /* 创建任务 2 */
	 Task2Task_Handler = xTaskCreateStatic(
					 (TaskFunction_t )	task2_task, 
					 (const char* )		"task2", 
					 (uint32_t )		TASK2_STK_SIZE, 
					 (void* )			NULL, 
					 (UBaseType_t )		TASK2_TASK_PRIO, 
					 (StackType_t* )	Task2TaskStack, /* 任务堆栈（数组） */
					 (StaticTask_t* )	&Task2TaskTCB); /* 任务控制块（结构体指针） */
	 
	 /* 创建任务 3 */
	 Task3Task_Handler = xTaskCreateStatic(
					 (TaskFunction_t )	task3_task, 
					 (const char* )		"task3", 
					 (uint32_t )		TASK3_STK_SIZE, 
					 (void* )			NULL, 
					 (UBaseType_t )		TASK3_TASK_PRIO, 
					 (StackType_t* )	Task3TaskStack, /* 任务堆栈（数组） */
					 (StaticTask_t* )	&Task3TaskTCB); /* 任务控制块（结构体指针） */
	
	 vTaskDelete(StartTask_Handler); /* 删除开始任务 */
	taskEXIT_CRITICAL();
}

void task1_task(void * pvParameters)
{
	char task1_num=0;
	
	while(1)
	{
		task1_num++;
		
		LED_Toggle(0);
		printf("task1正在执行\n");
		
		vTaskDelay(1000);
	}
}
 
void task2_task(void * pvParameters)
{
	char task2_num=0;
	while(1)
	{
		task2_num++;
		printf("task2正在执行----\n");
		LED_Toggle(1);
		if (Key_Get_Event(&Key_A0)) 
		{
			vTaskDelete(Task1Task_Handler);
            vTaskDelete(NULL);
			printf("task1,2正在执行----\n");
        }
		vTaskDelay(100);
	}
}

void task3_task(void * pvParameters)
{
	char task3_num=0;
	
	while(1)
	{
		task3_num++;
		
		LED_Toggle(2);
		printf("task3正在执行\n");
		
		vTaskDelay(300);
	}
}
```





#### 4.4动态 vs 静态创建任务对比表

| 对比维度           | 动态创建 (xTaskCreate)                                       | 静态创建 (xTaskCreateStatic)                                 |
| :----------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **宏配置**         | 需开启 `configSUPPORT_DYNAMIC_ALLOCATION` (默认为 1)         | 需开启 `configSUPPORT_STATIC_ALLOCATION` (默认为 0，需手动设为 1) |
| **内存来源**       | **内核自动申请** 从 FreeRTOS 管理的堆（Heap）中分配          | **用户手动提供** 使用全局变量或静态变量（静态存储区）        |
| **函数原型**       | `xTaskCreate(..., TaskHandle_t *pxCreatedTask)`              | `xTaskCreateStatic(..., StackType_t *puxStackBuffer, StaticTask_t *pxTaskBuffer)` |
| **关键参数**       | 只需传入**栈大小**（数值），无需传入内存指针                 | 必须传入**栈数组指针**和**TCB结构体指针**                    |
| **返回值**         | `BaseType_t` 成功返回 `pdPASS`，失败返回错误码               | `TaskHandle_t` 成功返回句柄，失败返回 `NULL`                 |
| **空闲任务内存**   | **不需要**用户处理 内核自动分配                              | **必须实现** `vApplicationGetIdleTaskMemory` 用户需提供空闲任务的 TCB 和栈 |
| **定时器任务内存** | **不需要**用户处理                                           | **必须实现** `vApplicationGetTimerTaskMemory` 若开启定时器需用户提供内存 |
| **删除任务**       | `vTaskDelete(Handle)` 内核**自动释放**内存                   | `vTaskDelete(Handle)` 内核**不释放**内存，由用户管理         |
| **优缺点**         | **优点**：灵活，代码简单 **缺点**：可能产生碎片，可能分配失败 | **优点**：无碎片，确定性高，不会失败 **缺点**：代码繁琐，编译时占用 RAM |

------

 核心要点补充

1. **关于“句柄”与“TCB”**：
   - **动态创建**：你只拿到句柄，内存是内核偷偷申请的。
   - **静态创建**：你自己定义了 `StaticTask_t` 变量，句柄本质上就是这个变量的地址。
2. **关于“必须实现的函数”**：
   - 只要你开启了 `configSUPPORT_STATIC_ALLOCATION`，**哪怕你一个静态任务都不创建**，你也必须实现 `vApplicationGetIdleTaskMemory` 和 `vApplicationGetTimerTaskMemory` 这两个函数。因为 FreeRTOS 启动时创







##  七、FreeRTOS的任务挂起与恢复



### 1.任务挂起

#### 1.1使用流程【核心】

1. 将FreeRTOSConfig.h文件中宏INCLUDE_vTaskSuspend配置为1
2. 调用函数**vTaskSuspend()**挂起任务。



#### 1.2API函数

```c
/*********		函数原型		**************/
void vTaskSuspend(TaskHandle_t xTaskToSuspend);	//函数参数：xTaskToSuspend(任务句柄)

//示例程序
vTaskSuspend(Task1Task_Handler);    
vTaskSuspend(NULL);
```





#### 1.3源码解读

1. 获取所要挂起任务的控制块。（根据任务句柄获取任务控制块，如果任务句柄为NULL，表示挂起任务本身。）
2. 移除所在列表。（将要挂起的任务从相应的状态列表和事件列表中移除。）
3. 插入挂起任务列表。（将待挂起任务的任务状态列表项插入到挂起状态列表末尾。）
4. 判断任务调度器是否运行。（判断任务调度器是否运行，在运行，更新下一次阻塞时间，防止被挂起任务为下一个阻塞超时任务。）
5. 判断待挂起任务是否为当前任务。（如果挂起的是任务自身，且调度器正在运行，需要进行一次任务切换；调度器没有运行，判断挂起任务数是否等于任务总数，是：当前控制块赋值为NULL，否：寻找下一个最高优先级任务。）





### 2.任务恢复

#### 2.1使用流程【核心】

1. 将FreeRTOSConfig.h文件中宏INCLUDE_vTaskSuspend和INCLUDE_xTaskResumeFromISR配置为1
2. 调用函数**vTaskResume()**或**xTaskResumeFromISR()**恢复函数

<span style="color:#ff0000 !important;">注意事项：调用函数xTaskResumeFromISR()后，需要根据返回值决定是否要切换任务，并且需要手动切换。</span>

**补充说明**：带有FromISR后缀是在中断函数中专用的API函数。





#### 2.2API函数

```c
/*********		vTaskResume()函数原型		**************/
void vTaskResume(TaskHandle_t xTaskToResume);

//示例程序
vTaskResume(Task1Task_Handler);



/*********		xTaskResumeFromISR()函数原型		**************/
BaseType_t xTaskResumeFromISR(TaskHandle_t xTaskToResume);


//示例程序
#include "BSP/USART/usart1.h"
#include "BSP/LED/led.h"
#include "stdio.h"
#include "FreeRTOS.h"//【新增】
#include "task.h"//【新增】
extern UART_HandleTypeDef huart1;
extern TaskHandle_t Task1Task_Handler;//【新增】

void USART1_IRQ_NAME(void)
{
    // 处理接收中断
    if (__HAL_UART_GET_FLAG(&huart1, UART_FLAG_RXNE) != RESET)
    {
        if (__HAL_UART_GET_IT_SOURCE(&huart1, UART_IT_RXNE) != RESET)
        {
			
            uint8_t data = (uint8_t)(huart1.Instance->DR & (uint8_t)0xFF);
//            USART1_User_Rx_Handler(data);
//			//printf("%d ",data);
            /*********	【新增】	*********/
			BaseType_t re;
			re = xTaskResumeFromISR(Task1Task_Handler);
			if(re == pdTRUE)
			{
				portYIELD_FROM_ISR(re);
				LED_Toggle(2);
			}
			
        }
    }
    
    // 处理其他中断 (如 TC, IDLE 等) ...
}


```





#### 2.3源码解读



- **vTaskResume()内部实现**

1. 恢复任务不能是正在运行任务。
2. 判断任务是否在挂起列表中。（是：就会将该任务在挂起列表中移除，将该任务添加到就绪列表中。）
3. 判断恢复任务优先级。（判断恢复的任务优先级是否大于当前正在运行的任务，是的话，执行任务切换。）



- **xTaskResumeFromISR()内部实现**

1. 关闭freertos可管理中断，防止被其他的中断打断，并返回关闭前basepri寄存器的值。
2. 判断是否有挂起任务。
3. 将前面保存的basepri的值，恢复回来。
4. 返回xYieldRequired的值 用于决定是否需要进行任务切换。









## 八、 FreeRTOS中断管理



### 1.配置PendSV和Systick中断优先级



#### 1.1配置流程基本介绍【核心】

FreeRTOS主要是使用**SHPR3寄存器**对**PendSV**和**Systick**中断优先级进行设置(==设置为最低优先级==)。

原因：**PendSV**和**Systick**是用于任务切换的中断，<span style="color:#ff0000 !important;">stm32不希望在中断过程中受到任务切换的打扰</span>。





#### 1.2配置寄存器讲解

**在stm32中**，三个系统中断优先级配置寄存器，分别为 SHPR1、 SHPR2、 SHPR3 。

- **SHPR1**寄存器地址：0xE000ED18~0xE000ED1B
- **SHPR2**寄存器地址：0xE000ED1C~0xE000ED1F
- <span style="color:#ff0000 !important;">**SHPR3**寄存器地址：0xE000ED20~0xE000ED23</span>

总结：对PendSV和Systick的中断优先级的配置，==实质上是对PRI_14和PRI_15这两个字节的各自的**高4位**进行配置。==

![image-20260428223246621](FreeRTOS入门学习笔记.assets/image-20260428223246621.png)





#### 1.3配置代码（源码解读）

**写入SHPR3寄存器，进而配置Pendsv和Systick为硬件最低优先级的核心代码**

```c
/* 文件路径:port.c */

#define portNVIC_SHPR3_REG                    ( *( ( volatile uint32_t * ) 0xe000ed20 ) )

#define portNVIC_PENDSV_PRI                   ( ( ( uint32_t ) configKERNEL_INTERRUPT_PRIORITY ) << 16UL )
#define portNVIC_SYSTICK_PRI                  ( ( ( uint32_t ) configKERNEL_INTERRUPT_PRIORITY ) << 24UL )

BaseType_t xPortStartScheduler( void )
{
    /* ... 其他代码 ... */

   /* Make PendSV and SysTick the lowest priority interrupts. */
    portNVIC_SHPR3_REG |= portNVIC_PENDSV_PRI;
    portNVIC_SHPR3_REG |= portNVIC_SYSTICK_PRI;

    /* ... 其他代码 ... */
}
```

```c
/* 文件路径:FreeRTOSConfig.h */
#define configLIBRARY_LOWEST_INTERRUPT_PRIORITY			15
#define configKERNEL_INTERRUPT_PRIORITY 		( configLIBRARY_LOWEST_INTERRUPT_PRIORITY << (8 - configPRIO_BITS) )
```

==总结：**configLIBRARY_LOWEST_INTERRUPT_PRIORITY**这个宏定义就是配置Pendsv和Systick为硬件最低优先级15的关键参数。==









### 2.配置FreeRTOS能管理的中断范围



#### 2.1配置流程基本介绍【核心】

==FreeRTOS就是利用给BASEPRI寄存器赋值，来实现对**低于**某一阈值的优先级中断进行屏蔽的。==







#### 2.2配置寄存器讲解

stm32**中断屏蔽寄存器**共有三个分别为

- PRIMASK
- FAULTMASK
- **<span style="color:#ff0000 !important;">BASEPRI </span>（重要）**

![image-20260429123131792](FreeRTOS入门学习笔记.assets/image-20260429123131792.png)









#### 2.3配置代码（源码解读）

- 先在FreeRTOSConfig.h中，**定义好FreeRTOS能管理的中断范围**。

```c
/* 文件路径:FreeRTOSConfig.h */

#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY	5
#define configMAX_SYSCALL_INTERRUPT_PRIORITY 	( configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY << (8 - configPRIO_BITS) )
```



- 底层会调用**vPortRaiseBASEPRI()**将刚刚配置的**configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY**写入到**BASEPRI寄存器**中。

```c
/* 文件路径:portmacro.h */

static portFORCE_INLINE void vPortRaiseBASEPRI( void )
    {
        uint32_t ulNewBASEPRI = configMAX_SYSCALL_INTERRUPT_PRIORITY;

        __asm
        {
            /* Set BASEPRI to the max syscall priority to effect a critical
             * section. */
/* *INDENT-OFF* */
            msr basepri, ulNewBASEPRI
            dsb
            isb
/* *INDENT-ON* */
        }
    }
```





### 3.总结

#### 3.1使用流程【核心】

1. 先配置FreeRTOSConfig.h文件，**实现对PendSV和Systick配置为硬件最低中断优先级** & **配置FreeRTOS能管理的中断范围**。
2. **调用FreeRTOS的API函数**（进入临界区、退出临界区），实现对某一段代码的保护。





#### 3.2API函数介绍

FreeRTOS提供了6个函数（3对函数）给用户调用，以此实现**进入临界区**和**退出临界区**。

<span style="color:#ff0000 !important;">注意：临界区中的代码不会被FreeRTOS能管理的中断打断，但是依然会被那些 FreeRTOS 不管理的中断打断。</span>

1. **在任务中使用(最常用，支持嵌套)**

```c
/* 文件路径:task.h */
#define taskENTER_CRITICAL()               portENTER_CRITICAL()
#define taskEXIT_CRITICAL()                portEXIT_CRITICAL()
```



2. **在FreeRTOS能管理的中断中使用(支持嵌套)**

```C
/* 文件路径:task.h */
#define taskENTER_CRITICAL_FROM_ISR()      portSET_INTERRUPT_MASK_FROM_ISR()
#define taskEXIT_CRITICAL_FROM_ISR( x )    portCLEAR_INTERRUPT_MASK_FROM_ISR( x )
```



3. 屏蔽所有中断，包括FreeRTOS未管理的中断（<span style="color:#ff0000 !important;">极少用，不支持嵌套</span>）

```c
/* 文件路径:task.h */
#define taskDISABLE_INTERRUPTS()           portDISABLE_INTERRUPTS()
#define taskENABLE_INTERRUPTS()            portENABLE_INTERRUPTS()
```





#### 3.3示例代码

1. **在任务中使用。**

```c
taskENTER_CRITICAL();
/* 临界区代码 */
/* 临界区代码 */
/* 临界区代码 */
taskEXIT_CRITICAL();
```



2. **在中断中使用。**

```c
//先在中断中定义一个变量
UBaseType_t uxSavedInterruptStatus;
uxSavedInterruptStatus = taskENTER_CRITICAL_FROM_ISR();	// 进入临界区
/* 临界区代码 */
/* 临界区代码 */
/* 临界区代码 */
taskEXIT_CRITICAL_FROM_ISR( uxSavedInterruptStatus );	// 退出临界区
```











## 九、FreeRTOS 任务调度器的挂起和恢复

### 1.任务调度器挂起



#### 1.1使用流程【核心】

==调用FreeRTOS提供的函数vTaskSuspendAll()对任务调度器进行挂起。==





#### 1.2基本认识（重要）

- ==任务调度器的挂起实质上是阻止了**PendSV**的中断（即阻止了任务切换）。==
- 支持嵌套
- **使用场景：对于多任务同时访问一个变量时，防止任务间的切换影响变量的赋值。**
- 仅仅是关闭了任务切换，中断并没有屏蔽。





#### 1.3源码解读

- 首先关注vTaskSuspendAll内部，发现实质上就是**对uxSchedulerSuspended这个变量进行了加1**的操作。

```c
void vTaskSuspendAll( void )
{
    portSOFTWARE_BARRIER();
    ++uxSchedulerSuspended;//【核心实现】
    portMEMORY_BARRIER();
}
```

总结：==FreeRTOS就是根据这个uxSchedulerSuspended变量决定是否要开启PendSV中断（**变量为0时，开启PendSV中断**）==





**下列对系统运行的整个过程围绕着Systick和PendSV中断进行讲解，看看vTaskSuspendAll是如何挂起任务调度器的。**

1. 每次系统都会隔1ms触发一次**SysTick_Handler()**中断服务函数（这是stm32的特性），然后我们需要在这个服务函数中调用FreeRTOS给我们的接口。
2. **xPortSysTickHandler()**函数内部里面的**if( xTaskIncrementTick() != pdFALSE )**这个语句中的函数**xTaskIncrementTick()**就会判断当前的==uxSchedulerSuspended变量==的情况（如果为0，返回pdTRUE），**那么就会开启PendSV的中断。**

![image-20260429152013382](FreeRTOS入门学习笔记.assets/image-20260429152013382.png)



------



整个过程大致清晰了：

条件如果为pdTRUE，那么就需要开启PendSV中断了，**而PendSV的中断的开启方式是怎样的呢?**

![image-20260429153305740](FreeRTOS入门学习笔记.assets/image-20260429153305740.png)

**基本认识：**

PendSV并不像Systick一样每隔1ms就能自动触发，在stm32中**PendSV中断**是需要通过给**ICSR寄存器**的**PENDSVSET位**置1才能触发一次中断，然后里面进行一次任务切换。

因此，我们需要**在每次Systick中断中调用都将PENDSVSET位置1**，从而触发一次任务切换。

![image-20260429153031480](FreeRTOS入门学习笔记.assets/image-20260429153031480.png)









### 2.任务调度器恢复







## 十、 FreeRTOS的列表和列表项









## 十一、 FreeRTOS任务调度

### 1.启动第一个任务

####  1.1使用流程【核心】

==调用FreeRTOS提供的函数vTaskStartScheduler()开启任务调度器。==











#### 1.2基本认识（重要）

**流程核心认识：**

==将最高优先级任务的任务堆栈中的值送到cpu寄存器中。==

<span style="color:#ff0000 !important;">注意：</span>

1. **SVC中断产生时**，硬件**自动**将xPSR，PC(R15)，LR(R14)，R12，R3-R0出/入栈；而R4~R11需要**手动**出/入栈
2. 进入中断后硬件会强制使用MSP指针 ，此时LR(R14）的值将会被自动被更新为特殊的EXC_RETURN





------

**Coretex-M3（M4）寄存器**

![image-20260506121608020](FreeRTOS入门学习笔记.assets/image-20260506121608020.png)

------

**任务堆栈介绍**

![image-20260506121805853](FreeRTOS入门学习笔记.assets/image-20260506121805853.png)

------

**R14寄存器介绍（LR）**

![image-20260506121938325](FreeRTOS入门学习笔记.assets/image-20260506121938325.png)

------











#### 1.3源码解读

​																							==函数调用**流程图**【核心】==

![image-20260506105301883](FreeRTOS入门学习笔记.assets/image-20260506105301883.png)



**vTaskStartScheduler()**

==**作用：启动任务调度器，任务调度器启动后，FreeRTOS便会开始进行任务调度。**==

该函数内部实现，如下：

1. **创建空闲任务**。
2. **如果使能软件定时器，则创建定时器任务。**
3. 关闭中断，防止调度器开启之前或过程中，受到中断干扰，会在运行第一个任务时打开中断。
4. 初始化全局变量，并将任务调度器的运行标志设置为已运行。
5. 初始化任务运行时间统计功能的时基定时器。
6. **调用函数xPortStartScheduler()。**





**xPortStartScheduler()**

==**作用：该函数用于完成启动任务调度器中与硬件架构相关配置部分，以及启动第一个任务。**==

该函数内部实现，如下：

1. 检测用户在FreeRTOSConfig.h文件中对中断的配置是否有误。
2. **配置PendSV和SysTick的中断优先为最低优先级**。
3. **调用函数vPortSetupTimerInterrupt()配置SysTick。**
4. 初始化临界区嵌套计数器为0。
5. 调用函数prvEnableVFP()使能FPU。
6. **调用函数prvStartFirstTask()启动第一个任务。**





**prvStartFirstTask()**

**==作用：将系统恢复为初始状态，并开启SVC中断==**

1. 初始化MSP指针
2. 设置control寄存器为0（即使用MSP指针）
3. 开启中断使能
4. **触发SVC中断**

```c
__asm void prvStartFirstTask( void )
{
/* *INDENT-OFF* */
    PRESERVE8

    /* Use the NVIC offset register to locate the stack. */
    ldr r0, =0xE000ED08
    ldr r0, [ r0 ]
    ldr r0, [ r0 ]
    /* Set the msp back to the start of the stack. */
    msr msp, r0

    mov r0, #0
    msr control, r0
    /* Globally enable interrupts. */
    cpsie i
    cpsie f
    dsb
    isb
    /* Call SVC to start the first task. */
    svc 0
    nop
    nop
/* *INDENT-ON* */
}
```







**vPortSVCHandler()**

**==作用：开启第一个任务（实质上就是将最高优先级任务的堆栈压入到cpu寄存器中）==**

1. 获取当前最高优先级任务的栈顶指针**pxTopOfStack**
2. 将最高优先级任务的任务堆栈中的**r4-r11,r14内存**<span style="color:#ff0000 !important;">手动</span>压入到cpu寄存器中。
3. **给psp指针赋值**，方便后续硬件自动将任务堆栈中的值压入到cpu寄存器中



4. **硬件在检测到 `BX` 指令的目标是这个特殊值时，会自动执行以下“连招”：**

   在 Cortex-M4/M7（带FPU）或 M3 中，这个值通常是 **`0xFFFFFFF9`** 或 **`0xFFFFFFFD`**。

   1. **从中断返回到线程模式，并且使用 PSP。**
   2. **自动切换堆栈**：硬件**自动**把当前的堆栈指针从 MSP 切换到 **PSP**。
   3. **自动恢复寄存器**：硬件自动从 PSP 指向的内存里，把 R0-R3, R12, LR, PC, xPSR 弹出来。
   4. **自动修改 CONTROL**：硬件**自动**把 CONTROL 寄存器的 bit 1 (SPSEL) 置为 **1**。

```c
__asm void vPortSVCHandler( void )
{
/* *INDENT-OFF* */
    PRESERVE8

    /* Get the location of the current TCB. */
    ldr r3, =pxCurrentTCB
    ldr r1, [ r3 ]
    ldr r0, [ r1 ]
    /* Pop the core registers. */
    ldmia r0!, {r4-r11,r14}
    msr psp, r0
    isb
    mov r0, #0
    msr basepri, r0
    bx r14
/* *INDENT-ON* */
}
```



#### 1.4补充知识

**出栈/压栈汇编指令详解**

答：

1. **出栈（恢复现场）**，方向：从下往上（低地址往高地址）：假设r0地址为0x04汇编指令示例：

   **ldmia r0!, {r4-r6}** /* 任务栈r0地址由低到高，将r0存储地址里面的内容手动加载到 CPU寄存器r4、r5、r6 */

   r0地址(0x04)内容加载到r4，此时地址r0 = r0+4 = 0x08

   r0地址(0x08)内容加载到r5，此时地址r0 = r0+4 = 0x0C

   r0地址(0x0C)内容加载到r6，此时地址r0 = r0+4 = 0x10

2. **压栈（保存现场）**，方向：从上往下（高地址往低地址）：假设r0地址为0x10汇编指令示例：

   **stmdb r0!, {r4-r6} }** /* r0的存储地址由高到低递减，将r4、r5、r6里的内容存储到r0的任务栈里面。 */

   地址：r0 = r0-4 = 0x0C，将r6的内容（寄存器值）存放到r0所指向地址(0x0C)

   地址：r0 = r0-4 = 0x08，将r5的内容（寄存器值）存放到r0所指向地址(0x08)

   地址：r0 = r0-4 = 0x04，将r4的内容（寄存器值）存放到r0所指向地址(0x04)





**SP指针分类**

- **主堆栈指针(MSP)**：它是给OS内核、异常服务程序以及所有需要特权访问的应用程序代码来使用的。
- **进程堆栈指针(PSP)**：用于常规的应用程序代码(不处于异常服务程序中时使用)。









### 2.任务切换

#### 2.1配置流程【核心】

**情景**：从任务A切换到任务B，过程如下：

1. **进场**：触发PendSV中断的同时，**硬件**自动将xPSR，PC(R15)，LR(R14)，R12，R3-R0存入 **任务 A 栈**。
2. **保存 A**：**软件**把 R4-R11 存入 **任务 A 栈**，并把最新的栈顶地址写入 **任务 A TCB**。
3. **调度**：调用 C 函数**vTaskSwitchContext()**，把 `pxCurrentTCB` 指向 **任务 B TCB**。==【切换任务桥梁】==
4. **恢复 B**：从 **任务 B TCB** 拿到栈顶地址，从 **任务 B 栈** 读出 R4-R11，最后把 PSP 指向 **任务 B 栈**。
5. **离场**：`bx r14` 触发硬件自动恢复 R0-R3 和 PC，**任务 B 运行**。







#### 2.2源码解读

```c
__asm void xPortPendSVHandler( void )
{
    extern uxCriticalNesting;
    extern pxCurrentTCB;
    extern vTaskSwitchContext;

/* *INDENT-OFF* */
    PRESERVE8

    mrs r0, psp
    isb
    /* Get the location of the current TCB. */
    ldr r3, =pxCurrentTCB
    ldr r2, [ r3 ]

    /* Is the task using the FPU context?  If so, push high vfp registers. */
    tst r14, #0x10
    it eq
    vstmdbeq r0!, {s16-s31}

    /* Save the core registers. */
    stmdb r0!, {r4-r11, r14}

    /* Save the new top of stack into the first member of the TCB. */
    str r0, [ r2 ]

    stmdb sp!, {r0, r3}
    mov r0, #configMAX_SYSCALL_INTERRUPT_PRIORITY
    msr basepri, r0
    dsb
    isb
    bl vTaskSwitchContext
    mov r0, #0
    msr basepri, r0
    ldmia sp!, {r0, r3}

    /* The first item in pxCurrentTCB is the task top of stack. */
    ldr r1, [ r3 ]
    ldr r0, [ r1 ]

    /* Pop the core registers. */
    ldmia r0!, {r4-r11, r14}

    /* Is the task using the FPU context?  If so, pop the high vfp registers
     * too. */
    tst r14, #0x10
    it eq
    vldmiaeq r0!, {s16-s31}

    msr psp, r0
    isb
    #ifdef WORKAROUND_PMU_CM001 /* XMC4000 specific errata */
        #if WORKAROUND_PMU_CM001 == 1
            push { r14 }
            pop { pc }
            nop
        #endif
    #endif

    bx r14
/* *INDENT-ON* */
}
```











##  十二、FreeRTOS任务信息查询的API函数



### 1.API函数查询表格

| 功能分类         | 关键函数                               | 必须开启的宏 (FreeRTOSConfig.h)                              | 备注/难点                                   |
| :--------------- | :------------------------------------- | :----------------------------------------------------------- | :------------------------------------------ |
| **系统信息表格** | `vTaskList`                            | `configUSE_TRACE_FACILITY` `configUSE_STATS_FORMATTING_FUNCTIONS` | 输出格式化字符串，适合串口打印调试。        |
| **CPU占用率**    | `vTaskGetRunTimeStats`                 | `configGENERATE_RUN_TIME_STATS` `configUSE_STATS_FORMATTING_FUNCTIONS` | **难点**：需配置高频硬件定时器（DWT/TIM）。 |
| **获取系统数组** | `uxTaskGetSystemState`                 | `configUSE_TRACE_FACILITY`                                   | 获取结构体数组，适合程序内部逻辑处理。      |
| **优先级操作**   | `vTaskPrioritySet` `uxTaskPriorityGet` | `INCLUDE_vTaskPrioritySet` `INCLUDE_uxTaskPriorityGet`       | 动态调整任务调度顺序。                      |
| **栈水位线**     | `uxTaskGetStackHighWaterMark`          | `INCLUDE_uxTaskGetStackHighWaterMark`                        | **重点**：数值越小越危险，用于排查栈溢出。  |
| **任务状态**     | `eTaskGetState`                        | `INCLUDE_eTaskGetState`                                      | 判断任务是阻塞、就绪还是运行中。            |
| **句柄获取**     | `xTaskGetHandle`                       | `INCLUDE_xTaskGetHandle`                                     | 效率低，慎用。                              |







### 2.重难点函数讲解



**1. 任务运行时间统计 ——** `vTaskGetRunTimeStats`

**函数作用**

统计系统中**每个任务**占用的CPU时间。它会输出两个关键数据：

- **绝对时间**：任务运行了多久（单位取决于你的硬件计数器）。
- **百分比**：任务占总运行时间的比例（%）。

==使用流程：==

配置宏，需要**实现四个宏定义**

```c
/* FreeRTOSConfig.h*/
/* 时间统计相关宏 */
#define configGENERATE_RUN_TIME_STATS			1					//启用运行时间统计功能
#define configUSE_STATS_FORMATTING_FUNCTIONS 	1					//启用统计信息的格式化函数	
#ifdef configGENERATE_RUN_TIME_STATS
	#include "SYSTEM/DWT/dwt.h" // 包含你的 DWT 驱动
	#define portCONFIGURE_TIMER_FOR_RUN_TIME_STATS() 		DWT_Init()		/* 调用时基的初始化函数 */	
	#define portGET_RUN_TIME_COUNTER_VALUE() 				DWT_GetTicks() 	/* 读取定时器的计数寄存器 */
#endif



/* demo.c */
char pcStatsBuffer[600];
void task2_task(void * pvParameters)
{
	char task2_num=0;
	while(1)
	{
		vTaskGetRunTimeStats(pcStatsBuffer);
        printf("\r\n=== 任务运行时间统计 ===\r\n");
        printf("%s", pcStatsBuffer);
        printf("=========================\r\n");
    }
}
```











**2. 获取任务状态列表 ——** `vTaskList`

这个函数通常被称为“任务查看器”，用于快速查看所有任务的基本健康状态。

**函数作用**

以**表格**的形式获取系统中所有任务的信息，输出到一个字符串缓冲区中。主要用于查看：

- **任务状态**：当前任务是运行（R）、就绪（R）、阻塞（B）还是挂起（S）。
- **堆栈高水位线**：任务栈历史剩余的最小值，用于评估栈空间是否设置得过大或过小。

==**使用流程**==

配置宏，需要**实现两个宏定义**（不需要像时间统计那样配置硬件定时器）：

```c
/* FreeRTOSConfig.h */
/* 任务状态列表相关宏 */
#define configUSE_TRACE_FACILITY                1                   // 启用跟踪功能（基础支持）
#define configUSE_STATS_FORMATTING_FUNCTIONS    1                   // 启用格式化输出函数

/* demo.c */
char pcListBuffer[512]; // 缓冲区要足够大，否则表格会显示不全

void vTaskCheckFunction(void * pvParameters)
{
    while(1)
    {
        // 获取任务列表信息
        vTaskList(pcListBuffer);
        
        printf("\r\n=== 任务状态列表 ===\r\n");
        printf("Name\tStatus\tPrio\tStack\tNum\r\n");
        printf("------------------------\r\n");
        printf("%s", pcListBuffer); // 直接打印字符串即可，它内部已经包含了换行符
        printf("------------------------\r\n");

        vTaskDelay(1000); // 每秒打印一次
    }
}
```















## 十三、 FreeRTOS时间管理

### 1.延时函数介绍

答：FreeRTOS有两种延时函数：相对延时函数 和 绝对延时函数。

![img](FreeRTOS入门学习笔记.assets/延时函数.png)

- **相对延时**：指每次延时都是从执行函数vTaskDelay()开始，直到延时指定的时间结束。
- **绝对延时**：指将整个任务的运行周期看成一个整体，适用于需要按照一定频率运行的任务。

注意：一般来说，绝对延时中的主体任务运行所需时间必须比绝对延时时间小。









### 2.相对延时函数&解除延时函数（源码解读）

==总体流程==：

- **vTaskDelay()**函数负责将当前任务从就绪列表中移除，并==挂载到**阻塞列表**==中
- Systick的中断服务函数中调用**xTaskIncrementTick()**函数，将阻塞时间到的任务从阻塞列表中移除并根据优先级==加载到**就绪列表**==中



------



- **vTaskDelay()**

作用：

==调用**prvAddCurrentTaskToDelayedList()**函数==

1. 将当前任务A移除出<span style="color:#00b050 !important;">就绪列表</span>（需要根据优先级来移除）

2. *如果阻塞时间**过长**，则添加到<span style="color:#ff0000 !important;">挂起列表</span>！*

3. 如果阻塞时间**正常**，将**阻塞的时间点xTimeToWake**添加到任务A的TCB结构体的**xStateListItem**成员中，

   并且根据【**阻塞的时间点xTimeToWake**】 和 【**当前系统时间xTickCount**（全局变量）】对比，决定要将任务A添加到**阻塞列表**or**溢出阻塞列表**。

```c
vTaskDelay函数框架：
{
    挂起任务调度器
    【核心】prvAddCurrentTaskToDelayedList( xTicksToDelay, pdFALSE );
    返回值 = 恢复任务调度器
       
    根据返回值决定，是否切换任务（手动触发pendsv中断）。
}
```





------





- **xTaskIncrementTick()**

作用：

==检查阻塞列表中的任务，把到时间的任务从阻塞列表中移除，添加到相应的就绪列表中（根据任务优先级），最终实现阻塞任务的切换。==

1. 因为该函数是在Systick中每隔1ms运行的，因此，每次进来需要给**xTickCount（32位的全局变量）**+1，更新系统时间点。

2. 为了解决**32位的xTickCount**溢出问题，需要在**xTickCount**溢出时（等于0），将阻塞列表和阻塞溢出列表的内容进行交换。

   *（扩展认识：此时阻塞列表里应该没有内容了（等于空），而阻塞溢出列表应该是有内容的。）*

3. 在一个**死循环**中，将阻塞列表中的任务的TCB结构体中的成员**xStateListItem（阻塞时间点）**拿出来，和**系统时间点xTickCount**进行对比，如果**阻塞时间点**<**系统时间点**，则**将任务添加到就绪列表中**。









## 十四、 FreeRTOS消息队列

### 1.基本认识

- **消息队列是什么**

  答：消息队列是**任务到任务**、**任务到中断**、**中断到任务数据交流**的一种机制(消息传递)。



- **消息队列和全局变量的区别**

  答：消息队列作用有点类似于全局变量，但消息队列在RTOS中比全局变量**更安全可靠**，因为在写队列和读队列时会**进入临界区**然后再对变量进行操作。

![image-20260507182345642](FreeRTOS入门学习笔记.assets/image-20260507182345642.png)



- 当多个任务写入消息给一个 “满队列” 时，这些任务都会进入阻塞状态。那当队列有空间时，哪个任务会进入就绪态？

  答：

  1. **优先级最高的任务**
  2. 如果大家的优先级相同，那**等待时间最久**的任务进入就绪态。





------









### **2.队列结构体介绍**（重要）

==队列结构体可以看作2部分组成，如下图所示：==

1. **队列控制块**
2. **队列存储区**

![img](FreeRTOS入门学习笔记.assets/队列结构体示意图.png)



**队列结构体成员**

```c
typedef struct QueueDefinition 
{
    int8_t * pcHead;                       /* 存储区域的起始地址 */
    int8_t * pcWriteTo;                    /* 下一个写入的位置 */
    union
    {
        QueuePointers_t     xQueue;
        SemaphoreData_t  xSemaphore; 
    } u ;
    List_t xTasksWaitingToSend;             /* 等待发送列表 */
    List_t xTasksWaitingToReceive;          /* 等待接收列表 */
    volatile UBaseType_t uxMessagesWaiting; /* 非空闲队列项目的数量 */
    UBaseType_t uxLength；                  /* 队列长度 */
    UBaseType_t uxItemSize;                 /* 队列项目的大小 */
    volatile int8_t cRxLock;                /* 读取上锁计数器 */
    volatile int8_t cTxLock;                /* 写入上锁计数器 */
   /* 其他的一些条件编译 */
} xQUEUE;
```



下面对其中的联合体进行展开介绍

1. **当用于队列使用时（常见情况）：**

```c
typedef struct QueuePointers
{
    int8_t * pcTail;                 /* 存储区的结束地址 */
    int8_t * pcReadFrom;             /* 最后一个读取队列的地址 */
} QueuePointers_t;
```

2. <span style="color:#ff0000 !important;">当用于互斥信号量和递归互斥信号量时（特殊情况）</span>：

```c
typedef struct SemaphoreData
{
    TaskHandle_t xMutexHolder;		    /* 互斥信号量持有者 */
    UBaseType_t uxRecursiveCallCount;	/* 递归互斥信号量的获取计数器 */
} SemaphoreData_t;
```









### 3.队列 API 速查表【核心】

**1. ==核心操作（创建、发送、接收）==**

这是最常用的部分，用于任务间的数据传递。

| API 函数            | 功能描述                   | 关键参数说明                                                 | 返回值                                       | 备注                                                         |
| :------------------ | :------------------------- | :----------------------------------------------------------- | :------------------------------------------- | :----------------------------------------------------------- |
| **`xQueueCreate`**  | **动态创建**队列           | `uxQueueLength`: 队列长度（能存几个） `uxItemSize`: 每个数据的大小（字节） | `QueueHandle_t`: 成功返回句柄，失败返回 NULL | 对应我们讨论的“结构体+存储区”内存分配                        |
| **`xQueueSend`**    | **发送**数据到队列尾部     | `xQueue`: 队列句柄 `pvItemToQueue`: 数据指针 `xTicksToWait`: 阻塞等待时间 | `pdPASS`: 成功 `errQUEUE_FULL`: 队列满       | 等同于 `xQueueSendToBack`。若队列满，任务会进入 **`xTasksWaitingToSend`** 列表 |
| **`xQueueReceive`** | **接收**数据（==并移除==） | `xQueue`: 队列句柄 `pvBuffer`: 接收缓冲区指针 `xTicksToWait`: 阻塞等待时间 | `pdPASS`: 成功 `errQUEUE_EMPTY`: 队列空      | 若队列空，任务会进入 **`xTasksWaitingToReceive`** 列表。数据会被**拷贝**出来 |
| **`vQueueDelete`**  | **删除**队列               | `xQueue`: 队列句柄                                           | 无                                           | 释放队列占用的内存（结构体+存储区），使用后务必清理          |





**2. 状态查询与管理**

用于了解队列当前的“健康状况”。

| API 函数                        | 功能描述                     | 关键参数           | 返回值                  | 备注                                               |
| :------------------------------ | :--------------------------- | :----------------- | :---------------------- | :------------------------------------------------- |
| **`uxQueueMessagesWaiting`**    | 查询当前队列里**有多少数据** | `xQueue`: 队列句柄 | `UBaseType_t`: 数据个数 | 常用于判断队列是否为空                             |
| **`uxQueueSpacesAvailable`**    | 查询当前队列还有**多少空位** | `xQueue`: 队列句柄 | `UBaseType_t`: 空位个数 | 常用于判断队列是否已满                             |
| **`xQueueReset`**               | **重置**队列                 | `xQueue`: 队列句柄 | `pdPASS`                | 清空所有数据，恢复到刚创建时的状态（头尾指针归位） |
| **`xQueueIsQueueEmptyFromISR`** | (中断中) 查询是否为空        | `xQueue`: 队列句柄 | `pdTRUE`/`pdFALSE`      | 只能在中断里用                                     |
| **`xQueueIsQueueFullFromISR`**  | (中断中) 查询是否已满        | `xQueue`: 队列句柄 | `pdTRUE`/`pdFALSE`      | 只能在中断里用                                     |





**3. 高级与中断安全操作**

用于特殊场景，如“偷看”数据或在 ISR 中通信。

| API 函数                   | 功能描述               | 关键参数                                                     | 返回值                    | 备注                                                         |
| :------------------------- | :--------------------- | :----------------------------------------------------------- | :------------------------ | :----------------------------------------------------------- |
| **`xQueuePeek`**           | **偷看**数据（不移除） | `xQueue`: 队列句柄 `pvBuffer`: 接收缓冲区 `xTicksToWait`: 阻塞时间 | `pdPASS`/`errQUEUE_EMPTY` | 数据读出来但**保留在队列里**，下次还能读。通常不用于中断     |
| **`xQueueSendToFront`**    | 发送到队列**头部**     | `xQueue`: 队列句柄 `pvItemToQueue`: 数据指针 `xTicksToWait`: 阻塞时间 | `pdPASS`/`errQUEUE_FULL`  | 实现 **LIFO**（后进先出）栈的效果                            |
| **`xQueueOverwrite`**      | **强制覆盖**写入       | `xQueue`: 队列句柄 `pvItemToQueue`: 数据指针                 | `pdTRUE`                  | 即使队列满了也写入（覆盖旧数据）。**仅适用于长度为 1 的队列** |
| **`xQueueSendFromISR`**    | (中断中) 发送数据      | `xQueue`: 队列句柄 `pvItemToQueue`: 数据指针 `pxHigherPriorityTaskWoken`: 唤醒标志 | `pdPASS`/`errQUEUE_FULL`  | **不可阻塞**。如果发送导致高优先级任务唤醒，需进行上下文切换 |
| **`xQueueReceiveFromISR`** | (中断中) 接收数据      | `xQueue`: 队列句柄 `pvBuffer`: 接收缓冲区 `pxHigherPriorityTaskWoken`: 唤醒标志 | `pdPASS`/`errQUEUE_EMPTY` | **不可阻塞**。用于中断获取任务处理                           |







### 4.源码解读

1.**动态创建函数解析**

**xQueueGenericCreate(  uxQueueLength , uxItemSize ,  queueQUEUE_TYPE_BASE  )**

==**内部实现**==

1. **申请2个内存**，一块是队列**控制块**（低地址），一块是队列**存储区**（高地址）

   （*注意：两块内存地址是连续的*）

2. **给队列控制块中的成员赋初始值**。



**参数queueQUEUE_TYPE_BASE**  详解：

```c
#define queueQUEUE_TYPE_BASE                    ( ( uint8_t ) 0U )  /* 队列 */
#define queueQUEUE_TYPE_SET                     ( ( uint8_t ) 0U )  /* 队列集 */
#define queueQUEUE_TYPE_MUTEX                   ( ( uint8_t ) 1U )  /* 互斥信号量 */
#define queueQUEUE_TYPE_COUNTING_SEMAPHORE      ( ( uint8_t ) 2U )  /* 计数型信号量 */
#define queueQUEUE_TYPE_BINARY_SEMAPHORE        ( ( uint8_t ) 3U )  /* 二值信号量 */
#define queueQUEUE_TYPE_RECURSIVE_MUTEX         ( ( uint8_t ) 4U )  /* 递归互斥信号量 */
```





------



2.**入队函数解析**

**xQueueGenericSend(  xQueue ,  pvItemToQueue ,  xTicksToWait , queueSEND_TO_BACK )**

- 判断队列是否有空位

  - **<span style="color:#00b050 !important;">如果有空位（正常情况）</span>**，则调用**函数==prvCopyDataToQueue()==**【核心】，将**队列项pvItemToQueue** 放到队列中。

    并且检查有没有**“等着读数据”**的任务（`xTasksWaitingToReceive`），如果有，说明对方在等这个数据，现在数据有了，立刻把对方唤醒。

  - <span style="color:#ff0000 !important;">**如果没有空位（队列满了）**</span>，

    - 检查你是否愿意等待（`xTicksToWait`）。

      - **如果不愿意等**（`xTicksToWait = 0`），开中断，直接报错 `errQUEUE_FULL` 返回。
      - **如果你愿意等**（`xTicksToWait > 0`），**把自己挂起**：将当前任务放入 **`xTasksWaitingToSend`** 列表

      



 **prvCopyDataToQueue()总体流程概览（是如何将队列项放到队列中的）**

1. **获取当前消息数**：先读取 `uxMessagesWaiting`。
2. **判断队列类型**：如果是长度为 0 的队列（通常是互斥量），走特殊逻辑。
3. 根据==写入位置==的不同，它主要划分了 **3 种** 处理逻辑。
   - <span style="color:#ff0000 !important;">**普通情况**：发送到队尾（queueSEND_TO_BACK），数据放在 pcWriteTo，指针往后跑（满了回绕到开头）。</span>
   - **特殊情况1**：发送到队头（**`queueSEND_TO_FRONT`**），数据放在 **`pcReadFrom`** 的前面，指针往前跑（不够了回绕到结尾）。
   - **特殊情况2**：覆盖写入（**`queueOVERWRITE`**）。
4. **更新计数器**：最后将 `uxMessagesWaiting` 加 1。







------



3.**出队函数解析**

**xQueueReceive( xQueue, pvBuffer, xTicksToWait )**

- 判断队列中是否有数据

  - <span style="color:#00b050 !important;">如果有数据（一般情况）</span>，则调用==**函数prvCopyDataFromQueue()**==【核心】，将**队列项pvItemToQueue**取出来，放到数据缓冲区**pvBuffer**里。

    并且检查有没有**“等着发数据”**的任务（`xTasksWaitingToSend `），如果有，说明**有任务想发送数据到队列中**，现在队列有空位了，立刻把任务唤醒。

  - <span style="color:#ff0000 !important;">如果没有数据（阻塞情况）</span>，

    - 检查你是否愿意等待（`xTicksToWait`）。

      - **如果不愿意等**（`xTicksToWait = 0`），开中断，直接报错 `errQUEUE_FULL` 返回。
      - **如果你愿意等**（`xTicksToWait > 0`），**把自己挂起**：将当前任务的**事件列表项xEventListItem**放入到队列的**`xTasksWaitingToSend`** 列表。



 **prvCopyDataFromQueue()总体流程概览（是如何将队列项从队列中取出来的）**

1. 判断队列存储区的长度（如果为0，说明是互斥量，不进行处理）
2. 利用队列结构体的成员**pcReadFrom指针**，利用**memcpy函数**将指针的内容拷贝到**读取缓冲区pvBuffer**中（**==先移动指针，再拷贝==**）

<span style="color:#ff0000 !important;">注意：读指针 pcReadFrom 实际上指向的是“上一次读过的地方”（或者初始时的队尾）。</span>



------



**总结对比表**

| 操作          | 指针名称     | 指针含义                     | 操作顺序                     |
| :------------ | :----------- | :--------------------------- | :--------------------------- |
| **入队 (写)** | `pcWriteTo`  | ==指向**下一个空闲**位置==   | **先写**数据 -> **后移**指针 |
| **出队 (读)** | `pcReadFrom` | ==指向**上一次读过**的位置== | **先移**指针 -> **后读**数据 |









## 十五、 FreeRTOS信号量

### 1.基本认识（重要）



- **队列 & 信号量**

|              | 队列                                                         | 信号量                                                       |
| :----------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **核心目的** | ==**传数据**==                                               | ==**传状态 / 同步**==                                        |
| **本质**     | 数据管道                                                     | 计数器（或令牌）                                             |
| **数据携带** | **携带数据**（实实在在的内容）                               | **通常不携带数据**（只表示“有/无”或“数量”）                  |
| **内存分配** | <span style="color:#ff0000 !important;">**控制块** + **存储区**</span> | 仅分配<span style="color:#ff0000 !important;">**控制块**</span>，**无数据存储区** |
| **操作机制** | **拷贝数据**（入队/出队均涉及数据复制）                      | ==**修改计数器**uxMessagesWaiting==                          |



| 场景           | 应该用什么     | 例子                                                         |
| :------------- | :------------- | :----------------------------------------------------------- |
| **任务间通信** | **队列**       | 串口任务收到数据，发给处理任务。                             |
| **资源互斥**   | **互斥信号量** | ==两个任务共享同一外设资源==（两个任务都要用同一个 I2C 总线，防止打架）。 |
| **事件同步**   | **二值信号量** | ==两个任务进行同步==（中断通知任务：“数据准备好了，快去处理！”） |
| **资源管理**   | **计数信号量** | 有 5 个缓冲区，限制最多 5 个任务同时使用。                   |











### 2.二值信号量

#### 2.1使用流程【核心】

1. 创建二值信号量（<span style="color:#ff0000 !important;">初始值为0</span>），若希望一开始就有资源，需要创建完后立马释放（Give）一个信号量。
2. 获取（Take）
3. 释放（Give）







#### 2.2API使用



1.**==动态创建二值信号量==**

**函数：** `xSemaphoreCreateBinary()`

这个函数用来创建一个二值信号量，并返回一个句柄（Handle），后续所有操作都要用到这个句柄。

```c
// 创建一个二值信号量
SemaphoreHandle_t xBinSem = xSemaphoreCreateBinary();
```

**关键点：**

- **初始状态为 0**：创建后，信号量的值默认是 0（不可用）。这意味着任何任务如果立刻去获取它，都会被阻塞。
- **内存分配**：它会从 FreeRTOS 的堆中动态分配内存。如果内存不足，会返回 `NULL`。







**2. ==获取（Take）二值信号量==**

**函数：** `xSemaphoreTake(SemaphoreHandle_t xSemaphore, TickType_t xTicksToWait)`

这个函数用来尝试获取信号量。如果信号量是 1，就把它变成 0 并立即返回成功；如果信号量是 0，任务就会根据参数决定是等待还是立刻返回。

```c
// 无限期等待，直到获取到信号量
if (xSemaphoreTake(xBinSem, portMAX_DELAY) == pdTRUE) 
{
    // 成功获取信号量，可以开始处理数据了
    printf("收到信号，开始工作！\n");
}
```







**3. ==释放（Give）二值信号量==**

**函数：** `xSemaphoreGive(SemaphoreHandle_t xSemaphore)`

这个函数用来释放信号量，把它从 0 变成 1，表示“事件已发生”。

```c
// 释放信号量，通知等待的任务
xSemaphoreGive(xBinSem);
```









**4.==从中断中释放（Give from ISR==）**

**函数：** `xSemaphoreGiveFromISR(SemaphoreHandle_t xSemaphore, BaseType_t *pxHigherPriorityTaskWoken)`

这是一个**非常关键**的函数！因为中断上下文和普通任务不同，所以**绝对不能在中断里使用普通的 `xSemaphoreGive`**，必须使用这个带 `FromISR` 后缀的版本。

```c
void ADC_IRQHandler(void) { // 假设这是一个ADC中断
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    // 在中断中释放信号量
    xSemaphoreGiveFromISR(xBinSem, &xHigherPriorityTaskWoken);

    // 如果释放信号量唤醒了一个高优先级任务，这里必须进行上下文切换
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

**参数详解：**

- `pxHigherPriorityTaskWoken`：这是一个**输出参数**。如果释放信号量后，有一个更高优先级的任务被唤醒了，这个变量会被设置为 **`pdTRUE`**。`portYIELD_FROM_ISR` 宏会根据这个值来决定是否立即进行任务切换，确保高优先级任务能立刻运行。













### 3.计数型信号量

#### 3.1使用流程【核心】

1. 创建二值信号量（需要设定**最大值**和**初始值**）
2. 获取（Take）
3. 释放（Give）









#### 3.2API使用

**1. ==创建计数型信号量==**

**函数：** `xSemaphoreCreateCounting( uxMaxCount, uxInitialCount )`

和二值信号量不同，创建它时你需要告诉它两个关键信息：

1. **最大能数到几？** (`uxMaxCount`)
2. **一开始里面有几个？** (`uxInitialCount`)

```c
SemaphoreHandle_t xCountSem = xSemaphoreCreateCounting(10, 10);
```

**参数详解：**

- `uxMaxCount`：计数器的上限。防止你无限 `Give` 导致数据溢出。
- `uxInitialCount`：初始值。
  - 如果是**管理资源**（如缓冲区），通常设为和 `Max` 一样（表示资源全满/全空）。
  - 如果是用于**事件计数**（累积中断次数），通常设为 0。









**2. ==获取（Take）信号量==**

**函数：** `xSemaphoreTake(...)`

这个函数和二值信号量的用法**完全一样**，但含义略有不同。

```c
// 尝试获取一个资源（比如申请一个缓冲区）
// 如果计数值 > 0，则计数减 1，立即返回成功
// 如果计数值 = 0，则阻塞等待
if (xSemaphoreTake(xCountSem, portMAX_DELAY) == pdTRUE) {
    // 成功获取资源！
    // 此时信号量内部的计数值已经自动减 1 了
}
```







**3. ==释放（Give）信号量==**

**函数：** `xSemaphoreGive(...)`

同样，用法和二值信号量一样，但逻辑是“归还资源”。

```c
// 归还一个资源（比如用完缓冲区了）
// 计数值加 1
xSemaphoreGive(xCountSem);
```

**注意：** 如果计数值已经达到 `uxMaxCount`（最大值），再次 `Give` 会失败（返回 `pdFALSE`），因为这表示资源池已经满了，不能再塞了。







**4. ==中断中使用（Give from ISR）==**

**函数：** `xSemaphoreGiveFromISR(...)`

同样，中断里必须用带 `FromISR` 的版本。

```c
BaseType_t xHigherPriorityTaskWoken = pdFALSE;
xSemaphoreGiveFromISR(xCountSem, &xHigherPriorityTaskWoken);
portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
```









### 4.互斥信号量

#### 4.1使用流程【核心】

1. 创建互斥信号量（<span style="color:#ff0000 !important;">初始值为1，持有者为NULL</span>）
2. 任务A中**获取**，/* 业务代码 */，**释放**。
3. 任务B中**获取**，/* 业务代码 */，**释放**。

注意：

- ==锁持有者机制==，利用队列结构体中的**xMutexHolder**成员，类型为**任务句柄**。
- ==优先级继承机制==









#### 4.2API使用

互斥信号量的 API 和二值信号量非常像，但**行为逻辑**完全不同。

**1. ==创建互斥信号量==**

**函数：** `xSemaphoreCreateMutex()`

不需要像计数信号量那样设置最大值和初始值，因为它天生就是为了“独占”而生的。

```c
// 创建一个互斥信号量
// 内部自动初始化为 1 (有效/未锁定)，并且记录持有者为 NULL
SemaphoreHandle_t xMutex = xSemaphoreCreateMutex();
```

**关键点：**

- **固定为 1**：你不能创建“5 个互斥锁”，互斥量永远只能保护一个资源。
- **所有权机制**：内核内部会记录是哪个任务（Task Handle）持有了这把锁。









**2. ==获取（Take）互斥量==**

**函数：** `xSemaphoreTake(...)`

用法和之前一样，但多了“**优先级继承**”的底层动作。

```c
// 尝试获取锁
// 如果锁是空的，或者锁已经被“当前任务”持有（递归），则获取成功
// 如果锁被“别的任务”持有，则阻塞等待
if (xSemaphoreTake(xMutex, portMAX_DELAY) == pdTRUE) {
    // 成功进入临界区
    // 内核记录：持有者 = 当前任务
}
```







**3. ==释放（Give）互斥量==**

**函数：** `xSemaphoreGive(...)`

这是最容易出错的地方。

```
// 释放锁
// 内核检查：调用这个函数的任务，是不是锁的持有者？
xSemaphoreGive(xMutex);
```

**特殊行为：**

- **权限检查**：如果任务 B 试图释放任务 A 持有的锁，FreeRTOS 会报错（如果开启了配置检查）或者操作无效。







**4. 中断中使用？**

**答案：<span style="color:#ff0000 !important;">绝对禁止！</span>**

- **原因**：中断没有“任务上下文”，没有优先级，也没有“持有者”的概念。互斥量的“优先级继承”机制依赖于任务优先级，中断无法参与这个过程。
- **后果**：在中断里用互斥量会导致系统崩溃或逻辑错误。
- **替代**：如果在中断里要保护资源，通常只能关中断，或者使用二值信号量（但不推荐在中断里做复杂的资源保护）。











### 5.优先级继承

==**优先级继承**是**互斥信号量**独有的“超能力”。==

当**低优先级任务**持有了互斥锁，而**高优先级任务**因为想要这个锁被卡住时，系统会**临时把低优先级任务的优先级提升到和高优先级任务一样**。





#### 5.1“继承”时机（提升优先级）

**时机**：**由于低优先级任务持有锁，导致==高优先级任务==尝试获取锁失败，进入==阻塞态==的那一瞬间。**

- 过程

  1. 任务 L（低）持有互斥量。
  2. 任务 H（高）调用 `xSemaphoreTake()`。
  3. 内核发现锁被 L 占用了。
  4. 内核决定让 H 阻塞等待。
  5. **关键点**：内核检测到 H 的优先级 > L 的优先级。
  6. **动作**：内核**立即**修改任务 L 的控制块（TCB），将 L 的优先级数值修改为和 H 一样。
  7. **结果**：如果 L 正在运行，它继续保持运行（但现在它是高优先级了，M 抢不占它了）。

  

#### 5.2“取消继承”时机（恢复低优先级）

**时机**：**==低优先级任务==此时继承了高优先级，当它==释放锁==的那一瞬间（在 `xSemaphoreGive` 内部）。**

- 过程
  1. 任务 L（此时是高优先级）完成了工作，调用 `xSemaphoreGive()`。
  2. 内核检查是否有任务在等待这个锁。发现有任务 H 在等。
  3. 内核将锁的所有权移交给 H（H 从阻塞态变为就绪态）。
  4. **关键点**：因为 L 不再持有锁，它不再需要保护 H 的利益。
  5. **动作**：内核**立即**将 L 的优先级**恢复**为它原始的“基础优先级”（低优先级）。
  6. **结果**：此时 H 已经是就绪态且优先级最高（或者和 L 刚才一样高），调度器会立即切换去运行 H。









##  十六、FreeRTOS队列集

### 1.使用流程【核心】

- 创建一个**队列集**（初始化好能存放的队列数量）
- 创建**普通队列**或者**信号量**（并确认他们里面的资源是**空**的），将他们**添加到队列集**中。
- 在一个任务中调用xQueueSelectFromSet()，从任务集中读取消息。
  - 若有信号量到来，/* 执行业务代码 */，然后务<span style="color:#ff0000 !important;">**必要释放掉资源（信号量）**</span>













### 2.API使用

**1. ==创建队列集==**

**函数：** `xQueueCreateSet( uxEventQueueLength )`

**内部实现**：

- 申请两块内存
  - 队列**控制块**结构体
  - 队列**存储区**（注意，队列项的数据类型是**==队列结构体指针sizeof( Queue_t * )==**）

```c
// 创建一个队列集，假设我们要监听 2 个句柄（1个队列 + 1个信号量）
QueueSetHandle_t xQueueSet = xQueueCreateSet(2);
```

**参数详解：**

- `uxEventQueueLength`：队列集的长度。





------



**2. ==将队列/信号量加入队列集==**

**函数：** `xQueueAddToSet( xQueueOrSemaphore, xQueueSet )`

==**内部实现**【核心】：给要添加到队列集的队列，将队列结构体中的成员**pxQueueSetContainer**赋值，令其指向所属的队列集。==

```C
// 将普通队列加入队列集
BaseType_t xResult1 = xQueueAddToSet(xQueue, xQueueSet);

// 将信号量加入队列集
BaseType_t xResult2 = xQueueAddToSet(xBinarySem, xQueueSet);
```

**参数详解：**

- `xQueueOrSemaphore`：要加入的句柄（可以是队列，也可以是信号量）。

- `xQueueSet`：目标队列集句柄。

- 返回值

  pdPASS：表示成功；

  pdFAIL：表示失败。

  - **<span style="color:#ff0000 !important;">失败原因（重要）</span>**：
    - 信号量中的**资源数uxMessagesWaiting必须为0**。（比如**互斥信号量**的初始值为1，需要创建后立即先获取资源）
    - 普通队列的**pxQueueSetContainer必须指向为NULL**。（即<span style="color:#ff0000 !important;">一个普通队列只能属于一个队列集</span>）





------

**3. ==从队列集“读取”消息==**

**函数：** `xQueueSelectFromSet( xQueueSet, xTicksToWait )`



```c
QueueSetMemberHandle_t xActivatedMember;

// 阻塞等待，直到队列集中有成员发来消息
xActivatedMember = xQueueSelectFromSet(xQueueSet, portMAX_DELAY);

// 判断到底是哪个成员发来的
if (xActivatedMember == (QueueSetMemberHandle_t)xQueue) 
{
    // 1. 是队列发来的消息
    // 必须调用 xQueueReceive 把数据真正取走
    uint8_t data;
    xQueueReceive(xQueue, &data, 0); 
}
else if (xActivatedMember == (QueueSetMemberHandle_t)xBinarySem) 
{
    // 2. 是信号量发来的消息
    // 必须调用 xSemaphoreTake 把信号量“拿走”（清零）
    xSemaphoreTake(xBinarySem, 0);
}
```

**参数详解：**

- `xQueueSet`：要监听的队列集。
- `xTicksToWait`：超时时间。如果设为 `portMAX_DELAY`，任务会一直睡在这里，直到任意一个成员有消息。
- **<span style="color:#00b050 !important;">返回值</span>**：返回**具体的成员句柄**（<span style="color:#00b050 !important;">是哪一个队列或信号量触发了事件</span>）。如果返回 `NULL`，说明超时了且没人发消息。















## 十七、FreeRTOS事件标志组

### 1.使用流程【核心】

==使用场景：用于一对多或多对多的场景。（一个任务唤醒多个任务）==

- 创建一个事件标志组（本质是申请一个事件标志组结构体）
- 在**其他任务或中断中**调用 `xEventGroupSetBits()` 设置位。
- 在**需要被唤醒的任务中**调用 `xEventGroupWaitBits()` 等待刚刚设定好的特定的位。
  - 等待位置1后，阻塞解除了，执行业务代码。

注意：

<span style="color:#ff0000 !important;">	位数限制：**用户只能使用低 24位**（Bit0~Bit23），高8位被内核保留</span>









### 2.API使用

**1. ==创建事件标志组==**

**函数：** `xEventGroupCreate( void )`

**内部实现**：

- **申请一块内存**用于事件组控制块(`EventGroup_t`)
  - 包含 `uxEventBits`（记录当前哪些位被置位）。
  - 包含 `xTasksWaitingForBits`（等待该事件组唤醒的任务链表）。

```c
// 创建事件标志组
EventGroupHandle_t xEventGroup = xEventGroupCreate();
```

- 返回值：返回 `NULL` 表示创建失败（内存不足）。







**2. ==设置事件位（唤醒）==**

**函数：** `xEventGroupSetBits( xEventGroup, uxBitsToSet )`

**内部实现**【核心】：将 `uxEventBits` 指定的位置 1，然后遍历 `xTasksWaitingForBits` 链表，检查是否有任务的条件被满足。若满足，将任务从等待链表移除并加入就绪链表。

```c
// 设置 Bit0（例如：传感器就绪）
xEventGroupSetBits(xEventGroup, (1 << 0));

// 设置 Bit1（例如：网络就绪）
xEventGroupSetBits(xEventGroup, (1 << 1));
```

**参数详解：**

- `xEventGroup`：事件组句柄。
- `uxBitsToSet`：要置位的掩码。





**3. ==等待事件位（阻塞）==**

**函数：** `xEventGroupWaitBits( xEventGroup, uxBitsToWaitFor, xClearOnExit, xWaitForAllBits, xTicksToWait )`

**内部实现**【核心】：检查 `uxEventBits` 是否满足条件。若不满足，将当前任务的 TCB 加入 `xTasksWaitingForBits` 链表，并进入阻塞态。

```c
EventBits_t uxBits;

// 等待 Bit0 和 Bit1
uxBits = xEventGroupWaitBits(
            xEventGroup,        // 事件组句柄
            (1 << 0) | (1 << 1),// 等待的位（Bit0 和 Bit1）
            pdTRUE,             // 退出时自动清除位
            pdTRUE,             // 等待所有位（AND逻辑）
            portMAX_DELAY);     // 阻塞时间
```

**参数详解：**

- `xEventGroup`：事件组句柄。
- `uxBitsToWaitFor`：位掩码，指定要等待哪些位。
- `xClearOnExit`
  - `pdTRUE`：**<span style="color:#00b050 !important;">任务醒来后，自动清除被等待的位（推荐</span>）**。
  - `pdFALSE`：任务醒来后，位保持原样（需手动清除）。
- `xWaitForAllBits`
  - `pdTRUE`：**逻辑与（AND）**。所有指定位都置位才唤醒。
  - `pdFALSE`：**逻辑或（OR）**。任意一个指定位置位就唤醒。
- `xTicksToWait`：阻塞超时时间。







### 3.源码解读

**事件标志组结构体**

```c
typedef struct EventGroupDef_t
{
    EventBits_t uxEventBits;
    List_t xTasksWaitingForBits; 
	/* 省略条件编译成员 */
} EventGroup_t;
```

- 32位uxEventBits

- **列表xTasksWaitingForBits**：存放<span style="color:#ff0000 !important;">**因等待这个时间标志组而进入阻塞**</span>的任务TCB结构体中的**成员xEventListItem**。













## 十八、FreeRTOS任务通知

### 1.基本认识（重要）

FreeRTOS 的任务通知机制直接复用了 **任务控制块（TCB）中的两个成员**，没有额外的队列/信号量结构开销。

**==简单理解：本质上一系列API函数就是在操作`ulNotifiedValue`和`ucNotifyState`的值==**

- **速度快**：比信号量快约 **45%**（不需要访问全局队列结构，直接操作 TCB）。
- **内存省**：不需要创建信号量句柄，节省了信号量本身的 RAM 开销。
- **一对一**：任务通知只能用于“一对一”通信（中断/任务 -> 特定任务），而信号量可以是一对多。

```c
// 简化后的 TCB 相关成员（tasks.c 中）
typedef struct tskTaskControlBlock
{
    // ... 其他成员 ...  
    #if ( configUSE_TASK_NOTIFICATIONS == 1 )
        volatile uint32_t ulNotifiedValue[ configTASK_NOTIFICATION_ARRAY_ENTRIES ];
        volatile uint8_t ucNotifyState[ configTASK_NOTIFICATION_ARRAY_ENTRIES ];
    #endif
} tskTCB;
```

| 成员              | 作用                                | 对应状态                                                     |
| :---------------- | :---------------------------------- | :----------------------------------------------------------- |
| `ulNotifiedValue` | ==存储通知的**数值内容**==          | **计数型信号量时** = 计数值；<br />**位带操作时** = 位域；<br />**eSetValueWithOverwrite 时** = 任意 32 位值 |
| `ucNotifyState`   | ==记录通知的**状态机**，共3种状态== | `taskNOT_WAITING_NOTIFICATION`(0) /<br /> `taskWAITING_NOTIFICATION`(1) /<br /> `taskNOTIFICATION_RECEIVED` |

```c
typedef enum
{
    eNoAction = 0,            
    eSetBits,                 /* 事件标志组 */
    eIncrement,               /* 信号量 */
    eSetValueWithOverwrite,   /* 消息队列 */
    eSetValueWithoutOverwrite /* 消息队列 */
} eNotifyAction;
```















### 2.任务通知模拟信号量

#### 2.1使用流程【核心】

1. 发送端task1，调用`xTaskNotifyGive();` 
2. 接收端task2，调用`ulTaskNotifyTake();`









#### 2.2API使用

**1.** **==发送通知（释放信号量）==**

**函数：** `xTaskNotifyGive( xTaskToNotify )` 或 `vTaskNotifyGiveFromISR()`

**内部实现**：

- **直接操作TCB**：不需要额外的对象句柄。直接找到目标任务的任务控制块（TCB）。
- **计数增加**：将目标 TCB 中的 `ulNotifiedValue` 成员变量加 1（相当于信号量计数+1）。
- **状态更新**：如果目标任务正在等待通知（`taskWAITING_NOTIFICATION`），则将其从阻塞链表移除并加入就绪链表（唤醒任务）。

```c
// 发送通知给指定任务（模拟信号量 Give）
xTaskNotifyGive(xTaskToNotify); 
```

**参数详解：**

- `xTaskToNotify`：接收通知的目标任务句柄（必须是具体的某个任务）。







------

**2.** **==等待通知（获取信号量）==**

**函数：** `ulTaskNotifyTake( xClearCountOnExit, xTicksToWait )`

```c
uint32_t ulReturnedCount;

// 等待通知（模拟信号量 Take）
ulReturnedCount = ulTaskNotifyTake(
                    pdTRUE,             // 退出时计数值减 1（标准信号量行为）
                    portMAX_DELAY       // 阻塞时间
                  );
```

**参数详解：**

- xClearCountOnExit:
  - <span style="color:#ff0000 !important;">`pdTRUE`：**模拟信号量**。取走一个通知，计数值减 1。</span>
  - `pdFALSE`：**模拟事件标志**。只读不删，用于查询状态位。
- `xTicksToWait`：阻塞超时时间。
- <span style="color:#ff0000 !important;">**返回值**：返回减 1 之前的通知值（即：如果返回 5，说明当时积压了 5 个信号，现在剩 4 个）。</span>





------





### **3. 任务通知模拟消息队列**

#### **3.1 使用流程【核心】**

1. **发送端 Task1**：调用 `xTaskNotify()`，将具体的数据值（如按键值）**传给接收任务**。
2. **接收端 Task2**：调用  `xTaskNotifyWait()` 等待并获取数据。









------

#### 3.2 API使用

**1. ==发送通知（模拟消息发送）==**

**函数：** `xTaskNotify( xTaskToNotify, ulValue, eAction )`

```c
BaseType_t xResult;
uint32_t ulDataToSend = 100; // 假设要发送的数据

// 发送通知（模拟消息队列 Send）
xResult = xTaskNotify(
            xTaskToNotify,        // 接收任务句柄
            ulDataToSend,         // 要发送的具体数值
            eSetValueWithOverwrite// 动作：覆盖写入（或者 eSetValueWithoutOverwrite）
          );
```

**参数详解：**

- `xTaskToNotify`：接收通知的目标任务句柄。
- `ulValue`：**要传递的具体数据值（例如按键值、传感器读数）**。
- `eAction`:
  - `eSetValueWithOverwrite`：**强制写入**。不管接收方读没读，直接更新为新值（适合“最新状态”同步）。
  - `eSetValueWithoutOverwrite`：**不覆盖写入**。如果接收方还没读走旧数据，发送会失败（返回 pdFAIL），模拟“队列满”。











------

**2. ==等待通知（模拟消息接收）==**

**函数：** `xTaskNotifyWait( ulBitsToClearOnEntry, ulBitsToClearOnExit, pulNotificationValue, xTicksToWait )`

```c
uint32_t ulReceivedValue;
BaseType_t xResult;

// 等待通知（模拟消息队列 Receive）
xResult = xTaskNotifyWait(
            0x00,                 // 入口时：不清除数值
            0xFFFFFFFF,           // 出口时：清除数值
            &ulReceivedValue,     // 【关键】用于存放接收到的数据
            portMAX_DELAY         // 阻塞时间
          );

if(xResult == pdPASS)
{
    // 成功接收到数据，ulReceivedValue 中就是发送端传来的值
    printf("Received: %d", ulReceivedValue);
}
```

**参数详解：**

- `ulBitsToClearOnEntry`：进入函数时清除哪些位（通常设为 0，保留数据）。
- ulBitsToClearOnExit：退出函数时清除哪些位。
  - `0xFFFFFFFF`：<span style="color:#ff0000 !important;">**清除所有位**</span>，并将通知状态重置为“未收到”，准备接收下一次通知。
- `pulNotificationValue`：**<span style="color:#ff0000 !important;">输出参数</span>**。函数会将接收到的 `ulNotifiedValue` 存入这个指针指向的变量。
- `xTicksToWait`：阻塞超时时间。
- 返回值
  - `pdPASS`：成功接收到通知。
  - `pdFAIL`：超时，未接收到通知。







------



### 4.任务通知模拟事件标志组实验

#### 4.1使用流程【核心】

1. **发送端 Task1**：调用 `xTaskNotify()`，**==使用 `eSetBits` 模式==**，将按键对应的 **位掩码** 发送给 Task2。
2. **接收端 Task2**：调用 `xTaskNotifyWait()`，阻塞等待特定的 **位掩码** 被置位。







------



#### 4.2API使用

**1. ==发送通知（设置事件位）==**

**函数：** `xTaskNotify( xTaskToNotify, ulValue, eAction )`

**内部实现**：

- **直接操作TCB**：找到目标任务的 TCB。
- 位操作
  - 当 `eAction` 参数为 `eSetBits` 时，执行 **按位或（OR）** 运算：`TCB->ulNotifiedValue |= ulValue`。
  - 这意味着：**只会把指定的位变成 1，不会影响其他位的状态**
- **唤醒机制**：如果目标任务正在等待这些位，则将其唤醒。

```c
// 模拟发送 Bit0 (例如按键1)
xTaskNotify(
    xTaskToNotify,    // 接收任务句柄 (Task2)
    (1 << 0),         // 要置位的掩码 (Bit0)
    eSetBits          // <span style="color:#ff0000 !important;">关键：按位设置，而不是覆盖</span>
);

// 模拟发送 Bit1 (例如按键2)
xTaskNotify(
    xTaskToNotify,    // 接收任务句柄 (Task2)
    (1 << 1),         // 要置位的掩码 (Bit1)
    eSetBits          // 关键：按位设置
);
```

**参数详解：**

- `xTaskToNotify`：接收通知的目标任务句柄。
- `ulValue`：**位掩码**。你想把哪一位设为 1，就传对应的二进制值（如 `0x01`, `0x02`, `0x04`）。
- `eAction`：**==必须使用 `eSetBits`。这是模拟事件标志组的核心。==**







------

**2. ==等待通知（获取事件位）==**

**函数：** `xTaskNotifyWait( ulBitsToClearOnEntry, ulBitsToClearOnExit, pulNotificationValue, xTicksToWait )`

```c
uint32_t ulNotifiedValue;

// 等待任意一个按键事件 (Bit0 或 Bit1)
xTaskNotifyWait(
    0x00,               // 进入等待前不清除任何位
    0xFFFFFFFF,         // <span style="color:#ff0000 !important;">退出等待后清除所有位（防止重复处理）</span>
    &ulNotifiedValue,   // 用于接收当前的通知值（包含了是哪个位被置位了）
    portMAX_DELAY       // 阻塞时间
);

// 此时可以根据 ulNotifiedValue 判断具体是哪个键按下了
if(ulNotifiedValue & (1 << 0)) { /* 处理按键1 */ }
if(ulNotifiedValue & (1 << 1)) { /* 处理按键2 */ }
```

**参数详解：**

- `ulBitsToClearOnEntry`：在进入阻塞等待 **之前**，要先清除哪些位？==**通常填 0x00（不清除）。**==
- ulBitsToClearOnExit：在函数返回（被唤醒） 之后，要自动清除哪些位？
  - ==填 0xFFFFFFFF：**推荐**==。表示处理完一次后，把所有标志位都清零，准备下一次检测。
  - 填 `0x00`：不清除，下次进来还能读到这个事件。
- `pulNotificationValue`：**<span style="color:#ff0000 !important;">输出参数</span>**。函数返回时，会把当前的 `ulNotifiedValue` 存入这个变量，**<span style="color:#ff0000 !important;">你可以用它来判断具体是哪个位触发了事件</span>。**
- `xTicksToWait`：阻塞超时时间。











## 十九、FreeRTOS软件定时器

### 1.基本认识（重要）

**工作框图**：

![image-20260516102851286](FreeRTOS入门学习笔记.assets/image-20260516102851286.png)







### 2.软件定时器结构体

```c
typedef struct tmrTimerControl
{
    const char * 			pcTimerName;                   /* 定时器名字，调试用 */
    ListItem_t 				xTimerListItem;                /* 链表节点，内核用来管理定时器 */
    TickType_t 				xTimerPeriodInTicks;           /* 定时周期，单位是 tick */
    void * 					pvTimerID;                     /* 定时器 ID */
    TimerCallbackFunction_t pxCallbackFunction; 		   /* 回调函数 */
    #if ( configUSE_TRACE_FACILITY == 1 )
        UBaseType_t uxTimerNumber;              		   /* 跟踪工具分配的编号 */
    #endif
    uint8_t 				ucStatus;                      /* 状态位：是否静态分配、是否激活等 */
} xTIMER;
```







### 3.使用流程【核心】

**先配置FreeRTOSConfig.h的宏定义：**

```c
/* 软件定时器配置区 */
#define configUSE_TIMERS				1									/* 启用软件定时器功能 */
#define configTIMER_TASK_PRIORITY		(configMAX_PRIORITIES - 1)			/* 软件定时器任务优先级 */
#define configTIMER_QUEUE_LENGTH		10									/* 命令队列的长度(单位：字) */
#define configTIMER_TASK_STACK_DEPTH	( configMINIMAL_STACK_SIZE * 2 )	/* 软件定时器任务栈深度 */
```

1. **创建定时器**：在 `start_task` 中调用 `xTimerCreate`，生成**定时器句柄**。
2. **控制定时器**：调用 `xTimerStart` 或 `xTimerStop`。
3. **编写回调函数**：编写定时器时间到后要执行的逻辑。

**<span style="color:#ff0000 !important;">注意事项：在定时器回调函数中不得调用延时或者接受信号量队列等==阻塞==任务的函数！</span>**







小技巧：一般可以在业务任务中开启软件定时器，然后接收任务通知或者信号量等，以此阻塞住任务，然后在软件定时器的回调函数中去释放信号量资源，这样就能简单实现控制了。

```c
void vBusinessTask(void *pv)
{
    while (1) 
    {
        xTimerStart(xTimer, 0);      
        // 等通知
        uint32_t notify = ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        
    }
}

void vTimerCallback(TimerHandle_t xTimer)
{
    // 直接通知业务任务
    xTaskNotifyGive(xBusinessTaskHandle);
}
```













### 4.API使用

**1. ==创建定时器==**

- **函数：** `xTimerCreate()`

- **参数解析**:

  - `pcTimerName`**：名字**

    `xTimerPeriodInTicks`**：<span style="color:#ff0000 !important;">周期时间</span>**

    `uxAutoReload`**：<span style="color:#ff0000 !important;">模式选择</span>**

    - **`pdFALSE` (0)**：**单次模式**。
    - **`pdTRUE` (1)**：**周期模式**（自动重载）。

    `pvTimerID`**：ID 号**

    - **含义**：给定时器分配一个数字或指针 ID。
    - **作用**：当你在回调函数里不知道是“哪个定时器”触发了回调时，可以用这个 ID 来区分。

    `pxCallbackFunction`**：<span style="color:#ff0000 !important;">回调函数</span>**

    - **含义**：时间到了之后，系统自动调用的函数指针。
    - **注意**：这个函数不能是 `void func(void)`，必须符合 FreeRTOS 规定的格式：`void func(TimerHandle_t xTimer)`。

- <span style="color:#ff0000 !important;">返回值： TimerHandle_t（定时器句柄）</span>

**代码示例：**

```c
// 定义句柄
TimerHandle_t OneShotTimer;   // 单次定时器
TimerHandle_t AutoTimer;      // 周期定时器

// 创建单次定时器 (1秒后触发一次)
OneShotTimer = xTimerCreate(
    "OneShot", 
    pdMS_TO_TICKS(1000),      // 使用宏将毫秒转换为Tick
    pdFALSE,                  // 单次模式
    0, 
    vOneShotCallback          // 绑定回调函数
);

// 创建周期定时器 (500ms触发一次)
AutoTimer = xTimerCreate(
    "AutoReload", 
    pdMS_TO_TICKS(500), 
    pdTRUE,                   // 周期模式
    0, 
    vAutoReloadCallback 
);
```



------





**2. ==启动定时器==**

**函数：** `xTimerStart()`
**作用：** 发送命令给定时器服务任务，开始倒计时。

```c
xTimerStart(AutoTimer, 0); 
```



------



**3. ==停止定时器==**

**函数：** `xTimerStop()`
**作用：** **取消当前倒计时 + ==状态归零==。**

```c
xTimerStop(AutoTimer, 0);
```



------



**4. ==定时器回调函数==**

**定义：** 这是一个函数指针类型，你的函数必须符合这个格式。

```c
void vAutoReloadCallback(TimerHandle_t xTimer)
{
    // 这里的代码运行在“定时器服务任务”的上下文中
    // 绝对不能调用 vTaskDelay() 或阻塞型 API
    printf("定时器时间到！\r\n");
}
```















## 二十、FreeRTOS低功耗模式

### 1.基本认识（重要）

在FreeRTOS中的Tickless主要使用的是睡眠模式：

**==Tickless低功耗模式的本质是通过调用指令 WFI 实现睡眠模式！==**

- 进入睡眠模式： WFI 指令(__WFI )、WFE 指令(__WFE) 。
- 退出睡眠模式：任何中断或事件都可以唤醒睡眠模式。





**<span style="color:#ff0000 !important;">在什么时机进入睡眠模式呢？【核心理解】</span>**

FreeRTOS中由于Systick每次中断都会唤醒单片机，因此需要在合适的时候，**调整Systick的中断时间**。

因为FreeRTOS中空闲任务的占用时间最长，因此

- **可以在本该空闲任务执行的期间，让MCU 进入相应的低功耗模式；**
- 当其他任务准备运行的时候，唤醒MCU退出低功耗模式。

**<span style="color:#ff0000 !important;">（注意事项：运行低功耗需要满足以下条件，当前空闲任务正在运行，所有其他任务处在挂起状态或阻塞状态。）</span>**













### 2.使用流程【核心】

1. 在FreeRTOSConfig.h文件中配置下列宏

```c
/* Tickless 低功耗模式配置 */
#define configUSE_TICKLESS_IDLE                 1						//低功耗开启
#define configEXPECTED_IDLE_TIME_BEFORE_SLEEP   2						//最小睡眠时间(单位：系统节拍tick)
#define configPRE_SLEEP_PROCESSING(x)   		PRE_SLEEP_PROCESSING(x)	//睡前处理函数(需重新实现)
#define configPOST_SLEEP_PROCESSING(x)  		POST_SLEEP_PROCESSING(x)//睡醒处理函数(需重新实现)
```

2. 在管理低功耗的文件中重写函数`PRE_SLEEP_PROCESSING`和`POST_SLEEP_PROCESSING`。

























## 二十一、FreeRTOS内存管理

### 1.基本认识

| 堆方案         | 核心特性 (分配/释放)        | 碎片处理机制                                                 | 典型应用场景                                        |
| :------------- | :-------------------------- | :----------------------------------------------------------- | :-------------------------------------------------- |
| **heap_1**     | **只分配，不释放**          | 无碎片（因为不释放）                                         | 系统启动后任务/队列永不删除的极简设备               |
| **heap_2**     | 支持分配和释放              | <span style="color:#ff0000 !important;">**不合并**相邻空闲块，易产生碎片</span> | 频繁创建/删除**固定大小**内存块的旧项目（已淘汰）   |
| **heap_3**     | 封装标准 C 库 `malloc/free` | 依赖底层库，不可控，非实时                                   | 跑在 Linux/ESP-IDF 等有完善操作系统的平台           |
| ==**heap_4**== | 支持分配和释放              | ==**自动合并**相邻空闲块，大幅减少碎片==                     | ==**绝大多数通用嵌入式项目（官方默认首选）**==      |
| **heap_5**     | 同 heap_4，但支持多块内存   | 自动合并，且能跨越不连续内存区                               | 需要同时使用片内 RAM + 外扩 SRAM/SDRAM 的大内存场景 |















### 2.heap4.c讲解【核心】

**==内存结构体==**共有2中成员

```c
typedef struct A_BLOCK_LINK
{
    struct A_BLOCK_LINK * pxNextFreeBlock; 	/* 指向下一个空闲内存块的首地址 */
    size_t xBlockSize;                      /* 内存块的大小 */
} BlockLink_t;
```



****

**==申请空间前后对比图==**

![image-20260516161630423](FreeRTOS入门学习笔记.assets/image-20260516161630423.png)



**==内存合并机制讲解：==**

heap4.c中将多个内存块按照**地址的大小**进行了排序，如果有相邻的就可以合并，防止出现内存碎片。

实质上就是里面维护了一个链表，各个内存块的地址的大小顺序进行排列，以此来合并相邻块。

同时**内存的分配方式**也是按照从前往后进行扫描，**扫描到首个满足要申请的空间的内存块，就完成申请**。**<span style="color:#ff0000 !important;">（不同于heap2.c，按照的是内存块的块的大小排序的）</span>**







------



### 3.API使用

**1. ==申请动态内存==**

**函数：** `pvPortMalloc( xWantedSize )`

```c
void *pvBuffer;
size_t xBufferSize = 1024; // 假设要申请 1KB 的缓冲区

// 从 FreeRTOS 堆中申请内存
pvBuffer = pvPortMalloc(xBufferSize);

if (pvBuffer != NULL) 
{
    printf("申请成功");
} 
else 
{
    printf("申请失败");
}
```

**参数详解：**

- `xWantedSize`：**想要申请的内存字节数**。系统会自动在此基础上加上一个微小的头部信息（用于记录块大小和状态位）。
- **返回值**：返回一个 `void *` 类型的指针。如果堆空间充足，返回指向新分配内存块的指针；如果空间不足，则返回 `NULL`。







------

**2. ==释放动态内存==**

**函数：** `vPortFree( pv )`

```c
// 假设 pvBuffer 是之前通过 pvPortMalloc 成功申请到的指针
if (pvBuffer != NULL) {
    vPortFree(pvBuffer); // 将内存块归还给 FreeRTOS 堆
    pvBuffer = NULL;     // 良好的编程习惯：释放后将指针置空，防止野指针
}
```

**参数详解：**

- `pv`：<span style="color:#ff0000 !important;">**指向需要释放的内存块的指针**。该指针必须是之前通过 pvPortMalloc 获取的。</span>
- **底层机制**：调用此函数后，系统不仅会标记该块为空闲，还会自动触发“相邻空闲块合并”机制（即你之前理解的向前向后合并），有效防止内存碎片化。







------

**3. ==获取当前剩余堆大小==**

**函数：** `xPortGetFreeHeapSize( void )`

```c
size_t xFreeBytes = xPortGetFreeHeapSize();
printf("当前剩余堆内存: %d 字节\n", (int)xFreeBytes);

//或
printf("当前剩余堆内存: %d 字节\n", xPortGetFreeHeapSize());
```

**参数与返回值详解：**

- **返回值**：返回当前堆中所有空闲块的总字节数。







------

**4. ==获取历史最小剩余堆大小==**

**函数：** `xPortGetMinimumEverFreeHeapSize( void )`

```c
// 获取系统从启动至今，堆内存剩余量的历史最低值
size_t xMinFreeBytes = xPortGetMinimumEverFreeHeapSize();
printf("历史上堆内存最紧张时还剩: %d 字节\n", (int)xMinFreeBytes);

//或
printf("历史上堆内存最紧张时还剩: %d 字节\n", xPortGetMinimumEverFreeHeapSize());
```

**参数与返回值详解：**

- **返回值**：返回系统自启动以来，堆内存剩余量曾经达到的**最小值**。





------

**5. ==内存申请失败的钩子（回调）==**

**函数：** `vApplicationMallocFailedHook( void )`

```c
// 注意：这不是由用户主动调用的函数，而是由系统在 malloc 失败时自动触发的回调
void vApplicationMallocFailedHook(void) {
    // 在这里加入断点、点亮故障LED或打印致命错误日志
    printf("致命错误：动态内存申请失败！\n");
    
    // 通常在这里进入死循环或重启系统，防止程序在异常状态下继续跑飞
    for(;;); 
}
```

**参数与配置详解：**

- **作用**：当 `pvPortMalloc` 无法满足申请需求（返回 `NULL`）时，FreeRTOS 会自动调用这个钩子函数。
- **开启方式**：需要在 `FreeRTOSConfig.h` 配置文件里，将宏 `configUSE_MALLOC_FAILED_HOOK` 定义为 `1` 才能生效。它是开发阶段排查内存溢出问题的最后一道防线。







































