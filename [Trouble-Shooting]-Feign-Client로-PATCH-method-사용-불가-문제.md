#  문제 정의

## 상황
현재 comapny 쪽에서 관리하는 상품의 재고를 감소하기 위해 @PatchMapping으로 API를 호출하고 있습니다.
```java
@FeignClient(name = "company-service")  
public interface CompanyClient {  
    @GetMapping("/api/v1/companies/{id}")  
    CompanyInfoDto getCompany(@PathVariable("id") UUID id);  
  
    // 상품 정보 조회  
    @GetMapping("/api/v1/products/{id}")  
    ProductInfoDto getProduct(@PathVariable("id") UUID id);  
  
    // 상품 수량 감소  
    @PatchMapping("/api/v1/products/remove_stock/{id}")  
    Integer decreaseStock(@PathVariable("id") UUID id, @RequestParam("quantity") Integer quantity);
```

## 문제 발생
```java
java.net.ProtocolException: Invalid HTTP method: PATCH
    at java.base/java.net.HttpURLConnection.setRequestMethod(HttpURLConnection.java:489)
    at java.base/sun.net.www.protocol.http.HttpURLConnection.setRequestMethod(HttpURLConnection.java:598)
    at feign.Client$Default.convertAndSend(Client.java:163)
    at feign.Client$Default.execute(Client.java:103)
    at feign.SynchronousMethodHandler.executeAndDecode(SynchronousMethodHandler.java:119)
    at feign.SynchronousMethodHandler.invoke(SynchronousMethodHandler.java:89)
    at feign.ReflectiveFeign$FeignInvocationHandler.invoke(ReflectiveFeign.java:100)
```

## 문제 원인

### Fegin에서 PATCH method 에러가 나는 이유
fegin의 기본 HTTP 클라이언트는 `HttpURLConnection`클래스를 사용합니다. 그러나 해당 라이브러리는 `PATCH`메서드를 지원하지 않는다는 문제점을 확인하였습니다.
<img width="799" alt="Pasted image 20240922183132" src="https://github.com/user-attachments/assets/771dde68-fc7e-4835-8790-dab0a7bf2c33">

따라서 다른 클라이언트 라이브러리를 이용해 Client빈 설정을 주입해주면 Client는 정상적으로 동작할 것 입니다.

---
# 해결 방법

```java
implementation 'io.github.openfeign:feign-httpclient'
```

```java
@Configuration
public class OpenFeignConfig {
    @Bean
    public Client client() {
        return new ApacheHttpClient();
    }
}
```


위처럼 빈을 등록하여 사용할 수도 있지만, 아래와 같이 의존성 주입으로만으로도 사용가능합니다.
```java
// Fegin Client(Patch method support)  
implementation 'io.github.openfeign:feign-hc5'
```

`FeginAutoConfiguration`이라는 설정 클래스를 보면 `@ConditionalOnClass(ApacheHttp5Client.class)`로 해당 `ApacheHttp5Client` 클래스가 클래스 경로에 존재하고, `spring.cloud.openfeign.httpclient.hc5.enabled` 속성이 만족할 때(만약 속성이 설정되지 않은경우 `true`) 활성화 되도록 구성 되어 있습니다.

즉, 애플리케이션이 Apache HttpClient 5 라이브러리를 의존성으로 포함하고 있을 때만 적용됩니다.
<img width="1555" alt="Pasted image 20240923111340" src="https://github.com/user-attachments/assets/c670dae7-ff06-4ce6-82c5-63ad53378f7b">

```yml
// application.yaml
feign.httpclient.hc5.enabled: true
```

Spring Boot 2.x 버전을 사용하고 계신다면, 꼭 Feign의 위 설정을 `true` 로 바꿔주셔야 합니다. 참고로 Spring Boot 3.x 버전부터는 의존성만 주입해도 자동 설정됩니다.



---
# reference
---
[참고1](https://blog.naver.com/gngh0101/222551685734?trackingCode=rss)

[참고2](https://blog.bbubbu.me/invalid-http-method-patch)

[참고3](https://toss.tech/article/engineering-note-3)



