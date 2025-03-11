### 1. 개요

프로젝트 개발 과정에서 `5백만 건`의 더미 데이터를 넣어서 전체적인 성능 테스트를 진행하였고, 페이징 처리 과정에서 `SQLTransientConnectionException`으로 인한 조회 실패와 그로 인한 병목이 생겨서 성능의 저하를 발견하였습니다.
- `offset = 1000, limit = 10, count(*)` 으로 다양한 검색 조건과 정렬 조건을 넣어서 테스트를 진행 해 본 결과 `총 150`번의 아주 적은 API 호출 회수임에도 불구하고 안 좋은 성능을 보여 줬습니다.**(6,944ms)**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/89bc7f0d-92f3-40c7-86ea-f33635d02834"><br>
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/13ab7c3c-d6b7-47f7-a422-b463014b217f">
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/df143fdb-fc8c-4164-bde2-3daafddb64fb">

***

### 2. 비지니스 문제 파악

오래된순, 최신순, 높은가격순, 낮은가격순, 인기순 총 5가지의 정렬조건이 존재하고  분야, 레벨, 가격 총 3개의 필터링 조건이 존재하는 상황에서 아래와 같은 복잡한 비지니스 상황이 발생합니다.

<aside>

1. 처음, 다음, 이전, 마지막 페이지 호출 쿼리가 각각 존재해야 하는 상황
</aside>

<aside>

2. 정렬 조건에 해당하는 키만 가지고 정렬을 진행할 경우 데이터 누락 및 일관되지 않은 `nondeterministic` 정렬 결과를 발생시킴

- `nondeterministic` 문제는 [MySQL 공식 문서](https://dev.mysql.com/doc/refman/8.0/en/limit-optimization.html) 참고
</aside>


<aside>

3. 정렬 조건에 따라 키가 변경되고, 이로 인한 API로 전달받을  키값이 매번 바뀌기 때문에 복잡도 증가 
</aside>

<aside>

4. 사용자가 현재 페이지가 어느 위치인지를 인식하도록 해야 하는 문제
</aside>


***

### 3. 문제 해결

1. 키 기반 페이징 처리의 특성상 첫 페이지와 다음 페이지 쿼리는 자연스럽게 동작하지만, 이전 페이지와 마지막 페이지 쿼리의 경우 기존 정렬 조건의 반대 정렬을 적용하여 데이터를 조회한 후, 서버에서 결과를 내부적으로 다시 정렬(reverse sort)하여 사용자에게 자연스러운 UI를 제공합니다.
    
    ```java
    public List<SalesPostSearchDto> searchPreviousPage(SalesPostFilterCond cond, Long lastId, int limit){
    		
    		// 기존 정렬 조건을 토대로 역정렬을 하는 메서드
        OrderSpecifier<?>[] orderSpecifier = createReversedOrderSpecifier(cond.getSortType());
    
        List<SalesPostSearchDto> results = queryFactory
                .select(Projections.fields(SalesPostSearchDto.class,
                        resumeEntity.id.as("resumeId"),
                        resumeEntity.fieldType.as("field"),
                        resumeEntity.levelType.as("level"),
                        resumeEntity.price.as("price")
                ))
                .from(salesPostEntity)
                .join(salesPostEntity.resumeEntity, resumeEntity)
                .where(priceRangeCond(cond.getMinPrice(), cond.getMaxPrice()),
                        fieldEqual(cond.getField()),
                        levelEqual(cond.getLevel()),
                        reverseCompareCondBySortType(cond.getSortType(), lastId),
                        salesPostEntity.salesStatus.eq(SalesStatus.SELLING)
                )
                .orderBy(orderSpecifier)
                .limit(limit).fetch();
                
    		// 많은 양의 데이터가 아닌 Limit 개수 이기때문에 서버 내부에서 정렬을 해도 
    		// 성능적으로 문제가 없을 것이라고 판단
        Collections.reverse(results);
        return results;
    }
    ```
    

2. 가격 정렬 시 동일한 가격(예: 10,000원)을 가진 데이터가 여러 개 있을 경우 데이터 누락 문제가 발생할 수 있으므로, `ORDER BY` 절에 PK를 추가하여 데이터의 고유성을 보장했습니다. 또한, 두 개의 정렬 조건(예: 가격, PK)을 사용하는 경우 내부 정렬을 방지하기 위해 복합 인덱스를 생성하여 성능을 최적화했습니다.
    
    ```java
    private BooleanExpression compareCondBySortType(SalesPostSortType sortType, Long lastId) {
        SalesPostQueryDto salesPostDto = getSalesPostDto(lastId);
    
    		// 생성 순서 관련 정렬은 ID(PK) 로 식별이 가능하기 때문에 단독으로 사용 가능
        if(SalesPostSortType.OLD.equals(sortType)){
            return resumeEntity.id.gt(salesPostDto.getResumeId());
        }
    
    		// 가격이 같을 경우 ID로 해당 데이터의 순서를 정함
        if(SalesPostSortType.LOWEST_PRICE.equals(sortType)){
            return (resumeEntity.price.eq(salesPostDto.getPrice())
                    .and(resumeEntity.id.gt(salesPostDto.getResumeId())))
                    .or(resumeEntity.price.gt(salesPostDto.getPrice()));
        }
    
        if(SalesPostSortType.HIGHEST_PRICE.equals(sortType)){
            return (resumeEntity.price.eq(salesPostDto.getPrice())
                    .and(resumeEntity.id.lt(salesPostDto.getResumeId())))
                    .or(resumeEntity.price.lt(salesPostDto.getPrice()));
        }
    
        if(SalesPostSortType.BEST_SELLING.equals(sortType)){
            return (resumeEntity.salesQuantity.eq(salesPostDto.getSalesQuantity())
                    .and(resumeEntity.id.lt(salesPostDto.getResumeId())))
                    .or(resumeEntity.salesQuantity.lt(salesPostDto.getSalesQuantity()));
        }
    
        // NEW, DEFAULT
        return resumeEntity.id.lt(salesPostDto.getResumeId()); // r.id < lastId
    }
    ```
    
3. 정렬 조건에 따라 클라이언트에서 서버로 전달해야 할 Key 데이터가 매번 달라지는 복잡성을 줄이기 위해, API 사양을 일관되게 정의했습니다. 이를 위해 서버에서 PK를 기준으로 필요한 정렬 조건 값을 추출하는 로직을 구현하여, 해당 문제를 해결 하였습니다.
    
    ```java
    // 정렬 조건을 식별할 수 있는 DTO를 정의 하여 API 단순화
    private SalesPostQueryDto getSalesPostDto(Long resumeId){
      return queryFactory
              .select(Projections.fields(SalesPostQueryDto.class,
                      resumeEntity.salesQuantity.as("salesQuantity"),
                      resumeEntity.price.as("price"),
                      resumeEntity.id.as("resumeId")
              ))
              .from(salesPostEntity)
              .join(salesPostEntity.resumeEntity, resumeEntity)
              .where(salesPostEntity.resumeEntity.id.eq(resumeId))
              .fetchOne();
    }
    ```
    

4. 키 기반 페이징 처리에서 현재 페이지를 식별할 수 없는 문제를 해결하기 위해, 기존의 `LIMIT` 조건에 추가로 한 항목을 더 조회하여 현재 페이지 위치를 간접적으로 확인할 수 있는 방법을 사용했습니다.
    
    ```java
    public SalesPostPage findFirstPage(SalesPostFilterCond cond, int limit){
    		// 1개를 추가 해서 가져옴
        List<SalesPostSearchDto> results = salesPostRepositoryCustom.searchFirstPage(cond, limit + 1);
    		
    		// Limit 개수 다음 데이터가 없을 경우   	
        if(results.size() <= limit){
            return createSearchResponseByDto(results, true, true);
        }
        
        // 다음 데이터가 있을 경우 추가로 가져온 데이터는 제외
        results = results.subList(0, limit);
        return createSearchResponseByDto(results, true, false);
    }
    
    // isFirstPage, isLastPage Flag 필드를 통해 클라이언트 측에서 UI 제공 
    private SalesPostPage createSearchResponseByDto(List<SalesPostSearchDto> searchDtos, boolean isFirstPage, boolean isLastPage) {
        validSearchDtoEmpty(searchDtos);
        List<SalesPostSearchResponse> result = searchDtos.stream()
                .map(dto -> {
                    String title = createSalesPostTitle(dto);
                    String thumbnailUrl = thumbnailImageService.getThumbnailUrl(dto.getField());
                    return SalesPostSearchResponse.from(dto, title, thumbnailUrl);
                })
                .toList();
        return SalesPostPage.from(result, isFirstPage, isLastPage);
    }
    ```

5. 위 비지니스 로직에 대한 테스트 코드를 H2 IN Memory 동작 방식으로 작성 하였습니다. [ - Github 테스트 코드 링크](https://github.com/jps091/for-work/blob/dev/src/test/java/project/forwork/api/domain/salepost/infrastructure/SalesPostRepositoryCustomImplTest.java)
<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/8a31e0e1-046d-481d-a084-22be610ed093" />


***

### 1.4 결론

키 기반 페이징 처리에서 발생할 수 있는 정렬, 데이터 누락, 클라이언트-서버 복잡성, 현재 페이지 식별 문제를 해결하기 위해 반대 정렬 적용, PK 추가 및 복합 인덱스 생성, 일관된 API 사양 정의, 추가 항목 조회 등을 활용하여 성능과 유지보수를 동시에 개선했습니다. 

<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/d7051c4b-4a7e-4cfb-82be-0977652250bb">
<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/4b1fd40c-91a8-44cd-99c5-bee91954996b">

- API 처리 평균 소요 시간이 6,944ms -> 9ms 약 777배 시간 단축이 되었습니다.






