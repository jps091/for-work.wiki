## 개요

📌 Spring 프레임워크를 사용할 때, JPA는 다음과 같은 이유로 널리 사용됩니다:

1. **객체지향적인 개발**이 가능하며, 복잡한 테이블 관계를 쉽게 다룰 수 있다.
2. **SQL을 직접 작성할 필요 없이**, 유지보수성과 생산성이 향상된다.

하지만, 특정 외부 요인으로 인해 다른 기술을 도입해야 할 때, **JPA Repository 및 JPA Entity와의 강한 결합**은 유지보수와 확장을 어렵게 만듭니다.

이 문서에서는 이러한 문제를 해결하기 위해 **4-Tier Layer 아키텍처를 도입하고, JPA와의 강결합을 해소하는 과정**을 정리하였습니다.

---

## 1. 기존 3-Tier Layer의 문제점

Spring을 처음 접할 때, 일반적으로 **Repository → Service → Controller** 계층 구조를 사용합니다. 하지만, 이 구조의 단점을 깊이 고민해본 적은 없었습니다.

조사를 통해 다음과 같은 문제점을 발견했습니다:

1. 데이터베이스 중심적인 설계가 된다.
2. 동시 작업이 어려워진다.
3. 도메인보다는 함수 위주의 절차지향적인 코드가 된다.
4. 의존성 관리에 대한 고민이 부족하다.
5. 서비스 계층에서 모든 로직을 처리하여 **Transaction Script** 형태가 된다.
6. 규모가 커질수록 확장성이 떨어진다.

특히, **JPA Entity가 비즈니스 로직을 직접 포함할 경우 유지보수성과 확장성이 떨어지는 문제**가 가장 큰 단점으로 다가왔습니다.

이에 따라 **4-Tier Layer 방식으로 아키텍처를 개선하기로 결정하였습니다.**

> ⚠️ 프로젝트의 규모와 상황에 따라 적절한 설계 방식을 고려해야 합니다.
> 

---

## 2. 4-Tier Layer 도입 전 Service 계층의 역할 재정립

### 기존의 계층 구조

Spring에서는 `@Repository`, `@Service`, `@Controller`로 계층을 구분합니다:

- `@Repository` = 데이터 저장소
- `@Controller` = 제어부
- `@Service` = ❓

`@Service`의 역할이 명확하지 않았고, 이를 더 깊이 이해하기 위해 [Spring 공식 GitHub](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/stereotype/Service.java)의 주석을 참고했습니다:

```
/**
 * 28 ~ 34 line
 * Indicates that an annotated class is a "Service", originally defined by Domain-Driven
 * Design (Evans, 2003) as "an operation offered as an interface that stands alone in the
 * model, with no encapsulated state."
 */
```

여기서 핵심 개념은 **서비스란 비즈니스 로직을 수행하는 것이 아니라, "도메인에게 일을 시키는 역할"**이라는 점입니다.

이를 반영하여 **Service 계층을 비즈니스 로직이 아닌 도메인 로직을 조정하는 계층**으로 변경하기로 했습니다.

---

## 3. 도메인 계층 추가

### 개선 방향

- **JPA Entity와의 강한 결합을 해소**하고, 기술 독립적인 도메인 클래스를 추가
- **비즈니스 로직을 도메인에 구현**하고, Service는 도메인에게 작업을 위임하는 역할 수행
- **비즈니스 로직에서 특정 기술(JPA 등)에 대한 의존성을 제거**

### 적용 결과

- 기존 `ResumeService`의 코드가 **214줄 → 186줄(약 15% 감소)** 전체 Service 계층 코드량 평균 약 20% 감소
- `Presentation, Application, Domain, Persistence`의 **4계층으로 분리**하여 확장성과 유지보수성 향상

---

## 4. 어댑터 패턴을 통한 JPA Repository 결합도 낮추기

### 문제점

JPA Repository를 직접 사용할 경우, 서비스 로직이 특정 기술(JPA)에 강하게 결합됩니다.

### 해결 방법

- **Repository를 인터페이스로 추상화**하여 JPA 의존성을 제거
- **DIP(Dependency Inversion Principle) 적용**으로 기술 교체 및 테스트 용이성(Testability) 향상
- **UUID, LocalDateTime 같은 변하는 값**을 쉽게 Mocking할 수 있도록 설계

> 📌 DIP를 활용하면 특정 기술(JPA)에 대한 결합도를 낮추고, 유지보수성과 테스트 용이성이 크게 향상됩니다.
> 

> **✔** Testability 향상 되는 이유
> 

> 🔹 FakeRepository 같은 순수 JAVA 객체 정의 가능 → 무분별한 Mock 남발 방지
> 

> 🔹 UUID, 시간값 같은 변하는 값을 고정된 값으로 지정할 수 있음.
> 

---

## 5. 성과

✅ **Service 계층을 얇게 유지**하여 가독성과 유지보수성 향상

✅ **기술 의존성을 낮추고, 비즈니스 로직의 응집도를 강화**

✅ **테스트 용이성(Testability) 향상**으로 코드 안정성 증가

✅ **JPA Entity 간 순환 참조 및 God-Object 문제 해결**

---

## 6. 결론

기존 3-Tier Layer 아키텍처는 간단한 프로젝트에서는 충분히 유용하지만, 규모가 커질수록 확장성과 유지보수성이 떨어지는 문제가 발생합니다.

이번 개선을 통해 **기술 독립적인 도메인 계층을 추가하고, 서비스 계층을 단순 조정자로 역할을 변경**함으로써 객체지향적인 설계를 적용할 수 있었습니다.

앞으로도 프로젝트의 규모와 상황에 따라 유연한 설계를 고민하며, 더 나은 아키텍처를 적용할 수 있도록 노력할 것입니다. 🚀