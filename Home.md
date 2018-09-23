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

从`ConfigServerAutoConfiguration`中可以看到它导的`EnvironmentRepositoryConfiguration.class`类：

 它主要是定义了5个不同的环境（通过`spring.profiles.active=`可以指定），分别是JDBC、Vault、Svn、Native、Git和Default，其实这几个环境的实现基本差不多，所以只对jdbc进行分析：

    @Configuration
    @Profile({"jdbc"})
    @ConditionalOnClass({JdbcTemplate.class})
    class JdbcRepositoryConfiguration {
        JdbcRepositoryConfiguration() {
        }

        @Bean
        @ConditionalOnBean({JdbcTemplate.class})
        public JdbcEnvironmentRepository jdbcEnvironmentRepository(JdbcEnvironmentRepositoryFactory factory, JdbcEnvironmentProperties environmentProperties) {
            return factory.build(environmentProperties);
        }
    }
`@Profile({"jdbc"})`-->该注解表示，当环境为`jdbc`时，执行以下代码，所以当`spring.profiles.active=jdbc`时，spring 会运行这段代码

`@ConditionalOnClass({JdbcTemplate.class})`-->同时也要满足JdbcTemplate该类存在时

`@ConditionalOnBean({JdbcTemplate.class})`-->JdbcTemplate对应的Bean已经存在容器中时

当满足以上条件时，就能JdbcEnvironmentRepositoryFactory这个工厂类去创建对应的EnvironmentRepository，到这里 Config 的数据源都已经指定好了，然后 Server 端就可以通过 findOne 方法去获取对应的配置信息，但是在这里要注意的是，server 端的查询语句sql是怎么来的呢？

从spring cloud config的官方文档，我们可以看到,通过`spring.cloud.config.server.jdbc.sql`可以配置对应的查询语句，默认情况下是`SELECT KEY, VALUE from PROPERTIES where APPLICATION=? and PROFILE=? and LABEL=?`，那么从代码层面它又是怎么实现的呢？回到`EnvironmentRepositoryConfiguration`类，其实在该类的已经加了`@EnableConfigurationProperties({SvnKitEnvironmentProperties.class, JdbcEnvironmentProperties.class, NativeEnvironmentProperties.class, VaultEnvironmentProperties.class})`注释，`JdbcEnvironmentProperties`-->默认情况下`sql = "SELECT KEY, VALUE from PROPERTIES where APPLICATION=? and PROFILE=? and LABEL=?"`

 > 问题3：spring cloud config server 为什么默认是git

这里可以看`DefaultRepositoryConfiguration`类

    @Configuration
    @ConditionalOnMissingBean(
        value = {EnvironmentRepository.class},
        search = SearchStrategy.CURRENT
    )
    class DefaultRepositoryConfiguration {
        @Autowired
        private ConfigurableEnvironment environment;
        @Autowired
        private ConfigServerProperties server;
        @Autowired(
            required = false
        )
        private TransportConfigCallback customTransportConfigCallback;

        DefaultRepositoryConfiguration() {
        }

        @Bean
        public MultipleJGitEnvironmentRepository defaultEnvironmentRepository(MultipleJGitEnvironmentRepositoryFactory gitEnvironmentRepositoryFactory, MultipleJGitEnvironmentProperties environmentProperties) throws Exception {
            return gitEnvironmentRepositoryFactory.build(environmentProperties);
        }
    }

从代码中可以理解为，当 spring 容器中不存在`EnvironmentRepository`Bean 时，创建一个`MultipleJGitEnvironmentRepository`并放到容器中，所以到这以步时就已经指定了是git了，而且这里还有一个比较有意思的地方，就是，如果`EnvironmentRepository`不存在时`DefaultRepositoryConfiguration`就会启用，那是不是根据这个条件我们就可以自定义配置了？

 > 问题4：spring cloud config client 是怎么去获取配置信息的
这个主要是通过http，我们在spring cloud config server端可以通过http去获取到对应的配置信息，那么server是不是就会存在一个`@Controller`对应了一个`@RequestMapping`，这可以通过搜索class文件就可以找到了

`EnvironmentController`中定义了对应的请求接口，因为代码太多了，所以省略了代码

    public class EnvironmentController {

        @RequestMapping({"/{name}/{profiles:.*[^-].*}"})
        public Environment defaultLabel(@PathVariable String name, @PathVariable String profiles) {
        }

        @RequestMapping({"/{name}/{profiles}/{label:.*}"})
        public Environment labelled(@PathVariable String name, @PathVariable String profiles, @PathVariable String label) {
        }

        @RequestMapping({"/{name}-{profiles}.properties"})
        public ResponseEntity<String> properties(@PathVariable String name, @PathVariable String profiles,@RequestParam(defaultValue = "true") boolean resolvePlaceholders) throws IOException {
        }

        @RequestMapping({"/{label}/{name}-{profiles}.properties"})
        public ResponseEntity<String> labelledProperties(@PathVariable String name, @PathVariable String profiles,@PathVariable String label, @RequestParam(defaultValue = "true") boolean resolvePlaceholders) throws IOException {
        }

        @RequestMapping({"{name}-{profiles}.json"})
        public ResponseEntity<String> jsonProperties(@PathVariable String name, @PathVariable String profiles,@RequestParam(defaultValue = "true") boolean resolvePlaceholders) throws Exception {
        }

        @RequestMapping({"/{label}/{name}-{profiles}.json"})
        public ResponseEntity<String> labelledJsonProperties(@PathVariable String name, @PathVariable String profiles,@PathVariable String label, @RequestParam(defaultValue = "true") boolean resolvePlaceholders) throws Exception {
        }

        private String getPropertiesString(Map<String, Object> properties) {
        }

        @RequestMapping({"/{name}-{profiles}.yml", "/{name}-{profiles}.yaml"})
        public ResponseEntity<String> yaml(@PathVariable String name, @PathVariable String profiles,@RequestParam(defaultValue = "true") boolean resolvePlaceholders) throws Exception {
        }

        @RequestMapping({"/{label}/{name}-{profiles}.yml", "/{label}/{name}-{profiles}.yaml"})
        public ResponseEntity<String> labelledYaml(@PathVariable String name, @PathVariable String profiles, @PathVariable String label, @RequestParam(defaultValue = "true") boolean resolvePlaceholders) throws Exception {        
            }
        }
    }



