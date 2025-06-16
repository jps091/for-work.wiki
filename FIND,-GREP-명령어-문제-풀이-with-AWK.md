### 🔍 문제 1. 시스템 설정 파일에서 패스워드 설정 여부 점검

**시나리오**:

시스템 전반의 `.conf` 파일들 중에서, `password`, `passwd`, `pwd` 등의 민감한 키워드가 포함된 설정 라인을 찾아야 한다. 단, `#`으로 시작하는 주석은 제외하고 출력한다.

---

**조건**:

- `find`로 `/etc` 하위의 `.conf` 파일만 검색
- `grep`으로 정규식 사용하여 password 관련 키워드 필터링
- 주석 라인(`^#`)은 제외해야 함

---

**입력 데이터 예시 (`/etc/example.conf`)**:

```
# This is an example configuration
username=admin
password=supersecure
pwd=1234
# password should be updated
```

---

**답안 V1**

```bash
#!/bin/bash

file=$(find "$HOME/tmp" -name '*.conf' -type f)

grep -v '^\s*#' "$file" | grep -Ei 'password|passwd|pwd' > log.txt

cat log.txt
```

**답안 V2(awk 활용)**

```bash
#!/bin/bash

if [ -z "$1" ]; then
        echo "❌ 로그 파일 경로를 인자로 전달하세요. 예: ./~.sh temp.log"
        exit 1
fi

INPUT_FILE="$1"
BASENAME=$(basename "$INPUT_FILE")
LOG_FILE="$(date +%Y%m%d%H%M)-${BASENAME}.log"

if ! [[ "$INPUT_FILE" =~ [A-Za-z0-9_/-]+\.conf$ ]]; then
        echo "❌ .conf 파일만 허용됩니다."
        exit 1
fi

awk '
{
        if ($0 ~ /^[[:space:]]*#/)
                next

        if( $0 ~ /password|passwd|pwd/)
                print
}' "$INPUT_FILE" > "$LOG_FILE"
```

---

### 🗂️ 문제 2. 특정 사용자 홈 디렉토리 내 텍스트 로그에서 오류 라인 찾기

**시나리오**:

`/home` 하위에 있는 모든 디렉토리 중 이름이 `user`로 시작하는 디렉토리 내에 존재하는 `.log` 또는 `.txt` 파일 중, `ERROR` 또는 `Error`로 시작하는 라인을 찾아서 출력한다. 결과에는 해당 파일 경로도 함께 포함되어야 한다.

---

**조건**:

- `find`로 `user*` 디렉토리만 검색 + `.log`, `.txt` 파일만 대상
- `grep`으로 `"^([Ee]rror)"` 라인 필터링
- 새롭게 사용되는 정규식: `^([Ee]rror)` (대소문자 구분 없이 시작 단어 매칭)

---

**입력 데이터 예시 (`/home/user1/logs/app.log`)**:

```bash
Info: Application started
Error: Null pointer exception
ERROR: Database connection failed
```

---

**답안 V1**

```bash
#!/bin/bash

files=$(find "$HOME/tmp" \( -name '*.log' -o -name '*.txt' \) -type f)
OUTFILE="log-$(date +%Y%m%d%H%M).txt"

for file in $files; do
        grep -i '^error' "$file" | awk -v f="$file" -F: '{ sub($1 ":",""); print f ": " $0 " (라인: " $1 ")" }'
done > "$OUTFILE"
```

**답안 V2(awk 활용)**

```bash
#!/bin/bash

if [[ -z "$1" || ! -d "$1" ]] then
        echo "경로를 올바르게 입력해주세요."
        exit 1
fi

DIR="$1"

for file in "$DIR"/*.log "$DIR"/*.txt; do
        [ -f "$file" ] || continue
awk '
{
        for( i = 1; i <= NF; i++){
                if(tolower($i) ~ /^error/){
                        printf("[라인 %d] %s\n", NR, $0)
                        break
                }
        }
}' "$file"
done | tee /dev/null
```

---

### 🧾 문제 3. 소스코드 내에서 주석처리되지 않은 TODO 항목 추출

**시나리오**:

현재 프로젝트 디렉토리 내의 모든 `.java` 또는 `.py` 파일에서, "TODO"가 포함된 라인을 찾되, `//` 또는 `#`로 시작하는 주석 형태는 제외한다. 즉, 코드 중간 또는 끝에 쓰인 TODO는 포함되지만, 전적으로 주석처리된 TODO는 제외한다.

---

**조건**:

- `find`로 `name "*.java" -o -name "*.py"` 파일 추출
- `grep`에서 `TODO` 포함한 라인 중 `^\s*(#|//)`로 시작하는 주석 라인은 제외
- 새롭게 사용하는 정규식: `^\s*(#|//)` = 공백 뒤 주석 제거용

---

**입력 데이터 예시 (`main.py`)**:

```bash
def login():
    pass  # TODO: implement login logic

# TODO: Refactor this later

print("Hello")  # no TODO here
```

---

**답안 V1**

```bash
#!/bin/bash

printf "Input Dir PATH: "
read path

while [[ -z "$path" || ! -e "$path" ]]; do
        printf "경로를 올바르게 다시 입력해주세요: "
        read path
done

files=$(find "$path" \( -name '*.log' -o -name '*.txt' \) -type f)

for file in ${files}; do
        grep '^[[:space:]]*(#|//)' ${file} | grep 'TODO'
done | tee /dev/null
```

**답안 V2(awk 활용)**

```bash
#!/bin/bash

if [[ -z "$1" || ! -d "$1" ]]; then
        echo "경로가 올바르지 않습니다."
        exit 1
fi

PATH="$1"
for file in "$PATH"/*.log "$PATH"/*txt; do
        [ -f "$file" ] || continue
        awk '
        {
                if( $0 ~ /^[[:space:]]*(#|\/\/)/ )
                        next
                for( i = 1; i <= NF; i++){
                        if( tolower($i) ~ /todo/ )
                                print "[라인 " NR "] " $0
                }
        }' "$file" | tee /dev/null
done
```

---

### ✅ 문제 4: 시스템 로그에서 날짜별 Warning / Error 통계 수집

### 📁 샘플 로그 파일: `syslog_sample.log`

```bash
pgsql
복사편집
May 10 10:02:01 Server1 kernel: WARNING: CPU temperature high
May 10 10:05:43 Server1 sshd[1234]: ERROR: Failed password for invalid user
May 11 11:14:22 Server1 kernel: Info: Device connected
May 12 13:44:03 Server1 systemd[1]: WARNING: Service restarted
May 12 14:20:55 Server1 sshd[5678]: ERROR: Connection closed by remote host
```

---

### 🎯 요구사항

- `May 10 ~ May 11` 사이의 로그만 추출
- 메시지 종류는 `ERROR`, `WARNING` (대소문자 무시)
- 날짜별로 각각 `ERROR`, `WARNING` 개수를 집계
- 결과를 `syslog_summary.txt` 파일에 저장

---

### 🔍 힌트

- `sed`로 날짜 범위 필터링
- `awk`의 `tolower()`를 활용해 소문자 변환
- 날짜별 카운팅을 위해 배열 활용
- 출력은 `>>`로 파일에 누적

---

**답안 V1**

```bash
#!/bin/bash

file=$(basename "$1")
if [[ ! -f "$1" || ! "$file" =~ \.log$ ]]; then
	echo "❌ .log 확장자 파일만 허용됩니다."
	exit 1
fi

grep '^May 1[01]' "$file" | awk '

BIGIN { err=0; warn=0; }
/[Ee]rror/ { err++ }
/[Ww]arn/ { warn++ }
END {
	printf("ERROR: %d\n", err)
	printf("WARN : %d\n", warn)
}' "$1
```

**답안 V2(awk 활용)**

```bash
#!/bin/bash

file=$(basename "$1")
if [[ ! -f "$1" || ! "$file" =~ \.log$ ]]; then
	echo "❌ .log 확장자 파일만 허용됩니다."
	exit 1
fi

awk '
BIGIN { err=0; warn=0; }
/^May 1[01]/ {
	line = tolower($0)
	if( line ~ /error/) err++
	if( line ~ /warn/) warn++
}
END {
	printf("ERROR: %d\n", err)
	printf("WARN : %d\n", warn)
}' "$1"
```

---

### ✅ 문제 5: 설정 파일 내 민감 정보 키 값 마스킹

### 📁 샘플 설정 파일: `app.conf`

```
ini
복사편집
db.user=admin
db.password=secret123
db.name=myapp
ftp.pwd=ftppass2024
admin_passwd=superadmin

```

---

### 🎯 요구사항

- `password`, `passwd`, `pwd` 포함 키만 탐색 (대소문자 구분 없이)
- 해당 값은 `****`로 마스킹 (`key=*****`)
- 주석(`#`)으로 시작하는 줄은 무시
- 결과는 새 파일 `masked_app.conf`에 저장

---

### 🔍 힌트

- `grep -Ei`로 민감 키워드 필터링
- `grep -v`로 주석 제거
- `sed`로 값 치환 (`=.*` → `=*****`)
- 단일 파일 처리 기준 예제 (여러 파일 처리 시 `awk`로 파일명 추가 가능)

---

**답안**

```bash
#!/bin/bash

printf "경로 입력:"
read dir

OUTFILE="masked_passwords_$(date +%Y%m%d%H%M%S).log"

while [[ ! -e "$dir" || ! -d "$dir" ]]; do
	printf "다시 경로 입력:"
	read dir
done

find "$dir" -type f -name '*.conf' | while IFS= read -r file; do
	grep -v '^\s*#' "$file" | grep -Ei 'password|passwd|pwd' | \
	sed -n 's/=.*/=****/p' | \
	awk -v f="$file" '{ printf("%s: %s\n", f, $0) }'
done
```