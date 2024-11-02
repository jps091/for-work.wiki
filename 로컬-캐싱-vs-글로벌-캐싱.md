### 개요

`커버링 인덱스`를 사용했음에도 불구하고, `추가`로 발생하는 `SQL 쿼리` 때문에 성능 저하의 문제를 해결 하려고 고민 하였습니다.<br> 
[이전 포스팅 참고](https://github.com/jps091/for-work/wiki/%EC%BB%A4%EB%B2%84%EB%A7%81-%EC%9D%B8%EB%8D%B1%EC%8A%A4-vs-%EC%9D%B8%EB%8D%B1%EC%8A%A4)
- 추가로 발생하는 쿼리에 결과 값을 캐싱하고, 나머지 컬럼에 대해서 커버링 인덱스 도입을 시도 해보기로 하였습니다.

***


### 글로벌 캐시 (레디스 도입)

`레디스`를 도입 때 사용한 코드는 아래와 같습니다.
- `TTL 이 만료` 되었을 경우 수행 되는 로직을 구현 하였습니다.
- `레디스 서버 장애` 발생시 DB에서 가져오는 로직을 구현 하였습니다.

```java
    public String getThumbnailUrlByField(FieldType field) {
        try {
            String url = redisUtils.getData(field.toString());
            if (url == null) { // 만약 TTL이 만료 되어서 존재 하지 않는다면
                ThumbnailImage thumbnailImage = thumbnailImageRepository.getByFieldWithThrow(field);
                redisUtils.setDataWithTimeout(field.toString(), thumbnailImage.getUrl(), 7200L);
                return thumbnailImage.getUrl();
            }
            return url;
        } catch (Exception e) { // 레디스 서버 장애시
            log.error("redis server error", e);
            ThumbnailImage thumbnailImage = thumbnailImageRepository.getByFieldWithThrow(field);
            return thumbnailImage.getUrl();
        }
    }
```

5번의 평균 `성능 측정 결과` [이전 포스팅](https://github.com/jps091/for-work/wiki/%EC%BB%A4%EB%B2%84%EB%A7%81-%EC%9D%B8%EB%8D%B1%EC%8A%A4-vs-%EC%9D%B8%EB%8D%B1%EC%8A%A4)에서 결과와 나온 거의 비슷한 것을 알 수 있었습니다. **(947tps, 987ms)**

 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/9731b531-3774-4fd7-b494-62a74e8b9e49">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/8b53a524-baba-4022-b1b1-c077d857b752">
 <img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/02aad111-b047-47fe-8d66-826efa432823">

***

### 로컬 캐시 도입(Caffeine)

`단일 서버 환경`이고 썸네일 이미지 데이터는 거의 변할 가능성이 없기 때문에 로컬 캐시를 도입 해서 성능 측정을 해봤습니다. 레디스 서버와 통신하는 트래픽을 없애 성능 향상 기대를 할 수 있었습니다.

```java
    @Cacheable(value = "thumbnailUrls", key = "#fieldType", cacheManager = "caffeineCacheManager")
    public String getThumbnailUrl(FieldType fieldType) {
        ThumbnailImage thumbnailImage = thumbnailImageRepository.getByFieldWithThrow(fieldType);
        return thumbnailImage.getUrl();
    }
```

5번의 평균 `성능 측정 결과` **Redis 사용 (947tps, 987ms) → Caffeine (1050tps, 872ms)** `약 13%`의 `성능 향상`을 경험할 수 있었습니다.

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/625e7b47-5082-4393-b62b-af1155d19e45">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/15e9f215-24f1-4a2f-8c44-291fde40b7d7">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/77a95c42-1a77-4ad8-a805-ba08289b735d">



**로컬 캐시 사용시 고려할 점**
1. 만약 분산 서버 환경이라면 저장 공간의 효율성을 생각 해봐야 합니다. 
2. 또한 서비스간 자주 공유 되는 데이터라면, 분산 서버간의 데이터 일관성 문제를 일으킬 확률이 크기 때문에 사용을 고려 해야 합니다.


