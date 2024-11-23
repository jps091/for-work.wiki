SELECT FOR UPDATE를 활용한 부정적락 & JPA에서 제공하는 긍정적 락에 대해 공부를 하면서 락을 사용하지 않고 ‘**RACE CONDITION 문제를 해결할 수 없을까?**’ 라는 문제로 고민을 하였습니다.
- LOCK 포스팅은 [여기](https://github.com/jps091/for-work/wiki/MVCC-&-SELECT-FOR-UPDATE)를 클릭 해주세요.
---

### 1. 개발 초기 락을 사용하여 동시성 문제 해결

인프라에서 데이터베이스 서버만 존재했을 때 동시성 이슈를 해결을 해야만 했습니다. 따라서 락을 사용하기로 하였고 `공유 락`, `긍정적 락`, `비관적 락` 3개가 후보군 이였습니다. 

- 판매량 업데이트 과정은 쓰기 과정이고 여기서 공유 락을 사용하게 되면 결국 `Lock Upgrade`(share → update)를 해야 하는데 이 과정에서 `데드락`이 발생할 확률이 매우 높기 때문에 배제하였습니다.
- 성능을 고려해서 처음에는 낙관적 락을 적용하였지만, 동시 요청의 빈도가 올라갈수록 충돌로 인한 `롤백`이 매우 빈번하게 발생하였습니다.
- 따라서 최종적으로 SELECT FOR UPDATE 비관적 락을 사용하였고, 레디스 같은 다른 원격 데이터베이스 서버를 사용하고 있지 않기 때문에 데드락 발생 확률이 낮다고 판단하여 도입하였습니다.

---

### 2. 레디스 도입 이후 분산 락 고민

스프링에서 레디스 관련 의존성을 주입받으면 `Lettuce`가 기본 Client로 제공이 되는데 Lettuce에서 `SETNX`를 통해 분산락을 구현할 수 있었지만 도입하지 않았습니다.

- SETNX는 KEY 값이 존재하지 않을때만 값을 설정할 수 있습니다. 즉 SETNX 명령어를 사용해 KEY가 존재하지 않을 때 락을 획득하고 작업을 다 끝냈을 때 락을 해제하는 방식입니다.
- 여기서 락을 보유하지 못한 쓰레드들은 락 해제 여부를 `스핀 락` 방식으로 취득을 합니다. Sleep을 걸어 어느 정도의 부하는 막을 수 있지만 레디스 서버에 부하가 가는건 마찬가지이기 때문에 사용하지 않았습니다.
- 시도해 보진 않았지만 Redisson의 pub/sub을 활용해 문제를 해결하는 방법도 있습니다.

---

### 3. RabbitMQ & 레디스의 단일 쓰레드 동작 방식을 활용

레디스는 `단일 쓰레드` 동작 방식이기 아무리 많은 요청이 동시에 와도 1개씩 처리하는 특징을 가지고 있습니다. 비동기 큐와 적절히 조합해서 사용하면 락을 걸지 않고 `RACE CONDITION` 문제를 해결할 수 있다고 생각했습니다.

- Producer에서 판매 관련 메시지를 발행했을 때 해당 Consumer가 메시지를 소비할 때 판매량 1증가 로직을 추가하였습니다.
- 레디스의 `INCR`을 활용해서 `Atomic` 하게 판매량을 업데이트하였습니다.

```java
@RabbitListener(queues = USER_BUYER, containerFactory = "customRabbitListenerContainerFactory")
public void sendBuyerMail(BuyerMessage message){
    EmailValidator.validate(message);
    mailSender.send(message);
    orderStatusUpdateService.updateOrderStatusSent(message);
    increaseResumeSalesQuantity(message);
}
// id를 기반으로 Key를 생성하여 INCR 실행
private void increaseResumeSalesQuantity(BuyerMessage message) {
    String key = "resume:" + message.getResumeId();
    redisStringUtils.safeIncrement(key);
}
```

위 코드로 동시에 발행된 메시지를 소비하여도 판매량의 정합성을 맞출 수 있었습니다. 이렇게 수정된 판매량을 실제 데이터베이스에 업데이트하려면 값을 꺼내고 동기화를 시켜줘야 하는  작업이 남아있습니다. 

- 비동기 큐를 사용했기 때문에 결과는 직접 챙겨야 하는 이슈 존재 → @Scheduled 해결
- 값을 꺼내고 동기화를 시키는 중에도 메시지가 발행되어 레디스에서 계속해서 판매량이 쌓이는 문제 → Lua 스크립트로 해결

```java
@Scheduled(fixedRate = 600000) // 10분마다 확인
public void syncRedisToDB(){
    Set<String> keys = redisStringUtils.getKeys("resume:*");
    if (keys == null || keys.isEmpty()) {
        log.info("No keys found [syncRedisToDB]");
        return;
    }
		// key:value에서 값을 깨내면 무조건 값을 0으로 초기화 시킴
    Map<String, Integer> syncData = redisStringUtils.syncAndResetKeys(keys);
    syncData.forEach((key, quantity) -> {
        Long resumeId = Long.valueOf(key.split(":")[1]);
        resumeRepository.updateSalesQuantity(resumeId, quantity);
    });

    // 값이 그대로 0이라면 동기화 작업중에 메시지 소비가 일어나지 않았기 때문에 삭제
    syncData.keySet().forEach(key -> {
        if ("0".equals(redisStringUtils.getValue(key))) {
            redisStringUtils.deleteKey(key);
        }
    });
}
```

---

### 4. 성능 측정 및 결론

Scouter의 SQL이 실행된 도표를 보면 왼쪽이 락을 사용한 부분인데 오른쪽과 엄청난 차이가 있는 것을 눈으로도 쉽게 파악할 수 있습니다.

<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/4392f575-5fc0-4cd2-89c0-c3780ef13e7e">
<img width="800" height="50" alt="image" src="https://github.com/user-attachments/assets/9427f441-b4ca-4523-b2d2-8f4e3430e178">
<img width="800" height="50" alt="image" src="https://github.com/user-attachments/assets/47188091-64bf-4261-a013-5acc4bcd2ec1">

- 실제로 Jmeter로 **측정 결과(216.2tps -> 1,000.3tps) 약 462%** TPS 향상을 알 수 있었습니다.

 판매량 같은 경우는 사용자에게 인기순 정렬을 하기 위한 데이터입니다. 따라서 실시간의 아주 정확한 정합성은 요구하지 않는다고 판단하여 락을 사용하지 않았습니다. 하지만 운영하는 서비스의 도메인이 실시간 정합성이 꼭 필요하다면 해당 방법은 적절하지 않은 걸 유의해야 합니다.