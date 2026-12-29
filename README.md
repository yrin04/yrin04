![Yerin Im · Web, Data, Systems](./banner.svg)

## 임예린　/　개발 노트

**어제 수정한 업무, 바꾸기 전에는 어떤 내용이었을까요?**

FLEXON에서 사내 업무 대시보드를 만들며 직원들이 이전 기록을 직접 확인할 수 있도록 수정 이력을 남겼습니다. 데이터를 저장하는 순간부터 누군가 그 기록을 다시 찾는 순간까지 생각하며 개발합니다.

### 01　FLEXON　·　소프트웨어 개발 인턴

**제조실행시스템(MES)**  
생산계획에서 작업지시로 이어지는 흐름을 따라 자재 소요량을 확인하고, 계획 수량을 초과하는 작업지시를 막는 기능을 개발했습니다.

**사내 업무 대시보드**  
기존 그룹웨어의 서비스 종료에 대비해 주간업무를 등록하고 검색할 수 있는 대시보드를 구축했습니다. 임직원 시연과 피드백 반영을 거쳐 사내 서버에 배포하고, 이후 배포와 정기 백업을 자동화했습니다.

`React` `Node.js` `Prisma` `SQLite`

### 02　VeriGuard　·　AI 안전성 연구

**같은 글도 규칙에 예시를 붙이면 AI의 판단이 달라질까요?**

글과 규칙의 유사도를 계산해 판정에 사용할 규칙 후보를 추렸습니다. 이어서 같은 글에 기존 규칙만 제시한 경우, 예시를 추가한 경우, 팀이 수정한 규칙을 적용한 경우를 비교할 수 있도록 ShieldGemma 기반 판정기를 구현했습니다.

[판정기 구현 코드 보기 ↗](https://github.com/websys8jo/VeriGuard/pull/3/files)　·　[연구 프로젝트 ↗](https://github.com/websys8jo/VeriGuard)

### 03　Java Swing　·　상태와 이벤트

**블록을 옮겼다가 실행을 취소하면, 어디까지 되돌려야 할까요?**

화면 속 블록에는 이전 좌표가, 동전 교환기에는 권종별 재고가 필요합니다.  
같은 ‘취소’ 버튼이 서로 다른 상태를 복원하는 과정을 Java로 구현했습니다.

| 코드 | 살펴볼 부분 |
| :--- | :--- |
| [블록 드래그 ↗](https://github.com/yrin04/java-swing-labs/tree/main/ch10-drag-drop) | 격자에 맞춘 이동을 취소하고 다시 실행하는 과정 |
| [동전 교환기 ↗](https://github.com/yrin04/java-swing-labs/tree/main/ch11-money-changer) | 교환할 때 차감한 재고를 취소할 때 복원하는 과정 |

### 04　Python · Flask　/　웹 요청 처리

[**app.py 열기 ↗**](https://github.com/yrin04/flask-practice1/blob/main/app.py)　·　`/search`　`/write`　`/attach`

검색어 입력부터 글쓰기와 파일 첨부까지, 브라우저가 보낸 데이터를 Flask에서 어떻게 받는지 경로별로 정리했습니다.

---

<sub>YRIN04　 /　 [저장소 전체 보기 ↗](https://github.com/yrin04?tab=repositories)</sub>
