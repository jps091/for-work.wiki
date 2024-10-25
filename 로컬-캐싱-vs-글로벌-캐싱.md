### 개요
`커버링 인덱스`를 사용했음에도 불구하고 `추가`로 발생하는 `SQL 쿼리`를 `캐싱`으로 해결 하면 커버링 인덱스의 장점을 활용 할 수 있지 않을까? 라는 생각을 하게 되었습니다. 이력서 판매글의 썸네일 이미지는 6개로(back, front, android, ios, devops, ai) 고정이 되어 있기때문에 6개 뿐인 데이터를 찾기 위해 쿼리를 발생 시키는 것 보단 캐싱을 하는 것이 데이터의 양이나 성능 측면에서 봤을 때 적절하다고 생각 했습니다.

### 3.1 문제 인식
썸네일 이미지 URL을 `레디스`에서 가져와 테스트를 진행 하였습니다. 하지만 성능은 기존(`멀티컬럼인덱스`) 방식보다 안 좋게 나왔습니다.

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/9731b531-3774-4fd7-b494-62a74e8b9e49">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/8b53a524-baba-4022-b1b1-c077d857b752">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/02aad111-b047-47fe-8d66-826efa432823">

### 3.2 원인 분석

캐싱 전략을 이용 했지만 결국 별도의 레디스 서버에 캐싱을 한 것이기 때문에 `별도`의 `트래픽` 발생 하였습니다. 결국 6개의 레코드가 존재하는 테이블에서 PK로 데이터를 찾아와 1번의 쿼리로 요청을 처리하는 것이 성능 측면에서 더 적은 자원을 소모 하였기 때문에 성능 향상을 이루지 못한 것으로 파악 했습니다.

### 3.3 개선 방안

썸네일 이미지는 거의 바뀌지 않기 때문에 글로벌 캐시로 공유 하지 않아도 된다고 생각하고 `로컬 캐시`를 도입 하였습니다.

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/625e7b47-5082-4393-b62b-af1155d19e45">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/15e9f215-24f1-4a2f-8c44-291fde40b7d7">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/77a95c42-1a77-4ad8-a805-ba08289b735d">

**`평균 소요시간`(ms) `1192` -> `1258` -> `989` -> `1062` -> `870`**


