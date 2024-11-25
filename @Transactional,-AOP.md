###  ✔상황

일정 회수 이상 로그인 시도가 실패할 경우 예외를 발생시키고 비밀번호를 임시비밀번호로 초기화 해야 하는 상황입니다.

###  ✔문제 발생

하지만 예외만 발생하고 비밀번호 수정 로직을 호출 해도 실제 데이터베이스에는 적용이 안되었습니다.

```java
    @Transactional
    public void loginAttempt(User user){
        String key = getKeyByLoginAttempt(user);
        Long loginCount = redisUtils.incrementDataInitTimeOut(key, 600);
        log.info("login count={}", loginCount);

        if(isExceedMaxCount(loginCount)){
            // 임시 비밀번호 수정 메서드
            issueTemporaryPassword(user);
            initLoginAttemptCount(key);
            // 예외 발생!!
            throw new ApiException(UserErrorCode.PASSWORD_ISSUE);
        }
    }
    
        public void issueTemporaryPassword(User user) {
        user = user.initTemporaryPassword(uuidHolder.random());
        userRepository.save(user);

        sendPassword(user.getEmail(), user.getPassword());
    }
```

###  ✔해결 과정

1. 처음에는 코드 구현적인 부분에 문제가 있나 생각을 하였고 나중에 트랜잭션에 문제가 있다는걸 깨달았습니다.
2. 물리,논리 / 외부, 내부 트랜잭션을 배웠던 기억을 떠올리면서 `트랜잭션 분리` 라는 키워드가 머릿속에 떠올랐습니다.
- 개념적으로만 외부,내부 트랜잭션으로 구분 되어 있을 뿐이고 결국 1개의 트랜잭션에서 예외가 발생 했기 때문에 롤백이 발생 된다고 생각 하였습니다. 따라서 트랜잭션을 분리 하기 위해  `Propagation.REQUIRES_NEW` 을 도입 했습니다.

```java
    @Transactional				
    public void loginAttempt(User user){
        String key = getKeyByLoginAttempt(user);
        Long loginCount = redisUtils.incrementDataInitTimeOut(key, 600);
        log.info("login count={}", loginCount);

        if(isExceedMaxCount(loginCount)){
            // 임시 비밀번호 수정 메서드
            issueTemporaryPassword(user);
            initLoginAttemptCount(key);
            // 예외 발생!!
            throw new ApiException(UserErrorCode.PASSWORD_ISSUE);
        }
    }
    // 트랜잭션 분리
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void issueTemporaryPassword(User user){
        user = user.initTemporaryPassword(uuidHolder.random());
        userRepository.save(user);

        sendPassword(user.getEmail(), user.getPassword());
    }
```

- 하지만 여전히 실제 데이터베이스에는 임시 비밀번호가 적용이 안되고 있었습니다. 이때부터는 제가 알던 지식을 의심하지 않고 코드 구현이 잘못됐다고 생각하고 다른 부분만 계속해서 수정했었습니다. 결과는 똑같았고 ‘마지막으로 issueTemporaryPassword 메서드를 아예 다른 클래스로 분리해서 호출해 보자’라고 생각하였습니다.
3. `Spring Aop` 동작 방식의 깨달음으로 해결 하였습니다. @Transactional 어노테이션은 Aop 방식으로 동작 하는 어노테이션이 였고 Aop를 사용할 때는 크게 주의해야 할 부분이 있다는걸 알게 되었습니다.
- Aop는 @Transactional이 선언된 LoginService를 프록시로 만들어서 컨테이너에 초기화를 하고 프록시를 통해 실제 loginAttempt를 호출합니다.
- 하지만 여기서 issueTemporaryPassword를 호출할 때 기본적으로 자바는 별도의 참조가 없을 경우 `자기 자신`을 가리키게 되고 @Transactional이 적용이 안된 실제 LoginService의 issueTemporaryPassword 메서드를 호출했기 때문에 트랜잭션 분리 즉 트랜잭션 적용조차도 안됐던 상황이었습니다.

```java
    private final PasswordInitializationService passwordInitializationService;
 	  
    @Transactional				
    public void loginAttempt(User user){
        String key = getKeyByLoginAttempt(user);
        Long loginCount = redisUtils.incrementDataInitTimeOut(key, 600);
        log.info("login count={}", loginCount);

        if(isExceedMaxCount(loginCount)){
            // 별도의 Service에서 호출
            passwordInitializationService.issueTemporaryPassword(user);
            initLoginAttemptCount(key);
            
            throw new ApiException(UserErrorCode.PASSWORD_ISSUE);
        }
    }
```
###  ✔정리

1. 메서드 내부에서 또 다른 메서드를 실행 했을 경우 개념적으로 외부 / 내부 트랜잭션이 있을 뿐 결국 실제 트랜잭션 1개에서 관리 되며 이걸 분리 하고 싶으면 @Transactional(propagation = Propagation.REQUIRES_NEW) 사용
2. 메서드가 이중으로  구현 되어 있지만 Aop 기능을 활용 하고 싶다면 아예 다른 객체에 메서드를 옮긴뒤, 주입 받아서 사용해야한다.  
- Aop가 적용된 프록시를 호출 못하고 자바의 this 문법으로 인해 origin 객체 호출!