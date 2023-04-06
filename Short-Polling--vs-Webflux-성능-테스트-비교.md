### 가정사항

- 코딩 채점 서비스를 제공하기 위해서는 어떤 방법을 사용하는 게 옳은지 고민하기 위해 글을 작성했다.
- 목표 RPS를 6으로 정하고 로드 테스트를 진행했다.
- 비교 기술은 `MVC` + `Short Polling` vs `Webflux` 방식이다.

### 사용 툴

- k6
- influxdb
- promethus

### 환경

- **Amazon Linux 1 CPU 2 GB RAM**


> [저장소](https://github.com/this-is-spear/compare-mvc-and-webflux/tree/main/webflux-k6-test) 에서 테스트 자료를 확인할 수 있습니다.


## Mvc + Short Polling 성능 테스트 과정

사용자의 요청을 받는 코드는 다음과 같다. 코드를 제출하는 요청과 코드가 실행됐는 지 확인하는 요청 두 개로 구성했다.

### Code

```java
@PostMapping("/code")
public ResponseEntity<String> executeCode(@RequestBody String code) {
    String id = UUID.randomUUID().toString();
    codeExecution.execute(id, code);
    return ResponseEntity.ok(id);
}

@GetMapping("/code")
public ResponseEntity<Boolean> getResult(@RequestParam String requestId) {
    return ResponseEntity.ok(codeExecution.findResult(requestId));
}
```

`execute`는 `@Async`를 추가해 비동기적으로 테스크를 실행하고 있다.

```java
@Async
@SneakyThrows
public void execute(String requestId, String code) {
    log.info("Start execution request id is {}", requestId);
    // 코드가 실행되는 시간을 가정한다.
    Thread.sleep(1_500);
    log.info("End execution request id is {}", requestId);
}

public boolean findResult(String requestId) {
    return isFinishe(requestId);
}
```

로그에서 확인할 수 있듯이 원하는 대로 비동기 작업을 진행하는 모습을 볼 수 있다.

```java
[         task-9] ... : End execution request id is d21cc946-b0e2-4ff7-8d6f-53e716eab389
[        task-16] ... : End execution request id is ccb850b0-9e62-4ea5-b55e-0cff6a743c89
[        task-15] ... : End execution request id is ca0f31f7-cc7a-4680-9ea0-f9bc2924564f
[        task-11] ... : End execution request id is 3fbe6df1-37fd-4a83-a914-d1e953312f46
[         task-9] ... : Start execution request id is e58e605b-5da7-4574-a320-d888ea1fc767
```

> `@Async`에 의해 비동기적으로 작업되는 태스크들의 로그는 task-* 로 찍히는 게 인상깊다. 만약 여러 개의 비동기 테스크로 구성된 코드가 있다면 각각의 비동기 관리 매니저마다 이름을 변경해줄 필요가 있어보인다.

### 로드 테스트 진행

`Short Polling`으로 2초마다 재시도 하는 방식으로 테스트를 진행했다. 로드 테스트에서 확인할 수 있던 건 코드 실행 요청을 보낸 후, 세 번정도의 요청을 보내므로 평균 요청 시간이 6s + 14.47ms * 4 times 이다. 즉, 네 번의 요청을 보내야 응답을 받을 수 있다는 점이다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322527-14ef04bc-44e6-4f76-8dbe-dc2e21248388.png"/>
</p>


스레드는 29개를 사용하고 있으며 runnable보다 timed-waiting, waiting인 상태의 스레드들이 많다. 아마 Thread.sleep 메서드의 영향을 많이 받고 있기 때문이라 볼 수 있다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322598-4d0fae52-29dd-4d70-b4cf-f82dc33b9bb1.png"/>
</p>

mvc는 특이하게 Major GC도 동작하고 있는 모습을 볼 수 있는데, 내부적으로 요청을 저장했다가 삭제하는 방식으로 작업 흐름을 HashSet으로 구현해서 Full GC가 발생한 것 같다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322624-84318456-ce21-4613-a01b-575e990c3f7b.png"/>
</p>

### 스트레스 테스트 진행

스트레스 테스트는 VUser 120까지 올려가며 테스트를 진행했다. 

> 120이란 수치는 프로덕션 환경에서 부하 정도를 측정하는 게 아닌 기술 간 비교를 위해 임시적으로 선택했다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322674-8bb3266b-9dd3-47d8-a427-8ca21b69dd74.png"/>
</p>

앞의 테스트와 마찬가지로 29개의 스레드를 활용해 진행하고 있는 모습을 볼 수 있다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322718-bc49a572-cf2e-49d3-9566-a58c71428596.png"/>
</p>


### 스트레스 테스트에서 네트워크 IO 분석


네트워크 입력 양을 확인했을 때, 제일 많았던 양은 5 분간 1.1 MB가 전송됐을 때이며, 네트워크 출력도 일정하게 오르는 것을 볼 수 있다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/230322800-a80fc98c-f121-4b84-b4b0-7951c57c2e1a.png"/>
</p>


## Webflux 성능 테스트 과정


### Code


Blocking되는 코드를 비동기로 요청해서 처리한다.

```java
@PostMapping("/code")
public Mono<Boolean> executeCode(@RequestBody String code) {
    String id = UUID.randomUUID().toString();
    return Mono.fromCallable(() -> execute(id, code))
        .subscribeOn(Schedulers.boundedElastic())
        .timeout(Duration.ofSeconds(2));
}

@SneakyThrows
public Boolean execute(String requestId, String code) {
    log.info("Start execution request id is {}", requestId);
    // 코드가 실행되는 시간을 가정한다.
    Thread.sleep(1_500);
    log.info("End execution request id is {}", requestId);
    return true;
}
```


코드로 이해가 어려울 것 같아 해당 코드가 찍어내는 로그를 가져왔다. 많은 요청이 들어오는 순간에 로그 기록을 봤을 때, 응답을 기다리는 동안 다른 요청을 처리하는 모습을 볼 수 있다.

```java
[undedElastic-10] ... : Start execution request id is d3f3fd31-75d9-40a6-bb2f-17ec99eb3368
[oundedElastic-9] ... : Start execution request id is b21378f2-65f6-48bc-8f1f-d2ae629c5344
[oundedElastic-6] ... : Start execution request id is 63c8dcf8-8515-48ae-9628-f9345e0615e5
[oundedElastic-7] ... : Start execution request id is 9abdb597-4d43-4d34-b2a6-11e6baac9390
[oundedElastic-8] ... : End execution request id is ab8ce7bd-ba85-4469-969a-e77381cf6c3a
[oundedElastic-9] ... : End execution request id is b21378f2-65f6-48bc-8f1f-d2ae629c5344
[undedElastic-10] ... : End execution request id is d3f3fd31-75d9-40a6-bb2f-17ec99eb3368
[oundedElastic-6] ... : End execution request id is 63c8dcf8-8515-48ae-9628-f9345e0615e5
[oundedElastic-7] ... : End execution request id is 9abdb597-4d43-4d34-b2a6-11e6baac9390
[oundedElastic-7] ... : Start execution request id is 15cb2e1e-61d9-4fcf-9bc1-dfe067c543b8
...
```


### 로드 테스트 진행


VUser 최대 6까지 테스트를 진행한 모습을 보면 평균적으로 1.57 초의 응답 시간을 제공했다. 이슈는 23시 05분에 요청의 응답이 최대 30분 가량 지연됐다는 점이다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228321899-7772f1c0-da03-4be2-ae64-309953bfd2e7.png"/>
</p>


대기 시간이 2초가 넘으면 종료되도록 설정했지만, 요청이 유실된 건 Blocking이 아니라 다른 문제로 보인다.

```java
return Mono.fromCallable(() -> execute(id, code))
    .subscribeOn(Schedulers.boundedElastic())
    .timeout(Duration.ofSeconds(2));
```


몇 개의 요청이 돌아오지 않은건지 파악해보니 6개의 요청이 문제였고, k6의 결과를 봤을 때 6 건의 요청이 실패한 것을 확인할 수 있었다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228321983-61c33c9a-fdde-4bfe-9867-9ff4a40453e9.png"/>
</p>

**k6에서 6 건의 실패 기록**

```java
WARN[1116] Request Failed                                error="Post \"http://3.35.180.6:8080/code\": read tcp 192.168.35.23:57746->3.35.180.6:8080: read: connection reset by peer"
WARN[1116] Request Failed                                error="Post \"http://3.35.180.6:8080/code\": read tcp 192.168.35.23:57517->3.35.180.6:8080: read: connection reset by peer"
WARN[1116] Request Failed                                error="Post \"http://3.35.180.6:8080/code\": read tcp 192.168.35.23:57778->3.35.180.6:8080: read: connection reset by peer"
WARN[1116] Request Failed                                error="Post \"http://3.35.180.6:8080/code\": read tcp 192.168.35.23:57690->3.35.180.6:8080: read: connection reset by peer"
WARN[1116] Request Failed                                error="Post \"http://3.35.180.6:8080/code\": read tcp 192.168.35.23:57790->3.35.180.6:8080: read: connection reset by peer"
WARN[1116] Request Failed                                error="Post \"http://3.35.180.6:8080/code\": read tcp 192.168.35.23:57805->3.35.180.6:8080: read: connection reset by peer"

running (30m00.3s), 0/6 VUs, 4392 complete and 0 interrupted iterations
default ✓ [======================================] 0/6 VUs  30m0s

     ✗ Execute Code API status check
      ↳  99% — ✓ 4386 / ✗ 6

```


이 상황에서의 JVM 상태 어떤지 파악해보면 알 수 있지 않을까 생각했다. 우선 스레드의 상태를 확인했을 때, 이 시점에 waiting 되는 스레드가 많았다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322083-c1c45781-07d7-4129-a341-ce56cce9876b.png"/>
</p>


waiting 상태여서 병목 현상의 문제가 될 수 있겠지만, 유실된 문제로 볼 수 없었다. 그래서 에러 로그를 살펴보는데 에러 로그를 찾을 수 없었다. 에러 로그가 작성되지 않은걸 보니 내가 고려한 문제 범위 밖에서 발생한 듯하다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322117-9d96964e-79db-4c51-925c-6fe5445bcc03.png"/>
</p>

### 스트레스 테스트


스트레스 테스트는 VUser를 최대 120까지 증가시키며 테스트했다. 스트레스 테스트에서는 요청 유실이 발생하지 않았다.

> 120이란 수치는 프로덕션 환경에서 부하 정도를 측정하는 게 아닌 기술 간 비교를 위해 임시적으로 선택했다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322235-03c3669f-fac8-44ee-81cd-2e29f9d54d39.png"/>
</p>

일정 시간이 지나면 실패하도록 유도한 대로 동작해줬고, 요청 지연을 최대할 줄일 수 있었다.

```java
2023-03-28T14:41:10.090Z ERROR 35845 --- [     parallel-1] a.w.r.e.AbstractErrorWebExceptionHandler : [fab09903-11713]  500 Server Error for HTTP POST "/code"

java.util.concurrent.TimeoutException: Did not observe any item or terminal signal within 2000ms in 'subscribeOnCallable' (and no fallback has been configured)
	at reactor.core.publisher.FluxTimeout$TimeoutMainSubscriber.handleTimeout(FluxTimeout.java:295) ~[reactor-core-3.5.4.jar!/:3.5.4]
	Suppressed: reactor.core.publisher.FluxOnAssembly$OnAssemblyException:
Error has been observed at the following site(s):
	*__checkpoint ⇢ Handler hello.deliveryrequestwebflux.CodeJudgeController#executeCode(String) [DispatcherHandler]
	*__checkpoint ⇢ org.springframework.web.filter.reactive.ServerHttpObservationFilter [DefaultWebFilterChain]
	*__checkpoint ⇢ HTTP POST "/code" [ExceptionHandlingWebHandler]
Original Stack Trace:
		at reactor.core.publisher.FluxTimeout$TimeoutMainSubscriber.handleTimeout(FluxTimeout.java:295) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.publisher.FluxTimeout$TimeoutMainSubscriber.doTimeout(FluxTimeout.java:280) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.publisher.FluxTimeout$TimeoutTimeoutSubscriber.onNext(FluxTimeout.java:419) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.publisher.FluxOnErrorReturn$ReturnSubscriber.onNext(FluxOnErrorReturn.java:162) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.publisher.MonoDelay$MonoDelayRunnable.propagateDelay(MonoDelay.java:271) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.publisher.MonoDelay$MonoDelayRunnable.run(MonoDelay.java:286) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.scheduler.SchedulerTask.call(SchedulerTask.java:68) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at reactor.core.scheduler.SchedulerTask.call(SchedulerTask.java:28) ~[reactor-core-3.5.4.jar!/:3.5.4]
		at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264) ~[na:na]
		at java.base/java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:304) ~[na:na]
		at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136) ~[na:na]
		at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635) ~[na:na]
		at java.base/java.lang.Thread.run(Thread.java:833) ~[na:na]

2023-03-28T14:41:10.093Z ERROR 35845 --- [oundedElastic-9] reactor.core.publisher.Operators         : Operator called default onErrorDropped

java.lang.InterruptedException: sleep interrupted
	at java.base/java.lang.Thread.sleep(Native Method) ~[na:na]
	at hello.deliveryrequestwebflux.CodeExecution.execute(CodeExecution.java:28) ~[classes!/:0.0.1-SNAPSHOT]
	at hello.deliveryrequestwebflux.CodeJudgeController.lambda$executeCode$0(CodeJudgeController.java:27) ~[classes!/:0.0.1-SNAPSHOT]
	at reactor.core.publisher.MonoCallable.call(MonoCallable.java:72) ~[reactor-core-3.5.4.jar!/:3.5.4]
	at reactor.core.publisher.FluxSubscribeOnCallable$CallableSubscribeOnSubscription.run(FluxSubscribeOnCallable.java:227) ~[reactor-core-3.5.4.jar!/:3.5.4]
	at reactor.core.scheduler.SchedulerTask.call(SchedulerTask.java:68) ~[reactor-core-3.5.4.jar!/:3.5.4]
	at reactor.core.scheduler.SchedulerTask.call(SchedulerTask.java:28) ~[reactor-core-3.5.4.jar!/:3.5.4]
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264) ~[na:na]
	at java.base/java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:304) ~[na:na]
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136) ~[na:na]
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635) ~[na:na]
	at java.base/java.lang.Thread.run(Thread.java:833) ~[na:na]

```

> 예외 로그에서 신기한건 병렬 스레드가 예외를 반환하고, 동작하던 스레드가 받아 리턴해주는 방식으로 동작하고 있었다. 신기하다.


그럼 JVM 모니터링에서는 어떻게 나올까? 예상한 대로 열심히 5XX 응답을 반환하고 있었다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322287-ed24367b-9419-46ed-8501-e52028ce8318.png"/>
</p>

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/228322326-a8069ae6-cab3-4e9a-b1da-512ae71df176.png"/>
</p>

요청량이 많아지는 만큼 스레드의 양도 많아졌다. 그래도 2조의 타임아웃 시간을 제한한 덕분에 스레드를 잘 관리할 수 있었던 장점이 있었다.

<p align="center">
  <img width="800" src="![image](https://user-images.githubusercontent.com/92219795/228322392-40d05d91-e6c3-41f6-93e4-ecdc949c2cff.png)"/>
</p>


### 스트레스 테스트에서 네트워크 IO 분석

네트워크 입력량은 가장 많았을 때, 5분간 1.01 MB 데이터가 전송됐고, MVC 보다 부하 발생이 더 빠르게 진행되는 것을 파악할 수 있었다.

> 출력은 1.78 MB 된 이유를 예측해보면 Mvc에서 모든 응답 데이터에는 Body에 데이터가 없지만, Webflux에서는 일정 시간이 지나면 Error를 반환하도록 설정했기 때문에 Body에 데이터가 실릴 가능성이 있기 때문이다.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/92219795/230322733-21332212-7ba2-45ae-a005-bb004f8f1569.png"/>
</p>

요청 수가 많은 Mvc 패턴에서 오히려 네트워크 IO 부하가 많으리라 예상했는데, 그렇지 않았다. 오히려 Webflux가 요청이 몰리는 현상이 심했다.


## 정리

- Webflux와 Mvc 패턴 방식의 구현의 CPU 사용률 차이가 발생하지 않있지만 스레드 개수의 차이는 발생했다. Webflux가 조금 더 적었다.
- Webflux의 평균 응답시간은 2초이고 Mvc의 평균 응답 시간은 6초이며 사용자의 요청이 많아질수록 Weblfux는 제한 시간 안에 처리하지 못했고, MVC는 재시도 횟수를 늘어났다.
- 로드 테스트 과정에서 Short Polling은 초당 최대 40번까지 요청을 처리해야 하고, Webflux는 초당 25까지 처리해야 하는 걸로 미루어볼 때, Webflux 부하 발생이 더 빠르게 다가온다는 것을 예상할 수 있었다.