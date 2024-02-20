application.yml 파일에 아래와 같이 선언
```yml
spring:
  h2:
    console:
      enabled: true
      path: '/h2-console'
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        default_batch_fetch_size: 1000
        show_sql: true
        use-sql-comments: true
        order_inserts: true
        order_updates: true
        physical_naming_strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
        implicit_naming_strategy: org.hibernate.boot.model.naming.ImplicitNamingStrategyLegacyHbmImpl
    open-in-view: false #3개이상의 데이터소스를 설정할 경우 반드시 false로 선언
    # open-in-view 설정을 true로 설정하면, Spring Boot는 HTTP 요청이 처리되는 동안 EntityManager를 열려고 시도하기 때문
    # open-in-view

data:
  meta-datasource: #primary로 등록, 배치 DB 접속
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: "jdbc:mysql://localhost:3306/batch-test"
    jdbc-url: "jdbc:mysql://localhost:3306/batch-test"
    username: root
    password: #비밀번호
  test1-datasource:
    driver-class-name: org.h2.Driver
    jdbc-url: "jdbc:h2:mem:test1"
    username: test1
    password:
  weather-datasource:
    driver-class-name: org.h2.Driver
    jdbc-url: "jdbc:h2:mem:weather"
    username: weather
    password:
```

### MeatDataSourceConfig
```kotlin
@Configuration
class MetaDataSourceConfig{

    @Primary
    @Bean(MEA_DATASOURCE)
    @ConfigurationProperties(prefix = "data.meta-datasource")
    fun metaDatasource(): DataSource {
        return DataSourceBuilder.create().build()
    }

    @Primary
    @Bean(META_TRANSACTION_MANAGER)
    fun test1TransactionManager(): PlatformTransactionManager {
        return DataSourceTransactionManager(metaDatasource())
    }

    @Primary
    @Bean(META_JDBC_TEMPLATE)
    fun test1JdbcTemplate(): NamedParameterJdbcTemplate {
        return NamedParameterJdbcTemplate(metaDatasource())
    }

    companion object{
        const val MEA_DATASOURCE = "dataSource"
        const val META_TRANSACTION_MANAGER = "transactionManager"
        const val META_JDBC_TEMPLATE = "metaJdbcTemplate"
    }
}
```


### Test1DataSourceConfig
```kotlin
@Configuration
@EnableJpaRepositories(
    basePackages = ["spring.ms2709.batch.test1"],
    entityManagerFactoryRef = Test1DataSourceConfig.TEST1_ENTITY_MANAGER_FACTORY,
    transactionManagerRef = Test1DataSourceConfig.TEST1_DATASOURCE_TRANSACTION_MANAGER
)
class Test1DataSourceConfig(
    private val jpaProperties: JpaProperties,
    private val hibernateProperties: HibernateProperties
) {
    @Bean(TEST1_DATASOURCE)
    @ConfigurationProperties(prefix = "data.test1-datasource")
    fun test1DataSource(): DataSource {
        return DataSourceBuilder.create().build()
    }


    @Bean(name= [TEST1_ENTITY_MANAGER_FACTORY])
    fun test1EntityManagerFactory(builder: EntityManagerFactoryBuilder): LocalContainerEntityManagerFactoryBean {
        val properties = hibernateProperties.determineHibernateProperties(
            jpaProperties.properties,
            HibernateSettings()
        )
        properties["hibernate.hbm2ddl.auto"] = "create"
        properties["hibernate.dialect"] = "org.hibernate.dialect.H2Dialect"
        return builder.dataSource(test1DataSource())
            .properties(properties)
            .packages("spring.ms2709.batch.test1")
            .persistenceUnit(TEST1_JPA_UNIT_NAME)
            .build()
    }

    @Bean(TEST1_JPA_TRANSACTION_MANAGER)
    fun test1TractionManager(
        @Qualifier(TEST1_ENTITY_MANAGER_FACTORY) entityManagerFactory: LocalContainerEntityManagerFactoryBean
    ):JpaTransactionManager{
        //JpaTransactionManager는 Spring의 JPA를 지원하는 트랜잭션 매니저
        return JpaTransactionManager().apply {
            this.entityManagerFactory = entityManagerFactory.`object`
            this.setJpaDialect(HibernateJpaDialect())
        }
    }



    @Bean(TEST1_DATASOURCE_TRANSACTION_MANAGER)
    fun test1TransactionManager(): PlatformTransactionManager {
        //DataSourceTransactionManager는 Spring의 JDBC를 지원하는 트랜잭션 매니저
        return DataSourceTransactionManager(test1DataSource())
    }


    @Bean(TEST1_JDBC_TEMPLATE)
    fun test1JdbcTemplate():NamedParameterJdbcTemplate{
        return NamedParameterJdbcTemplate(test1DataSource())
    }

    @Bean(TEST1_JPA_QUERY_FACTORY)
    fun test1JpaQueryFactory(
        @Qualifier(TEST1_ENTITY_MANAGER_FACTORY)entityManager: EntityManager
    ):JPAQueryFactory{
        return JPAQueryFactory(entityManager)
    }

    companion object{
        const val TEST1_DATASOURCE_TRANSACTION_MANAGER = "test1DataSourceTransactionManager"
        const val TEST1_JDBC_TEMPLATE = "test1JdbcTemplate"
        const val TEST1_DATASOURCE = "test1DataSource"

        const val TEST1_ENTITY_MANAGER_FACTORY = "test1EntityManagerFactory"
        const val TEST1_JPA_TRANSACTION_MANAGER = "test1JpaTransactionManager"
        const val TEST1_JPA_QUERY_FACTORY="test1JpaQueryFactory"
        private const val TEST1_JPA_UNIT_NAME = "test1Master"
    }
}
```


### WeatherDataSourceConfig
```kotlin
@Configuration
@EnableJpaRepositories(
    basePackages = ["spring.ms2709.batch.weather"],
    entityManagerFactoryRef = WeatherDataSourceConfig.WEATHER_ENTITY_MANAGER_FACTORY,
    transactionManagerRef = WeatherDataSourceConfig.WEATHER_DATASOURCE_TRANSACTION_MANAGER
)
class WeatherDataSourceConfig (
    private val jpaProperties: JpaProperties,
    private val hibernateProperties: HibernateProperties
){

    @Value("\${data.weather-datasource.init-script}") // 위치를 지정한 SQL 스크립트
    lateinit var initScript: String

    @Bean(WEATHER_DATASOURCE)
    @ConfigurationProperties(prefix = "data.weather-datasource")
    fun weatherDataSource(): DataSource {
        val datasource = DataSourceBuilder.create().build()
        return datasource
    }


    @Bean(WEATHER_ENTITY_MANAGER_FACTORY)
    fun weatherEntityManagerFactory(builder: EntityManagerFactoryBuilder): LocalContainerEntityManagerFactoryBean {
        val properties = hibernateProperties.determineHibernateProperties(
            jpaProperties.properties,
            HibernateSettings()
        )
        properties["hibernate.hbm2ddl.auto"] = "create"
        properties["hibernate.dialect"] = "org.hibernate.dialect.H2Dialect"
        properties["hibernate.hbm2ddl.import_files"] = "/${initScript}"
        return builder.dataSource(weatherDataSource())
            .properties(properties)
            .packages("spring.ms2709.batch.weather")
            .persistenceUnit(WEATHER_JPA_UNIT_NAME)
            .build()
    }

    @Bean(name=[WEATHER_JPA_TRANSACTION_MANAGER])
    fun weatherTractionManager(
        @Qualifier(WEATHER_ENTITY_MANAGER_FACTORY) entityManagerFactory: LocalContainerEntityManagerFactoryBean
    ): JpaTransactionManager {
        //JpaTransactionManager는 Spring의 JPA를 지원하는 트랜잭션 매니저
        return JpaTransactionManager().apply {
            this.entityManagerFactory = entityManagerFactory.`object`
            this.setJpaDialect(HibernateJpaDialect())
        }
    }



    @Bean(name=[WEATHER_DATASOURCE_TRANSACTION_MANAGER])
    fun weatherTransactionManager(): PlatformTransactionManager {
        //DataSourceTransactionManager는 Spring의 JDBC를 지원하는 트랜잭션 매니저
        return DataSourceTransactionManager(weatherDataSource())
    }


    @Bean(name=[WEATHER_JDBC_TEMPLATE])
    fun weatherJdbcTemplate(): NamedParameterJdbcTemplate {
        return NamedParameterJdbcTemplate(weatherDataSource())
    }

    @Bean(name=[WEATHER_JPA_QUERY_FACTORY])
    fun weatherJpaQueryFactory(
        @Qualifier(WEATHER_ENTITY_MANAGER_FACTORY)entityManager: EntityManager
    ): JPAQueryFactory {
        return JPAQueryFactory(entityManager)
    }



    companion object{
        const val WEATHER_DATASOURCE_TRANSACTION_MANAGER = "weatherDataSourceTransactionManager"
        const val WEATHER_JDBC_TEMPLATE = "weatherJdbcTemplate"
        const val WEATHER_DATASOURCE = "weatherDataSource"

        const val WEATHER_ENTITY_MANAGER_FACTORY = "weatherEntityManagerFactory"
        const val WEATHER_JPA_TRANSACTION_MANAGER = "weatherJpaTransactionManager"
        const val WEATHER_JPA_QUERY_FACTORY="weatherJpaQueryFactory"
        private const val WEATHER_JPA_UNIT_NAME = "weatherMaster"
    }
}
```