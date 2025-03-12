### ✔ 문제 상황

`QueryDsl`을 사용하여 복잡한 조건에 대한 결과를 테스트하기 위해서는 `FakeRepository`가 아닌 실제 데이터베이스 환경에서 테스트가 필요했습니다. `repository-custom-test.yaml` 파일을 설정 했지만 테스트를 실행하면 실제 데이터베이스에서 테스트가 진행되는 현상이 일어났습니다.

```java
@TestPropertySource("classpath:repository-custom-test.yaml")
@SpringBootTest
@SqlGroup({
        @Sql(value = "/sql/user-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD),
        @Sql(value = "/sql/resume-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD),
        @Sql(value = "/sql/delete-all-data.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
})
```

---

### ✔ 문제 해결 시도 1

 `@SpringBootTest` 을 사용 하지 않고 `@DataJpaTest`를 사용 했습니다. `@DataJpaTest`는 기본적으로 h2 인메모리 동작 하도록 설계된 입니다. 실제 내부를 살펴보면 `@AutoConfigureTestDatabase`를 포함 하고 있는데 이 어노테이션이 포함 되어있기 때문 입니다. 

- java.lang.IllegalStateException: ApplicationContext failure threshold (1) exceeded
- Failed to load ApplicationContext

하지만 다음과 같은 `ApplicationContext` 로딩 실패 문제가 지속적으로 발생 하였습니다.

---

### ✔ 문제 해결시도 2

`GPT`에서 제안한 해결책으로 `ddl-auto` 옵션을 `create-drop`으로 설정했습니다. 하지만 여전히 테이블 생성 문제와 같은 오류가 발생했고, 문제를 해결하지 못했습니다. 구글링을 해봐도 좀처럼 해결 할 수가 없었습니다. 위 코드에서 알수 있듯이 저는 `@SqlGroup` 을 활용해서 테스트용 데이터를 넣고 마지막에 삭제하는 방식으로 테스트를 진행 하였습니다.

- `@SqlGroup, @Sql` 키워드로 해결하려고 하였고, 결국 결정적 단서를 주는 사이트를 발견 하였습니다.
    
    https://tech.kakaopay.com/post/given-test-code/
    
    ```sql
    schema.sql
    CREATE TABLE member...;
    CREATE TABLE coupon...;
    CREATE TABLE product...;
    CREATE TABLE payment...;
    CREATE TABLE orders...;
    ```
    

해당 사이트에서 `@SqlGroup`을 이용해서 테스트를 진행 하고 있는데 `ddl-auto` 방식이 아닌 `create table`을 통해서 직접 테이블을 만드는 흔적을 찾을 수 있었습니다. 

- resources/schema.sql : DDL 작성

하지만 여전히 에러가 발생 하였습니다.

- ‘resumeRepositoryCustomImpl': No qualifying bean of type

---

### ✔ 문제 해결시도 3

 문제의 원인은 `@DataJpaTest`가 JPA 관련 클래스만 스캔하기 때문에 `QueryDsl` 관련 `Repository`가 빈으로 등록되지 않는 것이었습니다. 이를 해결하기 위해, `@Import`를 사용하여 `ResumeRepositoryCustomImpl`를 빈으로 등록한 후 테스트를 다시 실행했습니다.

```java
@TestPropertySource("classpath:repository-custom-test.yaml")
@DataJpaTest
@Import({ResumeRepositoryCustomImpl.class})
@SqlGroup({
        @Sql(value = "/sql/user-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD),
        @Sql(value = "/sql/resume-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD),
        @Sql(value = "/sql/delete-all-data.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
})
```

`Starting embedded database`: url='jdbc:h2:mem:16409c82-f890-4423-b7df-6486b231aa0d 테스트가 h2 메모리 방식으로 정삭적으로 실행 되는 것을 확인 하였습니다. 

---

### ✔결론

이번 문제 해결 과정을 통해 `@DataJpaTest`가 JPA 관련 `Repository`만 스캔하며, `QueryDsl 관련 빈`을 명시적으로 등록해야 한다는 것을 배웠습니다. 또한, `@Sql`을 통해 테스트 데이터를 미리 설정하고 테스트 후 데이터를 삭제하는 방식에 대해 더 깊이 이해할 수 있었습니다.

- 실제 코드
```java
@TestPropertySource("classpath:repository-custom-test.yaml")
@DataJpaTest
@Import({ResumeRepositoryCustomImpl.class})
@SqlGroup({
        @Sql(value = "/sql/user-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD),
        @Sql(value = "/sql/resume-test-data.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD),
        @Sql(value = "/sql/delete-all-data.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
})
class ResumeRepositoryCustomImplTest {

    @Autowired
    private ResumeRepositoryCustomImpl repository;

    @TestConfiguration
    static class TestClockHolderConfig{
        @Bean
        public TestClockHolder testClockHolder(){
            return TestClockHolder.builder()
                    .localDate(LocalDate.of(2024, 9, 10))
                    .localDateTime(LocalDateTime.of(2024, 9, 10, 23, 58))
                    .build();
        }
    }

    @Test
    void 이력서_첫페이지_조건X_검색() {
        //given(상황환경 세팅
        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findFirstPage(null, null, 2);

        //then(검증)
        assertThat(result).hasSize(2);
    }
    @Test
    void 이력서_첫페이지_조건_TODAY_검색() {
        //given(상황환경 세팅)
        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findFirstPage(PeriodCond.TODAY, null, 2);

        //then(검증)
        assertThat(result).hasSize(1);
    }

    @Test
    void 이력서_첫페이지_조건_WEEK_검색() {
        //given(상황환경 세팅)

        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findFirstPage(PeriodCond.WEEK, null, 10);

        //then(검증)
        assertThat(result).hasSize(6);
    }

    @Test
    void 이력서_첫페이지_조건_WEEK_ACTIVE_검색() {
        //given(상황환경 세팅)
        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findFirstPage(PeriodCond.WEEK, ResumeStatus.ACTIVE, 10);

        //then(검증)
        assertThat(result).hasSize(5);
    }

    @Test
    void 이력서_첫페이지_조건_MONTH_PENDING_검색() {
        //given(상황환경 세팅)
        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findFirstPage(PeriodCond.MONTH, ResumeStatus.PENDING, 10);

        //then(검증)
        assertThat(result).hasSize(2);
    }


    @Test
    void 이력서_다음페이지_조건_WEEK() {
        //given(상황환경 세팅) 2024-09-04 00:18:39

        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findNextPage(PeriodCond.WEEK, null, 3L, 2);

        //then(검증)
        assertThat(result).hasSize(2);
        assertThat(result.get(0).getId()).isEqualTo(4L);
        assertThat(result.get(1).getId()).isEqualTo(5L);
    }

    @Test
    void 이력서_다음페이지_조건_WEEK_PENDING() {
        //given(상황환경 세팅) 2024-09-04 00:18:39
        LocalDateTime last = LocalDateTime.of(2024, 9, 4, 0, 18, 39);

        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findNextPage(PeriodCond.WEEK, ResumeStatus.PENDING, 3L, 2);

        //then(검증)
        assertThat(result).hasSize(0);
    }

    @Test
    void 이력서_다음페이지_조건_MONTH_ACTIVE() {
        //given(상황환경 세팅) 2024-09-05 00:18:39
        LocalDateTime last = LocalDateTime.of(2024, 9, 5, 0, 18, 39);

        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findNextPage(PeriodCond.MONTH, ResumeStatus.ACTIVE, 5L, 3);

        //then(검증)
        assertThat(result).hasSize(3);
        assertThat(result.get(0).getId()).isEqualTo(6L);
        assertThat(result.get(1).getId()).isEqualTo(7L);
        assertThat(result.get(2).getId()).isEqualTo(8L);
    }

    @Test
    void 이력서_이전_페이지_조건_WEEK_ACTIVE_검색() {
        //given(상황환경 세팅)
        LocalDateTime last = LocalDateTime.of(2024, 9, 7, 0, 18, 39);

        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findPreviousPage(PeriodCond.WEEK, ResumeStatus.ACTIVE, 7L, 2);

        //then(검증)
        assertThat(result.get(0).getId()).isEqualTo(5L);
        assertThat(result.get(1).getId()).isEqualTo(6L);
    }

    @Test
    void 이력서_이전_페이지_조건_MONTH_PENDING_검색() {
        //given(상황환경 세팅)
        LocalDateTime last = LocalDateTime.of(2024, 9, 4, 0, 18, 39);

        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findPreviousPage(PeriodCond.MONTH, ResumeStatus.PENDING, 3L, 2);

        //then(검증)
        assertThat(result.get(0).getId()).isEqualTo(1L);
    }

    @Test
    void 이력서_마지막_페이지_조건X_검색() {
        //given(상황환경 세팅)
        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findLastPage(null, null, 2);

        //then(검증)
        assertThat(result).hasSize(2);
        assertThat(result.get(0).getId()).isEqualTo(7L);
        assertThat(result.get(1).getId()).isEqualTo(8L);
    }

    @Test
    void 이력서_마지막_페이지_조건_WEEK_ACTIVE_검색() {
        //given(상황환경 세팅)
        //when(상황발생)
        List<ResumeAdminResponse> result = repository.findLastPage(PeriodCond.WEEK, ResumeStatus.ACTIVE, 2);

        //then(검증)
        assertThat(result).hasSize(2);
        assertThat(result.get(0).getId()).isEqualTo(7L);
        assertThat(result.get(1).getId()).isEqualTo(8L);
    }
}
```
