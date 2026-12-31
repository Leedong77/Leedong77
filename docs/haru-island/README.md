# 하루섬의 결제와 재화 관리

하루섬은 친구들과 3D 섬에서 일정을 공유하는 7인 팀 프로젝트입니다. 상점에서는 가상 재화인 ‘조개’를 충전해 아이템과 테마를 구매합니다. 결제는 토스페이먼츠 테스트 환경을 사용했습니다.

저는 지갑과 상점, 테스트 결제·환불, 관리자 재화 지급·회수를 담당했습니다. 구현과 테스트에 AI 도구를 활용했고, 팀 리뷰를 거쳐 변경 사항을 반영했습니다. 아래 문서에는 제가 올린 PR과 이후 팀 저장소에 반영된 코드를 구분해 연결했습니다.

| 상황 | 확인할 내용 |
| --- | --- |
| [회원이 결제했는데 조개가 들어오지 않았다면](./payment.md) | 외부 승인과 내부 저장 사이에서 실패한 주문의 상태 |
| [관리자가 환불을 다시 요청한다면](./refund.md) | 조개를 먼저 회수한 뒤 취소 결과에 따라 복구하는 기준 |
| [관리자가 조개 100개를 두 번 요청한다면](./wallet-idempotency.md) | 응답이 끊겨 재시도한 요청과 새로운 지급 요청의 구분 |

## 제가 올린 변경 사항

| 기능 | 팀 저장소 PR |
| --- | --- |
| 회원가입 이벤트를 받아 지갑 생성 | [#15](https://github.com/hodogu-021025/haru-island/pull/15) |
| 가입 실패 시 롤백 테스트 및 탈퇴 시 지갑 삭제 | [#26](https://github.com/hodogu-021025/haru-island/pull/26) |
| 테스트 결제와 충전 | [#47](https://github.com/hodogu-021025/haru-island/pull/47) |
| 관리자 환불 | [#86](https://github.com/hodogu-021025/haru-island/pull/86) |
| 관리자 재화 중복 지급 방지 | [#178](https://github.com/hodogu-021025/haru-island/pull/178) |
| 상점·결제 결과 화면 | [#239](https://github.com/hodogu-021025/haru-island/pull/239) |
| 주문이 없을 때와 결제 금액이 다를 때의 안내 구분 | [#252](https://github.com/hodogu-021025/haru-island/pull/252) |

결제 승인과 관리자 지급은 모두 지갑 잔액을 바꾸지만 중복 여부를 판단하는 기준이 다릅니다. 결제는 주문 상태를 확인하고, 관리자의 직접 지급은 관리자 ID와 요청 번호를 함께 확인합니다.

[팀 저장소](https://github.com/hodogu-021025/haru-island) · [문서에서 참조한 코드 c96db35](https://github.com/hodogu-021025/haru-island/tree/c96db35018326cf3709ef89eb850081adb47cd2e) · [내가 올린 병합 PR](https://github.com/hodogu-021025/haru-island/pulls?q=is%3Apr+author%3ALeedong77+is%3Amerged)

다이어그램은 서버 처리 순서를 중심으로 정리했습니다. 각 문서의 테스트 항목은 저장소에 있는 테스트 코드가 확인하는 조건입니다.
