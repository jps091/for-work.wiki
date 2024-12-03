> 💡 Full-Text Index는 MySQL진영에서는 InnoDB엔진과 MyISAM 엔진에서만 사용할 수 있고, CHAR나 VARCHAR와 같은 TEXT 타입의 컬럼에만 적용할 수 있습니다.
> 

- 이전 포스팅 LIKE 쿼리의 문제점은 [여기](https://github.com/jps091/for-work/wiki/LIKE-%EB%AC%B8%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5)를 클릭 해주세요.

Full text search를 활용하기 위해선 해당 기능을 사용하고자 하는 컬럼에 `Full-text index`를 먼저 설정해야합니다.

---

### 1. Full-Text Index 설정하기

```sql
CREATE FULLTEXT INDEX {인덱스 이름} ON {테이블} ({컬럼}); -- built in parser 사용
CREATE FULLTEXT INDEX {인덱스 이름} ON {테이블} ({컬럼}) WITH PARSER ngram; -- ngram parser 사용
```

> 💡 Built in parser는 기본적으로 공백을 기준으로 단어를 구분해서 파싱하고, ngram parser는 하나의 문장을 최소 토큰 수만큼 모두 나눠서 기록 합니다.
> 
> 
> 예를 들어서, "안녕하세요 반갑습니다" 라는 문장이 있다면, Built in parser는 `안녕하세요`, `반갑습니다`라고 파싱해서 인덱스를 생성하지만, ngram parser는 `안녕`, `녕하`, `하세`, `세요`, `요반`, `반갑`, `갑습`, `습니`, `니다`와 같이 파싱을 합니다.
> 

**실제 프로젝트 도입 방식**

`이력서 판매글의 설명`이라는 컬럼 특성상 `특정 기술 중심의 키워드`가 반드시 포함될 테고 사용자들은 자신의 원하는 키워드 위주로 검색을 한다고 판단하였습니다. `ngram parser`를 적용해서 유사한 검색 키워드를 입력하더라도 결과가 나오게 하면 좋겠지만 너무 과도한 인덱스 생성이라고 판단하였고 아래에서 설명하는 `Boolean Mode` `*`를 활용해서 충분히 커버가 가능할 것이라고 판단하여 **Built in parser를 도입하기로 결정하였습니다.**

```sql
SET GLOBAL innodb_ft_aux_table = 'index_test/book'; # {db명/table명}
SELECT * FROM information_schema.innodb_ft_index_table;
```

위 쿼리를 수행하면, Full-Text Index가 어떤 식으로 걸려있는지 확인해볼 수 있습니다.

---

###  2. Full-Text search 사용하기

아래의 3가지의 검색 방식을 사용할 수 있습니다.

1. 자연어 검색
2. Boolean 모드 검색
3. 쿼리 확장 검색

**자연어 검색**

> 💡 자연어 검색은 특정 단어가 포함된 것은 조회할 수 없고, 어절이 정확히 일치해야 검색이 됩니다.
> 

1) '이름'이라는 어절이 포함된 데이터 조회

```sql
SELECT * FROM book WHERE MATCH(name) AGAINST('이름');
SELECT * FROM book WHERE MATCH(name) AGAINST('이름' IN NATURAL LANGUAGE MODE);
```

2) '이름' 또는 '역사'라는 어절이 포함된 데이터 조회

```sql
SELECT * FROM book WHERE MATCH(name) AGAINST('이름 역사');
```

**Boolean 모드 검색**

1) '이름'이라는 어절이 정확히 포함된 데이터 조회

```sql
SELECT * FROM book WHERE MATCH(name) AGAINST('이름' IN BOOLEAN MODE);
```

2) '이름'으로 시작하는 어절이 포함된 데이터 조회

```sql
SELECT * FROM book WHERE MATCH(name) AGAINST('이름*' IN BOOLEAN MODE);
```

3) '이름'으로 시작하는 어절 포함되어 있으면서 '이름이다'는 제외하고 데이터 조회

```sql
SELECT * FROM book WHERE MATCH(name) AGAINST('이름* -이름이다' IN BOOLEAN MODE);
```

4) '이름'으로 시작하는 어절이 포함되어 있고 '소설'이라는 어절도 반드시 포함

```sql
SELECT * FROM book WHERE MATCH(name) AGAINST('이름* +소설' IN BOOLEAN MODE);
```

---

### 3. 중지 단어 설정

마지막으로, Full-Text Indexing에서 제외하고 싶은 단어들을 지정할 수 있는데, 아래의 방법을 통해서 설정할 수 있습니다.

1) Full-Text Index 제거

```sql
DROP INDEXT {인덱스 이름} on {테이블} ;
```

2) 정지 단어 테이블 생성

```sql
CREATE TABLE {정지 단어 관리용 테이블} (value VARCHAR(100));
```

3) 정지 단어 적용

```sql
SET GLOBAL innodb_ft_server_stopword_table = '{DB 이름}/{정지 단어 관리용 테이블}';
```

4) Full-Text Index 재설정

```sql
CREATE FULLTEXT INDEX {인덱스 이름} ON {테이블} ({컬럼});
```

---

### 4. 실제 적용 및 성능 테스트

forwork 프로젝트에 실제 적용을 하고 테스트를 진행 하였습니다. 더미 데이터 1백만건을 넣고 100개 정도의 description 컬럼에 java, reactXX  키워드가 포함되게 레코드를 수정하였습니다. reactXX 같은 경우는 react를 키워드로 검색을 진행 했을때 테스트를 진행 하려고 하였습니다.

MATCH, AGAINST 같은 기능은 JPQL, Query DSL에서 지원을 하지 않기 때문에 native 쿼리 작성을 위해 MyBatis를 도입 하여 XML 파일에 쿼리를 작성하였습니다.
- SELECT COUNT(*) FROM `resumes` WHERE MATCH(`description`) AGAINST('textCond' IN BOOLEAN MODE)
```xml
<select id="searchByText" resultType="SalesPostSearchDto">
    SELECT resume_id, field, level, price
    FROM resumes
    <where>
    <if test="textCond != null and textCond != ''">
        MATCH(description) AGAINST(CONCAT(#{textCond}, '*') IN BOOLEAN MODE)
    </if>
    </where>
    ORDER BY resume_id DESC
    LIMIT #{pageSize} OFFSET #{offset}
</select>
```
- SELECT count(*) FROM `resumes` WHERE `description` LIKE '%textCond%';
```xml
<select id="searchByTextWithLike" resultType="SalesPostSearchDto">
    SELECT resume_id, field, level, price
    FROM resumes
    <where>
        <if test="textCond != null and textCond != ''">
            description LIKE CONCAT('%', #{textCond}, '%')
        </if>
    </where>
    ORDER BY resume_id DESC
    LIMIT #{pageSize} OFFSET #{offset}
</select>
```

  | 1차 | 2차 | 3차 | 4차 | 평균
-- | -- | -- | -- | -- | --
LIKE 쿼리 | 394 | 352 | 367 | 386 | 374.7ms
FULL TEXT INDEX 쿼리 | 51 | 18 | 23 | 44 | 34ms


<!-- notionvc: 4a76042e-73b7-4e59-9c54-29b95bf82b50 -->
<img width="500" height = "100" alt="image" src="https://github.com/user-attachments/assets/cc95cafe-303a-48bb-8515-725495d17f77">
<img width="500" height = "100" alt="image" src="https://github.com/user-attachments/assets/d84cd401-fbd2-40bc-9f3e-38b654178010">
<img width="500" height = "100" alt="image" src="https://github.com/user-attachments/assets/a2b78889-5933-4596-8a34-fc196d4a4350">
<img width="500" height = "100" alt="image" src="https://github.com/user-attachments/assets/bc8273dd-e3fa-47ad-80e7-209698a3a240">

---

### 5. 결론

위 테스트를 진행해 본 결과, `Full-text search`의 처리 속도가 `약 11배` 정도 빠른 것을 확인했습니다. 어느정도의 속도 향상은 예상은 했지만 생각보다 많은 차이가 났음을 알 수 있었습니다.

`LIKE`문의 한계를 극복하고 `Mysql`이 제공해 주는 기능만으로 사용자에 경험을 증가시킬 수 있었습니다. 추후 기회가 된다면 `ELK`를 도입해서 고도화를 진행해야겠다고 생각했습니다.