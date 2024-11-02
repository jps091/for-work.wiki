결론부터 말씀 드리면 커버링 인덱스 보다 일반적인 멀티 컬럼 인덱스를 사용 하는 것이 성능적으로 더 좋았고 해당 이유를 분석 하였습니다.

### 문제 인식

Offset을 사용 하지 않는 전략으로 1차적인 성능 향상을 이루었지만, 기존 9개의 컬럼을 select절에 사용하는 점에 대해 개선 필요성 느꼈습니다.
```sql
SELECT title, id, price, thumbnailImageUrl,
       salesQuantity, field, level, status, registeredAt

```

***

**1. 시도 방안**

Query DSL의 Projections를 활용해서 필요한 컬럼(5개)만 가져 오기로 하였고, 이를 통해서 1번의 쿼리로 최종 결과를 가져올 수 있게 로직을 구성하여 성능측정을 하였습니다.
- 썸네일 이미지의 테이블의 총 레코드 개수는 6개로 매우 적으며, 해당 레코드를 조인해서 가져오는 방식입니다.

```sql 
# 5개 컬럼
SELECT resumeId, price, filed, level, ti.url 
FROM sales_posts
JOIN thumbnail_images ti ON ti.id = sales_posts.thumb_id; #조인
```
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/075f7c79-dce1-42fb-96e4-c6ddb2ecde17">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/b22d89ba-a412-45d9-8749-fab481db8d1d">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/1342465b-ebc9-44ff-8f58-8ecfb4b8c536">

5번의 테스트 평균 약 940TPS, 991ms 결과가 나왔습니다.

**2. 시도 방안**

1번 시도 방안에서 5개의 컬럼중 4개의 컬럼을 가져오는 쿼리를 사용하고 커버링 인덱스를 도입하였습니다. 그리고 나머지 썸네일 이미지 테이블의 1개의 컬럼은 뒷단 로직에서 추가로 쿼리를 실행하여 2번에 걸쳐서 최종 결과를 가져오는 방식을 시도 하였습니다.

 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/88c14cfd-23fd-4845-98b0-080d3db11333">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/c9394e88-da45-472d-a3ef-5bc099280452">
 <img width="173" alt="image" src="https://github.com/user-attachments/assets/bfee41e6-445f-4b3e-8789-5862dc81d5fd">

- 해당 테스트가 제대로 커버링 인덱스를 타는지 EXPLAIN 을 통해 옵티마이저의 실행 계획도 확인 해보았지만 커버링 인덱스는 정상적으로 사용 하고 있었습니다.

  <img width="250" height="50" src="https://github.com/user-attachments/assets/1c30f006-9aac-4364-956b-a8571791a08a">
  <img width="250" height="50" src="https://github.com/user-attachments/assets/4883b6c5-cb23-4000-9bd0-576decf96592">



***

**2 원인** **분석**

판매글 테이블은 기본적으로 썸네일 이미지 테이블의 PK를 FK로 갖고 있는데 커버링 인덱스 사용을 위해 해당 ID를 우선 SLECT절을 통해 가져오고 추후 비지니스 로직에서 썸네일 이미지 테이블을 조회 하는 로직이 포함 되어 있었습니다. 실제 테이블 조회 없이 인덱스만 활용해서 빠른 결과를 낼 수 있는 커버링 인덱스의 장점을 썸네일 테이블 조회 로직이 추가되면서 장점을 활용 하지 못하고 오히려 성능저하의 원인임을 파악 했습니다.

   <img width="250" height="50" alt="image" src="https://github.com/user-attachments/assets/43115fba-356a-4369-a784-1866674f7937">
   <img width="250" height="50" alt="image" src="https://github.com/user-attachments/assets/afdb2237-869d-4470-8afb-717567df9e6c">


***

**3 개선** **방안**

필요한 컬럼만을 가져오는 방법은 유지하면서 썸네일 이미지 테이블을 조인하여 추가로 썸네일 이미지 URL을 SELECT 절에 추가 하였습니다. 또한 커버링 인덱스 도입 전의 멀티 컬럼 인덱스를 사용 하였습니다.

 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/075f7c79-dce1-42fb-96e4-c6ddb2ecde17">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/b22d89ba-a412-45d9-8749-fab481db8d1d">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/1342465b-ebc9-44ff-8f58-8ecfb4b8c536">
















