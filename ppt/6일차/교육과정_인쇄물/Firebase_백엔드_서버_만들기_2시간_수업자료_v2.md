# 🔥 Firebase로 백엔드 서버 만들기 — 2시간 수업자료 v2

> **한 문장**: Firebase를 처음 보는 중학생이 **"왜 Firebase인가 → DB를 어떻게 설계하나 → 내 규칙(커스텀 코드)을 어디에 어떻게 쓰나"** 를 이해하고, 회원이 질문하면 Claude가 답하고 **내 질문함에만** 저장되는 서버를 직접 만든다.
>
> **대상**: 중학생 · Firebase · 서버를 **전혀 모르는** 학생 · **시간**: 120분 (쉬는 시간 5분 포함)
> **개발 방식**: Firebase **에뮬레이터(localhost)** 위에서 AI와 함께 만드는 **바이브 코딩** — 설치부터 실행 · 시험 · 배포까지 §5에 모두 담았다.
> **기준일**: 2026-11-21 · 본문 코드(커스텀 ① 하루 한도 · ② 👍 포함)는 Firebase 에뮬레이터에서 처음부터 끝까지 돌려 확인했다. 동시에 질문 10개를 보내면 **정확히 5개만** 통과하는 것까지 확인했다.

### v1에서 무엇이 바뀌었나

| 바뀐 곳 | v1 | v2 |
|---|---|---|
| 왜 Firebase? | 없음 | **§3 새로 씀** — 기존 서버와 비교 · 장단점 · 틴스파크가 Django에서 Firebase로 온 길 |
| DB 설계 | 트리 그림 1장 | **§4 크게 늘림** — 엑셀 vs 서랍장 · 설계 순서도 6단계 · 좋은/나쁜 설계 · 설계 규칙 8가지 · 활동지 |
| Firestore 저장법 | 방명록 예제만 | **§7 동작 카드 10장** (add · set · merge · update · get · 쿼리 · delete · batch · 트랜잭션 · increment) |
| 에뮬레이터 · 바이브 코딩 | 설치 표 · 명령 두 줄 | **§5 새로 씀 (기본만)** — 설치 · 실행 · localhost 개발 → 배포 · AI와 만드는 순환 6칸 · 프롬프트 카드 · AI용 규칙 파일(`CLAUDE.md`) · ⚠️ v1의 `npx firebase` 명령 오류 바로잡음 |
| 커스텀 코드 | Claude 연결만 | **§9 · §10 크게 늘림** — 함수 3종 · "창구 6칸 틀" · 순서도 · **커스텀 도전 2개(하루 한도 · 👍)** |
| 틴스파크 | 비교표 1개 | **§11 실제 구조 투어** — 구조도 · 폴더 · DB 트리 · 질문 하나가 지나가는 길 · 진짜 코드 |
| 그림 | 12장 | **25장 이상** — 개발 과정 · 단계도 · 구조도 · 순서도 · 시퀀스 |

---

## 목차

| # | 장 | 시간 | 핵심 |
|---|---|---|---|
| 0 | [한눈에 보기](#0-한눈에-보기) | — | 오늘의 지도 |
| 1 | [수업 전 준비 (교사)](#1-수업-전-준비-교사) | 수업 전날 | 설치 · 원칙 · 리허설 |
| 2 | [도입 — Firebase는 "공유 주방"](#2-도입--firebase는-공유-주방-8분) | 8분 | 프런트 · 백엔드 · Firebase 부품 4개 |
| 3 | [왜 Firebase? 기존 서버와 무엇이 다른가](#3-왜-firebase-기존-서버와-무엇이-다른가-10분) | 10분 | 비교 · 장단점 · 틴스파크 이야기 |
| 4 | [★ 개발 과정과 DB 설계](#4--개발-과정과-db-설계-15분) | 15분 | 설계 순서도 · 설계 규칙 8가지 |
| 5 | [★ 에뮬레이터로 바이브 코딩 — 설치 · 실행 · 개발 순환](#5--에뮬레이터로-바이브-코딩--설치--실행--개발-순환-6분) | 6분 | localhost 개발 → 배포 · AI와 만드는 법 |
| 6 | [1단계 — 서버 켜기](#6-1단계--서버-켜기-7분) | 7분 | `GET /health` |
| 7 | [2단계 — Firestore에 저장하기](#7-2단계--firestore에-저장하기-12분) | 12분 | 동작 카드 10장 |
| 8 | [3단계 — 회원 확인하기](#8-3단계--회원-확인하기-10분) | 10분 | 토큰 · 문지기 |
| — | ☕ 쉬는 시간 | 5분 | — |
| 9 | [★ 4단계 — 커스텀 코드: Claude 답 받고 저장](#9--4단계--커스텀-코드-claude-답-받고-저장-20분) | 20분 | 창구 6칸 틀 · 구조화된 출력 |
| 10 | [★ 5단계 — 내 질문함 · 보안 · 나만의 규칙](#10--5단계--내-질문함--보안--나만의-규칙-14분) | 14분 | 보안 시험 · 하루 한도(트랜잭션) |
| 11 | [틴스파크 실제 구조 투어](#11-틴스파크-실제-구조-투어-8분) | 8분 | 진짜 서비스는 어떻게? |
| 12 | [정리](#12-정리-5분) | 5분 | 지도 · 퀴즈 · 회고 |
| 부록 | [A 완성 코드](#부록-a--완성-코드) · [B 명령 카드](#부록-b--명령-카드) · [C 막혔을 때](#부록-c--막혔을-때) · [D 용어집](#부록-d--용어집) · [E 평가](#부록-e--평가-기준-교사용) · [F 시간이 모자랄 때](#부록-f--시간이-모자랄-때-교사용) · [H 처음부터 새 프로젝트](#부록-h--처음부터-새-firebase-프로젝트-만들기--배포) · [G 더 해 보기](#부록-g--더-해-보기-심화) | — | 교사 · 빠른 학생 |

---

## 0. 한눈에 보기

### 0.1 오늘 만드는 것 — 「질문함 서버」 구조도

```mermaid
flowchart LR
  S["🧑‍🎓 학생<br/>(curl · 앱)"] -->|"① 질문 + 회원 토큰"| API
  subgraph FB["🔥 Firebase (오늘은 내 컴퓨터 에뮬레이터)"]
    API["⚙️ Cloud Functions<br/>api 함수 = 우리가 짠 커스텀 코드"]
    AUTH["🔐 Authentication<br/>회원 명부 · 토큰 발급"]
    DB[("🗄 Firestore<br/>users/{uid}/questions")]
  end
  API -->|"② 이 토큰 진짜야?"| AUTH
  API -->|"③ 오늘 몇 개 물었지? (하루 한도)"| DB
  API -->|"④ 답해 줘 (JSON 양식)"| C["🤖 Claude API"]
  API -->|"⑤ 내 질문함에 저장"| DB
  API -->|"⑥ 답 돌려주기"| S
```

| 부품 | Firebase 이름 | 비유 | 오늘 하는 일 |
|---|---|---|---|
| ⚙️ 서버 | **Cloud Functions** | 우리 가게의 **요리사** | 주소마다 할 일을 **우리 코드로** 정한다 (= 커스텀 코드) |
| 🔐 회원 | **Authentication** | 건물 **출입증 발급소** | 가입 · 로그인 · 토큰 발급은 Firebase가, 서버는 **토큰만 검사** |
| 🗄 DB | **Cloud Firestore** | 칸칸이 나뉜 **서랍장** | 질문과 답을 **회원별 서랍**에 저장 |
| 🤖 AI | **Claude API** (Anthropic) | 외부 **전문 셰프** | 정해 준 **JSON 양식**으로 답 · 되묻기 · 키워드 |
| 🧪 연습장 | **에뮬레이터** | **연습용 주방** | 위 셋을 **내 컴퓨터 안에서** 똑같이 (돈 · 계정 · 개인정보 0) |

### 0.2 학습 목표

| 축 | 수업이 끝나면 학생이 말할 수 있는 것 | 확인 방법 |
|---|---|---|
| 🤔 왜 Firebase | "Firebase는 서버 컴퓨터 관리 없이 **회원 · DB · 서버 함수를 빌려 쓰는** 공유 주방이다" | 기존 서버와 다른 점 2가지를 말한다 |
| 🗄 DB 설계 ★ | "DB는 **화면에서 거꾸로** 설계하고, 주인이 있는 데이터는 `users/{uid}/…` 아래에 둔다" | 활동지 ②에 내 서비스 경로 트리를 그린다 |
| 💾 저장하기 | "Firestore는 **컬렉션 → 문서 → 칸**으로 저장하고, add · set · update · get으로 다룬다" | 에뮬레이터 화면에서 내 문서를 찾는다 |
| ⚙️ 커스텀 코드 ★ | "Firebase가 안 해 주는 **우리만의 규칙**은 Cloud Functions에 **6칸 틀**로 쓴다" | 하루 한도 코드를 6칸 틀로 설명한다 |
| 🔐 보안 | "서버는 **토큰**으로 누구인지 알고, **경로**로 내 것만 보여 준다" | 친구 토큰으로 내 질문을 열면 404인 이유를 말한다 |
| 🧭 개발 과정 | "만들기 전에 **API 표와 DB 그림**을 먼저 그린다" | 활동지 ① · ②가 채워져 있다 |
| 🧪 에뮬레이터 · 바이브 코딩 | "**localhost에서 만들고 시험하기를 반복**하고, 다 되면 배포한다. AI가 '됐다'고 해도 **내가 시험으로 확인**한다" | 개발 순환 6칸을 말한다 |

### 0.3 120분 시간표

```mermaid
gantt
  title 2시간 수업 흐름 (분)
  dateFormat  m
  axisFormat  %M분
  section 이해
  도입 · 공유 주방            :a1, 0, 8m
  왜 Firebase · 기존 서버     :a2, after a1, 10m
  ★ 개발 과정 · DB 설계       :a3, after a2, 15m
  ★ 에뮬레이터 · 바이브 코딩   :a4, after a3, 6m
  section 만들기
  1단계 서버 켜기             :b1, after a4, 7m
  2단계 Firestore 저장        :b2, after b1, 12m
  3단계 회원 확인             :b3, after b2, 10m
  쉬는 시간                   :crit, br, after b3, 5m
  ★ 4단계 커스텀 코드 · Claude :b4, after br, 20m
  ★ 5단계 보안 · 나만의 규칙   :b5, after b4, 14m
  section 넓히기
  틴스파크 구조 투어          :c1, after b5, 8m
  정리                        :c2, after c1, 5m
```

| 시간 | 활동 | 학생이 손에 쥐는 것 | 핵심 낱말 |
|---|---|---|---|
| 0:00~0:08 | 도입 — 공유 주방 | "프런트 · 백엔드 · Firebase 부품 4개"를 내 말로 | 클라이언트 · 서버 |
| 0:08~0:18 | 왜 Firebase? | 기존 서버 vs Firebase **비교표** | 서버리스 · 관리형 |
| 0:18~0:33 | ★ 개발 과정 · DB 설계 | **API 표 · DB 경로 트리** (활동지 ① ②) | 컬렉션 · 문서 · 경로 |
| 0:33~0:39 | ★ 에뮬레이터 · 바이브 코딩 | 에뮬레이터 켜기 · 화면 4000 · **개발 순환 6칸** | localhost · 배포 · 프롬프트 |
| 0:39~0:46 | 1단계 서버 켜기 | `{"ok":true}` | 함수 · 경로 |
| 0:46~0:58 | 2단계 Firestore 저장 | 에뮬레이터 화면에 내 문서 | add · get · 쿼리 |
| 0:58~1:08 | 3단계 회원 확인 | 토큰 · 401 · 내 닉네임 | 인증 · 미들웨어 |
| 1:08~1:13 | ☕ 쉬는 시간 | | |
| 1:13~1:33 | ★ 4단계 커스텀 코드 | 답 · 되묻기 · 키워드 JSON | 6칸 틀 · 스키마 |
| 1:33~1:47 | ★ 5단계 보안 · 나만의 규칙 | 친구 토큰 → 404 · 6번째 질문 → 429 | 권한 · 트랜잭션 |
| 1:47~1:55 | 틴스파크 투어 | "진짜 서비스도 뼈대가 같다" | 배포 · 운영 |
| 1:55~2:00 | 정리 | 출구 퀴즈 · 회고 3줄 | |

### 0.4 단계도 — 한 단계 = 기능 하나 + 시험 하나

> 한 번에 다 만들지 않는다. 앞 단계가 돌아가야 다음 단계로 간다. 계단처럼 쌓는다.

```mermaid
flowchart LR
  L0["0단계<br/>📝 설계<br/>API 표 · DB 트리"] --> L1["1단계<br/>🟢 서버가 살아 있다"]
  L1 --> L2["2단계<br/>🗄 저장하고 꺼낸다"]
  L2 --> L3["3단계<br/>🔐 누가 보냈는지 안다"]
  L3 --> L4["4단계<br/>🤖 AI 답을 양식대로 저장"]
  L4 --> L5["5단계<br/>📦 내 것만 보인다"]
  L5 --> L6["커스텀<br/>⭐ 나만의 규칙<br/>하루 한도 · 👍"]
  L0 -. "시험: 짝과 표 맞춰 보기" .-> T0(("✓"))
  L1 -. "시험: curl /health" .-> T1(("✓"))
  L2 -. "시험: 에뮬레이터 화면" .-> T2(("✓"))
  L3 -. "시험: 토큰 없이 → 401" .-> T3(("✓"))
  L4 -. "시험: JSON 칸 3개" .-> T4(("✓"))
  L5 -. "시험: 친구 토큰 → 404" .-> T5(("✓"))
  L6 -. "시험: 6번째 → 429" .-> T6(("✓"))
```

---

## 1. 수업 전 준비 (교사)

### 1.1 컴퓨터마다 설치 (수업 전날까지)

| 프로그램 | 버전 | 확인 명령 | 왜 필요한가 |
|---|---|---|---|
| Node.js | 22 | `node -v` → `v22.x` | 서버 코드를 돌린다 |
| Java | 21 이상 | `java -version` | Firestore 에뮬레이터가 Java로 돈다 |
| Firebase CLI | 최신 | `npx -y firebase-tools --version` | 에뮬레이터를 켠다 (설치 없이 `npx`로 — §5.2) |
| VS Code | 최신 | — | 코드 편집 |
| 터미널 | macOS: 터미널 · Windows: **Git Bash** | `curl --version` | 서버에 요청을 보낸다 (명령은 bash 문법) |

> 💡 설치가 어려운 교실은 **시작 꾸러미 폴더**(§1.3)를 USB · 공유 폴더로 나눠 주고 `npm install`까지 해 둔다. 인터넷이 막혀 있으면 `node_modules`까지 통째로 복사한다.

### 1.2 계정 · 비용 · 개인정보 원칙

| 항목 | 이 수업의 원칙 | 이유 |
|---|---|---|
| Firebase 계정 | **필요 없음** — 프로젝트 이름이 `demo-`로 시작하면 에뮬레이터는 진짜 Firebase에 연결하지 않는다 | 학생 계정 0개 · 결제 0원 |
| 회원 이메일 | `minji@test.com` 같은 **가짜 이메일**만 | 만 14세 미만 개인정보를 받지 않는다 |
| 저장 데이터 | 에뮬레이터를 끄면 **사라진다** | 연습 데이터가 남지 않는다 |
| Claude API 키 | **교사 명의** · 반 전용 키 · **월 사용 한도** · 수업 뒤 삭제 | 키가 새도 피해가 한도 안에서 멈춘다 |
| 키가 없을 때 | 서버가 **연습 답**(`source: "practice"`)을 돌려준다 | 키 문제로 수업이 멈추지 않게 |

| 키 나누는 방법 | 학생 컴퓨터 | 장점 | 주의 |
|---|---|---|---|
| ① 키 없이 (연습 답) | 키 없음 | 가장 안전 · 비용 0 | 진짜 답은 교사 화면 시연으로 |
| ② 교사 컴퓨터만 진짜 키 | 키 없음 | 안전 · 진짜 답을 함께 본다 | 4단계를 교사 화면 중심으로 |
| ③ 반 전용 키를 `functions/.secret.local`에 | 한도 걸린 반 키 | 학생마다 진짜 답 | 수업 직후 키 삭제 · 키를 화면에 띄우지 않기 |

> **비용 감 (추정)**: `claude-opus-5-5` · effort `low` · 짧은 답이면 질문 1개에 대략 1센트 안팎. 25명 × 하루 한도 5개 = 125번이면 몇 달러 이하. 정확한 값은 Claude Console 사용량 화면에서 본다. **커스텀 ① 하루 한도**가 바로 이 비용을 지키는 코드다.

### 1.3 시작 꾸러미 폴더

> 이 문서 옆 **[askbox_실습꾸러미/](askbox_실습꾸러미/)** 폴더가 그대로 시작 꾸러미다.

```
askbox_실습꾸러미/              ← 오늘의 프로젝트 폴더
├─ firebase.json             에뮬레이터 설정 (포트 4000 · 5001 · 8080 · 9099)
├─ .firebaserc               프로젝트 이름: demo-askbox
├─ firestore.rules           DB 문을 전부 잠그는 규칙 (§10.3)
├─ CLAUDE.md                 ★ AI(바이브 코딩)에게 주는 프로젝트 규칙 (§5.5)
├─ functions/
│  ├─ package.json           쓰는 도구 4개 (firebase-functions · firebase-admin · express · @anthropic-ai/sdk)
│  ├─ index.js               ★ 학생이 채우는 파일 (처음엔 안내 주석만)
│  └─ .secret.local          (선택) Claude 키 — 교사만, Git에 올리지 않음
└─ 완성본/index.js            다섯 단계 + 커스텀 ①② 완성 코드 (약 200줄)
```

### 1.4 수업 전날 리허설 체크

| ✓ | 확인 | 명령 / 방법 | 기대 결과 |
|---|---|---|---|
| ☐ | 설치 | `cd askbox_실습꾸러미/functions && npm install` | 오류 없이 끝남 |
| ☐ | 에뮬레이터 | `cd .. && npx -y firebase-tools emulators:start` | `All emulators ready!` |
| ☐ | 화면 | 브라우저 `http://127.0.0.1:4000` | Authentication · Firestore · Functions 칸 |
| ☐ | 완성 코드 | `완성본/index.js` → `functions/index.js` 복사 후 부록 B 명령 차례로 | 부록 B 기대 결과와 같음 |
| ☐ | 하루 한도 | 부록 B의 "6번 질문" 명령 | 다섯 번 `201`, 여섯 번째 `429` |
| ☐ | 포트 | 5001 · 8080 · 9099 · 4000이 비어 있는지 | 겹치면 `firebase.json` 포트 변경 |
| ☐ | 키 | (방법 ②③) 교사 컴퓨터에서 4단계 질문 | `"source":"claude"` |

---

## 2. 도입 — Firebase는 "공유 주방" (8분)

### 2.1 질문 던지기 (2분)

> "앱에 질문을 쓰고 **보내기**를 누르면, 그 글은 어디로 갈까? 내일 다른 폰으로 로그인해도 내 질문이 보이는 건 왜일까?"

학생 답을 칠판에 모아 세 묶음으로 정리한다 → **저장하는 곳**(DB) · **나인지 확인하는 곳**(회원) · **답을 만드는 곳**(서버).

### 2.2 식당 비유 — 홀과 주방 (3분)

```mermaid
flowchart LR
  subgraph HALL["🍽 홀 = 프런트엔드 (눈에 보이는 곳)"]
    G["손님<br/>= 앱 · 브라우저 · curl"]
  end
  subgraph KITCHEN["👨‍🍳 주방 = 백엔드 (눈에 안 보이는 곳)"]
    W["주문 창구<br/>= API 주소"]
    D["문지기<br/>= 회원 확인"]
    F["냉장 서랍장<br/>= DB"]
    CH["외부 셰프<br/>= Claude"]
  end
  G -->|"주문서 (JSON)"| W
  W --> D
  D -->|"회원 확인됨"| F
  W -->|"특별 요리 부탁"| CH
  W -->|"요리 (JSON + 상태 코드)"| G
```

| 식당 | 서버 세계 | 한 줄 설명 |
|---|---|---|
| 손님 | 클라이언트 (앱 · 브라우저 · `curl`) | 요청을 보내는 쪽 |
| 주문서 | 요청 (Request) · JSON | 원하는 것을 정해진 모양으로 적는다 |
| 주문 창구 | API (주소 + 메서드) | 창구마다 받는 주문이 정해져 있다 |
| 손목밴드 | 토큰 (ID Token) | "이 사람은 회원 민지"라는 증명 |
| 냉장 서랍 | DB 컬렉션 · 문서 | 손님마다 서랍이 따로 |
| 요리 | 응답 (Response) | 200 성공 · 401 회원 아님 · 404 없음 |

### 2.3 그럼 Firebase는? — "공유 주방" (3분)

> 식당을 차리려면 원래 **건물 · 전기 · 가스 · 냉장고 · 출입 관리 · 청소**를 다 직접 해야 한다.
> **공유 주방(Firebase)** 에 들어가면 그건 건물이 다 해 주고, 우리는 **요리(우리만의 규칙)만** 하면 된다.

```mermaid
flowchart TB
  subgraph BUILDING["🏢 공유 주방 건물 = Firebase 가 해 주는 것"]
    direction LR
    A1["🔐 출입증 발급소<br/>Authentication"]
    A2["🗄 냉장 서랍장<br/>Firestore"]
    A3["🔌 전기 · 가스 · 자동 확장<br/>서버 컴퓨터 관리"]
    A4["🗝 금고<br/>Secret Manager"]
  end
  subgraph MINE["👩‍🍳 우리 가게 = 우리가 짜는 것 (커스텀 코드)"]
    B1["⚙️ Cloud Functions<br/>메뉴(API) · 규칙 · Claude 부르기 · 하루 한도"]
  end
  MINE -->|"빌려 쓴다"| BUILDING
```

| Firebase가 **해 주는** 것 | 우리가 **해야 하는** 것 |
|---|---|
| 서버 컴퓨터 켜 두기 · 고장 대비 · 사람 많아지면 늘리기 | 어떤 주소(API)를 열지 정하기 |
| 가입 · 로그인 · 비밀번호 안전 보관 · 토큰 발급 | 토큰을 검사하고 **누구의 서랍**을 열지 정하기 |
| 데이터 보관 · 백업 · 서울 데이터센터 | **어떤 모양으로** 저장할지 설계하기 (★ §4) |
| 비밀 키 금고 | Claude를 언제 · 어떻게 부를지, **하루 몇 번까지** 허락할지 (★ §9 · §10) |

> 💬 **오늘의 한 줄**: "Firebase는 **주방 설비**를 빌려주고, **요리법(규칙)** 은 우리가 쓴다. 요리법이 바로 **커스텀 코드**다."

---

## 3. 왜 Firebase? 기존 서버와 무엇이 다른가 (10분)

### 3.1 기존 방식으로 서버를 만들면 해야 하는 일 (3분)

> 틴스파크도 처음에는 **Django(파이썬)** 로 서버를 직접 만들었다 (`server/` 폴더). 그때 했던 일과 Firebase로 옮긴 뒤 하는 일을 나란히 본다.

```mermaid
flowchart TB
  subgraph OLD["🏗 기존 서버 (직접 짓기) — 할 일 9가지"]
    direction TB
    O1["① 서버 컴퓨터 빌리기<br/>(클라우드 가상 컴퓨터)"] --> O2["② 운영체제 · 파이썬 설치"]
    O2 --> O3["③ DB 설치 · 테이블 만들기<br/>(migrate)"]
    O3 --> O4["④ 회원가입 · 로그인 · 비밀번호<br/>암호화를 직접 구현"]
    O4 --> O5["⑤ API 코드 작성"]
    O5 --> O6["⑥ HTTPS 인증서 · 도메인"]
    O6 --> O7["⑦ 24시간 켜 두기 · 꺼지면 다시 켜기"]
    O7 --> O8["⑧ 사람이 늘면 컴퓨터 늘리기"]
    O8 --> O9["⑨ 백업 · 보안 업데이트"]
  end
  subgraph NEW["🔥 Firebase (빌려 쓰기) — 할 일 4가지"]
    direction TB
    N1["① 프로젝트 만들기 · 로그인 방법 켜기"] --> N2["② Firestore 만들기 (서울)"]
    N2 --> N3["③ ⚙️ 함수 코드 작성 = 커스텀 코드"]
    N3 --> N4["④ firebase deploy"]
  end
```

> 🔑 두 그림에서 **⑤ API 코드 작성**과 **③ 함수 코드 작성**은 같은 일이다. **우리가 진짜 고민해야 하는 일(규칙 · 설계)은 남고, 설비 관리는 사라진다.**

### 3.2 비교표 — 기존 서버 vs Firebase (3분)

| 비교 | 🏗 기존 서버 (예: Django + DB 서버) | 🔥 Firebase |
|---|---|---|
| 서버 컴퓨터 | 내가 빌리고 · 설치하고 · 관리 | **없음처럼** 느껴진다 (Google이 관리) — "서버리스" |
| 켜져 있는 시간 | 24시간 켜 둔다 (손님 없어도 요금) | **요청이 올 때만 깨어난다** |
| 사람이 갑자기 늘면 | 내가 컴퓨터를 더 붙인다 | **자동으로 늘어난다** (틴스파크는 최대 10대로 제한) |
| DB | 표(테이블) 모양 · SQL 문장 | **문서(JSON) 모양** · 서랍장처럼 경로로 찾는다 |
| 회원 기능 | 비밀번호 암호화 · 로그인 · 토큰을 직접 짠다 | **Authentication이 다 해 준다** (Google 로그인도 버튼 하나) |
| 비밀 키 | `.env` 파일을 서버에 직접 둔다 | **Secret Manager 금고** |
| 요금 | 컴퓨터 대여료 (매달 고정) | **쓴 만큼** (무료 구간 있음 · 배포엔 Blaze 요금제) |
| 연습 | 내 컴퓨터에 DB까지 설치 | **에뮬레이터** 한 줄 (`demo-` 프로젝트면 계정 · 돈 0) — §5 |
| 배포 | 서버 접속 → 코드 올리기 → 재시작 | `firebase deploy` 한 줄 |
| 우리가 짜는 코드 | 전부 | **규칙(커스텀 코드)만** |

### 3.3 그림으로 보는 가장 큰 차이 — "늘 켜진 가게" vs "부르면 오는 요리사"

```mermaid
flowchart LR
  subgraph A["🏗 기존 서버"]
    direction TB
    U1["요청"] --> PC["🖥 서버 컴퓨터 1대<br/>24시간 켜짐<br/>(손님 0명이어도 켜짐)"]
    PC --> DBA[("DB 서버")]
  end
  subgraph B["🔥 Cloud Functions"]
    direction TB
    U2["요청 1"] --> F1["⚙️ 함수 깨어남"]
    U3["요청 2"] --> F2["⚙️ 함수 하나 더"]
    U4["요청 없음"] -.-> Z["💤 잠듦 (요금 거의 0)"]
    F1 --> DBB[("Firestore")]
    F2 --> DBB
  end
```

### 3.4 Firebase가 **잘 못하는** 것 — 정직하게 (2분)

> 좋은 개발자는 장점만 보지 않는다. **"이 도구가 틀리는 조건"** 을 같이 안다.

| 약점 | 무슨 뜻? | 우리는 어떻게? |
|---|---|---|
| 복잡한 계산 · 검색이 약하다 | SQL처럼 "표 두 개를 이어 붙여 합계 내기"(JOIN)가 없다 | **읽을 모양대로 미리 저장**한다 → 그래서 §4 설계가 중요 |
| 읽은 횟수만큼 돈 | 문서 1장 읽을 때마다 센다 | 한 화면에 필요한 것은 **한 문서**에 · `limit(20)`으로 끊기 |
| 처음 깨어날 때 느릴 수 있다 | 잠든 함수가 깨어나는 데 1~2초 ("콜드 스타트") | 질문함엔 큰 문제 아님 |
| 한 회사에 묶인다 | 다른 곳으로 옮기려면 DB 코드를 고쳐야 한다 | DB 경로를 **한곳에 모아 두면** 옮기기 쉽다 (틴스파크 `paths`, §11.5) |
| 잘못 짜면 요금 폭탄 | 무한 반복 · 한도 없는 AI 호출 | **하루 한도**(커스텀 ①) · 최대 인스턴스 수 제한 |

### 3.5 틴스파크는 어떤 길을 거쳐 Firebase로 왔나 (1분)

```mermaid
flowchart LR
  V0["v0 · 브라우저만<br/>localStorage 에 저장<br/>⚠️ 키 · 기록이 기기에만"] --> V1["v1 · Django 서버<br/>Python · DRF · SQLite<br/>키는 서버로 옮김"]
  V1 --> V2["설계 검토<br/>PostgreSQL · Next 서버안<br/>(설계서 v1)"]
  V2 --> V3["v2 · 지금 🔥 Firebase<br/>Auth · Firestore · Functions<br/>서울 리전 배포"]
```

| 단계 | 무엇을 바꿨나 | 왜 (자료에서 읽히는 이유) |
|---|---|---|
| v0 → v1 | 브라우저 안 코칭 엔진을 **서버로** | "Claude API 키를 서버에만 두고, 기록 · 점수 · 리포트는 서버 DB가 원본이 된다" (`server/README.md`) |
| v1 → v2 | Django → **Firebase만으로** | 서버 컴퓨터 관리 없이 · Google 로그인 · 만 14세 미만 보호자 동의 메일 · 하루 한도 · 매일 자동 정리까지 **한 프로젝트 안에서** 해결 (`firebase/README.md`) |
| 지금 | `https://asia-northeast3-teensparkai.cloudfunctions.net/api/v1` | 서울 리전 · 키는 Secret Manager · 배포는 `npm run deploy` 한 줄 |

### 3.6 언제 Firebase를 고를까? — 고르기 순서도 (1분)

```mermaid
flowchart TD
  Q1{"회원 로그인이<br/>필요해?"} -->|"예"| Q2{"데이터를 '사람별 · 시간순'으로<br/>저장하고 보여 주면 충분해?"}
  Q1 -->|"아니오"| S1["정적 웹페이지로도 충분<br/>(서버가 필요 없을 수도)"]
  Q2 -->|"예"| Q3{"서버 컴퓨터를<br/>직접 관리할 사람이 있어?"}
  Q2 -->|"아니오 — 복잡한 통계 · 검색이 핵심"| S2["SQL DB 서버 고려<br/>(PostgreSQL 등)"]
  Q3 -->|"없음 · 작은 팀 · 학생"| FB["🔥 Firebase 추천"]
  Q3 -->|"있음 · 특별한 요구"| S3["기존 서버도 좋은 선택"]
```

> 🗣 **짝 토론 (1분)**: "우리 반 급식 투표 앱을 만든다면 Firebase가 맞을까? 왜?" — 근거 하나씩.

---

## 4. ★ 개발 과정과 DB 설계 (15분)

> 이 장이 오늘의 **첫 번째 핵심**이다. Firestore는 "아무렇게나 넣어도 들어가는" DB라서, **설계를 안 하면 나중에 꺼낼 수가 없다.**

### 4.1 개발 과정 한 바퀴 (2분)

```mermaid
flowchart LR
  R["① 요구사항<br/>누가 · 무엇을 · 왜?"] --> D["② 설계 ★<br/>API 표 · DB 트리"]
  D --> B["③ 만들기<br/>한 단계씩"]
  B --> T["④ 시험<br/>curl · 에뮬레이터 화면"]
  T -->|"안 되면"| B
  T --> P["⑤ 배포<br/>firebase deploy"]
  P --> O["⑥ 운영<br/>사용량 · 오류 기록"]
  O -->|"고칠 것"| R
```

| 단계 | 오늘 | 결과물 |
|---|---|---|
| ① 요구사항 | ✅ | 사용자 이야기 3줄 (아래) |
| ② 설계 | ✅ **15분 투자** | 활동지 ① API 표 · ② DB 트리 |
| ③ 만들기 · ④ 시험 | ✅ 5단계 + 커스텀 | `index.js` · 명령 카드 |
| ③ 만들기 방법 | ✅ **에뮬레이터 + AI(바이브 코딩)** (§5) | 개발 순환 6칸 |
| ⑤ 배포 · ⑥ 운영 | 👀 틴스파크로 구경 (§11) | — |

**사용자 이야기 (요구사항 3줄 + 1)**

| # | 나는 … | … 하고 싶다 | 왜냐하면 … | → 설계에 남는 것 |
|---|---|---|---|---|
| 1 | 학생으로서 | 질문을 보내고 답을 받고 싶다 | 막힌 곳을 빨리 풀려고 | `POST /questions` · 질문 문서 |
| 2 | 학생으로서 | 내가 한 질문들을 다시 보고 싶다 | 생각이 어떻게 바뀌었는지 보려고 | `GET /questions` · `createdAt` 칸 |
| 3 | 학생으로서 | 내 질문을 친구가 못 봤으면 좋겠다 | 내 생각은 내 것이니까 | **`users/{uid}/…` 경로** |
| 4 | 선생님으로서 | 한 학생이 하루 5개까지만 물었으면 | AI 비용과 장난을 막으려고 | `usage/{날짜}` 문서 · 커스텀 ① |

### 4.2 API 설계 — 메서드는 동사, 경로는 명사 (2분)

| 메서드 | 뜻 | 예 | 상태 코드 (쪽지) | 뜻 |
|---|---|---|---|---|
| `GET` | 보기 | `GET /questions` | `200` | 성공 |
| `POST` | 새로 만들기 | `POST /questions` | `201` | 새로 만들어짐 |
| `PUT` | 통째로 정하기 | `PUT /me` | `204` | 성공 · 돌려줄 내용 없음 |
| `PATCH` | 일부만 고치기 | `PATCH /questions/{id}` | `400` · `401` | 주문서 잘못 · 회원 아님 |
| `DELETE` | 지우기 | `DELETE /questions/{id}` | `404` · `429` | 없음 · 너무 많이 |

**활동지 ① — 오늘의 API 표 채우기** (빈칸은 학생이)

| # | 메서드 | 경로 | 하는 일 | 로그인? | 성공 코드 |
|---|---|---|---|---|---|
| 1 | GET | `/health` | 서버가 살아 있나 | ✕ | 200 |
| 2 | POST | `/guestbook` | 방명록 쓰기 (연습) | ✕ | ___ |
| 3 | PUT | `/me` | 닉네임 정하기 | ___ | 200 |
| 4 | POST | `/questions` | 질문 보내고 Claude 답 받기 | ○ | ___ |
| 5 | GET | `/questions` | ________________ | ○ | 200 |
| 6 | ___ | `/questions/{id}` | 👍 도움 됐나 표시 | ○ | 200 |
| 7 | ___ | `/questions/{id}` | 질문 지우기 | ○ | 204 |

<details><summary>정답 (교사용)</summary>

2 → 201 · 3 → ○ · 4 → 201 · 5 → 내 질문 목록 보기 · 6 → PATCH · 7 → DELETE

</details>

### 4.3 Firestore는 어떻게 저장하나 — 엑셀표 vs 서랍장 (3분)

> 학생들이 아는 **엑셀(표)** 과 비교하면 쉽다. 기존 서버의 DB(SQL)는 엑셀처럼 **줄과 칸**이고, Firestore는 **서랍 속 카드**다.

```mermaid
flowchart LR
  subgraph SQL["📊 SQL DB (기존 서버) = 엑셀 표"]
    T["questions 표<br/>─────────────<br/>id | uid | question | answer<br/>1 | 민지 | 화분... | 먼저...<br/>2 | 준이 | 센서... | 온도...<br/>3 | 민지 | 물은... | 흙이..."]
  end
  subgraph FS["🗄 Firestore = 서랍장 속 카드"]
    U["📁 users (서랍)"] --> M["📄 민지 (카드)"]
    U --> J["📄 준이 (카드)"]
    M --> MQ["📁 questions (카드 속 작은 서랍)"]
    MQ --> MQ1["📄 질문1 { question, answer, ... }"]
    MQ --> MQ2["📄 질문3 { ... }"]
    J --> JQ["📁 questions"] --> JQ1["📄 질문2 { ... }"]
  end
```

| Firestore 낱말 | 비유 | 엑셀로 치면 | 질문함 예 |
|---|---|---|---|
| **컬렉션** (collection) | 📁 서랍 | 시트 하나 | `users`, `questions` |
| **문서** (document) | 📄 카드 한 장 | 한 줄 | 민지 카드 · 질문 하나 |
| **필드** (field) | 카드 속 칸 | 한 칸 | `question`, `answer` |
| **문서 id** | 카드 이름표 | 줄 번호 | `uid` · 자동 id `BtQPAz…` |
| **하위 컬렉션** | 카드 안에 든 작은 서랍 | (엑셀엔 없음!) | `users/민지/questions` |

**경로 읽는 법 — 서랍 / 카드 / 서랍 / 카드가 번갈아 온다**

```
users / AEyV9x / questions / BtQPAz
 📁서랍   📄카드     📁서랍      📄카드
```

| 경로 | 짝수 칸? | 무엇 |
|---|---|---|
| `users` | 1칸 (홀수) | 컬렉션 — `db.collection("users")` |
| `users/AEyV9x` | 2칸 (짝수) | 문서 — `db.doc("users/AEyV9x")` |
| `users/AEyV9x/questions` | 3칸 (홀수) | 컬렉션 |
| `users/AEyV9x/questions/BtQPAz` | 4칸 (짝수) | 문서 |

> 🧠 **외우기**: 경로를 `/`로 나눠 **홀수 칸이면 서랍(컬렉션), 짝수 칸이면 카드(문서)**.

**칸(필드)에 넣을 수 있는 값**

| 종류 | 예 | 질문함에서 |
|---|---|---|
| 글 (string) | `"화분 흙이…"` | `question`, `answer` |
| 숫자 (number) | `5`, `1795180750045` | `count`, `createdAt`(밀리초) |
| 참/거짓 (boolean) | `true` | `liked` |
| 목록 (array) | `["토양 수분", "기준값"]` | `keywords` |
| 묶음 (map) | `{ "projects": 3, "turns": 41 }` | (틴스파크 `stats`) |
| 시각 (timestamp) | 서버 시각 | (틴스파크 `updatedAt`) |
| 없음 (null) | `null` | (틴스파크 `dailyLimit`: 없으면 전체 설정) |

### 4.4 DB 설계 순서도 — "화면에서 거꾸로" 6단계 (3분)

> **SQL은 "무엇을 저장할까"부터, Firestore는 "무엇을 보여 줄까"부터** 생각한다.
> 이유: Firestore는 JOIN이 없어서, **읽을 모양 그대로** 저장해 둬야 한 번에 꺼낼 수 있다.

```mermaid
flowchart TD
  S1["① 화면 목록 쓰기<br/>어떤 화면이 있나?"] --> S2["② 화면마다 '무엇을 읽나' 쓰기<br/>= 쿼리 문장"]
  S2 --> S3["③ 주인 정하기<br/>이 데이터는 누구 것?"]
  S3 --> S4["④ 경로 트리 그리기<br/>주인 있으면 users/{uid}/... 아래"]
  S4 --> S5["⑤ 문서 칸 정하기<br/>예시 JSON 한 장 쓰기"]
  S5 --> S6{"⑥ 점검<br/>남의 것이 보일 길이 있나?<br/>계속 커지는 배열은 없나?"}
  S6 -->|"문제 있음"| S4
  S6 -->|"OK"| DONE["✅ 설계 끝 → API 표와 맞춰 보기"]
```

### 4.5 순서도대로 질문함을 설계해 보기 (2분, 교사 시연)

| ① 화면 | ② 무엇을 읽나 (쿼리) | ③ 주인 | ④ 경로 |
|---|---|---|---|
| 내 정보 | 내 닉네임 · 이메일 | 나 | `users/{uid}` |
| 질문 목록 | **내** 질문을 **최신순 20개** | 나 | `users/{uid}/questions` + `orderBy("createdAt","desc").limit(20)` |
| 질문 하나 | 내 질문 하나 | 나 | `users/{uid}/questions/{id}` |
| (화면 없음) 하루 한도 | **오늘** 몇 개 물었나 | 나 | `users/{uid}/usage/{오늘 날짜}` |
| 방명록 (연습) | 모두의 글 최신 10개 | 모두 | `guestbook/{id}` |

④ 경로 트리

```mermaid
flowchart TD
  ROOT["🗄 Firestore"] --> GB["📁 guestbook (연습 · 모두의 것)"]
  GB --> GB1["📄 자동 id<br/>name · message · createdAt"]
  ROOT --> U["📁 users"]
  U --> U1["📄 {민지 uid}<br/>nickname · email · updatedAt"]
  U1 --> Q["📁 questions"]
  Q --> Q1["📄 {자동 id}<br/>question · answer · ask_back · keywords<br/>source · createdAt · liked"]
  U1 --> US["📁 usage"]
  US --> US1["📄 2026-11-21<br/>count · updatedAt"]
  U --> U2["📄 {준이 uid}"]
  U2 --> Q2["📁 questions"]
  U2 --> US2["📁 usage"]
```

⑤ 예시 JSON — 질문 문서 한 장

```json
{
  "question": "화분 흙이 마르면 물을 주는 장치를 만들려면 뭐부터 해야 해?",
  "answer": "먼저 흙이 '마름'을 어떻게 잴지 정해 봐. …",
  "ask_back": "마름을 숫자로 말하면 몇이야?",
  "keywords": ["토양 수분", "기준값"],
  "source": "claude",
  "createdAt": 1795180750045,
  "liked": true
}
```

⑥ 점검 → 모든 개인 데이터가 `users/{uid}` 아래라 **경로만 맞추면 남의 것이 안 보인다** ✅ · 질문은 배열이 아니라 **하위 컬렉션**이라 계속 늘어도 괜찮다 ✅

### 4.6 좋은 설계 vs 나쁜 설계 (2분)

**나쁜 설계 ① — 한 서랍에 모두 넣고 `uid` 칸으로 구분**

```mermaid
flowchart LR
  subgraph BAD["❌ questions 하나에 전부"]
    B1["📄 {uid: 민지, question: ...}"]
    B2["📄 {uid: 준이, question: ...}"]
    B3["📄 {uid: 민지, question: ...}"]
  end
  subgraph GOOD["✅ users/{uid}/questions"]
    G1["📁 users/민지/questions"] --> G2["📄 민지 질문들만"]
    G3["📁 users/준이/questions"] --> G4["📄 준이 질문들만"]
  end
```

| | ❌ 평평하게 `questions` + `uid` 칸 | ✅ `users/{uid}/questions` |
|---|---|---|
| 내 질문 보기 | `where("uid","==",내uid)` 를 **매번 꼭** 붙여야 함 | 내 서랍만 연다 |
| 실수로 `where`를 빠뜨리면 | **모든 학생 질문이 다 보인다** 😱 | 실수해도 내 서랍 밖으로 못 나감 |
| 탈퇴할 때 지우기 | 전체에서 골라 지우기 | `users/{uid}` 통째로 지우기 (틴스파크 `recursiveDelete`) |

**나쁜 설계 ② — 계속 쌓이는 것을 배열 하나에**

| ❌ `users/민지` 문서 안에 `questions: [ … 300개 … ]` | ✅ `users/민지/questions/` 하위 컬렉션 |
|---|---|
| 문서 한 장은 **최대 1MB** → 언젠가 꽉 찬다 | 카드가 몇만 장이어도 괜찮다 |
| 질문 하나 보려 해도 300개를 **통째로** 읽는다 | 필요한 것만 `limit(20)` |
| 두 기기에서 동시에 추가하면 **하나가 사라질** 수 있다 | 카드마다 따로 저장 |

**나쁜 설계 ③ — 이메일을 문서 이름으로**

| ❌ `users/minji@test.com` | ✅ `users/{uid}` |
|---|---|
| 이메일이 바뀌면 문서를 옮겨야 한다 | uid는 **평생 그대로** |
| 경로(주소)에 개인정보가 드러난다 | uid는 의미 없는 글자 |

### 4.7 DB 설계 규칙 8가지 — 카드로 외우기 (1분 + 두고두고)

| # | 규칙 | 질문함에서 | 틴스파크에서 |
|---|---|---|---|
| 1 | 주인이 있는 데이터는 **`users/{uid}/…` 아래** | `users/{uid}/questions` | 프로젝트 · 대화 · 되묻기 · 리포트 전부 `users/{uid}/projects/…` |
| 2 | 계속 쌓이는 것은 **하위 컬렉션** (배열 ❌) | 질문 | `turns` · `messages` · `askbacks` |
| 3 | 한 화면에 함께 보이는 것은 **한 문서**에 | 질문 + 답 + 되묻기 + 키워드가 한 장 | `messages` 문서 한 장에 답 · 가정 · 위험 메모까지 |
| 4 | 정렬 · 걸러 볼 칸은 **꼭 넣는다** (`createdAt`) | `orderBy("createdAt")` | 관리자 화면용 **인덱스** (`role` + `createdAt`) |
| 5 | 숫자를 셀 땐 **트랜잭션 · increment** | 하루 한도 `count` | `usage` · `stats.turns` · 턴 번호 |
| 6 | 하루 · 한 번만 생기는 것은 **문서 id를 내가 정한다** | `usage/2026-11-21` | `reports/{몇 번째}` — 같은 리포트를 두 번 만들지 않음 |
| 7 | 비밀번호 · 키는 **DB에 넣지 않는다** | 비밀번호는 Auth, 키는 Secret | 같음 · `llmCalls` 기록에도 **질문 내용은 안 남김** |
| 8 | 모두가 같이 쓰는 설정은 **`config/…` 한 문서** | (없음) | `config/llm` — 모델을 **배포 없이** 바꾼다 |

### 4.8 활동지 ② — 내 서비스 DB 설계 (남는 시간 · 숙제)

> 내가 만들고 싶은 서비스 하나(예: 독서 기록 · 운동 기록 · 급식 투표)를 골라 **순서도 6단계**대로 채운다.

| ① 화면 | ② 무엇을 읽나 | ③ 주인 | ④ 경로 | ⑤ 칸 (3개 이상) |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

⑥ 점검: ☐ 개인 데이터가 `users/{uid}` 아래인가 · ☐ 계속 커지는 배열이 없는가 · ☐ 정렬할 칸이 있는가 · ☐ 비밀번호를 저장하지 않는가

---
## 5. ★ 에뮬레이터로 바이브 코딩 — 설치 · 실행 · 개발 순환 (6분)

> "**어떻게 만드나**"에 대한 답. 오늘은 **Firebase 에뮬레이터(내 컴퓨터 = localhost)** 위에서 **AI와 함께(바이브 코딩)** 만든다. 에뮬레이터 시험은 **기본만** — 단계마다 "되는지 한 번 · 막히는지 한 번".

### 5.1 "에뮬레이터로 localhost에서 시험한 **다음에** 개발한다는 뜻인가요?"

**아니다.** 순서가 "시험 → 개발"이 아니라,

> **localhost(내 컴퓨터)에서 "만들기 ↔ 시험"을 계속 번갈아 하고, 다 되면 그때 진짜 Firebase에 올린다(배포).**

요리로 치면 **연습 주방**이다. 만들고 · 맛보고 · 고치기를 반복하다가, 레시피가 완성되면 **진짜 가게(배포)** 에 낸다.

```mermaid
flowchart LR
  subgraph DEV["💻 개발 = 내 컴퓨터 localhost (에뮬레이터)"]
    direction TB
    B["✍️ 만들기<br/>AI와 index.js 고치기"] --> T["🧪 시험<br/>curl · 화면 4000"]
    T -->|"안 되면 · 다음 기능"| B
  end
  DEV -->|"다 됐다!<br/>firebase deploy"| PROD["☁️ 운영 = 진짜 Firebase<br/>친구 · 사용자가 쓴다"]
  PROD -->|"고칠 것 발견"| DEV
```

| | 💻 에뮬레이터 (localhost) | ☁️ 진짜 Firebase (배포 후) |
|---|---|---|
| 주소 | `http://127.0.0.1:5001/demo-askbox/asia-northeast3/api` | `https://asia-northeast3-<프로젝트ID>.cloudfunctions.net/api` |
| 데이터 | 끄면 사라짐 | 영구 저장 |
| 돈 · 계정 | **0원 · 계정 없음** (`demo-` 프로젝트) | Google 계정 · Blaze 요금제 |
| 고치면 | 저장하는 순간 **자동 반영** | 다시 `deploy` |
| **코드** | **똑같다** ✅ | **똑같다** ✅ — 에뮬레이터가 서버 코드에게 "DB는 내 컴퓨터에 있어"라고 알려 주기 때문 |

> 바이브 코딩과 잘 맞는 이유: AI가 빨리 쓰는 만큼 실수도 빠르다 → **실수해도 내 컴퓨터 안에서만** 터지고, `demo-` 프로젝트라 진짜 Firebase엔 **닿지도 않는다**.

### 5.2 설치 (교사가 수업 전날)

| 순서 | 무엇 | 설치 | 확인 |
|---|---|---|---|
| ① | Node.js 22 | macOS `brew install node@22` · Windows [nodejs.org](https://nodejs.org) 22.x 설치 파일 | `node -v` → `v22.x` |
| ② | Java 21 | macOS `brew install --cask temurin@21` · Windows [adoptium.net](https://adoptium.net) Temurin 21 | `java -version` → `21.x` |
| ③ | (Windows만) Git Bash | [git-scm.com](https://git-scm.com) | 시작 메뉴 Git Bash |
| ④ | 꾸러미 도구 | `cd askbox_실습꾸러미/functions && npm install` | `added 246 packages` |
| ⑤ | Firebase CLI | 설치 없이 `npx -y firebase-tools --version` | `15.37.0` 같은 버전 |
| ⑥ | (선택) AI 코딩 도구 — 교사 계정 | Claude Code: `npm install -g @anthropic-ai/claude-code` → 꾸러미 폴더에서 `claude` · 또는 Cursor 등 | — |

> ⚠️ `npx firebase …` 는 **안 된다** (`could not determine executable to run`) — `firebase`는 다른 꾸러미 이름이다. 반드시 **`npx firebase-tools …`**, 또는 `npm install -g firebase-tools` 후 `firebase …`.
> 🛡 AI 도구에는 **API 키 · 개인정보를 붙여 넣지 않는다.**

### 5.3 실행 — 에뮬레이터 켜기

**터미널 ①** (켜 둔 채로 · 끄기는 `Ctrl + C`)

```bash
cd askbox_실습꾸러미
npx -y firebase-tools emulators:start
```

```
i  emulators: Detected demo project ID "demo-askbox", emulated services will use a demo configuration ...
i  functions: Watching ".../askbox_실습꾸러미/functions" for Cloud Functions...
✔  functions[asia-northeast3-api]: http function initialized (http://127.0.0.1:5001/demo-askbox/asia-northeast3/api).
┌─────────────────────────────────────────────────────────────┐
│ ✔  All emulators ready! It is now safe to connect your app. │
│ i  View Emulator UI at http://127.0.0.1:4000/               │
└─────────────────────────────────────────────────────────────┘
```

| 이 줄 | 뜻 |
|---|---|
| `demo project ID "demo-askbox"` | 연습 전용 — 진짜 Firebase엔 안 닿는다 |
| `Watching ".../functions"` | `index.js`를 **저장할 때마다 자동으로 다시 읽는다** ← 바이브 코딩의 핵심 |
| `All emulators ready!` | 이제 요청을 보내도 된다 (`exports.api`가 아직 없으면 `http function initialized` 줄은 안 나온다 — 정상) |

**브라우저** `http://127.0.0.1:4000` — Firestore · Authentication 탭에서 저장된 것을 **눈으로** 확인한다.

**터미널 ②** — 주소를 변수에 담아 두고 시험한다.

```bash
API=http://127.0.0.1:5001/demo-askbox/asia-northeast3/api
AUTH=http://127.0.0.1:9099/identitytoolkit.googleapis.com/v1
```

### 5.4 바이브 코딩 개발 순환 — 6칸

```mermaid
flowchart TD
  C1["① 설계 붙이기<br/>CLAUDE.md · API 표 · DB 트리"] --> C2["② 한 단계만 부탁<br/>프롬프트 카드 (§5.6)"]
  C2 --> C3["③ 읽기<br/>AI가 고친 줄을 읽고 '왜?' 묻기"]
  C3 --> C4["④ 저장 → 자동 반영<br/>터미널 ① 빨간 줄 없나"]
  C4 --> C5["⑤ 기본 시험<br/>되는지 한 번 · 막히는지 한 번"]
  C5 --> D{"⑥ 통과?"}
  D -->|"아니오"| E["보낸 명령 + 기대/실제 + 오류 줄을<br/>AI에게 그대로"]
  E --> C3
  D -->|"예"| G["💾 git commit (저장점)"]
  G --> C2
```

| 칸 | 내가 | AI가 | 빠뜨리면 |
|---|---|---|---|
| ① 설계 붙이기 | `CLAUDE.md` · 활동지 ①② 제공 | 설계를 읽는다 | AI가 **제멋대로 DB 구조**를 만든다 |
| ② 한 단계만 | "2단계만 해 줘" | 그 단계만 쓴다 | 200줄이 한꺼번에 → 어디가 틀렸는지 모른다 |
| ③ 읽기 | 고친 줄을 읽고 질문 | 설명한다 | **내가 모르는 코드**가 쌓인다 |
| ④ 자동 반영 | 터미널 ① 확인 | — | 문법 오류를 모른 채 시험 |
| ⑤ 기본 시험 | curl 2개 · 화면 4000 | 시험 명령을 같이 만든다 | "됐어요"만 믿게 된다 |
| ⑥ 저장점 | `git commit` | — | 망가졌을 때 돌아갈 곳이 없다 |

> 💬 "AI는 **빨리 쓰는 짝**, **확인은 내가**."

### 5.5 AI에게 주는 규칙 파일 — `CLAUDE.md` (꾸러미에 들어 있음)

> AI 도구는 폴더의 규칙 파일을 먼저 읽는다 (Claude Code는 `CLAUDE.md`, 다른 도구는 `AGENTS.md` 등 — 이름만 바꿔 두면 된다). 설계와 규칙을 매번 다시 말하지 않아도 된다. 전체: [askbox_실습꾸러미/CLAUDE.md](askbox_실습꾸러미/CLAUDE.md)

| 묶음 | 핵심 규칙 |
|---|---|
| 환경 | 에뮬레이터 전용(`demo-askbox`) · `deploy`/`login` 금지 · `functions/index.js` 한 파일 · 새 패키지 금지 · `exports.api`는 맨 아래 한 번 · `firestore.rules` 고치지 않기 |
| 설계 | API 표 · DB 경로 · 응답 봉투 `{data}`/`{error}` · 개인 데이터 경로는 **토큰의 `req.user.uid`만** |
| 비밀 | 키는 `defineSecret`으로만 · 비밀번호 저장 금지 |
| 일하는 방식 | 한 번에 한 단계 · 고친 뒤 **시험 curl 2개(되는 것 + 막히는 것)** · 쉬운 한국어 주석 |

### 5.6 프롬프트 카드 — 단계마다 이렇게 부탁한다

| 단계 | 프롬프트 카드 (AI 창에 붙여 넣기) |
|---|---|
| 1단계 | "CLAUDE.md를 읽고 **1단계만**: Express 앱과 `GET /health`(`{ok, time}`). `exports.api`는 맨 아래. 시험 curl도." |
| 2단계 | "**2단계만**: Firestore `guestbook`에 `POST`(201, 빈칸이면 400)와 최신 10개 `GET`. **저장 경로와 쓴 Firestore 함수**를 설명해 줘." |
| 3단계 | "**3단계만**: `requireUser`(없으면 401 `no_token`, 가짜면 401 `bad_token`)와 `PUT/GET /me`를 `users/{uid}`에." |
| 4단계 | "**4단계만**: `POST /questions`를 **6칸 틀 주석**(문지기 · 검사 · 규칙 · 일 · 저장 · 응답)으로. Claude는 JSON 스키마(answer · ask_back · keywords), 키 없으면 연습 답, 저장은 `users/{uid}/questions`." |
| 5단계 | "**5단계만**: 내 질문 목록 · 하나 · 지우기. 남의 질문은 404." |
| 커스텀 ① | "하루 질문 5개 한도. `users/{uid}/usage/{한국 날짜}`의 `count`를 **트랜잭션**으로 올리고, 넘으면 Claude를 부르기 **전에** 429 `daily_limit`." |
| 막혔을 때 | "이 명령을 보냈어: ___ / 기대: ___ / 실제: ___ / 터미널 ① 빨간 줄: ___. **원인부터** 설명하고 고칠 줄만 보여 줘." |
| 이해 확인 | "방금 코드에서 요청이 지나가는 순서 · 저장 경로 · 어디서 막히는지를 중학생 말로 설명하고, 나에게 확인 질문 2개를 내 줘." |

### 5.7 바이브 코딩 약속 7가지 (칠판에 붙여 두기)

| # | 약속 | 왜 |
|---|---|---|
| 1 | **설계 먼저** — API 표 · DB 트리를 AI에게 먼저 | 설계 없이 시키면 DB 구조를 AI가 마음대로 정한다 |
| 2 | **한 번에 한 단계** | 틀린 곳을 바로 찾는다 |
| 3 | **읽고 나서 저장** — 모르는 줄은 "왜?" | 설명 못 하는 코드는 내 코드가 아니다 |
| 4 | **"됐어요"는 시험으로 확인** | AI도 틀린다 |
| 5 | **막혀야 할 것도 한 번** — 토큰 없이 · 친구 토큰 | 보안은 "안 되는 것"이 안 되는지로 확인 |
| 6 | **키 · 개인정보는 AI 창에 붙이지 않는다** | 채팅 기록은 남는다 |
| 7 | **통과하면 저장점** (`git commit`) | AI가 망가뜨려도 바로 돌아간다 |

> 다 만든 뒤 진짜 Firebase에 올리는 순서(배포)는 **부록 H**. 코드는 그대로, `API=` 주소만 바뀐다.

---

## 6. 1단계 — 서버 켜기 (7분)

### 6.1 목표

> `GET /health`를 보내면 `{"ok":true}`가 돌아온다. — **서버가 살아 있다**.

```mermaid
sequenceDiagram
  participant S as 🧑‍🎓 터미널 ② curl
  participant F as ⚙️ api 함수 (Express)
  S->>F: GET /health
  F-->>S: 200 {"ok":true,"time":"…"}
```

### 6.2 코드 — `functions/index.js`

> 🤖 **바이브 코딩**: §5.6 **1단계 카드**를 AI에게 주고, 나온 코드가 아래와 같은 일을 하는지 비교한다. 손으로 쳐도 된다.

```js
// ── [1단계] 서버 켜기 ─────────────────────────────────────
const { onRequest } = require("firebase-functions/v2/https");
const { defineSecret } = require("firebase-functions/params");
const express = require("express");

const app = express();
app.use(express.json()); // 들어오는 JSON 주문서를 읽을 수 있게

app.get("/health", (req, res) => {
  res.json({ ok: true, time: new Date().toISOString() });
});

// 맨 아래 — 이 app 전체를 함수 하나 "api" 로 내보낸다
const ANTHROPIC_API_KEY = defineSecret("ANTHROPIC_API_KEY"); // 4단계에서 쓴다
exports.api = onRequest({ region: "asia-northeast3", secrets: [ANTHROPIC_API_KEY] }, app);
```

| 줄 | 뜻 | 식당으로 |
|---|---|---|
| `express()` | 주문 창구들을 모아 둘 가게를 연다 | 가게 열기 |
| `app.use(express.json())` | JSON 주문서를 읽는 법을 배운다 | 주문서 읽는 직원 |
| `app.get("/health", …)` | `GET /health` 창구를 만든다 | "영업 중?" 창구 |
| `res.json({...})` | JSON으로 답한다 (기본 200) | 요리 내보내기 |
| `onRequest(..., app)` | 가게 전체를 Firebase 함수 하나로 | 공유 주방에 입점 |
| `region: "asia-northeast3"` | 서울 데이터센터 | 가까운 곳에 가게 |

> 💡 **함수를 내보내는 두 줄은 파일 맨 아래 한 번만.** 앞으로 코드는 이 두 줄 **위쪽에** 이어 붙인다.

### 6.3 시험

저장하면 터미널 ①에 `http function initialized (http://127.0.0.1:5001/demo-askbox/asia-northeast3/api)`가 뜬다. 그다음 터미널 ②에서:

```bash
curl -s $API/health
```

```json
{"ok":true,"time":"2026-11-20T22:40:35.856Z"}
```

**주소를 뜯어 보면**

| 조각 | 뜻 |
|---|---|
| `127.0.0.1:5001` | 내 컴퓨터(localhost)의 Functions 에뮬레이터 |
| `demo-askbox` | 프로젝트 이름 (`demo-` = 연습 전용) |
| `asia-northeast3` | 지역 (서울) |
| `api` | 함수 이름 (`exports.api`) |
| `/health` | Express 안의 경로 (창구) |

| ✓ | 확인 |
|---|---|
| ☐ | `{"ok":true …}`가 보인다 |
| ☐ | 화면 4000 → **Logs**에 요청 기록이 찍힌다 |
| ☐ | `curl -s $API/hello` (없는 경로) → 무엇이 오나? (Express 기본 404) |
| ☐ | 💾 `git commit -m "1단계 서버 켜기"` (저장점) |

---

## 7. 2단계 — Firestore에 저장하기 (12분)

### 7.1 목표

> 방명록에 글을 쓰면 **Firestore에 문서(카드)가 생기고**, 목록으로 다시 꺼낼 수 있다.

```mermaid
sequenceDiagram
  participant S as 🧑‍🎓 curl
  participant F as ⚙️ api
  participant DB as 🗄 Firestore
  S->>F: POST /guestbook {name, message}
  F->>F: 빈칸 검사 (비면 400)
  F->>DB: guestbook 서랍에 카드 add
  DB-->>F: 새 카드 id
  F-->>S: 201 {data: {id, name, message}}
  S->>F: GET /guestbook
  F->>DB: 최신순 10장 읽기 (쿼리)
  F-->>S: 200 {data: [...]}
```

### 7.2 코드 — 1단계 코드 아래, `exports.api` 위에 붙인다

```js
// ── [2단계] DB(Firestore) 연결 ────────────────────────────
const { initializeApp } = require("firebase-admin/app");
const { getFirestore } = require("firebase-admin/firestore");
const { getAuth } = require("firebase-admin/auth"); // 3단계에서 쓴다

initializeApp();         // 에뮬레이터 안에서는 자동으로 에뮬레이터 DB에 붙는다 (§5.1)
const db = getFirestore();

// 연습: 누구나 쓰는 방명록
app.post("/guestbook", async (req, res) => {
  const name = String(req.body.name || "").trim();
  const message = String(req.body.message || "").trim();
  if (!name || !message) {
    return res.status(400).json({ error: { code: "empty", message: "이름과 글을 모두 적어 주세요." } });
  }
  const doc = { name, message, createdAt: Date.now() };
  const ref = await db.collection("guestbook").add(doc);
  res.status(201).json({ data: { id: ref.id, ...doc } });
});

app.get("/guestbook", async (req, res) => {
  const snap = await db.collection("guestbook").orderBy("createdAt", "desc").limit(10).get();
  res.json({ data: snap.docs.map((d) => ({ id: d.id, ...d.data() })) });
});
```

| 코드 | 뜻 |
|---|---|
| `async` / `await` | DB는 멀리 있어서 **기다렸다가** 다음 줄로 간다 |
| `db.collection("guestbook").add(doc)` | 서랍 `guestbook`에 카드 한 장 넣기 (이름표 id는 자동) |
| `orderBy("createdAt","desc").limit(10)` | `createdAt` 큰 것(최신)부터 10장만 — **설계 규칙 4** |
| `snap.docs.map(d => ({ id: d.id, ...d.data() }))` | 카드마다 이름표(id)와 칸들을 한 묶음으로 |
| `res.status(400)` / `res.status(201)` | "주문서가 비었어" / "새로 만들었어" — **검사는 서버가 한다** |
| `{ data: ... }` / `{ error: ... }` | 성공과 실패의 **봉투 모양을 정해 둔다** |

### 7.3 Firestore 동작 카드 10장 — "저장하는 법"의 전부

> Firestore로 하는 일은 결국 이 10가지다. 오늘 다 쓰고, 틴스파크도 이것만으로 만들었다.

```mermaid
flowchart LR
  subgraph W["✍️ 쓰기"]
    A1["add<br/>새 카드 (id 자동)"]
    A2["set<br/>이 이름표로 통째로"]
    A3["set + merge<br/>보낸 칸만 덮기"]
    A4["update<br/>있는 카드의 칸 고치기"]
    A5["delete<br/>카드 버리기"]
  end
  subgraph R["👀 읽기"]
    B1["get (doc)<br/>카드 한 장"]
    B2["쿼리<br/>where · orderBy · limit"]
  end
  subgraph S["🛡 안전하게"]
    C1["batch<br/>여러 개 한꺼번에"]
    C2["transaction<br/>읽고 → 판단 → 쓰기를 한 몸으로"]
    C3["increment<br/>숫자 +1 (덧셈만)"]
  end
```

| # | 동작 | 코드 모양 | 언제 | 오늘 어디서 | 틴스파크 어디서 |
|---|---|---|---|---|---|
| 1 | **add** | `db.collection("guestbook").add(doc)` | 새 카드, 이름표는 아무거나 | 방명록 · 질문 저장 | 호출 기록 `llmCalls` |
| 2 | **set** | `db.doc("users/abc").set(doc)` | 이름표를 **내가 정해** 통째로 | — | 회원 문서 처음 만들기 |
| 3 | **set + merge** | `.set({ nickname }, { merge: true })` | 있으면 칸만 덮고, 없으면 새로 | `PUT /me` · 하루 한도 | `usage` 토큰 수 더하기 |
| 4 | **update** | `ref.update({ liked: true })` | 있는 카드의 칸만 (없으면 오류) | 👍 커스텀 ② | 프로젝트 고치기 `PATCH` |
| 5 | **delete** | `ref.delete()` | 카드 버리기 | `DELETE /questions/:id` | 프로젝트 통째 지우기 (`recursiveDelete`) |
| 6 | **get (doc)** | `await db.doc("users/abc").get()` → `.exists` · `.data()` | 카드 한 장 | `GET /me` · 질문 하나 | 거의 모든 곳 |
| 7 | **쿼리** | `.where("status","==","open").orderBy(...).limit(20).get()` | 여러 장 고르기 | 목록 최신순 | 열린 되묻기 찾기 |
| 8 | **batch** | `const b = db.batch(); b.set(...); b.update(...); await b.commit()` | 여러 쓰기를 **전부 되거나 전부 안 되게** | — | 프로젝트 + 첫 인사 메시지 + 통계 동시에 |
| 9 | **transaction** | `db.runTransaction(async (tx) => { … })` | **읽은 값으로 판단해서 쓸 때** (동시에 와도 안 꼬임) | 하루 한도 커스텀 ① | 하루 한도 · 턴 번호 매기기 |
| 10 | **increment** | `FieldValue.increment(1)` | 단순히 +1 (읽을 필요 없음) | — | `stats.turns` · 토큰 합계 |

> 🧠 **set · merge · update 헷갈릴 때**: `set` = 카드를 **새로 갈아 끼움** · `set + merge` = **보낸 칸만** 덮고 없으면 만듦 · `update` = **있는 카드만**, 보낸 칸만 고침.

### 7.4 시험

```bash
curl -s -X POST $API/guestbook -H "Content-Type: application/json" \
  -d '{"name":"민지","message":"서버야 안녕!"}'
curl -s $API/guestbook
curl -s -X POST $API/guestbook -H "Content-Type: application/json" -d '{"name":"","message":""}'
```

| 보낸 것 | 기대 결과 |
|---|---|
| 방명록 쓰기 | `201` `{"data":{"id":"…","name":"민지",…}}` |
| 목록 | `{"data":[{"name":"민지",…}]}` |
| 빈 글 | `400` `{"error":{"code":"empty",…}}` |

**화면 4000 → Firestore** — 경로를 눈으로 따라간다: `guestbook` (📁 서랍) → `Xy3k…` (📄 카드) → `name · message · createdAt` (칸). AI가 "저장했어요"라고 해도 **여기서 보여야 진짜**다.

### 7.5 문제 발견 — 3단계로 가는 이유 (2분 토론)

| 지금 방명록의 문제 | 결과 |
|---|---|
| 이름을 **아무거나** 적을 수 있다 | 내가 "민지"라고 쓰면 민지가 쓴 걸로 보인다 |
| 목록이 **모두에게** 보인다 | 질문함이라면 큰일 |
| 누가 몇 번 썼는지 모른다 | 장난 글 · 비용을 막을 수 없다 |

> 💬 "서버가 **누가 보냈는지 확실히** 알아야 한다" → 회원 확인(인증). 💾 `git commit -m "2단계 Firestore"`

---

## 8. 3단계 — 회원 확인하기 (10분)

### 8.1 핵심 그림 — 가입 · 로그인은 Auth가, 확인은 서버가

```mermaid
sequenceDiagram
  participant S as 🧑‍🎓 학생 (앱 · curl)
  participant A as 🔐 Firebase Auth (9099)
  participant F as ⚙️ api 서버 (5001)
  S->>A: ① 가입 / 로그인 (이메일 · 비밀번호)
  A-->>S: ② idToken (손목밴드, 1시간)
  S->>F: ③ 요청 + "Authorization: Bearer 토큰"
  F->>A: ④ 이 토큰 진짜야? (verifyIdToken)
  A-->>F: ⑤ 진짜. uid = AEyV…, email = minji@test.com
  F-->>S: ⑥ 민지에게 맞는 응답
```

| 누가 | 하는 일 | 하지 않는 일 |
|---|---|---|
| 🔐 Firebase Auth | 가입 · 로그인 · 비밀번호 보관 · 토큰 발급 | 질문 저장 |
| ⚙️ 우리 서버 | 토큰 검사 → `uid`로 그 사람의 서랍만 다루기 | **비밀번호를 받거나 저장하지 않는다** |

> 🎢 **놀이공원 손목밴드**: 입구(Auth)에서 표를 확인하고 밴드를 채워 준다. 놀이기구(서버)는 **밴드만** 본다. 밴드는 1시간짜리.

### 8.2 코드 — 문지기(`requireUser`)와 내 정보

```js
// ── [3단계] 회원 확인 (문지기) ─────────────────────────────
// 요청 머리(header)의 "Authorization: Bearer <토큰>" 을 Firebase Auth 에 물어본다.
async function requireUser(req, res, next) {
  const match = /^Bearer (.+)$/.exec(req.get("Authorization") || "");
  if (!match) {
    return res.status(401).json({ error: { code: "no_token", message: "로그인이 필요해요." } });
  }
  try {
    req.user = await getAuth().verifyIdToken(match[1]); // { uid, email, ... }
    next(); // 통과! 다음 일(창구)로
  } catch (e) {
    res.status(401).json({ error: { code: "bad_token", message: "로그인 토큰이 올바르지 않아요." } });
  }
}

// 내 정보 — 닉네임을 정하고, 다시 본다
app.put("/me", requireUser, async (req, res) => {
  const nickname = String(req.body.nickname || "").trim();
  if (!nickname || nickname.length > 20) {
    return res.status(400).json({ error: { code: "bad_nickname", message: "닉네임은 1~20자로 적어 주세요." } });
  }
  await db.doc(`users/${req.user.uid}`).set({ nickname, email: req.user.email, updatedAt: Date.now() }, { merge: true });
  res.json({ data: { uid: req.user.uid, nickname } });
});

app.get("/me", requireUser, async (req, res) => {
  const snap = await db.doc(`users/${req.user.uid}`).get();
  if (!snap.exists) return res.status(404).json({ error: { code: "no_profile", message: "먼저 PUT /me 로 닉네임을 정해 주세요." } });
  res.json({ data: { uid: req.user.uid, ...snap.data() } });
});
```

```mermaid
flowchart LR
  R["요청"] --> G{"requireUser<br/>토큰 있나? 진짜인가?"}
  G -- "없음 · 가짜" --> X["401 돌려보냄"]
  G -- "진짜" --> U["req.user = {uid, email}"] --> H["창구 (PUT /me 등)"]
```

| 코드 | 뜻 |
|---|---|
| `app.put("/me", requireUser, async …)` | 창구 앞에 문지기를 세운다 — **왼쪽부터 차례로** 지나간다 |
| `verifyIdToken(토큰)` | Auth에게 "진짜야?" — 가짜 · 만료면 오류 |
| `req.user.uid` | 회원마다 다른 **고유 번호** (이메일이 바뀌어도 그대로) — **설계 규칙 1의 열쇠** |
| `` db.doc(`users/${uid}`) `` | 그 회원의 카드 — **경로에 uid가 들어간다** |
| `set(..., { merge: true })` | 동작 카드 3 — 있던 칸은 두고 보낸 칸만 덮는다 |

### 8.3 시험 — 가입하고 손목밴드 받기

> 실제 앱에서는 로그인 화면이 이 일을 한다. 오늘은 **같은 일을 curl로** 해서 토큰이 생기는 걸 눈으로 본다.

```bash
# 가입 (에뮬레이터에서는 key 값이 아무거나여도 된다)
curl -s -X POST "$AUTH/accounts:signUp?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"minji@test.com","password":"pass1234","returnSecureToken":true}'

# 로그인해서 토큰만 꺼내 TOKEN 에 담기
TOKEN=$(curl -s -X POST "$AUTH/accounts:signInWithPassword?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"minji@test.com","password":"pass1234","returnSecureToken":true}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0)).idToken')
echo $TOKEN
```

토큰은 `eyJhbGciOi…`로 시작하는 아주 긴 글자다. 화면 4000 **Authentication** 탭에 `minji@test.com`이 생긴 것도 확인한다.

```bash
curl -s $API/me                                           # ① 토큰 없이 → 막혀야 한다
curl -s -X PUT $API/me -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"nickname":"민지"}'                                 # ② 닉네임 정하기 → 되어야 한다
curl -s $API/me -H "Authorization: Bearer $TOKEN"         # ③ 다시 보기
```

| # | 기대 결과 | 배운 것 |
|---|---|---|
| ① | `401 no_token` | 문지기는 밴드 없는 사람을 돌려보낸다 |
| ② | `{"data":{"uid":"…","nickname":"민지"}}` | uid는 Auth가 정해 준 번호 |
| ③ | 닉네임 · 이메일이 보인다 | DB `users/{uid}` 카드 |

> 더 해 보기: 닉네임 정하기 **전에** `GET /me` → `404 no_profile` (회원(Auth)과 회원 카드(DB)는 다른 것) · `Bearer 가짜토큰` → `401 bad_token`.

| 생각해 보기 | 힌트 |
|---|---|
| 서버 코드 어디에도 비밀번호가 없다. 왜 좋을까? | 서버가 털려도 비밀번호는 안전하다 |
| 이메일 대신 uid로 카드 이름을 정한 이유는? | 설계 나쁜 예 ③ (§4.6) |

💾 `git commit -m "3단계 회원 확인"`

---

## ☕ 쉬는 시간 (5분)

> 교사: 3단계까지 못 온 학생은 `완성본/index.js`에서 3단계까지 복사해 붙이게 한다 — **목표는 타자가 아니라 이해**다. 대신 §8.1 그림을 짝에게 설명하게 한다.

---

## 9. ★ 4단계 — 커스텀 코드: Claude 답 받고 저장 (20분)

> 오늘의 **두 번째 핵심**. Firebase가 해 주지 않는 **우리만의 규칙**을 어디에 · 어떤 모양으로 쓰는지 배운다.

### 9.1 커스텀 코드란? — Firebase가 해 주는 것 vs 내가 짜는 것 (2분)

| 하고 싶은 일 | Firebase가 기본으로 해 주나? | 그래서 |
|---|---|---|
| 회원가입 · 로그인 | ✅ Authentication | 그냥 쓴다 |
| 데이터 보관 | ✅ Firestore | 그냥 쓴다 (모양은 설계) |
| "빈 질문은 받지 마" | ❌ | **커스텀 코드** |
| "Claude에게 물어보고 JSON으로 받아" | ❌ | **커스텀 코드** |
| "친구 질문은 못 보게" | ❌ (규칙은 우리가 정해야) | **커스텀 코드** (+ DB 규칙) |
| "하루 5개까지만" | ❌ | **커스텀 코드** (5단계) |
| "매일 새벽에 오래된 기록 지우기" | ❌ | **커스텀 코드** (예약 함수) |

> 💬 **커스텀 코드 = 우리 서비스만의 규칙.** Firebase에서는 그 규칙을 **Cloud Functions** 안에 쓴다.

### 9.2 커스텀 코드가 사는 곳 — 함수 3종류 (2분)

```mermaid
flowchart LR
  E1["🌐 누가 주소로 요청"] --> F1["onRequest<br/>HTTP 함수"]
  E2["⏰ 정해진 시각"] --> F2["onSchedule<br/>예약 함수"]
  E3["🗄 DB에 카드가 생김 · 바뀜"] --> F3["onDocumentCreated 등<br/>DB 트리거 함수"]
  F1 --> W["⚙️ 우리 규칙 실행"]
  F2 --> W
  F3 --> W
```

| 종류 | 언제 깨어나나 | 예 | 오늘 | 틴스파크 |
|---|---|---|---|---|
| **onRequest** | 누가 주소로 요청할 때 | REST API | ✅ `exports.api` (Express 통째로) | ✅ `api` — `/v1/...` 전부 |
| **onSchedule** | 정해진 시각마다 | 매일 정리 · 통계 | — | ✅ `cleanup` — **매일 새벽 4시(KST)** 5일 지난 보호자 동의 요청 · 1년 지난 AI 호출 기록 삭제 |
| **onDocumentCreated** 등 | DB 카드가 생기거나 바뀔 때 | 새 회원 환영 메일 | — | (쓰지 않음) |

> 🔑 **"Express 앱 하나 = 함수 하나"** 방식: 창구가 10개여도 함수는 `api` 하나. 창구는 Express가 나눈다. 틴스파크도 같은 방식이다.

### 9.3 창구 하나의 모양 — "6칸 틀" ★ (3분)

> 모든 창구(API)는 이 6칸을 **순서대로** 지난다. 커스텀 코드를 쓸 때 이 틀부터 그리면 빠뜨리는 게 없다.

```mermaid
flowchart LR
  K1["① 문지기<br/>누구야?<br/>→ 401"] --> K2["② 검사<br/>주문서 OK?<br/>→ 400"]
  K2 --> K3["③ 규칙<br/>해도 돼?<br/>→ 429 · 403"]
  K3 --> K4["④ 일<br/>Claude · 계산<br/>→ 502"]
  K4 --> K5["⑤ 저장<br/>Firestore<br/>users/{uid}/…"]
  K5 --> K6["⑥ 응답<br/>{data} · 201"]
```

| 칸 | 질문 | 실패하면 | 왜 이 순서? |
|---|---|---|---|
| ① 문지기 | 누가 보냈나? | 401 | 모르는 사람이면 아무것도 안 한다 |
| ② 검사 | 주문서가 올바른가? (빈칸 · 길이) | 400 | 잘못된 주문으로 돈 쓰지 않기 |
| ③ 규칙 | 이 사람이 지금 해도 되나? (한도 · 권한) | 429 · 403 | **비싼 일(④) 전에** 막아야 돈이 안 샌다 |
| ④ 일 | 진짜 할 일 (Claude 부르기) | 502 · 429 | 가장 비싸고 느린 칸 |
| ⑤ 저장 | 어디에? → **토큰의 uid 경로** | 500 | 일이 성공했을 때만 남긴다 |
| ⑥ 응답 | 무엇을 돌려주나? | — | 봉투 모양 `{data}` |

| 오늘의 창구 | ① | ② | ③ | ④ | ⑤ | ⑥ |
|---|---|---|---|---|---|---|
| `PUT /me` | requireUser | 닉네임 1~20자 | — | — | `users/{uid}` set+merge | 200 |
| `POST /questions` | requireUser | 질문 1~500자 | **하루 한도 (5단계)** | Claude | `users/{uid}/questions` add | 201 |
| `PATCH /questions/:id` | requireUser | `liked`가 true/false | 내 카드인가 (없으면 404) | — | update | 200 |

### 9.4 API 키 — 비밀은 서버에만 (1분)

```mermaid
flowchart LR
  K["🗝 Claude API 키"] -->|"✅ 여기에만"| SV["서버<br/>.secret.local (에뮬레이터)<br/>Secret Manager (배포)"]
  K -. "❌ 절대" .-> APP["앱 · 화면 코드"]
  K -. "❌ 절대" .-> GIT["GitHub · 카톡 · AI 채팅 창"]
```

| 어디 | 키를 둬도 되나 | 이유 |
|---|---|---|
| `functions/.secret.local` | ✅ | 에뮬레이터만 읽는다 · `.gitignore`로 Git 제외 |
| Firebase **Secret Manager** | ✅ | 배포 때 `firebase functions:secrets:set ANTHROPIC_API_KEY` |
| `index.js` 안에 직접 · 앱 화면 · AI 채팅 창 | ❌ | 공유 · 기록되는 순간 키도 새어 나간다 |

### 9.5 구조화된 출력 — "AI 답안지 양식 = DB 칸" (2분)

> 자유롭게 쓴 글은 DB에 넣기 어렵다. **답안지 양식(JSON 스키마)** 을 주면 칸마다 꺼내 저장하고 화면에 나눠 보여 줄 수 있다. **양식의 칸이 그대로 DB의 칸이 된다** — 이것이 AI 서비스 DB 설계의 핵심.

```mermaid
flowchart LR
  SC["📋 ANSWER_SCHEMA<br/>answer · ask_back · keywords"] --> CL["🤖 Claude 답<br/>{answer, ask_back, keywords}"]
  CL --> DBF["🗄 Firestore 질문 카드<br/>question · answer · ask_back · keywords<br/>source · createdAt"]
  DBF --> UI["📱 화면<br/>답 상자 · 되묻기 말풍선 · 키워드 칩"]
```

| 칸 이름 | 종류 | 무엇 | 예 |
|---|---|---|---|
| `answer` | 글 | 질문에 대한 답 (5문장 이내) | "먼저 흙이 '마름'을 어떻게 잴지 정해 봐." |
| `ask_back` | 글 | 학생이 스스로 생각하게 하는 **되묻기** 1개 | "마름을 숫자로 말하면 몇이야?" |
| `keywords` | 글 목록 | 핵심 낱말 2~3개 | `["토양 수분", "기준값"]` |

### 9.6 코드 — 6칸 틀 주석을 달았다

```js
// ── [4단계] Claude 에게 묻기 ───────────────────────────────
const Anthropic = require("@anthropic-ai/sdk");

// Claude 가 꼭 이 모양(JSON)으로만 답하게 한다 — 구조화된 출력 (= DB 칸)
const ANSWER_SCHEMA = {
  type: "object",
  properties: {
    answer: { type: "string", description: "학생 질문에 대한 답. 중학생이 읽을 수 있게 5문장 이내" },
    ask_back: { type: "string", description: "학생이 스스로 생각해 보도록 되묻는 질문 한 개" },
    keywords: { type: "array", items: { type: "string" }, description: "핵심 낱말 2~3개" },
  },
  required: ["answer", "ask_back", "keywords"],
  additionalProperties: false,
};

const SYSTEM = [
  "너는 중학생의 프로젝트를 돕는 코치다.",
  "먼저 질문에 정확하고 쉽게 답한다. 그다음 학생이 스스로 생각하도록 되묻는 질문을 하나 만든다.",
  "개인정보를 묻지 않는다. 위험한 실험 방법은 알려 주지 않고 어른과 함께 하라고 말한다.",
].join("\n");

async function askClaude(question) {
  const apiKey = ANTHROPIC_API_KEY.value();
  if (!apiKey) {
    // 키가 없으면 연습용 답 — 수업이 멈추지 않게
    return {
      source: "practice",
      answer: `(연습 답) "${question}" 에 대한 진짜 답은 선생님 키를 넣으면 나와요.`,
      ask_back: "이 질문으로 무엇을 만들고 싶어?",
      keywords: ["연습"],
    };
  }
  const client = new Anthropic({ apiKey });
  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 4000,
    // 거절되면 Anthropic 이 알맞은 다른 모델로 이어서 답하게 한다
    betas: ["server-side-fallback-2026-07-01"],
    fallbacks: "default",
    system: SYSTEM,
    messages: [{ role: "user", content: question }],
    output_config: {
      effort: "low", // 짧은 답이라 빠르게 · 적게
      format: { type: "json_schema", schema: ANSWER_SCHEMA },
    },
  });
  if (response.stop_reason === "refusal") {
    return { source: "refused", answer: "이 질문에는 답하기 어려워요. 선생님께 물어봐 주세요.", ask_back: "", keywords: [] };
  }
  const text = response.content.filter((b) => b.type === "text").map((b) => b.text).join("");
  const out = JSON.parse(text); // 스키마대로 온 JSON
  return { source: "claude", model: response.model, ...out };
}

app.post("/questions", requireUser, async (req, res) => { // ① 문지기 — requireUser
  // ② 검사 — 주문서가 올바른가?
  const question = String(req.body.text || "").trim();
  if (!question || question.length > 500) {
    return res.status(400).json({ error: { code: "bad_question", message: "질문은 1~500자로 적어 주세요." } });
  }
  // ③ 규칙 — 5단계 커스텀 ①(하루 한도)이 여기에 들어온다
  // ④ 일 — Claude 에게 묻기 (실패해도 서버는 쓰러지지 않게)
  let reply;
  try {
    reply = await askClaude(question);
  } catch (e) {
    if (e instanceof Anthropic.RateLimitError) {
      return res.status(429).json({ error: { code: "busy", message: "지금 질문이 많아요. 잠시 뒤 다시 해 주세요." } });
    }
    if (e instanceof Anthropic.APIError) {
      return res.status(502).json({ error: { code: "claude_error", message: `Claude 오류 (${e.status})` } });
    }
    throw e;
  }
  // ⑤ 저장 — 경로에 토큰에서 나온 내 uid 가 들어간다
  const doc = { question, ...reply, createdAt: Date.now() };
  const ref = await db.collection(`users/${req.user.uid}/questions`).add(doc);
  // ⑥ 응답
  res.status(201).json({ data: { id: ref.id, ...doc } });
});
```

**한 요청에 담기는 것**

| 이름 | 값 | 뜻 |
|---|---|---|
| `model` | `claude-opus-5-5` | 답하는 모델 (아끼려면 `claude-haiku-5-5`) |
| `max_tokens` | `4000` | 답 길이 상한 (AI의 토큰 ≈ 글자 조각 — 로그인 토큰과 다른 말) |
| `system` | 코치 규칙 3줄 | 모든 질문에 똑같이 적용되는 **역할과 규칙** |
| `messages` | 학생 질문 | 이번 질문 |
| `output_config.effort` | `low` | 얼마나 깊이 생각할지 |
| `output_config.format` | `json_schema` + 양식 | **답안지 양식** |
| `betas` · `fallbacks` | 거절 대비 | 안전 기준에 걸리면 Anthropic이 다른 모델로 이어 답한다 |

### 9.7 순서도 — `POST /questions` 가 지나가는 길

```mermaid
flowchart TD
  A["POST /questions 도착"] --> B{"① 토큰 있고 진짜?"}
  B -->|"아니오"| X1["401"]
  B -->|"예"| C{"② 질문 1~500자?"}
  C -->|"아니오"| X2["400 bad_question<br/>(Claude 안 부름 · 돈 0)"]
  C -->|"예"| D{"③ 오늘 5개 미만?<br/>(5단계 커스텀 ①)"}
  D -->|"아니오"| X3["429 daily_limit<br/>(Claude 안 부름 · 돈 0)"]
  D -->|"예"| E{"④ API 키 있음?"}
  E -->|"없음"| P["연습 답<br/>source: practice"]
  E -->|"있음"| F["Claude 호출"]
  F -->|"거절"| RF["source: refused"]
  F -->|"너무 많음"| X4["429 busy"]
  F -->|"그 밖의 오류"| X5["502 claude_error"]
  F -->|"성공"| OK["source: claude<br/>answer · ask_back · keywords"]
  P --> S["⑤ users/{uid}/questions 에 add"]
  RF --> S
  OK --> S
  S --> R["⑥ 201 {data}"]
```

### 9.8 실패를 다루는 법 — 서버는 쓰러지지 않는다

| 상황 | 서버가 돌려주는 것 | 학생 화면에 보일 말 |
|---|---|---|
| 키가 없다 | `201` + `source: "practice"` | 연습 답 |
| Claude가 답을 거절 | `201` + `source: "refused"` | "선생님께 물어봐 주세요" |
| 너무 많은 요청 | `429 busy` | "잠시 뒤 다시" |
| 그 밖의 Claude 오류 | `502 claude_error` | "Claude 오류 (번호)" |
| 빈 질문 · 너무 긴 질문 | `400 bad_question` | **Claude를 부르기 전에** 막는다 (②칸) |

### 9.9 시험

```bash
curl -s -X POST $API/questions -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"text":"화분 흙이 마르면 물을 주는 장치를 만들려면 뭐부터 해야 해?"}'
```

키가 **없을 때** (방법 ①)

```json
{"data":{"id":"BtQPAzXKWZoOLnN0Fe5k","question":"화분 흙이 마르면 …","source":"practice",
 "answer":"(연습 답) … 진짜 답은 선생님 키를 넣으면 나와요.","ask_back":"이 질문으로 무엇을 만들고 싶어?",
 "keywords":["연습"],"createdAt":1795180716715}}
```

키가 **있을 때** (방법 ②③) — 답 내용은 매번 조금씩 다르다

```json
{"data":{"id":"9YzFunVPwhb9iAcmaXpt","question":"화분 흙이 마르면 …","source":"claude","model":"claude-opus-5-5",
 "answer":"먼저 흙이 '마름'을 어떻게 잴지 정해 봐. …","ask_back":"마름을 숫자로 말하면 몇이야?",
 "keywords":["토양 수분","기준값"],"createdAt":1795180750045}}
```

| ✓ | 확인 |
|---|---|
| ☐ | 응답에 `answer` · `ask_back` · `keywords` 세 칸이 있다 |
| ☐ | 화면 4000 Firestore → `users` → (내 uid) → `questions` — **설계 트리 §4.5와 같은 경로**인가? |
| ☐ | `{"text":""}` → `400`, Claude는 불리지 않는다 |
| ☐ | 💾 `git commit -m "4단계 Claude"` |

### 9.10 바꿔 보기 — 양식이 바뀌면 DB도 바뀐다 (빠른 학생)

| 바꿀 곳 | 바꿔 보기 | 무엇이 달라지나 |
|---|---|---|
| `SYSTEM` | "답은 3문장 이내로" | 답 길이 |
| `ANSWER_SCHEMA` | `difficulty` 칸 추가 (`"쉬움"`·`"보통"`·`"어려움"`) — `properties`와 `required` **둘 다에** | 저장되는 칸이 하나 늘어난다 → **DB 트리 그림도 고친다** |
| `effort` | `"low"` → `"medium"` | 더 깊이 생각 · 더 느리고 비싸다 |

---
## 10. ★ 5단계 — 내 질문함 · 보안 · 나만의 규칙 (14분)

### 10.1 코드 — 내 질문만 보기 · 지우기 (3분)

```js
// ── [5단계] 내 질문함 ─────────────────────────────────────
app.get("/questions", requireUser, async (req, res) => {
  const snap = await db.collection(`users/${req.user.uid}/questions`).orderBy("createdAt", "desc").limit(20).get();
  res.json({ data: snap.docs.map((d) => ({ id: d.id, ...d.data() })) });
});

app.get("/questions/:id", requireUser, async (req, res) => {
  const snap = await db.doc(`users/${req.user.uid}/questions/${req.params.id}`).get();
  if (!snap.exists) return res.status(404).json({ error: { code: "not_found", message: "그런 질문이 없어요." } });
  res.json({ data: { id: snap.id, ...snap.data() } });
});

app.delete("/questions/:id", requireUser, async (req, res) => {
  const ref = db.doc(`users/${req.user.uid}/questions/${req.params.id}`);
  if (!(await ref.get()).exists) return res.status(404).json({ error: { code: "not_found", message: "그런 질문이 없어요." } });
  await ref.delete();
  res.status(204).end();
});
```

> 🔑 **보안이 어디서 생기나?** `if (질문 주인 === 나)` 같은 검사가 **없다**. 경로가 언제나 `users/{토큰에서 나온 내 uid}/…`다. 남의 uid를 넣을 길이 없으니 남의 질문은 **애초에 찾을 수 없다** — §4에서 한 **DB 설계가 곧 보안**이다.

```mermaid
flowchart TD
  T["요청 토큰"] --> V["verifyIdToken"] --> U["req.user.uid = 민지"]
  U --> P["users/민지/questions/{id}"]
  P -->|"민지 질문 id"| OK["200 보임"]
  P -->|"준이 질문 id"| NF["404 없음<br/>(민지 서랍엔 그런 카드가 없다)"]
```

### 10.2 기본 보안 시험 — "친구 질문 훔쳐보기" (2분)

```bash
# 내 질문 id 하나 꺼내기
QID=$(curl -s $API/questions -H "Authorization: Bearer $TOKEN" | node -pe 'JSON.parse(require("fs").readFileSync(0)).data[0].id')

# 짝(준이) 계정 → 준이 토큰 (이미 있으면 가입은 EMAIL_EXISTS — 괜찮다)
curl -s -X POST "$AUTH/accounts:signUp?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"jun@test.com","password":"pass1234","returnSecureToken":true}' > /dev/null
OTHER=$(curl -s -X POST "$AUTH/accounts:signInWithPassword?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"jun@test.com","password":"pass1234","returnSecureToken":true}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0)).idToken')

curl -s -w " [%{http_code}]\n" $API/questions/$QID -H "Authorization: Bearer $TOKEN"   # 민지가 민지 질문 → 되어야
curl -s -w " [%{http_code}]\n" $API/questions/$QID -H "Authorization: Bearer $OTHER"   # 준이가 민지 질문 → 막혀야
```

| 시도 | 기대 | 왜 |
|---|---|---|
| 민지 토큰으로 민지 질문 | `200` | 내 서랍 |
| 준이 토큰으로 민지 질문 | `404` | 경로가 `users/준이/…`라 카드가 없다 |

### 10.3 DB 규칙 — 두 겹의 문 (1분)

```mermaid
flowchart LR
  APP["앱 · 브라우저"] -->|"DB 직접"| R{"firestore.rules<br/>allow … if false"}
  R --> NO["❌ 403"]
  APP -->|"서버 API"| S["⚙️ 서버 (관리자 열쇠)"] --> DB[("🗄 Firestore")]
```

| 문 | 누가 지키나 | 오늘의 설정 |
|---|---|---|
| 1겹: DB 직접 접근 | `firestore.rules` | **전부 잠금** (`if false`) |
| 2겹: 서버 API | 우리 커스텀 코드 (`requireUser` + uid 경로) | 토큰 있는 회원 · 자기 서랍만 |

> 서버(Admin SDK)는 규칙을 건너뛰는 **관리자 열쇠**를 갖고 있다. 그래서 "누가 무엇을"은 **서버 코드(커스텀 코드)가 책임**진다. 틴스파크도 똑같이 전부 잠가 두었다.

### 10.4 ★ 커스텀 도전 ① — 하루 질문 5개 한도 (6분)

> 요구사항 #4 "선생님으로서, 한 학생이 하루 5개까지만 물었으면 (AI 비용 · 장난 방지)". 틴스파크의 `reserveTurn`을 줄인 것이다.

**① 6칸 틀에서 어디?** → **③ 규칙** 칸. 반드시 **④ 일(Claude)보다 먼저** — 그래야 한도를 넘은 질문에 돈이 안 나간다.

**② DB 설계는?** → 설계 규칙 5 · 6

| 결정 | 답 | 이유 |
|---|---|---|
| 주인 | 나 | `users/{uid}/usage/…` |
| 문서 이름표 | **오늘 날짜** `2026-11-21` (한국 시간) | 하루에 딱 한 장 — 이름표를 내가 정하면 **내일은 저절로 새 장**(= 자정에 다시 0) |
| 칸 | `count` · `updatedAt` | 오늘 몇 번 물었나 |
| 쓰는 법 | **트랜잭션** | 아래 그림 |

**③ 왜 트랜잭션인가? — 동시에 두 개가 오면**

```mermaid
sequenceDiagram
  participant A as 요청 A
  participant B as 요청 B (동시에)
  participant DB as usage/오늘 (count=4)
  Note over A,DB: ❌ 트랜잭션 없이
  A->>DB: count 읽기 → 4
  B->>DB: count 읽기 → 4
  A->>DB: 4 < 5 통과 → 5 쓰기
  B->>DB: 4 < 5 통과 → 5 쓰기
  Note over A,DB: 두 질문 다 통과 → 실제로는 6번째 질문까지 받음 😱
  Note over A,DB: ✅ 트랜잭션: "읽기 → 판단 → 쓰기"를 한 몸으로. 누가 먼저 바꿨으면 Firestore가 다시 읽고 다시 판단한다
```

> 🧪 **확인한 결과**: 새 회원으로 질문 10개를 **동시에** 보냈더니 `201`이 정확히 5개, `429`가 5개였다.

**④ 코드 — 4단계 코드 위(`app.post("/questions" …` 보다 위)에 붙인다**

```js
// ── [커스텀 ①] 하루 질문 한도 — 틴스파크 reserveTurn 을 줄인 것 ──
const DAILY_LIMIT = 5;

// 한국 시간 기준 오늘 날짜 "2026-11-21" — 이 글자가 그대로 문서 이름이 된다
function today() {
  return new Date(Date.now() + 9 * 60 * 60 * 1000).toISOString().slice(0, 10);
}

// users/{uid}/usage/{오늘} 문서의 count 를 1 올린다. 이미 한도면 false
async function reserveQuestion(uid) {
  const ref = db.doc(`users/${uid}/usage/${today()}`);
  return db.runTransaction(async (tx) => {
    const snap = await tx.get(ref);
    const used = snap.exists ? snap.data().count : 0;
    if (used >= DAILY_LIMIT) return false;
    tx.set(ref, { count: used + 1, updatedAt: Date.now() }, { merge: true });
    return true;
  });
}
```

그리고 `POST /questions` 안의 **③ 규칙** 주석 자리를 이렇게 채운다.

```js
  // ③ 규칙 — Claude 를 부르기 전에 오늘 한도부터 확인한다 (돈 아끼기)
  if (!(await reserveQuestion(req.user.uid))) {
    return res.status(429).json({ error: { code: "daily_limit", message: `오늘 질문 ${DAILY_LIMIT}개를 다 썼어요. 내일 다시 만나요!` } });
  }
```

| 코드 | 뜻 |
|---|---|
| `Date.now() + 9시간` → `toISOString().slice(0,10)` | 세계 표준시에 9시간을 더해 **한국 날짜**만 잘라 낸다 |
| `db.runTransaction(async (tx) => …)` | 이 안의 읽기 · 쓰기는 **한 몸** (동작 카드 9) |
| `tx.get(ref)` → `tx.set(ref, …)` | 트랜잭션 안에서는 `tx`로 읽고 `tx`로 쓴다 |
| `return false` / `return true` | 한도 초과 / 통과 — 창구가 보고 429를 정한다 |

**⑤ 기본 시험** — 질문 6번 보내기 (명령 한 줄)

```bash
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w "질문 $i [%{http_code}]\n" -X POST $API/questions \
  -H "Authorization: Bearer $OTHER" -H "Content-Type: application/json" -d "{\"text\":\"질문 $i\"}"; done
```

```
질문 1 [201]
질문 2 [201]
질문 3 [201]
질문 4 [201]
질문 5 [201]
질문 6 [429]
```

화면 4000 Firestore → `users` → (준이 uid) → `usage` → `2026-11-21` → `count: 5`.

> 💡 `$TOKEN`(민지)으로 이미 4단계에서 질문을 보냈다면 그만큼 일찍 429가 나온다 — 그래서 시험은 새 친구 토큰 `$OTHER`로.

### 10.5 커스텀 도전 ② — 👍 도움 됐나 (빠른 학생 · 숙제)

> 동작 카드 4 **update** 연습. 있는 카드의 칸 하나만 고친다. 6칸 틀: ① requireUser → ② `liked`가 true/false인가 → ③ 내 카드인가(없으면 404) → ⑤ update → ⑥ 200.

```js
// ── [커스텀 ②] 👍 도움 됐나 — 보낸 칸만 고치기(update) ─────
app.patch("/questions/:id", requireUser, async (req, res) => {
  if (typeof req.body.liked !== "boolean") {
    return res.status(400).json({ error: { code: "bad_liked", message: "liked 는 true 또는 false 로 보내 주세요." } });
  }
  const ref = db.doc(`users/${req.user.uid}/questions/${req.params.id}`);
  if (!(await ref.get()).exists) return res.status(404).json({ error: { code: "not_found", message: "그런 질문이 없어요." } });
  await ref.update({ liked: req.body.liked, updatedAt: Date.now() });
  res.json({ data: { id: ref.id, liked: req.body.liked } });
});
```

```bash
curl -s -X PATCH $API/questions/$QID -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"liked":true}'
# → {"data":{"id":"…","liked":true}}      (liked 에 "yes" 를 보내면 400 bad_liked)
```

### 10.6 나만의 커스텀 코드를 만드는 순서 (1분 + 활동지 ③)

```mermaid
flowchart LR
  A["① 요구사항 한 줄<br/>누가 · 무엇을 · 왜"] --> B["② 6칸 틀 채우기<br/>어느 칸에 들어가나?"]
  B --> C["③ DB 경로 · 칸<br/>설계 규칙 8가지로 점검"]
  C --> D["④ AI에게 프롬프트 카드로<br/>또는 직접 코드"]
  D --> E["⑤ 기본 시험 2개<br/>되는 것 · 막히는 것"]
  E --> F["⑥ 표 · 트리 · 코드를<br/>같이 고쳤나?"]
```

**활동지 ③ — 나만의 규칙 하나** (예: "질문에 욕이 있으면 막기" · "하루 첫 질문엔 응원 한마디" · "과목 칸 받기")

| 칸 | 내 규칙 |
|---|---|
| 요구사항 한 줄 | |
| ① 문지기 | |
| ② 검사 (400) | |
| ③ 규칙 (429 · 403) | |
| ④ 일 | |
| ⑤ 저장 경로 · 칸 | |
| ⑥ 응답 | |
| 기본 시험 2개 | 되는 것: ______ / 막히는 것: ______ |

---

## 11. 틴스파크 실제 구조 투어 (8분)

> 오늘 만든 200줄짜리 서버와 실제 서비스(틴스파크 저장소의 `firebase/`)는 **뼈대가 같다**. 실제 서비스는 그 위에 운영에 필요한 것을 더 얹었다.

### 11.1 전체 구조도

```mermaid
flowchart LR
  USER["🧑‍🎓 학생 브라우저"] --> WEB["🌐 teensparkai.com<br/>Next.js (Vercel)"]
  WEB -->|"/api/v1/... (rewrite)"| API
  subgraph FB["🔥 Firebase 프로젝트 teensparkai (서울 asia-northeast3)"]
    API["⚙️ api 함수 (onRequest)<br/>Express · /v1/..."]
    CL["⏰ cleanup 함수 (onSchedule)<br/>매일 04:00 KST"]
    AUTH["🔐 Authentication<br/>이메일 · Google 로그인"]
    FS[("🗄 Firestore")]
    SEC["🗝 Secret Manager<br/>ANTHROPIC_API_KEY · RESEND_API_KEY"]
  end
  API --> AUTH
  API --> FS
  API -.-> SEC
  CL --> FS
  API -->|"답 · 되묻기 · 리포트 문장"| CLAUDE["🤖 Claude API"]
  API -.->|"키 없음 · 실패"| CARDS["📇 로컬 답 카드"]
  API -->|"만 14세 미만 보호자 동의 메일"| MAIL["✉️ Resend"]
```

| 숫자로 보는 틴스파크 서버 | 값 |
|---|---|
| 함수 | 2개 — `api` (최대 180초 · 512MiB · 한 대가 동시에 40건 · 최대 10대) · `cleanup` |
| 배포 주소 | `https://asia-northeast3-teensparkai.cloudfunctions.net/api/v1` |
| 언어 · 검증 | TypeScript · zod (요청 검사 = 6칸 틀의 ②) |
| 자동 시험 | `scripts/smoke.mjs` 41개 항목 (에뮬레이터 `demo-teenspark`에서) |
| DB 직접 접근 | `firestore.rules` **전부 잠금** — 오늘과 같다 |

### 11.2 폴더 구조 — 한 파일을 역할별로 나눈 것

```
firebase/
├─ firebase.json · .firebaserc         에뮬레이터 · 배포 설정
├─ firestore.rules · firestore.indexes.json
├─ scripts/smoke.mjs                   자동 시험 41개
└─ functions/src/
   ├─ index.ts        ← 오늘의 맨 아래 두 줄 (exports.api · 비밀) + cleanup 예약 함수
   ├─ app.ts          ← 오늘의 app · /health · 창구 연결
   ├─ lib/firebase.ts ← 오늘의 initializeApp · db  + 경로 한곳 모음(paths)
   ├─ lib/users.ts    ← 오늘의 requireUser (더 꼼꼼한 문지기)
   ├─ lib/http.ts     ← 오늘의 {data}/{error} 봉투 · 오류 처리 한곳
   ├─ routes/         ← auth · me · guardian(보호자 동의) · admin(관리자)
   ├─ coach/          ← projects · turn(질문 하나가 지나가는 길) · records
   └─ llm/            ← claude · local(답 카드) · settings(config/llm)
```

### 11.3 DB 트리 — 설계 규칙 8가지가 다 들어 있다

```mermaid
flowchart TD
  R["🗄 Firestore"] --> U["📁 users"]
  U --> U1["📄 {uid}<br/>email · nickname · grade · role · status<br/>dailyLimit · consent · stats{projects,turns}"]
  U1 --> US["📁 usage"] --> US1["📄 2026-11-21<br/>turns · inputTokens · outputTokens"]
  U1 --> P["📁 projects"] --> P1["📄 {pid}<br/>name · desc · rhythm · turnCount · counter"]
  P1 --> T["📁 turns<br/>질문 + 분석"]
  P1 --> M["📁 messages<br/>대화 (user · answer · coach)"]
  P1 --> A["📁 askbacks<br/>되묻기 + 학생 답 + 점수"]
  P1 --> RP["📁 reports<br/>📄 1 · 📄 2 … (10문마다 한 장)"]
  R --> CFG["📁 config"] --> CFG1["📄 llm<br/>모델 · effort · 하루 한도"]
  R --> LC["📁 llmCalls<br/>호출 기록 (내용 없음 · 1년 뒤 삭제)"]
  R --> GR["📁 guardianRequests<br/>📄 {uid} 보호자 동의 요청 (5일 만료)"]
```

| 설계 규칙 (§4.7) | 틴스파크에서 |
|---|---|
| 1 주인은 `users/{uid}` 아래 | 프로젝트 · 대화 · 되묻기 · 리포트 · 사용량 전부 |
| 2 쌓이는 건 하위 컬렉션 | `turns` · `messages` · `askbacks` |
| 3 한 화면 = 한 문서 | `messages` 한 장에 답 · 가정 · 위험 메모 · 칩까지 |
| 4 정렬 칸 · 인덱스 | `createdAt` · 관리자 목록용 인덱스 (`role`+`createdAt`, `status`+`createdAt`) |
| 5 숫자는 트랜잭션 · increment | `usage` 하루 한도 · 턴 번호 · `stats.turns` |
| 6 이름표를 내가 정한다 | `usage/{날짜}` · `reports/{몇 번째}` (같은 리포트 두 번 안 만듦) · `guardianRequests/{uid}` |
| 7 비밀은 DB에 없다 | 비밀번호는 Auth · 키는 Secret · 호출 기록에 질문 내용 없음 |
| 8 공용 설정은 `config/` | `config/llm` — 관리자가 바꾸면 **배포 없이 15초 안에** 반영 |

### 11.4 질문 하나가 지나가는 길 — `runTurn` (= 6칸 틀의 큰 버전)

```mermaid
flowchart TD
  A["POST /v1/projects/{pid}/turns"] --> B["① requireUser<br/>토큰 · 정지 회원 · 가입 미완료 검사"]
  B --> C["② zod 검사<br/>질문 1~2000자 · 사진 3장"]
  C --> D{"관문<br/>잡담 · 사용법 · 같은 질문 · 마음이 힘든 신호?"}
  D -->|"예"| G["Claude 안 부르고 코치가 짧게 답<br/>(batch 로 저장)"]
  D -->|"아니오"| E["③ 하루 한도 reserveTurn<br/>(트랜잭션 · 넘으면 429)"]
  E --> F{"④ Claude 답"}
  F -->|"성공"| H["답 · 분석"]
  F -->|"키 없음 · 실패"| I["로컬 답 카드"]
  H --> J["⑤ 저장 — 트랜잭션<br/>턴 번호 매기기 · turns · messages · stats"]
  I --> J
  J --> K["리듬: 2문마다 되묻기 1개"]
  K --> L["10문마다 리포트 한 장"]
  L --> M["⑥ 응답 201"]
```

> 오늘의 `POST /questions`와 **같은 6칸**이다. 관문 · 리듬 · 리포트처럼 **서비스만의 규칙**이 칸 사이사이에 더 들어갔을 뿐이다 — 그게 바로 커스텀 코드다.

### 11.5 진짜 코드 엿보기 (교사가 화면으로)

**경로 한곳 모음** — `lib/firebase.ts`. 경로를 여기저기 글자로 쓰지 않고 한곳에 모아 두면 **오타가 없고, 구조를 바꿀 때 한 곳만** 고친다.

```ts
export const paths = {
  user: (uid: string) => db.doc(`users/${uid}`),
  usage: (uid: string, day: string) => db.doc(`users/${uid}/usage/${day}`),
  projects: (uid: string) => db.collection(`users/${uid}/projects`),
  turns: (uid: string, pid: string) => db.collection(`users/${uid}/projects/${pid}/turns`),
  // … messages · askbacks · reports · llmCalls · config/llm
};
```

**하루 한도** — `coach/turn.ts`. 오늘의 커스텀 ①과 **같은 모양**이다.

```ts
export async function reserveTurn(uid: string, limit: number) {
  const ref = paths.usage(uid, kstDay());
  await db.runTransaction(async (tx) => {
    const used = ((await tx.get(ref)).data()?.turns as number) ?? 0;
    if (used >= limit) throw new ApiError(429, "daily_limit", `오늘 질문 ${limit}개를 다 썼어요. 내일 다시 만나요!`, { limit, used });
    tx.set(ref, { day: kstDay(), turns: used + 1, updatedAt: FieldValue.serverTimestamp() }, { merge: true });
  });
}
```

**예약 함수** — `index.ts`. 함수 3종 중 `onSchedule`.

```ts
export const cleanup = onSchedule({ schedule: "0 4 * * *", timeZone: "Asia/Seoul", timeoutSeconds: 300 }, async () => {
  const r = await cleanupExpired(); // 5일 지난 보호자 동의 요청 · 1년 지난 AI 호출 기록 지우기
  console.info("cleanup", r);
});
```

**더 꼼꼼한 문지기** — `lib/users.ts`의 `requireUser`가 오늘보다 더 하는 일

| 오늘 | 틴스파크 |
|---|---|
| 토큰 없음 · 가짜 → 401 | + 만료(`token_expired`) · 로그아웃된 토큰(`token_revoked`) 구분 |
| — | + 이용 정지 회원 → 403 `account_suspended` |
| — | + Google로 들어왔지만 약관 동의 가입을 안 마침 → 403 `signup_required` |
| `req.user = 토큰 내용` | `req.user = { uid, email, role, doc }` — 회원 카드까지 붙여 다음 칸에 넘김 |
| — | `requireRole("admin")` — 관리자 창구 앞에 문지기 하나 더 |

### 11.6 오늘 vs 틴스파크 — 한 장 비교

| 주제 | 오늘의 질문함 | 틴스파크 |
|---|---|---|
| 서버 | `exports.api` 하나 · Express | 같음 + `cleanup` 예약 함수 · 경로 앞에 `/v1` |
| 언어 · 파일 | JavaScript 한 파일 | TypeScript · `routes/` · `coach/` · `llm/` · `lib/` |
| 회원 | 이메일 · 비밀번호 (에뮬레이터) | Google 로그인 · 만 14세 미만 보호자 동의 · 탈퇴 · 관리자 |
| DB 경로 | `users/{uid}/questions` · `usage` | `users/{uid}/projects/{pid}/turns · messages · askbacks · reports` · `usage` |
| 커스텀 규칙 | 검사 · 하루 한도 · 👍 | + 관문 · 2문 1되묻기 리듬 · 10문 리포트 · 채점 |
| Claude | 한 번 묻고 JSON 3칸 | 답 · 되묻기 다듬기 · 채점 · 리포트 문장 (작업별 스키마) · 모델을 `config/llm`에서 |
| 실패 대비 | 연습 답 · 429 · 502 | 로컬 답 카드 · 하루 한도 · 호출 기록 `llmCalls` |
| 개발 방식 | 에뮬레이터 + AI · 기본 curl 시험 | 에뮬레이터 + 자동 시험 41개 → `npm run deploy` |

---

## 12. 정리 (5분)

### 12.1 오늘의 지도

```mermaid
mindmap
  root((질문함 서버))
    왜 Firebase
      공유 주방
      서버 관리 없음
      쓴 만큼 요금
      약점 JOIN 없음
    DB 설계
      화면에서 거꾸로
      users uid 아래
      하위 컬렉션
      이름표를 내가 정함
      트랜잭션
    커스텀 코드
      Cloud Functions
      함수 3종
      창구 6칸 틀
      하루 한도 좋아요
    만드는 법
      에뮬레이터 localhost
      바이브 코딩 6칸 순환
      되는 것 막히는 것 시험
      다 되면 배포
    보안
      401 문지기
      404 남의 서랍
      403 DB 직접 잠금
      키는 서버에만
```

### 12.2 오늘의 API — 완성표

| 메서드 | 경로 | 문지기 | 하는 일 | 성공 | 대표 실패 |
|---|---|---|---|---|---|
| GET | `/health` | — | 살아 있나 | 200 | — |
| POST · GET | `/guestbook` | — | 방명록 쓰기 · 보기 (연습) | 201 · 200 | 400 |
| PUT · GET | `/me` | 🔐 | 닉네임 정하기 · 내 정보 | 200 | 400 · 401 · 404 |
| POST | `/questions` | 🔐 | 질문 → **한도** → Claude → 저장 | 201 | 400 · 401 · **429** · 502 |
| GET | `/questions` | 🔐 | 내 질문 목록 | 200 | 401 |
| GET | `/questions/{id}` | 🔐 | 내 질문 하나 | 200 | 401 · 404 |
| PATCH | `/questions/{id}` | 🔐 | 👍 도움 됐나 | 200 | 400 · 401 · 404 |
| DELETE | `/questions/{id}` | 🔐 | 내 질문 지우기 | 204 | 401 · 404 |

### 12.3 출구 퀴즈 (2분)

| # | 문제 | 정답 |
|---|---|---|
| 1 | 기존 서버와 비교해 Firebase가 대신 해 주는 것 두 가지 | 서버 컴퓨터 관리 · 회원(로그인) · 자동 확장 · 데이터 보관 중 2개 |
| 2 | `users/abc/questions/q1` 에서 컬렉션은? | `users` · `questions` (홀수 칸) |
| 3 | 질문을 회원 문서 안 **배열**에 계속 넣으면 안 되는 이유 | 문서 1MB 한계 · 통째로 읽어야 함 |
| 4 | 하루 한도를 Claude 호출 **전에** 검사하는 이유 | 한도 넘은 질문에 돈을 쓰지 않으려고 (6칸 틀 ③ → ④) |
| 5 | 에뮬레이터는 "시험한 다음 개발"인가? | 아니다 — localhost에서 만들기 ↔ 시험을 반복하고, 다 되면 배포 |
| 6 | 친구 토큰으로 내 질문을 열면 몇 번? 왜? | 404 — 경로가 친구 uid 서랍이라 카드가 없다 |

### 12.4 회고 — 세 줄 (활동지 ④)

| 질문 | 내 답 |
|---|---|
| Firebase를 "공유 주방"으로 설명하면? | |
| 오늘 내가 짠 커스텀 규칙 하나를 6칸 틀로 말하면? | |
| AI가 쓴 코드 중 내가 시험으로 확인한 것 하나는? | |

---

## 부록 A — 완성 코드

완성 파일: **[askbox_실습꾸러미/완성본/index.js](askbox_실습꾸러미/완성본/index.js)** (약 200줄). 본문 코드 블록을 아래 순서대로 이어 붙인 것과 같고, 에뮬레이터에서 부록 B를 처음부터 끝까지 돌려 확인했다.

```mermaid
flowchart TB
  A["[1단계] require · app · /health"] --> B["[2단계] Firestore · /guestbook"]
  B --> C["[3단계] requireUser · /me"]
  C --> X["[커스텀 ①] DAILY_LIMIT · today · reserveQuestion"]
  X --> D["[4단계] Claude · POST /questions (③ 칸에 한도)"]
  D --> E["[5단계] /questions GET · DELETE"]
  E --> Y["[커스텀 ②] PATCH /questions/:id"]
  Y --> Z["맨 아래: exports.api (한 번만)"]
```

| 순서 | 본문 | 붙이는 자리 |
|---|---|---|
| 1 | §6.2 1단계 | 파일 맨 위 |
| 2 | §7.2 2단계 | 1 아래 |
| 3 | §8.2 3단계 | 2 아래 |
| 4 | §10.4 커스텀 ① 함수 | 3 아래 (4단계 위) |
| 5 | §9.6 4단계 + §10.4 ③ 칸 세 줄 | 4 아래 |
| 6 | §10.1 5단계 | 5 아래 |
| 7 | §10.5 커스텀 ② | 6 아래 |
| 끝 | `ANTHROPIC_API_KEY` · `exports.api` | **파일 맨 아래 한 번만** |

> 📝 완성본에서는 `ANTHROPIC_API_KEY`를 4단계 자리에서 만든다. 본문처럼 맨 아래에서 만들어도 된다 — **한 번만** 만들면 어디 있든 된다. 두 번 만들면 `Identifier 'ANTHROPIC_API_KEY' has already been declared`.

---

## 부록 B — 명령 카드

> 터미널 ①에 `npx -y firebase-tools emulators:start`가 켜져 있어야 한다. 결과 JSON 뒤에 프롬프트가 붙어 보이는 건 정상(curl은 끝에 줄을 바꾸지 않는다). 두 번째로 돌릴 때 가입이 `EMAIL_EXISTS`인 것도 정상.

```bash
# 0. 주소
API=http://127.0.0.1:5001/demo-askbox/asia-northeast3/api
AUTH=http://127.0.0.1:9099/identitytoolkit.googleapis.com/v1

# 1단계
curl -s $API/health

# 2단계
curl -s -X POST $API/guestbook -H "Content-Type: application/json" -d '{"name":"민지","message":"서버야 안녕!"}'
curl -s $API/guestbook

# 3단계
curl -s -X POST "$AUTH/accounts:signUp?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"minji@test.com","password":"pass1234","returnSecureToken":true}'
TOKEN=$(curl -s -X POST "$AUTH/accounts:signInWithPassword?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"minji@test.com","password":"pass1234","returnSecureToken":true}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0)).idToken')
curl -s $API/me
curl -s -X PUT $API/me -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"nickname":"민지"}'

# 4단계
curl -s -X POST $API/questions -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"text":"화분 흙이 마르면 물을 주는 장치를 만들려면 뭐부터 해야 해?"}'

# 5단계
QID=$(curl -s $API/questions -H "Authorization: Bearer $TOKEN" | node -pe 'JSON.parse(require("fs").readFileSync(0)).data[0].id')
curl -s -X POST "$AUTH/accounts:signUp?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"jun@test.com","password":"pass1234","returnSecureToken":true}' > /dev/null
OTHER=$(curl -s -X POST "$AUTH/accounts:signInWithPassword?key=practice" -H "Content-Type: application/json" \
  -d '{"email":"jun@test.com","password":"pass1234","returnSecureToken":true}' \
  | node -pe 'JSON.parse(require("fs").readFileSync(0)).idToken')
curl -s -w " [%{http_code}]\n" $API/questions/$QID -H "Authorization: Bearer $OTHER"

# 커스텀 ① 하루 한도 (준이로 6번)
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w "질문 $i [%{http_code}]\n" -X POST $API/questions \
  -H "Authorization: Bearer $OTHER" -H "Content-Type: application/json" -d "{\"text\":\"질문 $i\"}"; done

# 커스텀 ② 👍
curl -s -X PATCH $API/questions/$QID -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"liked":true}'
```

| 명령 | 기대 결과 (확인한 값) |
|---|---|
| `/health` | `{"ok":true,"time":"…"}` |
| 방명록 쓰기 · 보기 | `201` · 목록에 "민지" |
| `GET /me` (토큰 없이) | `{"error":{"code":"no_token",…}}` |
| `PUT /me` | `{"data":{"uid":"…","nickname":"민지"}}` |
| `POST /questions` | `201` · `source` `practice` 또는 `claude` · 칸 3개 |
| 준이 토큰 → 민지 질문 | `{"error":{"code":"not_found",…}} [404]` |
| 하루 한도 | `201` × 5 → `질문 6 [429]` |
| 👍 | `{"data":{"id":"…","liked":true}}` |

---

## 부록 C — 막혔을 때

| 증상 | 원인 | 이렇게 |
|---|---|---|
| `npm error could not determine executable to run` | `npx firebase …` 라고 씀 | **`npx -y firebase-tools …`** |
| `command not found: firebase` | CLI 전역 설치 안 됨 | `npx -y firebase-tools …` 또는 `npm install -g firebase-tools` |
| `Could not spawn java` · Firestore가 안 켜짐 | Java 없음 | Java 21 설치 · 터미널 다시 열기 |
| `Port 8080 is not open` / 이미 사용 중 | 다른 프로그램이 포트 사용 | 그 프로그램 끄기 · `firebase.json` 포트 변경 |
| `Unable to access secret … ANTHROPIC_API_KEY` (노란 경고) | 키 파일 없음 | 방법 ①이면 **정상** (연습 답) |
| `curl: (7) Failed to connect` | 에뮬레이터 꺼짐 · 켜지는 중 | `All emulators ready!`를 기다린다 |
| `http function initialized` 줄이 없음 | `exports.api`가 없음 · 문법 오류 | 맨 아래 두 줄 확인 · 터미널 ① 빨간 줄 |
| `Cannot GET /heath` (404) | 경로 오타 | `/health` |
| `no_token` | `-H "Authorization: Bearer $TOKEN"` 빠짐 · `$TOKEN` 빈 값 | `echo $TOKEN` → 다시 로그인 |
| `bad_token` | 토큰 만료(1시간) · 따옴표 실수 | 로그인 명령 다시 |
| `EMAIL_EXISTS` | 같은 이메일로 다시 가입 | 로그인 명령을 쓴다 |
| `Identifier … already been declared` | 같은 변수 두 번 | 하나 지우기 (부록 A 메모) |
| `reserveQuestion is not defined` | 커스텀 ① 함수를 안 붙였거나 4단계 **아래**에 붙임 | §10.4 함수를 `POST /questions` 위로 |
| 첫 질문부터 `429 daily_limit` | 오늘 이미 5번 물음 | 에뮬레이터를 껐다 켜면 0 (데이터가 사라진다) · 다른 계정으로 |
| Windows에서 `-d '{…}'` 오류 | PowerShell · cmd 따옴표 규칙 | **Git Bash**에서 |
| `502 claude_error (401)` | 키가 틀림 | `.secret.local` 확인 (교사) · 에뮬레이터 다시 켜기 |
| AI가 이상한 코드를 계속 씀 | 설계 · 규칙을 안 줌 | `CLAUDE.md`를 읽으라고 하고 **한 단계만** 다시 부탁 · 안 되면 `git` 저장점으로 되돌리기 |

---

## 부록 D — 용어집

| 낱말 | 쉬운 뜻 | 오늘 어디서 |
|---|---|---|
| 프런트엔드 · 백엔드 | 보이는 화면 · 화면 뒤에서 저장 · 확인 · 계산하는 쪽 | 홀 · 주방 |
| 서버 | 요청을 받아 응답하는 프로그램 | `api` 함수 |
| Firebase | Google이 주는 백엔드 부품 모음 (공유 주방) | Auth · Firestore · Functions |
| 서버리스 | 서버 컴퓨터를 내가 관리하지 않고, 요청이 올 때만 함수가 깨어나는 방식 | Cloud Functions |
| 에뮬레이터 | 진짜 Firebase를 내 컴퓨터(localhost)에 흉내 낸 연습 주방 | `emulators:start` |
| localhost · 127.0.0.1 | "내 컴퓨터 자신"을 가리키는 주소 | `127.0.0.1:5001` |
| 배포 | 내 컴퓨터 밖, 모두가 쓰는 주소로 올리기 | `firebase deploy` |
| 바이브 코딩 | AI와 대화하며 코드를 만들고, 사람이 설계 · 확인을 맡는 방식 | §5 |
| `CLAUDE.md` | AI 코딩 도구가 먼저 읽는 프로젝트 규칙 파일 | 꾸러미 |
| 커스텀 코드 | Firebase가 기본으로 안 해 주는 우리 서비스만의 규칙 | 한도 · 👍 · Claude |
| 6칸 틀 | 창구 하나가 지나는 순서: 문지기 · 검사 · 규칙 · 일 · 저장 · 응답 | §9.3 |
| API · REST | 서버의 주문 창구 목록 · 명사 경로 + 동사 메서드 약속 | §12.2 |
| JSON | `{ "이름": 값 }` 모양의 글 | 요청 · 응답 · DB |
| 상태 코드 | 응답에 붙는 세 자리 쪽지 | 200 · 201 · 401 · 404 · 429 |
| Express · 미들웨어 | 경로마다 할 일을 적는 도구 · 창구 앞에서 먼저 실행되는 검사 | `app.get` · `requireUser` |
| Firestore | Firebase의 문서형 DB (서랍장) | `users/{uid}/questions` |
| 컬렉션 · 문서 · 필드 | 서랍 · 카드 · 카드의 칸 | `questions` · 질문 하나 · `answer` |
| 하위 컬렉션 | 카드 안에 든 작은 서랍 | `users/{uid}/questions` |
| 쿼리 | 조건 · 정렬 · 개수로 카드 고르기 | `orderBy` · `limit` · `where` |
| 트랜잭션 | 읽기 → 판단 → 쓰기를 한 몸으로 (동시에 와도 안 꼬임) | 하루 한도 |
| 인덱스 | 여러 칸으로 정렬 · 검색할 때 미리 만드는 찾아보기 | (틴스파크 관리자 목록) |
| Firebase Auth · 토큰 · uid | 가입 · 로그인 서비스 · 로그인 손목밴드(1시간) · 회원 고유 번호 | `Bearer eyJ…` · `req.user.uid` |
| 인증 / 권한 | 누구인가 / 무엇을 해도 되나 | 401 / 404 · 403 |
| API 키 · Secret Manager | 유료 서비스의 비밀 열쇠 · 열쇠 금고 | Claude 키 |
| 구조화된 출력 | AI가 정한 JSON 양식으로만 답하게 하는 기능 | `json_schema` |
| Blaze 요금제 | 쓴 만큼 내는 Firebase 요금제 (Functions 배포에 필요) | 부록 H |

---

## 부록 E — 평가 기준 (교사용)

| 영역 | ⭐ 시작 | ⭐⭐ 할 수 있음 | ⭐⭐⭐ 설명할 수 있음 |
|---|---|---|---|
| 왜 Firebase | 부품 4개 이름을 안다 | 기존 서버와 다른 점 2개를 말한다 | 약점까지 말하고 "언제 고를지"를 판단한다 |
| DB 설계 ★ | 트리를 따라 그렸다 | 활동지 ②를 순서도대로 채웠다 | 나쁜 설계를 보고 **왜 나쁜지** 규칙 번호로 말한다 |
| 커스텀 코드 ★ | 코드를 붙여 돌렸다 | 하루 한도가 6칸 틀의 어디인지 말한다 | 활동지 ③으로 나만의 규칙을 설계하고 코드 · 시험까지 |
| 에뮬레이터 · 바이브 코딩 | 에뮬레이터를 켰다 | 개발 순환 6칸대로 AI에게 한 단계씩 부탁했다 | AI 코드를 기본 시험으로 확인하고 틀린 곳을 짚었다 |
| 보안 | 토큰을 받았다 | 401 · 404를 직접 만들어 봤다 | "보안은 uid 경로에서 생긴다"를 그림으로 설명한다 |
| 태도 | 막혔을 때 질문했다 | 부록 C로 스스로 풀었다 | 짝의 막힌 곳을 함께 풀었다 |

---

## 부록 F — 시간이 모자랄 때 (교사용)

| 상황 | 줄이는 곳 | 지키는 곳 |
|---|---|---|
| 설치 문제로 10분 늦음 | §3.3 · §3.6 생략 · §2.2 짧게 | **§4 DB 설계 · §9.3 6칸 틀** |
| 3단계까지 못 온 학생 다수 | 쉬는 시간에 `완성본`에서 3단계까지 복사 | 4단계 6칸 틀 설명 |
| 4단계에서 시간 초과 | §9.10 생략 · 커스텀 ②는 숙제 | **커스텀 ① 하루 한도** (오늘의 커스텀 대표) |
| 틴스파크 투어 시간 부족 | §11.1 구조도 + §11.4 순서도만 | — |
| AI 도구를 못 쓰는 교실 | 프롬프트 카드를 **"교사에게 부탁하기"** 카드로 · 코드는 손으로 · 완성본 | 개발 순환 6칸의 ③ 읽기 · ⑤ 시험 |

---

## 부록 G — 더 해 보기 (심화)

| 난이도 | 과제 | 힌트 | 연습하는 것 |
|---|---|---|---|
| ⭐ | 질문에 `subject`(과목) 칸 받기 | `req.body.subject` → `doc`에 · DB 트리도 고치기 | 설계표 → 코드 |
| ⭐ | `GET /questions?keyword=센서` | `snap.docs.filter(...)`로 `keywords` 걸러 내기 | 쿼리 매개변수 |
| ⭐⭐ | 내 통계 `users/{uid}.questionCount` | `FieldValue.increment(1)` (동작 카드 10) | increment |
| ⭐⭐ | 회원별 한도 다르게 | `users/{uid}.dailyLimit`이 있으면 그 값 (틴스파크 방식) | 설정을 DB에 |
| ⭐⭐ | 스키마에 `difficulty` 칸 | `properties` · `required` 둘 다 | 양식 = DB 칸 |
| ⭐⭐⭐ | 매일 밤 오래된 `guestbook` 지우기 | `onSchedule` (함수 3종) | 예약 함수 |
| ⭐⭐⭐ | 이전 질문 2개를 함께 보내 "이어지는 대화" | `messages`에 user · assistant 번갈아 | AI 맥락 |
| ⭐⭐⭐ | 간단한 웹 화면 | Firebase JS SDK로 로그인 → `fetch(API, { headers: { Authorization } })` | 프런트 연결 |

---

## 부록 H — 처음부터 새 Firebase 프로젝트 만들기 · 배포

### H.1 새 폴더를 처음부터 (계정 없이 에뮬레이터만)

> `npx -y firebase-tools init`으로 골라 만들 수도 있지만(Firestore · Functions · Emulators 선택, 로그인을 물을 수 있다), 에뮬레이터만 쓸 땐 **파일 몇 개를 직접 만드는 것**이 가장 빠르고 확실하다.

```mermaid
flowchart LR
  A["폴더 만들기"] --> B["firebase.json<br/>.firebaserc (demo-이름)<br/>firestore.rules"]
  B --> C["functions/package.json<br/>npm install"]
  C --> D["functions/index.js"]
  D --> E["npx -y firebase-tools<br/>emulators:start"]
```

| 파일 | 내용 |
|---|---|
| `firebase.json` | 꾸러미와 같음 (포트 4000 · 5001 · 8080 · 9099) |
| `.firebaserc` | `{ "projects": { "default": "demo-내프로젝트" } }` — **`demo-`로 시작** |
| `firestore.rules` | 전부 잠금 (`allow read, write: if false;`) |
| `functions/package.json` | `engines.node: "22"` · 의존성 4개 (꾸러미 그대로) |

### H.2 진짜 Firebase에 배포하기 (교사 계정 · 다음 시간)

| 순서 | 할 일 | 명령 / 위치 |
|---|---|---|
| ① | 콘솔에서 새 프로젝트 | [console.firebase.google.com](https://console.firebase.google.com) |
| ② | **Blaze 요금제** (Functions · Secret Manager에 필요, 쓴 만큼 · 무료 구간 있음) | 콘솔 왼쪽 아래 업그레이드 |
| ③ | Authentication → 로그인 방법 → 이메일/비밀번호 켜기 | 콘솔 |
| ④ | Firestore 만들기 → 위치 `asia-northeast3 (서울)` · 프로덕션 모드 | 콘솔 |
| ⑤ | 로그인 · 프로젝트 연결 | `npx -y firebase-tools login` → `npx -y firebase-tools use --add` |
| ⑥ | Claude 키를 금고에 | `npx -y firebase-tools functions:secrets:set ANTHROPIC_API_KEY` |
| ⑦ | 배포 | `npx -y firebase-tools deploy --only functions,firestore` |
| ⑧ | 같은 명령 카드를 새 주소로 | `API=https://asia-northeast3-<프로젝트ID>.cloudfunctions.net/api` |

> 진짜 프로젝트를 연결한 뒤에도 연습은 계속 에뮬레이터에서: `npx -y firebase-tools emulators:start --project demo-askbox`. **개발은 localhost, 배포는 다 됐을 때만.**

---

> **교사 메모**: 이 수업의 목표는 "코드를 다 외우기"가 아니라 **"왜 Firebase인지 · 데이터를 어떤 모양으로 둘지 · 우리만의 규칙을 어느 칸에 쓸지"를 그림으로 설명하기**다. 학생이 막히면 `완성본/index.js`를 복사하게 하고, 대신 §4.4 설계 순서도 · §9.3 6칸 틀 · §10.4 트랜잭션 그림을 **자기 말로** 설명하게 한다.
