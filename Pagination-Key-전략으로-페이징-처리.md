### 1.1 문제 인식

프로젝트 개발 과정에서 `5백만 건`의 더미 데이터를 넣어서 전체적인 성능 테스트를 진행하였고, 페이징 처리 과정에서 `SQLTransientConnectionException`으로 인한 조회 실패와 그로 인한 병목이 생겨서 성능의 저하를 발견하였습니다.
- `offset = 1000, limit = 10, count(*)` 으로 다양한 검색 조건과 정렬 조건을 넣어서 테스트를 진행 해 본 결과 `총 150`번의 아주 적은 API 호출 회수임에도 불구하고 안 좋은 성능을 보여 줬습니다.**(6,944ms)**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/89bc7f0d-92f3-40c7-86ea-f33635d02834"><br>
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/13ab7c3c-d6b7-47f7-a422-b463014b217f">
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/df143fdb-fc8c-4164-bde2-3daafddb64fb">

***

### 1.2 원인 분석

offset=N은 `1~N` 개의 데이터를 전부 읽고, `limit` 개수만큼 결과를 반환합니다. 여기서 생각해야 할 부분은 `offset 지점부터 데이터를 읽는 게 아니라 1부터 N까지 불필요한 조회를 한다는 것입니다.`  또한 `count(*)` 같은 경우 `대게 limit 없이` 사용하기 때문에 얼마큼 있을지 모르는 데이터를 전부 접근하는 것은 성능에 크게 악영향을 끼치는 것을 알았습니다.


***

### 1.3 개선 방안

`Pagination Key`를 사용하는 방식으로 개선을 하였습니다. 쉽게 말하면 offset의 1~N 까지 불필요한 조회를 없애고, `Pagination Key가 지정한 레코드부터 limit` 만큼의 데이터를 읽는 방식입니다.

**Pagination Key 쿼리 작성시 주의할 점**

1. `1회차` 쿼리와 `N 회차` 쿼리의 SQL 문이 다릅니다. 처음 쿼리는 첫 번째 레코드부터 조회를 하면 되지만 그 이후 쿼리는 `key 값을 기준`으로 조회를 해야 하기 때문입니다.
    
    ```sql
    -- 1회차 
    SELECT *
    FROM sales_posts
    ORDER BY id
    LIMIT 10;
    
    -- N회차
    SELECT *
    FROM sales_posts
    WHERE id > lastId 
    ORDER BY id
    LIMIT 10;
    ```
    

2. `정렬 기준`이 되는 컬럼이 Pagination Key 컬럼에 해당됩니다. 
- 정렬으로 사용되는 컬럼에는 반드시 데이터를 `식별할 수 있는 컬럼`이 포함되어야 합니다.
- 만약 정렬 기준 컬럼이 2개 이상이라면 해당 컬럼에 대해 `복합 인덱스`를 설정해야 내부적으로 정렬이 발생하지 않습니다.
- 위에 쿼리처럼 N 회차 쿼리를 진행한다면 key에 해당하는 레코드와 같은 가격인 레코드에 대해서 `데이터 누락`이 발생할 수도 있기 때문에 `WHERE 조건`을 추가해야 합니다. 만약 아래의 쿼리에서 price > {key.price} 조건만 사용한다면 가격이 같은 레코드는 데이터 누락이 발생합니다.
    
    ```sql
    -- N회차 잘못된 쿼리
    SELECT *
    FROM sales_posts
    WHERE (price > {key.price})
    ORDER BY price, id
    LIMIT 10;

    -- N회차 데이터 누락 방지 조건
    SELECT *
    FROM sales_posts
    WHERE (price > {key.price}) OR (price = {key.price} AND id > {key.id}) 
    ORDER BY price, id
    LIMIT 10;
    ```

***

### 1.4 결론

완벽하게 동일한 조건의 비교라고 할 순 없지만 `API 처리 평균 소요 시간`이 `6,944ms` -> `9ms` `약 777`배 시간 단축이 되었습니다. 

<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/d7051c4b-4a7e-4cfb-82be-0977652250bb">
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/4b1fd40c-91a8-44cd-99c5-bee91954996b">


성능으로만 보면 Pagination Key이 무조건 좋은 거 같지만 `고려해야 할 점`이 있습니다. Pagination Key 컬럼에는 반드시 인덱스를 걸어야 하기 때문에 `복잡한 검색 조건의 쿼리` 이거나, `이미 인덱스가 많아서 더 이상 인덱스를 추가 할 수 없다면` Pagination Key 방식을 고려해야합니다.






