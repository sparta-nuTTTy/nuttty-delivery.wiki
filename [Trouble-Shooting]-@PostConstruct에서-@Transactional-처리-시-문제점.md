# 문제 정의

## 상황
주문 생성시에 허브 간 경로 정보를 보고 출발허브와 도착허브 사이의 경로를 탐색해야 하기 때문에 
주문 애플리케이션이 실행될 때, Hub 어플리케이션에서 허브 목록을 조회하고 NAVER direction 5 api를 통해 실제 경로정보와 이동시간 정보를 불러와 허브 간 이동 정보 테이블을 세팅하는 작업이 필요했습니다. 

초기에는 `@PostConstruct`를 사용하여 애플리케이션 실행 시 허브 경로 정보를 설정하는 로직을 처리했으나, 이 방식에는 문제가 있었습니다. 
## 문제 원인
### `@PostConstruct`와 `@Transactional`의 충돌

@PostConstruct는 해당 빈 자체만 생성되었다고 가정하고 호출됩니다. 해당 빈에 관련된 AOP등을 포함한, 전체 스프링 애플리케이션 컨텍스트가 초기화 된 것을 의미하지는 않습니다.. 트랜잭션을 처리하는 AOP등은 스프링의 후 처리기(post processer)가 완전히 동작을 끝내서, 스프링 애플리케이션 컨텍스트의 초기화가 완료되어야 적용됩니다.

### 더 자세한 원인 분석

- **`@Transactional`의 동작 원리**:
    
    - Spring에서 `@Transactional`을 사용할 때, 트랜잭션은 프록시 패턴에 의해 관리됩니다. 즉, 메서드 호출이 트랜잭션을 열고 닫는 프록시 객체를 거쳐 처리됩니다.
    - 하지만 `@PostConstruct`는 빈이 완전히 초기화되기 전에 실행되므로, **트랜잭션 프록시가 아직 적용되지 않은 상태에서 트랜잭션을 열려고 시도**할 수 있습니다. 이로 인해 **트랜잭션이 제대로 열리지 않거나, 트랜잭션이 적용되지 않는** 문제가 발생합니다
    - 
# 해결 방법
## Spring 이벤트 리스너를 통한 초기화 처리

`@PostConstruct` 방식의 문제를 해결하기 위해 Spring의 **이벤트 리스너** 방식을 도입하여 초기화 로직을 애플리케이션이 완전히 초기화된 후 허브 경로 설정 작업을 수행하도록 변경하였습니다. 다른 의존성들이 모두 초기화된 상태에서 허브 경로 설정 작업을 안전하게 실행할 수 있습니다.
   
   ```java
   @Component
   @Slf4j(topic = "HubRouteInitializer")
   @RequiredArgsConstructor
   public class HubRouteInitializer implements ApplicationListener<ApplicationReadyEvent> {
       private final HubRouteService hubRouteService;

       @Override
       public void onApplicationEvent(ApplicationReadyEvent event) {
           log.info("허브 경로 초기화 작업 시작");
           hubRouteService.createAllHubRoutes(); // 허브 경로 설정 작업
       }
   }
   ```

   추가적으로, 경로 설정 작업을 애플리케이션 실행 시 즉시 수행하지 않고, **스케줄링**을 통해 지연 초기화하도록 변경했습니다. 예를 들어, 애플리케이션 실행 후 5초 후에 한 번만 실행되도록 설정하였습니다.
   
   ```java
   @Scheduled(initialDelay = 5000, fixedDelay = Long.MAX_VALUE)
   public void initializeHubRoutesInBackground() {
       log.info("허브 경로 초기화 작업 시작");
       hubRouteService.createAllHubRoutes();
   }
   ```

# 결과
  - `@PostConstruct` 방식으로 초기화 과정에서 발생하던 **의존성 초기화 문제**를 해결할 수 있었습니다.
 - **스케줄링**과 **이벤트 기반 처리**를 통해 허브 경로 설정 작업이 애플리케이션 실행 후 안정적으로 수행되도록 했습니다.


# reference
[참고 1](https://www.inflearn.com/community/questions/26902/postconstruct%EC%99%80-transactional-%EB%B6%84%EB%A6%AC?srsltid=AfmBOoplfpXL0G6S5XiHp-9oWP1xO18uVydLFJ3hlfkaq8Kx3CiI5Ci6)

[참고 2](https://stackoverflow.com/questions/17346679/transactional-on-postconstruct-method)