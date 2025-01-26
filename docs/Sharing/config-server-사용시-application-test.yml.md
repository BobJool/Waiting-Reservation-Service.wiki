
```
  spring:
    cloud:
      config:
        enabled: false
```

- 이게 있어야 테스트 동작시 config-server를 의존하지 않게됩니다.

- 예시 application-test.yml

```
spring:
  config:
    activate:
      on-profile: test
  application:
    name: reservation-service

  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:test
    username: sa
    password:

  jpa:
    hibernate:
      ddl-auto: create-drop
    properties:
      hibernate:
        dialect: org.hibernate.dialect.H2Dialect
        format_sql: true
        default_batch_fetch_size: 100
        use_sql_comments: true
    show-sql: true
    defer-datasource-initialization: true
  cloud:
    config:
      enabled: false

sql:
  init:
    mode: never

logging:
  level:
    org:
      hibernate:
        SQL: debug
        orm:
          jdbc:
            bind: trace
```