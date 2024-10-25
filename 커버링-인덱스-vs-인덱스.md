결론부터 말씀 드리면 커버링 인덱스 보다 일반적인 멀티 컬럼 인덱스를 사용 하는 것이 성능적으로 더 좋았고 해당 이유를 분석 하였습니다.

**2.1 문제** **인식**

 - Offset을 사용 하지 않는 전략으로 1차적인 성능 향상을 이루었지만, 큰 부하 테스트도 진행 하였는데 생각보다 빠르지 않다는 것을 발견 하였습니다.<br>

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/bc222de3-2c47-40f7-9941-e50976823cce">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/cf230592-1a7e-4c97-a512-e38408999990">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/a923c0c1-a055-4a86-94f9-8270f66cfe9c">

 - `Query DSL의 Projections`를 활용해서 `필요한 컬럼`만 가져 오기로 하였고, 컬럼의 수가 많이 줄어들어서 `커버링 인덱스`도 도입 하였습니다. 여기서 텍스트 같은 데이터의 양이 많은 컬럼을 가져 오지 않고 커버링 인덱스까지 적용 하니 당연히 성능 향상이 이뤄질 것이라고 생각 하였습니다.

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/8c4683f4-eae8-4e3a-bf87-401c0bb817f5">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/d52992e3-5cad-4ff5-a4cf-0f3243241672">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/c6c430e5-51b9-4627-b5e8-61f7feec54b5">

 - 하지만 오히려 성능이 약간이지만 더 안 좋아진 것을 확인할 수가 있었고, 오히려 빨간점에 해당하는 쿼리는 `타임아웃`이 발생하는 상황도 일어 났습니다.

<img width="299" alt="image" src="https://github.com/user-attachments/assets/fae03214-e08d-4830-8ff7-fae4c5e4088d">

 - 해당 테스트가 제대로 커버링 인덱스를 타는지 `EXPLAIN` 을 통해 옵티마이저의 실행 계획도 확인 해보았지만 커버링 인덱스는 정상적으로 사용 하고 있었습니다.


<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/d359f2e9-3233-49cc-b787-231c33e69d82">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/449a1914-d944-48f1-8c83-7ac258f4d428">

**2.2 원인** **분석**

 - 판매글 테이블은 기본적으로 썸네일 이미지 테이블의 PK를 FK로 갖고 있는데 커버링 인덱스 사용을 위해 해당 ID를 우선 SLECT절을 통해 가져오고 추후 비지니스 로직에서 썸네일 이미지 테이블을 `조회 하는 로직`이 포함 되어 있었습니다. 실제 테이블 조회 없이 인덱스만 활용해서 빠른 결과를 낼 수 있는 커버링 인덱스의 장점을 썸네일 테이블 조회 로직이 추가되면서 장점을 활용 하지 못하고 오히려 성능저하의 원인임을 파악 했습니다.

**2.3 개선** **방안**

 - 필요한 컬럼만을 가져오는 방법은 유지하면서 썸네일 이미지 테이블을 조인하여 추가로 썸네일 이미지 URL을 SELECT 절에 추가 하였습니다. 또한 커버링 인덱스 도입 전의 `멀티 컬럼 인덱스`를 사용 하였습니다.

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/8115802b-6961-4bc8-bcdb-ed40c51fe790">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/780a8ed6-000c-42d8-8fe3-f4eb65d70687">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/286fac33-0172-4d05-97c2-c2d506b3e0c2">

`평균 소요시간(ms)` `1192` -> `1258` -> `989` 















