# 🔮 마녀의 물약 상점 (tiny-potion-shop)

마녀가 되어 60초 안에 손님의 주문을 최대한 많이 완성하는 **포션 제조 타이쿤 게임**입니다.
별도의 빌드/설치 없이 **`potion-crafter.html` 파일 하나**로 동작하며, 웹 브라우저에서 바로 실행됩니다.

> 버전 1.2 · 최종 업데이트 2026-07-29
> 🌐 라이브: **https://tiny-potion-shop.web.app** (Firebase Hosting 배포, 온라인 랭킹 동작)
> 📄 브라우저로 보는 문서 페이지: **`docs.html`** (이 README와 동일 내용, 게임 테마로 스타일링)

---

## ▶️ 실행 방법

1. `potion-crafter.html` 파일을 더블클릭하거나 브라우저로 열기
2. 닉네임을 입력하고 **조제 시작** 클릭
3. 끝! (인터넷 연결 시 귀여운 한글 폰트가 적용됩니다 — Google Fonts)

모바일 브라우저에서도 그대로 플레이 가능합니다.

---

## 🎮 게임 방법

- 중앙 **주문서**에 재료가 순서대로 표시됩니다. (예: `빛나는 눈알 ➜ 빨간 장미 잎`)
- 하단 **재료 버튼**을 주문서 **순서대로** 눌러 솥에 넣습니다.
- 순서를 모두 맞추면 물약 완성 → 점수 + 콤보 상승, 연기 효과.
- **키보드 숫자키 `1`~`N`** 으로도 재료를 넣을 수 있습니다.

### 점수 & 페널티

| 상황 | 효과 |
|---|---|
| 물약 완성 | `재료 수 × 100 + 콤보 × 10` 점 |
| 콤보 5 달성마다 | 마녀 환호 + **보너스 200점** |
| 까다로운 손님 완성 | **보너스 150점** |
| 순서 오답 | **−200점**, 콤보 초기화, 1초 조작 잠금, 펑💥 |
| 시간 초과(까다로운 손님) | **−100점**, 콤보 초기화 |
| **점수가 음수** | 즉시 **‘파산 💸’ 게임오버** |
| 60초 종료 | 게임오버 + 등급 코멘트 |

### 난이도 (시간이 갈수록 상승)

- **레시피 길이**: 2단계 → 최대 5단계 (18초마다 +1)
- **까다로운 손님 확률**: 0% → 최대 75%
- **개별 제한시간**: 재료 1개당 2.2초 → 1.1초로 단축
- **재료 종류**: 4종으로 시작해 **15초마다 1종 해금** (최대 6종)
  - 시작: 🌹 빨간 장미 잎 · 🍄 빨간 버섯 · 🦇 박쥐 날개 · 👁️ 빛나는 눈알
  - 15초: 🐸 청개구리 다리 · 30초: 💎 마녀의 수정

---

## 🏆 리더보드 (명예의 전당 TOP 5)

- 게임오버 시 **닉네임 + 점수가 브라우저 `localStorage`에 자동 저장**됩니다.
- 게임오버 화면에 상위 5명을 순위·닉네임·점수로 표시합니다. (1~3위 금·은·동)
- **다시 시작**으로 이어서 플레이하면 랭킹에 새 항목이 생기지 않고
  **기존 항목의 점수만 갱신**됩니다. (자신의 최고 점수 유지)
- **시작 화면**에서 이미 존재하는 닉네임(중복 아이디)으로 새로 시작하면
  **별도 항목으로 새로 등록**됩니다.

> ⚠️ Firebase를 설정하지 않으면 리더보드는 브라우저 `localStorage` 기반이라
> **기기·브라우저마다 따로** 저장되는 로컬 랭킹으로 동작합니다.
> 아래 **Firebase 연동**을 설정하면 여러 기기가 공유하는 **온라인 랭킹**으로 전환됩니다.

---

## 🔥 온라인 랭킹 (Firebase Firestore, 선택)

프론트엔드에서 CDN만으로 바로 붙는 방식이라 별도 백엔드 서버가 필요 없습니다.
**설정하지 않으면 자동으로 로컬(localStorage) 랭킹으로 동작**하므로, 원할 때만 켜면 됩니다.

### 설정 방법

1. [Firebase 콘솔](https://console.firebase.google.com)에서 프로젝트 생성
2. **빌드 › Firestore Database › 데이터베이스 만들기** → 위치 선택 → **테스트 모드로 시작**
3. **프로젝트 설정(⚙️) › 일반 › 내 앱**에서 `</>` **웹 앱 추가**
4. 표시되는 `firebaseConfig` 값을 복사
5. `potion-crafter.html` 상단의 **`<script type="module">` 안 `firebaseConfig` 빈 칸**에 붙여넣기

```js
const firebaseConfig = {
  apiKey:            "AIzaSy...",              // ← 붙여넣기
  authDomain:        "my-potion-game.firebaseapp.com",
  projectId:         "my-potion-game",
  storageBucket:     "my-potion-game.appspot.com",
  messagingSenderId: "1234567890",
  appId:             "1:1234567890:web:abcdef",
};
```

6. 저장 후 브라우저 새로고침 → 게임오버 시 **🌐 온라인 랭킹**으로 표시되면 성공
   (콘솔에 `[Potion] Firebase 온라인 랭킹이 연결되었습니다.` 로그가 찍힙니다)

### 저장 구조

- 컬렉션: **`leaderboard`**, 문서 필드: `{ name, score, createdAt/updatedAt }`
- **다시 시작** → 같은 문서의 `score`만 갱신(최고점 유지), **시작 화면 새 시작** → 새 문서 등록
  (로컬 랭킹과 동일한 규칙)

### 보안 규칙 (공개 배포 시 권장)

테스트 모드는 30일 후 잠깁니다. 공개한다면 `leaderboard`만 열고 값 검증을 거는 규칙을 권장합니다:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /leaderboard/{doc} {
      allow read: if true;
      allow create, update: if
        request.resource.data.name is string &&
        request.resource.data.name.size() <= 10 &&
        request.resource.data.score is int &&
        request.resource.data.score >= -100000 &&
        request.resource.data.score <= 1000000;
      allow delete: if false;
    }
  }
}
```

> 참고: 클라이언트 전용 랭킹이라 점수 위·변조를 100% 막을 수는 없습니다.
> 엄격한 검증이 필요하면 Cloud Functions 등 서버 검증을 추가하세요.
> 로컬 파일(`file://`)에서도 Firestore는 동작하지만, 배포 시엔 Firebase Hosting 등 `https` 호스팅을 권장합니다.

---

## 🎨 디자인

- 컨셉: **‘물약 상점의 밤’** — 딥 퍼플/네이비 배경 + 촛불 앰버 글로우, 솥에서 피어오르는 보라 연기.
- 폰트: `Jua`(제목/버튼), `Gaegu`(손글씨 강조), `Gowun Dodum`(본문).
- 아기자기하고 신비로운 다락방 느낌, 떠다니는 먼지 입자와 미세 애니메이션.
- 접근성: 키보드 조작, `prefers-reduced-motion` 존중.

### 모바일 대응 (반응형)
- **≤560px 폭**에서 카드형 대신 **화면을 꽉 채우는 세로형 게임 레이아웃**으로 전환
  - 솥이 남는 세로 공간을 흡수해 위아래 빈 공간 없음
  - 재료 버튼을 **하단(엄지 영역)에 큼직하게** 고정 (터치 타깃 최소 56~66px)
- 다이나믹 뷰포트 높이(`100dvh`), 노치 대응 `safe-area` 패딩
- 더블탭 확대 방지·탭 지연 제거(`touch-action: manipulation`)
- 화면 폭·높이에 따라 솥/버튼/글자 크기 단계별 자동 조정(≤340px, ≤680px, ≤580px)
- iOS 홈화면 웹앱 메타 및 상태바 테마 색상
- 검증: iPhone SE·14, Galaxy S8, Pixel 7, 320px 구형폰에서 재료 4·6종 모두
  가로/세로 스크롤·요소 겹침 없음 확인

---

## 🧱 구조

단일 파일(`potion-crafter.html`) 안에 HTML / CSS / JS가 모두 포함되어 있습니다.

- **HTML**: HUD(시간·점수·콤보), 주문서, 솥, 재료 선반, 시작/게임오버 오버레이
- **CSS**: 디자인 토큰(`:root` 변수), 반응형 미디어 쿼리, 애니메이션
- **JS** (하나의 `<script>`):
  - 재료 풀/해금, 난이도 곡선, 레시피 생성
  - 입력 처리(클릭·키보드), 정답/오답 처리
  - 시각 효과(연기·파티클·환호), 메인 루프(`requestAnimationFrame`)
  - 리더보드 저장/갱신/렌더(`localStorage`)

---

## 📜 개발 진행 이력

1. 코어 게임 구현 — 60초 타이머, 주문 순서 맞추기, 콤보/환호, 펑 페널티, 게임오버·다시 시작
2. 난이도 강화 — 시간에 따른 연속 상승 + 재료 15초마다 1종 해금
3. 재료 최대 6종으로 제한
4. 오답 −200점 + 점수 음수 시 ‘파산’ 게임오버
5. 시간 초과 −100점 추가
6. 시작 화면 닉네임 입력 + 검증, localStorage 리더보드 TOP 5, 모바일 형식
7. 시작 화면 문구 정리
8. 헤드리스 브라우저로 전 기능 자동 검증 + 시작 화면 레이아웃 버그 수정
9. 랭킹 규칙 정교화 — 다시 시작은 점수 갱신, 시작 화면 중복 닉네임은 새 등록
10. Firebase(Firestore) 온라인 랭킹 연동(CDN) — 미설정 시 로컬 랭킹으로 자동 폴백
11. 반응형 모바일 개편 — ≤560px 전체화면 세로형 레이아웃 + 하단 큼직한 터치버튼,
    여러 폰 해상도에서 스크롤·겹침 없음 검증
12. 실제 Firebase 계정(`tiny-potion-shop`) 연동 — 저장/조회 실동작 검증
13. Firebase Hosting 배포(`tiny-potion-shop.web.app`) — 첫 배포 시 `.git` 노출 발견 → ignore 강화 후 재배포로 차단
14. Firestore 보안 규칙 배포·적용 — 테스트 모드 해제, `leaderboard`만 허용·형식 검증·삭제/타 컬렉션 차단
15. 재료 이름 변경(파란 버섯 → 빨간 버섯) 후 재배포

---

## 🛠️ 기술

- 순수 HTML/CSS/JavaScript (프레임워크·빌드 도구 없음)
- 저장소: 브라우저 `localStorage` (기본) · Firebase Firestore (설정 시 온라인 랭킹)
- 외부 의존성(모두 CDN, 선택적):
  - Google Fonts (Jua / Gaegu / Gowun Dodum) — 오프라인 시 시스템 폰트로 대체
  - Firebase SDK 10.x (`firebase-app` / `firebase-firestore`) — `firebaseConfig` 채웠을 때만 로드
