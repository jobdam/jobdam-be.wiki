*추가 정리 예정

### 동기(Synchronous)

- 작업을 **순차적으로** 처리함
- 앞선 작업이 끝나야 다음 작업을 진행할 수 있음
    
    → 하나가 느리면 전체가 느려짐
    

### 비동기(Asynchronous)

- 작업을 **별도 스레드에서 처리**하고, 현재 흐름은 **멈추지 않고 계속 진행**
- 느린 작업(예: 메일 전송, API 호출 등)을 **별도로 실행** 가능

<br/>

---

<br/>

## Spring에서 비동기 처리 흐름

1. `@EnableAsync` 선언
    
    → Spring이 **비동기 처리를 활성화**
    
2. `@Async`가 붙은 메서드
    
    → Spring이 **프록시**를 만들어, 해당 메서드를 호출하면 **별도 쓰레드**에서 실행
    
3. `@Async("executorName")`
    
    → 어떤 **스레드풀**(Executor)을 사용할지 명시
    

```java

@EnableAsync  // 비동기 실행을 활성화
@Configuration
public class AsyncConfig implements AsyncConfigurerSupport {
	@Override
	@Bean(name = "apiExecutor")
	public Executor getAsyncExecutor() {
	    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
	    executor.setCorePoolSize(2);         // 기본 스레드 수
	    executor.setMaxPoolSize(5);          // 최대 스레드 수
	    executor.setQueueCapacity(10);       // 큐에 대기 가능한 작업 수
	    executor.setThreadNamePrefix("MailExecutor-");  // 디버깅용 스레드 이름 접두사
	    executor.initialize();
	    return executor;
	}
	
  @Override
  public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (e, method, params) ->
                log.error("Exception handler for async method '{}' threw unexpected exception itself", method.toGenericString(), e);
  }
}
```

기본인 `SimpleAsyncTaskExecutor` 는 비동기 작업마다 새로운 스레드를 생성하여, 각종 문제가 발생될 수 있음

→ 따라서 ThreadPoolTaskExecutor 를 만들어 스레드풀을 커스텀하여 사용

```java
	@Override
	public Executor getAsyncExecutor() {
		// ....
	}
```

`getAsyncExecutor()`의 경우 기본 Executor를 지정하는 메서드로 만약, 모든 곳에서 명시적으로 Executor 이름을 지정한다면, <u>해당 메서드는 필요가 없음.</u>

<br/>

---

<br/>

### `Future<T>`, `CompletableFuture<T>`

객체를 반환받아도, 비동기 연산이 아직 완료되지 않았을 경우 **반환값에 실제 값들은 담기지 않았을 수도 있음**

1. `get()` 메서드를 통해 비동기 작업이 끝날 때까지(값이 담길 때까지) 현재 스레드를 **블로킹**하는 방법
    
    비동기 메서드를 동기적으로 동작하게 만들어, 비동기 설계의 의미가 퇴색되어버림
    
2. **`CompletableFuture`의 `thenApply()`, `thenAccept()`** 등의 메서드를 사용하여 구현
    
    non-blocking 방식으로 접근, 필요할 경우 콜백을 사용
 <br/>  
 
---

<br/>

## 주의할 점

- 내부 메서드 호출 시 `@Async`무효
    - `this.sendAsync()`처럼 같은 클래스 내에서 부르면 비동기 안 됨(프록시 기반이기에)
- **Exception Handling**
    - 비동기 실행 중 예외가 발생해도 바로 catch 안 됨 (**별도의 스레드에서 실행**)
    → 블로킹하여(`get()`) 동기화 후 예외를 사용하거나,  **`AsyncUncaughtExceptionHandler`**를 사용하여 예외를 적절히 처리
- **Return Type**
    - **void**
    - **`Future<T>`, `CompletableFuture<T>`**
        - 비동기 작업의 결과를 반환하고 해당 작업의 완료를 대기할 수 있음
- 충분한 스레드풀 크기 필요
- 트랜잭션(@Transactional)과 함께 쓸 경우 주의
    - 트랜잭션 범위 밖에서 실행됨 (별도 스레드이기에)

<br/>

> 참고 [스프링에서 @Async를 사용할때 주의점](https://dkswnkk.tistory.com/706)
