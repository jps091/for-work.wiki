현재 프로젝트에서는 MYSQL 서버 1대만으로 모든 트래픽을 처리하고 있습니다. 해당 서버 장애 시 전체 서비스가 문제가 되는 상황을 예방하기 위해 `고가용성`을 확보 차원에서 `레플리케이션`을 도입하였습니다.

### 1. 멀티 레플리케이션 적용

원본 서버(Source)에 레플리카 2대를 추가하여  `멀티 레플리케이션`을 적용하였습니다.

- 소스 서버와 레플리카 서버가 1대1 관계이면 싱글 레플리케이션 방식
- 2대의 레플리카 서버에 부하를 동일하게 분산 시키기 위해 datasouce 설정에 `로드밸런스` 옵션을 사용하였습니다.

```yaml
jdbc-url: jdbc:mysql:loadbalance://localhost:3308,localhost:3309/forwork
```

---

### 2. 복제 타입 선택

소스 서버와 레플리카 서버는 서로 약속된 방식을 통해 복제를 진행합니다.  `위치 기반` 복제 타입은 특정 복제 이벤트가 다른 서버에 동일한 위치에 저장되는 것이 보장되지 않기 때문에 소스 서버 장애 발생 시 다른 소스 서버로 교체할 때 복구가 어렵다는 점이 있습니다. 따라서 `GTID` 복제 타입 방식을 적용 하였습니다.

**Binary-Log 위치 기반 복제 타입**

`Binary-Log` 위치 기반 복제 타입은 소스 서버에 발생된 모든 DDL, DML, 메타데이터 변경의 기록을  Binary-Log에 반영을 하는데 반영된 파일의 위치를 토대로 레플리카 서버의 `Relay-Log`에 기록하여 복제하는 방식입니다.<br><br>
<img width="500" height="250"  alt="image" src="https://github.com/user-attachments/assets/87d80df8-465c-4c91-88c3-a693517abc0c"><br><br>


**GTID(Global Transaction Identifier) 복제 타입**

GTID 방식은 소스 서버에 발생된 모든 트랜잭션이 소스 서버의 `유니크한 ID`와 `트랜잭션 ID`로 결합하여 이를 식별하고 소스서버 Relay-Log 파일에 기록합니다.

```
소스 서버 UUID + 트랜잭션 ID
550e8400-e29b-41d4-a716-446655440000:10
```

---

### 3. 동기화 방식

`반동기 동기화 방식`을 선택하면 소스 서버와 레플리카 서버의 `간극`을 줄일 순 있지만, 그만큼 성능이 느려지는 점이 있습니다. 상황에 맞게 동기화 방식을 선택하고 어떤 걸 더 중점을 둔 서버인지 판단하고 선택을 하는  것이라고 생각합니다. 저는 데이터 정합성 향상에 초점을 맞춰 `반동기 동기화 방식`을 적용했습니다.<br><br>

**비동기 동기화 방식**

소스 서버는 레플리카 서버에 발생한 이벤트 전파하기 이전에 자신의 데이터파일에 변경 내역을 커밋을 진행합니다.<br><br>
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/e9a78de2-cd62-4890-b5ef-6677f94da80f">


**반동기 동기화 방식**

전파한 이벤트가 레플리카 서버 Relay-Log 파일에 write 되고 ack 신호를 받으면 소스 서버는 변경 내역을 커밋 합니다. 여기서 레플리카의 데이터 파일에 커밋 되는 시점까지가 아니라 로그파일에 write 하는 시점을 기준으로 해서 반동기 방식이라고 합니다.<br><br>
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/ec977a80-9d30-4275-845f-59306ade7801">

---

### 4. 실제 서버 로직에 적용

추가한 레플리카 서버 2대에 대해서 `읽기 전용`으로 @Transactional(readOnly = True)가 선언된 메서드에만 동작하도록 설정하였습니다.

```java
public class RoutingDataSource extends AbstractRoutingDataSource {
  @Override
  protected Object determineCurrentLookupKey() {
      return TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? SLAVE : MASTER;
  }
}
```

---

### 5. 성능 측정 결과

테스트 시나리오는 30분 동안 300명이 동시에 읽기, 쓰기 요청을 하는 상황 입니다.<br><br>
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/305bd667-61c6-4ad0-b403-893474d23e96">
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/fc1ed70d-c349-4c16-b1f3-8070e08f55de">


기존 1대의 서버에서 모든 요청을 처리했다면, 레플리카를 도입해, 트래픽 분산 및 처리량 **70TPS -> 101TPS 43%** 개선 및 고가용성을 확보할 수 있었습니다.