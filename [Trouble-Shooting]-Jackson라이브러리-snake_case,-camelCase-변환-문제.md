# 문제 정의
## 상황
![Pasted image 20240923221524](https://github.com/user-attachments/assets/38eb1fd3-e248-4409-b690-d533741f3d50) <br>
현재 API 명세서는 json 데이터는 snake_case를 이용하여 요청 및 응답을 하고 있습니다. <br>
그러나 Java의 네이밍 컨벤션에 따라 camelCase로 작성하길 원하고 jackson라이브러리가 자동을 변환해주길 원했습니다.

# 해결 방법

## @JsonProperty
하나의 변수에 대해서 설정이 가능합니다. orderStatus는 order_status라는 키 값을 받게 됩니다.
```java
@Getter  
@NoArgsConstructor(access = AccessLevel.PROTECTED)  
class OrderUpdateDto {  
    @JsonProperty("order_status")  
    private OrderStatus orderStatus;  
}
```

## @JsonNaming
클래스 단위로 네이밍이 가능합니다. 
```java
@Getter  
@Builder  
@JsonNaming(PropertyNamingStrategy.SnakeCaseStrategy.class)  
class OrderCreateDto {  
    private UUID supplierId;  
    private UUID receiverId;  
    private List<OrderItem> productItems;  
}
```

현재 위의 방식은 deprecated 되었습니다. 따라서 `PropertyNamingStrategies`를 사용해야합니다.

```java
@Getter  
@Builder  
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)  
class OrderCreateDto {  
    private UUID supplierId;  
    private UUID receiverId;  
    private List<OrderItem> productItems;  
}
```

## 추가 - 전역적으로 설정하는 법
현재 프로젝트에서는 일부분 json에 카멜 케이스를 사용하는 부분이 있어 적용하지 못하지만 전역적으로 설정하는 방법도 존재합니다.
```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.setPropertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE);
        return objectMapper;
    }
}

```
위 설정은 전역적으로 모든 JSON 직렬화 및 역직렬화에 Snake Case를 적용합니다. 이제 모든 컨트롤러와 서비스에서 사용되는 DTO들은 CamelCase 필드 이름을 사용하더라도 자동으로 Snake Case로 변환됩니다.

# 결론
초기에 api 명세서를 작성할 때 카멜 케이스를 사용할지 스네이크 케이스를 사용할지 명확하게 협의하여 전역적으로 설정하는 것이 Dto를 관리하기에 편리할 것 같다는 생각입니다. MSA에서는 프론트 개발자만 api응답을 받는 것이 아니라 서버간의 통신할 때도 사용되는 것을 고려해야하기 때문입니다.


reference
---
[참고1](https://velog.io/@gyuha/JsonNaming에-대한-간단한-설명)

[참고2](https://stackoverflow.com/questions/74714449/alternatives-for-propertynamingstrategy-snake-case-or-propertynamingstrategy-sna)

