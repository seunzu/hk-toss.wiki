# Eureka
![image](https://github.com/user-attachments/assets/d2263aee-2cec-4b43-9c44-d10a266868ce)

## Eureka-server
```
// application.yml
server:
  port: 8761

spring:
  application:
    name: eureka

eureka:
  client:
    fetch-registry: false
    register-with-eureka: false
```

```
// Application
@EnableEurekaServer
```
## gateway
```
spring:
  application:
    name: gateway
  cloud:
    gateway:
      routes:
        - id: test
          uri: lb://TEST
          predicates:
            - Path=/api/v1/test/**

eureka:
  client:
    service-url:
      defaultZone: http://192.168.1.3:8761/eureka
  instance:
    prefer-ip-address: true

```

### test
```
server:
  port: 9002
  
spring:
  application:
    name: test

eureka:
  client:
    server-url:
      defaultZone: http://192.168.1.3:8761/eureka
  instance:
    prefer-ip-address: true
```
<hr />

# OpenFeign

`implementation 'org.springframework.cloud:spring-cloud-starter-openfeign`

Declarative(선언적인) HTTP Client 도구

- 어노테이션 사용
- 특정 프로그램에서 Http 요청 간편하게 만들어 보낼 수 있도록 돕는 객체

외부 API 호출 쉽게할 수 있도록 도와줌

## 장점

- 인터페이스와 어노테이션 기반으로 작성할 코드 줄어듬
    - 구현체 X
- 익숙한 Spring MVC 어노테이션으로 개발 가능
- 다른 Spring Cloud 기술(Eureka, Circuit Breaker, LoadBalancer) 과의 통합 쉬움

## 단점

- Http2 지원 X → 추가 설정 필요
- Reactive 모델 지원 X → 비공식 오픈소스 라이브러리 사용
- 경우에 따라 초기화 에러 → Object Provider로 대응 필요
- 테스트 도구 제공 X → 별도의 설정 파일 작성

```
// Application
@EnableFeignClients
```

```
@FeignClient("USER-SERVICE")
public interface UserApi {

    @GetMapping("/api/v1/auth/me")
    UserResponse me(@RequestHeader("Authorization") String token);
}
```

```
@RestController
public class TestController {

    @GetMapping("/api/v1/test/1")
    public UserResponse test1(@AuthenticationPrincipal UserResponse user) {
        return user;
    }
}
```

<hr />

# Spring Cloud Config

`implementation 'org.springframework.cloud:spring-cloud-config-server'`

- 분산 시스템에서 설정 정보`(application.yml`) → 외부에 보관할 수 있도록 지원해주는 서비스
- 서버 외부에서 설정 파일을 한번에 관리해주는 라이브러리

## 배경

각 서비스들의 설정 파일이 서버 내부에 존재 → 생산성, 운영 측면에서 문제 발생

→ 수정마다 애플리케이션 새로 빌드 및 배포하는 과정 필요

## 장점

- 설정 파일을 중앙 서버에서 관리할 수 있음
- 서버 재배포 X 설정 파일의 변경사항 반영할 수 있음

```
// Application
@EnableConfigServer
```

```
# config
server:
  port: 8888

spring:
  application:
    name: config
  cloud:
    config:
      server:
        git:
          uri: https://github.com/hk-toss-full/config
```

`bootstrap.yml` 지원 만료 → `application.yml`에 추가

- `bootstrap.yml`은 `application.yml`보다 우선순위가 높음

[[Spring Cloud Config] Client 의 bootstrap.yml 지원 만료](https://hongdori2.tistory.com/112)

```
# bank
spring:
  config:
    import: optional:configserver:http://localhost:8888
  cloud:
    config:
      name: jwt
      profile: default
```
