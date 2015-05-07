pikajob 详细设计文档
=======

本文档主要阐述了pikajob 的设计。

## 设计 ##

### 整体设计 ###

![](http://ww3.sinaimg.cn/mw1024/60c9620fjw1ep5i88mshtj21d40rvdja.jpg)

**描述：**

- 业务系统处理（Web系统）
    - A1.业务系统收到请求（job），并进行业务处理
    - A2.业务系统直接返回请求
    - A3.将消息(job)传递给pikajob
    - A4.pikajob将消息(job)存储在Q里
    - A5-A6.pikajob将消息(job)推送给业务系统的callback. 
        - 不管callback是不是幂等的，pikajob均保证只调用callback一次。
        - pikajob会记录此job的执行状态（未执行、执行中、重试中、执行完成-错误、执行完成-成功...etc..）
- 查询job状态
    - B1.业务系统收到查询job请求
    - B2.pikajob-web提供统一的job查询接口
- 提供统一pikajob管理
    - C1.管理员可以创建队列Q
    - 可以查询所有job的执行状态

在实际应用中，controller/service 与 callback 可以在同一个业务系统（同一个spring容器）里，亦可以在不同的业务系统里。

## pikajob-client 设计 ##

![http://ww1.sinaimg.cn/bmiddle/60c9620fjw1ep5iashchqj20wd0mv0ut.jpg](http://ww1.sinaimg.cn/bmiddle/60c9620fjw1ep5iashchqj20wd0mv0ut.jpg)

**描述：**

在这里，我们将一个任务 统称为 job.

大家都知道，使用消息队列的一个问题是 在以下情景下均会导致 任务被重复执行：

- 消费者在接到消息以后还没来得及返回ACK就断开了连接，消息服务器会重传该消息给下一个订阅者
- 消费者在接到消息以后返回ACK，由于某种原因，ACK没有成功的抵达RabbitMQ。消息服务器会重传该消息给下一个订阅者

在许多业务场景下，需要很多“幂等”的job，这些job的特点是不能被重复执行。这就要求，消息处理的进度与消息处理的业务逻辑必须在同一个事务里。

**解决：**

pikajob-client目标就是要保证幂等的job不能被重复执行。

为了达成这个目标，对于要求幂等的任务，pikajob 采用redis事务 来保证 订阅同个消息的 多个client能按以下方式来执行：

- 任务时间点，不会存在多个job同时执行
- 已经处理成功的job不会再被重复执行
- 支持不断重试处理失败的job机制 

### PikaJob-Status定义 ###

- 初始化
- 处理中
- 处理成功
- 处理失败
    - 业务失败
    - 超时
    
### 极端情况 ###

如果client在执行业务后（执行数据库操作），在return结果前挂机。此时pikajob会重新推送任务给此client. client在
收到消息后则会重新执行此操作，从而导致重复执行。

这种情况比较极端，解决办法是：client必须让 return与业务执行 在同一个DB事务里来执行。

