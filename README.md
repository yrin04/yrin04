![Yerin Im · Web, Data, Systems](./banner.svg)

## 임예린　/　개발 노트

**블록을 옮겼다가 실행을 취소하면, 어디까지 되돌려야 할까요?**

화면 속 블록에는 이전 좌표가, 동전 교환기에는 권종별 재고가 필요합니다.  
같은 ‘취소’ 버튼이 서로 다른 상태를 복원하는 과정을 Java로 구현했습니다.

### 01　Java Swing　·　상태와 이벤트

| 코드 | 살펴볼 부분 |
| :--- | :--- |
| [블록 드래그 ↗](https://github.com/yrin04/java-swing-labs/tree/main/ch10-drag-drop) | 격자에 맞춘 이동을 취소하고 다시 실행하는 과정 |
| [동전 교환기 ↗](https://github.com/yrin04/java-swing-labs/tree/main/ch11-money-changer) | 교환할 때 차감한 재고를 취소할 때 복원하는 과정 |

### 02　Python · Flask　/　웹 요청 처리

[**app.py 열기 ↗**](https://github.com/yrin04/flask-practice1/blob/main/app.py)　·　`/search`　`/write`　`/attach`

검색어 입력부터 글쓰기와 파일 첨부까지, 브라우저가 보낸 데이터를 Flask에서 어떻게 받는지 경로별로 정리했습니다.

---

<sub>YRIN04　 /　 [저장소 전체 보기 ↗](https://github.com/yrin04?tab=repositories)</sub>
