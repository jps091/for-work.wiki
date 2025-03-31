# 📌 이미지 업로드 방식 비교 및 최적화

개발 초기에는 `MultipartFile`을 활용하여 S3에 이미지를 업로드하는 방식을 사용하였습니다. 

하지만 성능 개선을 위해 **`Pre-Signed URL`을 적용**하여 테스트를 진행하고 비교하였습니다.

## 1️⃣ 업로드 방식 비교
<img width="552" height="200" alt="image" src="https://github.com/user-attachments/assets/736ca28b-d47e-4281-a85a-1ea412903ecf" />

---

## 2️⃣ 성능 테스트 🏎️

📌 **테스트 조건:** 1GB 파일을 업로드하며 처리 속도와 힙 메모리 사용량을 측정 (Postman & Scouter 사용)


<img width="700" height="270" alt="image" src="https://github.com/user-attachments/assets/60ac0753-c0c3-4252-b550-703f62f47502" />
</br></br>

> Pre-Signed URL 방식에서는 서버의 부하가 거의 없음을 확인할 수 있습니다! ✅
> 

---

# 🎯 이미지 리사이징 & 확장자 변경

판매자가 업로드하는 이미지의 크기와 확장자는 다양합니다. 이를 그대로 제공하면 상이한 이미지 크기로 인해 UX가 저하되고, PNG/JPEG 같은 확장자 파일은 용량이 크므로 트래픽 비용 증가로 이어집니다.

✅ **해결책:** `AWS Lambda@Edge`를 활용한 `Serverless` 방식으로 **이미지 리사이징 & 확장자 변경** 수행



## 1️⃣ CDN 도입

S3에서 직접 이미지를 제공하는 것이 아니라, **CloudFront (CDN)에 캐싱하여 성능을 개선하는 방식**을 선택하였습니다.

🔹 **캐싱 정책 적용**: 쿼리 파라미터 옵션을 추가하여 `리사이징` 및 `확장자 변환`을 수행하도록 설정

---

## 2️⃣ Lambda@Edge 생성 및 배포 🚀

**Lambda@Edge**를 활용하여 **CloudFront의** **Viewer Request, Origin Response 단계**에서 `이미지 변환`을 처리합니다.

<img width="650" height="200" alt="image" src="https://github.com/user-attachments/assets/cb728562-d8a3-4de3-96b1-1004a1be3a1f" />
<br><br>

> Lambda@Edge는 반드시 버지니아 북부 (us-east-1) 리전에 배포해야 합니다!
> 

🔗 **[Viewer Request Github 코드](https://github.com/jps091/for-work/blob/dev/src/main/resources/lambda/viewerRequest.mjs)**

- 클라이언트의 **요청 URL을 분석하**여 이미지 변환에 필요한 **파라미터(크기, 품질, 포맷 등)를 추출**하고, 이를 기반으로 **원본 서버에 요청할 새로운 URL**을 생성합니다.
    
    ```jsx
    // Viewer Request 핵심 코드 블록
    const params = parse(request.querystring); // 쿼리 문자열 파싱
    
    const folderName = [ // 요청 URL의 폴더 경로 생성
      `s${(params.s || "").split("x")[0]}x${(params.s || "").split("x")[1] || ""}`,
      `q${params.q || CONFIG.defaultQuality}`,
      `t${CONFIG.allowedFits.includes(params.t) ? params.t : CONFIG.defaultFit}`,
      `f${getFormat(request.headers) || request.uri.split(".").pop()}`,
    ].join("_");
    
    request.uri = `${request.uri.split("/").slice(0, -1).join("/")}/${folderName}/${request.uri.split("/").pop()}`; // 요청 URI 재구성
    ```
    

🔗 **[Origin Response Github 코드](https://github.com/jps091/for-work/blob/dev/src/main/resources/lambda/originResponse.mjs)**

- 뷰어 요청 Lambda@Edge 함수에서 생성된 URL을 기반으로 원본 서버(S3)에서 이미지를 가져오고, `Sharp` 라이브러리를 사용하여 이미지를 변환합니다.
- 이미지의 폭은 고정(750)되고, 높이는 원본 이미지 비율에 맞게 `Sharp` 라이브러리를 통해 동적으로 결정
    
    ```jsx
    // Origin Response 핵심 코드 블록
    if (response.status === "404" || response.status === "403") { // 오류 응답 처리
    	// 요청 파싱
      const { BUCKET, originalKey, resizedKey, resizeOptions } = parseRequest(request); 
      // 원본 이미지 가져오기
      const originalImage = await fetchOriginalImage(BUCKET, originalKey);
      // 이미지 변환
      const resizedImage = await resizeImage(originalImage, resizeOptions); 
      // 변환된 이미지 저장
      await uploadResizedImage(BUCKET, resizedKey, resizedImage, resizeOptions.format);
      return buildSuccessResponse(callback, response, resizedImage, resizeOptions.format); // 응답 생성
    }
    ```

***

### ⚠️ Lambda@Edge 배포 시 발생한 문제 해결 - with CloudWatch

**🔹 문제:**
배포 후 `CloudWatch`를 확인하니 Lambda@Edge가 **타임아웃(Timeout) 오류**를 발생시키는 문제가 있었습니다.</br></br>


</br></br>

<img width="900" alt="image" src="https://github.com/user-attachments/assets/607796db-73fb-4134-a415-8f96f15f243b" />

> 클라우드워치를 통해 실시간 로그 분석 : Timeout 원인 발견 ✅
>


</br></br>

**🔹 해결 방법:**
Lambda@Edge의 **타임아웃 시간을 3초 → 5초로 증가**하여 해결하였습니다.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/02f8dbee-47d8-46a9-9b1c-c45c571f613d" />

---

## 3️⃣ 결과 비교

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/9c658eb4-4f3a-44f3-83de-40e1222ecd7d" />


📌 **사이즈 비교**

- **(2763 x 1980)** ➡️ (**750 x 375 )**

📌 **용량 비교** (WebP 변환)

- PNG (999KB) ➡️ WebP (50.6KB) 🔽 **94.93% 감소**
> 이미지의 크기까지 감소하여 90% 이상의 용량 감소가 일어난 것입니다. 
> 평균적으로 같은 크기의 이미지(PNG, JPEG)를 Webp로 변환 시 25~35% 감소가 일어납니다.
> 

---

## ✅ 최종 결과 및 개선 효과

🔹 **Pre-Signed URL + CDN 도입으로 서버 부하 완전 제거**

🔹 **파일 업로드 속도 33% 향상** (32s → 24s)

🔹 **이미지 용량 94.93% 감소** (PNG 999KB → WebP 50.6KB)

🔹 **일관된 이미지 크기 제공으로 UX 개선**

💡 **결론:** Pre-Signed URL과 Lambda@Edge를 활용한 이미지 최적화로 **빠른 업로드 속도, 낮은 트래픽 비용, 높은 UX를 실현**할 수 있었습니다. 🎉