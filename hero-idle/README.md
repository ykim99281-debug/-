# 용사 키우기 (개발용 작업 폴더)

운영 중인 게임은 새 저장소 **ykim99281-debug/hero-idle** (`main`) 이 기준이에요.
이 폴더는 같은 게임 파일(`hero-idle.html` = 새 저장소의 `index.html`)과 Firebase 규칙을 모아 둔 곳이에요.

## 파일
- `hero-idle.html` — 게임 전체 (한 파일)
- `firebase/firebase-database-rules-full.json` — **Firebase에 게시하는 전체 규칙** (뇌절RPG·왕국·애니 규칙 + 용사 키우기 노드). 규칙 탭에 통째로 붙여넣고 게시해요.

## 용사 키우기가 쓰는 Firebase 노드
| 노드 | 내용 | 읽기 | 쓰기 |
|---|---|---|---|
| `heroIdle/<uid>` | 저장 데이터 | 본인·관리자 | 본인(정지·점검 아님)·관리자 |
| `heroIdlePub/<uid>` | 관리자 패널용 요약 | 관리자 | 본인·관리자 |
| `heroIdleBans/<uid>` | 정지·삭제 기록 | 본인·관리자 | 관리자 |
| `heroIdleEvent`, `heroIdleConfig` | 이벤트, 점검·공지·시즌·채팅 잠금 | 로그인한 모두 | 관리자 |
| `heroIdleRank/<uid>` | 대련 랭킹 | 로그인한 모두 | 본인·관리자 |
| `heroIdleQueue/<uid>`, `heroIdleMatch/<uid>`, `heroIdleRooms/<방>` | 매칭·대련방 | 로그인한 모두(Match는 본인) | 본인·방장 |
| `heroIdleChat/<글>` | 채팅 (최근 3일) | 로그인한 모두 | 본인 글만 (금지·정지·점검·잠금 때 불가), 관리자 삭제 |
| `heroIdleMutes/<uid>` | 채팅 금지 | 본인·관리자 | 관리자 |
| `heroIdleReports/<id>` | 채팅 신고 | 관리자 | 신고자 본인(작성), 관리자(삭제) |
| `heroIdleGifts/<uid>/<id>` | 운영자 선물 | 본인·관리자 | 관리자(작성), 본인(받고 삭제) |

관리자 확인은 `brainRpgAdmins/<uid>`(뇌절RPG와 공용). 최고관리자는 로그인 시 자기 자신을 `"super"`로 등록해요.

## 규칙 게시 방법
1. Firebase 콘솔 → Realtime Database → 규칙 (현재 규칙은 먼저 복사해 백업)
2. `firebase/firebase-database-rules-full.json` 전체를 붙여넣고 **게시**
3. 게임의 `🛠️ 관리자 패널 → ⚙️ 서버 → 서버 진단`으로 확인

> 주의: 부분 규칙 파일(예전 `merged`)은 다른 게임 규칙을 지워 버려서 삭제했어요. 항상 이 전체본만 게시하세요.
