결론부터 말씀 드리면 커버링 인덱스 보다 일반적인 멀티 컬럼 인덱스를 사용 하는 것이 성능적으로 더 좋았고 해당 이유를 분석 하였습니다.

**1 문제** **인식**

Offset을 사용 하지 않는 전략으로 1차적인 성능 향상을 이루었지만, 큰 부하 테스트도 진행 하였는데 생각보다 빠르지 않다는 것을 발견 하였습니다.

- 총 7만건의 요청을 처리하는데 걸린 시간 1192ms , TPS 약 800

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/9a27d80e-f705-42e5-8db1-ab401c7ebb99">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/59dcec2c-a0f8-4e33-be59-8502a00b36aa">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/9db171ca-de58-4c1d-9099-85a4cbcab331">


- Query DSL의 Projections를 활용해서 필요한 컬럼만 가져 오기로 하였고, 컬럼의 수가 많이 줄어들어서 커버링 인덱스도 도입 하였습니다. 여기서 텍스트 같은 데이터의 양이 많은 컬럼을 가져 오지 않고 커버링 인덱스까지 적용 하니 당연히 성능 향상이 이뤄질 것이라고 생각 하였습니다.

 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/92d5fec4-e910-4887-9d94-0a0b68dad071">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/c9394e88-da45-472d-a3ef-5bc099280452">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/66644f03-d466-47c7-8e87-c1515472410b">


- 하지만 오히려 성능이 약간이지만 더 안 좋아진 것을 확인할 수가 있었고, 오히려 빨간점에 해당하는 쿼리는 타임아웃이 발생하는 상황도 일어 났습니다. 

  <img width="400" height="50" alt="image" src="https://github.com/user-attachments/assets/9a4c17e5-3d1a-401e-b756-f8453581fa01">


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


***

### 최종 측정 결과


  | TPS | 평균 소요 시간(ms)
-- | -- | --
1차 (다수의 컬럼) | 810 | 1192
2차 (커버링인덱스,SQL 3번) | 790 | 1258
3차 (필요한 컬럼) | 950 | 989
















