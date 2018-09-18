Welcome to the config-expansions wiki!
这是我第一次在git上写东西，记录下这些东西，可能会存在一些理解上的错误，希望通过不断地学习提升自己。

## **目的**
config-expansions 是我模仿spring cloud config自定义以redis作为数据源实现的,
通过在spring cloud config的基本上加上Redis的实现来学习spring cloud config的实现原理和深入学习它的代码实现。
spring cloud config server支持:git,file,jdbc,vault；这些作为后端在spring cloud 的文档中都有说明

## **spring cloud config server-redis backend的使用**
1.包引用

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-config-server</artifactId>
    </dependency>
2.通过spring.profiles.active=redis指定对应的配置
3.配置redis的相关信息

    #Redis数据库索引（默认为0）
    spring.redis.database=0  
    #Redis服务器地址
    spring.redis.host=127.0.0.1
    #Redis服务器连接端口
    spring.redis.port=6379  
    #Redis服务器连接密码（默认为空）
    spring.redis.password=
4.在Application中添加对应的注解@EnableCustomConfigServer（这个注解是自定义的，为了启动redis）

    @SpringBootApplication
    @EnableCustomConfigServer
    //@EnableConfigServer
    public class ConfigStudyApplication {
        public static void main(String[] args) {
            ConfigurableApplicationContext run = SpringApplication.run(ConfigStudyApplication.class, args);
        }
    }

## spring cloud config源码分析
在学习的过程中，带着问题去学习

 > 问题1：spring cloud config server 怎么启用配置的

   通过@EnableConfigServer去启用 config server

    @Target({ElementType.TYPE})
    @Retention(RetentionPolicy.RUNTIME)
    @Documented
    @Import({ConfigServerConfiguration.class})
    public @interface EnableConfigServer {
    }

当应用通过@EnableConfigServer去注释时，它会能过@Import导入ConfigServerConfiguration，我们来看一下ConfigServerConfiguration的代码：

    @Configuration
    public class ConfigServerConfiguration {
        public ConfigServerConfiguration() {}
        @Bean
        public ConfigServerConfiguration.Marker enableConfigServerMarker() {
            return new ConfigServerConfiguration.Marker();
        }
        class Marker {
            Marker() {
            }
        }
    }

从上面的代码看出了什么？EnableConfigServer导入之后就是为了定义一个内部类，然后通过@Bean将它加载到容器中。而Marker里面什么都没有实现，它有什么用呢？其实Marker在这里只是作为一个标记，spring框架里很多地方都用了这种实现方式，通过Marker，我们查找该类可以看到如下的一个类：
    
    @Configuration
    @ConditionalOnBean({Marker.class})
    @EnableConfigurationProperties({ConfigServerProperties.class})
    @Import({EnvironmentRepositoryConfiguration.class, CompositeConfiguration.class,ResourceRepositoryConfiguration.class,ConfigServerEncryptionConfiguration.class, ConfigServerMvcConfiguration.class})
    public class ConfigServerAutoConfiguration {
        public ConfigServerAutoConfiguration() {
        }
    }

所以`Marker`才是`@EnableConfigServer`的关键。在这个类里面有一个注解叫`@ConditionalOnBean`（通过字面意思我们就可以看出，这个注解表示，当满足Bean已经在容器中时，会生效），而且Marker在上一个类被@Import时就被加载到容器中。另外在类的上面还有`EnableConfigurationProperties`，`@Import`两个注解。而`ConfigServerProperties`：它config对应的配置类

 > 问题2：spring cloud config server 是怎么去指定配置中心的后端

从`ConfigServerAutoConfiguration`中可以看到它导入了以下几个类：

`EnvironmentRepositoryConfiguration.class`-> 

`CompositeConfiguration.class`->

`ResourceRepositoryConfiguration.class`->

`ConfigServerEncryptionConfiguration.class`-> 

`ConfigServerMvcConfiguration.class`->

 > 问题3：spring cloud config server 为什么默认是git

 > 问题4：spring cloud config client 是怎么去获取配置信息的




