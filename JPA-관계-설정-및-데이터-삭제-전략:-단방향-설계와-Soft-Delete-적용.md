- 개요
    - JPA 엔티티를 모델링 할 때 어떻게 해야 유지보수성을 고려하고 객체지향적인 설계를 할 수 있을지 고민하였습니다.

- **문제 파악**
    1. 연관관계 설정에 있어서 어떻게 해야 할지 고민
        1. 양방향 관계를 맺으면 엔티티 간 강한 결합으로 인해 순환 참조가 발생할 가능성이 있으며, 특정 엔티티가 과도한 책임을 가지는 God Object가 될 위험이 있음.
        2. 외래 키 참조를 한다고 해서 무조건 단방향 관계를 맺는 것이 아니라, 데이터 탐색 방향, 성능, 연관관계 유지보수성을 고려하여 단방향 관계를 설계하는 기준을 고민
        
    2. 회원, 상품과 같이 사용자에 의해 삭제될 수 있는 데이터를 Hard Delete할 경우, 이를 참조하는 주문 내역 등의 테이블에서 데이터 무결성이 깨질 가능성을 고민
        1. 주문 내역 데이터를 먼저 삭제하는 방식은 데이터 무결성 관점에서는 올바를 수 있으나, 사후 관리 측면에서 적절한 해결책이 아니며, 주문 데이터는 로그성 데이터가 아닌 정보성 데이터로서 보존되어야 함.

- **해결 과정**
    1. 위에서 언급한 문제점 때문에 해당 프로젝트에서는 단방향 관계만을 사용하였습니다. 단방향 관계를 설계할 때는 생성·조회·수정·삭제의 주기가 동일한지, 같은 군집에 속하는지, 결합도를 고려하여 엔티티를 설계하였습니다.
        
        ```java
        // OrderEntity 실제 코드 예시
        @Entity
        @Table(name = "orders")
        @Getter
        @SuperBuilder
        @EqualsAndHashCode(callSuper = true)
        @NoArgsConstructor(access = AccessLevel.PROTECTED)
        public class OrderEntity extends BaseTimeEntity {
        
            @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
            @Column(name = "order_id")
            private Long id;
        
            @ManyToOne(fetch = FetchType.LAZY)
            @JoinColumn(name = "user_id") @NotNull
            private UserEntity userEntity;
        
            @Column(length = 25, name = "request_id") @NotNull
            private String requestId;
        
            @Column(precision = 8, name = "total_amount") @NotNull
            private BigDecimal totalAmount;
        
            @Enumerated(EnumType.STRING)
            @NotNull
            private OrderStatus status;
        
            @Column(name = "paid_at", columnDefinition = "TIMESTAMP")
            private LocalDateTime paidAt;
        
            public static OrderEntity from(Order order){
                OrderEntity orderEntity = new OrderEntity();
                orderEntity.id = order.getId();
                orderEntity.userEntity = UserEntity.from(order.getUser());
                orderEntity.requestId = order.getRequestId();
                orderEntity.totalAmount = order.getTotalAmount();
                orderEntity.status = order.getStatus();
                orderEntity.paidAt = order.getPaidAt();
                return orderEntity;
            }
        
            public Order toModel(){
                return Order.builder()
                        .id(id)
                        .user(userEntity.toModel())
                        .requestId(requestId)
                        .totalAmount(totalAmount)
                        .status(status)
                        .paidAt(paidAt)
                        .build();
            }
        }
        ```
        
    2. Hard Delete로 인한 데이터 유실 문제를 방지하기 위해 Soft Delete 방식을 적용하였습니다. 각 테이블에 status 컬럼을 추가하고, delete 또는 block 상태로 변경하여 데이터를 관리할 수 있도록 설계하였습니다.
        
        ```java
          @Transactional
          public void delete(Long resumeId, CurrentUser currentUser) {
              Resume resume = resumeRepository.getByIdWithThrow(resumeId);
              // 삭제 권한 확인
              validateAuthor(currentUser, resume);
        
              s3Service.deleteFile(resume.getDescriptionImageUrl());
              
              // 삭제 상태로 변환후 저장
              resume = resume.delete();
              resumeRepository.save(resume);
          }
        ```
        
    
- **성과**
    - JPA를 처음 사용할 때는 관계 설정에 대한 고민 없이 기계적으로 관계를 설정하였으며, 특히 양방향 관계에서 `Cascade.ALL`을 사용함으로써 Hard Delete로 인한 데이터 유실 문제를 고려하지 못한 채 개발을 진행했습니다.
        
        그러나 이번 프로젝트를 통해 엔티티 설계에 대해 고민할 수 있었습니다. 
        
        결과적으로 **양방향 관계를 지양하고 단방향 관계를 기반으로 설계하여 불필요한 참조를 줄이고, Hard Delete의 문제를 해결하기 위해 Soft Delete 방식을 도입하여 데이터 유실을 방지하여, 서비스 운영에 적합한 데이터 보존 전략을 적용하였습니다.**