개발 초기에는 S3에 이미지를 업로드하는 기능을 `MutilpartFile`을 활용하여 구현하였습니다.

해당 방식 말고 `Stream`, `Pre-Signed URL` 방식으로 이미지 업로드하는 방식을 직접 도입하였고 테스트를 진행하고 비교하였습니다.
<hr>
<h3>3가지 방식의 장단점 정리</h3>

방식 | MultipartFile | Stream | Pre-Signed URL
-- | -- | -- | --
장점 | - 편리한 File 인터페이스 제공<br> - 서버에서 파일 전처리 가능<br> - 메모리 사용 최적화 | - 임시 디스크에 저장하지 않고 스트림  바로 처리<br> - 서버 부하 상대적으로 적음 | - 서버 부하 없음<br> - 대용량 파일 분할 업로드 가능
단점 | - 서버에 부하 발생<br> - 디스크 I/O 발생 | - 네트워크 환경에 민감함<br> - 동시요청 성능이 좋지 않음<br> - 서버에서 파일 전처리 불가능 | - 다소 복잡한 로직<br> - S3에 의존적

<hr>

<h3>성능 테스트</h3>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/85dcfb05-fe12-4bc0-8208-52aca4656f24">
<br>

> 💡실제로 1GB 용량의 파일을 업로드 하는데 걸리는 시간과 힙 메모리 사용량을 포스트맨과 스카우터로 측정을 하였습니다.

<br>

방식 | MultipartFile | Stream | Pre-Signed URL
-- | -- | -- | --
처리 속도 | 32s | 25.98s | 23.89s
Heap 사용량 | 약 500mb | 약 300mb | 약 70mb
<br>
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/18ef5986-7c82-44ae-9b64-d557dbf5554e">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/20d883fc-10ed-413d-b27f-acadaf9e6563">
<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/576aa692-e9a0-4993-a13d-6c4d65872456">
<br>
<br>

**Pre-Signed URL의 힙 메모리 사용량을 살펴보면 서버에 부하가 전혀 없는 것을 확인할 수 있습니다.**
<!-- notionvc: 33b6173c-39e7-4885-8311-4b0b262ae635 -->

***

<h3>결론 및 추 후 적용 할 것</h3>

`Pre-Signed URL`을 활용하면 클라이언트가 S3에 파일을 직접 업로드함으로써, 서버가 파일 데이터를 처리할 필요가 없습니다.


그에 따른 **서버의 부하 감소 및 이미지 업로드 약 33% 처리 속도 향상**을 할 수 있었습니다.


추가적으로 AWS에서 제공하는 `Serverless` `Lambda@Edge`를 활용하여 이미지의 `리사이징` 및 `AVIF` 확장자로 변환하여 **이미지의 용량을 줄이는 것**을 목표로 하고 있습니다.
<!-- notionvc: db10b18b-9a00-479d-8a2f-1fa1c9f23151 -->