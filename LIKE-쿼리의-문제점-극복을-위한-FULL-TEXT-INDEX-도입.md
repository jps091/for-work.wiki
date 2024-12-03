> 💡 Full-Text Index는 MySQL진영에서는 InnoDB엔진과 MyISAM 엔진에서만 사용할 수 있고, CHAR나 VARCHAR와 같은 TEXT 타입의 컬럼에만 적용할 수 있다.
> 

Full text search를 활용하기 위해선 해당 기능을 사용하고자 하는 컬럼에 `Full-text index`를 먼저 설정해줘야한다.

### Full-Text Index 설정하기

```sql
CREATE FULLTEXT INDEX {인덱스 이름} ON {테이블} ({컬럼}); -- built in parser 사용
CREATE FULLTEXT INDEX {인덱스 이름} ON {테이블} ({컬럼}) WITH PARSER ngram; -- ngram parser 사용
```

> 💡 Built in parser는 기본적으로 공백을 기준으로 단어를 구분해서 파싱하고, ngram parser는 하나의 문장을 최소 토큰 수만큼 모두 나눠서 기록을 한다.
> 
> 
> 예를 들어서, "안녕하세요 반갑습니다" 라는 문장이 있다면, Built in parser는 `안녕하세요`, `반갑습니다`라고 파싱해서 인덱스를 생성하지만, ngram parser는 `안녕`, `녕하`, `하세`, `세요`, `요반`, `반갑`, `갑습`, `습니`, `니다`와 같이 파싱을 한다.
> 

`이력서 판매글의 설명`이라는 컬럼 특성상 `특정 기술 중심의 키워드`가 반드시 포함될 테고 사용자들은 자신의 원하는 키워드 위주로 검색을 한다고 판단하였다. `ngram parser`를 적용해서 유사한 검색 키워드를 입력하더라도 결과가 나오게 하면 좋겠지만 너무 과도한 인덱스 생성이라고 판단하였고 아래에서 설명하는 `Boolean Mode` `*`를 활용해서 충분히 커버가 가능할 것이라고 판단하여 **`Built in parser`를 도입하기로 결정하였다.**

### Full-Text Index의 모습

위에서 생성한 샘플 테이블에 Full-Text index를 설정하고, 어떻게 Index 데이터가 이루어지는 지 확인해보도록 하자.

```sql
SET GLOBAL innodb_ft_aux_table = 'index_test/book'; # {db명/table명}
SELECT * FROM information_schema.innodb_ft_index_table;
```

위 쿼리를 수행하면, Full-Text Index가 어떤 식으로 걸려있는지 확인해볼 수 있다.

---

## 🔨 Full-Text search 사용하기

이제 Index가 설정되었으니, Full-Text Search의 쿼리 문법에 대해서 알아보도록 하자.

3가지의 검색 방식을 사용할 수 있는데, 하나씩 자세히 알아보도록 하자.

1. 자연어 검색
2. Boolean 모드 검색
3. 쿼리 확장 검색

### 1. 자연어 검색

> 💡 자연어 검색은 특정 단어가 포함된 것은 조회할 수 없고, 어절이 정확히 일치해야 검색이 된다.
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

### 2. Boolean 모드 검색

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

## 📒 중지 단어 설정

위 내용들을 통해서 Full-Text Search 의 동작 방식과 사용법에 대해서 알아보았다.

마지막으로, Full-Text Indexing에서 제외하고 싶은 단어들을 지정할 수 있는데, 아래의 방법을 통해서 설정할 수 있다.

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

## ⚡ 실제 적용 및 성능 테스트

> forwork 프로젝트에 실제 적용을 하고 테스트를 진행 하였습니다. 더미 데이터 1백만건을 넣고 100개 정도의 description 컬럼에 java, reactXX  키워드가 포함되게 레코드를 수정하였습니다.
> 

### 1) 'java' 검색하기

1. LIKE 문

```sql
SELECT count(*) FROM `resumes` WHERE `description` LIKE '%java%';
```

- 1차 : 4.2초
- 2차 : 4.5초
- 3차 : 4.4초
1. MATCH AGAINST 문

```sql
SELECT COUNT(*) FROM `resumes` WHERE MATCH(`description`) AGAINST('java' IN BOOLEAN MODE);
```

- 1차 : 3.4초
- 2차 : 3.6초
- 3차 : 3.4초

### 2) 'react' 검색하기

1. LIKE 문

```sql
SELECT count(*) FROM `resumes` WHERE `description` LIKE '%react%';
```

- 1차 : 4.6초
- 2차 : 4.5초
- 3차 : 4.3초
1. MATCH AGAINST 문
- (boolean mode의 `*` 를 테스트 하기 위해 reactXX를 대상으로 진행)

```sql
SELECT COUNT(*) FROM `resumes` WHERE MATCH(`description`) AGAINST('react*' IN BOOLEAN MODE);
```

- 1차 : 2.5초
- 2차 : 2.5초
- 3차 : 2.5초

### 🧐 결론

위 테스트를 진행해본 결과, Full-text search가 좀 더 빠른 성능을 보여주는 것으로 확인이 되었다.

또, Full-text search의 경우 Full-text index를 타기 때문에 검색어에 따라서 성능이 달라지는 모습을 보여주었는데, LIKE문의 경우엔 무조건 풀스캔을 해야하다보니 검색어에 무관하게 비슷한 성능을 보여주는 것 또한 확인할 수 있었다.