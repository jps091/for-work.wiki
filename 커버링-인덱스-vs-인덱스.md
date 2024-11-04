결론부터 말씀드리면 커버링 인덱스 보다 일반적인 멀티 컬럼 인덱스를 사용하는 것이 성능적으로 더 좋았고 해당 이유를 분석하였습니다.

### 문제 인식

offset을 사용하지 않는 전략으로 1차적인 성능 향상을 이루었지만, `기존 9개의 컬럼`을 select절에 사용하는 점에 대해 개선 필요성 느꼈습니다.
```sql
SELECT title, id, price, thumbnailImageUrl,
       salesQuantity, field, level, status, registeredAt

```

***

**1. 시도 방안**

`Query DSL`의 `Projections`를 활용해서 `필요한 컬럼(5개)`만 가져오기로 하였고, 이를 통해서 `1번의 쿼리`로 최종 결과를 가져올 수 있게 로직을 구성하여 성능 측정을 하였습니다.
- 썸네일 이미지의 테이블의 총 레코드 개수는 6개로 매우 적으며, 해당 레코드를 조인해서 가져오는 방식입니다.
- 사용자가 높은 확률로 사용할 컬럼 3개를 카디널리티가 높은 순으로 선정 하여 복합 인덱스를 만들어 테스트 진행하였습니다.
```sql 
# 5개 컬럼
SELECT re.resumeId, re.price, re.filed, re.level, ti.url 
FROM sales_posts
JOIN RESUMES re on re.id = sales_posts.resume_id 
JOIN thumbnail_images ti ON ti.id = sales_posts.thumb_id;
CREATE INDEX ix_modifiedat_id_fiedl ON resumes(modified_at, resume_id, field); 
# 복합 인덱스
CREATE INDEX ix_salesQuantity_id_fiedl ON resumes(sales_quantity, resume_id, field); 
CREATE INDEX ix_price_id_fiedl ON resumes(price, resume_id, field);
```

**4번의 테스트 평균** 약 `1,169ms` 결과가 나왔습니다.

  | 1차 | 2차 | 3차 | 4차 | 평균
-- | -- | -- | -- | -- | --
복합인덱스 (쿼리1번)) | 1,091 | 1,203 | 1,169 | 1,215 | 1,169ms


<!-- notionvc: 29f53db0-25e2-4b10-b24d-39eb64ea157f -->


 <img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/c9921805-1c40-4505-b1af-853c74a6bb83">
 <img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/57509662-56a5-46ea-b7cd-ebd11e635957">

***

**2. 시도 방안**

SELECT, WHERE, ORDER BY 절에서 사용하는 컬럼의 `총개수는 6`개였고 이중 1개는 조인으로 가져오는 컬럼이였습니다. 따라서 5개 컬럼에 대해 커버링 인덱스를 만들고 썸네일 URL은 뒷단 로직에서 추가 쿼리로 가져오기로 하였습니다.  

```sql 
# 4개 컬럼 (커버링 인덱스 사용)
SELECT re.resumeId, re.price, re.filed, re.level
FROM sales_posts
JOIN RESUMES re on re.id = sales_posts.resume_id
ORDER BY modified_at, id
# 추가 쿼리
SELECT ti.url 
FROM sales_posts
JOIN thumbnail_images ti ON ti.id = sales_posts.thumb_id;
# 커버링 인덱스
CREATE INDEX ix_salesquantity_cover ON resumes(sales_quantity, resume_id, field, LEVEL, price);
CREATE INDEX ix_modifieAt_cover ON resumes(modified_at, resume_id, field, LEVEL, price);
CREATE INDEX ix_price_cover ON resumes(price, resume_id, field, LEVEL);
```

- **4번의 테스트 평균 결과** 약 `1,263ms` 결과가 나왔고 첫번째 시도 방법보다 `성능 저하`가 나타났습니다.

  | 1차 | 2차 | 3차 | 4차 | 평균
-- | -- | -- | -- | -- | --
커버링인덱스(쿼리2번) | 1,300 | 1,261 | 1,265 | 1,227 | 1,263ms


<!-- notionvc: d7afecb8-f85f-4726-a779-2d52b1346e68 -->

 <img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/20a79b4c-2a0a-46c4-8855-9790d14be42a">
 <img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/8020a489-83f4-42de-a976-76dc96025233">

- 해당 테스트가 제대로 커버링 인덱스를 타는지 `EXPLAIN` 을 통해 `옵티마이저의 실행 계획`도 확인 해보았지만 커버링 인덱스는 정상적으로 사용 하고 있었습니다.

  <img width="250" height="50" src="https://github.com/user-attachments/assets/1c30f006-9aac-4364-956b-a8571791a08a">
  <img width="250" height="50" src="https://github.com/user-attachments/assets/4883b6c5-cb23-4000-9bd0-576decf96592">

***

### 결과 분석

1. 추가로 발생된 쿼리로 인해 실제 테이블 조회 없이 `인덱스만 활용`해서 `빠른 결과`를 낼 수 있는 `커버링 인덱스의 장점`을 썸네일 테이블 조회 로직이 추가되면서 장점을 활용 하지못하고 오히려 `성능 저하의 원인`임을 파악했습니다.
2. 만약 성능이 더 좋게 나왔더라도, 5개 컬럼으로 구성된 인덱스 도입은 인덱스 저장 공간, 삽입, 수정, 삭제를 고려했을 때 `부적합`하다고 판단하였습니다.
3. 사용자의 패턴을 고려하여 **자주 사용될 가능성이 높은 3개의 컬럼**에 대해서만 `복합 인덱스`로 사용하기로 결정하였습니다.

















