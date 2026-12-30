# 관리자 환불과 조개 회수

[하루섬 문서 모음](./README.md) · 담당 PR [#86](https://github.com/hodogu-021025/haru-island/pull/86)

환불 도중 회원이 조개를 사용하지 않도록 취소 요청 전에 잔액을 확인하고 조개를 회수합니다. 취소 결과를 모르는 상태에서 조개를 바로 돌려주면 결제도 취소되고 조개도 남을 수 있습니다.

## 정상 환불과 예외 처리

```mermaid
sequenceDiagram
    actor A as 관리자
    participant S as RefundService
    participant R as RefundRecorder
    participant D as PostgreSQL
    participant T as 토스페이먼츠
    A->>S: 환불 요청
    S->>R: 환불 시작
    R->>D: 주문 잠금 및 상태 확인
    alt DONE이고 회수할 잔액이 충분함
        R->>D: 지갑 잠금, 조개 회수 및 REFUNDING 기록
    else 이미 REFUNDING
        Note over R,D: 기존 환불 시도 재사용, 추가 회수 없음
    end
    R-->>S: 주문과 환불 시도 번호
    S->>D: 현재 상태 재확인
    S->>T: REFUNDING이면 결제 취소 요청
    T-->>S: 취소 결과
    opt 취소 거절 응답
        S->>T: 실제 취소 상태 재조회
        T-->>S: 조회 결과
    end
    alt 취소 완료 확인
        S->>R: 환불 완료
        R->>D: CANCELED 기록
    else 거절 확인
        S->>R: 원래 시도 번호로 복구 요청
        R->>D: 같은 시도면 DONE 복구, 지갑이 있으면 조개 반환
    else 결과 불명확
        Note over S,D: REFUNDING 유지, 오류 기록
    end
```

그림은 환불을 시작하거나 이어갈 수 있는 주문을 기준으로 합니다. 첫 요청에서 잔액이 부족하면 취소 요청 전에 중단합니다. 이미 CANCELED인 주문은 새 환불을 시작할 수 없습니다. CANCEL_REQUIRED는 조개가 지급되지 않은 건이라 별도의 수동 취소 안내를 반환합니다.

## 같은 주문에 시도 번호가 필요한 이유

1. 첫 취소가 거절돼 조개를 돌려주면 환불 복구 이력이 한 건 생깁니다.
2. 관리자가 다시 환불을 시작하면 주문은 다시 REFUNDING이 됩니다.
3. 이때 첫 시도의 늦은 거절 응답이 도착할 수 있습니다. 주문 상태만 봐서는 두 시도를 구별할 수 없습니다.

서버는 복구 이력 건수를 시도 번호로 사용합니다. 취소 요청 키는 <code>refund_주문번호_시도번호</code>입니다. 같은 시도의 재요청은 키를 재사용하고, 복구 후 새로 시작한 환불은 다른 키를 사용합니다. 복구 시에는 시도 번호와 주문 상태를 함께 확인합니다.

## 취소 결과에 따른 차이

취소 거절 응답을 받으면 토스에 다시 조회합니다. 이미 취소됐다면 완료 처리하고, 거절이 확인되면 같은 환불 시도에 한해 복구합니다. 지갑이 없어진 경우에는 반환할 지갑이 없으므로 주문 상태와 지갑 복구 여부를 구분해야 합니다.

결과가 불명확하면 관리자가 다시 확인해야 합니다. 또 이미 복구한 뒤 취소 성공이 늦게 확인된 경우에는 상태를 바로잡고 조개를 다시 회수합니다. 이때 지갑이 없거나 잔액이 부족하면 오류를 기록합니다.

## 코드와 테스트

[RefundService](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/service/RefundService.java) · [RefundRecorder](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/service/RefundRecorder.java) · [TossPaymentsClient](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/client/TossPaymentsClient.java)

[RefundApiTest](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/test/java/com/haruisland/shop/RefundApiTest.java)에서 취소 결과 미확인 후 재시도(unknownThenRetry), 이미 취소된 주문의 재조회(rejectedButAlreadyCanceled), 이전 요청의 늦은 응답(staleAttemptDoesNotRollBackNewAttempt)을 확인할 수 있습니다.
