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

