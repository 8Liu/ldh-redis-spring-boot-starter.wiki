# 自定义starter pom
## 1、属性配置
### 1)此处是redis连接池属性的配置
`@ConfigurationProperties(prefix = "ldh.redis.poolConfig")`
`public class JedisPoolConfigProperties {`

    `/**`
     `* 连接池的最大空闲连接，默认是8`
     `*/`
    `private int maxIdle = 8;`
    `/**`
     `* 连接池的最小空闲连接`
     `*/`
    `private int minIdle;`
    `/**`
     `* 最大连接数`
     `*/`
    `private int maxTotal = 200;`
    `/**`
     `*  获取连接的最大等待时间`
     `*/`
    `private int maxWaitMillis;`
    `/**`
     `* 申请连接时执行validationQuery检测连接是否有效，做了这个配置会降低性能，默认为true`
     `*/`
    `private Boolean testOnBorrow = Boolean.valueOf(true);`
    `/**`
     `*申请连接的时候检测，如果空闲时间大于timeBetweenEvictionRunsMillis，执行validationQuery检测连接是否有效。`
     `*/`
    `private Boolean testWhileIdle = Boolean.valueOf(true);`
    `/**`
     `* 1) Destroy线程会检测连接的间隔时间2) testWhileIdle的判断依据，详细看testWhileIdle属性的说明`
     `*/`
    `private long timeBetweenEvictionRunsMillis = 1000L;`
    `/**`
     `* 默认为10`
     `*/`
    `private int numTestsPerEvictionRun = 10;`
    `/**`
     `* 默认为5000`
     `*/`
    `private int minEvictableIdleTimeMillis = 5000;`
`}`

### 2)此处是redis单机客户端和集群客户端的配置
`@ConfigurationProperties(prefix = "ldh.redis")`
`public class JedisProperties {`
    `/**`
     `* 单例redis`
     `*/`
    `private SingleRedis singleRedis;`
    `/**`
     `* 集群redis`
     `*/`
    `private ClusterRedis clusterRedis;`
    `/**`
     `* 是否开启集群配置`
     `*/`
    `private boolean openCluster = false;`
`}`

## 2、判断依据类
此处没有
## 3、自动配置类
1)单机和集群客户端的自动配置
`@Configuration`
`@EnableConfigurationProperties({JedisProperties.class})`
`public class JedisConf {`
    `/**`
     `* 注入在yaml配置的单机redis或集群redis`
     `*/`
    `@Autowired`
    `private JedisProperties jedisProperties;`

    `/**`
     `* 注入在yaml配置的连接池相关属性`
     `*/`
    `@Autowired`
    `private JedisPoolConfig jedisPoolConfig;`

    `@Bean("jedisPool")`
    `public JedisPool jedisPool(){`
        `//如果开启了集群配置，则取消单机配置`
        `if(this.jedisProperties.isOpenCluster()){`
            `return null;`
        `}`
        `//IP地址`
        `String host = this.jedisProperties.getSingleRedis().getHost();`
        `//端口号`
        `int port = this.jedisProperties.getSingleRedis().getPort();`
        `//连接超时时间`
        `int timeout = this.jedisProperties.getSingleRedis().getTimeout();`
        `//密码`
        `String password = this.jedisProperties.getSingleRedis().getPassword();`
        `//用第几个库(默认是第一个库)`
        `int database = this.jedisProperties.getSingleRedis().getDatabase();`
        `JedisPool jedisPool = new JedisPool(jedisPoolConfig,host,port,timeout,password,database);`
        `return jedisPool;`
    `}`


    `@Bean("jedisCluster")`
    `public JedisCluster jedisCluster(){`
        `//如果开启了集群配置，则返回集群主机`
        `if(jedisProperties.isOpenCluster()){`
            `Set<HostAndPort> hostAndPortSet = new HashSet<>(16);`
            `//获取集群配置的节点`
            `List<String> nodes = this.jedisProperties.getClusterRedis().getNodes();`
            `if((nodes!=null)&&(nodes.size()>0)){`
                `for(String hostPort:nodes){`
                    `//解析出ip和端口号`
                    `String[] split = hostPort.split(":");`
                    `HostAndPort hostAndPort = new HostAndPort(split[0],Integer.valueOf(split[1]).intValue());`
                    `hostAndPortSet.add(hostAndPort);`
                `}`
                `int connectionTimeout = this.jedisProperties.getClusterRedis().getConnectionTimeout();`
                `int soTimeout = this.jedisProperties.getClusterRedis().getSoTimeout();`
                `int maxAttempts = this.jedisProperties.getClusterRedis().getMaxAttempts();`
                `String password = this.jedisProperties.getClusterRedis().getPassword();                JedisCluster jedisCluster = new JedisCluster(hostAndPortSet, connectionTimeout, soTimeout, maxAttempts, password, this.jedisPoolConfig);`
                `return jedisCluster;`
            `}`
        `}`
        `return null;`
    `}`
`}`
2)redis连接池的自动配置
`@Configuration`
`@EnableConfigurationProperties({JedisPoolConfigProperties.class})`
`public class JedisPoolConf {`
    `@Autowired`
    `private JedisPoolConfigProperties jedisPoolConfigProperties;`

    `@Bean("jedisPoolConfig")`
    `public JedisPoolConfig jedisPoolConfig(){`
        `JedisPoolConfig jedisPoolConfig = new JedisPoolConfig();`
        `jedisPoolConfig.setMaxTotal(this.jedisPoolConfigProperties.getMaxTotal());`
        `jedisPoolConfig.setMaxIdle(this.jedisPoolConfigProperties.getMaxIdle());`
        `jedisPoolConfig.setMinIdle(this.jedisPoolConfigProperties.getMinIdle());`
        `jedisPoolConfig.setMaxWaitMillis(this.jedisPoolConfigProperties.getMaxWaitMillis());`
        `jedisPoolConfig.setMinEvictableIdleTimeMillis(this.jedisPoolConfigProperties.getMinEvictableIdleTimeMillis());`
        `jedisPoolConfig.setNumTestsPerEvictionRun( this.jedisPoolConfigProperties.getNumTestsPerEvictionRun());`
        `jedisPoolConfig.setTestOnBorrow(this.jedisPoolConfigProperties.getTestOnBorrow());`
        `jedisPoolConfig.setTestWhileIdle(this.jedisPoolConfigProperties.getTestWhileIdle());`
        `jedisPoolConfig.setTimeBetweenEvictionRunsMillis(this.jedisPoolConfigProperties.getTimeBetweenEvictionRunsMillis());`
        `return jedisPoolConfig;`
    `}`
`}`
## 4、注册配置
若想要自动配置生效，需要自动配置注册自动配置类，在src/main/resources下新建META-INF/spring.factories,写上需要自动配置的类的全限定名，若有多个自动配置，则用","隔开，此处"\"是为了换行后仍然能读到属性。具体如下
`org.springframework.boot.autoconfigure.EnableAutoConfiguration=\`
`com.liudehuang.redis.config.JedisConf,\`
`com.liudehuang.redis.config.JedisPoolConf,\`
`com.liudehuang.redis.log.RedisLog,\`
`com.liudehuang.redis.config.RedisClientBean`

## 5、把此项目达成jar包，在其他项目中使用该starter

# springboot自动配置的运作原理
* 核心功能是由@EnableAutoConfiguration注解提供的。
`@Target(ElementType.TYPE)`
`@Retention(RetentionPolicy.RUNTIME)`
`@Documented`
`@Inherited`
`@AutoConfigurationPackage`
`@Import(EnableAutoConfigurationImportSelector.class)`
`public @interface EnableAutoConfiguration {`

	`String ENABLED_OVERRIDE_PROPERTY = "spring.boot.enableautoconfiguration";`

	`/**`
	 `* Exclude specific auto-configuration classes such that they will never be applied.`
	 `* @return the classes to exclude`
	 `*/`
	`Class<?>[] exclude() default {};`

	`/**`
	 `* Exclude specific auto-configuration class names such that they will never be`
	 `* applied.`
	 `* @return the class names to exclude`
	 `* @since 1.3.0`
	 `*/`
	`String[] excludeName() default {};`

`}`
* EnableAutoConfigurationImportSelector使用SpringFactoriesLoader.loadFactoryNames方法来扫描具有META-INF/spring.factories文件的jar包spring-boot-autoconfigure-1.3.0.x.jar里面的META-INF/spring.factories文件，给出了spring自动配置的类
* 核心注解，以下注解的值都是实现org.springframework.context.annotation.Condition类的类
1. @ConditionalOnBean:在容器中有指定的bean的条件下
2. @ConditionalOnClass:在类路径下有指定的类的时候
3. @ConditionalOnExpression: 基于spEL表达式作为判断条件
4. @ConditionalOnJava:基于jvm版本作为判断
5. @ConditionalOnJndi:在JNDI存在的条件下查找指定的位置
6. @ConditionalOnMissingBean:当容器中没有指定的Bean的情况下
7. @ConditionalOnMissingClass:当类路径下没有指定的类的条件下
8. @ConditionalOnNotWebApplication:当项目不是web项目的条件下
9. @ConditionalOnProperty:指定的属性是否有指定的值
10. @ConditionalOnResource:类路径是否有指定的值
11. @ConditionalOnSingleCandidate:当指定Bean在容器中只有一个，或者虽然有多个但是指定首选的Bean
12. @ConditionalOnWebApplication:当项目是web项目的条件下

