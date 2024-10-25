**1.1 문제** **인식**

프로젝트 개발 과정에서 2백만건의 더미 데이터를 넣어서 전체적인 성능 테스트를 진행 하였고,

판매글, 이력서 조회 과정에서 커넥션 타임아웃으로 인한 조회 실패와 그로 인한 병목이 생겨서 성능의 저하를 발견 하였습니다. 해당 로직의 코드를 살펴 보던 중 모두 페이징 처리와 관련에서 문제가 발생 한걸 알게 되었습니다.

테스트 환경 : Heap size : 2G connection pool size : 20 / timeout 5초

테스트 도구 : scoter, jmeter,

Offset = 1000, limit = 10 으로 다양한 검색 조건과 정렬조건을 넣어서 테스트를 진행 해본 결과 총 150번의 아주 적은 API 호출 회수 임에도 불구 하고 안 좋은 성능을 보여 줬습니다.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/13ab7c3c-d6b7-47f7-a422-b463014b217f">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/794b136b-0bc1-494b-aa47-a3427ee10371">

**1.2 원인** **분석**

데이터베이스이 offset 처리하는 방식을 살펴 보았습니다. `Offset = N`, `limit = 10` 은 10개의 데이터 레코드를 테이블의 N번째 부터 10개를 가져 오는 방식이 아니라 `1~N` 개의 해당하는 데이터 레코드를 전부 조회하고 10개를 반환 하는 방식에서 데이터가 점점 많아지면 그만큼 성능 저하가 발생 하는 걸 알게 되었습니다. 또한 전체 페이지 수를 나타내기 위해 사용하는 COUNT(*) 는 대게 limit 과 같이 사용하지 않는 패턴임으로 이 또한 성능저하의 결정적 원인 임을 알았습니다.

**1.3 개선** **방안**

프로젝트 내에서 사용자에게 1,2,3 형식의 페이징 UI를 꼭 사용하지 않아도 된다면 이전,다음,처음,마지막 버튼으로 offset,count(*)를 사용 하지 않고 페이징 처리를 하여 성능 향상을 시킬 수 있습니다.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b7a50dad-bab4-4c01-9238-382971f50cd6">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/cb6a3110-362f-46c2-832c-c9b03ee38d0b">

Offset 을 사용 하지 않아 완벽하게 동일한 조건의 비교라고 할 순 없지만 API 처리 평균 소요 시간이 `11764ms -> 12ms` `약 980`배 시간 단축이 되었습니다.





