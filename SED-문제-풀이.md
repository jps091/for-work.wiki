## 💡 문제 1: 로그 파일에서 특정 패턴을 필터링하고 변형하기

### 설명

아래의 `access.log` 파일에는 웹 서버의 접속 로그가 포함되어 있습니다. **오전 10시부터 11시 사이에 발생한 요청 중**, 응답 코드가 `404`인 항목만 추출하고, **IP 주소만 출력하는 스크립트**를 작성하세요. 단, 결과 IP 주소는 중복 제거 없이 출력합니다.

### 인풋 데이터 예시 (`access.log`)

```
192.168.0.2 - - [10/Jun/2025:10:05:23 +0900] "GET /notfound.html HTTP/1.1" 404 234
192.168.0.3 - - [10/Jun/2025:10:20:01 +0900] "GET /home HTTP/1.1" 200 3456
192.168.0.4 - - [10/Jun/2025:11:05:45 +0900] "GET /missing HTTP/1.1" 404 112
```

**답안 V1**

```bash
#!/bin/bash

printf "로그 파일을 입력하세요: "
read file

while [[ ! -f "$file" ||  ! "$file" =~ \.log$ ]]; do
        printf "로그 파일이 아닙니다. 다시 입력하세요: "
        read file
done

grep "\b404\b" "$file" | grep -E ':10:|:11:' | sed 's/ .*/ !/'
```

**답안 V2(awk 활용)**

```bash
#!/bin/bash

printf "로그 파일을 입력하세요: "
read file

while [[ ! -f "$file" ||  ! "$file" =~ \.log$ ]]; do
        printf "로그 파일이 아닙니다. 다시 입력하세요: "
        read file
done

#awk '$0 ~ /\b404\b/ && $0 ~ /:1[01]:/ { print $1 }' "$file" > sample.txt
#awk '$9 == 404 && $0 ~ /:1[01]:/ { print $1 }' "$file" > sample.txt
awk '$(NF-1) == 404 && $0 ~ /:1[01]:/ { print $1 }' "$file" > sample.txt

cat sample.txt
```

---

## 💡 문제 2: 특정 조건에 따라 파일 내용을 동적으로 수정

### 설명

디렉토리 내 모든 `.conf` 파일을 검색하고, 각 파일에서 **주석(`#`)이 아닌 행의 앞에 접두어 `[CHECKED]`를 추가**하는 스크립트를 작성하세요. **원본 파일은 변경하지 않고**, 결과는 화면에 출력만 하도록 합니다.

### 조건

- `find`로 모든 `.conf` 파일 검색
- 각 파일에서:
    - 주석 제외
    - `sed`로 각 행에 `[CHECKED]` 추가
- 파일 이름도 함께 출력되도록 구성

### 힌트

- `sed`에서 조건부 치환은 `/^[^#]/`로 시작 조건을 줄 수 있습니다.
- `sed 's/^/추가할문자/'` 형식을 응용해보세요.

### 인풋 데이터 예시 (`access.conf`)

```
# This is an example configuration
username=admin
password=supersecure
pwd=1234
# password should be updated
```

**답안**

```bash
#!/bin/bash

if [[ -z "$1" || ! -d "$1" ]] then
        echo "경로를 올바르게 입력해주세요."
        exit 1
fi

dir="$1"

find "$dir" -type f -name '*.conf' | while IFS= read -r file; do
        echo "file: $file"
        sed -n '/^[^#]/s/^/[CHECKED]/p' "$file"
        echo
done
```

---

## 💡 문제 3: 특정 조건에 맞는 다중 파일 자동 수정

### 설명

현재 디렉토리에서 **파일 이름에 `error`가 포함되고 확장자가 `.log`인 모든 파일**을 찾아, 각 파일에서 다음 조건을 수행하세요:

1. **라인 5~10 사이에 `ERROR DETECTED`가 포함된 줄만** 출력합니다.
2. 출력된 라인에는 끝에 `.!!`를 추가합니다.

### 조건

- `find`, `grep`, `sed`를 조합
- 한 줄짜리 파이프라인으로도 가능하지만, 스크립트로 짜도 무방
- 각 파일마다 결과를 출력할 때는 파일명을 먼저 출력

### 힌트

- `sed -n '5,10p'`로 범위를 추출하고, `grep`으로 필터링 후 다시 `sed`로 후처리합니다.
- 또는 `sed -n '5,10{s/ERROR DETECTED/&.!!/p}'` 방식도 있습니다.

### 인풋 데이터 예시 (`sample-error.log`)

```
ubuntu@51763d3f100c:~/exam3$ nl sample-error.log
     1	sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
     2	1- sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
     3	sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
     4	wwewew
     5	  sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
     6	  1- sed -n '5,10{s/ERROR /&.!!/p}'
     7	  3 sed -n '5,10{s/
     8	  2 1- sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
     9	  3 sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
    10	  4 wwewew  1 sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
    11	  2 1- sed -n '5,10{s/ERROR DETECTED/&.!!/p}'
```

**답안**

```bash
#!/bin/bash

printf "디렉토리를 입력하세요: "
read dir

while [[ ! -e "$dir" || ! -d "$dir" ]]; do
        printf "올바른 디렉토리를 다시 입력하세요: "
        read dir
done

find "$dir" -iname '*error*.log' -type f | while IFS= read -r file; do
        sed -n '5,10{/ERROR DETECTED/s/$/.!!/p}' "$file"
done
```