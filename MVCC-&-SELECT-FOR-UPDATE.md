이력서 판매시 판매 수량을 업데이트 할때 Race Condition으로 인한 동시성 문제가 발생하는 것을 알았습니다. 해당 문제를 해결 하는 과정에서 습득한 지식을 서술 하였습니다.

---

### Repeatable-Read

Mysql 에서는 기본적으로  Repeatable-Read 수준의 격리 수준을 제공 합니다.  같은 Tx 내에서 SLECT를 반복적으로 하더라도 같은 결과를 보장 합니다. 해당 문제를 Lock을 걸어서 해결할 수도 있지만 그렇게 된다면 다른 Tx까지 영향을  끼쳐 성능 저하 문제가 발생할 수도 있기 때문에 Mysql에서는 Non-Locking Consistent Read(MVCC) 기법을 활용 합니다.

- Non-Locking Consistent Read : Mysql에서는 데이터를 변경할 때 Undo 라는 공간에 기존의 데이터를 Log형식으로 Tx-id와 함께 백업을 합니다. 이 부분에서 다른 Tx는 자신의 Tx-id 보다 작은 가장 최신의 커밋된 데이터를 읽기 때문에 Lock을 사용 하지 않고 Non-Repeatable-Read 문제를 예방할 수 있습니다.


<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/274e5a9c-d24a-4c0c-8b8a-8fd410ad104a">


### SLECT FOR UPDATE

Repeatable-Read와는 다르게 가장 최근에 커밋된 데이터에 대해서 slect를  합니다. 여기서 추가적으로 베타적 잠금을 걸기 때문에 Phantom Read, Lost Update 문제를 예방할 수 있습니다. 

- 여기서 주의할 점은 slect for update는 선택한 컬럼에 대해서만 x-lock을 지니고 있기때문에 팬텀리드를 완전히 막을순 없다.
- 아래의 쿼리에서 결과로 나온 id = 10 이상의 USER 레코드에 대해 베타적 잠금을 걸지만 이후에 id가 10 이상인 데이터 삽입은 가능 하기 때문이다.

```java

SLECT * FROM USERS WHERE id > 10 FOR UPDATE;
```

- x-lock을 지니고 있기 때문에 동시성 문제를 해결 해주지만 그만큼 다른 TX의 대기 시간도 길어지기 때문에 상황에 맞게 고려 해서 사용 해야 합니다.
- 따라서 무조건 SLECT FOR UPDATE를 사용 하기 보단 가능하면 WHERE 조건을 넣고 UPDATE 구문을 실행 하는 것도 방법이 될수 있습니다.

```java
    @Lock(value = LockModeType.PESSIMISTIC_WRITE)
    @Query("select r from ResumeEntity r where r.id IN (:resumeIds)")
    List<ResumeEntity> findByIdsWithPessimisticLock(@Param("resumeIds") List<Long> resumeIds);
```

---

### JPA Optimistic Lock

Mysql에서는 긍정적 락이라는 개념은 존재 하지 않습니다. 단지 select for update 를 사용 하지 않으면 select를 해서 update를 하는 순간에 x-lock을 획득 합니다. 그렇다면 JPA에서 제공 하는 Optimistic Lock은 무엇인지 알아 보았습니다.

```sql
UPDATE stock 
SET quantity = quantity + 1, version = 2 
WHERE id = 1 AND version = 1;
```

- 위 SQL을 살펴 보면 해당 판매량 1증가와 version을 2로 업데이트를 시도 하고있습니다. 여기서 만약 다른 트랜잭션에 의해 version이 이미 업데이트가 됐으면 해당 쿼리는 반영 되지 않습니다.

---

**정리**

긍정적락은 락을 걸지 않기 때문에 동시에 변경할 가능성이 낮을때 사용하면 좋습니다. 하지만 가능성이 높을때 사용을 하게 된다면 빈번한 UPDATE 쿼리 실패와 그에 따른 재시도가 일어나면 성능 저하 문제를 겪을 수 있습니다. 따라서 상황에 맞게 어떤 락 전략을 사용 할지 결정하는게 중요 하다고 생각 합니다.