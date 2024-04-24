
# 프로그램 

## MySql

## MongoDB
### (1) application.properties

spring.data.mongodb.uri=mongodb://localhost:27017/FoodShareTest

### (2) build.gradle

implementation 'org.springframework.boot:spring-boot-starter-data-mongodb'

implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
    


## Redis
### (1) application.properties

spring.data.redis.host=localhost

spring.data.redis.port=6379

### (2) build.gradle

implementation 'org.springframework.boot:spring-boot-starter-data-redis'

implementation 'redis.clients:jedis'



# API 

## 카카오 SDK

##  CoolSMS