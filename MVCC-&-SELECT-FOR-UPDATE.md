이력서 판매 시 판매 수량을 업데이트할 때 Race Condition으로 인한 동시성 문제가 발생하는 것을 알았습니다. 해당 문제를 해결하는 과정에서 습득한 지식을 서술하였습니다.

---

### Non-Locking Consistent Read

Mysql 에서는 기본적으로  `Repeatable-Read` 수준의 격리 수준을 제공합니다.  같은 Tx(트랜잭션) 내에서 SELECT를 반복적으로 하더라도 같은 결과를 보장합니다. 해당 문제를 Lock을 걸어서 해결할 수도 있지만 그렇게 된다면 다른 Tx까지 영향을  끼쳐 성능 저하 문제가 발생할 수도 있기 때문에 Mysql에서는 `Non-Locking Consistent Read(MVCC)` 기법을 활용합니다.

- Non-Locking Consistent Read : Mysql에서는 데이터를 변경할 때 `Undo` 라는 공간에 기존의 데이터를 `Log`형식으로 `Tx-id`와 함께 백업을 합니다. 이 부분에서 다른 Tx는 자신의 Tx-id 보다 작은 가장 최신의 커밋 된 데이터를 읽기 때문에 Lock을 사용하지 않고 `Non-Repeatable-Read` 문제를 예방할 수 있습니다.


<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/274e5a9c-d24a-4c0c-8b8a-8fd410ad104a">


### SLECT FOR UPDATE

Repeatable-Read와는 다르게 가장 최근에 커밋 된 데이터에 대해서 `SELECT`를  합니다. 여기서 추가적으로 `베타적 잠금`을 걸기 때문에 `Phantom Read`, `Lost Update` 문제를 예방할 수 있습니다. 

- 여기서 주의할 점은 `SELECT FOR UPDATE`는 선택한 컬럼에 대해서만 `x-lock`을 지니고 있기 때문에 `Phantom Read`를 완전히 막을 순 없습니다.
- 아래의 쿼리에서 결과로 나온 id = 10 이상의 USER 레코드에 대해 베타적 잠금을 걸지만 이후에 id가 10 이상인 데이터 삽입은 가능하기 때문입니다.

```java

SLECT * FROM USERS WHERE id > 10 FOR UPDATE;
```

- x-lock을 지니고 있기 때문에 동시성 문제를 해결해 주지만 그만큼 다른 TX의 대기 시간도 길어지기 때문에 상황에 맞게 고려해서 사용해야 합니다.
- 또한 외부 데이터베이스 서버 (ex:Redis)를 사용 하고 있다면 해당 서버의 응답이 느려지거나 장애가 생겼을 경우 mysql 서버에서도 락이 풀리지 않은 상태로 남아 있기 때문에 성능적 문제가 발생할 수 있는 점을 고려해야 합니다.

---

### JPA Optimistic Lock

Mysql에서는 긍정적 락이라는 개념은 존재하지 않습니다. 단지 `SELECT FOR UPDATE` 를 사용하지 않으면 `SELECT`를 해서 `UPDATE`를 하는 순간에 x-lock을 획득 합니다. 그렇다면 JPA에서 제공하는 `Optimistic Lock`은 무엇인지 알아보았습니다.

```sql
UPDATE stock 
SET quantity = quantity + 1, version = 2 
WHERE id = 1 AND version = 1;
```
- 엔티티에 `@Version`을 사용해서 테이블에 version 컬럼을 추가합니다. 
- 위 SQL을 살펴보면 해당 판매량 1증가와 version을 2로 업데이트를 시도하고 있습니다. 여기서 만약 다른 트랜잭션에 의해 version이 이미 업데이트가 됐으면 해당 쿼리는 반영되지 않습니다.

`Optimistic Lock`은 동시에 변경할 가능성이 낮을 때 사용하면 좋습니다. 하지만 동시에 변경할 가능성이 높을 때 사용을 하게 된다면 `빈번한 UPDATE 쿼리 실패`와 그에 따른 `재시도`가 일어나면 `성능 저하 문제`를 겪을 수 있습니다. 따라서 상황에 맞게 어떤 락 `전략`을 사용할지 결정하는 게 중요하다고 생각합니다.

---

### 최종 결론
최종적으로 SELECT FOR UPDATE 비관적 락을 사용하였고, 레디스 같은 다른 원격 데이터베이스 서버를 사용하고 있지 않기 때문에 데드락 발생 확률이 낮다고 판단하여 도입하였습니다.

- 판매량 업데이트 과정은 쓰기 과정이고 여기서 공유 락을 사용하게 되면 결국 Lock Upgrade(share → update)를 해야 하는데 이 과정에서 데드락이 발생할 확률이 매우 높기 때문에 배제하였습니다.
- 성능을 고려해서 처음에는 낙관적 락을 적용하였지만, 동시 요청의 빈도가 올라갈수록 충돌로 인한 롤백이 매우 빈번하게 발생하였습니다.