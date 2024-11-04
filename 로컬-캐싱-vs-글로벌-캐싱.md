### 개요

[이전](https://github.com/jps091/for-work/wiki/%EC%BB%A4%EB%B2%84%EB%A7%81-%EC%9D%B8%EB%8D%B1%EC%8A%A4-vs-%EC%9D%B8%EB%8D%B1%EC%8A%A4)에 시도 했던 개선 방안에서 거의 변하지 않는 썸네일 URL 때문에 매번 조인하는 것에 대해 개선의 필요성을 느꼈습니다. 따라서 해당 컬럼을 캐시를 사용하기로 결정하였고, 로컬 캐시와 글로벌 캐시에 대해 차이점과 메모리 용량 제한에 따른 대응 전략에 대해 한번 알아 보았습니다.

**로컬 캐시**

- 로컬 캐시는 애플리케이션 내부에서만 유효하며, 동일한 애플리케이션 내의 여러 모듈이나 서비스 간에는 공유되지 않습니다.
- 또한, 메모리 내에 데이터를 저장하므로 매우 빠른 읽기 및 쓰기 성능을 제공합니다.
- 로컬 캐시는 애플리케이션의 JVM 내부 또는 로컬 서버에 저장되며, 외부에서 접근할 수 없습니다.

**글로벌 캐시**

- 글로벌 캐시는 여러 서버 또는 애플리케이션 간에 데이터를 공유할 수 있습니다.
- 글로벌 캐시는 주로 네트워크를 통해 데이터에 접근하므로 로컬 캐시에 비해 상대적으로 느린 읽기 및 쓰기 성능을 가질 수 있습니다.
- 글로벌 캐시는 주로 네트워크를 통해 외부 서버에 데이터를 저장하므로 여러 애플리케이션이 공유할 수 있습니다.

**캐시 메모리 용량 제한에 따른 전략**

- 가장 적게 액세스된 항목을 먼저 제거하는 `LFU` 알고리즘
- 가장 오래된 항목을 먼저 제거하는 `FIFO` 알고리즘
- 가장 오랫동안 사용이 안된 항목을 먼저 제거하는 `LRU` 알고리즘 -> **해당 알고리즘 사용**

***


### 로컬 캐시 도입(Caffeine)

`단일 서버 환경`이고 썸네일 이미지 데이터는 공유 하지 않아도 되고, 데이터가 변할 가능성이 매우 낮기 때문에 로컬 캐시 사용 결정 하였습니다.

```java
    @Cacheable(value = "thumbnailUrls", key = "#fieldType", cacheManager = "caffeineCacheManager")
    public String getThumbnailUrl(FieldType fieldType) {
        ThumbnailImage thumbnailImage = thumbnailImageRepository.getByFieldWithThrow(fieldType);
        return thumbnailImage.getUrl();
    }
```

***

### 결론 및 정리

4번의 성능 측정 결과 평균 **1,041ms** 나왔습니다. 이전 포스팅에서 나온 결과 **(1,169ms)** 보다 약 12%의 성능 개선을 하였습니다. 조인이 주는 부하를 전체 데이터를 캐싱 하지 않고도 로컬 캐싱의 이점을 활용할 수 있었습니다.

  | 1차 | 2차 | 3차 | 4차 | 평균
-- | -- | -- | -- | -- | --
로컬 캐시 도입 | 1,083 | 1,032 | 1,005 | 1,045 | 1,041ms


<!-- notionvc: b3ffa13c-4f29-4177-a7f8-61131873e197 -->

<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/1a6fc518-7e75-4ade-84bf-1e8d690c1d30">
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/d8aeb7a2-63c2-421f-be1c-ed0b6f4f1b6a">





