### 개요

for-work 에서 가장 중요한 비지니스 로직은 `결제`, `메일 발송` 입니다. 

따라서 해당 로직에 `@Retryable` 을 활용해서 예외 발생시 `재시도`를 할 수 있는 기능을 추가 하였고 별도의 `RetryLog`, `MailLog` 테이블을 만들어서 관련 정보를 `저장` 하도록 설계 하였습니다. 

또한 결제 같은 경우 고객의 실수 일명 `따닥` 이슈에 대해 서버에서 안전 하게 처리할 수 있는 `검증 로직`도 구현 하였습니다. 

***


### 결제 요청 멱등성 보장 하기
동일한 결제 요청 즉 Post 요청에 대해 멱등성을 보장해야 결제 시스템의 안정성을 높일 수 있습니다.

따라서 결제에 대한 문자열 타입 requestId를 아래와 같은 패턴으로 만들어서 중복 결체 요청을 조기에 차단 하였습니다.
- requestId = 현재 시간 (millis) / 5000 + "_" + userId + "-" + uuid 5자리
```java
    // 동일 유저가 5초 이내에 재 요청을 할 경우 예외 발생
    @Transactional(readOnly = true)
    public void validRequestId(String requestId) {
        orderRepository.findByRequestId(requestId).ifPresent(order -> {
            if (isRequestIdEqual(order.getRequestId(), requestId)) {
                throw new ApiException(OrderErrorCode.ORDER_ALREADY_REQUEST);
            }
        });
    }
```
**해당 로직과 발생할 수 있는 엣지 케이스에 대해 단위 테스트를 통해 검증까지 하였습니다.**

1. 같은 유저가 주문 요청을 5초 이내로 반복 하면 예외를 발생 시킨다.
2. 같은 유저가 주문 요청을 5초 이후로 반복 하면 예외를 발생 시키지 않는다.
3. 서로 다른 유저가 주문 요청을 5초 이내로 반복 하면 예외를 발생 시키지 않는다.

```groovy
    def "같은 유저가 주문 요청을 5초 이내로 반복 하면 예외를 발생 시킨다."(){
        given:
        var firstRequestId = "3900_1-12345"
        var secondRequestId = "4900_1-54321"
        var order = Order.builder()
                .id(1L)
                .requestId(firstRequestId)
                .build()

        orderRepository.findByRequestId(secondRequestId) >> Optional.of(order)

        when:
        orderService.validRequestId(secondRequestId)

        then:
        var e = thrown(ApiException.class)
    }

    def "같은 유저가 주문 요청을 5초 이후로 반복 하면 예외를 발생 시키지 않는다."(){
        given:
        var firstRequestId = "3900_1-12345"
        var secondRequestId = "5100_1-54321"
        var order = Order.builder()
                .id(1L)
                .requestId(firstRequestId)
                .build()

        orderRepository.findByRequestId(secondRequestId) >> Optional.of(order)

        when:
        orderService.validRequestId(secondRequestId)

        then:
        noExceptionThrown()
    }

    def "다른 유저가 주문 요청을 5초 이내로 반복 하면 예외를 발생 시키지 않는다."(){
        given:
        var firstRequestId = "3900_1-12345"
        var secondRequestId = "4900_2-54321"
        var order = Order.builder()
                .id(1L)
                .requestId(firstRequestId)
                .build()

        orderRepository.findByRequestId(secondRequestId) >> Optional.of(order)

        when:
        orderService.validRequestId(secondRequestId)

        then:
        noExceptionThrown()
    }
```

***


### 결제 관련 재시도 & 로그 등록

1. 결제 로직에서 `네트워크` 관련 `에러`로 으로 인해 실패 하게되면 아래의 코드 처럼 2초간격으로 1번 `재시도`를 하도록 설계 하였습니다. 이는 `사용자의 경험`을 상승 시키는 것 뿐만 아니라 적절한 제한 시간을 설정하여 `쓰레드`의 `대기 시간`을 `최소화` 하여 서버의 부하도 최소화 할 수 있는 효과를 얻을 수 있습니다.

```java
    @Retryable(
            value = {SocketTimeoutException.class, ConnectTimeoutException.class},
            maxAttempts = 1,
            backoff =  @Backoff(delay = 2000)
    )
```


2. `@Retryable` 이 정상적으로 `재시도`를 하는지 `테스트`는 포스트맨 `Mock server`를 만들어서 테스트를 진행 하였습니다.
   <img width="700" height="30" alt="image" src="https://github.com/user-attachments/assets/56dadab0-1beb-4d4f-aeb6-9248619d72e5">

3. 서버에 문제로 `상태코드 500` 관련 결제 실패시 관련 정보를 별도의 `RetryLog` 테이블에 저장 하고, `사용자`에겐 `적절한 오류 메세지`를 제공해서 사용자의 이탈을 최소화 하도록 설계 하였습니다.

```java
     private void throwApiExceptionIfStatusCode500(Exception e, String retryId, RetryType confirm) {
        if (e instanceof RestClientResponseException restException) {
            if (restException.getStatusCode().is5xxServerError()) {
                retryLogService.register(retryId, confirm, e);
                throw new ApiException(TransactionErrorCode.SERVER_ERROR);
            }
        }
    }
```



4. 결제를 정상적으로 성공 한다면 PG 에서 제공하는 고유한 `PaymentKey`가 존재 하는데 이를 `Transcations` 테이블을 만들어서 주문에 대한 `결제 정보` 및 `PaymentKey`를 저장 하여 고객이 추후 환불 및 결제 관련 요청을 할때 처리 할 수 있도록 설계하였습니다.

```java
// 결제 성공시
ConfirmPaymentRequest body;
Transaction tx = Transaction.create(currentUser, body.getRequestId(), body.getPaymentKey(), body.getAmount(), TransactionType.PAYMENT);
                 transactionRepository.save(tx);  
```

***

### 최종 흐름 및 정리

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/a391d5bc-294e-4635-950a-f378c0ff4802" /></br>

핵심 비지니스 로직에 대해`재시도` 기능을 도입 해서 서비스에 `안정성`을 높였고, 관련 `로그`를 저장하여 추후 문제가 발생 했을시 `대처`가 가능 하도록 서비스를 설계 하였습니다.