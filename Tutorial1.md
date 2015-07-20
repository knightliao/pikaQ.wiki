Tutorial 1 可靠消息组件使用（上游）
=======

这里以 pikaq-demos/pikaq-web-demo 某个程序片段为例，详细介绍了一个 分布式事务 的简单示例程序（仅显示上游producer的做法）。

假设，我们在处理在线订单业务，通常情况下，我们会在本地生成一个订单，然后将此订单通过消息传递给下游进行处理。

**本教程将以两个部分来进行**，

- 第一部分讲解正常情况下（不使用PikaQ，使用原生的RabbitMq）的写法，这是我们以前常做的事情。我们还会指出这种做法存在的问题。
- 第二部分，会在第一部分的基础上，使用PikaQ来进行处理，我们会解释，为什么 PikaQ 是安全的，一致性的。

# 第一部分：使用 原生 rabbitmq 来做订单处理 #

## 步骤一：RabbitMQ 基本配置

    <!-- config for connection factory-->
    <bean id="connectionFactory"
          class="org.springframework.amqp.rabbit.connection.CachingConnectionFactory">
        <constructor-arg value="${host}"/>
        <constructor-arg value="${port}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
        <property name="channelCacheSize" value="25"/>
    </bean>

    <!-- config for broker-->
    <rabbit:admin connection-factory="connectionFactory"/>

    <!-- convert: json-->
    <bean id="jsonConverterWithDefaultType"
          class="org.springframework.amqp.support.converter.JsonMessageConverter">
    </bean>

    <!-- message sender -->
    <rabbit:template id="template" message-converter="jsonConverterWithDefaultType"
                     connection-factory="connectionFactory" retry-template="retryTemplate"/>
    <bean id="retryTemplate" class="org.springframework.retry.support.RetryTemplate">
        <property name="backOffPolicy">
            <bean class="org.springframework.retry.backoff.ExponentialBackOffPolicy">
                <property name="initialInterval" value="500"/>
                <property name="multiplier" value="10.0"/>
                <property name="maxInterval" value="10000"/>
            </bean>
        </property>
    </bean>
    
其中，${host} ${port} ${username} ${password} 配置文件中提供

## 步骤二：rabbitmq 发送器 ##

### 配置

    <!-- rabbitmq: message sender gateway-->
    <bean class="com.baidu.pikaq.client.producer.gateway.impl.RabbitQGatewayDefaultImpl">
        <property name="rabbitTemplate" ref="template"/>
    </bean>
    
### 发送器代码
    
    RabbitQGateway.java: 
    
        public interface RabbitQGateway {
        
            void send(String exchange, String routeKey, Object data);
        }
        
    RabbitQGatewayDefaultImpl.java:

        public class RabbitQGatewayDefaultImpl extends RabbitGatewaySupport implements RabbitQGateway {
        
            protected final Logger LOGGER = LoggerFactory.getLogger(RabbitQGatewayDefaultImpl.class);

            @Override
            public void send(String exchange, String routeKey, Object data) {
        
                //
                final String correlation;
                correlation = UUID.randomUUID().toString();
        
                // exchange
                getRabbitTemplate().setExchange(exchange);
                getRabbitTemplate().convertAndSend(routeKey, data, new MessagePostProcessor() {
        
                    public Message postProcessMessage(Message message) throws AmqpException {
                        try {
                            message.getMessageProperties().setCorrelationId(correlation.getBytes("UTF-8"));
                        } catch (Exception e) {
                            throw new AmqpException(e);
                        }
        
                        return message;
                    }
                });
            }
        }

这里包括了接口和实现，使用RabbitMq的实现

## 步骤三：业务代码 ##

    @Autowired
    private RabbitQGateway rabbitQGateway;

    @Transactional(propagation = Propagation.REQUIRED, rollbackFor = RuntimeException.class)
    @Override
    public Campaign createWithConsumerError(String name, BigDecimal price) {

        // db
        Campaign campaign = campaignDao.create(name, price);

        // send message
        rabbitQGateway.send(MessageConstants.DEFAULT_EXCHANGE, MessageConstants.ROUTE_KEY_CONSUMER_ERROR,
                               CampaignPikaMessageConverter.convert2PikaMessage(campaign));
    }
    
在这里，我们先写到数据库，然后再写到Q里。

注意，这里必须要有 @Transactional 事务控制。

正常情况下，这种写法，基本可以保证 事务正确。

## 分析 漏洞 ##

如果 步骤三 中写业务代码时，出现以下异常情况：

    @Autowired
    private RabbitQGateway rabbitQGateway;

    @Transactional(propagation = Propagation.REQUIRED, rollbackFor = RuntimeException.class)
    @Override
    public Campaign createWithConsumerError(String name, BigDecimal price) {

        // db
        Campaign campaign = campaignDao.create(name, price);

        // send message
        rabbitQGateway.send(MessageConstants.DEFAULT_EXCHANGE, MessageConstants.ROUTE_KEY_CONSUMER_ERROR,
                               CampaignPikaMessageConverter.convert2PikaMessage(campaign));
                               
        // 这里出现了异常
        throw new RuntimeException("oh ... something wrong...");
    }
    
也就是说，在提交本地事务(@Transactional)之前，出现了异常。

这会导致：消息发送了，但是本地事务未能提交成功。

从而导致了事务不一致性。

# 第二部分：使用 PikaQ 来做订单处理 #

## 步骤一：RabbitMQ 基本配置

同第一部分

## 步骤二：rabbitmq 发送器 ##

### 配置

    <!-- pikaq: message sender gateway-->
    <bean class="com.baidu.pikaq.client.producer.gateway.impl.PikaQGatewayDefaultImpl">
        <property name="rabbitTemplate" ref="template"/>
    </bean>
    
## 步骤三：使用 pikadata 安全机制 使用

可参见：[https://github.com/knightliao/pikaQ/wiki/Tutorial2](https://github.com/knightliao/pikaQ/wiki/Tutorial2)
    
## 步骤四：业务代码 ##

    @Autowired
    private PikaQGateway pikaQGateway;

    @Transactional(propagation = Propagation.REQUIRED, rollbackFor = RuntimeException.class)
    @Override
    public Campaign createWithConsumerErrorPikaQStrong(String name, BigDecimal price) {
    
        // db
        Campaign campaign = campaignDao.create(name, price);
    
        // send message
        pikaQGateway.send(MessageConstants.DEFAULT_EXCHANGE, MessageConstants.ROUTE_KEY_CONSUMER_ERROR,
                             CampaignPikaMessageConverter.convert2PikaMessage(campaign));
    }
    
可见，这里和正常情况下 发送 rabbitmq 消息没有什么两样。

## 一致性分析

在第一部分中的步骤三中，出现的不一致问题，使用pikaq后不会发生。

消息发送不成功，订单也不会创建成功。
