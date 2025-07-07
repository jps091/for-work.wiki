### ✅ 문제 1. **Apache 웹 서버 에러 로그 분석**

**목표:** `/var/log/httpd/error_log` 파일에서 최근 7일 이내에 발생한 "Permission denied" 에러 메시지를 찾아 시간순으로 정렬해 출력하시오.

**입력 예시 (`error_log` 중 일부):**

```
log
복사편집
[Sat Jun 15 10:21:03 2025] [error] [client 192.168.0.5] (13)Permission denied: access to /secret denied
[Fri Jun 21 15:42:11 2025] [error] [client 10.0.0.7] (13)Permission denied: access to /admin denied
[Fri Jun 21 18:22:33 2025] [notice] Apache server restarting
```

**조건:**

- `"Permission denied"` 문자열을 포함하는 행만 필터
- 날짜 기준으로 최근 7일 이내
- 시간 오름차순 정렬 (날짜와 시간 모두 고려)

**답안 (쉘 스크립트):**

```bash
#!/bin/bash

if [[ -z "$1" || ! -f "$1" ]]; then
        echo "❌ 로그 파일 경로를 인자로 전달하세요. 예: ./~.sh temp.log"
        exit 1
fi

log_file="$1"
today_epoch=$(date +%s)
seven_days_ago_epoch=$(date -d "7 days ago" +%s)

echo "[DEBUG] today_epoch: $today_epoch"
echo "[DEBUG] seven_days_ago_epoch: $seven_days_ago_epoch"
echo "[DEBUG] scanning file: $log_file"
echo "------------------------------------------"

grep "Permission denied" "$log_file" | \
while read -r line; do
        timestamp=$(echo "$line" | awk -F'[][]' '{print $2}')

        #timestamp1=$(echo "$line" | grep -oP '\[\K[^]]+')
        #timestamp2=$(echo "$line" | sed -n 's/^\[\(.*\)\].*/\1/p')

        [[ -z "$timestamp" ]] && continue

        log_epoch=$(date -d "$timestamp" +%s 2>/dev/null)

        if [[ -n "$log_epoch" && "$log_epoch" -ge "$seven_days_ago_epoch" && \
                "$log_epoch" -le "$today_epoch" ]]; then
                printf "%s|%s\n" "$log_epoch" "$line"
        fi
done | sort -n | cut -d'|' -f2-
```

---

### ✅ 문제 2. **개발 프로젝트 내 TODO 항목 추출기**

**목표:** `/home/user/dev` 경로 이하 전체 `.java`, `.py`, `.sh` 파일에서 TODO 주석을 모두 추출하여 `todo_summary.txt`로 저장하시오.

**조건:**

- `# TODO`, `// TODO`, `- TODO` 형식을 모두 포함해야 함
- `find`, `grep`, `sed` 조합으로 처리
- 중복 줄 제거
- 파일명과 줄 번호도 함께 표기 (형식: `파일명:줄번호:내용`)

**예시 출력:**

```
ruby
복사편집
Main.java:12:// TODO: refactor this block
data_loader.py:44:# TODO: remove hardcoded path
```

**답안 (쉘 스크립트):**

```bash
#!/bin/bash

if [[ -z "$1" || ! -d "$1" ]]; then
        echo "❌ 로그 파일 경로를 인자로 전달하세요:"
        exit 1
fi

dir="$1"

find "$dir" \( -name '*.log' -o -name '*.sh' -o -name '*.java' \) -type f | \
while IFS= read -r file; do
        grep -Eni '^\s*(#|//|--)\s*TODO' "$file" | \
        while IFS=: read -r linenum content; do
                content=$(echo "$content | sed 's/TODO/**TODO**/Ig')
        done
done
```

---

### ✅ 문제 3. **로그인 실패 사용자 추적**

**목표:** `/var/log/auth.log`에서 로그인 실패(`Failed password`)가 5회 이상 발생한 사용자와 IP를 추출하시오.

**입력 예시 (`auth.log` 중 일부):**

```
sql
복사편집
Jun 21 10:12:11 localhost sshd[1234]: Failed password for invalid user john from 192.168.1.10 port 34567 ssh2
Jun 21 10:12:15 localhost sshd[1234]: Failed password for invalid user john from 192.168.1.10 port 34568 ssh2
Jun 21 10:12:30 localhost sshd[1234]: Failed password for invalid user john from 192.168.1.10 port 34569 ssh2
...
```

**조건:**

- 사용자 이름과 IP를 기준으로 그룹화
- 5회 이상 실패한 사용자/아이피만 출력
- 출력 예시: `user=jaepil ip=192.168.1.10 count=5`

**답안 (쉘 스크립트):**

```bash
#!/bin/bash

if [[ -z "$1" || ! -f "$1" || ! "$1" =~ \.(log|txt)$ ]]; then
        echo "❌ .log 또는 .txt 확장자의 유효한 파일 경로를 전달하세요."
        exit 1
fi

awk '
/Failed password/ {
        ip=$(NF-3)
        count[ip]++
}
END {
        for (m in count)
                if(count[m] >= 3)
                        printf ("ip: %s / count: %d회\n", m, count[m])
}' "$1"
```

---

### ✅ 문제 4. **지정된 시간 내 수정된 설정 파일 추출**

**목표:** `/etc` 디렉토리 내에서 지난 3일 이내 수정된 `.conf` 파일을 찾아 경로와 수정일자를 출력하시오.

**조건:**

- `find`, `stat`, `awk` 활용
- 출력 형식 예시:

```
bash
복사편집
/etc/nginx/nginx.conf   2025-06-20 14:23
/etc/httpd/httpd.conf   2025-06-21 09:11
```

**답안 (쉘 스크립트):**

```bash
#!/bin/bash

if [[ -z "$1" || ! -d "$1" ]]; then
        echo "올바른 경로 입력"
        exit 1
fi

path="$1"

find "$path" -type f -mtime -3 | while read -r file; do
        mod_times=$(stat -c '%y' "$file" | cut -d'.' -f1)
        echo "[수정됨] $mod_time - $file"
done
```

---

### ✅ 문제 5. **CSV 내 금액 단위 합산 및 통계 처리**

**목표:** 다음과 같은 거래 데이터(`sales.csv`)에서 항목별 총 금액(`Amount`)을 합산하고, 평균도 함께 출력하시오.

**입력 예시 (`sales.csv`):**

```
csv
복사편집
Item,Amount
apple,1200
banana,800
apple,700
banana,900
orange,1500
```

**조건:**

- 필드 구분자는 쉼표(,)
- 항목(Item)별로 총합과 평균을 계산하여 다음 형식으로 출력:

**예시 출력:**

```
yaml
복사편집
Item    Total   Average
apple   1900    950
banana  1700    850
orange  1500    1500
```

**답안 (쉘 스크립트):**

```bash
#!/bin/bash

if [[ -z "$1" || ! -f "$1" || ! "$1" =~ \.csv$ ]]; then
        echo "csv 파일 입력"
        exit 1
fi

file="$1"

awk -F',' '
NR > 1 && $2 ~ /^[0-9]+(\.[0-9]+)?$/ {
        item = $1
        amount[item] += $2
        count[item]++
}
END{
        printf "%-10s %s\n", "Item", "Average"
        for (i in amount)
                printf "%-10s %.2f\n", i, amount[i] / count[i]
}' "$file"
```