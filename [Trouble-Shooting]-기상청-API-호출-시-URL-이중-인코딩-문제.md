### 문제 정의

1. **URL 인코딩 문제**
   - `UriComponentsBuilder` 사용하여 `serviceKey` (인코딩 된 인증 키) 설정

   - `encode()` 사용하나 사용하지 않아도 이중 인코딩 되어야 URL 제대로 완성되지 않음

   - 계속적인 `serviceKey` 에러 발생

<br><br>
### 해결 과정

1. **`UriComponentsBuilder` 기본 설정의 인코딩 문제**
   -  `serviceKey`와 `UriComponentsBuilder` 이중 인코딩 문제로 인해 에러가 계속 발생하며, 이는 `serviceKey`가 올바르게 인코딩되지 않았음을 나타냄.

2. **다른 URL 조작 클라이언트 사용**
   - `UriComponentsBuilder` 외 다른 URL 조작 클라이언트 사용 고려 또는 `UriComponentsBuilder`의 인코딩 옵션 변경

   - 기본 설정으로 인코딩 문제를 해결하지 못하는 경우, 다른 방법으로 URI 구성 요소의 인코딩을 수동으로 설정할 수 있음.

<br><br>
### 해결

1. **`URI` 클래스 사용**
    - URI 클래스의 경우 자동 인코딩이 되지 않아 이중 인코딩 문제 해결 하였다.

2. **`UriComponentsBuilder` 인코딩 설정 조정**
   - `UriComponentsBuilder`로 URI를 생성할 때, `build(false)` 설정을 사용하여 인코딩 처리를 강제하지 않고, 수동으로 URI을 구성할 수 있습니다. 이 방법은 `serviceKey` 같은 특정 값을 올바르게 인코딩하기 위해 필요할 수 있습니다.

