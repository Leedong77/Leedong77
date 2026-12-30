# 이동희 · Java 백엔드 개발자

공인중개사로 일하며 월세 입금 내역과 계약서를 매달 대조했습니다.  
한 건씩 입력하던 일을 줄이려고 개발을 다시 공부했고, 지금은 직접 기획한 **임대장부**로 정산합니다.

![Java 21](https://img.shields.io/badge/Java_21-B74A31?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-357632?style=flat-square) ![JPA](https://img.shields.io/badge/JPA-365575?style=flat-square) ![MyBatis](https://img.shields.io/badge/MyBatis-764055?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-24668A?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-34567A?style=flat-square)

## 프로젝트

<table>
<tr>
<td width="33%" align="center" valign="middle"><a href="https://github.com/Leedong77/apt"><img src="https://raw.githubusercontent.com/Leedong77/apt/main/docs/images/map.jpg" alt="서울과 경기 아파트의 실거래가 지도" width="300"></a></td>
<td width="67%" valign="middle">
<p><strong><a href="https://github.com/Leedong77/apt">여기얼마집?</a></strong>　개인</p>
<p>여러 아파트의 최근 거래가를 비교할 때마다 단지별 상세 화면을 열어야 했습니다. 서울·경기 72개 지역의 가격을 지도에서 비교하고 단지별 거래 추이를 확인할 수 있습니다.</p>
<p><strong>매매 조회 SQL</strong>　지도 81.5 → 4.06ms · 목록 34.6 → 2.54ms<br><sub>저장소 측정 기록 · 로컬 MySQL · 단지 300곳 / 검색어 없는 최신순 500페이지 · 예열 후 7회 중앙값</sub></p>
<p><em>Java 21 · Spring Boot · MyBatis · MySQL · React</em></p>
<p><a href="https://apt-trade-7710c.web.app/">지도 시연 · 정적 데이터</a> · <a href="https://github.com/Leedong77/apt/blob/main/docs/query-performance.md">매매 449만 건 SQL 성능 비교</a></p>
</td>
</tr>
<tr>
<td width="33%" align="center" valign="middle"><a href="https://github.com/hodogu-021025/haru-island"><img src="https://raw.githubusercontent.com/hodogu-021025/haru-island/8c7f29e06d48e9f0f5cc24d20f2a33f6d2d38592/shop.png" alt="상점 개발 화면과 테마 구매 예시" width="106"></a></td>
<td width="67%" valign="middle">
<p><strong><a href="https://github.com/hodogu-021025/haru-island">하루섬</a></strong>　7인 팀</p>
<p>친구들과 3D 섬에서 일정을 공유하는 서비스입니다. 상점과 토스페이먼츠 테스트 결제·환불을 맡았습니다. 관리자가 같은 요청을 다시 보낼 때 재화가 두 번 지급되는 문제도 다뤘습니다.</p>
<p><em>Java 21 · Spring Boot · JPA · PostgreSQL · React</em></p>
<p><a href="https://github.com/hodogu-021025/haru-island/pulls?q=is%3Apr+author%3ALeedong77+is%3Amerged">내 PR 모아보기</a> · <a href="https://github.com/hodogu-021025/haru-island/pull/178">중복 지급 방지</a> · <a href="https://github.com/hodogu-021025/haru-island/pull/239">상점 화면</a> · <a href="https://github.com/Leedong77/Leedong77/blob/main/docs/haru-island/README.md">결제·환불 시퀀스와 중복 지급 처리</a></p>
</td>
</tr>
<tr>
<td width="33%" align="center" valign="middle"><a href="https://github.com/Leedong77/rental-management"><img src="https://raw.githubusercontent.com/Leedong77/rental-management/main/docs/images/home.png" alt="예시 데이터로 표시한 임대장부 홈 화면" width="300"></a></td>
<td width="67%" valign="middle">
<p><strong><a href="https://github.com/Leedong77/rental-management">임대장부</a></strong>　개인 · 실사용 중</p>
<p>매달 정산할 때 쓰는 로컬 웹앱입니다. 은행 입금 내역과 월세 장부를 대조합니다. 세금계산서에 맞는 계약이 여러 건이면 후보를 보고 직접 선택합니다. 실제 계약 자료는 개인 PC에만 보관합니다.</p>
<p><em>Node.js · Express · SQLite · React</em></p>
<p><a href="https://github.com/Leedong77/rental-management">코드와 실행 방법</a> · <a href="https://github.com/Leedong77/rental-management/blob/main/server/routes/taxInvoices.js">세금계산서 대조 로직</a></p>
</td>
</tr>
<tr>
<td width="33%" align="center" valign="middle"><a href="https://github.com/Leedong77/IEUM"><img src="https://raw.githubusercontent.com/Leedong77/IEUM/main/docs/images/schedule.png" alt="이음 그룹웨어 일정 관리 화면" width="300"></a></td>
<td width="67%" valign="middle">
<p><strong><a href="https://github.com/Leedong77/IEUM">이음 · IEUM</a></strong>　6인 팀</p>
<p>여러 업체가 함께 쓰는 그룹웨어에서 공지·일정·지도를 맡았습니다. 개인 일정은 작성자만 삭제할 수 있어야 한다는 리뷰를 반영하고, 다른 사용자의 삭제 요청을 다루는 테스트를 PR에 포함했습니다.</p>
<p><em>Java 11 · Spring MVC · MyBatis · Oracle · JSP</em></p>
<p><a href="https://github.com/fds213/IEUM">팀 저장소</a> · <a href="https://github.com/Leedong77/IEUM#내가-맡은-부분-이동희">담당 기능과 협업</a> · <a href="https://github.com/fds213/IEUM/pulls?q=is%3Apr+author%3Ackdnffld13-crypto+is%3Amerged">당시 계정의 병합 PR 31건</a></p>
</td>
</tr>
</table>

## AI 활용과 협업

개인 프로젝트에서는 실제 업무에서 겪은 불편을 정리하고, 코드 변경 전에 AI가 제안한 방법을 검토했습니다. 임대장부에서는 같은 임차인이 여러 호실을 계약한 경우를 고려했습니다. 계약기간과 금액 등을 대조해도 후보가 여럿이면 제가 직접 고르도록 했습니다.

구현과 테스트 코드 작성에는 Claude Code와 Codex를 활용했습니다. 팀 프로젝트에서는 담당 기능을 PR로 공유하고, 리뷰를 반영해 [개인 일정 삭제 권한](https://github.com/fds213/IEUM/pull/43)과 [결제 결과 안내](https://github.com/hodogu-021025/haru-island/pull/252)를 수정했습니다.
