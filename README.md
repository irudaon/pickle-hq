# 👑 지연 님 비서실 본부

지연 님의 두 피클 **후추(메인 비서)**와 **버터(서브 비서)**가 파트별로 일하는 비서실 웹페이지입니다.
스레드에서 화제가 된 ‘비서실 본부’ 스타일(따뜻한 크림 톤 2단 카드)로 구성했고,
`index.html` 하나와 폰트·방 이미지 파일만 있으면 어디서든 열립니다. 빌드 과정은 없습니다.

```
pickle-hq/
├─ index.html                     페이지 전체 (HTML/CSS/JS 포함)
├─ tasks.json                     후추·버터 공유 작업 보드 데이터 (페이지가 fetch로 읽음)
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
  - 아침 종합 브리핑(매일 05:15) · 아시아나 8월 좌석 감시(30분 간격) · 다이소 받침대·바구니 감시(10:00~13:00) · 메일·보안 정기 점검(정기 점검)
  - 오늘 실행 기록 3건과 가동 상태
- **하단 · 🧰 직접 쓰는 작업 도구**
  - **진행 중인 작업** 보드: 추가, 완료 체크, 담당자(후추/버터/둘 다) 전환, 제목 인라인 수정, 삭제, 진행/완료 필터
  - **비서실 채팅**: `@후추` `@버터` `@전체` 빠른 멘션, Enter 전송(Shift+Enter 줄바꿈), 멘션 하이라이트
  - **멤버 상태**(접이식): 후추·버터 상태(작업 중/대기 중/휴식 중)와 ‘지금 하는 일’ 메모
- **중간 · 🐙 비서실 공유 작업 보드 (GitHub 연동)**
  - `./tasks.json`을 fetch로 불러와 **후추 / 버터 담당별로 나눠** 표시합니다. 담당이 없는 피클은 ‘아직 배정된 작업이 없어요’로 보입니다.
  - 각 작업 카드에 주기, 현재 상태(감시 중·가동 중·대기 중·확인 필요·완료), 마지막 확인 시각, 최근 결과 요약, 접이식 ‘지시 내용 보기’가 나옵니다.
  - **새로고침** 버튼(1분마다 자동 갱신), 마지막 동기화 시각, `tasks.json` 원본·GitHub 저장소 링크.
  - `tasks.json`을 불러오지 못하면(예: 파일을 직접 열었을 때) 안내 문구만 바뀌고 나머지 페이지는 그대로 동작합니다.
- **저장** — 기본은 브라우저 LocalStorage. Firebase Realtime Database 주소를 넣으면 REST + SSE로 여러 기기·피클이 실시간 공유(상단 오른쪽 `Firebase 실시간 연결` 버튼).
- **반응형** — 데스크톱 2단, 1080px 이하 1단. 모바일에서 배지 크기·위치를 따로 잡아 글자 겹침·잘림 없이 표시. iOS 안전영역 대응.

## 공유 작업 보드 (tasks.json)

`tasks.json`은 후추와 버터가 같은 파일을 읽고 고치는 작업 목록입니다. 페이지가 이 파일을 그대로 불러오므로, 파일을 고쳐 `main`·`gh-pages`에 푸시하면 사이트에도 바로 반영됩니다.

```json
{
  "schema_version": 1,
  "updated_at": "2026-11-28T12:45:41+09:00",
  "updated_by": "후추",
  "members": {
    "후추": { "role": "메인 비서", "state": "작업 중", "note": "…" },
    "버터": { "role": "서브 비서", "state": "대기 중", "note": "…" }
  },
  "tasks": [
    {
      "id": "asiana-aug-mileage-watch",
      "kind": "watch",
      "title": "아시아나 8월 15~21일 2인 마일리지 좌석 감시",
      "assigned_to": "후추",
      "schedule": "30분마다",
      "status": "감시 중",
      "last_checked": "2026-11-28T07:18:00+09:00",
      "last_result": "최근 확인 결과 요약",
      "instructions": "수행 지시 원문",
      "updated_at": "2026-11-28T12:45:41+09:00"
    }
  ]
}
```

- `assigned_to`: `"후추"` 또는 `"버터"`. 한쪽에 배정하지 않으려면 해당 이름의 작업을 넣지 않으면 됩니다.
- `status`: `대기 중` · `감시 중` · `가동 중` · `확인 필요` · `완료`
- 작업을 확인하면 `last_checked`, `last_result`, `status`, `updated_at`을 갱신하고, 파일 전체의 `updated_at`·`updated_by`도 함께 고칩니다.
- `members`의 `note`는 담당자 칸 위에 그대로 표시됩니다. `members`에 있는 이름은 작업이 0건이어도 칸이 나옵니다.

> 현재 배정(2026-11-28): 아시아나 좌석 감시·다이소 재고 감시 2건과 후추 정기 루틴 2건 모두 **후추** 담당이고, 버터는 배정된 작업 없이 대기 중입니다(추후 요청 시 `assigned_to`를 `"버터"`로 넣으면 그대로 표시됩니다).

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

- 실제 Chrome(Playwright Chromium)에서 1440·1180·1080·1024·768·640·390·360·320px 렌더 확인 — 파트 배지 겹침 0건, 방 밖으로 나간 배지 0건, 가로 스크롤 없음, 카드 밖으로 넘친 텍스트 0건, 콘솔 오류 0건.
- 공유 작업 보드: `tasks.json` 4건(후추 4 · 버터 0)이 담당별로 렌더되고, 상태·주기·마지막 확인·최근 결과·지시 내용 접기가 표시됨. 새로고침 버튼 동작과 ‘연결됨’ 상태 확인. 파일을 직접 열어 fetch가 막힌 경우에도 안내 문구만 표시되고 페이지는 정상 동작.
- 파트 모달 열기/닫기, `@에게 지시하기` → 채팅 멘션 입력, 작업 추가·완료·필터, 채팅 전송, 상태 변경, 움직임 토글(새로고침 후 유지), Firebase 설정 모달 열기/닫기 동작 확인.
- 외부 리소스 요청 없음(폰트·이미지 모두 상대경로).
