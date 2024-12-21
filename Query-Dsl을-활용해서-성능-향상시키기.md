### ✔ 문제 인식

기존에 `Entity`에 필요한 데이터가 존재하지 않을 경우, `Jpql`의 `join fetch`를 사용해 데이터를 가져와 객체에 값을 바인딩하여 `Response`를 생성하는 방식으로 로직을 구성했습니다. 하지만, 다른 `Entity`에서 하나의 데이터만 필요한 경우에도 전체 테이블의 모든 열을 조회하게 되어 **불필요한 네트워크 트래픽**이 발생하고, 이는 **성능 저하**로 이어질 수 있다는 문제를 발견했습니다.

```sql
-- 3개의 컬럼으로 구성된 복합 인덱스 기본적으로 사용
CREATE INDEX ix_resume_id_field_level ON resumes(resume_id, field, level); 

-- 기존 쿼리 총 10개의 컬럼
SELECT id, price, ti.thumbnailImageUrl,modified_at
       salesQuantity, field, level, status, registered_at
JOIN resumes re on re.resume_id = sales_posts.resume_id 
JOIN thumbnail_images ti ON ti.id = sales_posts.thumb_id;
ORDER BY resume_id

```

### ✔ join fetch 가 해결 방안이 될 수 있을까?

`join fetch`를 사용하더라도 결국  `resumeEntity`와 `thumbnailImageEntity` 엔티티의 필드를 비지니스 로직에서 사용을 하게 된다면 결국 별도의 `쿼리`가 생성되고 `모든 컬럼`을 가져오기 때문에 장점이 없다고 말할 수 있습니다.

- 단 `resumeEntity`와 `thumbnailImageEntity` 엔티티의 필드를 비지니스 로직에서 사용하지 않는다면 `N+1` 문제 방지

 아래의 코드처럼 `join fetch`는 모든 열을 가져오는 방식으로 불필요한 데이터를 포함하게 됩니다.

```java
    @Query("select s from SalesPostEntity s" +
            " join fetch s.resumeEntity r" +
            " join fetch s.thumbnailImageEntity t")
            
```

### ✔ QueryDsl  사용

 `QueryDsl`의`Projections`을 사용하여 필요한 데이터만 선택적으로 가져오는 방식으로 **트래픽을 최소화**하고 성능을 개선하기로 결정했습니다. 다음과 같이 필요한 열만 선택적으로 조회하여, 데이터베이스에서 **최소한의 트래픽**으로 데이터를 가져옵니다.

```java
                .select(Projections.fields(SalesPostSearchDto.class,
                        resumeEntity.id.as("resumeId"),
                        resumeEntity.fieldType.as("field"),
                        resumeEntity.levelType.as("level"),
                        resumeEntity.price.as("price")
                
```

### ✔ 실제 성능 측정 비교(1192ms -> 989ms)

<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/5cc04f9d-24de-4694-b60c-958abb36a17a">
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/d1a3d429-9a2f-4093-8db5-26f3db14a794">


### ✔결론

실제 성능 측정 결과, 불필요한 데이터를 조회하지 않음으로써 성능이 크게 개선됨을 확인할 수 있었습니다. 간단한 데이터 조회에서는 **SpringDataJpa**나 **JPQL**로 충분하지만, 열이 많은 데이터에서 특정 컬럼만 필요할 경우에는 **QueryDsl**을 사용하여 성능을 최적화하는 것이 효과적입니다. 상황에 맞게 적절한 방법을 선택하는 것이 중요하다고 생각합니다.