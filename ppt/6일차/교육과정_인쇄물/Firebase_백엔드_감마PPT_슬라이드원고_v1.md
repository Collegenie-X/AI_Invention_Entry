# 🔥 Firebase로 백엔드 서버 만들기 — 감마(Gamma) PPT 슬라이드 원고 v1

> **용도**: Gamma에 붙여 넣어 **약 50장(52장)** 짜리 수업 PPT를 만드는 원고
> **대상**: Firebase를 처음 보는 중학생 · 2시간 수업
> **바탕 자료**: [Firebase_백엔드_서버_만들기_2시간_수업자료_v2.md](Firebase_백엔드_서버_만들기_2시간_수업자료_v2.md) (코드 · 명령 · 활동지 전체는 이 문서에)
> **기준일**: 2026-11-21

---

## 0. 이 원고 쓰는 법 (Gamma에 넣기 전에 읽기 — 이 부분은 붙여 넣지 않는다)

### 0.1 슬라이드 한 장의 모양

모든 슬라이드는 `---` 줄로 나뉘고, 안은 항상 이 순서다.

| 칸 | 무엇 | 슬라이드에 보이나 |
|---|---|---|
| `## [N] 제목` | 슬라이드 제목 | ✅ |
| **핵심 한 줄** | 이 장에서 학생이 기억할 한 문장 | ✅ (크게) |
| 본문 | 짧은 글머리 · 표 · 단계 (3~5줄) | ✅ |
| 📐 **도식** | Gamma에서 고를 레이아웃과 상자 · 화살표 구조 | ✅ (도식으로 바꿔서) |
| 🎨 **이미지** | 장면 설명(한국어) + 이미지 생성 프롬프트(영어) | ❌ 이미지로만 쓰고 글은 지운다 |
| 🗣 **발표 메모** | 교사가 말할 한두 문장 | ❌ 발표자 메모로 옮긴다 |

### 0.2 Gamma에 넣는 순서

```mermaid
flowchart LR
  A["① 아래 '슬라이드 시작' 부터<br/>끝까지 복사"] --> B["② Gamma → 새로 만들기<br/>→ 텍스트 붙여넣기"]
  B --> C["③ 카드 나누기:<br/>'---' 기준 (카드별)"]
  C --> D["④ 텍스트는 그대로 두기<br/>(요약 · 늘리기 끄기)"]
  D --> E["⑤ 추가 지시에<br/>아래 문장 붙여넣기"]
  E --> F["⑥ 만든 뒤 장마다<br/>도식 · 이미지 점검"]
```

**⑤ Gamma 추가 지시(그대로 복사)**

```
각 카드의 "🎨 이미지" 부분의 Prompt 문장으로 그 카드의 이미지를 만들고, 🎨 부분의 글은 슬라이드에서 지워 주세요.
"🗣 발표 메모" 부분은 슬라이드에 보이지 않게 발표자 메모로 옮겨 주세요.
"📐 도식" 부분은 적힌 레이아웃(단계 · 순환 · 비교 · 표 · 트리)으로 바꿔 주세요.
글은 중학생이 읽기 쉽게 그대로 두고, 한 카드에 글이 넘치면 글자를 줄이지 말고 도식을 단순하게 해 주세요.
```

> Gamma의 메뉴 이름은 판마다 조금 다를 수 있다. 핵심은 **"`---`로 카드 나누기" + "텍스트 보존"** 두 가지다. 이미지가 마음에 안 들면 그 카드의 Prompt 문장을 Gamma 이미지 생성 칸에 직접 붙여 다시 만든다.

### 0.3 이미지 공통 규칙 (모든 Prompt에 이미 들어 있음)

| 규칙 | 이유 |
|---|---|
| 끝에 **`flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`** | 52장이 한 벌처럼 보이게 · AI 이미지 속 한글은 깨지므로 **글자 없이** |
| 등장인물은 **Korean middle school students** (교복 · 노트북) | 학생이 자기 이야기로 느끼게 |
| 실제 회사 **로고는 넣지 않는다** (불꽃 모양 · 로봇 · 서랍장 같은 **일반 아이콘**만) | 상표 문제 · 판이 바뀌어도 어색하지 않게 |
| 비유 캐릭터를 고정: 🔥 **주황 불꽃 요리사**(Firebase) · 🤖 **둥근 파란 로봇 셰프**(Claude) · 🗄 **민트색 서랍장**(Firestore) · 🎫 **노란 손목밴드**(토큰) | 장이 넘어가도 같은 그림말로 이어진다 |

### 0.4 52장 한눈에

| 파트 | 슬라이드 | 장 수 | 수업 시간 |
|---|---|---|---|
| 0 오프닝 | 1~3 | 3 | — |
| 1 도입 — 공유 주방 | 4~8 | 5 | 8분 |
| 2 왜 Firebase? | 9~15 | 7 | 10분 |
| 3 ★ DB 설계 | 16~26 | 11 | 15분 |
| 4 에뮬레이터 · 바이브 코딩 | 27~32 | 6 | 6분 |
| 5 만들기 1~3단계 | 33~37 | 5 | 29분 |
| 6 ★ 커스텀 코드 · 4~5단계 | 38~47 | 10 | 34분 |
| 7 틴스파크 투어 | 48~49 | 2 | 8분 |
| 8 마무리 | 50~52 | 3 | 5분 |

---
---

<!-- ▼▼▼ 슬라이드 시작 — 여기부터 끝까지 Gamma에 붙여 넣는다 ▼▼▼ -->

## [1] Firebase로 백엔드 서버 만들기

**핵심 한 줄**: 질문하면 AI가 답하고, **내 질문함에만** 저장되는 서버를 오늘 직접 만든다.

- 2시간 · Firebase를 처음 보는 친구도 OK
- 오늘의 세 질문: **왜 Firebase? · DB는 어떻게 설계? · 우리만의 규칙은 어디에?**

📐 **도식**: 없음 (표지 — 큰 제목 + 이미지)

🎨 **이미지**
- 장면: 노트북 앞 중학생 둘, 화면에서 질문 말풍선이 구름 위 주방으로 날아가 답 말풍선이 돌아온다
- Prompt: `Two Korean middle school students in school uniforms smiling at a laptop, a question speech bubble flying from the screen up to a cozy cloud kitchen run by a friendly orange flame chef, an answer bubble flying back, sense of discovery, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "오늘은 앱 뒤에 숨어 있는 '주방'을 직접 만들어 봅니다. 코드를 외우는 게 아니라, 그림으로 설명할 수 있으면 성공이에요."

---

## [2] 오늘 만드는 것 — 「질문함 서버」

**핵심 한 줄**: 학생 → 서버 → (회원 확인 · AI 답 · 저장) → 학생, 이 한 바퀴가 오늘의 전부다.

1. 학생이 **질문 + 손목밴드(토큰)** 를 보낸다
2. 서버가 **"너 누구야?"** 확인한다
3. **AI(Claude)** 에게 답을 받는다
4. **내 질문함**(DB)에 저장한다
5. 답을 돌려준다

📐 **도식**: 가운데 원형 허브(⚙️ 서버) + 주변 4개 상자 — 🧑‍🎓 학생 · 🔐 회원 확인 · 🤖 AI · 🗄 내 질문함. 화살표 ①~⑤ 번호를 붙인 **허브-앤-스포크** 레이아웃

🎨 **이미지**
- 장면: 가운데 톱니바퀴 요리사, 주위에 학생 · 손목밴드 확인 창구 · 로봇 셰프 · 서랍장이 둥글게 연결
- Prompt: `A central friendly orange flame chef holding a gear, connected by dotted arrows in a circle to four stations: a student with a laptop, a ticket checkpoint gate, a round blue robot chef, and a mint colored filing cabinet, simple system map, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "화살표 다섯 개만 기억하세요. 오늘 우리가 이 다섯 개를 하나씩 코드로 바꿉니다."

---

## [3] 오늘의 계단 — 한 단계 = 기능 하나 + 시험 하나

**핵심 한 줄**: 한 번에 다 만들지 않는다. 앞 계단이 되어야 다음 계단으로 간다.

| 계단 | 할 일 | 시험 |
|---|---|---|
| 0 | 📝 설계 (API 표 · DB 트리) | 짝과 맞춰 보기 |
| 1 | 🟢 서버 켜기 | 살아 있나? |
| 2 | 🗄 저장하고 꺼내기 | 화면에서 보이나? |
| 3 | 🔐 누가 보냈는지 알기 | 토큰 없으면 막히나? |
| 4 | 🤖 AI 답 저장 | 칸 3개가 있나? |
| 5 | 📦 내 것만 보이기 | 친구는 못 보나? |
| ⭐ | 나만의 규칙 (하루 5개) | 6번째는 막히나? |

📐 **도식**: 왼쪽 아래 → 오른쪽 위로 올라가는 **7칸 계단(단계)** 레이아웃, 칸마다 이모지 + 짧은 이름, 계단 옆에 작은 ✓ 표시

🎨 **이미지**
- 장면: 학생이 7칸 파스텔 계단을 오르며 칸마다 체크 표시, 꼭대기에 별
- Prompt: `A Korean middle school student climbing a staircase of seven pastel colored blocks, each block with a small check mark badge, a glowing star waiting at the top, step by step progress concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "막히면 계단 하나 아래로 내려가서 확인하면 됩니다. 그래서 계단마다 시험이 있어요."

---

## [4] '보내기'를 누르면 글은 어디로 갈까?

**핵심 한 줄**: 앱 뒤에는 **저장하는 곳 · 나인지 확인하는 곳 · 답을 만드는 곳**이 있다.

- 내일 **다른 폰**으로 로그인해도 내 질문이 보이는 이유는?
- 친구 폰에서는 **내 질문이 안 보이는** 이유는?
- 답은 **누가** 만들까?

📐 **도식**: 물음표 3개를 각각 상자에 담은 **3칸 박스 그리드** → 아래에 정답 칸 3개(🗄 DB · 🔐 회원 · ⚙️ 서버)가 하나씩 열리는 구조

🎨 **이미지**
- 장면: 폰 화면의 '보내기' 버튼에서 종이비행기가 보이지 않는 문 너머로 날아가는 모습, 물음표 세 개
- Prompt: `A smartphone with a big send button, a paper airplane flying out of the screen toward a mysterious door slightly open with warm light inside, three floating question marks, curiosity mood, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "학생 답을 칠판에 모은 뒤 세 묶음 — 저장 · 확인 · 답 만들기 — 로 나눠 주세요."

---

## [5] 식당으로 보면 — 홀과 주방

**핵심 한 줄**: 눈에 보이는 **홀 = 프런트엔드**, 보이지 않는 **주방 = 백엔드**.

| 🍽 홀 (프런트엔드) | 👨‍🍳 주방 (백엔드) |
|---|---|
| 손님 = 앱 · 브라우저 | 주문 창구 = API 주소 |
| 메뉴판 · 버튼 | 문지기 = 회원 확인 |
| 주문서를 낸다 | 냉장 서랍장 = DB |
| 요리를 받는다 | 외부 셰프 = AI |

📐 **도식**: 가운데 벽으로 나뉜 **2단 비교** 레이아웃 — 왼쪽 홀, 오른쪽 주방. 벽에 작은 창(주문 창구)과 화살표 "주문서(JSON) →" · "← 요리(JSON)"

🎨 **이미지**
- 장면: 식당 단면도 — 왼쪽은 밝은 홀에 손님 학생, 오른쪽은 주방에 불꽃 요리사 · 서랍장 · 로봇 셰프, 사이 창구로 주문서가 오감
- Prompt: `Cutaway view of a small restaurant split in two halves, left side a bright dining hall with a student customer holding an order slip, right side a kitchen with an orange flame chef, a mint filing cabinet as a fridge and a round blue robot chef, a service window between them passing a paper order, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "오늘 우리는 주방 쪽만 만듭니다. 손님 대신 curl이라는 명령으로 주문을 넣어요."

---

## [6] 식당 말 ↔ 서버 말 짝 맞추기

**핵심 한 줄**: 어려운 서버 낱말은 전부 식당 낱말로 바꿀 수 있다.

| 식당 | 서버 세계 | 한 줄 |
|---|---|---|
| 손님 | 클라이언트 | 요청을 보내는 쪽 |
| 주문서 | 요청 · JSON | 정해진 모양으로 적은 부탁 |
| 주문 창구 | API | 주소마다 받는 주문이 정해져 있다 |
| 손목밴드 | 토큰 | "이 사람은 회원 민지" 증명 |
| 서랍 · 카드 | 컬렉션 · 문서 | DB 안의 칸 |
| 요리 + 쪽지 | 응답 + 상태 코드 | 200 성공 · 401 회원 아님 · 404 없음 |

📐 **도식**: 왼쪽 열(식당 아이콘) ↔ 오른쪽 열(서버 아이콘)을 선으로 잇는 **짝 맞추기 표** 레이아웃

🎨 **이미지**
- 장면: 왼쪽에 식당 물건(주문서 · 손목밴드 · 서랍), 오른쪽에 컴퓨터 물건(JSON 문서 · 열쇠 카드 · 폴더)이 점선으로 짝지어짐
- Prompt: `Two columns of friendly icons connected by dotted lines like a matching game, left column restaurant items: order slip, yellow wristband, drawer, plate with a note; right column computer items: document with curly braces, key card, folder, envelope with a check mark, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "수업 내내 막히면 '이건 식당에서 뭐였지?'라고 물어보세요."

---

## [7] Firebase = "공유 주방"

**핵심 한 줄**: Firebase는 **주방 설비를 빌려주고**, 우리는 **요리법(규칙)** 만 쓴다.

- 식당을 직접 지으면: 건물 · 전기 · 가스 · 냉장고 · 출입 관리 · 청소를 **전부 내가**
- 공유 주방에 들어가면: 설비는 **건물이**, 나는 **요리만**
- 요리법 = 우리 서비스만의 규칙 = **커스텀 코드**

📐 **도식**: 큰 건물 상자(🏢 Firebase가 해 주는 것: 출입증 · 서랍장 · 전기 · 금고) 안에 작은 가게 상자(👩‍🍳 우리가 짜는 것: 메뉴 · 규칙 · AI 부르기) — **포함 관계(상자 안 상자)** 레이아웃

🎨 **이미지**
- 장면: 큰 공유 주방 건물 안에 여러 작은 부스, 그중 한 부스에서 학생 요리사가 레시피 카드를 들고 있음
- Prompt: `A large bright shared kitchen building seen from the side with several small cooking booths inside, the building provides pipes, power cables, fridges and a safe, in one booth a Korean student chef proudly holds a recipe card, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "오늘의 한 줄을 같이 읽어 봅시다. 설비는 빌리고, 요리법은 우리가."

---

## [8] Firebase 부품 4개

**핵심 한 줄**: 오늘 쓰는 Firebase 부품은 딱 4개다.

| 부품 | 이름 | 비유 | 하는 일 |
|---|---|---|---|
| ⚙️ | Cloud Functions | 요리사 | 우리 규칙(커스텀 코드)을 실행 |
| 🔐 | Authentication | 출입증 발급소 | 가입 · 로그인 · 토큰 발급 |
| 🗄 | Firestore | 서랍장 | 데이터 저장 |
| 🧪 | 에뮬레이터 | 연습 주방 | 위 셋을 내 컴퓨터에서 공짜로 |

📐 **도식**: **2×2 카드 그리드**, 카드마다 큰 아이콘 + 이름 + 비유 한 단어

🎨 **이미지**
- 장면: 네 개의 둥근 카드 — 톱니 요리사, 출입증 창구, 민트 서랍장, 장난감 같은 연습 주방
- Prompt: `Four rounded cards in a 2 by 2 grid, card one an orange flame chef with a gear, card two a ticket booth issuing a yellow wristband, card three a mint colored filing cabinet, card four a small toy practice kitchen on a laptop screen, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "에뮬레이터 덕분에 오늘은 계정도 돈도 필요 없어요."

---

## [9] 서버를 직접 지으면 — 할 일 9가지

**핵심 한 줄**: 기존 방식은 **요리 전에 할 일**이 너무 많다.

1. 서버 컴퓨터 빌리기
2. 운영체제 · 프로그램 설치
3. DB 설치 · 표 만들기
4. 회원가입 · 비밀번호 암호화 직접 만들기
5. **API 코드 쓰기** ← 진짜 하고 싶은 일
6. 보안 인증서(HTTPS) · 주소
7. 24시간 켜 두기
8. 사람이 늘면 컴퓨터 늘리기
9. 백업 · 보안 업데이트

📐 **도식**: 세로로 긴 **9칸 단계(체크리스트)**, 5번만 주황색 강조, 나머지는 회색

🎨 **이미지**
- 장면: 학생 한 명이 공구 · 전선 · 서버 상자 · 자물쇠 더미에 둘러싸여 지친 표정, 손에 작은 레시피 카드
- Prompt: `A tired Korean student surrounded by a pile of tools, tangled cables, server boxes, padlocks and a long checklist scroll, holding a tiny recipe card, humorous overwhelmed mood, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "틴스파크도 처음엔 이 방식(Django)으로 만들었어요. 9개 중 우리가 진짜 하고 싶은 건 하나뿐이죠."

---

## [10] Firebase로 지으면 — 할 일 4가지

**핵심 한 줄**: 설비 관리는 사라지고, **진짜 고민할 일(규칙 · 설계)** 만 남는다.

1. 프로젝트 만들기 · 로그인 방법 켜기
2. 서랍장(Firestore) 만들기 — 서울
3. **함수 코드 쓰기 = 커스텀 코드**
4. `firebase deploy` 한 줄

📐 **도식**: 짧은 **4칸 가로 화살표 단계**, 3번 강조. 옆에 작게 [9] 장의 9칸을 회색으로 두어 **길이 비교**

🎨 **이미지**
- 장면: 같은 학생이 가벼운 가방 하나만 메고 4칸 징검다리를 가볍게 건너는 모습
- Prompt: `The same Korean student happily hopping across four pastel stepping stones over a small stream, carrying only a light backpack and a recipe card, relaxed confident mood, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "[9]의 5번과 여기 3번은 같은 일입니다. 그 일만 남았어요."

---

## [11] 비교표 — 기존 서버 vs Firebase

**핵심 한 줄**: 가장 큰 차이는 **"내가 관리하느냐, 빌려 쓰느냐"**.

| 비교 | 🏗 기존 서버 | 🔥 Firebase |
|---|---|---|
| 서버 컴퓨터 | 내가 관리 | Google이 관리 (서버리스) |
| 켜진 시간 | 24시간 | 요청 올 때만 깨어남 |
| 사람이 늘면 | 내가 늘림 | 자동으로 늘어남 |
| DB 모양 | 엑셀 같은 표 | 서랍 속 카드(JSON) |
| 회원 기능 | 직접 만듦 | 기본 제공 |
| 요금 | 매달 고정 | 쓴 만큼 |
| 연습 | DB까지 설치 | 에뮬레이터 한 줄 |

📐 **도식**: **2열 비교 표**, 왼쪽 열 회색 톤 · 오른쪽 열 주황 톤, 행마다 작은 아이콘

🎨 **이미지**
- 장면: 왼쪽은 무거운 벽돌집을 직접 짓는 사람, 오른쪽은 열쇠 하나로 깔끔한 공유 공간에 들어가는 사람
- Prompt: `Split comparison scene, left side a person building a heavy brick house alone with tools, right side a person walking into a neat shared workspace with a single key, clear contrast, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "표를 다 외울 필요는 없어요. '관리 vs 빌려 쓰기'만 기억하세요."

---

## [12] 늘 켜진 가게 vs 부르면 오는 요리사

**핵심 한 줄**: Cloud Functions는 **손님이 올 때만 깨어나는** 요리사다.

- 🏗 기존: 손님이 0명이어도 **가게 불은 24시간** 켜져 있다
- 🔥 Firebase: 주문이 오면 요리사가 **깨어나고**, 많아지면 **여러 명**이 되고, 없으면 **잠든다** 💤
- 그래서 작은 서비스 · 학생 프로젝트에 **돈이 적게** 든다

📐 **도식**: **2단 비교** — 왼쪽 "🖥 1대 · 24시간 켜짐", 오른쪽 "요청1 → 요리사 깨어남 / 요청2 → 요리사 하나 더 / 요청 없음 → 💤"

🎨 **이미지**
- 장면: 왼쪽은 한밤중에 텅 빈 가게에 불이 환하게 켜져 있음, 오른쪽은 벨이 울리자 침대에서 일어나는 불꽃 요리사들
- Prompt: `Split scene at night, left side an empty shop with all lights on and nobody inside, right side small orange flame chefs sleeping in tiny beds, one waking up when a bell rings with an order ticket, playful contrast, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "이걸 '서버리스'라고 불러요. 서버가 없는 게 아니라, 우리가 신경 쓸 필요가 없다는 뜻이에요."

---

## [13] Firebase도 잘 못하는 것

**핵심 한 줄**: 좋은 개발자는 **도구가 틀리는 조건**도 안다.

| 약점 | 쉬운 뜻 | 우리는? |
|---|---|---|
| 복잡한 계산 · 검색 약함 | 표 두 개 이어 붙이기(JOIN)가 없다 | **읽을 모양대로** 저장 → 설계가 중요 |
| 읽은 만큼 돈 | 카드 1장 읽을 때마다 센다 | 필요한 만큼만 (최신 20개) |
| 처음 깨어날 때 느림 | 1~2초 | 질문함엔 괜찮다 |
| 잘못 짜면 요금 폭탄 | 한도 없는 AI 호출 | **하루 한도** 규칙 |

📐 **도식**: 경고 삼각형 아이콘 4개가 줄지어 있고 각각 아래에 "→ 해결" 상자가 붙은 **문제→해결 2줄** 레이아웃

🎨 **이미지**
- 장면: 불꽃 요리사가 돋보기로 작은 경고 표지판 네 개를 살피며 메모하는 모습
- Prompt: `An orange flame chef character holding a magnifying glass inspecting four small yellow warning signs on a table, taking notes on a clipboard, thoughtful honest mood, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "첫 번째 약점 때문에 오늘 DB 설계를 15분이나 해요. 다음 파트로 이어집니다."

---

## [14] 틴스파크는 어떤 길로 Firebase에 왔나

**핵심 한 줄**: 실제 서비스도 **작게 시작해서 바꿔 가며** 지금의 모습이 됐다.

1. **v0 브라우저만** — 기록이 그 기기에만, 키 노출 걱정
2. **v1 Django 서버** — 키를 서버로 옮김 (Python · SQLite)
3. **설계 검토** — PostgreSQL 등 여러 안 비교
4. **v2 Firebase (지금)** — 회원 · DB · 함수 · 매일 자동 정리를 한 프로젝트에서, 서울 리전

📐 **도식**: 왼쪽→오른쪽 **4칸 타임라인**, 마지막 칸에 🔥 깃발

🎨 **이미지**
- 장면: 작은 텐트 → 오두막 → 설계도 펼친 책상 → 밝은 건물, 길을 따라 걷는 학생 팀
- Prompt: `A winding path timeline with four stops: a tiny tent, a small wooden cabin, a desk with blueprints spread out, and a bright modern building with a small orange flame flag, a team of students walking along the path, growth journey, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "처음부터 완벽하게 고르지 않아도 돼요. 필요할 때 옮기는 것도 개발입니다."

---

## [15] 언제 Firebase를 고를까? — 고르기 순서도

**핵심 한 줄**: "회원이 필요하고 · 사람별로 쌓아 보여 주면 되고 · 관리할 사람이 없다" → **Firebase**.

1. 로그인이 필요해? → 아니오: 웹페이지만으로 충분할 수도
2. 사람별 · 시간순 저장이면 충분해? → 아니오(복잡한 통계가 핵심): SQL DB 서버
3. 서버를 관리할 사람이 있어? → 없음 · 작은 팀 · 학생: **🔥 Firebase**

📐 **도식**: 마름모 질문 3개가 아래로 이어지는 **예/아니오 순서도(결정 트리)**, 마지막 초록 상자 "Firebase 추천"

🎨 **이미지**
- 장면: 갈림길 표지판 앞에서 지도를 보는 학생, 한쪽 길 끝에 주황 불꽃 깃발
- Prompt: `A Korean student standing at a crossroads with three signposts without words, holding a map, one path leading to a hill with a small orange flame flag, decision making mood, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "짝 토론 1분 — 우리 반 급식 투표 앱이라면 Firebase가 맞을까요? 근거 하나씩."

---

## [16] 개발 과정 한 바퀴

**핵심 한 줄**: 만들기 전에 **그린다**. 설계는 코드의 정답지다.

1. 요구사항 — 누가 · 무엇을 · 왜?
2. **설계** — API 표 · DB 트리 ★
3. 만들기 — 한 단계씩
4. 시험 — 안 되면 3으로
5. 배포 — 친구도 쓰게
6. 운영 — 고칠 것 발견 → 1로

📐 **도식**: 6칸 **순환(사이클)** 레이아웃, 2번 '설계'를 크게 강조, 4→3 되돌이 화살표

🎨 **이미지**
- 장면: 둥근 트랙 위 여섯 정거장, 그중 설계도 정거장에 학생들이 모여 그림을 그림
- Prompt: `A circular track with six small stations like a board game, one station highlighted where students gather around a big blueprint drawing, other stations show building blocks, a magnifying glass, a rocket and a chart, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "그리는 시간을 아끼면 고치는 시간이 두 배가 돼요."

---

## [17] 요구사항 — 사용자 이야기 4줄

**핵심 한 줄**: 한 줄 이야기마다 **설계에 남는 것**이 생긴다.

| 나는 … | … 하고 싶다 | → 설계에 남는 것 |
|---|---|---|
| 학생 | 질문하고 답 받기 | 질문 보내기 창구 |
| 학생 | 내 질문 다시 보기 | 시간 칸(createdAt) |
| 학생 | 친구가 내 질문을 못 보게 | **내 서랍 경로** |
| 선생님 | 하루 5개까지만 | 오늘 사용량 카드 |

📐 **도식**: 왼쪽 말풍선 4개 → 오른쪽 설계 부품 4개로 화살표가 이어지는 **변환(왼→오른) 레이아웃**

🎨 **이미지**
- 장면: 학생 셋과 선생님이 각자 말풍선을 들고, 말풍선이 설계도 부품으로 바뀌어 블록처럼 쌓임
- Prompt: `Three Korean students and a teacher each holding an empty speech bubble, the bubbles transform along arrows into puzzle blocks stacking into a blueprint, idea to design concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "짝과 다섯 번째 이야기를 하나 더 만들어 보세요. 예: '질문을 지우고 싶다'."

---

## [18] API 설계 — 메서드는 동사, 경로는 명사

**핵심 한 줄**: `동사 + 명사` = 주문 창구 하나. 결과는 **세 자리 쪽지(상태 코드)** 로 온다.

| 동사 | 뜻 | 예 |
|---|---|---|
| GET | 보기 | 내 질문 목록 보기 |
| POST | 새로 만들기 | 질문 보내기 |
| PUT · PATCH | 정하기 · 일부 고치기 | 닉네임 · 👍 |
| DELETE | 지우기 | 질문 지우기 |

쪽지: **200** 성공 · **201** 만들었어 · **400** 주문서 잘못 · **401** 회원 아님 · **404** 없음 · **429** 너무 많이

📐 **도식**: 위쪽 **동사 카드 4장**, 아래쪽 **신호등 색 쪽지 줄**(초록 2xx · 노랑 4xx)

🎨 **이미지**
- 장면: 동작 그림이 그려진 네 개의 버튼(눈 · 플러스 · 연필 · 휴지통)과, 초록 · 노랑 쪽지가 꽂힌 메모판
- Prompt: `Four big friendly buttons with simple icons: an eye, a plus sign, a pencil and a trash can, below them a corkboard with small green and yellow sticky notes, clean interface concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "활동지 ①의 빈칸 표를 채워 봅시다. 4번 질문 보내기는 성공 코드가 몇일까요? (201)"

---

## [19] Firestore는 어떻게 저장할까? — 엑셀표 vs 서랍장

**핵심 한 줄**: 기존 DB는 **엑셀 표**, Firestore는 **서랍 속 카드**다.

| Firestore 말 | 비유 | 엑셀로 치면 |
|---|---|---|
| 컬렉션 | 📁 서랍 | 시트 |
| 문서 | 📄 카드 한 장 | 한 줄 |
| 필드 | 카드 속 칸 | 한 칸 |
| 하위 컬렉션 | 카드 안의 작은 서랍 | (엑셀엔 없음!) |

📐 **도식**: **2단 비교** — 왼쪽 격자 표(줄 · 칸), 오른쪽 서랍 → 카드 → 작은 서랍 → 카드로 내려가는 **트리**

🎨 **이미지**
- 장면: 왼쪽에 초록 격자 스프레드시트, 오른쪽에 민트 서랍장에서 카드가 나오고 그 카드 안에서 또 작은 서랍이 나옴
- Prompt: `Split comparison, left side a green grid spreadsheet like a table, right side a mint colored filing cabinet with a drawer open showing index cards, one card opening to reveal a tiny drawer with more cards inside, nested storage concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "카드 안에 또 서랍을 넣을 수 있다는 게 Firestore의 특별한 점이에요."

---

## [20] 경로 읽는 법 — 홀수 칸은 서랍, 짝수 칸은 카드

**핵심 한 줄**: `users / 민지 / questions / 질문1` → **서랍 / 카드 / 서랍 / 카드**.

| 경로 | 칸 수 | 무엇 |
|---|---|---|
| `users` | 1 (홀수) | 📁 서랍 |
| `users/민지` | 2 (짝수) | 📄 카드 |
| `users/민지/questions` | 3 (홀수) | 📁 서랍 |
| `users/민지/questions/질문1` | 4 (짝수) | 📄 카드 |

📐 **도식**: 한 줄 **경로 띠** 위에 📁 📄 📁 📄 아이콘이 번갈아 올라간 **가로 4칸 단계**

🎨 **이미지**
- 장면: 서랍과 카드가 번갈아 놓인 징검다리를 손가락으로 하나씩 짚어 가는 모습
- Prompt: `A row of four stepping tiles alternating between a drawer icon and a card icon, a cartoon hand pointing and counting along them, rhythmic pattern concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "/로 잘라서 세어 보세요. 홀수면 서랍, 짝수면 카드."

---

## [21] 카드 칸에 넣을 수 있는 값

**핵심 한 줄**: 칸에는 **글 · 숫자 · 참거짓 · 목록 · 묶음 · 시각**을 넣는다.

| 종류 | 예 | 질문함에서 |
|---|---|---|
| 글 | "화분 흙이…" | 질문 · 답 |
| 숫자 | 5 | 오늘 질문 수 |
| 참/거짓 | true | 👍 도움 됐나 |
| 목록 | ["토양 수분", "기준값"] | 키워드 |
| 묶음 | { 프로젝트 3, 질문 41 } | 통계 |
| 시각 | 저장한 때 | createdAt |

📐 **도식**: **6칸 아이콘 그리드** (Aa · 123 · ✔✘ · ☰ · { } · ⏰)

🎨 **이미지**
- 장면: 카드 한 장에 여섯 개의 작은 칸이 있고 칸마다 다른 모양의 물건(글자 블록 · 숫자 주사위 · 스위치 · 줄 목록 · 상자 · 시계)
- Prompt: `One large index card divided into six small compartments, each holding a different object: alphabet blocks shape without letters, a dice, a toggle switch, a stacked list, a small box, and a clock, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "질문 카드 한 장에 이 중 다섯 종류가 다 들어가요."

---

## [22] ★ DB 설계 순서도 — "화면에서 거꾸로" 6단계

**핵심 한 줄**: SQL은 "무엇을 저장할까"부터, Firestore는 **"무엇을 보여 줄까"** 부터.

1. 화면 목록 쓰기
2. 화면마다 **무엇을 읽나** 쓰기
3. **주인** 정하기 — 누구 것?
4. **경로 트리** 그리기 — 주인 있으면 `users/{uid}/…`
5. 카드 칸 정하기 — 예시 카드 한 장
6. 점검 — 남의 것이 보일 길? 계속 커지는 목록? → 있으면 4로

📐 **도식**: 위→아래 **6칸 순서도**, 6번 마름모에서 4번으로 되돌아가는 화살표

🎨 **이미지**
- 장면: 학생이 화면 스케치에서 출발해 거꾸로 화살표를 따라 서랍장 설계도에 도착
- Prompt: `A Korean student holding a phone screen sketch, following a reverse arrow path backward through six small milestones to a blueprint of a mint filing cabinet, design from the screen backward concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "Firestore는 이어 붙이기가 없어서, 화면에 보여 줄 모양 그대로 저장해 둬야 해요."

---

## [23] 질문함 설계 결과 — 경로 트리

**핵심 한 줄**: 개인 데이터는 **전부 `users/{내 uid}` 아래**에 있다.

- 📁 guestbook — 연습용, 모두의 것
- 📁 users
  - 📄 민지 — 닉네임 · 이메일
    - 📁 questions → 📄 질문 카드 (질문 · 답 · 되묻기 · 키워드 · 시각 · 👍)
    - 📁 usage → 📄 2026-11-21 (오늘 질문 수)
  - 📄 준이 → 📁 questions · 📁 usage

📐 **도식**: 위→아래 **트리(조직도)** 레이아웃, 민지 가지는 주황, 준이 가지는 파랑

🎨 **이미지**
- 장면: 서랍장이 나무처럼 가지를 뻗고, 각 가지 끝에 학생 이름표 없는 얼굴 카드와 작은 서랍들
- Prompt: `A friendly tree whose branches are made of drawers and index cards, two main branches each ending with a different student avatar card, each avatar branch holding two small drawers, organized family tree style, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "트리를 공책에 따라 그리고, 질문 카드에 칸 하나를 더 넣는다면 뭘 넣을지 적어 보세요."

---

## [24] 나쁜 설계 ① — 한 서랍에 모두 넣기

**핵심 한 줄**: 한 서랍에 섞어 두면 **실수 한 번에 모두의 질문이 보인다.**

| ❌ 한 서랍 + 주인 칸 | ✅ 사람마다 서랍 |
|---|---|
| 볼 때마다 "주인=나" 조건을 꼭 붙여야 | 내 서랍만 연다 |
| 조건을 빠뜨리면 **전부 보임** 😱 | 실수해도 내 서랍 밖으로 못 나감 |
| 탈퇴 때 골라 지우기 | 서랍 통째로 지우기 |

📐 **도식**: **2단 비교** — 왼쪽 큰 상자 하나에 색 다른 카드가 뒤섞임(빨간 ✕), 오른쪽 이름별 상자 두 개에 같은 색 카드끼리(초록 ✓)

🎨 **이미지**
- 장면: 왼쪽은 여러 색 카드가 한 바구니에 뒤죽박죽, 오른쪽은 색깔별 서랍에 가지런히
- Prompt: `Split comparison, left side one big basket overflowing with mixed colored cards in chaos with a small red cross, right side neat separate drawers each holding cards of one color with a small green check, organization concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "보안은 코드 한 줄이 아니라 **서랍을 나누는 설계**에서 생겨요."

---

## [25] 나쁜 설계 ② ③ — 끝없는 목록 · 이메일 이름표

**핵심 한 줄**: 계속 쌓이는 건 **작은 서랍**에, 이름표는 **바뀌지 않는 번호(uid)** 로.

| ❌ 나쁜 설계 | 문제 | ✅ 좋은 설계 |
|---|---|---|
| 회원 카드 안 **목록에** 질문 300개 | 카드 한 장 최대 1MB · 통째로 읽어야 | `questions` **하위 서랍** |
| 이메일을 카드 이름표로 | 이메일이 바뀌면 이사 · 개인정보 노출 | **uid** 이름표 |

📐 **도식**: 두 줄짜리 **문제 → 해결** 레이아웃. 1줄: 터질 듯한 두꺼운 카드 → 작은 서랍. 2줄: 봉투 이름표 → 번호표

🎨 **이미지**
- 장면: 너무 많이 붙인 메모로 터질 것 같은 카드 한 장과, 옆에 깔끔한 작은 서랍; 아래에는 편지봉투 라벨이 번호 라벨로 바뀌는 모습
- Prompt: `Top row: one index card bursting with too many stacked sticky notes next to a tidy small drawer neatly holding them; bottom row: an envelope shaped label transforming along an arrow into a simple number tag, before and after concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "uid는 회원마다 평생 그대로인 번호예요. 이메일은 바뀔 수 있죠."

---

## [26] ★ DB 설계 규칙 8가지

**핵심 한 줄**: 이 8장만 지키면 Firestore 설계가 무너지지 않는다.

1. 주인 있는 데이터는 **`users/{uid}` 아래**
2. 계속 쌓이면 **작은 서랍**(하위 컬렉션)
3. 한 화면에 함께 보이는 건 **한 카드에**
4. 정렬할 **시간 칸** 꼭 넣기
5. 숫자 세기는 **트랜잭션 · 더하기**
6. 하루 한 장이면 **이름표를 내가**(날짜)
7. 비밀번호 · 키는 **DB에 안 넣기**
8. 모두의 설정은 **config 카드 한 장**

📐 **도식**: **2×4 카드 그리드**, 카드마다 번호 + 아이콘 + 4~6자 요약

🎨 **이미지**
- 장면: 여덟 장의 트럼프 카드처럼 펼쳐진 규칙 카드, 각 카드에 작은 그림(서랍 · 나무 · 화면 · 시계 · 계산기 · 달력 · 자물쇠 · 톱니)
- Prompt: `Eight playing cards fanned out on a table, each card shows one simple icon: a drawer, a small tree, a screen, a clock, a calculator, a calendar, a padlock and a gear, rule card collection concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "틴스파크도 이 8가지를 다 지켜요. 뒤에서 실제 모습으로 확인합니다."

---

## [27] 에뮬레이터 = 연습 주방

**핵심 한 줄**: 시험한 **다음에** 개발하는 게 아니다. **내 컴퓨터에서 만들기 ↔ 시험을 반복**하고, 다 되면 배포한다.

- 💻 **연습 주방 (localhost)**: 만들고 · 맛보고 · 고치기를 수십 번
- ☁️ **진짜 가게 (배포)**: 레시피가 완성되면 한 번에 올린다
- 고칠 게 생기면 → 다시 연습 주방으로

📐 **도식**: 왼쪽 큰 상자 안에 **만들기 ⇄ 시험 순환 화살표**, 오른쪽으로 "다 됐다! → 배포" 화살표, 진짜 가게에서 다시 연습 주방으로 돌아오는 점선 — **순환 + 화살표** 레이아웃

🎨 **이미지**
- 장면: 노트북 안 작은 연습 주방에서 학생이 맛보고 고치는 중, 그 옆 구름 위에 진짜 가게가 기다림
- Prompt: `A tiny practice kitchen inside a laptop screen where a Korean student chef tastes soup and adjusts a recipe, circular arrows around them showing repetition, beside it a real shop sitting on a cloud waiting with its door open, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "연습 주방에서 태워도 손님은 아무도 몰라요. 그래서 마음껏 실수해도 됩니다."

---

## [28] 내 컴퓨터(localhost) vs 진짜 Firebase

**핵심 한 줄**: **코드는 똑같고, 주소만 다르다.**

| | 💻 에뮬레이터 | ☁️ 진짜 Firebase |
|---|---|---|
| 어디서 | 내 컴퓨터 | Google 데이터센터(서울) |
| 데이터 | 끄면 사라짐 | 계속 남음 |
| 돈 · 계정 | 0원 · 계정 없음 | Google 계정 · 쓴 만큼 |
| 고치면 | 저장 즉시 반영 | 다시 배포 |
| 코드 | **같음** | **같음** |

📐 **도식**: **2열 비교 표**, 마지막 '코드' 행은 두 칸을 하나로 합쳐 "같음 ✅" 강조

🎨 **이미지**
- 장면: 같은 레시피 카드 한 장이 노트북과 구름 위 건물 양쪽을 잇는 다리 위에 놓여 있음
- Prompt: `One identical recipe card resting on a bridge connecting a laptop on the left and a building on a cloud on the right, the only difference is a small signpost changing color, same code different address concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "에뮬레이터가 서버 코드에게 'DB는 내 컴퓨터에 있어'라고 몰래 알려 줘서, 코드를 안 고쳐도 돼요."

---

## [29] 설치 6단계 (선생님이 미리)

**핵심 한 줄**: 한 번만 깔면 된다. 수업 시간엔 **확인만**.

1. **Node.js 22** — 서버 코드 엔진 (`node -v`)
2. **Java 21** — 서랍장 연습판이 Java로 돈다 (`java -version`)
3. **Git Bash** — Windows만
4. **꾸러미 도구** — `npm install`
5. **Firebase CLI** — `npx -y firebase-tools --version`
6. **(선택) AI 코딩 도구** — Claude Code · Cursor 등

⚠️ `npx firebase` ❌ → `npx firebase-tools` ✅

📐 **도식**: 가로 **6칸 화살표 단계**, 칸마다 부품 아이콘, 끝에 "준비 완료 ✓" 깃발. 아래쪽에 빨간 테두리 경고 띠 한 줄

🎨 **이미지**
- 장면: 공구함에서 부품 여섯 개를 차례로 꺼내 노트북에 끼워 넣는 학생
- Prompt: `A Korean student taking six pastel colored puzzle pieces one by one from a toolbox and fitting them into a laptop, a small finish flag at the end, setup checklist concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "'npx firebase'라고 치면 다른 꾸러미를 찾아서 오류가 나요. 꼭 firebase-tools."

---

## [30] 실행 — 에뮬레이터 켜기

**핵심 한 줄**: 명령 한 줄 → **All emulators ready!** 가 보이면 시작.

```
cd askbox_실습꾸러미
npx -y firebase-tools emulators:start
```

| 화면에 보이는 줄 | 뜻 |
|---|---|
| `demo project "demo-askbox"` | 연습 전용 — 진짜에 안 닿음 |
| `Watching ".../functions"` | 저장하면 **자동으로 다시 읽음** |
| `All emulators ready!` | 이제 요청을 보내도 된다 |

- 브라우저 `127.0.0.1:4000` → 서랍장을 **눈으로** 확인

📐 **도식**: 왼쪽 검은 **터미널 창 모양 상자**(명령 두 줄), 오른쪽 **3단 체크 목록**. 아래 작은 브라우저 창 아이콘

🎨 **이미지**
- 장면: 어두운 터미널 창에 초록 체크 표시가 차례로 켜지고, 옆 브라우저 창에 서랍장 그림이 나타남
- Prompt: `A dark terminal window with three green check marks lighting up one after another, next to it a browser window showing a mint filing cabinet dashboard, a student pressing a big start button, launch moment, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "이 창은 수업 끝까지 켜 둡니다. 끄면 연습 데이터가 사라져요."

---

## [31] ★ 바이브 코딩 순환 6칸 — AI와 함께 만드는 법

**핵심 한 줄**: AI는 **빨리 쓰는 짝**, **확인은 내가**.

1. **설계 붙이기** — 규칙 파일 · API 표 · DB 트리를 AI에게
2. **한 단계만 부탁** — "2단계만 해 줘"
3. **읽기** — 고친 줄을 읽고 "왜?" 묻기
4. **자동 반영** — 저장하면 에뮬레이터가 다시 읽음
5. **기본 시험** — 되는지 한 번 · 막히는지 한 번
6. **통과?** → 저장점(git commit) → 다음 단계 / 아니면 오류를 AI에게 → 3으로

📐 **도식**: 6칸 **순환(사이클)** 레이아웃, 6번에서 "아니오 → 3" 안쪽 짧은 화살표, "예 → 2" 바깥 화살표

🎨 **이미지**
- 장면: 학생과 파란 로봇이 나란히 앉아 코딩, 학생은 돋보기로 확인, 둘 주위를 6개 아이콘이 원을 그리며 돎
- Prompt: `A Korean student and a round blue robot sitting side by side at a desk coding together, the robot typing fast, the student checking with a magnifying glass, six small icons orbiting them in a circle: blueprint, chat bubble, open book, refresh arrows, test tube, save flag, teamwork concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "AI가 '됐어요'라고 해도 믿지 말고, 에뮬레이터로 확인한 것만 믿어요."

---

## [32] 프롬프트 카드 · 바이브 코딩 약속 7

**핵심 한 줄**: 좋은 부탁 = **무엇을 · 어디에 · 어떤 규칙으로 · 어떻게 시험할지**.

**부탁 예시 (4단계)**
> "4단계만: 질문 보내기 창구를 6칸 틀 주석으로. AI 답은 정해진 양식 3칸으로, 저장은 내 서랍에. 되는 시험 · 막히는 시험 명령도 알려 줘."

**약속 7**: ① 설계 먼저 ② 한 번에 한 단계 ③ 읽고 저장 ④ "됐어요"는 시험으로 ⑤ 막혀야 할 것도 한 번 ⑥ 키 · 개인정보는 AI 창에 ❌ ⑦ 통과하면 저장점

📐 **도식**: 위쪽 **말풍선 카드 1장**(부탁 예시), 아래 **7칸 배지 줄**(번호 + 아이콘)

🎨 **이미지**
- 장면: 학생이 로봇에게 깔끔하게 정리된 주문서 카드를 건네고, 벽에 일곱 개의 둥근 배지가 붙어 있음
- Prompt: `A Korean student handing a neatly organized order card to a round blue robot, on the wall behind them seven round pastel badges with simple icons like a blueprint, a single step, an eye, a test tube, a shield, a lock and a flag, clear communication concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "약속 7개를 칠판에 붙여 두고, 막힐 때마다 몇 번을 안 지켰는지 확인해요."

---

## [33] 1단계 — 서버 켜기

**핵심 한 줄**: "살아 있니?" 하고 물으면 **"응!"** 하고 답하는 창구 하나.

- 가게를 연다 (Express)
- **"영업 중?" 창구**를 만든다 (`GET /health`)
- 가게 전체를 Firebase 함수 하나로 입점 (`exports.api`)
- 시험: 보내면 → `{"ok":true}`

📐 **도식**: 짧은 **시퀀스(왕복 화살표)** — 🧑‍🎓 → "살아 있니?" → ⚙️ / ⚙️ → "응! ok" → 🧑‍🎓

🎨 **이미지**
- 장면: 가게 문에 '영업 중' 표시 대신 초록 불빛이 켜지고, 불꽃 요리사가 창문으로 손을 흔듦
- Prompt: `A small shop front with a glowing green light above the door, an orange flame chef waving happily from the service window toward a student knocking, open for business concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "함수를 내보내는 두 줄은 파일 맨 아래 한 번만. 앞으로 코드는 그 위에 이어 붙여요."

---

## [34] 2단계 — 서랍장(Firestore)에 저장하기

**핵심 한 줄**: 방명록에 글을 쓰면 **서랍에 카드가 생기고**, 다시 꺼낼 수 있다.

1. 주문서 검사 — 비었으면 **400**
2. `guestbook` 서랍에 카드 **넣기 (add)**
3. 새 카드 번호와 함께 **201**
4. 목록은 **최신순 10장** 꺼내기

📐 **도식**: 가로 **4칸 단계** — 📝 검사 → 📥 넣기 → 🎫 201 → 📤 최신 10장. 마지막에 "화면 4000에서 눈으로 확인 👀" 말풍선

🎨 **이미지**
- 장면: 학생이 쓴 메모 카드가 민트 서랍으로 쏙 들어가고, 서랍 앞면에 새 카드가 반짝임
- Prompt: `A handwritten note card sliding into an open mint colored drawer, a small sparkle showing a new card saved, a student watching on a laptop screen that mirrors the drawer, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "AI나 코드가 '저장했어요'라고 해도, 화면 4000 서랍에서 보여야 진짜예요."

---

## [35] Firestore 동작 카드 10장 — 저장하는 법의 전부

**핵심 한 줄**: Firestore로 하는 일은 결국 **쓰기 5 · 읽기 2 · 안전하게 3**.

| ✍️ 쓰기 | 👀 읽기 | 🛡 안전하게 |
|---|---|---|
| add — 새 카드 | get — 카드 한 장 | batch — 여러 개 한꺼번에 |
| set — 이름표 정해 통째로 | 쿼리 — 조건 · 정렬 · 개수 | 트랜잭션 — 읽고·판단·쓰기를 한 몸으로 |
| set+merge — 보낸 칸만 | | increment — 숫자 +1 |
| update — 있는 카드 칸 고치기 | | |
| delete — 버리기 | | |

📐 **도식**: **3열 카드 묶음**(쓰기 5장 · 읽기 2장 · 안전 3장), 열마다 다른 색

🎨 **이미지**
- 장면: 세 무더기의 색깔 카드 — 연필 그림 카드 다섯, 눈 그림 카드 둘, 방패 그림 카드 셋
- Prompt: `Three neat piles of pastel cards on a desk: five cards with pencil icons, two cards with eye icons, three cards with shield icons, a student sorting them, toolkit concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "틴스파크도 이 10가지만으로 만들었어요. 헷갈리면 set은 갈아 끼우기, update는 고치기."

---

## [36] 3단계 — 손목밴드(토큰)로 회원 확인

**핵심 한 줄**: 가입 · 로그인은 **출입증 발급소(Auth)** 가, 서버는 **밴드만 본다**.

1. 학생 → 발급소: 가입 / 로그인
2. 발급소 → 학생: **손목밴드(토큰, 1시간)**
3. 학생 → 서버: 요청 + 밴드
4. 서버 → 발급소: "이 밴드 진짜야?"
5. 발급소 → 서버: "진짜, 민지야 (uid)"
6. 서버 → 학생: 민지에게 맞는 답

📐 **도식**: 세 사람(🧑‍🎓 · 🔐 · ⚙️) 사이를 오가는 **6단계 시퀀스 다이어그램**

🎨 **이미지**
- 장면: 놀이공원 입구에서 학생이 노란 손목밴드를 받고, 놀이기구 앞 직원이 밴드만 확인
- Prompt: `Amusement park scene, at the entrance booth a Korean student receives a yellow wristband, further inside a ride attendant scans only the wristband with a smile, simple two step flow, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "서버 코드 어디에도 비밀번호가 없어요. 서버가 털려도 비밀번호는 안전하죠."

---

## [37] 문지기(requireUser) — 창구 앞에서 먼저 검사

**핵심 한 줄**: 밴드가 **없거나 가짜면 401**, 진짜면 **"이 사람 uid"** 를 붙여 들여보낸다.

- 밴드 없음 → **401** "로그인이 필요해요"
- 가짜 · 만료 → **401** "토큰이 올바르지 않아요"
- 진짜 → 다음 창구로 + `uid` 전달
- 회원 카드 경로: `users/{uid}`

📐 **도식**: 요청 → **마름모(밴드 있나? 진짜인가?)** → 아니오: 🚫 401 / 예: 🎫 uid 붙이고 → 창구. **갈림길 순서도**

🎨 **이미지**
- 장면: 작은 성문 앞 친절한 문지기가 밴드를 확인, 밴드 없는 사람은 정중히 돌려보내고 밴드 찬 학생은 들여보냄
- Prompt: `A friendly gatekeeper character at a small castle gate checking yellow wristbands, politely stopping a visitor without a band while letting a student with a band walk through, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "기본 시험 두 개 — 밴드 없이 보내면 401, 밴드 차고 닉네임 정하면 성공."

---

## [38] ★ 커스텀 코드란? — Firebase가 해 주는 것 vs 내가 짜는 것

**핵심 한 줄**: **커스텀 코드 = 우리 서비스만의 규칙.** Firebase에서는 Cloud Functions에 쓴다.

| 하고 싶은 일 | Firebase가 해 주나? |
|---|---|
| 가입 · 로그인 | ✅ 해 준다 |
| 데이터 보관 | ✅ 해 준다 |
| 빈 질문은 받지 마 | ❌ **커스텀 코드** |
| AI에게 묻고 양식대로 받아 | ❌ **커스텀 코드** |
| 친구 질문은 못 보게 | ❌ **커스텀 코드** |
| 하루 5개까지만 | ❌ **커스텀 코드** |
| 매일 새벽 오래된 기록 지우기 | ❌ **커스텀 코드** |

📐 **도식**: **2단 분류** — 왼쪽 초록 "Firebase가 ✅" 바구니, 오른쪽 주황 "내가 짠다 ⚙️" 바구니에 일 카드가 나뉘어 들어감

🎨 **이미지**
- 장면: 공유 주방 건물이 기본 재료 상자를 건네고, 학생 요리사가 자기만의 레시피 노트에 규칙을 적음
- Prompt: `A shared kitchen building handing over a box of basic ingredients, a Korean student chef writing their own special rules in a recipe notebook with a gear bookmark, custom recipe concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "오늘의 두 번째 핵심이에요. 오른쪽 바구니가 전부 우리가 쓸 코드입니다."

---

## [39] 커스텀 코드가 사는 곳 — 함수 3종류

**핵심 한 줄**: 요리사를 깨우는 방법은 세 가지 — **주문 · 알람 · 서랍 변화**.

| 깨우는 것 | 함수 종류 | 예 | 틴스파크 |
|---|---|---|---|
| 🌐 누가 주소로 요청 | HTTP 함수 | API 창구 | ✅ api |
| ⏰ 정해진 시각 | 예약 함수 | 매일 정리 | ✅ 매일 새벽 4시 정리 |
| 🗄 서랍에 카드가 생김 | DB 트리거 함수 | 환영 메시지 | (안 씀) |

- 오늘은 **HTTP 함수 하나(api)** 안에 창구 여러 개를 넣는다

📐 **도식**: 왼쪽 **방아쇠 아이콘 3개**(🌐 ⏰ 🗄) → 가운데 함수 상자 3개 → 오른쪽 하나의 "⚙️ 우리 규칙 실행"으로 모이는 **깔때기(3→1)** 레이아웃

🎨 **이미지**
- 장면: 초인종 · 알람시계 · 서랍 세 가지가 각각 줄로 잠자는 불꽃 요리사를 깨우는 모습
- Prompt: `Three triggers connected by strings to a sleeping orange flame chef: a doorbell, an alarm clock and an opening drawer, each one can wake the chef, playful cause and effect, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "창구가 열 개여도 함수는 api 하나. 창구는 Express가 나눠 줘요. 틴스파크도 같은 방식."

---

## [40] ★★ 창구 하나의 모양 — "6칸 틀"

**핵심 한 줄**: 모든 창구는 **문지기 → 검사 → 규칙 → 일 → 저장 → 응답** 순서로 지나간다.

| 칸 | 질문 | 막히면 |
|---|---|---|
| ① 문지기 | 누구야? | 401 |
| ② 검사 | 주문서 OK? | 400 |
| ③ 규칙 | 지금 해도 돼? (하루 한도) | 429 |
| ④ 일 | AI에게 묻기 (비쌈!) | 502 |
| ⑤ 저장 | 내 uid 서랍에 | — |
| ⑥ 응답 | 결과 돌려주기 | — |

💡 **③ 규칙은 꼭 ④ 일 앞에** — 그래야 한도 넘은 질문에 돈이 안 나간다

📐 **도식**: 가로 **6칸 파이프라인(화살표 단계)**, 칸마다 아래로 빠지는 작은 "실패 출구"(401 · 400 · 429 · 502), ③→④ 사이에 동전 아이콘 "💰 여기서 막아야 돈이 안 샘"

🎨 **이미지**
- 장면: 공항 보안 검색대처럼 여섯 개의 관문이 줄지어 있고, 질문 카드가 컨베이어 벨트를 타고 하나씩 통과
- Prompt: `A conveyor belt passing through six friendly checkpoint gates in a row like an airport security line, a question card riding the belt, each gate has a small side exit chute, the fourth gate is a round blue robot chef station, pipeline concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "커스텀 코드를 쓸 땐 이 틀부터 그려요. 그러면 빠뜨리는 게 없어요. 이 장은 꼭 기억!"

---

## [41] AI 답안지 양식 = DB 칸

**핵심 한 줄**: AI에게 **빈칸 양식**을 주면, 그 칸이 그대로 **DB 카드의 칸**이 되고 **화면의 칸**이 된다.

| 양식 칸 | 무엇 | 화면에서 |
|---|---|---|
| answer | 답 (5문장 이내) | 답 상자 |
| ask_back | 스스로 생각하게 하는 되묻기 1개 | 말풍선 |
| keywords | 핵심 낱말 2~3개 | 키워드 칩 |

- 양식에 칸을 늘리면 → **DB 트리 그림도 같이** 고친다

📐 **도식**: 왼쪽→오른쪽 **4칸 변환 흐름** — 📋 양식 → 🤖 AI 답 → 🗄 DB 카드 → 📱 화면, 각 단계에 같은 색 칸 3개가 이어짐

🎨 **이미지**
- 장면: 로봇 셰프가 칸이 세 개 나뉜 도시락통에 음식을 담고, 그 도시락이 그대로 서랍과 폰 화면으로 옮겨짐
- Prompt: `A round blue robot chef filling a bento box with three compartments, the same three compartment shape continuing along arrows into a mint drawer card and then onto a smartphone screen layout, structured output concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "자유 글은 DB에 넣기 어려워요. 칸을 정해 주면 꺼내 쓰기 쉬워요."

---

## [42] 질문 보내기 창구가 지나가는 길 — 순서도

**핵심 한 줄**: 실패해도 **서버는 쓰러지지 않는다** — 갈림길마다 알맞은 쪽지를 돌려준다.

1. 밴드 진짜? → 아니오: **401**
2. 질문 1~500자? → 아니오: **400** (AI 안 부름 · 0원)
3. 오늘 5개 미만? → 아니오: **429** (AI 안 부름 · 0원)
4. 키 있음? → 없음: **연습 답**
5. AI 호출 → 성공: 답 / 거절: "선생님께 물어봐" / 바쁨: 429 / 오류: 502
6. 내 서랍에 저장 → **201**

📐 **도식**: 위→아래 **결정 순서도**, 마름모 4개, 왼쪽으로 빠지는 빨강 출구들, 맨 아래 초록 "201 ✓"

🎨 **이미지**
- 장면: 미로처럼 갈림길이 있는 길을 질문 카드가 내려가고, 갈림길마다 안내 표지판(그림만)과 안전 매트가 있음
- Prompt: `A question card traveling down a branching path like a gentle maze, at each fork a picture-only signpost and a soft safety cushion on the side exits, the main path ending at a green treasure chest, resilient flow concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "2번과 3번에서 막으면 AI를 안 부르니까 돈이 0원이에요."

---

## [43] 5단계 — 내 것만 보이는 이유

**핵심 한 줄**: "주인이 나인가?" 검사가 **없다**. 경로가 항상 **토큰에서 나온 내 uid**라서, 남의 카드는 **애초에 못 찾는다.**

- 민지 토큰 → `users/민지/questions/질문1` → **200 보임**
- 준이 토큰으로 같은 질문 → `users/준이/questions/질문1` → **404 없음**
- **DB 설계가 곧 보안**

📐 **도식**: 토큰 → uid → 경로로 이어진 뒤 **두 갈래**로 나뉘는 트리 — 민지 질문(초록 200) / 준이가 찾으면(회색 404 "민지 서랍엔 그런 카드가 없다")

🎨 **이미지**
- 장면: 두 학생이 각자 자기 열쇠로 자기 서랍만 열 수 있고, 한 학생이 남의 서랍에 열쇠를 넣자 열쇠가 맞지 않음
- Prompt: `Two Korean students each with their own key at a row of mint drawers, one opens their own drawer happily, the other tries a key on someone else's drawer and it simply does not fit, gentle privacy concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "기본 시험: 내 토큰으로 열면 200, 짝 토큰으로 열면 404."

---

## [44] 두 겹의 문 — DB 규칙과 서버

**핵심 한 줄**: DB를 **직접** 열면 전부 잠김(403), **서버를 통해서만** 들어간다.

| 문 | 누가 지키나 | 설정 |
|---|---|---|
| 1겹 DB 직접 | DB 규칙 파일 | **전부 잠금** |
| 2겹 서버 창구 | 우리 커스텀 코드 | 밴드 있는 회원 · 자기 서랍만 |

- 서버는 **관리자 열쇠**를 갖고 있다 → 그래서 "누가 무엇을"은 **서버 코드가 책임**

📐 **도식**: 왼쪽 앱에서 두 갈래 화살표 — 위: "DB 직접 → 🔒 잠긴 문 403", 아래: "서버 창구 → ⚙️ → 🗄 서랍장". **두 경로 비교** 레이아웃

🎨 **이미지**
- 장면: 서랍장으로 가는 길이 두 개 — 하나는 큰 자물쇠로 잠긴 뒷문, 하나는 불꽃 요리사가 지키는 앞문
- Prompt: `Two paths leading to a mint filing cabinet room, one back door firmly locked with a big padlock, one front door guarded by a friendly orange flame chef holding a master key, layered security concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "틴스파크도 DB 직접 접근은 전부 잠가 두었어요. 오늘과 똑같아요."

---

## [45] ★ 커스텀 도전 ① — 하루 질문 5개 한도

**핵심 한 줄**: 6칸 틀의 **③ 규칙** 칸에, 오늘 날짜 카드를 세는 코드를 넣는다.

1. **어디?** → ③ 규칙 (AI 부르기 **전**)
2. **DB 설계** → `users/{uid}/usage/2026-11-21` (오늘 날짜가 이름표)
3. **칸** → count (오늘 몇 번)
4. **쓰는 법** → 트랜잭션으로 +1, 5 이상이면 **429**
5. **내일은?** → 날짜가 바뀌니 새 카드 = 자동으로 0부터

✅ 시험 결과: 질문 1~5 → **201**, 질문 6 → **429**

📐 **도식**: 위쪽 **6칸 틀 띠**에서 ③만 반짝이고, 아래로 펼쳐지는 **5칸 단계**. 옆에 달력 카드 "11/21 · count 5"

🎨 **이미지**
- 장면: 하루 달력 페이지에 동그란 도장 다섯 개가 찍혀 있고, 여섯 번째 칸 앞에서 귀여운 '내일 만나요' 손바닥 표지판
- Prompt: `A daily calendar page with five round stamp marks filled in, a sixth empty slot blocked by a cute raised palm sign, a moon and sunrise hinting the count resets tomorrow, daily limit concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "이건 틴스파크의 실제 하루 한도 코드를 줄인 거예요. AI 비용과 장난을 동시에 막아요."

---

## [46] 왜 트랜잭션? — 두 요청이 동시에 오면

**핵심 한 줄**: "읽기 → 판단 → 쓰기"를 **한 몸으로** 묶어야 숫자가 꼬이지 않는다.

| ❌ 트랜잭션 없이 | ✅ 트랜잭션 |
|---|---|
| A가 읽음: 4 | A가 읽고 · 판단하고 · 5로 씀 |
| B도 동시에 읽음: 4 | B는 바뀐 걸 보고 **다시 읽음: 5** |
| 둘 다 통과 → 5로 씀 | 5 이상 → **429** |
| **6번째 질문까지 받음** 😱 | **정확히 5개만** |

🧪 실제로 질문 10개를 **동시에** 보냈더니 → 201 **5개**, 429 **5개**

📐 **도식**: **2단 비교 시퀀스** — 왼쪽 두 손이 동시에 같은 숫자 카드를 잡는 그림(빨강), 오른쪽 한 손씩 차례로 잡는 그림(초록)

🎨 **이미지**
- 장면: 왼쪽은 두 사람이 동시에 하나의 쿠키 단지에 손을 넣어 엉킴, 오른쪽은 줄을 서서 한 명씩 차례로 꺼냄
- Prompt: `Split comparison, left side two hands reaching into the same cookie jar at the same moment and getting tangled, right side two people waiting in a neat line taking one cookie each in turn with a small counter display, concurrency concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "트랜잭션 안에서 누가 먼저 바꿨으면, Firestore가 알아서 다시 읽고 다시 판단해요."

---

## [47] 커스텀 도전 ② 👍 · 나만의 규칙 만드는 순서

**핵심 한 줄**: 나만의 규칙도 **요구사항 → 6칸 틀 → DB → 코드 → 시험** 순서로 만든다.

**👍 도움 됐나** — 있는 카드의 칸 하나만 고치기(update)
- ① 문지기 → ② liked가 참/거짓? (아니면 400) → ③ 내 카드? (없으면 404) → ⑤ update → ⑥ 200

**나만의 규칙 만드는 순서**
1. 요구사항 한 줄
2. 6칸 틀 채우기
3. DB 경로 · 칸 (설계 규칙 8로 점검)
4. AI에게 부탁 또는 직접 코드
5. 기본 시험 2개
6. 표 · 트리 · 코드를 같이 고쳤나?

📐 **도식**: 왼쪽 작은 **👍 6칸 틀 띠**, 오른쪽 **6칸 화살표 단계**. 아래 빈칸 활동지 미리보기 표

🎨 **이미지**
- 장면: 질문 카드에 엄지 척 스티커를 붙이는 학생, 옆에 빈 설계 활동지와 연필
- Prompt: `A Korean student sticking a thumbs up sticker onto an index card, next to an empty worksheet grid and a pencil ready for planning their own rule, creative ownership concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "활동지 ③ — 욕설 막기, 과목 칸 받기 등 나만의 규칙 하나를 6칸으로 설계해 보세요."

---

## [48] 틴스파크 실제 구조

**핵심 한 줄**: 오늘 만든 서버와 실제 서비스는 **뼈대가 같다.** 그 위에 운영에 필요한 것을 더 얹었다.

- 🌐 웹사이트 → ⚙️ **api 함수** (오늘과 같은 Express 한 덩어리)
- ⏰ **cleanup 함수** — 매일 새벽 4시, 오래된 기록 정리
- 🔐 이메일 · Google 로그인 · 만 14세 미만 보호자 동의
- 🗄 `users/{uid}/projects/…` — 질문 · 대화 · 되묻기 · 리포트
- 🗝 비밀 키 금고 · 🤖 AI · 📇 AI가 안 될 때 답 카드
- 🧪 자동 시험 41개 → 배포

📐 **도식**: 왼쪽 🌐 → 가운데 큰 상자 "🔥 Firebase 프로젝트(서울)" 안에 ⚙️ api · ⏰ cleanup · 🔐 · 🗄 · 🗝 → 오른쪽 🤖 · ✉️. **시스템 구조도(상자 안 부품 + 바깥 연결)**

🎨 **이미지**
- 장면: [7]장의 공유 주방 건물이 더 커지고 바빠진 모습 — 부스가 여러 개, 새벽 시계와 청소 로봇, 우체통
- Prompt: `The same shared kitchen building now bigger and busier, several cooking booths active, a small cleaning robot working under a clock showing early morning, a mailbox for parent letters, a safe in the corner, a round blue robot chef helping, grown up service concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "함수 3종 중 둘(HTTP · 예약)을 실제로 쓰고 있어요. DB 설계 규칙 8가지도 다 들어 있어요."

---

## [49] 질문 하나가 지나가는 길 — 오늘 vs 틴스파크

**핵심 한 줄**: 틴스파크도 **같은 6칸 틀**이다. 칸 사이사이에 **서비스만의 규칙**이 더 들어갔을 뿐.

1. ① 문지기 — + 정지 회원 · 가입 미완료 확인
2. ② 검사 — 질문 2000자 · 사진 3장
3. 관문 — 잡담 · 같은 질문 · 마음이 힘든 신호는 AI 없이 짧게
4. ③ 하루 한도 — 트랜잭션 (오늘과 같은 모양)
5. ④ AI 답 — 안 되면 답 카드
6. ⑤ 저장 — 트랜잭션으로 질문 번호 매기기
7. 2문마다 되묻기 · 10문마다 리포트 → ⑥ 응답

| | 오늘 | 틴스파크 |
|---|---|---|
| 파일 | JavaScript 한 파일 | TypeScript 여러 폴더 |
| 규칙 | 검사 · 한도 · 👍 | + 관문 · 되묻기 리듬 · 리포트 |
| 시험 | curl 기본 시험 | 자동 시험 41개 |

📐 **도식**: 위쪽 **7칸 파이프라인**(오늘의 6칸과 같은 색 + 추가 칸은 별 ⭐ 표시), 아래 **2열 비교 표**

🎨 **이미지**
- 장면: [40]장의 컨베이어 관문 줄이 더 길어지고, 사이사이에 별 모양 특별 관문이 추가됨
- Prompt: `The same conveyor belt with checkpoint gates as before but longer, with a few extra star shaped special gates inserted between the original ones, a question card riding along, same skeleton more rules concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "진짜 서비스도 오늘 배운 틀 그대로예요. 여러분도 칸을 더하면 서비스가 됩니다."

---

## [50] 오늘의 지도

**핵심 한 줄**: 왜 Firebase · DB 설계 · 커스텀 코드 · 만드는 법 · 보안 — 다섯 갈래를 한 장에.

- 🤔 **왜 Firebase** — 공유 주방 · 관리 없음 · 쓴 만큼 · 약점도 안다
- 🗄 **DB 설계** — 화면에서 거꾸로 · `users/{uid}` 아래 · 작은 서랍 · 트랜잭션
- ⚙️ **커스텀 코드** — 함수 3종 · **6칸 틀** · 하루 한도 · 👍
- 🧪 **만드는 법** — 에뮬레이터에서 만들기 ↔ 시험 · AI는 짝, 확인은 나
- 🔐 **보안** — 401 문지기 · 404 남의 서랍 · 403 DB 잠금 · 키는 서버에만

📐 **도식**: 가운데 "질문함 서버" 원에서 5갈래로 뻗는 **마인드맵** 레이아웃

🎨 **이미지**
- 장면: 가운데 빛나는 서버 아이콘에서 다섯 갈래 길이 뻗고, 길 끝마다 오늘 나온 캐릭터들(불꽃 요리사 · 서랍장 · 톱니 · 노트북 · 방패)
- Prompt: `A glowing central gear hub with five winding paths radiating outward like a mind map, at the end of each path a familiar character: an orange flame chef, a mint filing cabinet, a gear, a laptop with a tiny kitchen, and a shield, summary map concept, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "다섯 갈래 중 하나를 골라 짝에게 30초 동안 설명해 보세요."

---

## [51] 출구 퀴즈

**핵심 한 줄**: 다섯 문제 중 셋을 맞히면 오늘 목표 달성!

1. Firebase가 대신 해 주는 것 두 가지는? → 서버 관리 · 로그인 · 자동 확장 · 보관 중 2개
2. `users/abc/questions/q1`에서 서랍(컬렉션)은? → users · questions
3. 질문을 회원 카드 안 목록에 계속 넣으면 안 되는 이유? → 카드 1MB 한계 · 통째로 읽음
4. 하루 한도를 AI 부르기 **전에** 검사하는 이유? → 돈을 아끼려고 (③ → ④)
5. 친구 토큰으로 내 질문을 열면? → 404, 친구 서랍엔 그 카드가 없다

📐 **도식**: **5칸 퀴즈 카드** 레이아웃 — 앞면 문제, 정답은 작게 아래(또는 클릭해서 펼치기)

🎨 **이미지**
- 장면: 퀴즈쇼 무대에서 학생들이 둥근 버저를 누르고 머리 위에 전구가 켜짐
- Prompt: `A cheerful quiz show stage with three Korean students pressing round buzzers, light bulbs glowing above their heads, confetti, fun review moment, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "보너스 문제 — 에뮬레이터는 시험한 다음 개발하는 건가요? (아니요, 만들기 ↔ 시험 반복 후 배포)"

---

## [52] 다음 걸음 — 배포와 회고

**핵심 한 줄**: 연습 주방에서 완성한 레시피를 **진짜 가게로**. 코드는 그대로, 주소만 바뀐다.

**배포 4걸음 (다음 시간 · 선생님 계정)**
1. 로그인 · 프로젝트 연결
2. AI 키를 금고에 넣기
3. `firebase deploy`
4. 같은 시험을 **새 주소로** 다시

**회고 세 줄**
- Firebase를 "공유 주방"으로 설명하면?
- 오늘 내가 짠 규칙 하나를 6칸 틀로 말하면?
- AI가 쓴 코드 중 내가 시험으로 확인한 것 하나는?

📐 **도식**: 위쪽 **4칸 화살표 단계**(💻 → 🔑 → 🚀 → 🧪), 아래 **메모장 모양 3줄 상자**

🎨 **이미지**
- 장면: 노트북 속 연습 주방에서 작은 로켓이 구름 위 진짜 가게로 날아가고, 학생들이 공책에 세 줄을 적으며 손을 흔듦
- Prompt: `A small rocket launching from a tiny kitchen inside a laptop toward a bright shop on a cloud, Korean students waving goodbye while writing three lines in their notebooks, hopeful ending, flat vector illustration, soft pastel colors, rounded shapes, clean white background, no text, no letters`

🗣 **발표 메모**: "오늘 수고했어요. 다음 시간엔 여러분 서버를 진짜 주소로 올려서 친구 폰에서 써 봅니다."

<!-- ▲▲▲ 슬라이드 끝 ▲▲▲ -->
