## Pre_3월 1주차

### 260305 학습 내용 정리
- 작성자: C104 김민상
- 학습 내용: 와이어 프레임 화면 설계.

---

## 📱 화면 설계 (Wire Frame)

앱 이름: **돈땃쥐**

---

### 1. 홈 (기본) — 계좌 생성/조회

보유 계좌 잔액, 가상 금고(Vault) 현황, 퀵 메뉴(결제내역/소비플랜/대시보드/가상금고), 최근 결제 내역 목록

![Account](./wireframe/Account.png)

---

### 2. 홈 (파산 D-Day) — 소비 플랜 생성

파산 예정일 D-Day 카운트(빨간색), 홈 화면 상단 노출

![Account-1](./wireframe/Account-1.png)

---

### 3. 홈 (월급날 D-Day) — 소비 플랜 생성

다음 월급날까지 D-Day 카운트, 홈 화면 상단 노출

![Account-2](./wireframe/Account-2.png)

---

### 4. 계좌 인증 step1 — 1원 계좌 인증

타행 은행 선택 드롭다운, 계좌번호 입력 필드, 숫자 키패드

![Send 1 won](./wireframe/Send%201%20won.png)

---

### 5. 계좌 인증 step2 — 1원 계좌 인증

1원 입금 후 입금자명 3자리 난수 입력, Redis TTL 기반 인증 타이머

![Send 1 won-1](./wireframe/Send%201%20won-1.png)

---

### 6. 거래 송금 — 거래 내역 조회

송금 금액 입력, 결제 수단 선택, 빠른 금액 버튼(1만/10만/100만), 즉시 이체

![Deal](./wireframe/Deal.png)

---

### 7. 소비 분석 (월간) — 거래 내역 분석

월별 카테고리 파이차트(식비/교통/문화여가 등 AI 태그), 지출 내역 상세 리스트

![Month Analytics](./wireframe/Month%20Analytics.png)

---

### 8. 소비 분석 (연간) — 거래 내역 분석

연간 수입/지출 막대그래프, 지출 TOP 카테고리 AI 멘트, 월간 리포트 카드 목록

![Month Total Analytics](./wireframe/Month%20Total%20Analytics.png)

---