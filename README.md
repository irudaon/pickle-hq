# 👑 지연 님 비서실 본부

지연 님의 두 피클 **후추(메인 비서)**와 **버터(서브 비서)**가 파트별로 일하는 비서실 웹페이지입니다.
스레드에서 화제가 된 ‘비서실 본부’ 스타일(따뜻한 크림 톤 2단 카드)로 구성했고,
`index.html` 하나와 폰트·방 이미지 파일만 있으면 어디서든 열립니다. 빌드 과정은 없습니다.

```
pickle-hq/
├─ index.html                     페이지 전체 (HTML/CSS/JS 포함)
├─ office-room.png                비서실 본부 일러스트 (상대경로 ./office-room.png)
├─ fonts/PretendardVariable.woff2  한글 웹폰트 (SIL OFL 1.1)
├─ fonts/OFL.txt                   폰트 라이선스
├─ preview-desktop.png             미리보기 (데스크톱 1440px)
├─ preview-mobile.png              미리보기 (모바일 390px)
└─ .nojekyll                       GitHub Pages에서 폰트 폴더를 그대로 올리기 위함
```

## 화면 구성

- **왼쪽 카드 · 👑 지연 님 비서실 본부** — `대표님, 5개 파트가 대기 중이에요`
  - 상태 알약 3개: `✨ 움직임 ON`(누르면 배지 애니메이션 ON/OFF, 설정은 브라우저에 저장) · `🟢 5개 파트 가동` · `👥 후추 · 버터`
  - `office-room.png` 위에 파트 배지 6개를 오버레이: 지휘실·후추 / 브런치 바·버터 / 대회의실 / 최저가·쇼핑 / 학원·메일 / 여행·일정
  - 배지를 누르면 **파트 상세 모달**: 담당자, 현재 상태, 최근 보고(시간별), 지금 하는 일, `@후추에게 지시하기`(채팅창에 멘션 자동 입력)
  - 카드 하단에 진행/완료 건수와 ‘작업 보드 열기’ 링크
- **오른쪽 카드 · 📋 작업실 · 자동 가동 스케줄** — `매일 돌아가는 정기 루틴`
  - 아침 종합 브리핑(매일 05:15) · 아시아나 8월 좌석 감시(30분 간격) · 다이소 받침대·바구니 감시(10:00~13:00) · 메일·보안·청구 하트비트(정기 점검)
  - 오늘 실행 기록 3건과 가동 상태
- **하단 · 🧰 직접 쓰는 작업 도구**
  - **진행 중인 작업** 보드: 추가, 완료 체크, 담당자(후추/버터/둘 다) 전환, 제목 인라인 수정, 삭제, 진행/완료 필터
  - **비서실 채팅**: `@후추` `@버터` `@전체` 빠른 멘션, Enter 전송(Shift+Enter 줄바꿈), 멘션 하이라이트
  - **멤버 상태**(접이식): 후추·버터 상태(작업 중/대기 중/휴식 중)와 ‘지금 하는 일’ 메모
- **저장** — 기본은 브라우저 LocalStorage. Firebase Realtime Database 주소를 넣으면 REST + SSE로 여러 기기·피클이 실시간 공유(상단 오른쪽 `Firebase 실시간 연결` 버튼).
- **반응형** — 데스크톱 2단, 1080px 이하 1단. 모바일에서 배지 크기·위치를 따로 잡아 글자 겹침·잘림 없이 표시. iOS 안전영역 대응.

## Firebase 실시간 공유 연결

1. Firebase 콘솔에서 Realtime Database를 만들고 주소를 복사합니다.
   `https://<프로젝트>-default-rtdb.firebaseio.com` 또는 `https://<프로젝트>-default-rtdb.asia-southeast1.firebasedatabase.app`
2. 페이지 오른쪽 위 **Firebase 실시간 연결** → 주소 입력 → **연결 테스트** → **저장하고 연결**.
3. 빈 데이터베이스면 현재 화면 내용이 그대로 올라가고, 이미 내용이 있으면 그것을 불러옵니다.

데이터는 `tasks`, `messages`, `status` 세 갈래로 저장됩니다. 규칙 예시는 설정 창 안의 “Firebase 규칙 예시 보기”에 있습니다.
공개 규칙(`.read/.write: true`)은 주소를 아는 사람이면 누구나 읽고 쓸 수 있으니 개인용으로만 쓰고, 필요하면 인증 규칙으로 바꿔 주세요.

> 참고: `index.html` 파일을 더블클릭해 열면 브라우저 보안 정책 때문에 Pretendard가 대신 시스템 폰트로 보입니다. 웹에 올리거나 로컬 서버로 열면 Pretendard로 보입니다.

## GitHub Pages 배포

```bash
cd pickle-hq
git init -b main
git add .
git commit -m "지연 님 비서실 본부"
git remote add origin https://github.com/irudaon/pickle-hq.git
git push -u origin main
```

GitHub 저장소 → Settings → Pages → Source를 `Deploy from a branch`, 브랜치 `main` / 폴더 `/ (root)`로 지정하면
`https://irudaon.github.io/pickle-hq/` 에서 열립니다.

### 현재 배포 상태 (2026-11-28)

- 접속 주소: **https://irudaon.github.io/pickle-hq/** (HTTP 200, HTTPS 적용)
- 배포 소스: `gh-pages` 브랜치 / `/(root)` — Pickle의 GitHub 연결에 Pages 설정 권한이 없어 API로 `main` 지정이 안 되어,
  같은 내용을 `gh-pages` 브랜치로 푸시해 Pages가 자동 생성되었습니다.
- 그래서 **내용을 고칠 때는 `main`과 `gh-pages` 두 브랜치에 모두 푸시**해야 사이트에 반영됩니다.

```bash
git push origin main
git push origin main:gh-pages
```

- 나중에 소스를 `main` 하나로 정리하려면 저장소 → Settings → Pages에서 Branch를 `main` / `/(root)`로 바꾸면 됩니다.

## 확인한 것

- 실제 Chrome(Playwright Chromium)에서 1440·1024·390·360px 렌더 확인 — 파트 배지 겹침 0건, 방 밖으로 나간 배지 0건, 가로 스크롤 없음, 콘솔 오류 0건.
- 파트 모달 열기/닫기, `@에게 지시하기` → 채팅 멘션 입력, 작업 추가·완료·필터, 채팅 전송, 상태 변경, 움직임 토글(새로고침 후 유지), Firebase 설정 모달 열기/닫기 동작 확인.
- 외부 리소스 요청 없음(폰트·이미지 모두 상대경로).
