# 결제 승인과 조개 충전

[하루섬 문서 모음](./README.md) · 담당 PR [#47](https://github.com/hodogu-021025/haru-island/pull/47) · 결과 안내 수정 [#252](https://github.com/hodogu-021025/haru-island/pull/252)

회원이 결제 인증을 마쳐도 바로 조개를 지급하지 않습니다. 서버가 토스의 승인 결과를 저장된 주문과 대조한 뒤 지갑 잔액을 변경합니다.

## 주문부터 충전까지

```mermaid
sequenceDiagram
    participant UI as 회원 화면
    participant S as PaymentService
    participant D as PostgreSQL
    participant T as 토스페이먼츠
    participant C as ChargeRecorder
    UI->>S: 충전 상품 선택
    S->>D: 주문 금액과 수량 저장 (READY)
    S-->>UI: 주문 번호와 금액
    UI->>T: 결제 인증
    T-->>UI: 인증 결과
    UI->>S: 승인 요청
    S->>D: 주문 번호와 회원 ID로 조회
    Note over S,D: READY 상태와 요청 금액 확인
    S->>T: 저장된 금액으로 승인 요청
    T-->>S: 승인 결과
    opt 승인 결과 불명확
        S->>T: 결제 상태 재조회
        T-->>S: 조회 결과
    end
    alt 승인 및 주문 번호와 금액 일치
        S->>C: 충전 요청
        C->>D: 조건부 주문 갱신
        opt 갱신 성공 및 정상 지갑
            C->>D: 지갑 잠금 후 충전과 이력 저장
            C-->>S: 충전 수량과 잔액
            S-->>UI: 충전 완료
        end
    else 승인 거절
        S->>C: 실패 기록
        C->>D: READY인 주문만 FAILED로 변경
    else 조회 후에도 결과 불명확
        Note over S,D: READY 유지 및 오류 기록
    else 승인 정보 불일치
        Note over S: 지급 중단 및 오류 기록
    end
```

## 같은 주문이 동시에 들어오면

두 요청이 모두 처음 조회할 때 READY일 수 있습니다. 토스 승인 요청에는 주문 번호를 멱등성 키로 보냅니다. 내부 저장 단계에서는 주문 상태를 바꾸는 UPDATE가 실제로 한 행을 변경했을 때만 충전을 계속합니다.

일반 승인 진입 조건은 READY입니다. 다만 승인 응답을 기다리는 사이 다른 요청이 실패로 기록한 경우를 고려해, 승인 결과를 검증한 뒤의 조건부 UPDATE는 READY와 FAILED를 허용합니다. 이미 DONE이면 다시 충전하지 않습니다.

## 승인 후 저장 실패

토스 호출은 내부 DB 트랜잭션 밖에서 이뤄집니다. 주문 완료, 지갑 충전, 지급 이력 저장은 한 트랜잭션입니다.

| 상황 | 처리 |
| --- | --- |
| 정상 회원의 지갑이 없어 내부 처리가 실패 | 내부 변경을 되돌리고 재시도를 안내합니다. 외부 승인은 자동 취소되지 않습니다. |
| 지갑이 없고 회원 탈퇴가 확인됨 | CANCEL_REQUIRED를 남깁니다. 관리자가 토스에서 취소 여부를 확인해야 합니다. |
| 토스 재조회로도 승인 여부를 알 수 없음 | READY 상태로 남기고 오류를 기록합니다. 회원이 다시 시도하지 않으면 주문이 미처리 상태로 남을 수 있습니다. |

**추가로 검토할 점**은 오래된 READY 주문과 외부 승인 내역을 대조하는 방법입니다. 재시도 없이 화면을 닫은 경우도 확인할 수 있어야 합니다.

## 코드와 테스트

[PaymentService](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/service/PaymentService.java) · [ChargeRecorder](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/service/ChargeRecorder.java) · [PaymentRepository](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/repository/PaymentRepository.java) · [TossPaymentsClient](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/client/TossPaymentsClient.java)

[PaymentApiTest](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/test/java/com/haruisland/shop/PaymentApiTest.java)에서 동시 승인(concurrentConfirm), 승인 후 저장 실패(approveFailsAfterToss), 승인 도중 탈퇴(withdrawalWhileConfirming), 재조회 후에도 결과가 불분명한 상황(unknownTwice)을 확인할 수 있습니다.
