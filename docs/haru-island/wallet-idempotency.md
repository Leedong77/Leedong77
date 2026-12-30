# 관리자 재화 지급·회수 시 중복 요청 방지

[하루섬 문서 모음](./README.md) · 담당 PR [#178](https://github.com/hodogu-021025/haru-island/pull/178)

관리자가 조개 100개를 지급했습니다. 서버는 잔액을 500개에서 600개로 변경했지만 응답이 끊겼습니다. 관리자가 같은 요청을 다시 보내면 잔액은 600개로 유지돼야 합니다.

이 문서는 관리자가 지갑에 직접 지급하거나 회수하는 기능을 다룹니다. 회원이 토스 결제로 충전하는 과정은 [결제 승인 문서](./payment.md)에 정리했습니다.

## 응답이 끊긴 뒤의 재시도

```mermaid
sequenceDiagram
    actor A as 관리자 화면
    participant S as AdminWalletService
    participant D as PostgreSQL
    A->>S: 회원에게 100개 지급 (요청 번호 X)
    S->>D: 지갑 잠금 및 관리자 ID와 X 등록
    D-->>S: 새 요청
    S->>D: 잔액 600개로 변경, 관리자 조치와 이력 저장
    S--xA: 응답 유실
    A->>S: 요청 번호 X로 재시도
    S->>D: 지갑 잠금 및 동일 키 등록 시도
    D-->>S: 기존 요청과 키 중복
    S->>D: 회원, 수량, 사유 비교
    alt 동일한 요청
        S-->>A: 현재 잔액 반환, 추가 지급 없음
    else 같은 번호로 다른 내용 전송
        S-->>A: HTTP 409
    end
```

## 중복을 판단하는 기준

관리자 ID와 요청 번호를 복합 키로 사용합니다. PostgreSQL의 <code>ON CONFLICT DO NOTHING</code>으로 등록을 시도하고, 등록된 행이 없으면 기존 요청과 내용을 비교합니다. 회수량은 음수로 비교해 같은 수량의 지급과 회수를 구분합니다.

| 요청 | 처리 |
| --- | --- |
| 처음 보는 번호 | 요청 기록, 잔액 변경, 관리자 조치와 재화 이력을 한 트랜잭션에 저장 |
| 같은 관리자와 번호, 같은 회원·수량·사유 | 추가 변경 없이 현재 잔액 반환 |
| 같은 관리자와 번호, 다른 회원·수량·사유 | 충돌 응답(HTTP 409) |
| 요청 번호 없음 | 요청 번호 기반 중복 검사 생략 |

예시에서 재시도 응답이 600개인 이유는 중간에 다른 거래가 없었기 때문입니다. 기존 지급 결과를 저장해 그대로 보내는 대신 **재시도 시점의 잔액**을 반환합니다. 새 번호로 요청하면 별개의 지급으로 처리되므로 화면에서도 같은 작업을 재시도할 때 기존 번호를 유지해야 합니다.

## 코드와 테스트

[AdminWalletService](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/service/AdminWalletService.java) · [WalletAdjustmentRequests](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/main/java/com/haruisland/shop/repository/WalletAdjustmentRequests.java)

[AdminWalletApiTest](https://github.com/hodogu-021025/haru-island/blob/c96db35018326cf3709ef89eb850081adb47cd2e/backend/src/test/java/com/haruisland/shop/AdminWalletApiTest.java)에서 같은 지급을 반복한 경우(repeatedGrant)와 동시에 회수를 요청한 경우(concurrentRevoke)를 확인할 수 있습니다.
