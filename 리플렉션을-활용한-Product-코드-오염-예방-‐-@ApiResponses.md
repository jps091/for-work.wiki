## 1. 개요: **Error Code 도메인 별 분리하기**

`for-work` 프로젝트에서는 처리 중 예외가 발생하면 `RuntimeException`을 상속받은 **`ApiException`** 클래스를 통해 관리하고 있다.

```java
public class ApiException extends RuntimeException implements ApiExceptionIfs{
    private final ErrorCode errorCode;
    private final String errorDescription;
}
```

하지만 프로젝트의 규모가 커지면서 **모든 `ErrorCode`를 하나의 Enum으로 관리하기엔 복잡성이 증가**했다. 

이를 해결하기 위해 **도메인별로 에러코드를 모듈화하는 리팩토링 아래와 같은 형식으로 진행**하였다. [Github Code](https://github.com/jps091/for-work/tree/dev/src/main/java/project/forwork/api/common/error)


<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/a397d35b-1243-4502-a555-17bc8c0f411f" />


## 2. ✅ 문제점: `@ApiResponses` 하드코딩

예외가 발생할 경우 클라이언트는 해당 API가 어떤 오류를 반환하는지 알아야 한다. 이를 위해 **Swagger 문서화**를 추가해야 하는데, 기존 방식은 유지보수에 어려움을 초래했다.

### 기존 `@ApiResponses` 방식의 문제점

```java
@ApiResponses({
  @ApiResponse(responseCode = "400", description = "잘못된 요청",
          content = @Content(mediaType = "application/json",
                  schema = @Schema(implementation = Api.class),
                  examples = {
                          @ExampleObject(name = "PASSWORD_NOT_MATCH",
                                  value = "{ \"result\": { \"resultCode\": 1404, \"resultMessage\": \"비밀번호가 일치하지 않습니다.\", \"resultDescription\": \"실패\" }, \"body\": null }"),
                          @ExampleObject(name = "DELETE_USER",
                                  value = "{ \"result\": { \"resultCode\": 1407, \"resultMessage\": \"회원 탈퇴한 유저 입니다.\", \"resultDescription\": \"실패\" }, \"body\": null }")
                  })),
  @ApiResponse(responseCode = "404", description = "리소스 존재 하지 않음",
          content = @Content(mediaType = "application/json",
                  schema = @Schema(implementation = Api.class),
                  examples = @ExampleObject(name = "EMAIL_NOT_FOUND",
                          value = "{ \"result\": { \"resultCode\": 1402, \"resultMessage\": \"존재하지 않는 이메일입니다.\", \"resultDescription\": \"실패\" }, \"body\": null }")
          ))
```

### ❌ 주요 문제점

- **에러 코드 Enum을 정의했음에도 불구하고** Swagger 문서에서 **예제 응답을 직접 하드코딩**해야 함
- 코드가 **중복**되며, **에러 코드가 변경될 경우 모든 문서를 수동으로 수정**해야 함

## 3. 🔧 해결: **어노테이션과 리플렉션 활용**

Swagger 문서화를 자동화하기 위해 **커스텀 어노테이션과 리플렉션을 활용**하여 개선하였다. [Github Code](https://github.com/jps091/for-work/blob/dev/src/main/java/project/forwork/api/common/config/swageer/SwaggerConfig.java)


### 1️⃣ 커스텀 어노테이션 생성

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ApiErrorCode {
    Class<? extends ErrorCodeIfs> domain();
    String[] errorCode();
}
```

✅ `domain()` → `ErrorCodeIfs`를 확장한 Enum 타입을 받음

✅ `errorCode()` → 해당 Enum에서 사용할 에러 코드를 지정

### 2️⃣ 어노테이션 정보 가져오기

```java
@Bean
public OperationCustomizer customizer(){
    log.info("OperationCustomizer 등록됨");
    return (Operation operation, HandlerMethod handlerMethod) -> {
        ApiErrorCode apiErrorCode = handlerMethod.getMethodAnnotation(ApiErrorCode.class);
        if(apiErrorCode != null){
            generateErrorCodeResponseExample(operation, apiErrorCode.domain(), apiErrorCode.errorCode());
        }
        return operation;
    };
}
```

✅ API 메서드에서 `@ApiErrorCode` 어노테이션이 있는지 확인

✅ 존재할 경우 **리플렉션을 이용해 Swagger 예제 응답을 자동 생성**

### 3️⃣ 🔥 스웨거 예시 응답값 커스텀 조립

Swagger 문서의 예제 응답을 동적으로 생성하는 핵심 로직이다.

```java
private void generateErrorCodeResponseExample(
        Operation operation, Class<? extends ErrorCodeIfs> domain,
        String[] errorCode
){
    ApiResponses responses = operation.getResponses();
    ErrorCodeIfs[] errorCodes = domain.getEnumConstants();

		// 필터링된 errorCode 배열을 기반으로, 실제 매칭되는 ErrorCodeIfs를 찾기
    List<ErrorCodeIfs> filteredErrorCodes = Arrays.stream(errorCodes)
            .filter(errorCodeIfs -> Arrays.asList(errorCode)
            .contains(((Enum<?>) errorCodeIfs).name()))
            .toList();

		// 필터링된 errorCode가 없으면 예외 발생
    if (filteredErrorCodes.isEmpty()) {
        throw new ApiException(ErrorCode.SERVER_ERROR);
    }

    Map<Integer, List<ExampleHolder>> statusWithExampleHolders =
            filteredErrorCodes.stream()
                    .map(
                            errorCodeIfs -> ExampleHolder.builder()
                                    .holder(getSwaggerExample(errorCodeIfs))
                                    .code(errorCodeIfs.getHttpStatusCode())
                                    .name(errorCodeIfs.getErrorCode().toString())
                                    .build()
                    )
                    .collect(groupingBy(ExampleHolder::getCode));
		// response 객체들을 responses에 넣기
    addExamplesToResponses(responses, statusWithExampleHolders);
}
```

✅ `ErrorCodeIfs` Enum을 조회하여 API에서 사용되는 예외 목록을 필터링

✅ 필터링된 예외를 기반으로 Swagger 예제 응답(JSON)을 동적으로 생성

✅ 생성된 예제를 Swagger 문서에 자동 추가

```java
private Example getSwaggerExample(ErrorCodeIfs errorCode){
    Api<Object> errorResponse = Api.ERROR(errorCode);
    Example example = new Example();
    example.description(errorCode.getDescription());
    example.setValue(errorResponse);
    log.info("getSwaggerExample {}", example);
    return example;
}
```

✅ 예제 응답을 JSON 형태로 구성하는 메서드

✅ `errorCode` 정보를 기반으로 실제 응답 객체를 생성하고 Swagger에 반영

## 4. 🎯 결과: 코드 단순화 및 유지보수성 향상

### 📌 적용 후 개선된 API 코드
- [기존 @ApiResponses 방식 코드](https://github.com/jps091/for-work/wiki/%EB%A6%AC%ED%94%8C%EB%A0%89%EC%85%98%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-Product-%EC%BD%94%EB%93%9C-%EC%98%A4%EC%97%BC-%EC%98%88%EB%B0%A9-%E2%80%90-@ApiResponses#%EA%B8%B0%EC%A1%B4-apiresponses-%EB%B0%A9%EC%8B%9D%EC%9D%98-%EB%AC%B8%EC%A0%9C%EC%A0%90)

```java
@ApiErrorCode(domain = UserErrorCode.class, errorCode = {"EMAIL_NOT_FOUND", "DELETE_USER", "PASSWORD_NOT_MATCH"})
@PostMapping("/login")
public Api<LoginResponse> login(
        @Valid @RequestBody UserLoginRequest userLoginRequest,
        HttpServletResponse response
){
    LoginResponse loginResponse = loginService.login(response, userLoginRequest);
    return Api.OK(loginResponse);
}
```
### 🔗 [Swagger 명세서](http://43.201.73.11:8085/swagger-ui/index.html?urls.primaryName=%EC%A0%84%EC%B2%B4%20%EC%82%AC%EC%9A%A9%EC%9E%90%EB%A5%BC%20%EC%9C%84%ED%95%9C%20For-work%20Service%20%EB%8F%84%EB%A9%94%EC%9D%B8%20API#/)
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/62f03752-5e12-48a2-a499-d4802fb21ad8" />


✅ **단 한 줄**의 `@ApiErrorCode` 어노테이션으로 Swagger 문서 자동화 완료 🎉

✅ **Controller 코드량 10~30% 감소**, 중복 코드 제거

✅ **Docs 코드가 Product 코드에 침투를 최소화**하여 **가독성과 유지보수성** 향상

## 🔥 결론

리플렉션과 커스텀 어노테이션을 활용하여 **Swagger 문서화 자동화**에 성공했다. 

이를 통해 **코드 중복을 최소화하고 유지보수성을 대폭 향상**시켰다.

👉 **리플렉션을 활용한 API 문서 자동화로 운영 코드 오염 방지!** 🚀